MNSNMG AI — Android + Web starter

Files:
- index.html: the working app
- manifest.webmanifest: installable web-app metadata
- sw.js: offline cache service worker

Features:
- Adaptive light/dark appearance
- Offline tasks and notes stored in this browser/device
- Rule-based offline helper
- Focus timer and basic calculator

Important:
This starter is not a full offline large-language-model AI. Its assistant uses built-in local responses. A true on-device LLM requires downloading a compatible model and adding an inference runtime; performance depends on device RAM/storage/chipset.

To install on Android:
1. Upload these files to an HTTPS static host (for example, GitHub Pages).
2. Open the published HTTPS address in Chrome on Android.
3. Open Chrome menu (⋮) > Add to Home screen or Install app.
4. Open MNSNMG AI from the home screen. After the first successful load, cached app files can work offline.

To use on a computer:
Open the same published HTTPS address in a modern browser.

Privacy:
Tasks and notes are stored in browser localStorage on the device/browser profile. Clearing browser site data can erase them. This starter does not sync data between devices.
