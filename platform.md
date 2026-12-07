# Bir fikir, 13 platform: PLATFORM rehberi

Aynı fikri 13 yerde ayrı ayrı yazmak yerine bir kere anlatıyorsun, Claude her kanalın diline uyarlıyor. Bu rehberde 13 platformun listesi, boyut tablosu ve 4 hazır prompt var: fikirden açı çıkarmak, ses dosyası, tek promptla 13 taslak ve haftalık sonuç yorumu.

Kod bilmene gerek yok. Promptları Claude'a yapıştırıyorsun.

---

## 5 adım

| # | Adım | Ne yapıyorsun |
|---|---|---|
| 1 | **Fikri bırak** | Ham fikri (video linki, sesli not ya da tek cümle) Claude'a ver, açıları o çıkarsın |
| 2 | **Sesini öğret** | Bir ses dosyası yaz, her kanalda sen ol ama kanalın dilinde |
| 3 | **Doğru boyut** | Bir tasarımı her kanala yeniden boyutla |
| 4 | **Bir kere zamanla** | Taslakları onayla, zamanlayıcıya yükle |
| 5 | **Sonuçtan öğren** | Haftalık rakamları Claude'a yorumlat |

---

## 13 platform

| Grup | Platformlar | Ne paylaşıyorsun |
|---|---|---|
| Kısa video | Instagram, TikTok, YouTube, Facebook | 9:16 dikey video |
| Yazı | X, Threads, LinkedIn, Reddit | Kanala göre kısa ya da uzun metin |
| Görsel | Pinterest, Google İşletme Profili | Görsel ve açıklama |
| Topluluk | Discord, Telegram, WhatsApp Kanalları | Duyuru mesajı |

Sayınca 13: Instagram, TikTok, YouTube, Facebook (4), X, Threads, LinkedIn, Reddit (8), Pinterest, Google İşletme Profili (10), Discord, Telegram, WhatsApp Kanalları (13).

---

## Adım 1. Fikri bırak

Ham fikri olduğu gibi yapıştır. Uzun bir videon varsa transkriptini ver: hepsi oradan çıkıyor.

```text
Aşağıda tek bir fikir var. Bundan 8 farklı açı çıkar. Her açı için
şunları yaz:
- Açının adı (hook, alıntı, carousel, kısa klip, soru, hikâye...)
- Tek cümlelik özeti
- En iyi hangi kanalda çalışır

Fikirde olmayan bir bilgiyi ekleme. Beğenmediklerimi çöpe atacağım,
o yüzden listeyi uzat, süsleme.

[Fikri ya da transkripti buraya yapıştır]
```

Beğendiğin açıları seç, gerisini bırak.

---

## Adım 2. Sesini öğret

Önce bir ses dosyası yaz. Bir kere yazılır, her içerikte işe yarar.

`ses.md` şablonu:

```text
# Benim sesim

## Kelimelerim
- Sık kullandığım kelimeler: (yaz)
- Asla demediklerim: (yaz)

## Genel ton
- Sakin, doğrudan, cümleler kısa.

## Kanala göre ton
- LinkedIn: ciddi, iş odaklı
- X: kısa, tek fikir
- TikTok: rahat, konuşur gibi
- Instagram: ilk satır kanca
- (diğer kanallar için kendi notlarını ekle)

## Kapanış
- (her içeriğin sonunda kullandığın cümle)
```

Sonra tek promptla 13 taslak istiyorsun:

```text
ses.md dosyamı oku. Aşağıdaki fikri 13 platform için ayrı ayrı yaz:
Instagram, TikTok, YouTube, Facebook, X, Threads, LinkedIn, Reddit,
Pinterest, Google İşletme Profili, Discord, Telegram, WhatsApp Kanalları.

Her platform için:
- Kanalın kendi dilinde, benim sesimle bir taslak
- Hangi görsel ya da videonun gideceği (boyutuyla)
- Bir satır: bu kanalda neden bu ton

Bir kanalın karakter sınırından ya da kurallarından emin değilsen
uydurma, "bunu kendin kontrol et" yaz. Taslakları numaralandır.

[Fikri buraya yapıştır]
```

---

## Adım 3. Doğru boyut

Bir tasarım, her kanala yeniden boyut. Metni kenarlara koyma: kırpınca kaybolur.

| Boyut | Nerede | Kaynak |
|---|---|---|
| **9:16** dikey | Reels, TikTok, Shorts | TikTok reklam şartnamesi, dikeyi (9:16) öneriyor: [ads.tiktok.com](https://ads.tiktok.com/help/article/video-ads-specifications?lang=en). Reels ve Shorts için resmi bir 9:16 cümlesi bulamadım; YouTube Yardım, dikey videoların Shorts olarak yüklenebildiğini söylüyor ([support.google.com](https://support.google.com/youtube/answer/10059070?hl=en)). 9:16, Reels ve Shorts için yaygın kullanılan oran |
| **4:5** dikey | Instagram gönderi | Meta'nın reklam rehberi, Instagram feed görsel reklamı için 4:5 (1440 x 1800 piksel) öneriyor: [facebook.com/business/ads-guide](https://www.facebook.com/business/ads-guide/image/instagram-feed). Bu bir reklam şartnamesi; organik gönderi için de yaygın kullanılan oran |
| **16:9** yatay | YouTube video | YouTube Yardım: "bilgisayarda YouTube'un standart en-boy oranı 16:9" ([support.google.com](https://support.google.com/youtube/answer/6375112?hl=en)) |
| **1:1** kare | LinkedIn | Yaygın kullanılan oran. Resmi sayfa bulamadım |
| **2:3** dikey | Pinterest | Pinterest Yardım: "2:3 en-boy oranı ya da 1000 x 1500 piksel öneriyoruz" ([help.pinterest.com](https://help.pinterest.com/en/business/article/pinterest-product-specs)) |

Tabloda listelenmeyen kanallar (Facebook, X, Threads, Reddit, Google İşletme Profili, Discord, Telegram, WhatsApp Kanalları) için kendi boyutunu platformun yardım sayfasından kontrol et. Ben bu kanallar için resmi bir oran cümlesi bulamadım ve uydurmadım.

---

## Adım 4. Bir kere zamanla

Hepsi doğru saatte kendiliğinden çıksın.

1. **Taslakları onayla.** Son söz her zaman senin.
2. **Zamanlayıcıya yükle.** Meta Business Suite, YouTube Studio gibi araçlar.
3. **Saati takipçine göre seç.** Takipçinin en aktif olduğu saat.

Bizde bu carousel de Meta Business Suite'te önceden zamanlandı.

---

## Adım 5. Sonuçtan öğren

Her kanalın istatistiğini haftada bir al (izlenme, kaydetme, paylaşım) ve Claude'a ver:

```text
Aşağıda bu haftanın 13 kanalına ait rakamlar var (kanal, içerik,
format, paylaşım saati, izlenme, kaydetme, paylaşım).

1. Hangi format ve hangi saat kazandı? Rakamlara dayanarak yaz.
2. Hangi 2 kanal en az getiri verdi?
3. Gelecek hafta için 3 somut değişiklik öner.

Rakam yetmiyorsa "yetmiyor" de. Tahmin yürütme.

[Rakamları buraya yapıştır]
```

Tutmayan kanalı bırakmaktan korkma.

---

## İpuçları

- **Önce 3 kanalla başla.** 13'ü birden yönetmek zor. En çok vakit geçirdiğin 3 kanalla başla, sonra genişlet.
- **Taslağı olduğu gibi yayınlama.** Her taslağı oku, kendi sesin olmayanı düzelt.
- **Ses dosyası canlı kalsın.** Claude yanlış bir ton tutturunca dosyaya ekle.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
