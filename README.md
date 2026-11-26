# AniRoute: road-hazard detection for crop-aware delivery

AniRoute is a web app that plans farm-to-market delivery routes with the cargo in mind. A phone or
dashcam on the vehicle runs a YOLO11 model trained on labelled road images. When the driver confirms a
detected hazard, it is pinned on the map and raises the risk score of every route that passes it,
weighted by how fragile the crop is.

The repository has three parts:

| Part | Folder | What it is |
| --- | --- | --- |
| **Model** | `backend/models/`, `ml/` | The trained road-damage detector (`aniroute-hazards-v1`, with ONNX and OpenVINO exports), and the scripts to retrain and evaluate it |
| **Backend** | `backend/` | FastAPI server: route planning (OSRM), place search (OpenStreetMap), live detection, hazard confirmation |
| **Frontend** | `frontend/` | Vue 3 web app: plan a delivery, start a trip, live camera detection, evaluation and about pages |

## 1. Requirements

| | Version | Check with |
| --- | --- | --- |
| [Git](https://git-scm.com/downloads) | any recent | `git --version` |
| [Python](https://www.python.org/downloads/) | **3.10–3.12** (3.12 recommended; on Windows tick "Add python.exe to PATH") | `python --version` |
| [Node.js](https://nodejs.org/) | **22.12 or newer** | `node --version` |

You also need:
- an internet connection, because route planning, place search and map tiles are online services;
- about 3 GB of free disk space for the installed packages.

No GPU is needed. The trained model is included, so you don't have to train anything to run the app.

## 2. Get the code

```bash
git clone https://github.com/NezraDev/aniroute-computervision.git
cd aniroute-computervision
```

## 3. Quick start (one command)

Windows (PowerShell, from the repository folder):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/start.ps1
```

macOS / Linux / Git Bash: `bash scripts/start.sh`

The first run takes 5–15 minutes. It:
1. creates a Python environment in `.venv`;
2. installs CPU-only PyTorch and the backend packages (about 300 MB);
3. installs the frontend packages;
4. starts the backend on <http://127.0.0.1:8000> and the frontend on <http://127.0.0.1:5173>, then opens
   the browser.

Later starts take a few seconds. To stop, close the window or press **Ctrl+C**.

If you'd rather set up each part yourself, follow sections 4–6 instead.

## 4. Set up the model

The trained model is already in `backend/models/`:

| File | Used for |
| --- | --- |
| `aniroute-hazards-v1.pt` | PyTorch weights (YOLO11n, classes `pothole` and `severe_road_damage`) |
| `aniroute-hazards-v1_openvino_model/` | OpenVINO export: fastest on Intel/AMD CPUs, picked automatically |
| `aniroute-hazards-v1.onnx` | ONNX export: fallback, and used on Apple Silicon |

The backend chooses the fastest format that works (`ANIROUTE_MODEL_FORMAT=auto`), so there is nothing
to configure.

The pothole class is unreliable: the public dataset it was trained on labelled many faded white road
lines as "pothole". Crack detection (`severe_road_damage`) works well.

<details>
<summary>Optional: retrain the model</summary>

Training uses the RDD2022 road-damage dataset (India subset, already labelled), downloaded from its
public Hugging Face mirror. It runs on a laptop CPU and takes several hours.

```bash
python -m pip install -r ml/requirements.txt
python ml/scripts/download_rdd2022.py --country India --train 1800 --valid 450 --test 450
python ml/scripts/prepare_dataset.py --source ml/data/raw/rdd2022_hf/data --map pothole=pothole longitudinal_crack=severe_road_damage transverse_crack=severe_road_damage alligator_crack=severe_road_damage
python ml/train.py --experiment E1 --epochs 40 --deploy   # trains, then copies best.pt to backend/models/
python ml/evaluate.py test --run-dir ml/runs/E1           # test results and figures -> ml/reports/
python ml/export.py --weights backend/models/aniroute-hazards-v1.pt --formats onnx openvino
```

`bash ml/run_cpu_pipeline.sh` runs the whole sequence (training, evaluation, export) and resumes if
interrupted. With a GPU, use `ml/notebooks/train_colab.ipynb`.
</details>

## 5. Set up the backend

From the repository folder:

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --index-url https://download.pytorch.org/whl/cpu torch torchvision
python -m pip install -r backend/requirements.txt
```

Optional: copy `backend/.env.example` to `backend/.env` to change settings (see section 9).

Start it:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Check it at <http://127.0.0.1:8000/api/health>. `"live_hazard_detection": true` means the model loaded.

## 6. Set up the frontend

In a second terminal:

```bash
cd frontend
npm ci
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
npm run dev
```

Open <http://127.0.0.1:5173>. The header badge shows whether the detector is online.

## 7. Try it

1. **Plan:** enter a crop (e.g. Tomatoes, 250 kg), a vehicle, a pickup point and a delivery point, then
   click **Find routes**. You get three options on the map: Recommended, Fastest and Safest.
2. **Trip:** click **Use this route**, then **Analyse recorded drive** (a sample road video). Detections
   appear on the road camera. An alert pops up once a hazard is seen in 2 of 3 frames.
3. **Confirm** the alert: the hazard is pinned on the map and the routes are re-scored.

The **Evaluation** page shows the model's test results; the **About** page explains the system.

## 8. Use it on a phone over Wi-Fi

The computer runs AniRoute and a phone opens it in its browser. Phones only allow the camera and GPS on
secure pages, so phone mode is served over **https** with a certificate made on the computer.

1. **Same network.** Connect the phone to the same Wi-Fi as the computer. Venue or school Wi-Fi often
   blocks devices from reaching each other; if so, turn on the computer's **Mobile hotspot** and connect
   the phone to it.
2. **Allow the port (Windows, once).** In **PowerShell as administrator**:

   ```powershell
   New-NetFirewallRule -DisplayName 'AniRoute web app (5173)' -Direction Inbound -Protocol TCP -LocalPort 5173 -Action Allow -Profile Any
   ```

3. **Start phone mode.** Stop the normal mode first (both use port 5173), then:

   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts/start-lan.ps1
   ```

   macOS / Linux: `bash scripts/start-lan.sh`. Or by hand: start the backend (section 5), then
   `cd frontend && npm run lan`.

   It prints an address such as `https://192.168.1.127:5173`. Use the one it prints, since it changes
   between networks. On Windows, `ipconfig` also shows it ("IPv4 Address").
4. **Open it on the phone** and accept the certificate warning once:
   - **iPhone (Safari):** Show Details → visit this website → Visit Website.
   - **Android (Chrome):** Advanced → Proceed to 192.168.x.x (unsafe).
5. **Allow camera and location** when the trip page asks, then use **Use live camera** or **Analyse
   recorded drive**.

## 9. Configuration

Backend settings (environment variables, or `backend/.env`; see `backend/.env.example`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `ANIROUTE_MODEL_PATH` | `backend/models/aniroute-hazards-v1.pt` | Trained model |
| `ANIROUTE_MODEL_FORMAT` | `auto` | `auto`, `pt`, `onnx` or `openvino` |
| `ANIROUTE_CONF_THRESHOLD` | `0.40` | Minimum confidence for a detection |
| `ANIROUTE_ENABLE_WATER_POTHOLE_DETECTOR` | `true` | Experimental rule-based check for water-filled potholes |
| `ANIROUTE_ENABLE_OBSTRUCTION_MODEL` | `false` | Second model for people, animals and vehicles in the lane (needs `yolo11n.pt` in `backend/models/`) |
| `ANIROUTE_ROUTING_URL` | public OSRM server | Routing engine |
| `CORS_ORIGINS` | localhost ports | Web addresses allowed to call the API |

Frontend settings (`frontend/.env`): `VITE_API_BASE_URL` (default `http://127.0.0.1:8000`) and
`VITE_MAP_STYLE_URL` (map style, optional).

To get `yolo11n.pt` for the obstruction model: `python -c "from ultralytics import YOLO; YOLO('yolo11n.pt')"`,
then move the file into `backend/models/`.

## 10. Tests

```bash
python -m pytest -q backend/tests ml/tests
cd frontend && npm run typecheck && npm test && npm run build
```

## 11. Troubleshooting

| Problem | Fix |
| --- | --- |
| `python` or `npm` is not recognised | Reinstall Python/Node with "Add to PATH" ticked, then open a new terminal. |
| "running scripts is disabled" | Start it exactly as shown: `powershell -ExecutionPolicy Bypass -File …`. |
| Port 8000 or 5173 is already in use | Another copy is still running: close it, or restart the computer. |
| Header says "backend offline" | The backend stopped: start it again and read its messages. |
| No routes, or place search finds nothing | Check the internet connection. |
| Phone can't open the page | Same Wi-Fi? Firewall rule added? Still running? Try the computer's hotspot. |
| Phone camera or GPS doesn't start | Use the `https://` address, accept the certificate, and allow camera and location in the browser's site settings. |

## 12. Project structure

```
backend/
  main.py              API: routing, geocoding, hazard scanning and confirmation, route re-scoring
  hazard_risk.py       confirmed hazards -> route road risk
  road_safety.py       bends and intersections per km -> road-safety score
  vision/              preprocessing, YOLO wrapper, detection, smoothing, vision API
  models/              trained model (PyTorch, ONNX, OpenVINO)
  samples/             sample road images and the recorded drive
frontend/
  src/pages/           Plan, Active trip, Evaluation, About
  src/components/      route map and cards, camera preview, hazard confirmation
  src/services/        API calls
ml/
  train.py · evaluate.py · export.py   training, evaluation, export
  scripts/             dataset download and preparation, report figures
  evaluation/          metrics (unit-tested), plots
  reports/             test results and figures shown on the Evaluation page
scripts/               one-command start (laptop and phone mode)
```

## Credits and licences

Ultralytics YOLO (AGPL-3.0) · OpenCV · FastAPI · Vue · MapLibre · © OpenStreetMap contributors · © CARTO ·
OSRM · RDD2022 road-damage dataset (Arya et al., arXiv:2209.08538, CC BY 4.0).
