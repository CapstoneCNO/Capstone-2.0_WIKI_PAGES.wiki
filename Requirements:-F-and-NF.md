# Functional Requirements

* The system must allow users to interact with at least one deep learning segmentation model for plaque identification.

* The system must allow researchers to load a whole-slide image (WSI) in less than 20 seconds.

* The system must perform AI-based segmentation and display results in under 1 minute for typical WSI sizes.

* The system must allow users to manually correct AI output using at least two editing tools (Add Area, Remove Area).

* The system must update the segmentation mask in real time when edits are applied.

* The system must allow users to view overlays, contours, or color masks of segmentation results.

* The system must enable zoom, pan, and transparency control within the image viewer.

* The system must support batch processing of multiple WSI files simultaneously.

* The system must allow researchers to label plaques numerically (e.g., Plaque 1, Plaque 2, Plaque 3).

* The system must allow users to export quantitative data (e.g., plaque area, necrotic core size, total volume) in CSV or Excel format.

* The system must automatically organize results by animal ID, creating one folder per animal and a summary file.

* The system must allow users to undo and redo edits with a maximum response time of 2 seconds per operation.

* The system must provide hotkeys or mouse shortcuts for faster annotation and navigation.

* The system must display low-confidence segmentations with a red exclamation mark or similar visual cue.

* The system must allow users to filter or review low-confidence results.

* The system must provide real-time status feedback (e.g., loading bar or progress indicator) during inference or batch processing.

* The system must be deployable both as a desktop and web application, maintaining full functionality in both environments.

* The system must allow users to load, save, and reopen projects without data loss.

* The system must support at least two roles — Researcher and Supervisor — with different access permissions.

* The system must allow users to generate and export summary reports containing at least five metrics per animal (e.g., plaque count, mean area, total area, necrotic core percentage, and confidence average).

# Non-Functional Requirements

* The system must process and display whole-slide images up to 2 GB without crashing.

* The system must reduce segmentation time by at least 70% compared to manual Fiji workflows.

* The AI model’s plaque detection must achieve ≥ 90% accuracy compared to expert manual annotations.

* The system must store all exported data in a structured, non-proprietary format (CSV, XLSX, or JSON).

* All image and result data must be encrypted at rest and in transit, complying with HIPAA and PIPEDA standards.

* The system interface must remain responsive (< 200 ms UI latency) while navigating large images.

* 95% of segmentation and export operations must complete within 60 seconds.

* The system must allowThe system must process and display whole-slide images up to 2 GB without crashing.

* The system must reduce segmentation time by at least 70% compared to manual Fiji workflows.

* The AI model’s plaque detection must achieve ≥ 90% accuracy compared to expert manual annotations.

* The system must store all exported data in a structured, non-proprietary format (CSV, XLSX, or JSON).

* All image and result data must be encrypted at rest and in transit, complying with HIPAA and PIPEDA standards.

* The system interface must remain responsive (< 200 ms UI latency) while navigating large images.

* 95% of segmentation and export operations must complete within 60 seconds.

* The system must allow error recovery and resume interrupted batch processing without reloading all files.

* The system must be compatible with Windows 10+ and recommended for 8 GB RAM or higher.

* The user interface must support at least English and French.

* The system must maintain consistent plaque numbering and area computation across sessions with 100% reproducibility.

* The system must log all operations (load, segmentat error recovery and resume interrupted batch processing without reloading all files.

* The system must be compatible with Windows 10+ and recommended for 8 GB RAM or higher.

* The user interface must support at least English and French.

* The system must maintain consistent plaque numbering and area computation across sessions with 100% reproducibility.

* The system must log all operations (load, segmentation, edit, export) for audit or reproducibility purposes.