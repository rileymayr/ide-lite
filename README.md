# IDE-lite

A VS Code-style IDE that runs from `dist/index.html` opened directly from disk in Microsoft Edge. It
needs no install and no server.

## Install

1. Download this repository as a ZIP (or clone it) and extract it.
2. Keep the folder in a fixed place, for example `Documents\IDE-lite`. Edge keys your settings to the
   folder path, so moving it loses them.
3. Open `dist/index.html` in Edge.

To update, extract the new copy over the old one in the same folder.

The download is five files (`workers.js` rarely changes). Python, R and charts are added from inside the app: open the user menu (bottom right), choose
**Download Python and R Runtimes** and pick the `dist` folder. This needs internet access once
(cdn.jsdelivr.net, files.pythonhosted.org and repo.r-wasm.org). Run it again after an update, or to
retry failed files. The files go into `dist/vendor`.
