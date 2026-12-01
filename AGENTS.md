# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

This is not a software project. It holds the coursework for **Team 23, ME 3970 Junior Design (Fall 2026)**, a reverse-engineering project on two products:

1. **RC car**: suspension and chassis redesign. Goal: stay on course over a 0.25 in sidewalk seam while adding no more than 20% mass.
2. **Electric screwdriver**: gearbox torque upgrade. Goal: reach the advertised 3 N·m (the team measured 1.64 N·m).

There is no build, test suite, or package manager. The main deliverable is the final oral presentation.

## Files

| File | What it is | How to treat it |
|---|---|---|
| `Team23_Final_Presentation.pptx` | **Main deliverable.** 12 main slides (6 per product, each set starting with a title slide) plus appendices A1–A8 (slides 13–21). | Edit with `python-pptx`. |
| `Instructions.txt` | Requirements for the final presentation. | Source of truth for requirements. Read it before changing slides. |
| `Feedback.txt` | Instructor feedback on Orals 1. | Each revision should address it. |
| `Reverse Engineering Dossier.pdf` | Midterm dossier (8 pages): black-box results, teardown, intended goals. | Reference only. |
| `Junior Design Reverse Engineering Project.pdf` | Team working notes (38 pages): charter, roles, test plans, assessments. | Reference only. |
| `~$Team23_Final_Presentation.pptx` | PowerPoint lock/temp file. | Do not edit. It is ignored via `.gitignore` (`~$*`). |

## Presentation requirements (from `Instructions.txt` and `Feedback.txt`)

- 12 main slides: 6 per product, with the first slide of each set as its title slide. Each team member presents one slide. The talk lasts 5 minutes with no Q&A, and a coin toss picks which product is presented, so both sets must be equally polished.
- **Simple slides**: little text, large readable fonts, clear labels, readable figures. The biggest criticism of Orals 1 was busy slides.
- **Engineering rigor**: show the reasoning, calculations, assumptions, and evidence (the whys and hows), not just specifications.
- **Justify improvements quantitatively**: use simulation, analysis, and experiment, and compare the original and redesigned products on measurable criteria. Always mark **predicted** results separately from **experimentally verified** ones.
- **Cost analysis**: name the cost drivers, the method, and the assumptions/sources (components, materials, manufacturing, and assembly).
- Appendices are graded and were due **Dec 2**. Final testing is scheduled for **12/8**.

## Rules for agents

- **Never present placeholder data as real.** Slides 5, 11, and 18 (A5) contain *sample* data that is clearly labeled as such. Keep the "sample / to be replaced" labels until the team supplies measured values. Do not invent new measurements.
- **Keep numbers consistent** across main slides and appendices. If you change a value, update every slide that uses it, plus any values derived from it. Key values:
  - RC car: 258 g car, k = 162 N/m per corner, 3 mm sag, f ≈ 9.1 Hz, top speed 2.37 m/s (see A7 on 7.76 vs 7.85 ft/s), +14% mass → about −3% speed and −8% runtime.
  - Screwdriver: baseline 1.64 N·m (10.8 N × 0.152 m), 81:1 two-stage planetary, η = 0.9 per stage; redesign adds a 3:1 stage → 243:1, predicted 4.43 N·m, about 65 RPM.
  - Cost: 50k units/yr, RC retail $30, screwdriver BOM $8. Assumptions are in A6.
- **Check open items** in A7 (slide 20) before you treat any value as final. Unresolved items there include the RC mass, the seam definition, the torque baseline (n = 1), the screwdriver speed, the flexure dimensions, and the gear module/width.
- **Show the math**: when adding analysis, state the formula, the inputs and their sources, and the assumptions, as the existing slides do (e.g. Lewis bending stress, `k = 3EI/L³`).
- **AI use is disclosed** on A8 (slide 21). If you add AI-generated content, data, or calculations, make sure the disclosure still covers it. Leave the "[Edit to match course policy]" note for the team to resolve.
- Keep the existing 16:9 layout, title format (`<Product> - <Topic>`), and footer (`Team 23 | ME 3970 | Junior Design | Fall 2026`).
- Close the deck in PowerPoint before editing it programmatically, because the `~$` file means it is open. Save to the same filename only when asked. Otherwise write a copy and let the user review it.

## Tooling

- Python 3 with `python-pptx` (slides) and `pypdf` (PDF text) is available. Poppler tools (`pdftotext`, `pdfinfo`) are **not** installed.
- Dump slide text quickly with:
  ```bash
  python3 -c "from pptx import Presentation; p=Presentation('Team23_Final_Presentation.pptx')
  [print(i, sh.text_frame.text) for i,s in enumerate(p.slides,1) for sh in s.shapes if sh.has_text_frame]"
  ```
- After editing, render to images to check the layout if LibreOffice is available (`soffice --headless --convert-to pdf`).

## Git

- Single branch: `main`. Commit only when asked.
- Most files are large binaries (PDFs ~3–14 MB, PPTX ~2 MB), so avoid unnecessary re-commits of the deck.
