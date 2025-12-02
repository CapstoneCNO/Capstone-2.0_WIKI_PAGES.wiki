# QA Handover Guide

This handover document covers the Quality Assurance tests and how they are used through the app.
This document inclues:

1. [Executive Summary](#Executive-summary)
2. [Quick start guide](#Quick-start-guide)
3. [Test strategy overview](#Test-strategy-overview)
4. [Repository structure in terms of QA](#Repository-structure)
5. [Running test suites](#Running-the-test-suites-locally)
6. [CI/CD workflows](#CICD-Workflows)
7. [Guidelines for adding or updating tests](#Guidelines-for-Adding-or-Updating-Tests)
8. [Test Data, fixtures and Mocking approches](#test-data-fixtures--mocking)
9. [Common debugging technics](#Common-Issues-and-Debugging-Techniques)
10. [Ownership and contact](#Project-Team)

## Executive summary

The QA setup ensures that changes to the codebase can be made safely without causing regressions in the core functionality of the system. The tests are designed to validate:

* The React frontend (UI logic, rendering, state handling)

* The Flask backend (routing, proxying to ngrok/Colab, file handling)

* The Electron environment (startup verification and basic IPC behavior)

* The end-to-end integration across all components (React → Flask → Colab → back)

This is a summary of testing coverage

Area | Tooling | Status 
-- | -- | -- 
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

## Running the test suites locally

### Backend API + Electron tests (Pytest)

This is the command to run the tests:

```bash
# --------------------------
# Backend API + Electron tests
# --------------------------

# Python dependencies
pip install -r requirements.txt
pip install pytest requests   # CI installs these explicitly

# Node dependencies needed for Electron
npm install

# Run all backend + Electron tests
pytest -vv tests/backend tests/integration/test_integration_flask_electron.py
```
Behaviour:
* Uses Python
* xvfb-run is used in CI to provide a virtual display so Electron can start on ubuntu-latest
* Validates:
    * Backend behaviour
    * Electron startup and integration via test_integration_flask_electron.py

### Backend linting, type checking & targeted tests

These are the commands to run the tests:
 ```bash
# --------------------------
# Backend linting, type checking, and targeted test
# --------------------------

# Install linters and type-checkers
pip install -r requirements.txt
pip install flake8 mypy pytest types-requests

# Lint backend
flake8 backend --count --select=E9,F63,F7,F82 --show-source --statistics
flake8 backend --count --exit-zero --max-complexity=10 --max-line-length=100 --statistics

# Type check backend
mypy backend --ignore-missing-imports

# Targeted Flask API smoke test
pytest tests/integration/test_integration_flask_electron.py::test_flask_api_responds -v

```
Behaviour:
* Uses Python 3.12.
* Installs flake8, mypy, pytest, types-requests, plus dependencies from requirements.txt.
* Uses pip caching based on requirements.txt.

### Frontend Jest Tests
These are the commands to run the tests:
```shell
# --------------------------
# Frontend Jest tests
# --------------------------

# Install root Node deps (Jest lives here)
npm install

# Run Jest same as CI
npm run test:ci
```

Behaviour:
* Runs Jest tests with coverage from the root level.

### Playwright E2E Tests
These are the commands to run the tests:
```shell
# --------------------------
# Playwright E2E tests
# --------------------------

# Install Python deps (backend)
pip install -r requirements.txt

# Install Node deps at root (Playwright + Electron)
npm install

# Install frontend deps (React/Vite)
cd frontend
npm install
cd ..

# Install Playwright browsers (once)
npx playwright install

# ---- Terminal A: Start Flask backend ----
python backend/app.py &

# Wait to ensure backend is ready
curl http://127.0.0.1:5000/api/hello

# ---- Terminal B: Start React dev server ----
npm run dev:react &
sleep 5
curl -I http://localhost:3000 || true

# ---- Terminal C: Run Playwright tests ----
cd e2e
npx playwright test --reporter=line

```
Behaviour
* This test runs React in the frontend, Flask in the backend, and attempts real user interactions with the app on several browsers

### Integration Smoke Test (Flask Only)
These are the commands to run the tests:
```shell
# --------------------------
# Flask integration smoke test
# --------------------------

pip install pytest flask flask-cors requests

pytest tests/integration/test_integration_flask_electron.py::test_flask_api_responds -v

```
Behavior:
* This test validates that the Flask backend responds correctly without requiring Node or Electron.


## CI/CD Workflows

The project currently relies on the following workflows:

* Backend API + Electron tests

    * Filename: .github/workflows/backend-api-tests.yml

    * Triggers:

        * push / pull_request on changes to:

        * backend/**, frontend/**, tests/backend/**, package.json, package-lock.json, this workflow file.

    * Actions:

        * Set up Python 3.10 and Node 20.

        * Install Python dependencies from requirements.txt and extra pytest, requests.

        * Install Node dependencies (npm install).

        * Run:

            *
              ```shell 
              xvfb-run -a pytest -vv tests/backend tests/integration/test_integration_flask_electron.py
              ```

* CI - Linting, Type Checking & Tests

    * Two jobs: backend and frontend.

    * Triggers:

        * push / pull_request on branches main, develop.

    * Backend job:

        * Python 3.12, pip cache for requirements.txt.

        * Installs flake8, mypy, pytest, types-requests.

        * Runs flake8, mypy, and pytest test_flask_api_responds.

    * Frontend job (depends on backend job):

        * Node 20 with npm cache.

        * cd frontend && npm ci.

        * Installs ESLint-related dev deps.

        * Runs:

            * ESLint on frontend/src/**/*.{js,jsx,ts,tsx}

            * Prettier check on frontend/src/**/*.{js,jsx,ts,tsx,css,html,md}

            * npm run build in frontend.

* E2E - Playwright

    * Triggers:

        * push / pull_request on main, develop.

    * Single job e2e, timeout 30 minutes.

    * Sets up Python 3.12, Node 20, installs deps, starts backend + frontend, then runs Playwright tests from e2e/.

* Integration Tests

    * Triggers:

        * push / pull_request on main, develop.

    * Runs a single pytest test (test_flask_api_responds) with minimal Flask-related dependencies.

* Frontend Jest Tests

    * Triggers:

        * push on main, develop, and feature/**.

        * pull_request on main, develop.

    * Uses Node 20 with npm cache.

    * Runs npm install then npm run test:ci.

    * Always uploads Jest coverage as an artifact from coverage/.

These workflows collectively ensure that:

* Backend code is linted, type-checked, and tested.

* Frontend code is linted, built, and tested.

* Core integrations and end-to-end flows are covered

## Guidelines for Adding or Updating Tests

* New backend logic: add or extend tests under tests/backend/ or tests/integration/.

* Changes that affect Electron interaction: update integration tests in test_integration_flask_electron.py.

* New frontend behavior: add or extend Jest tests so that npm run test:ci covers it.

* New user flows or regression-sensitive paths: add Playwright specs under e2e/.

Any new scripts or changed paths used in tests should be reflected in the relevant workflow YAML.

## Test Data, Fixtures & Mocking

* Backend tests rely on pytest fixtures and may use temporary directories or mock requests (e.g., via requests mocking) to avoid calling real external services.

* Electron-related tests run under xvfb in CI to simulate a display.

* E2E tests run against local servers only (backend + frontend), keeping external dependencies minimal.

Note: When extending tests, additional fixtures should clean up resources (temporary files, processes) to avoid cross-test interference.

## Common Issues and Debugging Techniques

* Electron failures in CI

    * Often manifest as failures in test_integration_flask_electron.py.

    * Check logs around xvfb-run and ensure Electron can start headlessly.

* Port conflicts

    * Backends or dev servers left running locally can block ports (5000, 3000).

    * Ensure previous processes are terminated before running tests.

    * For frontend, some computers may block port 3000, so it can be changed to 5173 (or any other open ports) for testing purposes

* Playwright timeouts

    * Usually caused by backend/frontend not being fully up, or by changes in routes/UI selectors.

    * Confirm both servers respond before running tests; adjust wait-on URLs or selectors if behavior changed.

* Lint/type failures

    * flake8 and mypy failures provide line-level indications; fixing these usually resolves CI quickly.

### Project Team

| Name | Role | Email |
|------|------|-------|
| Alejandra Carolina González González | Project Manager (Lead Developer) | agonz024@uottawa.ca |
| Nicholas Beaulieu | Model Developer | nbeau066@uottawa.ca |
| Omar Ouadouha | QA Manager | oouad032@uottawa.ca |

### Customer

**Dr.  Christopher Sun**  
Assistant Professor, Telfer School of Management, University of Ottawa  
Scientist, University of Ottawa Heart Institute  
Email: sun@telfer.uottawa.ca