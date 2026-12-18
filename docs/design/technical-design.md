# Technical Design: Xeptocore

The technical design of the system **as implemented**: the big picture of how it works, without going down to class-level details that change often. This document was first written before coding started and has since been synchronised with the code; the section [Differences from the original plan](#9-differences-from-the-original-plan) records what changed and why. The detailed API contract is in [`api-contract.md`](../specs/api-contract.md).

---

## 1. Application diagram

```mermaid
flowchart TB
    subgraph Electron["Electron app (Windows)"]
        Main["Main window (React)<br/>Upload File, History,<br/>Start Live Scan button"]
        Widget["Live scan widget (React)<br/>always on top"]
        Preload["Preload bridge<br/>window.api"]
        MainProc["Main process<br/>ipcHandlers, liveScan, pythonBridge"]
        Tray["System tray"]
    end

    subgraph Backend["FastAPI backend"]
        API["REST + WebSocket"]
        Face["Face detection<br/>YuNet (Haar fallback)"]
        Ens["4-model ensemble"]
        Scores["ELA + blur<br/>(uploads only)"]
        Session["LiveSession"]
        Store[("history.json")]
    end

    Main --> Preload --> MainProc
    Widget --> Preload
    Tray --> MainProc
    MainProc -->|"HTTP"| API
    MainProc -->|"screenshots via IPC"| Widget
    Widget -->|"WebSocket"| API
    API --> Face --> Ens
    API --> Scores
    API --> Store
    API --> Session --> Store
```

Things to understand from this diagram:

- **The renderer never talks to the backend over HTTP.** The main window calls `window.api` (the preload bridge), which forwards the call over IPC to the main process, and the main process is the one that calls the backend (REST). The renderer does not import `electron` at all.
- **The exception: the live scan widget opens a WebSocket directly to the backend**, because the connection is long-lived and two-way. Its screenshots are still taken by the main process (`desktopCapturer`) and requested by the widget over IPC.
- **One detection engine for two input sources.** Uploaded files and live scan frames go through the same sequence: face detection, crop, four models. ELA and blur are only computed for uploads.
- The main window and the widget are two separate windows. The tray and the button in the main window both send commands to the main process, which forwards them to the widget.

## 2. Technology choices

| Need | Technology | Reason |
|---|---|---|
| Desktop shell | Electron | One web codebase for a desktop app; supports a tray, always-on-top windows, and screen capture |
| UI | React, Vite, Tailwind CSS | A familiar stack; Vite gives a fast dev server |
| Backend | Python, FastAPI | The detection models are already in Python/TensorFlow |
| Models | TensorFlow / Keras | MesoNet (three variants) and XceptionNet |
| History storage | JSON file | Local, single user, small data; see [section 4](#4-history-storage) |
| REST | HTTP | One-shot operations: file detection, history, health |
| Live scan | WebSocket | A connection that stays open for a stream of frames and results |
| Development | PyInstaller-built backend executable + `npm run dev` | The backend is packaged once with PyInstaller; the Electron frontend launches it automatically |
| Packaging | PyInstaller + electron-builder (NSIS), `build_windows.bat` | Windows installer bundles `backend.exe`; output in `frontend/release/` |

## 3. Third-party integrations

None. All processing runs locally, with no cloud service, consistent with the goals in [`CONTEXT.md`](../CONTEXT.md). Auto-update through GitHub Releases (`electron-updater`) is deferred to a later plan.

## 4. History storage

History is stored in one JSON file (`history.json`; the location can be changed with `HISTORY_FILE`). The file lives in `backend/data`, so it survives restarts of the backend executable.

- Access is protected by a lock inside `HistoryStore`; saving is best-effort (a failed file write does not take the backend down).
- Every save **rewrites the whole file**. That is why live scan does not save every frame: one live scan connection summarises itself into a **single session entry** (the `LiveSession` class) that is updated at most every 5 seconds and written once more when the session ends.
- Only `id`, `source`, `label`, `confidence`, `timestamp`, and, for live scan sessions, `frames_scanned` and `alert_count` are stored. No images, frames, or per-model scores.
- The detailed entry shapes are in [`api-contract.md`](../specs/api-contract.md#history).

**Why not SQLite.** The original plan used SQLite with a `history` table and a `model_score` table (a one-to-many relation for per-model scores). For a single-user app with small data, a JSON file is enough, simpler, and needs no extra dependency. The consequences: there are no queries, and per-model scores are not kept in history. If history grows or per-entry detail is needed, migrating to SQLite is the natural next step.

## 5. Detection engine

1. **Face detection and crop** (`face_utils.py`): YuNet (OpenCV's `FaceDetectorYN`, model file `backend/weights/face_detection_yunet_2023mar.onnx`) on a copy scaled to at most 960 px on the long side. Faces smaller than 24 px are ignored, the largest face is taken, and it is cropped as a square with a 35% margin. If the model file is missing or cannot be loaded, a stricter Haar cascade is used as a fallback and a warning is printed at startup. No face means no result.
2. **Four models** (`detector.py`), each producing a probability:

   | Key | Model | Input | Weight |
   |---|---|---|---|
   | `mesonet_1` | Meso4_DF | 256 px | 1 |
   | `mesonet_2` | Meso4_F2F | 256 px | 1 |
   | `mesonet_3` | MesoInception_DF | 256 px | 2 |
   | `xception` | XceptionNet (fine-tuned) | 299 px | 3 |

3. **Ensemble:** a weighted average. If a model is not loaded, the weights are recomputed from the models that are available and `/health` reports `degraded`. If none load, the status is `error`.
4. **Decision:** a `confidence` (fake probability) greater than `0.44` means `fake`.
5. **Extra scores for uploads** (`scoring.py`): ELA (re-save as JPEG at quality 90, amplify the difference, average the pixels) and a blur score (variance of the Laplacian against a reference of 200).
6. **Video:** every 10th frame is analysed, and the result is the average over the frames that contain a face.

## 6. Deployment

### Development (what runs today)

```mermaid
flowchart LR
    subgraph Host["Developer PC (Windows)"]
        subgraph Npm["npm run dev"]
            Vite["Vite dev server :5173"]
            Electron["Electron<br/>XEPTOCORE_BACKEND_PORT=8000"]
        end
        subgraph Backend["PyInstaller executable"]
            Exe["FastAPI + TensorFlow<br/>backend.exe<br/>port 8000"]
        end
        Weights[/"backend/weights"/]
        Data[/"backend/data<br/>history.json"/]
        Code[/"backend/app"/]
    end

    Electron --> Vite
    Electron -->|"HTTP and WebSocket to localhost:8000"| Exe
    Exe --- Weights
    Exe --- Data
    Exe --- Code
```

The backend runs as the PyInstaller-built executable (`backend/dist/backend/backend.exe`) rather than in a container. The API port is bound to `127.0.0.1` only, so other machines on the network cannot reach it. When you change backend code, rebuild the executable (`pyinstaller backend.spec --noconfirm --clean`) and restart it.

For the packaged Windows installer, run `build_windows.bat` (or `npm run dist` in `frontend/`): it builds `backend.exe` with PyInstaller, installs the frontend dependencies, and runs electron-builder (NSIS); the installer is written to `frontend/release/`. In the packaged app, Electron starts the bundled backend itself and reads the port from its `Backend ready on port ...` output (see `server_entry.py` and `frontend/src/main/pythonBridge.js`).

## 7. Sequence diagrams

### 7.1 Startup

The backend is assumed to be running already (the PyInstaller-built executable). Electron determines its port from `XEPTOCORE_BACKEND_PORT` (or, in a packaged build, from the backend process it starts itself), then opens the window and the widget. There is no loading screen and no `/health` check in the UI today: if the backend is not ready, the failure only shows up when an action runs (for example, the message "Backend is not ready yet").

### 7.2 Upload a file

```mermaid
sequenceDiagram
    participant User
    participant UI as UploadArea + useDetection
    participant Pre as Preload (window.api)
    participant Main as Main process
    participant API as FastAPI
    participant Eng as Face + ensemble
    participant Store as history.json

    User->>UI: choose a file, click Detect
    UI->>Pre: getPathForFile(file)
    Pre-->>UI: file path
    UI->>Pre: detectFile(path)
    Pre->>Main: IPC detect:file
    Main->>Main: read the file from disk
    Main->>API: POST /detect (multipart)
    API->>API: validate (extension, size, MIME, content)
    alt invalid, no face, or models failed
        API-->>Main: error (error_code, message, detail)
        Main-->>UI: Error "CODE: message"
        UI->>User: show the error message
    else valid
        API->>Eng: crop face, 4 models, ELA and blur
        Eng-->>API: result
        API->>Store: add a file_upload entry
        API-->>Main: 200 DetectResponse
        Main-->>UI: result
        UI->>User: show the ResultPanel
    end
```

### 7.3 Live scan

```mermaid
sequenceDiagram
    participant User
    participant Ctl as Tray or main window button
    participant Main as Main process (liveScan.js)
    participant W as Widget (useLiveScan)
    participant API as FastAPI /ws/live-scan
    participant S as LiveSession
    participant Store as history.json

    User->>Ctl: Start Live Scan
    Ctl->>Main: toggle
    Main->>W: show the widget, send the start command
    W->>API: WebSocket connect (source=desktop_screen)
    API-->>W: connected (session_id, scan_interval_ms)
    loop every interval, one frame at a time
        W->>Main: captureScreen (IPC)
        Main-->>W: base64 JPEG
        W->>API: frame (sequence, timestamp, image)
        alt no face or broken frame
            API-->>W: result (face_detected false)
        else a face is present
            API->>S: record(confidence, alert)
            S->>Store: create the session entry, then update every 5 seconds
            API-->>W: result (alert, face_detected true)
            opt alert
                API-->>W: history_update (session entry)
            end
        end
    end
    User->>W: Stop
    W->>API: close the connection
    API->>S: finish()
    S->>Store: write the final summary
    W->>Main: status idle
    Main->>Main: hide the widget
```

On the widget side, an alert is held for 5 seconds after the last frame that raised it so it does not flash by unnoticed. The widget's status (`connecting`, `scanning`, `alert`, `error`) is reported to the main process, which broadcasts it to the main window, so the Start/Stop button label is always right even when the scan was started from the tray.

### 7.4 History

```mermaid
sequenceDiagram
    participant User
    participant UI as HistoryList + useHistory
    participant Main as Main process
    participant API as FastAPI
    participant Store as history.json

    User->>UI: open the History tab
    UI->>Main: history:list (via preload)
    Main->>API: GET /history
    API->>Store: list()
    Store-->>API: entries
    API-->>UI: entries
    UI->>User: list, newest first, at most 100 rows shown

    User->>UI: Delete one entry, or Clear all (two-step confirmation)
    UI->>Main: history:delete or history:clear
    Main->>API: DELETE /history/{id} or DELETE /history
    API->>Store: delete
    UI->>User: list updated
```

The History panel stays mounted while another tab is active, so the list is reloaded every time its tab is opened (and through the Refresh button).

## 8. Activity diagram

```mermaid
flowchart TD
    Start((Start))
    Done((Done))

    subgraph SL_User [User]
        U1[Choose Upload File or Live Scan]
        U2[See the result]
        U3[Click Stop]
    end

    subgraph SL_App [Electron app]
        F1[Send the file or frame to the backend]
        F2{Live scan still active?}
    end

    subgraph SL_Backend [Backend]
        B1{Valid input with a face?}
        B2[Crop the face and run 4 models]
        B3{Source?}
        B4[(Save an upload entry)]
        B5[Count the frame into the session]
        B6{Confidence above 0.75?}
        B7[Send an alert result and history_update]
        B8[Send a normal result]
        B9[Send an error, or a no-face result]
    end

    Start --> U1 --> F1 --> B1
    B1 -->|No| B9 --> U2
    B1 -->|Yes| B2 --> B3
    B3 -->|Upload| B4 --> U2
    B3 -->|Live scan| B5 --> B6
    B6 -->|Yes| B7 --> U2
    B6 -->|No| B8 --> U2
    U2 --> F2
    F2 -->|Yes| F1
    F2 -->|Upload finished| Done
    F2 -.->|User stops| U3 --> Done
```

One flow serves both input sources; the difference is in how results are stored. An upload saves one entry per file. Live scan does not save per frame: every analysed frame is counted into a single session entry, and an alert only decides whether a `history_update` is sent as well.

## 9. Differences from the original plan

| Aspect | Original plan | Implementation | Notes |
|---|---|---|---|
| History storage | SQLite, `history` and `model_score` tables | A JSON file | See section 4 |
| Live scan history | One entry per frame (every result saved) | One entry per session with a summary | One entry per second floods the list and makes file writes heavier |
| Backend port | Found automatically (`find_free_port`) | Fixed from `PORT` (default 8000), plus `XEPTOCORE_BACKEND_PORT` on the Electron side for development | Port discovery has not been needed yet |
| Pre-processing | `preprocessing.py` | `face_utils.py` (face detection and crop) and `scoring.py` (ELA, blur) | Cropping the face turned out to be required before the models |
| Ensemble weights | Equal | 1, 1, 2, 3 | The reasoning behind the weights is not documented yet |
| Result schema name | `DetectionResult` | `DetectResponse` | |
| Error codes | Included `PROCESSING_TIMEOUT` | Removed (not implemented); "no face detected" uses `INVALID_FILE` | |
| Live scan in the UI | A tab in the main window | A separate widget, the tray, and a button in the main window | It has to stay visible while the user is in another app |
| Confidence shown in the UI | The raw fake probability | The probability of the winning label ("Real, 96%") | A small number next to "Real" reads as low confidence |
| Result for a frame with no face | Not designed | A neutral result with `face_detected: false` | So it does not look like a genuine "real" result |
| Running the backend | A PyInstaller executable | PyInstaller-built executable in development and in the installer | |
| Face detection | Not specified; the first version was a permissive Haar cascade | YuNet, with a stricter Haar cascade as a fallback | The first detector accepted almost anything as a face and gave meaningless verdicts on non-face content |
| Concurrency | Inference called directly inside `async` handlers | Analysis runs in worker threads, one job at a time (a lock) | The event loop stays free for history, health, and new requests; the lock protects the shared models and detector |

## 10. Technical debt and known limitations

- **Analysis jobs run one at a time.** Inference and face detection run in worker threads, but a lock lets only one job run at once, because the models and the detector are shared. The server stays responsive, but a long video upload delays live scan frames until it finishes, and `processing_time_ms` includes the time spent waiting for the lock.
- **The YuNet model file is not in the repository** (`weights/` is git-ignored). Without it the app falls back to a Haar cascade, which is stricter than the first version but still weaker, so results on small, tilted, or side-on faces are worse.
- **No authentication and open CORS.** The backend binds to `127.0.0.1` only, which is enough for local use; the packaged app must keep binding to localhost.
- **The whole history file is rewritten on every save.** Live scan limits this by writing the session every 5 seconds; if the backend dies abruptly, up to 5 seconds of the latest session data can be lost.
- **Live scan captures the primary display only**, scaled down to a width of 1280 px, so very small faces can be missed.
- **There is no loading screen, `/health` check in the UI, or error view for models that failed to load**, as designed in [`flow-diagram.md`](flow-diagram.md).
- **Automated tests and CI exist.** Backend unit tests live in `backend/tests/` (`test_face_utils.py`, `test_live_session.py`, `conftest.py`; run with `pytest`, they do not need TensorFlow or the model weights; see `requirements-test.txt`), and `.github/workflows/ci.yml` runs them on Python 3.10/3.12, builds the renderer, and builds the Windows backend executable. Model accuracy on a labelled test set has not been measured and no evaluation artifact is present under `docs/`; [`CONTEXT.md`](../CONTEXT.md) states that measured results have not been published, and the root README roadmap item is unchecked to match.
- Only tested on Windows.

## 11. Cross-references

- API contract: [`api-contract.md`](../specs/api-contract.md)
- User flows and screens: [`flow-diagram.md`](flow-diagram.md)
- Design system: [`design-system.md`](design-system.md)
- Business background and requirements: [`CONTEXT.md`](../CONTEXT.md)
