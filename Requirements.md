# Aortic Sinus Image Segmentation System
## General Goal

### Elicit requirements for an AI-based Whole Slide Image (WSI) analysis system – UI

**Meeting Duration:** 60 minutes

**Participants:**

* Researchers / End-users: Dominique Bouchier (MSc Candidate)
* * Supervisor: Dr. Mireille Ouimet, PhD

* * Role of Novel Candidate Lipophagy Regulators in Macrophages


* Software Developers / Students: Nick, Omar, Carolina

## 1. Understanding the Current Workflow
### Current Process

Manual segmentation is performed using Fiji (ImageJ).

### Typical workflow:

* Open image files (TIFF or SDF-converted).

* Trace plaque outlines within valve regions.

* Measure area, mean, median, and related metrics.

* Export or record data manually.

### Extracted Metrics

* Pixel size maintained to calculate µm² accurately.

* Fiji’s M shortcut used to generate plaque measurements.

### Pain Points

* Highly time-consuming (~30 hours per animal × 10 animals).

* Parameters not saved between sessions.

* No automation for measurements or exports.

## 2. Desired User Interface and Layout
### Main Screen Expectations

* Interface inspired by Zen app:

* * Open multiple WSIs simultaneously.

* * Display sections for uploaded and processed images.

* * Allow rapid result review (validation of AI segmentation).

### Visualization Features

* Show results as:

* * Overlay masks

* * Contour outlines

* * Color-coded regions

* Option to toggle between:

* * Mask view and ROI outline view

* Each plaque labeled numerically (Plaque 1, Plaque 2, etc.)

* Maintain consistent numbering across slides from the same animal.

### Usability Enhancements

* Avoid requiring users to close each processed image manually.

* Save session parameters automatically for reusability.

* Support multiple images per animal with organized folders.

## 3. Interactions and Controls
### Expected User Interactions

* Zoom, pan, and mask transparency sliders.

* Drag-and-drop functionality to reorder plaques.

* Add Area and Remove Area tools for manual corrections.

* Cleanup button for refinement.

* Undo/Redo support for edits.

* Hotkeys and mouse shortcuts for navigation.

* Real-time updates to segmentation view when edits are made.

### Familiarity Note

* Users are accustomed to Fiji-like controls.
* * Replicate similar interaction patterns where possible (Add/Remove tools, hotkeys).

## 4. Data Input and Output
### Input

* Supported file formats:

* * TIFF

* * SDF (Scanscope Virtual)

* * (Future) DICOM and NIfTI

* Each file may include multiple image layers or resolutions.

* Must support batch processing (multiple scans simultaneously).

### Output

* Labeled mask images and quantitative data (area, volume).

* Export options:

* * CSV/Excel reports

* * One sheet per animal, with a summary sheet for all.

* Include numeric summaries:

* * Plaque area per slice

* * Total volume

* * Necrotic core size

### Key Metric

* Plaque Area (µm²) — primary measurement for MVP (Minimum Viable Product).

## 5. User Roles and Collaboration
### Platform Preferences

* Desktop application preferred for performance and reliability.

* Web version optional (for data sharing or collaborative review).

### Multi-User Scenarios

* Multiple researchers may use the software.

* No strict requirement for individual edit tracking.

* Optional: logging edits in a CSV or Excel session record.

## 6. Feedback and Notifications
### Confidence and Error Indicators

* Display AI confidence or uncertainty metrics.

* Flag low-confidence regions with a red exclamation mark (!).

### Alerts and Validation

* Notify users if segmentation results are inconsistent or missing.

* Enable filtering to review low-confidence results quickly.

## 7. Example Scenarios / User Stories
### User Stories

* As a researcher, I want to open several WSIs from one animal and segment plaques consistently.

* As a user, I want to validate AI masks and correct errors quickly.

* As a researcher, I want to export results (area, plaque count) to Excel with one sheet per animal.

* As a user, I want to minimize clicks — create folders, save masks, and export results easily.

* As a collaborator, I want to review results without rerunning the model.

* As a supervisor, I want consistent processing across all slides for comparability.

## 8. Non-Functional Requirements

### Performance

* Must efficiently handle large WSI files (gig

### Compatibility

* Designed for Windows 10+ desktop systems.

### Maintainability

* Modular structure to support easy updates (e.g., adding tools, macros, or models).

## 9. Future Considerations

* Explore Fiji macros and Zen features to refine UX design.

* Assess web deployment feasibility for collaboration.

* Integrate batch processing with the Prov-GigaPath_HRSeg backend.

* Add confidence and uncertainty overlays for interpretability.

* Ensure that non-responder mice (no plaques) produce no segmentation output.