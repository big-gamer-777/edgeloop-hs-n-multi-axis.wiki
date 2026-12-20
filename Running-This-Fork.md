# Running This Fork (Local-Only App)

This fork is designed to run **locally on your PC** (`http://127.0.0.1:8787/`) — there is no hosted web version, because HereSphere/DeoVR raw TCP sync, automatic library scanning, and the read-only LAN timestamp relay all run in the local Node.js host (`app/host.mjs`).

It keeps EdgeLoop's zero-build, zero-dependency setup: you only need **Node.js 22+** and a **desktop Chromium browser** (Chrome or Microsoft Edge) for Web Serial and Web Bluetooth.

---

## 1. Clone the Repo

```bash
git clone https://github.com/big-gamer-777/edgeloop-hs-n-multi-axis.git
cd edgeloop-hs-n-multi-axis
```

*(Both `main` and `heresphere-multi-axis-sr6` point to the same clean build.)*

---

## 2. Run the Local App Host (HereSphere / VLC + Auto-Follow)

Point `EDGELOOP_LIBRARY` at your folder of videos and `.funscript` files, then start the local app:

**PowerShell (Windows):**
```powershell
$env:EDGELOOP_LIBRARY = "D:\Your\Video\Library"
npm run app
```

**Bash (Linux / macOS):**
```bash
EDGELOOP_LIBRARY="/path/to/your/library" npm run app
```

- The host starts on `http://127.0.0.1:8787/` and opens your browser automatically.
- **One-click launchers (requires Node.js 22+ installed — Node is not bundled):**
  - **Windows:** Double-click `app\start.bat`
  - **Linux / macOS:** Run `./app/start.sh` or `./start-local.sh`
- Your library path, upstream HereSphere/DeoVR address, and relay port are saved locally in `app/app-state.json` (gitignored).

---

## 3. Connect HereSphere, SR6, and Intiface

1. **HereSphere (e.g. Quest 2):** Enable HereSphere's timestamp server, then enter its LAN IP and port (`23554`) under **Player clock** in EdgeLoop and press **Connect**.
2. **SR6 / OSR2 (T-Code Serial):** Close any other app holding the COM port (Intiface, MultiFunPlayer, serial monitor), open the **TCode** card, press **Connect**, and confirm your per-axis limits in the modal.
3. **Additional Vibrator (Intiface):** Connect via the **Intiface** card and assign the vibrator to the **Secondary** role.
4. **Optional MultiFunPlayer LAN Relay:** Under **Serve the clock**, switch the relay **On** (port `23554`) and add a HereSphere media source in MultiFunPlayer pointing at your PC's LAN IP. Turn it back off when finished.

---

## 4. Run the Automated Checks

**Unit & host tests:**
```bash
npm test
```

**CI syntax check (Linux / macOS / Git Bash):**
```bash
for f in $(git ls-files 'src/js/**/*.js' 'src/js/*.js' 'sw.js'); do node --check "$f"; done
```
