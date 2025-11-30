# System Design Overview

This document provides a full system design description of the Whole Slide Image (WSI) Segmentation Application, now updated to incorporate the real Flask backend implementation, Electron main-process architecture, ngrok tunneling, custom protocol handling, and IPC flows.

---

## 1. High-Level Architecture

The system is a hybrid local–remote pipeline that blends a desktop Electron application with a Python/Flask backend that may run locally or inside a remote Colab notebook accessed through **ngrok**.

### **Core Components**

* **Frontend:** Electron + React + TypeScript
* **Backend:** Flask + Python model inference via Colab
* **Communication Methods:** IPC (Electron), REST APIs (Flask), ngrok tunnel forwarding
* **File/Path Handling:** Local filesystem via project root
* **Custom Protocols:** `wsi://` for TIFF/PNG image access in Electron

---

## 2. Frontend Architecture (Electron + React + TypeScript)

The user interacts with the application through a desktop UI powered by React and packaged via Electron.

### **2.1 Responsibilities**

* Display WSI images, segmentation masks, and previews
* Select project root directories
* Save project metadata and derived mask files
* Submit segmentation requests (both single and batch)

### **2.2 Electron Main Process Roles**

The Electron main process handles OS-level operations:

* File system reads/writes
* Directory selection dialogs
* Loading UI windows
* Managing `wsi://` protocol
* IPC channels for secure communication with the UI

### **2.3 Custom `wsi://` Protocol**

The protocol resolves local images safely inside Electron:

* Converts `.tif/.tiff` to preview PNGs on the fly using **Sharp**
* Serves `.png` masks and adjusted images directly
* Ensures all paths resolve relative to **CURRENT_PROJECT_ROOT**

Example behaviors:

* `wsi://slides/brain_01.tiff` → generates/returns `brain_01_preview.png`
* `wsi://masks/animal1/predicted_mask_x.png` → returns PNG mask

### **2.4 IPC Channels Implemented**

* `set-project-root` – store selected project root
* `get-project-root` – return current project directory
* `select-directory` – let user pick a folder
* `save-project` – write files into project directory
* `read-file-as-base64` – read local images for React canvas drawing

---

## 3. Backend Architecture (Flask)

The backend coordinates segmentation, mask forwarding, Colab communication, and CORS settings.

### **3.1 Backend Responsibilities**

* Forward API requests to the Colab inference server
* Authenticate requests via ngrok basic auth
* Manage project root persistence (`project_config.json`)
* Download segmentation masks and write them into local filesystem
* Serve masks via `GET /files/masks/...` with cross-origin permissions
* Forward uploads to Colab

### **3.2 Key Endpoints**

#### **`POST /api/set-project-root`**

Stores project root path and persists it across runs.

#### **`POST /api/segment`**

* Accepts `{ animal, slide_name }`
* Forwards request to Colab `COLAB_SEGMENT_URL`
* Downloads mask from Colab
* Returns:

```json
{
  "status": "success",
  "maskUrl": "http://localhost:5000/files/masks/<animal>/<mask>.png"
}
```

#### **`POST /api/segment/batch`**

Processes an array of image jobs sequentially:

* Forwards each request
* Downloads masks
* Returns results indexed by input ID

#### **`POST /api/upload`**

Uploads a selected WSI image to Colab storage.

#### **`GET /files/masks/<animal>/<filename>`**

Serves local masks with CORS + COEP/CORP headers to allow React canvas rendering.

---

## 4. Colab Remote Processing (ngrok Tunnel)

The system relies on ngrok to connect the local backend to a remote Colab notebook.

### **4.1 Tunnel Security**

* Basic Auth credentials: `NGROK_USER` and `NGROK_PASS`
* All requests forwarded with `auth=AUTH`

### **4.2 Remote API Layout**

* `COLAB_UPLOAD_URL = <ngrok>/api/upload`
* `COLAB_SEGMENT_URL = <ngrok>/api/segment`

### **4.3 Mask Retrieval via Colab File Server**

Masks stored at:

```
<ngrok-url>/val_stitched/<animal>/predicted_mask_<slide>.png
```

Flask downloads these into:

```
<project-root>/masks/<animal>/predicted_mask_<slide>.png
```

---

## 5. File System Structure

The project directory contains:

```
<project-root>/
   masks/
      <animal>/
         predicted_mask_<slide>.png

   project_config.json
```

This ensures:

* Mask caching
* Local-only access to masks for performance
* Stable references for Electron’s custom protocol

---

## 6. End-to-End Workflow

### **6.1 Single Image Segmentation Flow**

```
User (React UI)
    → IPC → Electron main
        → REST → Local Flask backend
            → requests.post → Colab API
                → model inference
                → Colab stores mask
            → Flask downloads mask
            → Flask serves mask URL
        → React displays segmentation
```

### **6.2 TIFF Rendering Flow**

```
wsi://my_slide.tiff
    → Electron protocol handler
        → Convert to PNG preview (Sharp)
        → Return preview to renderer
```

### **6.3 Mask Rendering Flow**

```
wsi://masks/<animal>/<mask>.png
    → Map to <project-root>/masks/<animal>/<mask>.png
    → Returned to UI
```

---

## 7. Extended System Diagram

```
+------------------------+     IPC/HTTP     +-----------------------+
| Electron Frontend      | <--------------> | Local Flask Backend   |
| (React + TypeScript)   |                  | (mask mgmt + forwarding)
+-----------+------------+                  +-----------+-----------+
            |                                           |
            | wsi:// protocol                           | ngrok HTTPS tunnel
            v                                           v
+-------------------------+                 +------------------------+
| Local File System       | <------------- | Colab Inference Server |
| (TIFFs, Masks, Config)  |   Downloads    |  (Segmentation Model)  |
+-------------------------+                 +------------------------+
```

---

## 8. Security Considerations

* ngrok tunnel protected with basic auth
* CORS explicitly allowed for mask retrieval
* No direct filesystem exposure via HTTP (strict mask pathing)
* Electron context isolation enabled for preload scripts
* No Node.js access in renderer

---

## 9. Future Improvements

* WebSocket-based job progress
* Parallel batch processing
* GPU-accelerated local inference
* Signed URLs for remote mask access
* Full async queueing system in Colab/Flask

---

## 10. Summary

This system design section describes a sophisticated hybrid architecture blending Electron/React for UI, Flask for orchestration, and a remote Colab for ML inference via ngrok tunneling. It includes custom protocol handling for whole-slide images, secure forwarding, mask storage, IPC-based project management, and a robust local file structure that enables high-performance segmentation workflows.
