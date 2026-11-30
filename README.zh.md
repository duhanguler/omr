<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="在线演示" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="MIT License" /></a>
</p>

[English](README.md) · [Türkçe](README.tr.md) · **简体中文** · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Español](README.es.md)

</div>

基于 Python 的光学标记识别（OMR）引擎、ArUco/二维码答题卡生成器、阅卷评分与 Web Studio。可生成带配套 `template.json` 的矢量 PDF 答题卡，识别手机实拍图或多页 PDF，输出 CTT 试题分析，并导出 CSV、Excel、Moodle、Canvas 与合并 PDF 成绩单。

在线体验：[Web Studio 演示](https://omrkit-studio.onrender.com/)（Render 免费层冷启动约 20-30 秒），或运行 `pip install omrkit`。

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="手机实拍扫描校验叠加图" />
      <br />
      <sub>手机实拍扫描：绿色 = 高置信度识别（含 ✓ 与 ✗），红色 = 多涂，琥珀色 = 待人工复核。</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="生成的 ArUco 与二维码答题卡" />
      <br />
      <sub>生成的矢量 A4/Letter PDF：ArUco 四角 [0,1,2,3]、二维码与精确匹配的 <code>template.json</code>。</sub>
    </td>
  </tr>
</table>

## 功能概览

- **答题卡生成与花名册批量套打。** 生成带 ArUco 定位角、`OMRKIT:v3` 二维码与配套 `template.json` 的 Unicode 矢量 PDF（A4/Letter）。通过 `--roster class.csv` 批量生成印有姓名、学号、卷别及预填气泡的整班考卷包。
- **配准与填涂识别。** 支持四角 ArUco、单角遮挡时的 3/4 ArUco 12 点单应恢复（`aruco_3pt`）、同心圆标记、无边框轮廓（`page_quad`）和 ORB/RANSAC。分块 Sobel 微对齐（`±6px`）可校正复印偏移，灰度主导过滤可区分擦除痕迹与真实双选，同时支持涂黑、对号（✓）和叉号（✗）。
- **教师答案卡扫描与空白卡网格检测。** 直接扫描教师手填答案卡生成 `AnswerKey`（`omrkit key-from-sheet`），对倾斜 `±12°` 以内的空白答题卡自动识别气泡布局（`omrkit detect-layout`），支持高速扫描仪目录监听（`omrkit watch`）以及旧版 `OMRChecker` v1 模板迁移。
- **评分、心理测量与导出。** 支持标准评分与倒扣分策略、A/B/C/D 多卷别、Luhn 与 TC Kimlik No 校验、经典测试理论统计（难度 $p$、27% 区分度 $D$、KR-20 信度），导出 CSV、JSON、Excel、Moodle/Canvas 成绩表与整班 PDF 成绩单。
- **Web Studio 与 REST API。** 内置 6 语言界面（`EN · TR · ZH · DE · RU · ES`）、键盘快捷键复核队列（`A-E`、`Backspace`、`↑↓`）、浏览器摄像头扫描（`getUserMedia`）、模板编辑器与 FastAPI 接口。

## 快速开始

```bash
pip install omrkit              # 核心视觉引擎、PDF 生成、ArUco/QR 与 CLI
pip install "omrkit[all]"       # 包含 Web Studio、FastAPI 与 Excel 支持

# 或直接运行 Docker 镜像
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

```bash
# 生成答题卡与 template.json
omrkit generate --preset standard_mcq_40 -o my_exam

# 通过二维码自动匹配模板扫描
omrkit scan examples/standard_mcq_40q/scans -o outputs/auto_demo

# 扫描、评分并导出成绩单
omrkit scan examples/standard_mcq_40q/scans \
  -t examples/standard_mcq_40q/template.json \
  -k examples/standard_mcq_40q/answer_key.json \
  --policy standard \
  --format csv,json,xlsx,scorecards_pdf \
  -o outputs/demo

# 启动本地 Web Studio（http://127.0.0.1:8000，OpenAPI：/docs）
omrkit studio
```

## 限制

- 仅面向结构化填涂答题卡和数字学号网格，不包含手写文字 OCR。
- `aruco_3pt` 最多容忍 1 个定位角被遮挡；两个定位角缺失、填涂区严重折痕或明显运动模糊时需重新拍摄或人工复核。
- 非 OMRKit 生成的已有答题卡不含模板二维码，需先通过 `omrkit detect-layout` 或模板编辑器建立一次模板。

## 许可证

[MIT](LICENSE)
