# Hexapod Robot — Fusion 360 CAD

A modular six-legged robot (“hexapod”) designed in Fusion 360 with manufacturable plates/brackets and shareable neutral CAD (STEP).

![Render](docs/images/hexapod_render.png)

> **What to review quickly**
> 1) Open `cad/neutral/Hexapod_Assem.step` in any CAD viewer.  
> 2) Skim `docs/Mini_project_report_format final.docx` for design/kinematics notes.  
> 3) See `cad/drawings/` for drawings (when added).

## Overview
This model was developed as a team mini‑project. The design focuses on clean leg geometry, easy assembly, and space for electronics between body plates. The included report summarizes gait choices, leg workspace and basic stress checks.

## What’s in this repo
```
/cad/native/      Hexapod_Assem_v1.f3z   # Fusion 360 archive (open directly)
/cad/neutral/     Hexapod_Assem.step     # Neutral format for any CAD
/cad/drawings/    *.pdf                  # Plates, brackets, leg drawings (optional)
/sim/             stress_*.png           # FEA snapshots (optional)
/docs/            Mini_project_report_format final.docx  # project report
/docs/images/     hexapod_render.png
```

## Key features
- **Modular legs** suitable for 2–3 DoF per leg, fastener access considered.
- **Body plates** separated by standoffs for controller/battery volume and cable routing.
- **Manufacturable**: plates/brackets for laser‑cutting or simple milling; links can be 3D‑printed for prototypes.
- **Shareable**: both native Fusion archive (`.f3z`) and neutral STEP provided.

## Open the CAD
- **Fusion 360** → File → Open → upload `cad/native/Hexapod_Assem_v1.f3z`
- **Any CAD** → open `cad/neutral/Hexapod_Assem.step`

## Roadmap
- Add full drawing pack (hole tables, GD&T)
- Parametric leg options
- Exploded‑view animation

## License
Add a LICENSE file (MIT or CERN OHL‑P are common).