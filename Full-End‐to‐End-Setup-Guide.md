# WSI Segmentation Demo --- Full End-to-End Setup Guide

This repository provides a complete pipeline for Whole Slide Image (WSI)
inference using:

-   **Google Colab** → Gigapath HRSeg segmentation backend\
-   **Ngrok (reserved domain + basic auth)** → private tunnel to Colab\
-   **Local Flask backend** → proxy API for the frontend\
-   **React + Vite frontend** → user interface for segmentation

This guide walks you through running the entire system end-to-end.

------------------------------------------------------------------------

# System Architecture Overview

    React (Vite) → Local Flask → Ngrok Tunnel → Colab Segmentation Server

-   The **React app** sends API requests to `http://localhost:5000`
-   The **local Flask backend** forwards requests
-   **Ngrok** exposes the Colab server securely
-   **Colab** performs segmentation and returns predictions

------------------------------------------------------------------------

# PART 1 --- Start the Segmentation API in Google Colab

Open:

**`Server_Notebook.ipynb`**

and follow the steps below.

------------------------------------------------------------------------

## 1. Mount Google Drive

``` python
from google.colab import drive
drive.mount('/content/drive')
```

------------------------------------------------------------------------

## 2. Add repo to Python path & install Flask

``` python
import sys
sys.path.append("/content/drive/MyDrive/prov-gigapath_HRSeg")

!pip install flask flask-cors
```

------------------------------------------------------------------------

## 3. Install Dependencies

If you see:

    WARNING: numpy was previously imported...
    You must restart the runtime.

* Click **Runtime → Restart runtime**\
* Re-run installation cells.

------------------------------------------------------------------------

## 4. Install libvips

``` bash
apt-get install -y libvips
```

------------------------------------------------------------------------

## 5. Install FlashAttention

Run the provided FlashAttention installation cell in the notebook.

------------------------------------------------------------------------

## 6. Configure Ngrok (token + reserved domain)

If you do not already have an NGROK account, sign up and get your token as well as your domain: https://dashboard.ngrok.com/login 

``` python
from pyngrok import ngrok

ngrok.set_auth_token("<YOUR_AUTH_TOKEN>")
```

If needed:

``` python
from pyngrok import ngrok
```

------------------------------------------------------------------------

## 7. Start the Colab Flask server (private tunnel)

Your notebook will produce something like:

    <NgrokTunnel: "https://xxxxxx.ngrok-free.dev" -> "http://localhost:5000">

Copy your Ngrok reserved domain:

### https://xxxxxx.ngrok-free.dev`

This is the public endpoint your **local Flask server will forward to**.

------------------------------------------------------------------------

# PART 2 --- Configure the Local Flask Backend

Open:

    backend/app.py

------------------------------------------------------------------------

## 1. Add your Ngrok reserved domain + basic auth

``` python
NGROK_URL = "https://xxxxxx.ngrok-free.dev"

NGROK_USER = "user"
NGROK_PASS = "password"
```

------------------------------------------------------------------------

## 2. Add a test route

``` python
@app.route("/api/hello")
def hello():
    return jsonify({"message": "Hello from LOCAL Flask!"})
```

------------------------------------------------------------------------

# PART 3 --- Run the Local Backend (Flask)

## 1. Activate your virtual environment

``` powershell
.\capstone\Scripts\activate
```

## 2. Navigate to backend

``` powershell
cd backend
```

## 3. Start backend

``` powershell
python app.py
```

You should see:

    🚀 Local backend running on port 5000...
    📡 Forwarding segmentation → https://xxxxxx.ngrok-free.dev/api/segment
    📡 Forwarding uploads     → https://xxxxxxx.ngrok-free.dev/api/upload

------------------------------------------------------------------------

# PART 4 --- Verify All Connections

## A. Test LOCAL backend (React → Flask)

Open browser → DevTools → Network → Send request to:

    /api/hello

or 

``` bash
curl http://localhost:5000/api/hello

``` 

Expected:

``` json
{"message": "Hello from LOCAL Flask!"}
```

------------------------------------------------------------------------

## B. Test NGROK → COLAB backend

``` bash
curl https://xxxxx.ngrok-free.dev/api/hello \
     -u user:password
```

Expected:

``` json
{"message":"Hello from Colab backend!"}
```

------------------------------------------------------------------------

# PART 5 --- Run Frontend (React + Vite)

Open another terminal: 

``` bash
npm run dev
```

Your full system is now connected:

### ✔ React

### ✔ Local Flask

### ✔ Ngrok (with reserved domain + auth)

### ✔ Colab Segmentation Server

------------------------------------------------------------------------

# DONE --- Full Pipeline Operational

**React → Flask → Ngrok → Colab → HRSeg WSI Segmentation Pipeline**

Ready for inference, testing, and integration.

Note: Clean your data folder regularly to avoid issues with two animals having the same slides, which in the experimental version, can interfere with the mapping and the pipeline could  fail
