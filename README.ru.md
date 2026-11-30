<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="Онлайн-демо" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="MIT License" /></a>
</p>

[English](README.md) · [Türkçe](README.tr.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · **Русский** · [Español](README.es.md)

</div>

Движок оптического распознавания отметок (OMR), генератор бланков с маркерами ArUco/QR, модуль оценивания и веб-студия на Python. Генерирует векторные PDF-бланки с точным `template.json`, сканирует фото со смартфона и многостраничные PDF, рассчитывает статистику CTT и экспортирует результаты в CSV, Excel, Moodle, Canvas и PDF-карточки.

Попробовать: [Web Studio онлайн](https://omrkit-studio.onrender.com/) (бесплатный тариф Render: холодный старт ~20-30 с) или `pip install omrkit`.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="Распознавание фото со смартфона" />
      <br />
      <sub>Фото со смартфона: зелёный = уверенное распознавание (включая ✓ и ✗), красный = двойная отметка, жёлтый = очередь проверки.</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="Сгенерированный векторный бланк ArUco и QR" />
      <br />
      <sub>Векторный PDF (A4/Letter) с маркерами ArUco [0,1,2,3], QR-кодом и файлом <code>template.json</code>.</sub>
    </td>
  </tr>
</table>

## Возможности

- **Генерация бланков и списки класса.** Создаёт векторные Unicode-PDF (A4/Letter) с углами ArUco, QR-кодом `OMRKIT:v3` и точным `template.json`. С `--roster class.csv` формирует персонализированный многостраничный PDF-пакет с данными учеников и предзаполненными кружками ID/варианта.
- **Выравнивание и распознавание отметок.** Поддерживает 4-угловой ArUco, восстановление по 3 из 4 углов через 12-точечную гомографию (`aruco_3pt`), концентрические маркеры, контур страницы (`page_quad`) и ORB/RANSAC. Поблочное микровыравнивание Собеля (`±6px`) компенсирует сдвиг копира, а фильтр следов ластика отличает стёртый карандаш от двойной отметки и распознаёт закрашивание, галочки (`✓`) и крестики (`✗`).
- **Ключ с бумажного бланка и поиск сеток.** Извлекает ключ ответов из заполненного учителем бланка без ручного JSON (`omrkit key-from-sheet`), определяет сетки на пустых формах с коррекцией наклона `±12°` (`omrkit detect-layout`), отслеживает папку сканера (`omrkit watch`) и конвертирует шаблоны `OMRChecker` v1.
- **Оценивание, психометрика и экспорт.** Стандартные и штрафные схемы, несколько вариантов, валидаторы Luhn и TC Kimlik No, статистика CTT (трудность $p$, дискриминативность $D$, KR-20) и экспорт в CSV, JSON, Excel, Moodle, Canvas и сводный PDF карточек.
- **Web Studio и REST API.** Интерфейс на 6 языках (`EN · TR · ZH · DE · RU · ES`) с проверкой спорных полей с клавиатуры (`A-E`, `Backspace`, `↑↓`), сканером с веб-камеры (`getUserMedia`), редактором шаблонов и FastAPI.

## Быстрый старт

```bash
pip install omrkit              # Ядро CV, генератор PDF, ArUco/QR и CLI
pip install "omrkit[all]"       # Включая Web Studio, FastAPI и Excel

# Или запуск Docker-образа
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

```bash
# Сгенерировать бланк и template.json
omrkit generate --preset standard_mcq_40 -o exam_pack

# Сканирование с автоопределением шаблона по QR
omrkit scan examples/standard_mcq_40q/scans -o outputs/auto_demo

# Сканирование, оценивание и экспорт
omrkit scan examples/standard_mcq_40q/scans \
  -t examples/standard_mcq_40q/template.json \
  -k examples/standard_mcq_40q/answer_key.json \
  --policy standard \
  --format csv,json,xlsx,scorecards_pdf \
  -o outputs/demo

# Запустить Web Studio (http://127.0.0.1:8000, OpenAPI: /docs)
omrkit studio
```

## Ограничения

- Предназначен только для структурированных бланков с кружками и числовых сеток; распознавание рукописного текста (OCR) не выполняется.
- `aruco_3pt` допускает перекрытие одного угла; бланки с двумя закрытыми углами, сильными заломами или смазанным фокусом требуют повторного скана или ручной проверки.
- Бланки, напечатанные вне OMRKit, не содержат QR-кода и требуют одноразовой настройки шаблона через `omrkit detect-layout` или редактор.

## Лицензия

[MIT](LICENSE)
