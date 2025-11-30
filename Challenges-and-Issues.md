# Frontend Development Notes & Issue Resolutions

-----------------------------------------------------------------------

## 1. TIFF Image Display Issue

### Problem

The application correctly loaded `.tif` Whole Slide Images (WSIs), but
**the images could not be displayed in the browser or in Electron
Canvas**. This occurs because:

-   Browsers do **not** natively support multi-channel, pyramid, or
    high-bit-depth TIFFs.
-   Canvas elements also cannot rasterize these formats directly.
-   Libraries such as HTML `<img>` and `<canvas>` expect `.png` or
    `.jpeg` formats.

### Solution

A two-path handling system was implemented:

1.  **Keep the original `.tif` exactly as uploaded**
    -   Required for segmentation, model inference, and future analysis.
2.  **Generate a `.png` preview only for display purposes**
    -   Lightweight and universally supported in React + Electron.
    -   Does not modify original medical data.

### Result

-   The application now shows an accurate preview for users.\
-   The TIFF file remains intact.\
-   Performance and compatibility improved significantly.

------------------------------------------------------------------------

## 2. Electron API Not Available (`window.electron` undefined)

### Problem

Running the app with:

    npm run dev

launched **only the Vite dev server in a normal browser**, meaning:

-   Electron **did not start**
-   `preload.cjs` never executed
-   The IPC bridge was not created
-   `window.electron.saveProject()` was undefined

### Root Cause

Electron APIs **only exist inside Electron**, not in Chrome/Firefox.\
Since Vite was running alone, the renderer had no access to filesystem
operations.

### Solution

The development script was updated so that:

-   Vite starts,
-   Electron launches simultaneously,
-   Preload scripts run properly,
-   The secure IPC bridge becomes available.

### Result

All filesystem features (auto-save, project management, local storage
paths) now work correctly when the app is run through Electron.

------------------------------------------------------------------------

## 3. ES Modules vs. CommonJS Conflict (`require is not defined`)

### Problem

Electron threw the error:

> `require is not defined in ES module scope`

because the project had:

``` json
"type": "module"
```

in `package.json`, forcing Node to treat all `.js` files as **ES
modules**, but Electron's entry files used **CommonJS** syntax:

``` js
const { app, BrowserWindow } = require("electron");
```

### Solution

The Electron entry files were renamed:

-   `main.js → main.cjs`
-   `preload.js → preload.cjs`

And `package.json` was updated:

``` json
{
  "main": "electron/main.cjs"
}
```

### Result

-   Node now interprets these files as CommonJS\
-   `require()` is valid again\
-   Electron boots correctly\
-   Preload bridge exposes APIs without errors

------------------------------------------------------------------------

## 4. CORS Issue When Editing Output Masks

### Problem

When attempting to edit or update segmentation masks retrieved from the
backend, the browser raised **CORS (Cross-Origin Resource Sharing)**
errors. This happened because:

-   The backend server (Flask) and the frontend (Electron/Vite) were
    running on different ports.
-   Mask editing required **PUT/POST** operations.
-   These requests were blocked unless explicitly allowed by the
    backend.

### Fix

We updated the Flask backend to include proper CORS headers:

``` python
from flask_cors import CORS

CORS(app, resources={r"/*": {"origins": "*"}}, supports_credentials=True)
```

This ensures that:

-   The frontend can request masks,
-   Modify them,
-   And upload updates without cross-origin errors.

### Result

Mask editing tools now function correctly across the full pipeline.

------------------------------------------------------------------------

# Backend
## Remote Access to Local Flask Backend
### Overview

Google Colab cannot access a Flask API running on your local machine because localhost is not publicly reachable. To enable communication between Colab and your local backend, a secure public tunnel must be created.

### Problem

Flask runs on http://127.0.0.1:5000 (local only).

Google Colab runs in the cloud and cannot reach localhost.

Direct API calls from Colab to the local backend fail.

### Solution: Use ngrok

ngrok exposes your local Flask API through a public HTTPS URL, allowing external services (like Google Colab or Electron) to access it.

### Steps

Start Flask:

python app.py


Flask now listens on localhost:5000.

Start ngrok in a separate terminal:

ngrok http 5000


ngrok generates a public URL:

https://xxxx.ngrok-free.dev  →  http://localhost:5000


Use this URL in Colab:

requests.get("https://xxxx.ngrok-free.dev/api/hello")

How It Works (Logic Flow)
Google Colab
    ↓  HTTPS request
ngrok public URL
    ↓  forwarded HTTP request
Local Flask server @ localhost:5000
    ↓  JSON response
ngrok → Colab


ngrok acts as a reverse proxy and secure tunnel.

Colab successfully receives responses from the local Flask endpoints.

### Result

Endpoint:

@app.route("/api/hello")
def hello():
    return jsonify(message="Hello Colab - from local Flask!")

is now reachable directly from Google Colab through the ngrok URL.

## Errors because local Flask, ngrok, and Colab were not aligned.
### Issue 
ngrok was running locally AND in Colab, causing a conflict:

“endpoint already online”
This broke requests.

The local app.py forwarded segmentation to a dead/old ngrok URL, so Colab never received the /api/segment request.

Uploads worked but Colab printed nothing because the upload endpoint existed locally, not in Colab.

Electron app tried:

POST http://localhost:5000/api/segment → Flask → DEAD ngrok URL → 502

File paths had backslashes (Animal A\file) which caused mismatches.

### Solution
Synchronizing the three components:

Run ngrok ONLY on Colab, never locally.
→ Gives you one live URL.

Update app.py every time with the new ngrok URL.

COLAB_BASE_URL = "https://xxxx.ngrok-free.app"

Run local app.py so it forwards to Colab correctly.

Electron uploads correctly, because:
Electron → local Flask → Colab /api/upload.

Segmentation now works because:
Electron → local Flask /api/segment
→ local Flask → Colab /api/segment
→ Colab returns a valid JSON → Electron updates UI.

Folder names and filenames were normalized to prevent path errors.

# MODEL

### Google Colab Resource Limitations
  Google Colab, even with a Pro account, has limitations on the amount of compute resources available per month. This caused a blockage in our process, requiring us to adjust and explore alternative solutions.

### Environment for prov-gigapath
  The flash-attn wheels used in this project were compiled for a different cuda version than what was available to us on Google Colab. Compiling flash-attn is the alternative solution, but takes several hours and consumes all your Google Colab compute units. The solution is to find compiled wheels made for your cuda, python, and torch versions, it also has to match with some flags set in the environment. Finding a repo with the right release to install for our environment took a long time.

### Addressing the Image Resolution Issue
  To get the best results on such large images, we split the images into smaller tiles. We realized later in the process of improving the model that we used the wrong resolution for the tiles (2x scaled), making the model struggle to adapt.

### Stats provided by model training code not enough info
  The training code periodically (every 10 training epochs) outputs stats like training loss, validation loss, F1, mIoU and Accuracy. But there was no way to easily compare results or track progress, so we added stats tracking graphs.

### Hyperparameter grid search
  Since training already takes a long time, grid search takes a very long time. To address this, we try to use as few combinations of parameters as possible while still learning as much as possible. We used fewer combinations, but ran the grid search with new values multiple times to move towards better hyperparameters.

### Model version 2.0 seems to be overfitting more strongly
  This code is not ready yet and will be perfected later.
