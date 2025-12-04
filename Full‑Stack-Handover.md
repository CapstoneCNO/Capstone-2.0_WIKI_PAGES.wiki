# WSI Segmentation System — Full‑Stack Handover Document

This handover document covers the **full‑stack system only** (Frontend → Local Backend → Ngrok → Colab).
Separate handover docs are in place for **QA** and **Model/ML pipeline**.

This document includes:

* System architecture
* Component responsibilities
* Setup & environment configuration
* Operation procedures
* End‑to‑end workflow
* Validation & curl testing commands (VERY IMPORTANT)
* Maintenance guidelines
* Failure scenarios & troubleshooting

---

# 1. System Architecture (Full Stack)

**Important Update:**
Aa of 30/11/2025 the system uses a **Google Colab Notebook** as the *segmentation backend*. It: 

* Hosts the **HRSeg/Gigapath inference server**
* Starts the **Flask API** inside Colab
* Initializes **ngrok** and exposes the public tunnel
* Loads model weights and runs patch-level segmentation
* Stores stitched masks under `/val_stitched/...`

The notebook file is located in the SOURCE CODE repo:

```
backend/Server_Notebook.ipynb
```

Do not delete or rename it without updating the Colab path and local backend constants. Mounting requires your drive having the ´prov-gigapath_HRSeg´´ folder found in the same repo.

The notebook was designed to adapt efficiently to the existing structure of the prov-gigapath_HRSeg’s data folders (such as val_tiled, val_stitched, etc.). It’s important to note that the data directory is also used for training, which introduces additional folders beyond those used in the inference process.

From the application’s perspective, the workflow has been streamlined to focus primarily on val and val_masks. This simplifies the process and ensures the notebook interacts only with the folders relevant to obtaining the segmentations from a new .tif.

---

# 1. System Architecture (Full Stack)

(Full Stack)

```
React (Vite/Electron UI)
        ↓ HTTP
Local Flask Backend (Proxy Layer)
        ↓ Authenticated HTTPS
Ngrok Tunnel
        ↓ Localhost port in Colab
Colab Segmentation Server (HRSeg model)
```

### Data Direction

* **Requests:** React → Flask → Ngrok → Colab
* **Responses:** Colab → Ngrok → Flask → React
* **Masks:** Colab → Flask (download) → stored locally → served to React

---

# 2. Component Responsibilities

## 2.1 React Frontend

* Sends segmentation and upload requests to `http://localhost:5000`
* Renders images and predicted masks
* (Electron build) communicates via IPC + `wsi://` protocol

## 2.2 Local Flask Backend

* Stores **project root** (`/api/set-project-root`)
* Forwards:

  * `/api/segment` (single image)
  * `/api/segment/batch` (batch)
  * `/api/upload` (image upload)
* Uses **basic auth** for ngrok tunnel
* Downloads segmentation masks
* Serves masks at `/files/masks/...`
* Provides test endpoint `/api/hello`

## 2.3 Ngrok Tunnel

* Exposes Colab Flask server to the public
* Applied basic authentication
* Generates a URL:

```
https://<ngrok-id>.ngrok-free.dev
```

## 2.4 Colab Backend

* Runs HRSeg inference server
* Provides:

  * `/api/segment`
  * `/api/upload`
  * `/api/hello`
* Stores masks at:

```
/val_stitched/<animal>/predicted_mask_<slide>.png
```

---

# 3. Environment Setup Summary

## 3.1 Colab Setup Steps

1. Mount Google Drive
2. Add repository to Python path
3. Install Flask + CORS
4. Install libvips
5. Install FlashAttention
6. Start ngrok tunnel
7. Run Colab Flask server

**Copy the ngrok URL** and insert it into local backend.

---

## 3.2 Local Backend Setup

### Activate venv

```powershell
./capstone/Scripts/activate
```

### Start backend

```powershell
cd backend
python app.py
```

Expected:

```
🚀 Local backend running on port 5000...
📡 Forwarding segmentation → https://xxxx.ngrok-free.dev/api/segment
📡 Forwarding uploads     → https://xxxx.ngrok-free.dev/api/upload
```

---

## 3.3 Frontend Setup

```bash
npm install
npm run dev
```

Frontend communicates with **local Flask only**.

---

# 4. End-to-End Workflow

## 4.1 Single Segmentation Flow

```
React → http://localhost:5000/api/segment
Local Flask → https://<ngrok-url>/api/segment
Colab → performs inference
Colab → returns success
Local Flask → downloads mask locally
Local Flask → returns mask URL
React → displays segmentation mask
```

## 4.2 Upload Flow

```
React → /api/upload
Flask → <ngrok>/api/upload
Colab stores the file
```

## 4.3 Mask Storage

```
<project-root>/masks/<animal>/predicted_mask_<slide>.png
```

## 4.4 Electron (if using desktop build)

* Handles `wsi://` URLs
* Generates `.tiff` previews via Sharp
* Provides IPC for project root + filesystem ops

---

# 5. CRITICAL — Validation & Test Commands (curl)

These are **mandatory** for verifying each layer.

## 5.1 Test Local Flask

```bash
curl http://localhost:5000/api/hello
```

Expected:

```json
{"message": "Hello from LOCAL Flask!"}
```

## 5.2 Test Ngrok → Colab

```bash
curl https://<ngrok-id>.ngrok-free.dev/api/hello
```

If Basic Auth enabled:

```bash
curl -u <user>:<password> https://<ngrok-id>.ngrok-free.dev/api/hello
```

Expected:

```json
{"message": "Hello from Colab backend!"}
```

## 5.3 Test Flask → Ngrok → Colab End-to-End

```bash
curl -X POST http://localhost:5000/api/segment \
     -H "Content-Type: application/json" \
     -d '{"animal": "test-animal", "slide_name": "example-slide"}'
```

Expected:

```json
{
  "status": "success",
  "maskUrl": "http://localhost:5000/files/masks/..."
}
```

If this works, the entire chain is verified.

---

# 6. File Structure Expectations

```
backend/
  app.py
  project_config.json
  masks/
    <animal>/
       predicted_mask_<slide>.png
frontend/
  src/
  vite.config.js
```

If Electron:

```
electron/main.cjs
electron/preload.cjs
```

---

# 7. Operational Notes

### When ngrok URL changes

You **must update**:

```
COLAB_BASE_URL
COLAB_UPLOAD_URL
COLAB_SEGMENT_URL
```

inside `backend/app.py`.

### When restarting Colab runtime

* Ngrok must be reinitialized
* FlashAttention may require reinstall
* Flask server must be restarted
* Local backend may require project root reset

---

# 8. Common Failure Modes & Fixes

### ❌ Local Flask works, but segmentation fails

Cause: Wrong ngrok URL or expired tunnel.
Fix: Update URLs in backend.

### ❌ Colab returns non‑JSON

Cause: Model crashed or server restarted.
Fix: Restart Colab kernel, restart server.

### ❌ Mask not found locally

Cause: Colab path changed or download failed.
Fix: Check `/val_stitched/...` folder in Colab.

### ❌ UI cannot display masks

Cause: Missing cross-origin headers.
Fix: Local Flask already includes required CORS rules.

---

# 9. Maintenance Responsibilities

### Frontend Engineer

* Maintain UI/API integration
* Manage IPC (if Electron)
* Update project root workflows

### Backend Engineer

* Maintain `app.py`
* Ensure ngrok authentication
* Validate Colab forwarding
* Manage mask storage + cleanup

### DevOps / Infra

* Ensure ngrok tokens
* Ensure Colab resources available
* Provide monitoring if extended

---

# 10. Future Work (Recommended Improvements)

The current full‑stack pipeline is stable and fully functional, but several enhancements can significantly improve usability, reliability, and performance.

## 10.1 Smoother & More Accurate Progress Reporting

* Current progress jumps abruptly from **0 → 100** when Colab finishes.
* Future implementation should:

  * Add **incremental progress states** from the model
  * Expose progress via websocket or polling endpoint
  * Provide per‑patch or per‑tile progress updates
  * Show status: *loading model → preprocessing → inference → stitching → mask ready*

## 10.2 Caching Improvements

* Cache masks locally to avoid re-running inference
* Cache previews for TIFFs instead of regenerating on every access
* Optional: hash WSI files to detect unchanged images
* Add backend cache expiration settings

## 10.3 More Consistent Path + Session Management

* Improve normalization of Windows vs Unix paths
* Persist session-specific directories
* Support automatic project recovery on restart
* Add auto-save
* Clean Data should clean val and masks instead of just the .json
* Currently, the application still loads the mock data when it launches. This mock data was originally included to demonstrate the expected user experience before we had enough real training data to achieve better model accuracy. As a result, when the app starts, you will still see the mock entries (for example, "Animal A"). Manual segment creation is no longer supported with the mock data session (due to a changed in naming convention which does not handle spaces in animal's names --this is highlighted below as a future consideration), but the session can be cleared to begin a real workflow.

The DEMO in the ressources page https://drive.google.com/file/d/1LQFJehma8vOQZQVR9W0BTGvbQ_CqLWYd/view showcases a full real workflow that can be performed with the application

Once the model is in a satisfactory state, we recommend removing the mock data entirely and having the application launch directly into the session dialog (instead of the current explorer view) so the user can also decide to load an existing project instead of just creating a new one. 
## 10.4 ImageJ / Metrics Software Integration

The architecture already supports:

* Exporting masks
* Exporting CSV and Excel summaries

Future additions:

* One-click **Send to ImageJ** functionality
* Built-in ROI measurement tools
* Summary statistics (area, count, density, classification ratios)
* Plugin-based metrics engine

## 10.5 Expanded Use Cases

Add workflows for:

* Batch QC tools
* Semi-automatic annotation + correction
* Mask comparison (model vs manual)
* Automated QA pipeline for new scans

## 10.6 Edge Case Handling

Improve robustness for:

* Missing files
* Corrupted TIFFs
* Slow ngrok tunnels
* Partial Colab crashes
* Mask download failures
* Inconsistent animal/slide naming
* _preview.png generation in restore sessions (generates _preview.png but does not detect it unless reloaded)
* Prompting to select a folder when launching the app would be better than prompting the direct session window
* Caching

## 10.7 Quality of Life Improvements

* Better UI feedback during long tasks
* Session autosave
* Faster directory scanning
* Clearer progress messages
* Once deployed, each session/model inference should be independent, so no need to manually clear folders to avoid conflicting slide names
* Address flickering when changing view modes

## 10.8 Architecture for Long-Term Scaling

* Migrate from Colab to persistent GPU backend (GCP or AWS)
* Multi-user project handling
* Asynchronous task queue (Celery/Redis)

---

# 11. Final Notes

This document fully describes:

* How to run every component
* How each layer communicates
* How to test and validate the system
* How to maintain the system over time

