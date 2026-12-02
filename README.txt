FINLAY OS PWA

This version works from Windows and can be installed to an iPhone Home Screen once hosted over HTTPS.

FILES
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon.svg: app icon

QUICKEST WAY TO TEST ON WINDOWS
1. Extract this ZIP.
2. In the folder, run a local web server, for example: python -m http.server 8080
3. Open http://localhost:8080 in a browser.

TO USE ON IPHONE
Host these files on an HTTPS host such as GitHub Pages, Cloudflare Pages, Netlify or Vercel. Then open the site in Safari and use Share > Add to Home Screen.

DATA
Money, gym, sauna and diary data persist in browser localStorage on that device/browser. Clearing Website Data can erase it, so this is a prototype rather than the final cloud-backed build.

APPLE WATCH / HEALTH
Normal web apps cannot directly access HealthKit. Sleep, steps and heart-rate cards are therefore placeholders for a later Apple Health bridge/import solution.
