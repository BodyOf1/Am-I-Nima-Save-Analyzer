# Am I Nima Save Analyzer

Share the hosted page’s HTTPS address. Players can use it in their browser without installing anything or signing in. The website reads a player’s selected `.es3` file locally and keeps a summary in that browser. **Clear imported progress** removes those summaries. The site contains the vocabulary and recipe lookup for the Steam edition checked on PC v1.0.8, build 27021442.

## Publish free on GitHub Pages

This option also gives players a public repository where they can inspect the full HTML and JavaScript.

1. Create a public GitHub repository, for example `nima-save-analyzer`.
2. Extract `Nima-Save-Analyzer.zip` and add `index.html` to the root of the repository. Add `.nojekyll` from the ZIP or create it as an empty file.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, then choose **main** and **/(root)**. Click **Save**.
4. Once Pages shows **Visit site**, open that address and test the file picker with a local save. Share the address, typically `https://YOUR-NAME.github.io/nima-save-analyzer/`.

To update it, replace `index.html` in the same repository. [GitHub Pages instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Publish free with a ZIP upload

1. Open **Workers & Pages** in the Cloudflare dashboard.
2. Select **Create application → Get started → Drag and drop your files** in the Pages flow.
3. Name the project, drop `Nima-Save-Analyzer.zip` into the upload area and choose **Deploy site**.
4. Open the resulting `https://PROJECT.pages.dev` address, test a local save and share the address.

For updates, make a new production deployment in the same project. [Cloudflare Pages Direct Upload instructions](https://developers.cloudflare.com/pages/get-started/direct-upload/)

## Read a save

1. On Windows, press **Windows + R**, paste `%USERPROFILE%\AppData\LocalLow\HO! Games\Am I Nima` and press **Enter**. The website includes the default Steam Deck (Proton) path too.
2. Browse for or drop a numbered `autosave_*.es3` or `save_*.es3` file. Sort your game folder by **Date modified** if you’re looking for the latest. `GlobalSave.es3` is the global file and has no slot word bank.
3. Choose **Human Dictionary** or **Tomato Kingdom**. **Can make now** shows fusions using words in that snapshot. **One extra fusion** in Tomato Kingdom shows which prerequisite to fuse first. **Recent fusions** shows the history recorded in that save, including results it marked as already owned.
4. Save again in the game and import the updated file after making progress. Import up to 20 files at once and switch between up to 12 retained snapshots with the **Save snapshot** menu.

To check local-only processing, load the page first, then use the browser’s Network panel to go offline without reloading. Import a save and switch modes. The tool is contained in `index.html`, including its recipe data, and its content security policy blocks network connections. You can also open `index.html` directly in a browser to inspect or use it offline.

[Steam save locations](https://steamdb.info/app/3224600/ufs/) · [Steam community word guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3847169486) · [PC v1.0.8 patch notes](https://steamdb.info/patchnotes/27021442/)
