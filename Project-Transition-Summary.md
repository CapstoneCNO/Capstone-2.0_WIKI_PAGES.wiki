# Project Transition Summary — Winter 2025 → Fall 2025 (Capstone 2.0)

This document clarifies the transition between our **initial Winter 2025 capstone project** and our **current Fall 2025 Capstone 2.0 project**, including why the shift occurred, how the repository structure reflects this change, and where to find all relevant documentation and code.

---

# Why the Project Changed

Our capstone originally began in **Winter 2025** under the supervision of **Dr. Christopher Sun**.  
During the Fall term, due to **changes in lab priorities**, our client suggested the transition to a different project better aligned with ongoing research needs.

Approval was granted by **Miguel Garzón** on **March 30, 2025**.  
The new project is still directly under the supervision of **Dr. Christopher Sun**, with additional collaborator: **Dr. Mireille Ouimet**, University of Ottawa Heart Institute.

While both projects share a **common AI pipeline structure**—  
✔ an image →  
✔ processed by a model →  
✔ producing a segmentation—  
the **clinical focus, datasets, models, and UI requirements** differed enough that a **full restart** was necessary.

---

# Repository Structure & Purpose

The GitHub organization now contains several repositories, each corresponding to a distinct stage or branch of the project:

## **1. `Capstone` (Public — Winter 2025 Project)**  
This repo contains:

- The **original Winter 2025 project codebase**
- A Visual Language Model (VLM) pipeline focusing on **radiation therapy dose prediction**
- Desktop & web-based PoC (Proof of Concept)
- Patient-management + chatbot-assisted upload PoC

This aligns with the original project:

### **Project Title (Before Transition)**  
**Optimizing Radiation Therapy Using Visual Language Models (VLMs)**  
Enhancing precision and usability in cancer radiation planning using VLMs such as UNet and Cascade for dose prediction.

### **Winter 2025 Deliverable Summary**  
As of April 4, 2025, the Proof of Concept included:

- Landing page integrated with patient management
- Add/view patient flows
- Chatbot-assisted scan upload
- Real-time dose prediction
- Patient history retrieval using cached model outputs

This repo remains available for reference but is **no longer under active development**.

---

## **2. `Secondary_repo` (Private — Experimental Models for Winter 2025 Project)**  
This repository holds:

- Side experiments for the Winter project  
- Alternative ML models  
- Test scripts and exploratory notebooks  
- Auxiliary code not included in final deliverables

---

## **3. `Capstone-2.0_SOURCE_CODE` (Private — Fall 2025 Project)**  
This is the **main repository for our final capstone project**.

It contains:

- The full **pipeline for WSI segmentation**  
- Backend (Flask), Frontend (React/Vite), Electron Desktop wrapper  
- Integration with **Prov-GigaPath_HRSeg**  
- All inference, tiling, stitching, and visualization logic  
- Updated production-ready codebase

This repo is **private** due to dataset restrictions and sensitive development materials.

---

## **4. `Capstone-2.0_WIKI_PAGES` (Public — Documentation Hub)**  
Because GitHub wikis **cannot be enabled on private repos**, we created this standalone repo to host:

- Complete documentation for the Capstone 2.0 project  
- Installation guides  
- Model architecture summaries  
- Tiling/stitching pipeline explanations  
- UI/UX documentation  
- Final project report sections  
- etc. 
---

# Project Details Before & After the Transition

Below is a clear summary of how the focus changed.

---

## **BEFORE (Winter 2025 Project)**  
### **Project Title**  
**Optimizing Radiation Therapy Using Visual Language Models (VLMs)**

### **Overview**  
Develop a hybrid desktop/web application to improve:

- Cancer radiation therapy planning  
- Dose prediction  
- Extracardiac findings detection (if data available)  

The system used:

- Visual Language Models (UNET, Cascade, etc.)  
- Real-time clinician support  
- Offline-first UX for clinical environments  
- Uncertainty estimation  
- Treatment-plan visualization tools  

PoC delivered: patient management UI, scan upload with chatbot, dose prediction prototype, history loading.

---

## **AFTER (Fall 2025 – Final Project)**  
### **Project Title**  
**AI-Driven Atherosclerosis Plaque Segmentation**

### **Overview**  
Design and implementation of an **AI-powered segmentation system** for **atherosclerotic plaque regions** in whole-slide histology images (WSIs), supporting cardiovascular research at the University of Ottawa Heart Institute.

Core components:

- **Prov-GigaPath_HRSeg** for tiling, inference, and stitching  
- Fully redesigned **React + TypeScript + Flask + Electron** application  
- Real-time ROI overlay visualization  
- WSI upload, segmentation, validation, and export  
- High-speed tiling + GPU inference  
- Optimized for pathology workflows  

This required:

- Training a **new ML segmentation model**  
- Rebuilding the UI from scratch  
- Re-engineering the backend to support large WSI data  
- Integrating domain-specific logic for plaque identification  
- Implementing a desktop pipeline suitable for clinical research labs  

The client is **very satisfied** with the final results.

---

# Summary

| Aspect | Winter 2025 Project | Fall 2025 Final Project |
|--------|----------------------|---------------------------|
| **Client** | Dr. Christopher Sun | Dr. Christopher Sun |
| **Focus** | Radiation therapy dose prediction | Atherosclerotic plaque segmentation |
| **Data Type** | Standard medical scans | Whole-slide images (WSI) |
| **Model** | VLM-based UNET/Cascade models | HRSeg (GigaPath) |
| **UI** | Patient portal + chatbot | Research/clinical WSI desktop app |
| **Repos** | `Capstone`, `Secondary_repo` | `Capstone-2.0_SOURCE_CODE`, `Capstone-2.0_WIKI_PAGES` |
| **Status** | Archived / for reference | Active & final |

---

# Where to Find Everything

### **Winter 2025 Work**
- `Capstone` — main repo  
- `Secondary_repo` — experimental work  

### **Fall 2025 Final Project**
- `Capstone-2.0_SOURCE_CODE` — private source code  
- `Capstone-2.0_WIKI_PAGES` — public documentation hub  

If you have any questions or need access to any repo, feel free to reach out.

---

# Contact
If clarification is needed regarding documentation, repos, or project evolution, please reach out to the Project Manager: Carolina González G. (agonz024@uottawa.ca)

