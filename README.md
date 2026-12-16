# ASTFD-Net — Derin Öğrenme ile Video Yazı Sahteciliği Tespiti

Dijital Görüntü İşleme · Proje 2

**ASTFD-Net**, videolardaki tabela, reklam panosu ve yazı manipülasyonlarını piksel düzeyinde lokalize eden ve videonun sahte olup olmadığına karar veren çift akışlı bir derin öğrenme modelidir. ImageNet ile ön-eğitilmiş bir ResNet-34 RGB kareyi, ikinci bir kodlayıcı ise beş adli (forensic) haritayı işler; öğrenilen bir kapı (gated fusion) iki akışı U-Net kod çözücünün her ölçeğinde birleştirir.

> **Sunum yapacaksan:** [SUNUM_REHBERI.md](SUNUM_REHBERI.md) adım adım neyi, hangi dosyadan, nasıl sunacağını anlatır. Sonuç videoları: [report/videos/](report/videos/) (sunumdaki 2 video) ve [report/videos/tum_videolar/](report/videos/tum_videolar/) (25 videonun hepsi).

## Sonuçlar

15 test videosu (orijinal + manipüle akış birlikte). Hiçbir test sahnesi eğitimde görülmemiştir; karar eşiği sabit 0.5'tir.

| Ölçü | Klasik ASTFD V5 | **ASTFD-Net (derin)** |
|---|---:|---:|
| Piksel F1 (micro) % | 12.19 | **55.93** |
| Piksel F1 (macro) % | 18.89 | **44.92** |
| Precision (micro) % | 11.82 | **58.82** |
| Recall (micro) % | 12.58 | **53.32** |
| IoU (micro) % | 6.49 | **38.82** |
| Yanlış alarm oranı (FPR) % | 0.80 | **0.32** |
| Video düzeyi doğruluk % (50 klip) | 48.0 | **80.0** |
| Video düzeyi ROC-AUC % (50 klip) | 59.4 | **84.6** |

Tüm 25 videoda ASTFD-Net piksel F1: micro %66.38, macro %52.56.

Piksel doğruluğu (pixel accuracy) ana ölçü olarak kullanılmaz: sahte piksellerin oranı %1'in altında olduğu için hiçbir şey işaretlemeyen bir model bile %99'un üzerinde doğruluk alır.

### Ablation (15 test videosu)

| Varyant | Micro F1 % | Macro F1 % | FPR % |
|---|---:|---:|---:|
| Sadece RGB akışı | 51.52 | 42.15 | 0.20 |
| Sadece forensic akışı | 57.80 | 30.99 | 0.38 |
| Gated fusion (iki akış) | 45.58 | 43.29 | 0.42 |
| Gated fusion + sentetik veri | 51.16 | 46.60 | 0.88 |
| **Dördünün ortalaması (ASTFD-Net)** | **55.93** | **44.92** | **0.32** |
| Gated fusion, orijinal split (10 eğitim videosu) | 57.38 | 37.25 | 0.14 |

![F1 karşılaştırması](report/figures/f1_comparison.png)

## Sistem blokları

| Blok | Ne işe yarar |
|---|---|
| 1. Kare örnekleme | Her 5. kareyi alır, uzun kenarı 720 piksele indirir. |
| 2. Adli izler | 5 harita çıkarır: ELA, zamansal fark (STC), SSIM, gürültü tutarsızlığı, temporal quietness (`detection/`). |
| 3. ASTFD-Net | RGB kodlayıcı (ResNet-34) + forensic kodlayıcı; gated fusion her ölçekte birleştirir; U-Net çözücü olasılık haritası üretir (`deep/model.py`). |
| 4. Karar | Olasılık 0.5 eşiğinde maskeye döner; karelerdeki işaretli alan oranının 90. yüzdeliği video düzeyi kararı verir. |

## Repo rehberi: neye, nereden bakılır

Aşağıdaki yollar, amacına göre nereden başlaman gerektiğini gösterir. İlk iki bölüm için kurulum gerekmez; her şey GitHub'da tıklayarak açılır.

### 1. Sadece sonuçları görmek (kurulum yok)

| Ne | Nerede | İçinde ne var |
|---|---|---|
| Özet tablo | Bu sayfa, [Sonuçlar](#sonuçlar) | Klasik yöntem ile ASTFD-Net'in tüm ölçülerde karşılaştırması |
| Tam rapor | [report/main.pdf](report/main.pdf) | Problem, veri, model mimarisi, deney protokolü, ana sonuçlar, ablation, video düzeyi tespit, nitel örnekler, sınırlamalar |
| Sunum | [report/ASTFD-Net_Sunum.pptx](report/ASTFD-Net_Sunum.pptx) | Türkçe sunum (GitHub'da "View raw" ile indirilir) |
| Savunma notları | [report/SAVUNMA_NOTLARI.md](report/SAVUNMA_NOTLARI.md) | 1 dakikalık özet, ezberlenecek sayılar, terimlerin sade anlatımı, beklenen sorular ve cevapları, kısıtlar |
| Sunum rehberi | [SUNUM_REHBERI.md](SUNUM_REHBERI.md) | Sayfa sayfa: hangi dosya açılır, ne söylenir, hoca sorarsa cevap |
| Tüm sonuç videoları (25) | [report/videos/tum_videolar/](report/videos/tum_videolar/) | Her video için `<video numarası>_sonuc.mp4`; tek modelle (gated fusion, 5 katlı çapraz doğrulama) üretildi, her video onu görmemiş modelle |
| Sonuç videoları | [report/videos/](report/videos/) | `video19_sonuc.mp4`, `video17_sonuc.mp4`: 6 panelli sonuç videoları (üst: orijinal, girdi, gerçek maske; alt: klasik V5, ASTFD-Net, olasılık haritası) |
| Grafikler | [report/figures/](report/figures/) | `f1_comparison.png` tüm yöntemlerin F1'i · `per_video_f1.png` video başına F1 · `ablation.png` varyant karşılaştırması · `training_loss.png` eğitim kaybı · `qualitative_*.jpg` örnek kareler |
| Ham sayılar | [report/numbers.json](report/numbers.json) | Rapordaki her sayının makinece okunur hali (piksel ve video düzeyi) |

`qualitative_*.jpg` görsellerinin her birinde sırasıyla: orijinal kare (sadece okuyucu için), modele giren sahte kare, doğru maske, klasik ASTFD V5 maskesi, ASTFD-Net maskesi ve ASTFD-Net olasılık haritası. Sayı, video kimliğidir (ör. `qualitative_19.jpg` = video 19).

### 2. Veri setini incelemek

| Ne | Nerede |
|---|---|
| Orijinal videolar (25) | [originals/](originals/) |
| Sahte (manipüle) videolar (25) | [manipulated/](manipulated/) |
| Doğru maskeler (25, beyaz = sahte piksel) | [masks/](masks/) |
| Her video için önce / sonra / maske karşılaştırması | [comparisons/dataset_boards/](comparisons/dataset_boards/) (`<video>.png`) |
| Eğitim / doğrulama / test ayrımı | [docs/splits.json](docs/splits.json) |
| Veri seti koşul kontrolü (çözünürlük, süre, aktif manipülasyon) | [detection_results/dataset_check.csv](detection_results/dataset_check.csv) |

Videolar Git LFS ile saklanır: GitHub'da dosyayı açıp **Download** ile tek tek indirilebilir, ya da aşağıdaki kurulumdaki `git lfs pull` hepsini indirir.

### 3. Derin öğrenme kodu: `deep/`

Dosyalar çalıştırma sırasıyla:

| Sıra | Dosya | Ne yapar |
|---:|---|---|
| 1 | [deep/cache.py](deep/cache.py) | Her örneklenen kare için RGB, 5 adli harita ve maskeyi hesaplayıp diske yazar (CPU, en uzun adım) |
| 2 | [deep/pack.py](deep/pack.py) | Önbelleği video başına tek bir diziye paketler, eğitimde disk okumasını hızlandırır |
| 3 | [deep/synth.py](deep/synth.py) | İsteğe bağlı: eğitim videolarından sentetik sahte yazı klipleri üretir (veri artırma) |
| 4 | [deep/model.py](deep/model.py) | **Modelin kendisi:** ResNet-34 RGB kodlayıcı, forensic kodlayıcı, her ölçekte kapılı birleşim, U-Net çözücü |
| 5 | [deep/data.py](deep/data.py) | Video düzeyinde fold'lar, eğitim kırpıntılarının örneklenmesi, veri yükleme |
| 6 | [deep/train.py](deep/train.py) | Eğitim döngüsü (GPU, karışık hassasiyet); bitince test videoları için olasılık haritaları yazar |
| 7 | [deep/ensemble.py](deep/ensemble.py) | Birden çok modelin olasılık haritalarının ortalamasını alır (final ASTFD-Net = 4 varyant) |
| 8 | [deep/evaluate.py](deep/evaluate.py) | Piksel düzeyi metrikler: precision, recall, F1, IoU, FPR (micro ve macro) |
| 9 | [deep/video_level.py](deep/video_level.py) | Video düzeyi karar: "bu klip sahte mi?" — doğruluk ve ROC-AUC |
| 10 | [deep/make_video.py](deep/make_video.py) | Girdi, doğru maske, ASTFD V5 ve ASTFD-Net'i yan yana gösteren sonuç videoları üretir |
| 11 | [deep/report_figures.py](deep/report_figures.py) | Rapor ve sunumdaki grafikleri ve `report/numbers.json` dosyasını üretir |
| – | [report/make_slides.py](report/make_slides.py) | Sunum dosyasını (`.pptx`) figürlerden ve sonuç videolarından oluşturur |

### 4. Adli özellikler ve klasik yöntem: `detection/`

Derin model, adli haritaları bu klasördeki kodla çıkarır. Klasik ASTFD V5 de buradadır.

| Dosya | Ne yapar |
|---|---|
| [detection/features.py](detection/features.py) | Kör kare özellikleri: ELA, hareket hizalama, zamansal fark (STC), lokal SSIM, gürültü tutarsızlığı |
| [detection/quiet.py](detection/quiet.py) | Temporal quietness: ekrana sabitlenmiş, çevresine göre anormal derecede durağan bölgeleri bulur |
| [detection/proposed.py](detection/proposed.py) | Klasik ASTFD V5: kanıtları elle yazılmış kurallarla birleştirir (`proposed_v2/v3/v4.py` geliştirme geçmişi) |
| [detection/engine.py](detection/engine.py) | Kare kare çalışan tespit motoru; yalnızca kare ve zaman adımı alır |
| [detection/run_detection.py](detection/run_detection.py) | Klasik yöntemin komut satırı aracı: `inspect`, `detect`, `evaluate`, `calibrate`, `ablate` |
| [detection/evaluate.py](detection/evaluate.py) | Piksel düzeyi TP/FP/FN/TN sayımı ve metrikler (derin model de bunu kullanır) |
| [detection/utils.py](detection/utils.py) | Proje yolları, video bulma ve okuma |

### 5. Diğer klasörler

| Klasör | İçinde ne var |
|---|---|
| [detection_results/](detection_results/) | Klasik yöntemin deney çıktıları: `final_test/` test sonuçları, `final_calibration/` seçilen eşikler, `final_ablation/` bileşen çıkarma deneyi, `figures/` grafikler; `v3_*`, `v4_*`, `v5_*` geliştirme sürümleri |
| [scripts/](scripts/) | `pipeline.py` veri setini üreten betik · `verify.py` veri seti koşul kontrolü · `make_comparisons.py` karşılaştırma görselleri · `analyze_final_results.py` klasik sonuç grafikleri · `generate_qualitative.py` nitel örnekler |
| [tests/](tests/) | Otomatik testler: `python -m unittest discover -s tests -v` |
| [docs/](docs/) | `METHOD_TR.md` yöntem açıklaması · `ASTFD_V3/V4/V5_TR.md` sürüm notları · `TEST_REPORT_TR.md` test raporu · `rapor/` klasik V5 raporu (PDF) · `sunum/` klasik V5 sunumu (`ASTFD_V5_Final_Sunum.pptx`) ve raporu · `calistirma-rehberi/` klasik V5 çalıştırma rehberi (PDF) |

### 6. Repoda olmayanlar

Boyut nedeniyle şunlar GitHub'a yüklenmemiştir; hepsi aşağıdaki [Derin modeli çalıştırma](#derin-modeli-çalıştırma) komutlarıyla yeniden üretilir:

- `runs/`: eğitilmiş model ağırlıkları (`model.pt`) ve test videoları için olasılık haritaları
- `cache/`, `cache_syn/`: adli harita önbelleği ve sentetik klipler

## Veri seti

25 video seti, toplam 75 video dosyası: 25 orijinal MP4, 25 manipüle MP4, 25 ground-truth MKV. `inspect` kontrolünde tüm setler çözünürlük (en az 512×512), süre (en az 15 saniye) ve aktif manipülasyon süresi (en az 5 saniye) koşullarını sağlamıştır.

| Grup | Sayı | Video kimlikleri |
|---|---:|---|
| Development | 5 | bklva2000, istkll-kryms, ortiz-sign, plaka, starbucks-sign |
| Validation | 5 | 2, 6, 16, 21, 23 |
| Test | 15 | 1, 3, 4, 5, 7, 8, 9, 10, 17, 18, 19, 20, 22, 24, 25 |

Gruplar `docs/splits.json` dosyasında tanımlıdır. Kimlikler ayrıdır; kaynak görüntülerin bağımsızlığı ve önceki geliştirme sırasında kullanılıp kullanılmadığı ayrıca doğrulanmalıdır. Kaynak video kullanım ve yeniden dağıtım izinleri kontrol edilmelidir.

## Kurulum (Windows / PowerShell)

Python 3.10, Git ve Git LFS kurulu olmalıdır. Videolar Git LFS ile repoda bulunur. GPU (CUDA) eğitim için önerilir.

```powershell
git lfs install
git clone https://github.com/Ridvan013/astfd-net-video-forgery.git
cd astfd-net-video-forgery
git lfs pull
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

## Derin modeli çalıştırma

```powershell
$python = ".\.venv\Scripts\python.exe"
& $python -m deep.cache --workers 8          # adli haritaları her örneklenen kare için hesaplar (CPU)
& $python -m deep.pack                       # önbelleği hızlı eğitim için tek diziye paketler
& $python -m deep.synth --variants 2 --workers 6 # (isteğe bağlı) sentetik sahte klipler üretir
& $python -m deep.train --protocol cv --fold 0 --name cv_both   # gated fusion; fold 0..4 için tekrarlanır (GPU)
& $python -m deep.train --protocol cv --fold 0 --mode rgb --name cv_rgb
& $python -m deep.train --protocol cv --fold 0 --mode forensic --name cv_for
& $python -m deep.train --protocol cv --fold 0 --synthetic cache_syn --name cv_syn
& $python -m deep.train --protocol official --name official_both # 10 eğitim / 15 test split'i
& $python -m deep.ensemble --runs cv_both cv_syn cv_rgb cv_for --name cv_ens4 # varyantların ortalaması
& $python -m deep.evaluate --name cv_ens4    # piksel düzeyi metrikler
& $python -m deep.video_level --name cv_ens4 # video düzeyi doğruluk / ROC-AUC
& $python -m deep.make_video --name cv_ens4 # sonuç videoları
```

Protokol: 25 video, video düzeyinde 5 katlı çapraz doğrulama; her video, onu (orijinal ve manipüle hali ve ondan türetilmiş sentetik klipler dahil) hiç görmemiş bir modelle tahmin edilir. Eğitim adımı, öğrenme hızı ve augmentasyon ilk değerlendirmeden önce sabitlenmiştir.

## Proje yapısı

```text
astfd-net-video-forgery/
  originals/           Orijinal videolar (LFS)
  manipulated/         Manipüle videolar (LFS)
  masks/               Ground-truth maskeler (LFS)
  comparisons/         Dataset karşılaştırmaları
  deep/                ASTFD-Net: önbellek, model, eğitim, değerlendirme
  detection/           Adli özellik çıkarımı ve klasik ASTFD V5
  report/              Rapor (PDF + LaTeX), sunum, savunma notları, figürler
  scripts/             Dataset üretimi ve analiz araçları
  tests/               19 otomatik test
  docs/                Teknik belgeler ve splits.json
  detection_results/   Seçili deney çıktıları ve grafikler
  requirements.txt
  README.md
```

`detection/proposed.py` final V5 implementasyonudur; önceki sürümler geliştirme geçmişidir. `scripts/pipeline.py` eski dataset üretim iş akışına aittir; mevcut videoları yeniden üretmek için çalıştırılması gerekmez. Tüm eski deneylerin büyük görsel çıktıları repository'de bulunmayabilir.

## Sınırlamalar

- 25 video küçük bir veri setidir; tek bir video ortalamayı birkaç puan oynatabilir. Her varyant bir kez eğitilmiştir.
- 25 videonun 7'sinde F1 %7'nin altında kalır; görsel olarak kusursuz değiştirmeler (ör. video 5) kaçırılabilir.
- Video düzeyinde %80 doğruluk otomatik karar için yeterli değildir: temiz tabelalı orijinal klipler bazen işaretlenir.
- Eğitilmiş model ağırlıkları (`runs/`) boyut nedeniyle repoda yoktur; yukarıdaki komutlarla yeniden üretilir.

## Klasik temel yöntem: ASTFD V5 (karşılaştırma için)

ASTFD-Net'in kullandığı adli haritalar bu klasik yöntemden gelir. Ayrıntılar aşağıda.

<details>
<summary>ASTFD V5 yöntemi, çalıştırma komutları ve sonuçları</summary>

### Yöntem

ASTFD V5; JPEG yeniden sıkıştırma hatası (ELA), Haar wavelet, hareket dengeleme, temporal residual, lokal SSIM ve noise inconsistency bulgularını kullanır. ELA tabanlı ana skoru bağlamsal karşılaştırma, güvenilirlik ağırlıkları, text prior, region completion, adaptive peak ve temporal persistence ile destekler.

Önerilen Contextual Temporal Quietness bileşeni, görüntü koordinatlarında düşük renk değişiminin çevreye göre anormal derecede kalıcı olduğu bölgeleri araştırır. 15×15 lokal pencere, 61×61 çevre halkası ve Sobel kenar desteği kullanılır. Bu kanıt ana skorla maksimum operatörüyle birleştirilir. Eşikleme ve morfolojik iyileştirme sonunda ikili maske elde edilir. Düşük zamansal değişim kavramı tek başına yeni değildir; katkı, tabela manipülasyonlarına yönelik bu bağlamsal tasarım ve birleşimidir.

| CLI yöntemi | Açıklama | Validation eşiği |
|---|---|---:|
| ela | JPEG residual + Haar soft threshold | 0.50 |
| stc | Motion-compensated yüksek temporal residual | 0.18 |
| noise | Haar HH, blok MAD ve lokal noise inconsistency | 0.60 |
| ssim | İki ölçekli motion-aligned local SSIM | 0.06 |
| fusion | ELA, STC ve SSIM basit birleşimi | 0.18 |
| stc_bidir | İki yönlü bağlamsal temporal residual | 0.14 |
| astfd | Önerilen ASTFD V5 | 0.50 |

Baseline yöntemleri literatürden uyarlanmıştır; makalelerin birebir reprodüksiyonu değildir.


### Hızlı çalıştırma

Önce yalnızca bir development videosunda 10 örnek kare ile kontrol edin:

```powershell
& $python -m detection.run_detection evaluate --video starbucks-sign --methods astfd --stride 5 --max-side 720 --max-samples 10 --out detection_results/demo_smoke
```

Tek video üzerinde blind detection (ground truth gerekmez):

```powershell
& $python -m detection.run_detection detect --input manipulated/starbucks-sign_manip.mp4 --methods astfd --stride 5 --max-side 720 --thresholds detection_results/final_calibration/thresholds_final.json --out detection_results/demo_blind
```

Kendi videonuzu denemek için `--input` yolunu değiştirin. İsteğe bağlı `--save-masks` örneklenen karelerin FFV1 maskesini kaydeder. `detect` komutu ground truth olmadan F1 hesaplamaz. Örnek heatmap, overlay ve predicted mask görüntüleri sonuç dizininde bulunur.

### Deneyleri yeniden üretme (isteğe bağlı)

Mevcut sonuçları ezmemek için yeni çıktı dizinleri kullanın. Aşağıdaki uzun deneyleri yalnızca gerekli ise çalıştırın.

```powershell
& $python -m detection.run_detection inspect --out detection_results/repro_audit
& $python -m detection.run_detection calibrate --split validation --splits docs/splits.json --stride 5 --max-side 720 --methods ela stc noise ssim fusion stc_bidir astfd --out detection_results/repro_calibration
& $python -m detection.run_detection evaluate --split test --splits docs/splits.json --thresholds detection_results/final_calibration/thresholds_final.json --stride 5 --max-side 720 --methods ela stc noise ssim fusion stc_bidir astfd --out detection_results/repro_test
& $python -m detection.run_detection ablate --split test --splits docs/splits.json --thresholds detection_results/final_calibration/thresholds_final.json --stride 5 --max-side 720 --methods astfd --out detection_results/repro_ablation
```

Yukarıdaki test ve ablation komutları kayıtlı final eşikleri kullanır; yeni kalibrasyonu değerlendirmek isterseniz eşik yolunu `detection_results/repro_calibration/thresholds.json` olarak değiştirin. Kalibrasyon 13 eşik adayı arasından pooled F1 en yüksek olanı seçer; eşitlikte düşük FPR, ardından yüksek eşik tercih edilir. Test verisi eşik seçiminde kullanılmaz. Ablation sekiz konfigürasyonda toplam 240 video işlemi yapar; çok uzun sürebilir. Inference uzun kenarı en fazla 720 piksele indirir, skorlar native boyuta geri ölçeklenerek değerlendirilir. Stride 5 her beşinci kareyi işler; farklı FPS değerlerinde zaman aralığı değişir.

### Final sonuçları

15 test seti, original ve manipulated girişler birlikte. Micro metrikler tüm piksel confusion count'larını birleştirir; macro metrikler her video setine eşit ağırlık verir (orijinal ve manipüle confusion count'ları önce set bazında birleştirilir; tanımsız oranlar sıfır kabul edilir).

| Yöntem | Precision (micro) % | Recall (micro) % | F1 (micro) % | IoU (micro) % | FPR (micro) % | F1 (macro) % |
|---|---:|---:|---:|---:|---:|---:|
| astfd | 11.82 | 12.58 | 12.19 | 6.49 | 0.80 | 18.89 |
| ela | 13.12 | 10.55 | 11.69 | 6.21 | 0.59 | 11.39 |
| fusion | 1.73 | 18.49 | 3.17 | 1.61 | 8.92 | 3.61 |
| stc_bidir | 1.62 | 19.50 | 2.98 | 1.51 | 10.09 | 3.16 |
| stc | 0.91 | 9.75 | 1.67 | 0.84 | 9.01 | 2.28 |
| ssim | 0.48 | 4.47 | 0.87 | 0.44 | 7.85 | 1.07 |
| noise | 0.07 | 0.11 | 0.09 | 0.04 | 1.27 | 0.11 |

ASTFD, micro ve macro F1 bakımından en yüksek sonucu almıştır. ELA'ya göre micro F1 farkı yaklaşık 0.50 yüzde puanı, macro F1 farkı 7.50 yüzde puanıdır. 15 test setinde ASTFD 9, ELA 3 kez daha yüksek F1 vermiş; 3 sonuç eşit çıkmıştır. Mutlak tespit performansı sınırlıdır; sonuçlar genel amaçlı güvenilir bir adli tespit sistemi iddiası taşımaz.

### Ablation (sabit ASTFD eşiği: 0.50)

| Kapatılan bileşen | Micro F1 % | Macro F1 % |
|---|---:|---:|
| none | 12.19 | 18.89 |
| context | 12.76 | 18.58 |
| peak | 12.17 | 18.90 |
| weights | 12.27 | 18.75 |
| text | 10.09 | 11.72 |
| persistence | 12.34 | 18.83 |
| refine | 12.18 | 18.88 |
| quiet | 11.00 | 17.81 |

Text-aware scoring ve region completion birlikte en büyük macro katkıyı verir. Quietness bileşeni hem micro hem macro F1'i artırmıştır. Diğer bileşenlerin katkıları küçük veya karışıktır. Test sonuçları kullanılarak model veya eşikler değiştirilmemiştir.

### Hazır sonuçları inceleme ve grafik üretme

```powershell
& $python scripts/analyze_final_results.py
& $python scripts/generate_qualitative.py
```

İlk script kayıtlı CSV/JSON verilerini doğrular ve 8 grafik üretir. İkinci script 25 dataset ve 15 test karşılaştırma panosu üretir; detection çalıştırmaz. GitHub'a dahil edilen ASTFD önizlemelerini ve dataset videolarını kullanır. Gerekli dosyalar mevcut değilse hata verebilir.

- `detection_results/final_calibration/thresholds_final.json`: kayıtlı 7 eşik
- `detection_results/final_test/summary_metrics.csv`: final micro sonuçları
- `detection_results/final_ablation/summary_metrics.csv`: ablation sonuçları
- `detection_results/figures/`: CSV tablolar, PNG/SVG grafikler ve nitel örnekler
- `comparisons/dataset_boards/`: dataset örnekleri

![Final F1 comparison](detection_results/figures/01_test_f1_comparison.png)

![Micro and macro F1](detection_results/figures/02_micro_vs_macro.png)


### Sınırlamalar (klasik ASTFD V5)

- Güçlü doğal kenarlar, yazılar ve aydınlatmalar false positive üretebilir.
- Region completion fazla geniş maske oluşturabilir; düz iç bölgeler kaçırılabilir.
- 4K görüntüyü küçültme ve farklı FPS değerleri ince bulguları etkileyebilir.
- Ekran koordinatlarındaki quietness iyi hareket takibi yapılan forgery'lerde zayıf kalabilir.
- Maskelerin panel veya karakter bazında anotasyonu ve kaynak çeşitliliği sonuçları etkiler.
- Validation F1 %46.89 iken test micro F1 %12.19'dur; genelleme sınırlıdır.


</details>

## Literatür

- Jeronymo, Borges & Coelho (2017), [Image forgery detection by semi-automatic wavelet soft-thresholding with error level analysis](https://www.sciencedirect.com/science/article/pii/S0957417417303664).
- Lin & Tsay (2014), [A passive approach for effective detection and localization of region-level video forgery with spatio-temporal coherence analysis](https://www.sciencedirect.com/science/article/abs/pii/S1742287614000310).
- Mahdian & Saic (2009), [Using noise inconsistencies for blind image forensics](https://www.sciencedirect.com/science/article/pii/S0262885609000146).
- Wang et al. (2004), [Image quality assessment: From error visibility to structural similarity](https://eceweb.uwaterloo.ca/~z70wang/publications/ssim.html).
