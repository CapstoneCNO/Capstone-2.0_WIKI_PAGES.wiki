# FRONTEND

- Was able to load .tif but tif was not being display, had to convert to png only for diaply while still saving the original .tif

- “Electron API not available”
 the app was being launched with npm run dev, which only runs the Vite development server in a normal browser. That means Electron wasn’t actually running, so your preload script never executed and the bridge (window.electron.saveProject) didn’t exist.
Then, when you tried to start Electron, you got another error — “require is not defined in ES module scope”. This happened because your project’s package.json was set to "type": "module", which tells Node to treat all .js files as ES modules. However, your Electron files (main.js and preload.js) were written using the older CommonJS syntax (require, module.exports), so Node refused to run them.
The solution was to rename your Electron files from .js to .cjs, and update your package.json so the main entry points to "electron/main.cjs". That change tells Node to treat those files as CommonJS, which makes require() work again.
Once you did that and ran npm run dev, Electron started properly. It loaded your React app inside an Electron window, ran the preload script, and exposed window.electron.saveProject() to the renderer process. That means your automatic save feature now works as intended — available only when the app is running through Electron, not in a regular browser.
In short:


The browser version couldn’t access the file system, so the Electron API wasn’t available.

The “require” error happened because of a mismatch between ES modules and CommonJS.

Renaming the Electron files to .cjs and updating the package.json fixed everything.

Now, when you run npm run dev, both Vite and Electron start together, the bridge loads, and auto-save works perfectly.




