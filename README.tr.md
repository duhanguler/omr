<div align="center">

# OMRKit

<p>
  <a href="https://github.com/duhanguler/omr/actions/workflows/ci.yml"><img src="https://github.com/duhanguler/omr/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://pypi.org/project/omrkit/"><img src="https://img.shields.io/pypi/v/omrkit?style=flat-square&color=18181b&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://omrkit-studio.onrender.com/"><img src="https://img.shields.io/badge/Canl%C4%B1%20Demo-Web%20Studio-0D7A52?style=flat-square&logo=render&logoColor=white" alt="Canlı Demo" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-18181b?style=flat-square" alt="MIT Lisansı" /></a>
</p>

[English](README.md) · **Türkçe** · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Español](README.es.md)

</div>

Python ile yazılmış optik form okuma (OMR) motoru, ArUco/QR destekli PDF form üreteci, sınav değerlendirme aracı ve web arayüzü. Eşleşen şablonuyla vektörel optik formlar üretir, telefon fotoğraflarını veya çok sayfalı PDF'leri tarar, madde psikometrisi (CTT) hesaplar ve CSV, Excel, Moodle, Canvas ve PDF karne çıktıları üretir.

Deneyin: [Canlı Web Studio](https://omrkit-studio.onrender.com/) (Render ücretsiz katmanında ilk açılış ~20-30 sn sürebilir) veya `pip install omrkit`.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/scan_overlay_demo.jpg" alt="Telefon taraması doğrulama görseli" />
      <br />
      <sub>Telefon fotoğrafı taraması: yeşil = yüksek güven (✓ ve ✗ dahil), kırmızı = çift işaretleme, amber = inceleme kuyruğu.</sub>
    </td>
    <td width="46%" align="center">
      <img src="https://raw.githubusercontent.com/duhanguler/omr/main/docs/assets/generated_sheet_preview.jpg" alt="Üretilen ArUco ve QR optik cevap kağıdı" />
      <br />
      <sub>Üretilen vektörel A4/Letter PDF: ArUco köşeleri [0,1,2,3], QR rozeti ve eşleşen <code>template.json</code>.</sub>
    </td>
  </tr>
</table>

## Özellikler

- **Form üretimi ve sınıf listesi birleştirme.** Türkçe Unicode (`İ, Ş, Ğ, Ü, Ö, Ç`) destekli A4/Letter vektörel PDF, ArUco köşeleri, `OMRKIT:v3` QR kodu ve eşleşen `template.json` üretir. `--roster class.csv` ile her öğrenciye özel ad, numara, kitapçık ve ön-doldurulmuş ID balonları içeren çok sayfalı PDF paketi oluşturur.
- **Hizalama ve işaret algılama.** 4 köşe ArUco, 1 köşe kapandığında 3/4 ArUco 12 nokta homografisi (`aruco_3pt`), konsantrik işaretçiler, kenarlıksız sayfa konturu (`page_quad`) ve ORB/RANSAC hizalaması destekler. Blok bazlı Sobel mikro hizalama (`±6px`) fotokopi kaymalarını düzeltir; koyuluk baskınlığı filtresi silinmiş kurşun kalem izlerini çift işaretlemeden ayırır; tam boyama, tik (`✓`) ve çarpı (`✗`) işaretlerini okur.
- **Cevap anahtarı tarama ve şablon keşfi.** Öğretmenin doldurduğu cevap kağıdından JSON yazmadan anahtar çıkarır (`omrkit key-from-sheet`), boş formlardan `±12°` eğiklik düzeltmeli şablon üretir (`omrkit detect-layout`), ADF tarayıcı klasörünü canlı izler (`omrkit watch`) ve eski `OMRChecker` v1 şablonlarını dönüştürür.
- **Türkiye sınav ön ayarları ve psikometri.** `turkish_exam_50` (50 soru, TC Kimlik No sağlama kontrolü), `turkish_yks_120` (120 soru), YKS/TYT/KPSS (4 yanlış 1 doğruyu götürür) ve LGS (3 yanlış 1 doğruyu götürür) kuralları, madde güçlüğü ($p$), ayırt edicilik ($D$), KR-20 güvenirliği ve CSV/Excel/Moodle/Canvas/PDF karne dışa aktarımı.
- **6 dilli Web Studio ve REST API.** Klavye kısayollu inceleme kuyruğu (`A-E`, `Backspace`, `↑↓`), tarayıcı kamera tarayıcısı (`getUserMedia`), etkileşimli şablon düzenleyici ve FastAPI uç noktaları.

## Hızlı Başlangıç

```bash
pip install omrkit              # Çekirdek CV motoru, PDF üreteci, ArUco/QR, CLI
pip install "omrkit[all]"       # Web Studio, FastAPI ve Excel desteği dahil

# Veya Docker imajı ile doğrudan çalıştırma
docker run -p 8000:8000 ghcr.io/duhanguler/omr:latest
```

```bash
# Türkçe 50 soruluk optik form + template.json üret
omrkit generate --preset turkish_exam_50 -o deneme_sinavi

# QR ile şablon belirtmeden tarama
omrkit scan examples/standard_mcq_40q/scans -o outputs/auto_demo

# Gerçek 50 soruluk telefon taramaları + YKS puanlama + PDF karneler
omrkit scan examples/turkish_exam_50q/scans \
  -t examples/turkish_exam_50q/template.json \
  -k examples/turkish_exam_50q/answer_key.json \
  --policy yks_tyt \
  --format csv,json,xlsx,scorecards_pdf \
  -o outputs/turkish_demo

# Yerelde Web Studio başlat (http://127.0.0.1:8000, OpenAPI: /docs)
omrkit studio
```

Fotoğraflardan GPS/cihaz EXIF verisini temizleyip yönü piksellere sabitlemek için:

```bash
omrkit strip-exif ham_fotograflar/ -o temiz_fotograflar/
```

## Kısıtlar

- Yalnızca çoktan seçmeli balon ve sayısal kodlama ızgaraları içindir; el yazısı OCR yapmaz.
- `aruco_3pt` tek bir kapalı köşeyi telafi eder; iki köşesi kapalı, balon satırlarından derin kırışmış veya bulanık fotoğraflar yeniden tarama ya da manuel kontrol gerektirir.
- OMRKit dışında basılmış mevcut formlarda QR kodu bulunmadığı için `omrkit detect-layout` veya şablon düzenleyici ile tek seferlik şablon oluşturulmalıdır.

## Lisans

[MIT](LICENSE)
