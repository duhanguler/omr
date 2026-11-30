<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Live%20Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="Live-Demo" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="MIT-Lizenz" /></a>
</p>

[English](README.md) · [Türkçe](README.tr.md) · [简体中文](README.zh.md) · **Deutsch** · [Русский](README.ru.md) · [Español](README.es.md)

</div>

Optical-Mark-Recognition-Engine (OMR), ArUco/QR-Antwortbogen-Generator, Prüfungsauswertung und Web Studio in Python. Erzeugt Vektor-PDF-Bögen samt passender `template.json`, scannt Smartphone-Fotos oder mehrseitige PDFs, berechnet KTT-Statistiken und exportiert nach CSV, Excel, Moodle, Canvas und PDF-Ergebnisblättern.

Ausprobieren: [Live Web Studio](https://omrkit-studio.onrender.com/) (Render Free Tier: Kaltstart ca. 20-30 s) oder `pip install omrkit`.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="Smartphone-Scan Prüfbild" />
      <br />
      <sub>Smartphone-Aufnahme: Grün = sicher erkannt (inkl. ✓ und ✗), Rot = Mehrfachmarkierung, Gelb = Prüfwarteschlange.</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="Generierter ArUco und QR Antwortbogen" />
      <br />
      <sub>Generiertes Vektor-PDF (A4/Letter) mit ArUco [0,1,2,3], QR-Badge und passender <code>template.json</code>.</sub>
    </td>
  </tr>
</table>

## Funktionen

- **Antwortbögen & Klassenlisten-Seriendruck.** Erzeugt Unicode-Vektor-PDFs (A4/Letter) mit ArUco-Markern, `OMRKIT:v3`-QR-Code und exakter `template.json`. Mit `--roster class.csv` entstehen personalisierte mehrseitige Klassenpakete inkl. vorausgefüllter ID-/Heft-Kreise.
- **Registrierung & Markierungserkennung.** Unterstützt 4-Ecken-ArUco, 3-von-4-ArUco-Wiederherstellung per 12-Punkt-Homographie (`aruco_3pt`), konzentrische Marker, Konturerkennung (`page_quad`) und ORB/RANSAC. Blockweise Sobel-Mikroausrichtung (`±6px`) gleicht Kopierversatz aus; der Schmierfilter trennt Radierspuren von echten Mehrfachmarkierungen und erkennt Vollmarkierungen, Häkchen (`✓`) und Kreuze (`✗`).
- **Lösungsbogen-Scan & Rastererkennung.** Liest ausgefüllte Musterlösungen ohne manuelles JSON ein (`omrkit key-from-sheet`), erkennt Kreisfelder auf Leerformularen mit `±12°`-Entzerrung (`omrkit detect-layout`), überwacht Scanner-Ordner (`omrkit watch`) und migriert alte `OMRChecker`-v1-Vorlagen.
- **Auswertung, Psychometrie & Exporte.** Standard- und Abzugsbewertung, Multi-Heft-Schlüssel, Prüfsummen (Luhn, TC Kimlik No), KTT-Kennzahlen (Schwierigkeit $p$, Trennschärfe $D$, KR-20) sowie Export als CSV, JSON, Excel, Moodle-CSV, Canvas-CSV und Sammel-PDF.
- **Web Studio & REST-API.** 6-sprachige Oberfläche (`EN · TR · ZH · DE · RU · ES`) mit Tastatur-Prüfwarteschlange (`A-E`, `Backspace`, `↑↓`), Kamera-Scanner (`getUserMedia`), Vorlagen-Editor und FastAPI-Endpunkten.

## Schnellstart

```bash
pip install omrkit              # CV-Kern, PDF-Generator, ArUco/QR, CLI
pip install "omrkit[all]"       # Inkl. Web Studio, FastAPI und Excel

# Oder per Docker-Image starten
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

```bash
# Antwortbogen + template.json erzeugen
omrkit generate --preset standard_mcq_40 -o pruefung

# Automatische Vorlagenerkennung über QR-Code
omrkit scan examples/standard_mcq_40q/scans -o outputs/auto_demo

# Bewerten und als CSV, Excel und PDF-Ergebnisblätter exportieren
omrkit scan examples/standard_mcq_40q/scans \
  -t examples/standard_mcq_40q/template.json \
  -k examples/standard_mcq_40q/answer_key.json \
  --policy standard \
  --format csv,json,xlsx,scorecards_pdf \
  -o outputs/demo

# Web Studio starten (http://127.0.0.1:8000, OpenAPI: /docs)
omrkit studio
```

## Einschränkungen

- Nur für strukturierte Ankreuzbögen und Zifferngitter; keine Handschrift-OCR.
- `aruco_3pt` kompensiert eine verdeckte Ecke; bei zwei verdeckten Ecken, starken Knicken oder Bewegungsunschärfe ist ein neuer Scan bzw. manuelle Prüfung nötig.
- Nicht von OMRKit erzeugte Formulare haben keinen QR-Code und benötigen einmalig eine Vorlage über `omrkit detect-layout` oder den Editor.

## Lizenz

[MIT](LICENSE)
