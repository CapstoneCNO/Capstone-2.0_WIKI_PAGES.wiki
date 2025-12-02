# QA Handover Guide

This handover document covers the Quality Assurance tests and how they are used through the app.
This document inclues:

1. Executive Summary
2. Quick start guid
3. Test strategy overview
4. Repository structure in terms of QA
5. Environment setup
6. Running test suites
7. CI/CD workflows
8. Guidelines for adding or updating tests
9. Test Data, fixtures and Mocking approches
10. Common debugging technics
11. Recommended future enhancements
12. Ownership and contact

## Executive summary

The QA setup ensures that changes to the codebase can be made safely without causing regressions in the core functionality of the system. The tests are designed to validate:

* The React frontend (UI logic, rendering, state handling)

* The Flask backend (routing, proxying to ngrok/Colab, file handling)

* The Electron environment (startup verification and basic IPC behavior)

* The end-to-end integration across all components (React → Flask → Colab → back)

This is a summary of testing coverage

Area | Tooling | Status | Notes
-- | -- | -- | --
Backend unit/integration + Electron | Pytest | ✅ Active 
Backend linting & type checking | flake8, mypy | ✅ Active 
Frontend Jest tests | Jest via npm run test:ci | ✅ Active 
Frontend linting / build | ESLint, Prettier, Vite build | ✅ Active 
End-to-end tests | Playwright | ✅ Active 


## Quick start guide

The following commands validate that the QA environment is functionning correctly:

```bash
# 1. Install Python deps (root)
pip install -r requirements.txt

# 2. Install Node deps (root + frontend)
npm install
cd frontend
npm install
cd ..

# 3. Run backend + Electron tests
pytest -vv tests/backend tests/integration/test_integration_flask_electron.py

# 4. Run a basic backend integration test
pytest tests/integration/test_integration_flask_electron.py::test_flask_api_responds -v

# 5. Run Jest tests with coverage (same command CI uses)
npm run test:ci

# 6. Run Playwright E2E (backend + frontend must be running; see section 6.4)

```


## Test strategy overview

The testing strategy is layered:

1. Backend API + Electron tests (Pytest)

     * Located under tests/backend/** and tests/integration/.

     * Validate backend behavior and basic Electron startup/integration.

2. Backend linting and type checking

     * flake8 and mypy run in CI on the backend/ directory.

     * Catch syntax issues, style problems, and type mismatches.

3. Frontend tests (Jest + ESLint + build)

     * npm run test:ci executes Jest tests with coverage from the root.

     * ESLint and Prettier are run on frontend/src/**/*.{js,jsx,ts,tsx,css,html,md}.

     * npm run build ensures the React/Vite build is valid.

4. End-to-end tests (Playwright)

     * Located under e2e/.

     * Use a real Flask backend and React dev server.

     * Validate critical user flows starting from the browser.

5. Integration smoke tests

     * Minimal pytest runs (like test_flask_api_responds) serve as quick checks of the backend API.

## Repository structure
```bash
Capstone-2.0_SOURCE_CODE/
├── backend/
│   ├── app.py
├── electron/
│   ├── main.cjs
│   ├── preload.cjs
├── frontend/
│   ├── src/
│       └── components/                  # Jest component tests are here
│       └── lib/                         # Jest lib tests are here   
│       └── App.integration.test.tsx
│   ├── package.json
│   ├── vite.config.ts
│   ├── eslint.config.mjs
├── tests/
│   ├── backend/                         # Backend-related tests
│       └── test_backend_apis.py
│   └── integration/
│       └── test_integration_flask_electron.py
│       └── test_ipc_handlers.test.js
├── e2e/                                 # Playwright E2E project
│   ├── playwright.config.js             # Playwright config (inside e2e)
│   └── tests/                           # Playwright tests are here
├── .github/
│   └── workflows/
│       ├── backend-api-tests.yml
│       ├── ci.yml                       # "CI - Linting, Type Checking & Tests"
│       ├── e2e-playwright.yml           # "E2E - Playwright"
│       ├── integration-tests.yml        # "Integration Tests"
│       └── frontend-jest-tests.yml      # "Frontend Jest Tests"
├── package.json                         # Root scripts + dependencies
├── jest.config.cjs                      
├── package-lock.json
└── requirements.txt                     # Python dependencies
```
