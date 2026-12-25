# MindEase design prototype

A clickable, single-file prototype for reviewing the look and flows. **It is not the app.**

- Scripted replies only; no AI, no backend, nothing is saved.
- Open `index.html` in a browser (no install needed). The mascot images are embedded in the file, so it works as a single file. The `assets/` folder holds the original image files.
- Note: GitHub's file viewer shows the code, not the rendered page. Download or clone the file and open it locally.
- The "safety" demo (typing a self-harm phrase) only shows the screen layout. The real safety screening will run server-side before any AI reply, and its content is unreviewed until a qualified clinical reviewer has checked it.
- Fonts fall back to system serif/sans; the real build self-hosts Fraunces and Inter.
- Tested in headless Chromium (desktop 1280px and mobile 390px): sign-up, onboarding, mode switching, memory approval/delete, retry/edit/stop, offline failure, privacy page. Not yet tested with screen readers or on real devices.
