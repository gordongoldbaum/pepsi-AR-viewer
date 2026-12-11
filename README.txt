AR PREVIEW PAGE: SETUP

Files (keep them together in one folder):
  index.html           the page
  display.glb          the 3D model (the cleaned pepsi9 export)
  model-viewer.min.js  Google's free 3D/AR viewer (Apache 2.0 license)
  qrcode.js            QR code generator (MIT license)

PUT IT ONLINE FREE WITH GITHUB PAGES
1. Make a free account at github.com.
2. Click + (top right) > New repository. Give it a name, for example "pepsi-ar".
   Choose Public (free GitHub Pages needs a public repository) and click Create repository.
3. On the new repository page, click "uploading an existing file".
   Drag in all four files, then click Commit changes.
4. Go to Settings > Pages. Under "Build and deployment", set Source to
   "Deploy from a branch", Branch to "main" and folder "/ (root)", then click Save.
5. After a minute or two the page is live at:
   https://YOUR-USERNAME.github.io/pepsi-ar/
   Open that address on a computer and the page shows a QR code for it.
   Scan it with a phone and tap "View in your space".

NOTE: A public GitHub Pages site can be opened by anyone who has the link.
For unreleased client artwork, use a host that offers password protection.

TO REUSE IT FOR ANOTHER DISPLAY
- Replace display.glb with the new model (same file name).
- In index.html, change the title, project number and the Width/Height/Depth values.
- Upload the changed files to the repository again.

TIPS
- Keep the GLB under about 15 MB so it loads quickly on phones.
- iPhone: AR opens in Apple's Quick Look, which the page converts from the GLB automatically.
  Android: AR opens in Google's Scene Viewer. Test on both before sending to a client.
- The display opens at real size (ar-scale="fixed"), standing on the floor.
