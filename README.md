# LP Vacuum Digital Twin

Web training simulator for the Section 700 Low Polymer Flash Drum vacuum system, grounded in the supplied Start-up P&ID markup and Start-up/Shutdown SOPs.

## Run locally
```bash
npm install
npm run dev
```

## Deploy to GitHub + Vercel
1. Upload all project files to a GitHub repository.
2. In Vercel, choose **Add New Project**, import the repository, and click **Deploy**.
3. Vercel detects Vite automatically. `vercel.json` is already included.

## Scope and safety
- This is a training prototype, not a plant-control system.
- It includes a simplified first-order dynamic model, interactive 3D equipment, SOP sequencing, alarms, ESD, fault injection, valve locator and Web Audio alarm.
- Shutdown valve labels V1–V10 conflict with the Start-up label namespace and the supplied marked-up P&ID is Start-up only. Therefore shutdown valves are intentionally prefixed `SD-` and marked TBC.
- Before release for operator qualification, reconcile all tags, line numbers, fail actions, alarm priorities, ESD cause-and-effect and 3D coordinates against approved current P&IDs, C&E, datasheets, vendor documents and MOC.

## Main data files
- `src/data.js`: valves, loops, SOP steps and faults.
- `src/main.js`: Three.js scene, process model, DCS logic and UI.
- `docs/`: supplied source documents for traceability.
