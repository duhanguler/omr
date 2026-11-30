<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Live%20Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="MIT License" /></a>
</p>

**English** · [Türkçe](README.tr.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Español](README.es.md)

</div>

Optical Mark Recognition (OMR) engine, printable ArUco/QR answer-sheet generator, exam grader, and web studio in Python. Generates vector PDF sheets with matching templates, scans mobile photos or multi-page PDFs, grades exams with item-level CTT statistics, and exports to CSV, Excel, Moodle, Canvas, and PDF scorecards.

Try it: [Live Web Studio](https://omrkit-studio.onrender.com/) (click Sample Cohort to grade 5 sheets; Render free tier cold-starts in ~20-30s) or `pip install omrkit`.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="Phone scan verification overlay" />
      <br />
      <sub>Mobile photo scan: green = high confidence (including ✓ and ✗), red = multi-mark, amber = flagged for review.</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="Generated ArUco and QR answer sheet" />
      <br />
      <sub>Generated vector A4/Letter PDF with ArUco corners [0,1,2,3], QR badge, and matching <code>template.json</code>.</sub>
    </td>
  </tr>
</table>

## What it does

- **Printable sheets & roster mail-merge.** Generates Unicode A4/Letter vector PDFs with ArUco corners, QR template metadata (`OMRKIT:v3`), and an exact `template.json`. Pass `--roster class_list.csv` to generate personalized multi-page class packets with student info and pre-filled ID/booklet bubbles.
- **Registration & bubble detection.** Supports 5 alignment modes: 4-corner ArUco (0°/90°/180°/270°), 3-of-4 occluded ArUco 12-point homography (`aruco_3pt`), concentric markers, borderless page contour (`page_quad`), and ORB/RANSAC. Per-block Sobel micro-alignment (`±6px`) corrects photocopy drift, while darkness-dominance filtering separates erased pencil smudges from double marks and reads solid fills, checkmarks (`✓`), and crosses (`✗`).
- **Teacher key scanning & layout detection.** Extract single- or multi-booklet answer keys directly from filled teacher sheets (`omrkit key-from-sheet`), auto-detect bubble grids from blank forms with `±12°` deskew (`omrkit detect-layout`), watch ADF scanner folders (`omrkit watch`), or migrate legacy `OMRChecker` v1 JSON templates.
- **Grading, psychometrics & exports.** Includes standard, YKS/TYT/KPSS (4 wrong = -1), and LGS (3 wrong = -1) policies, multi-booklet keys, algorithmic TC Kimlik No / Luhn validators, Classical Test Theory statistics (difficulty $p$, 27% discrimination $D$, KR-20 reliability), and exports to CSV, JSON, multi-sheet Excel, Moodle CSV, Canvas CSV, and merged PDF scorecards.
- **Web Studio & REST API.** Bundled 6-language UI (`EN · TR · ZH · DE · RU · ES`) and FastAPI backend with keyboard-driven review queue (`A-E`, `Backspace`, `↑↓`), browser webcam scanner (`getUserMedia`), interactive template editor, and sheet generator.

## Quickstart

### 1. Install or run via Docker

```bash
pip install omrkit              # Core CV engine, PDF generator, ArUco/QR, CLI
pip install "omrkit[all]"       # Adds Web Studio, FastAPI REST API, and Excel export

# Or run the prebuilt container image
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

Self-hosting and Render deployment notes are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

### 2. Generate sheets

```bash
# Blank sheet + template.json + sample answer_key.json
omrkit generate --preset standard_mcq_40 -o my_exam

# Personalized multi-page class packet from a CSV roster
omrkit generate --preset standard_mcq_40 --roster class_list.csv -o my_class_exam
```

Built-in presets (`omrkit generate --list`):
- `quick_quiz_20`: 20 questions (A-D), 6-digit Student ID
- `standard_mcq_40`: 40 questions (A-E), 8-digit Student ID, Booklet (A-D)
- `turkish_exam_50`: 50 questions (A-E), Turkish Unicode labels, 6-digit exam code, 11-digit TC Kimlik No (checksum validated), Booklet
- `turkish_yks_120`: 120-question YKS/TYT layout (4 columns × 30 rows)

### 3. Scan, grade, and export

```bash
# Extract answer key from filled teacher sheet(s)
omrkit key-from-sheet teacher_keys/ -o answer_key.json

# QR auto-template scan + grading + Moodle/Canvas/Excel/PDF scorecards
omrkit scan examples/standard_mcq_40q/scans \
  -k examples/standard_mcq_40q/answer_key.json \
  --policy yks_tyt \
  --format csv,json,xlsx,moodle,canvas,scorecards_pdf \
  -o outputs/demo

# Watch an ADF scanner folder continuously
omrkit watch ./scanner_inbox -k answer_key.json -o outputs/live

# Auto-detect grids from a blank form (±12° deskew)
omrkit detect-layout examples/turkish_exam_50q/blank_form.jpg -o auto_template.json
```

Start the local Web Studio and OpenAPI docs:

```bash
omrkit studio
# Studio: http://127.0.0.1:8000 | OpenAPI: http://127.0.0.1:8000/docs
```

## Python SDK & API Reference

<details>
<summary><strong>Python SDK Example</strong></summary>

```python
from omrkit import AnswerKey, ExamGrader, GradingPolicy, OMRScanner, Template

template = Template.from_file("examples/standard_mcq_40q/template.json")
batch = OMRScanner(template).scan_batch("examples/standard_mcq_40q/scans", workers=4)

key = AnswerKey.from_file("examples/standard_mcq_40q/answer_key.json")
report = ExamGrader(key, GradingPolicy.preset("yks_tyt")).grade_batch(batch.sheets)

print(f"Graded {report.analytics.student_count} sheets | Mean: {report.analytics.mean_score}")
print(f"KR-20 Reliability: {report.analytics.kr20_reliability}")
```

Strip GPS/device EXIF metadata while baking orientation into pixels:

```bash
omrkit strip-exif raw_photos/ -o clean_photos/
```

</details>

<details>
<summary><strong>Pipeline Architecture &amp; REST Endpoints</strong></summary>

```mermaid
flowchart LR
    A["Images / Multi-Page PDF"] --> B["EXIF Orient + PDFium"]
    B --> C["Registration (ArUco 4pt/3pt / Markers / Quad / ORB)"]
    C --> D["Shadow Norm + Block Micro-Align (±6px)"]
    D --> E["Bubble Detector + Smudge Filter"]
    E --> F{"Confidence & Validators"}
    F -- "Pass" --> G["ExamGrader + CTT"]
    F -- "Flagged" --> H["HITL Review Queue"]
    H --> G
    G --> I["CSV / JSON / XLSX / LMS / PDF Scorecards"]
```

Endpoints exposed by `omrkit studio`:
- `GET /api/health`, `GET /api/presets`
- `POST /api/generate`, `POST /api/generate/bundle`, `POST /api/generate/roster-packet`
- `POST /api/templates/validate`, `POST /api/templates/auto-detect`, `POST /api/templates/migrate`, `POST /api/preview-image`
- `POST /api/scan`, `POST /api/answer-key/from-sheet`, `POST /api/demo/cohort`, `POST /api/grade`
- `POST /api/export/csv`, `POST /api/export/xlsx`, `POST /api/export/moodle`, `POST /api/export/canvas`, `POST /api/export/scorecard`, `POST /api/export/scorecards-pdf`

</details>

## Benchmarks

Reproduce locally with `omrkit benchmark --samples 5` (`standard_mcq_40`, 245 fields/scenario, single-threaded; `--workers N` scales across CPU cores):

| Scenario | Accuracy | Avg Confidence | False Flags | Throughput |
| :--- | :---: | :---: | :---: | :---: |
| Clean flatbed scan (solid fill) | `100.00%` | `99.2%` | `0` | `~530 OMR/min` |
| Mobile perspective + uneven shadow | `100.00%` | `99.2%` | `0` | `~310 OMR/min` |
| Rotated 90°/180°/270° + perspective | `100.00%` | `99.2%` | `0` | `~415 OMR/min` |
| Pen checkmarks (`✓`) + shadow | `100.00%` | `99.1%` | `0` | `~440 OMR/min` |
| Erased smudge (`tone=170`) + dark fill (`tone=45`) | `100.00%` | `98.4%` | `0` | `~490 OMR/min` |
| 1-of-4 occluded ArUco + 90° rotation + skew | `100.00%` | `99.1%` | `0` | `~360 OMR/min` |

## Limitations

- **Structured bubble sheets only.** OMRKit grades multiple-choice bubbles and numeric ID grids; it does not perform handwritten text OCR.
- **Extreme damage or occlusion.** `aruco_3pt` tolerates one missing corner marker, but sheets with two occluded corners, heavy creases across bubble rows, or severe motion blur require rescanning or manual triage.
- **Legacy pre-printed forms.** Forms not generated by OMRKit do not carry a QR code and require a one-time template via `omrkit detect-layout` or the Studio template designer.

## Development

```bash
uv venv .venv
uv pip install --python .venv/bin/python -e ".[all,dev]"
.venv/bin/ruff check src tests
.venv/bin/mypy src/omrkit
.venv/bin/pytest -v --cov=omrkit

# Frontend Studio
cd studio && npm ci && npm run dev
```

## License

- Deployment guide: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)
- Examples: [examples/](examples/)
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- License: [MIT](LICENSE)
