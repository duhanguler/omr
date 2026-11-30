<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="Demo en Vivo" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="Licencia MIT" /></a>
</p>

[English](README.md) · [Türkçe](README.tr.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · **Español**

</div>

Motor de reconocimiento óptico de marcas (OMR), generador de hojas ArUco/QR, calificador de exámenes y estudio web en Python. Genera PDFs vectoriales con su `template.json` exacto, escanea fotos móviles o PDFs multipágina, calcula psicometría (TCT) y exporta a CSV, Excel, Moodle, Canvas y boletas PDF.

Pruébalo: [Web Studio en Vivo](https://omrkit-studio.onrender.com/) (plan gratuito de Render: arranque en frío ~20-30 s) o `pip install omrkit`.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="Superposición de verificación en foto móvil" />
      <br />
      <sub>Foto móvil: verde = confianza alta (incluye ✓ y ✗), rojo = marca múltiple, ámbar = cola de revisión.</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="Hoja óptica ArUco y QR generada" />
      <br />
      <sub>PDF vectorial (A4/Carta) con esquinas ArUco [0,1,2,3], código QR y <code>template.json</code> exacto.</sub>
    </td>
  </tr>
</table>

## Qué hace

- **Generación de hojas y listas de clase.** Crea PDFs vectoriales Unicode (A4/Carta) con esquinas ArUco, código QR `OMRKIT:v3` y `template.json`. Con `--roster class.csv` genera paquetes multipágina personalizados por estudiante con burbujas de ID/cuadernillo prerrellenadas.
- **Registro y detección de marcas.** Soporta ArUco de 4 esquinas, recuperación 3 de 4 por homografía de 12 puntos (`aruco_3pt`), marcadores concéntricos, contorno de página (`page_quad`) y ORB/RANSAC. La microalineación Sobel por bloque (`±6px`) absorbe desplazamientos de fotocopia; el filtro de borraduras separa restos de borrador de marcas dobles y lee relleno sólido, marcas (`✓`) y cruces (`✗`).
- **Clave del docente y detección de diseño.** Extrae claves de respuestas directamente desde hojas marcadas por el profesor (`omrkit key-from-sheet`), detecta cuadrículas en formularios en blanco con corrección de inclinación `±12°` (`omrkit detect-layout`), vigila carpetas de escáneres ADF (`omrkit watch`) y migra plantillas `OMRChecker` v1.
- **Calificación, psicometría y exportación.** Reglas estándar y de penalización, múltiples cuadernillos, validadores Luhn y TC Kimlik No, estadísticas TCT (dificultad $p$, discriminación $D$, fiabilidad KR-20) y exportación a CSV, JSON, Excel, Moodle, Canvas y boletas PDF combinadas.
- **Web Studio y API REST.** Interfaz en 6 idiomas (`EN · TR · ZH · DE · RU · ES`) con revisión por teclado (`A-E`, `Backspace`, `↑↓`), escáner por cámara (`getUserMedia`), editor de plantillas y backend FastAPI.

## Inicio Rápido

```bash
pip install omrkit              # Motor CV, generador PDF, ArUco/QR y CLI
pip install "omrkit[all]"       # Incluye Web Studio, FastAPI y Excel

# O ejecutar la imagen de Docker
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

```bash
# Generar hoja imprimible + template.json
omrkit generate --preset standard_mcq_40 -o mi_examen

# Escaneo con detección automática por QR
omrkit scan examples/standard_mcq_40q/scans -o outputs/auto_demo

# Escanear, calificar y exportar
omrkit scan examples/standard_mcq_40q/scans \
  -t examples/standard_mcq_40q/template.json \
  -k examples/standard_mcq_40q/answer_key.json \
  --policy standard \
  --format csv,json,xlsx,scorecards_pdf \
  -o outputs/demo

# Iniciar Web Studio (http://127.0.0.1:8000, OpenAPI: /docs)
omrkit studio
```

## Limitaciones

- Diseñado para hojas de burbujas estructuradas y cuadrículas numéricas; no realiza OCR de texto manuscrito.
- `aruco_3pt` tolera una esquina tapada; hojas con dos esquinas cubiertas, pliegues fuertes sobre burbujas o desenfoque requieren volver a escanear o revisión manual.
- Los formularios impresos fuera de OMRKit no incluyen código QR y requieren crear una plantilla una sola vez con `omrkit detect-layout` o el diseñador visual.

## Licencia

[MIT](LICENSE)
