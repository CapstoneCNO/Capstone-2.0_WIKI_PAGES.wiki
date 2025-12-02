# Quality Assurance Overview
This section describes how the QA processes for the project were structured. The primary objective was to ensure that the frontend, backend, and Electron application functioned cohesively without introducing regressions. To achieve this, the testing strategy was divided into three components: Jest tests, Pytest API tests, and end-to-end (E2E) tests.

Additionally, GitHub Actions workflows were configured to automate the execution of these tests, ensuring continuous validation with every update.

# 1. React Component Testing
For the frontend, Jest was used to implement unit tests for the React components. The objective was to verify correct rendering behavior, ensure proper handling of props and state, and prevent regressions caused by minor code changes.

Here is a summary of the testing approach:
*  Set up Jest in the frontend project.
*  Wrote tests for each main component.
*  Mocked API calls inside the components when needed.
*  Checked rendering, text, and interactions (button clicks, handlers ...).
*  Basic coverage (something like a snapshot) to make sure UI doesn’t randomly change.

# 2. Electron Main Process Tests
Because the application runs through Electron, Jest was also used to validate the Electron main process. Since most of the logic is driven by IPC communication, the tests focused primarily on confirming that all IPC handlers were properly registered and functioning as intended.

Here is a summary of the testing approach:
* mocked the electron module.
* Loaded the main.cjs file inside the test.
* verified the handle was actually called when it was called.

Additional checks were implemented to ensure that the Electron environment was initialized correctly and that no silent failures occurred during startup.

# 3. Backend API Testing with Pytest
For the backend, Pytest was used to implement more detailed tests, particularly because several API endpoints required mocking external interactions such as calls to Google Colab and mask-download operations.

To summarize, the following APIs were tested:
* /api/upload
   *  No file in the request should return 400
   *  mocked requests.post to colab for proper upload test
   *  verified backend return JSON from the mocked colab call
   *  Right file types

* /api/segment
   *  Mocked colab segmentation request
   *  Mocked mask download function
   *  Validated correct JSON forwarded
   *  Validated return status, animal, slide and maskUrl
   *  Made calls with the right parameters

(These tests treated the Colab-dependent components as a black box, since the demonstration environment and the deployment environment use different pipelines. This allowed the backend logic to be validated without relying on the actual Colab workflow.)

# 4. End-to-End tests
End-to-end (E2E) tests were added to verify that the complete workflow (React, Electron, and Flask) functioned correctly as a unified system. These tests interact with a running instance of both the backend and React, allowing them to simulate realistic user scenarios.

Here is a summary of the testing approach:
* Started flask inside test environment
* Started React inside test environment
* Checked basic API health by making sure API calls are made
* Simulate typical user interaction

Basically, the idea was to reproduce what an actual user would do and verify that all layers communicate properly.

# 5. Github Actions workflows
The CI/CD pipeline was configured using GitHub Actions to ensure that all tests run automatically on every push and pull request. The workflows install the required dependencies, start the Flask backend, and execute Jest, Pytest, and E2E tests in the appropriate sequence. Because the project integrates React, Flask, and Electron, several considerations were necessary, including managing port availability, handling process startup timing, and adjusting certain file paths to ensure compatibility within the CI environment.

A significant focus was placed on making the test pipeline fully reliable and hands-off. This included adding logic to wait for the backend to complete its startup sequence, verifying that Electron launched without crashing, and resolving workflow permission issues, particularly those related to pushing workflow files from feature branches. After iterative refinement, the CI pipeline became stable, and all tests now run consistently and autonomously.