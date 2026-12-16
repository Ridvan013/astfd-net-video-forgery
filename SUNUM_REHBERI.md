# Sunum rehberi: neyi, nereden, nasıl sunacağız

Bu dosya sunumu adım adım anlatır: her adımda **hangi dosya açılır**, **ne söylenir** ve **hoca sorarsa ne cevap verilir**. Bütün dosyalar bu repoda; yollar repo köküne göredir.

## Hazırlık (sunumdan önce, bir kez)

```powershell
git lfs install
git clone https://github.com/Ridvan013/astfd-net-video-forgery.git
cd astfd-net-video-forgery
git lfs pull          # videoları indirir
```

Git kullanmadan: GitHub sayfasında **Code → Download ZIP** de olur, ama videolar ZIP'e girmez; gereken videoları GitHub'da dosyaya tıklayıp **Download** ile tek tek indir.

Sunumda açık tutulacak dosyalar:

| Ne | Dosya |
|---|---|
| Sonuç videosu 1 | `report/videos/video19_sonuc.mp4` |
| Sonuç videosu 2 | `report/videos/video17_sonuc.mp4` |
| Doğruluk grafiği | `report/figures/f1_comparison.png` |
| Rapor (yedek, soru gelirse) | `report/main.pdf` |
| Savunma notları (ezber sayılar, soru-cevap) | `report/SAVUNMA_NOTLARI.md` |

Hazır, ayrıntılı bir PowerPoint de var: `report/ASTFD-Net_Sunum.pptx` (16 slayt, 2 video gömülü). Aşağıdaki akış onun kısa halidir; ister o dosyayla ister bu sırayla dosyaları açarak sun.

---

## Sayfa 1 · Giriş: problem ve sonuç (≈1 dk)

**Göster:** GitHub'daki repo ana sayfası (README'nin en üstündeki sonuç tablosu).

**Söyle:**
- Videolarda tabela, reklam panosu ve yazılar başka bir yazıyla değiştirilmiş. Amaç sahte yazıyı bulmak: hem **nerede** olduğunu (piksel düzeyi) hem de **video sahte mi** sorusunu (video düzeyi).
- Önceki yöntemimiz ASTFD V5 elle yazılmış kurallar kullanıyordu; sonucu düşüktü ve derin öğrenme yoktu.
- Yeni yöntemimiz ASTFD-Net: aynı adli izleri kullanıp birleştirmeyi bir sinir ağına öğrettik. Video doğruluğu **%48 → %80**, piksel F1 **%12 → %56**.

---

## Sayfa 2 · Yöntem: dört blok, kodda nerede (≈2 dk)

**Göster:** README'deki "Sistem blokları" tablosu, sonra GitHub'da `deep/` klasörü.

| Blok | Ne yapar | Kodda nerede |
|---|---|---|
| 1. Kare örnekleme | Her 5. kare alınır, 720 piksele küçültülür | `deep/cache.py` |
| 2. Adli izler | 5 harita çıkarır: ELA (sıkıştırma hatası), zamansal fark, SSIM, gürültü, sessizlik | `detection/features.py`, `detection/quiet.py` |
| 3. ASTFD-Net (derin model) | Bir kol görüntüye (ResNet-34), bir kol adli izlere bakar; kapı ikisini birleştirir; U-Net sahte bölge haritası çizer | `deep/model.py` (model), `deep/train.py` (eğitim) |
| 4. Sonuç | Haritayı 0,5 eşikle maskeye çevirir, video kararı verir, sonuç videosu üretir | `deep/evaluate.py`, `deep/video_level.py`, `deep/make_video.py` |

**Söyle:**
- Klasik kısım sahteciliğin izlerini çıkarıyor, derin öğrenme bu izleri nasıl birleştireceğini veriden öğreniyor.
- Model önceden ImageNet'te eğitilmiş ResNet-34 kullanıyor, çünkü 25 video sıfırdan öğrenmek için az.
- Test adil: 5 katlı çapraz doğrulama; her video, onu hiç görmemiş bir modelle test ediliyor.

**Hoca "bu kodu açıp göster" derse:** `deep/model.py` dosyasını aç. En üstteki açıklama mimariyi özetliyor: RGB kolu, forensic kolu, kapılı birleşim, U-Net çözücü.

---

## Sayfa 3 · Sonuç videosu 1: video 19 (≈1 dk)

**Göster:** `report/videos/video19_sonuc.mp4` (15 sn, oynat).

Videoda 6 panel var:

| | Sol | Orta | Sağ |
|---|---|---|---|
| **Üst** | Orijinal kare (sadece izleyici için, model görmez) | Modelin girdisi: sahte video | Gerçek maske (yeşil = sahte bölge) |
| **Alt** | Klasik ASTFD V5 maskesi | **ASTFD-Net maskesi (kırmızı)** | ASTFD-Net olasılık haritası |

**Söyle:** LIBRARY yazısı GALLERY ile değiştirilmiş. Klasik yöntem hiçbir şey bulamıyor (F1 %0), ASTFD-Net yazının tamamını buluyor (F1 **%92,7**).

---

## Sayfa 4 · Sonuç videosu 2: video 17 (≈1 dk)

**Göster:** `report/videos/video17_sonuc.mp4` (15 sn, oynat).

**Söyle:** Daha zor bir örnek: gece sahnesi ve kamera hareket ediyor. Klasik yöntem yanlış tabelayı işaretliyor; ASTFD-Net değiştirilen tabelayı her karede takip ediyor (F1 **%96,9**).

**Hoca "başka video" derse:** 25 videonun hepsinin sonuç videosu `report/videos/tum_videolar/` klasöründe (`<video numarası>_sonuc.mp4`, ör. `20_sonuc.mp4`). Bunlar tek modelle (gated fusion, 5 katlı çapraz doğrulama) üretildi; video içindeki kare F1 değerleri rapordaki 4 model ortalamasından biraz farklı olabilir. Ayrıca Diğer örnek kareler `report/figures/qualitative_*.jpg` dosyalarında (dosya adındaki sayı video numarası). Başarısız örnek de göster: `qualitative_5.jpg` (çok doğal yapılmış bir değişiklik, iki yöntem de bulamıyor). Dürüst olmak artı puan.

---

## Sayfa 5 · Doğruluk (≈2 dk)

**Göster:** `report/figures/f1_comparison.png`, sonra README'deki sonuç tablosu.

| Ölçü | Klasik ASTFD V5 | ASTFD-Net |
|---|---:|---:|
| **Video doğruluğu** (50 klip, "video sahte mi?") | %48 | **%80** (50 klipten 40'ı doğru) |
| Video ROC-AUC | %59,4 | **%84,6** |
| **Piksel F1** (15 test videosu, "sahte bölge nerede?") | %12,19 | **%55,93** |
| Yanlış alarm oranı | %0,80 | **%0,32** |

**Söyle:**
- Video düzeyinde doğruluk %48'den %80'e çıktı; klasik yöntem yazı-tura seviyesindeydi.
- Piksel düzeyinde F1 %12'den %56'ya çıktı; yanlış alarm da düştü, yani daha çok piksel işaretleyerek kazanmadık.

**Hoca "doğruluk kaç" derse hazır cevap:**
> Video düzeyinde %80 doğruluk, piksel düzeyinde %56 F1. Piksel doğruluğu %99 çıkıyor ama anlamsız: sahte pikseller toplamın %1'inden az, hiçbir şey işaretlemeyen model bile %99 alır. Bu yüzden F1 raporladık.

**Kısıtlar (sorulursa):** 25 video az; 7 videoda F1 %7'nin altında (çok küçük veya kusursuz yapılmış değişiklikler); %80 otomatik karar için hâlâ yeterli değil.

---

## Hızlı başvuru: repoda nerede ne var

| Aradığın | Yer |
|---|---|
| Sonuç tablosu ve repo rehberi | `README.md` |
| Tam rapor | `report/main.pdf` |
| Ezber sayılar, beklenen sorular | `report/SAVUNMA_NOTLARI.md` |
| Sonuç videoları | `report/videos/` (sunumdaki 2 video), `report/videos/tum_videolar/` (25 videonun hepsi) |
| Grafikler ve örnek kareler | `report/figures/` |
| Derin model kodu | `deep/` (`model.py` model, `train.py` eğitim) |
| Adli iz kodu ve klasik yöntem | `detection/` |
| Veri seti videoları | `originals/`, `manipulated/`, `masks/` |
| Bütün sayılar (makinece) | `report/numbers.json` |
