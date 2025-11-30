# WSI Segmentation Demo — Full End-to-End Setup Guide

This repository contains the full pipeline for Whole Slide Image (WSI) inference using:

- **Google Colab** as the segmentation backend (Gigapath HRSeg)
- **Ngrok** to expose the Colab API to the public
- **Local Flask backend** as a proxy for the React app
- **React + Vite frontend** for the user-facing interface

This README provides the complete setup instructions to run the entire system from end to end.

---

# System Architecture Overview

**React (Vite) → Local Flask → Ngrok Tunnel → Colab Segmentation Server**

- Frontend sends requests to `http://localhost:5000`
- Flask forwards requests to Ngrok
- Ngrok forwards requests to the Colab server
- Colab runs segmentation and returns results back through the chain

---

# PART 1 — Start the Segmentation API in Google Colab

Open the notebook:  
**[Server_Notebook.ipynb](https://github.com/CapstoneCNO/Capstone-2.0_SOURCE_CODE/blob/main/backend/Server_Notebook.ipynb)**

Follow these steps:

## 1. Mount Google Drive

## 2. Add repository to Python path & install Flask

```python
import sys
sys.path.append("/content/drive/MyDrive/prov-gigapath_HRSeg")

!pip install flask flask-cors
```

## 3. Install Dependencies

If you see:

```
WARNING: numpy was previously imported...
You must restart the runtime.
```

* Click **Restart Runtime**  
* Re-run installation.

## 4. Install libvips

Run:

```
# Install libvips system library
```

## 5. Install FlashAttention wheels

Run the FlashAttention installation cell.

## 6. Configure Ngrok

```python
from pyngrok import ngrok
ngrok.set_auth_token("<YOUR_AUTH_TOKEN>")
```

If needed:

```python
from pyngrok import ngrok
```

## 7. Start the Colab Flask Server

You will see something like:

```
<NgrokTunnel: "https://your-ngrok-url.ngrok-free.dev" -> "http://localhost:5000">
```

Copy your Ngrok URL:

### `https://your-ngrok-url.ngrok-free.dev`

---

# PART 2 — Configure the Local Flask Backend

Edit:

```
backend/app.py
```

## 1. Add your Ngrok URL

```python
NGROK_URL = "https://your-ngrok-url.ngrok-free.dev"
```

## 2. Add a test route

```python
@app.route("/api/hello")
def hello():
    return jsonify({"message": "Hello from LOCAL Flask!"})
```

---

# PART 3 — Run the Local Backend (Flask)

## 1. Activate virtual environment

```powershell
.\capstone\Scriptsctivate
```

## 2. Navigate to backend folder

```powershell
cd backend
```

## 3. Start backend

```powershell
python app.py
```

Expected output:

```
🚀 Local backend running on port 5000...
📡 Forwarding segmentation → https://your-ngrok-url.ngrok-free.dev/api/segment
📡 Forwarding uploads     → https://your-ngrok-url.ngrok-free.dev/api/upload
```

---

# PART 4 — Verify Everything

## A. Verify LOCAL backend (React → Local Flask)

Open DevTools → Network → `/api/hello`

Expected:

```json
{ "message": "Hello from LOCAL Flask!" }
```

## B. Verify NGROK → COLAB backend via curl

```cmd
curl https://your-ngrok-url.ngrok-free.dev/api/hello
```

Expected:

```json
{"message":"Hello from Colab backend!"}
```

---

# PART 5 — Run Frontend (React + Vite)

```powershell
npm run dev
```

Your full pipeline is now active:

**React → Local Flask → Ngrok → Colab Segmentation Server**

---

# DONE — All connections verified!


