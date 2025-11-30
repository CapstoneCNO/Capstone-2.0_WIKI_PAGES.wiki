# Risk Management & Security Considerations

This section outlines the key risks identified throughout both phases of the capstone project (Winter 2025 and Fall 2025), as well as the mitigation strategies we adopted to ensure responsible data handling, system reliability, and secure deployment practices.

---

## 1. Data Governance & Privacy Considerations

Although **no formal data protection requirements** were provided by:

- **Dr. Christopher Sun** (Winter 2025 client),  
- **The Ottawa Heart Institute** (Fall 2025 collaborators), or  
- **Any institutional ethics board**,  

the team proactively adopted stringent data-handling practices consistent with clinical and research expectations.

### No PHI (Protected Health Information) Stored  
The datasets provided for both projects contained **no personally identifiable information (PII)**.  
All WSIs and medical images were fully anonymized.

### High-caution handling of medical images  
Even though the images contained no PII, medical data must always be treated carefully.  
Therefore we ensured:

- No raw data was ever uploaded to public repositories  
- WSIs were stored in controlled-access environments  
- Access was restricted to team members via authenticated drives  
- No images were transmitted to third-party cloud services unless required by the client workflow (e.g., Colab during inference)

---

## 2. Repository Access & Source Code Exposure

### Why Capstone 2.0 is **Private**
Even though we received **no directive** from the Ottawa Heart Institute to keep the code confidential, we made a strategic decision:

> **Because the Heart Institute may eventually expand the project or commercialize the technology, we chose to keep the full source code private.**

This ensures that:

- The Institute retains flexibility in choosing closed-source or proprietary directions  
- No internal research workflows or algorithms are unintentionally exposed  
- Model weights and medical pipelines remain under controlled access  

### Public Documentation, Private Source  
To support transparency while protecting the code:

- `Capstone-2.0_SOURCE_CODE` → **private**
- `Capstone-2.0_WIKI_PAGES` → **public documentation**

This separation preserves security without sacrificing usability.

---

## 3. Deployment Risks (Ngrok, Backend, Client Communication)

During development and testing, we used **Ngrok tunnels** to expose the Colab-based inference server to the local Flask backend.

Ngrok introduces the following potential risks:

### Exposure of internal development endpoints
A public tunnel could theoretically be discovered via:

- URL scanning  
- Brute-force crawling  
- Credential guessing  

### Mitigation: Enforced Basic Authentication
To mitigate unauthorized access:

- We used **Ngrok reserved domains**
- Every tunnel required **username + strong password**
- Requests were authenticated before reaching Colab
- Inference endpoints were isolated and temporary  
- Tunnels were used **only for short-term testing**, not production workloads  

This prevented:

- Unauthorized model execution  
- Accidental exposure of internal logs  
- Abuse of compute resources  
- Unauthenticated access to segmentation outputs  

### Tunnel lifecycle was restricted
- Tunnels were created only during active development  
- Automatically terminated when Colab runtime shut down  
- No persistent internet-facing servers were deployed

---

## 4. Application Security Considerations

### No long-term cloud API exposure  
All inference takes place on:

- **Google Colab (temporary)**  
or  
- **Local Desktop Environment (Electron app)**  

There is **no permanent online API**, which limits attack surface.

### Input validation & file-handling safety  
For WSI uploads:

- Only `.tif`, `.svs`, and approved image formats are accepted  
- File types are validated server-side  
- Uploaded files are processed in isolated directories  
- No embedded metadata or scripts are executed  

### Model operations run locally  
Segmentation runs directly in controlled environments, removing:

- External interception risks  
- Transmission vulnerabilities  
- Third-party data exposure  

---

## 5. Organizational Risk Mitigation

### Clear repository separation  
Splitting the repos ensures:

- Legacy project does not interfere with new one  
- Sensitive code is isolated  
- Documentation remains visible without exposing IP  
- Contributors can clearly identify which repo corresponds to which project

### Versioning & change tracking  
Major architectural changes (e.g., VLM → HRSeg WSIs) are properly tracked and documented to reduce onboarding risk for future stakeholders.

---

# Summary of Risk Mitigations

| Risk Area | Potential Issue | Mitigation |
|----------|-----------------|------------|
| Data Governance | Mishandling anonymized medical images | Restricted access, no uploads to public repos |
| Repository Access | Premature open-sourcing | Code kept private; documentation separated |
| Ngrok Exposure | Unauthorized access to backend | Basic auth + reserved domains |
| API Security | External endpoint availability | No persistent servers; tunnels temporary |
| File Upload Risks | Malicious/invalid file content | Strict filetype validation & isolation |
| Organizational | Confusion between projects | Clear repo structure + transition documentation |

