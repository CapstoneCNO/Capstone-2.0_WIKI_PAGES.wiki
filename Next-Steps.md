# Next Steps --- Deployment & Operational Roadmap

This document outlines the recommended next steps for transitioning the
current proof-of-concept Whole Slide Image (WSI) Segmentation System
toward a production-ready deployment.

## 1. Context & Current Status

The current system relies on: - A Google Colab notebook running the
segmentation backend - A temporary ngrok tunnel - A local Flask proxy
server - A React/Electron frontend

Dr. Sun contacted potential interest parties at the Ottawa Heart
Institute and a positive response has been received. No specific course fo action has been defined but here are our recommendations: 

## 2. Deployment Strategy

### Option A --- Permanent Cloud Server 

A dedicated GPU instance on GCP, AWS, or Azure with: - Persistent
availability - Stable endpoints - Higher inference performance

### Option B --- On-Premise Research Server (Recommended)

Hosted by partner institutions. Suitable for PHI/PHIPPA environments.

### Option C --- Hybrid Deployment

Local frontend + cloud or on-prem model server.

## 3. Application Packaging & Distribution

### 3.1 Frontend

-   Electron-based desktop application, or
-   Hosted React web application

### 3.2 Backend

-   Containerized Flask application
-   Move away from ngrok
-   Deploy behind HTTPS with Nginx

### 3.3 Model Server

-   Convert Colab notebook into a persistent GPU-enabled server
-   Containerize inference logic
-   Remove runtime installs and notebook dependencies

## 4. Server Installation Plan

1.  Prepare GPU server (drivers, CUDA, Docker)
2.  Containerize frontend, backend, and model server
3.  Push containers to a registry
4.  Deploy containers to cloud/on-prem server
5.  Add HTTPS + reverse proxy
6.  Validate with curl tests

## 5. Integration With Handover Document

Before deployment: 
* Review Future Work section
* Implement smoother progress reporting 
* Improve caching and session management
* Harden edge-case handling

## 6. Additional Considerations
**Usability & UI/UX Refinement:**
Although the system passes unit, integration, and end-to-end tests—and despite our successful transition to a new project during the Fall Term and fulfillment of the core workflow requirements—the compressed timeline limited our ability to perform iterative usability testing. As a result, several quality-of-life improvements remain outstanding. A dedicated usability review phase will be essential before moving toward a production-ready deployment.

-   Integration with ImageJ or metrics workflows

## 7. Summary of Recommended Next Steps

### Immediate

- Conduct structured usability testing (UX review):
Add a full usability evaluation cycle to identify UI friction points and generally polish user experience beyond functional correctness.
-   Select deployment model
-   Containerize backend and model server
-   Remove ngrok dependency


### Near-Term

-   Package frontend for distribution
-   Improve pipeline robustness and QoL features


### Mid-Term

-   Add integrated metrics tools
-   Improve multi-slide workflows

### Long-Term

-   Production-grade GPU infrastructure
-   Multi-user support
-   Automated QA and workflow scaling

