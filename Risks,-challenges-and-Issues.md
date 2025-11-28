# FRONTEND

- Was able to load .tif but tif was not being display, had to convert to png only for diaply while still saving the original .tif

- “Electron API not available”
 the app was being launched with npm run dev, which only runs the Vite development server in a normal browser. That means Electron wasn’t actually running, so your preload script never executed and the bridge (window.electron.saveProject) didn’t exist.
Then, when you tried to start Electron, you got another error — “require is not defined in ES module scope”. This happened because your project’s package.json was set to "type": "module", which tells Node to treat all .js files as ES modules. However, your Electron files (main.js and preload.js) were written using the older CommonJS syntax (require, module.exports), so Node refused to run them.
The solution was to rename your Electron files from .js to .cjs, and update your package.json so the main entry points to "electron/main.cjs". That change tells Node to treat those files as CommonJS, which makes require() work again.
Once you did that and ran npm run dev, Electron started properly. It loaded your React app inside an Electron window, ran the preload script, and exposed window.electron.saveProject() to the renderer process. That means your automatic save feature now works as intended — available only when the app is running through Electron, not in a regular browser.
In short:

The browser version couldn’t access the file system, so the Electron API wasn’t available.

The “require” error happened because of a mismatch between ES modules and CommonJS.

Renaming the Electron files to .cjs and updating the package.json fixed everything.

Now, when you run npm run dev, both Vite and Electron start together, the bridge loads, and auto-save works perfectly.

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

### Model version 2.0 struggles to learn
  This new code came in very late, so there are still improvements to be made.
