# **WSI Plaque Analysis Platform — User Manual**
---

# **1. Introduction**

The **WSI Plaque Analysis Platform** is a desktop application designed to support research workflows involving whole-slide image (WSI) segmentation using the HRSeg/GigaPath-based backend. It enables researchers to:

- Create organized research projects  
- Manage animals and corresponding tissue slides  
- Upload WSI `.tif` files  
- Run segmentation (single or batch)  
- Visualize and edit segmentation masks  
- Save and reload entire project sessions  

This manual explains how to use every stable feature of the application as of 30/11/2025. All the actions can be visualized in the DEMO video: 
https://github.com/CapstoneCNO/Capstone-2.0_WIKI_PAGES/wiki/Ressources#demo

---

# **2. Launching the Application**

1. Run the application using:
   ```
   npm run dev
   ```
   (Electron launches automatically after the frontend loads.)

2. The application opens with the **Session Window**, where you can:
   - **Create New Project**
   - **Load Existing Project**

---

# **3. Creating a New Project**

1. Click **Create New Project**
2. You will be prompted to **select a folder** on your computer  
   * This folder becomes the root directory for your project session.
3. After selecting a location, click **Create Project**
4. You will now enter the **Project Dashboard**

Each project contains:
- Project settings  
- List of animals  
- Their slides  
- Segmentation outputs and edited masks  
- Session metadata  

---

# **4. Selecting the Segmentation Model**

After project creation, you must choose which segmentation model to use.

1. Navigate to the **Model Selection Panel**
2. Pick a model (e.g., HRSeg)
3. The model becomes active for:
   - Single-segmentation  
   - Batch segmentation  

---

# **5. Creating Animals**

Each animal represents one experimental subject.

To create an animal:
1. Click **Add Animal**
2. Enter:
   - **Animal Name**
   - **Species** (optional)
   - **Comments or Notes** (optional)

3. Click **Create**
---

# **6. Adding Whole Slide Images (WSIs)**

Animals contain their associated slides.

To add slides:

1. Select an animal  
2. Click **Upload Images**  
3. Select one or more `.tif` WSI files  
4. The slides appear under the animal

Notes:
- `.tif` is currently the only accepted file format  
- The system automatically generates thumbnails  
- Multiple images may be uploaded at once  
- You can modify the order of the slides by dragging them

---

# **7. Running Segmentation**

Segmentation can be done **one image at a time** or **in batch**.

---

## **Single Segmentation**
1. Click the desired slide  
3. Press **Segment Image**

---

## **Batch Segmentation**
1. Select multiple slides (Ctrl+Click or Shift+Click)
2. Click **Batch Segmentation**

The system sends the slides to the backend and retrieves:
- Original image  
- Segmentation mask   

---

# **8. Visualizing Results**

After segmentation, you can visualize slides in:

---

## **Single-View Mode**
Displays:

- **Original Slide**
- **Mask**
- **Segmented Image (Overlay)**

With a sidebar allowing:
- Opacity adjustments  
- Mask visibility  
- Switching views  

---

## **Multi-View Mode**
Shows **up to 4 slides side-by-side**.

Useful for:
- Comparing animals  
- Reviewing multiple plaque regions  

---

# **9. Editing Masks**

If the segmentation needs adjustments:

1. Select a slide 
2. Go to Segmented View Mode
3. Click **Edit Mask**  
4. Use the editing tools to:
   - **Add to mask**
   - **Remove from mask**

After editing:
- The **Adjusted Mask** is generated  
- You can view both the original and adjusted masks  

---

# **10. Saving the Project Session**

At any time, go to:

### **Session → Save Session**

This saves:
- All animals  
- Metadata  
- Slides  
- Masks  
- Edits  
- Project configuration  

You may close the app after saving.

---

# *11. Loading an Existing Project**

On startup, choose:

### **Load Project**

Then navigate to the stored project folder and select the session.json file
All data loads automatically, including:

- Animals  
- Slides  
- Segmentations  
- Edited masks  

---

# **12. Metrics (Not Yet Implemented)**

Metrics extraction (area, pixel counts, plaque quantification, etc.) was **not part of the client’s priority** for Fall 2025.

However:

- The software architecture **already supports integration modules**  
- Data structures for exporting metrics (CSV, Excel) are in place  
- A future team or user can easily implement quantitative tools  

---

# **13. Summary of Current Functional Features**

| Feature | Status |
|--------|--------|
| Project Creation | ✅ |
| Project Loading | ✅ |
| Model Selection | ✅ |
| Animal Management | ✅ |
| WSI Upload (.tif) | ✅ |
| Slide Ordering | ✅ |
| Single Segmentation | ✅ |
| Batch Segmentation | ✅ |
| Multi-View Visualization | ✅ |
| Mask Editing | ✅ |
| Save Session | ✅ |
| Load Session | ✅ |
| Metrics Extraction | ❌ Not implemented |


