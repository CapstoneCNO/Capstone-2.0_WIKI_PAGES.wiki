# Quality Assurance Overview
This section goes over how we handled the QA side of the project. we focused mainly on making sure the frontend, backend, and Electron app all work together without breaking anything. So the testing ended up being split into three parts: Jest tests, Pytest API tests, and E2E tests.
On top of that, we set up GitHub workflows so everything runs automatically.

# 1. React Component Testing
For the frontend, I used Jest and wrote unit tests for the React components. The goal here was to make sure the components render properly, handle props and states correctly, and don’t break when something small changes.
To summarize, we:
*  Set up Jest in the frontend project.
*  Wrote tests for each main component.
*  Mocked API calls inside the components when needed.
*  Checked rendering, text, and interactions (button clicks, handlers ...).
*  Basic coverage (something like a snapshot) to make sure UI doesn’t randomly change.

# 2. Electron Main Process Tests
Since the app runs through Electron, we also wrote Jest tests for the main process.
Most of the logic happens through IPC, so we focused mainly on making sure all IPC handlers were actually registered correctly.
To summarize, we:
* mocked the electron module.
* Loaded the main.cjs file inside the test.
* verified the handle was actually called when it was called.

We tried to be sure that Electron setup doesn't silently break.

# 3. Backend API Testing with Pytest
For the backend, we used Pytest. These tests were more detailed because we needed to mock the calls that go out to Colab, download masks...

To summarize, we tested the following APIs:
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
(we tried to simulate logic without relying on the actual colab pipeline)

# 4. End-to-End tests
To make sure the full flow works (React, Electron, Flask), I added E2E tests.
These tests run against a real instance of the backend and Electron, so they behave more like real user scenarios.

To summarize, we:
* Started flask inside test environment
* Checked basic API health by making sure API calls are made
* Simulate typical user interaction

Basically, the idea was to reproduce what an actual user would do and verify that all layers communicate properly.

# 5. Github Actions workflows
I also set up the CI/CD pipeline using GitHub Actions so all the tests run automatically whenever we push or open a pull request. The workflows basically install everything, start the Flask backend, and then run Jest, Pytest, and the E2E tests in the right order. Because we’re mixing React, Flask, and Electron in the same project, I had to deal with a few things like waiting for ports, handling process startup timing, and adjusting a couple of paths so the tests work properly inside the CI environment.

A big part of this was making the tests run reliably without anyone having to touch anything. I added logic to wait for the backend to fully boot, made sure Electron wasn’t crashing instantly, and fixed some workflow permission issues (especially when pushing workflow files from feature branches). After a bit of trial and error, everything became stable, and the whole pipeline now runs smoothly and consistently on its own.