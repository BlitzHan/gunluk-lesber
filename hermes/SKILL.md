---
name: gunluk-lesber
description: "Use when the Günlük Leşber cron runs: turn Cihat E. Çiçek's morning live stream subtitles into that day's 80s-newspaper issue and publish it to GitHub Pages."
version: 1.0.0
metadata:
  hermes:
    tags: [gunluk-lesber, youtube, gazete, github-pages, cron]
---

# Günlük Leşber

Cihat E. Çiçek (YouTube @cihatecicek) her sabah canlı yayın yapıyor. Bu iş, o günün yayınını
altyazısından okuyup 80'ler gazetesi gibi bir sayfaya döker ve
https://blitzhan.github.io/gunluk-lesber/ adresinde yayınlar.

Repo: `/root/gunluk-lesber` (GitHub: BlitzHan/gunluk-lesber). Tasarım sabit; sen yalnız
`sayilar/<tarih>.json` dosyasını yazarsın, sayfayı betik üretir.

## Adımlar

1. İstemin başındaki betik çıktısının ilk satırına bak (`DURUM: ...`):
   - `VIDEO_YOK`, `ZATEN_YAYINLANDI`, `ALTYAZI_HAZIR_DEGIL` → yalnızca `[SILENT]` yaz, başka hiçbir şey yapma.
   - `SON_DENEME_BASARISIZ` → tek satır yaz: "Günlük Leşber: bugünün yayınının altyazısı gelmedi, sayı çıkmadı." ve bitir. Çıktıda `YouTube bot engeli` geçiyorsa bunun yerine "Günlük Leşber: YouTube altyazıyı vermedi (bot engeli), yarın tekrar denenecek." yaz.
   - `HAZIR` → devam et. `TARIH` dün olabilir: betik, dün çıkmayan sayıyı telafi eder. Her yerde çıktıdaki `TARIH`'i kullan,
     altyazıdaki "bugün/yarın" sözlerini o güne göre yaz. Tarihin JSON dosyası zaten varsa `videolar` listesini `VIDEOLAR` ile karşılaştır: yeni video geldiyse aynı sayıyı güncelle, sayı numarasını değiştirme. Tüm videolar zaten işlendiyse ve sayı yayındaysa `[SILENT]` yaz.
2. Önce örnek sayıyı oku: `/root/gunluk-lesber/sayilar/2026-11-04.json`. Tonu, uzunluğu, alıntı sıklığını ondan al
   (içeriğini kopyalama). Sonra altyazıyı baştan sona oku. Konuları çıkar, her konunun başladığı `[dk:sn]` işaretini not et.
3. `YAZILACAK DOSYA` yoluna aşağıdaki biçimde JSON yaz (dosya yazma aracıyla). Yüklemeden önce JSON üzerinden köşenin en az 150 kelime olduğunu, paragraf ve madde sayılarının kurala uyduğunu kontrol et; `kontrol.py` bunların hepsini denetlemez.   Tırnak içindeki sözleri ilgili `_ham/<video_id>.txt` dosyasında noktalama ve harf büyüklüğü dışında aynı sözcük dizisiyle eşleştir; `kontrol.py` yaklaşık eşleştirir. Cron'da otomatik ön denetim için geçici Python betiğini scratch dizinine `write_file` ile yazıp `terminal` ile çalıştır; `execute_code` etkileşimli onay gerektirebilir.
4. Terminalde çalıştır: `python3 /root/gunluk-lesber/arac/yayinla.py <TARIH>`
   - `DENETİM GEÇMEDİ` derse listelenen her hatayı düzelt: rakamı altyazıdaki haline getir ya da cümleden çıkar;
     bulunamayan alıntıyı altyazıdaki sözlere çevir ya da tırnağı kaldırıp aktarım cümlesi yap. Sonra tekrar çalıştır.
   - En fazla 3 deneme. Hâlâ geçmiyorsa hatalı haberi ya da maddeyi tamamen sil ve tekrar dene.
   - `GitHub'a yüklenemedi` ile birlikte GitHub `Internal Server Error` verirse önce yerel `HEAD` ile `git ls-remote origin refs/heads/main` sonucunu karşılaştır. Sayı commit'i yerelde var ama uzakta yoksa yayın betiğini baştan çalıştırmadan `git push origin main` ile yüklemeyi yeniden dene ve uzak SHA'yı tekrar doğrula; yayın betiği temiz çalışma ağacını yanlışlıkla 'zaten yayında' sayabilir.
   - `YAYINDA` GitHub'a yüklemeyi doğrular. Son cevaptan önce tam sayı URL'sini açıp `.manset-baslik` öğesinin beklenen manşeti gösterdiğini doğrula; `h1` gazete adıdır. Doğrulamada `.manset-baslik` öğesinin ham metnini JSON’daki `manset.baslik` ile karşılaştır; büyük harf görünümü sayfanın stilinden gelir. Mevcut sayıyı güncellediysen aynı manşete bakmak yetmez: canlı sayfada yeni haber başlığını ve video kimliğini de doğrula. Web aracı sayı URL'sini erişilemez gösterirse terminalden doğrudan HTTP GET yap; web aracının sonucu tek başına yayının yokluğunu kanıtlamaz. GitHub Pages dağıtımı sırasında ilk istekler 404 veya 503 dönebilir; kısa aralıklarla yeniden dene, bunun için yayınlama betiğini tekrar çalıştırma.
5. Son cevabın Telegram'a gider. Biçim:

```
📰 Günlük Leşber · <gün ay yıl>
<MANŞET>
• <haber başlığı>
• <haber başlığı>
• <haber başlığı>
https://blitzhan.github.io/gunluk-lesber/sayi/<TARIH>.html
```

Yayınlanamadıysa ilk satıra `[CRON_FAILURE]` koy ve kısa sebebi yaz.

## Yazı kuralları (en önemlisi)

- **Tek kaynak altyazı.** Altyazıda olmayan hiçbir bilgi, rakam, isim, tarih ya da yorum ekleme. Kendi bilgini katma,
  "uzmanlar diyor ki" gibi şeyler yazma. Yorum varsa Çiçek'in yorumudur ve ona atfedilir.
- **Rakamlar:** Otomatik altyazı rakamları bozabilir. Bir rakam çelişkiliyse ya da anlamsızsa video başlığındakini kullan;
  başlıkta da yoksa o rakamı yazma. Tahmin etme, yuvarlayıp uydurma.
- **Tırnak içi = söylediği söz.** Dolgu sesleri ("eee", "yani", tekrarlar) atılabilir, kelime değiştirilmez, eklenmez.
  Kendi özetini asla tırnak içine koyma. Başlıkta tırnak kullanacaksan içindeki söz altyazıda geçmeli.
- **Söylenti ve iddia** ("söyleniyor", "Twitter'da gördüm") → "Çiçek'in aktardığı iddiaya göre ..." diye yaz.
- **Bariz altyazı hataları** yalnız özel isimlerde düzeltilebilir (ör. "tunik" → TÜİK, "SFK" → SPK). Emin değilsen o ismi kullanma.
- **Üslup onun üslubu:** Başlıklar kısa ve çarpıcı, onun deyimleriyle ("gidirik oldu", "leşber", "hava hadisleri").
  Haber metni sade gazete Türkçesi, araya onun sözleri tırnakla girer. Kendini anlatma, okura seslenme.
- **Canlı yaz, tekrar etme:** "Çiçek'in aktardığına göre" kalıbını bir haberde en fazla bir kez kullan.
  Her haberde ve manşette en az bir doğrudan alıntı (tırnak içinde onun sözü) olsun; tadı alıntılardan gelir.
- **Başlıklar** cümle düzeninde yazılır ("Altın 4.000 dolara dayandı"), her kelime büyük harfle başlamaz.
- **Alan değerine etiket yazma:** `ust` alanına "Sürmanşet:" gibi bir şey ekleme, yalnız metni yaz.
- **Rakamlara birim yaz:** "50,74 dolar", "6.400 lira". Birimini bilmediğin rakamı yazma.
- **Köşe** en az 3 paragraf ve 150 kelime: o günkü kişisel anlatısından (hedefleri, alışkanlıkları, anıları, kedileri),
  onun ağzından. Yayında kişisel bir şey yoksa en uzun kendi yorum bölümünü birinci şahıs derle.
- **Yatırım tavsiyesi verme.** Altın, fon, borsa görüşleri "Çiçek'e göre" diye aktarılır.
- Kişilere ya da gruplara yönelik etnik, dini laf sokmalarını alma; siyasi eleştiri kalabilir.
- Yayın içi küçük anlar (kıyafeti, masadaki eşya) haber yapılmaz; istersen "kisa"ya bir madde olarak girer.

## JSON biçimi

Bütün metinler Türkçe. `zaman` o konunun videoda başladığı an (`dk:sn` ya da `sa:dk:sn`), altyazıdaki işaretlerden.
`video` o konunun geçtiği videonun id'si. Videolar alanını betik çıktısındaki `VIDEOLAR` satırından aynen kopyala.

```json
{
  "tarih": "2026-11-04",
  "sayi": 1,
  "videolar": [{"id": "...", "baslik": "...", "sure": "37:20"}],
  "manset": {
    "video": "...", "zaman": "02:06",
    "ust": "3-6 kelimelik üst başlık",
    "baslik": "2-6 kelimelik manşet (sayfada büyük harfe çevrilir)",
    "spot": "Bir cümle, içinde onun bir sözü tırnakla olabilir.",
    "metin": ["3-4 paragraf, her biri en çok 70 kelime"]
  },
  "kose": {
    "video": "...", "zaman": "00:02",
    "baslik": "Köşe başlığı",
    "metin": ["3-4 paragraf, BİRİNCİ TEKİL ŞAHIS, yalnızca onun yayındaki kendi cümleleri (dolgu atılmış). Kişisel konu seç: hedefleri, alışkanlıkları, anıları."]
  },
  "haberler": [
    {"video": "...", "zaman": "13:30", "kategori": "Altın · Gümüş",
     "baslik": "Başlık", "spot": "Tek cümle", "metin": ["2 paragraf, her biri en çok 70 kelime"]}
  ],
  "kisa": [{"video": "...", "zaman": "21:47", "metin": "Bir-iki cümlelik kısa haber"}],
  "soz": {"video": "...", "zaman": "11:56", "metin": "Günün en akılda kalan sözü, birebir"},
  "ilan": {"video": "...", "zaman": "15:04", "baslik": "...", "metin": "...", "not": "..."}
}
```

- `haberler`: 5-8 haber, en önemlisi başta (ilk haber geniş basılır). Manşetteki konuyu tekrar etme.
- `kisa` ("Hava Hadisleri" kutusu): 4-8 madde, haber olmaya yetmeyen konular.
- `piyasa` alanını **yazma**: bant (ons/gram altın, ons/gram gümüş, dolar, Brent, Bitcoin) yayınlarken betik tarafından
  gerçek fiyatlarla doldurulur. Yayında okuduğu fiyatlar haber metninde geçebilir.
- `ilan`: Yalnız kendisi bir şey tanıtırsa (ör. kendi kitabı). Yoksa alanı hiç yazma.
- Kategori örnekleri: Altın · Gümüş, Borsa, Para piyasası, Enflasyon, Dünya, Siyaset, Lüzumsuz işler ekonomisi.

## Altyazı gelmiyorsa

YouTube sunucu IP'sine ara ara "Sign in to confirm you're not a bot" der; engel kalıcı değildir. `hazirla.py` aralıklı
5 deneme yapar ve ertesi gün kaçan sayıyı telafi eder. Daha eski bir gün için `--tarih` ile elle çalıştır; araya sayı
girerse sonraki JSON'ların `sayi` alanını da bir artır (sayfa numarayı tarih sırasından üretir).

## Elle çalıştırma

```
python3 /root/gunluk-lesber/arac/hazirla.py --tarih 2026-11-04   # altyazıyı çek
python3 /root/gunluk-lesber/arac/yayinla.py 2026-11-04           # denetle, üret, yükle
```
