# Lessons Learned

## 1. Compute Constraints & Google Colab Realities

Google Colab provides powerful GPUs like the A100, but:

- Colab needs **compute units** to run.
- Time on powerful GPUs is limited.
- Sessions disconnect randomly.
- Experiments can unexpectedly stop.

**Lesson:** Colab is convenient but unstable for long ML workflows. Plan runs carefully and checkpoint aggressively.


## 2. Experimental Server Setups Are Challenging

Our pipeline involved:

Electron → Local Flask → Ngrok → Google Colab → Model → Back to Flask → Electron

This caused issues such as:

- Running ngrok in two places (Colab + local) causing “endpoint already online.”
- Flask forwarding to dead ngrok URLs.
- 502 errors due to multi-hop failures.
- File path mismatches.

**Lesson:** Multi-layer experimental setups are fragile. Log everything and simplify whenever possible.

## 3. MLflow Instead of Google Drive for Experiment Tracking

We originally tracked hyperparameters and results inside Google Docs. This was messy and error-prone.

Switching to **MLflow** gave us:

- Automatic logging of metrics and parameters.
- Easy comparison of runs.
- Better reproducibility.
- Clearer insights into what was working.

**Lesson:** Proper experiment tracking is essential once model complexity increases.


## 4. Importance of Data Validation & Preprocessing

Small preprocessing mistakes can break a model without obvious symptoms.

For example:

- We tiled images at **2× the correct resolution**, causing performance to drop.
- WSIs require strict handling due to size and pyramid structure.
- The dataset is small, making consistency even more critical.

**Lesson:** Validate tile size, data transformations, and visual samples before training. Data issues silently ruin accuracy.

## 5. Hyperparameter Tuning Strategy

Grid search is expensive.

We learned to:

- Tune only a few parameters at a time.
- Use smaller, targeted ranges.
- Run multiple small searches instead of a giant one.
- Track everything with MLflow.

**Lesson:** Efficient tuning = small, iterative searches, not brute force.

## 6. Framework & Environment Verification

Tools like flash-attn require exact matches:

- CUDA version
- PyTorch version
- Python version
- Compiler flags

We lost hours attempting to compile incompatible environments.

**Lesson:** Always confirm compatibility before installing new frameworks.

## 7. QA Lessons (Unit, Integration, E2E Testing)

We implemented:

- **Unit tests** for logic errors.
- **Integration tests** to validate communication across React, Electron, Flask, and Colab.
- **End-to-end tests** that simulate real researchers using the full tool.
- **GitHub CI workflows** to prevent regressions.

**Lesson:** QA was essential for stability, especially with a multi-component system.

## 8. Security Implications of Ngrok

Ngrok creates public tunnels. Even though the URLs are random:

- Anyone could access the endpoint if authentication is not enabled.
- Model inference could be triggered by strangers.
- Logs or outputs could theoretically be accessed.

We reduced risk by:

- Using reserved domains.
- Enabling basic authentication.
- Shutting tunnels down quickly.

**Lesson:** Random URLs ≠ security. Tunnels must be authenticated.

## 9. Frontend / Electron Lessons

### TIFF Preview Issue
WSIs cannot be displayed natively in browsers. We fixed this by:

- Keeping the original `.tif`
- Generating `.png` previews for display

### Electron API Undefined
Running only Vite launches a browser — not Electron — so `window.electron` doesn't exist.

Solution: Launch Vite + Electron together.

### ESM vs CJS Conflicts
We fixed module errors by converting entry files to `.cjs`.

### CORS Issues
Mask editing required CORS permissions in Flask.

**Lesson:** Many frontend issues came from environment differences, not code.


## 10. Organizational & Data Governance Lessons

- No PHI was used, but we still treated data cautiously.
- The main repo remains private (and a handoff document was written for our client https://github.com/CapstoneCNO/Capstone-2.0_SOURCE_CODE/blob/main/HANDOFF.md)
- Documentation is public, but source code remains controlled.
- No persistent public API was deployed, reducing exposure.

**Lesson:** Even anonymized medical data must be handled professionally.


## Final Summary

Key themes across all lessons:

- Compute resources are finite → experiment efficiently.
- Multi-hop server architectures are fragile → simplify and log.
- MLflow > Google Docs for experiment tracking.
- Preprocessing and resolution matter immensely.
- Hyperparameter tuning must be strategic.
- Verify every new library before integrating.
- QA is mandatory, not optional.
- Ngrok exposes endpoints — secure them.
- Electron/React/Flask integration requires careful environment setup.
- Treat medical imaging data with high governance standards.

These lessons shaped a more reliable, secure, and professional system.

