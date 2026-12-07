# Haftada 1 saatte çek, her gün paylaş: REELS rehberi

Her gün reels paylaşmak için her gün kamera karşısına geçmen gerekmiyor. Bu rehberde 5 adımlık bir sistem var: tutan fikri bul, Claude senaryoyu senin ağzından yazsın, haftanın çekimini tek oturumda bitir, versiyonları denemede test et, kazananı tekrar kullan. İçinde Claude'a yapıştıracağın 4 hazır prompt ve haftalık 1 saatlik çekim planı var.

Kod bilmene gerek yok. Promptları Claude'a yapıştırıyorsun, gerisini o yazıyor.

---

## 5 adım

| # | Adım | Ne yapıyorsun |
|---|---|---|
| 1 | **Tutanı bul** | Nişindeki en büyük 10 hesabı listele, reels'lerini izlenmeye göre sırala, tutan fikirleri tek dosyada topla |
| 2 | **Claude yazsın** | Tutan reel'in transkriptini ver, kendi mesajına çevirt, her senaryo için 5 hook yazdır |
| 3 | **1 saatte çek** | Haftada bir, hep aynı gün, 1 saatlik blok. Her fikri 2 formatta çek |
| 4 | **Deneme reels** | Her versiyonu deneme olarak paylaş, bekle, kazananı ana akışa koy |
| 5 | **Tekrar kullan** | En çok kaydedilenleri seç, yeni hook ve yeni formatla yeniden çek |

Fikri sıfırdan icat etmiyorsun, kanıtlanmış olanı seçiyorsun. 10 hesaplık liste ilham için, rakip takibi için değil.

---

## Adım 1. Tutanı bul

Kaydettiğin reels'leri Claude'a izletip bir veritabanına çevirmek için [analiz.md](analiz.md) (ANALİZ) rehberine bak. Liste elinde olunca Claude'a şunu yapıştırıyorsun:

```text
Aşağıda nişimdeki 10 hesabın son reels'lerinin listesi var (link, izlenme,
beğeni, kaydetme, açıklama). Bu listeden en iyi 5 fikri seç.

Her fikir için şunları yaz:
- Konu (tek cümle)
- Hook'u (ilk cümlesi neydi?)
- Format (konuşan kafa, ekran kaydı, liste, hikâye)
- Neden tuttuğunu düşündüğün (listedeki rakamlara dayanarak)

Rakamlarda olmayan bir şeyi uydurma. Veri yetmiyorsa "yetmiyor" yaz.

[Listeyi buraya yapıştır]
```

---

## Adım 2. Claude senaryoyu senin ağzından yazsın

Önce bir ses dosyası hazırla. Bu dosyayı bir kere yazıyorsun, Claude her senaryoda okuyor.

`ses.md` dosyasının şablonu:

```text
# Benim sesim

## Nasıl konuşurum
- Cümleler kısa. Bir cümle en fazla 12 kelime.
- İlk cümle izleyicinin derdiyle başlar, soruyla biter.
- Adımları "-iyorsun" ile anlatırım: "Önce şunu açıyorsun, sonra şunu yazıyorsun."
- Komutu tırnak içinde söylerim: "... yaz diyorsun."

## Sık kullandığım kelimeler
- (kendi kelimelerini yaz)

## Asla demediklerim
- "Arkadaşlar", "inanılmaz", "çılgın", "devrim", "kesinlikle"
- (kendi yasaklarını ekle)

## Kapanış
- Her videoyu aynı üç cümleyle bitiririm: (kendi kapanışını yaz)
```

Sonra Claude'a şunu veriyorsun:

```text
ses.md dosyamı oku. Aşağıdaki transkript, tutan bir reel'in metni. Bu
reel'i kopyalama: aynı fikri benim ağzımdan, benim kelimelerimle yeniden yaz.

Çıktı üç parça olsun:
1. HOOK: ilk 3 saniye, en fazla 12 kelime
2. GÖVDE: 3-5 kısa cümle, her biri tek fikir
3. CTA: yorumlara bir anahtar kelime yazdıran kapanış

Toplam 80-100 kelime geçmesin. Transkriptte olmayan bir bilgiyi ekleme.

[Transkripti buraya yapıştır]
```

Senaryo hazır olunca her biri için 5 hook istiyorsun:

```text
Yukarıdaki senaryo için 5 farklı hook yaz. Gövde ve CTA aynı kalacak,
sadece ilk cümle değişecek. Her hook farklı bir yoldan gelsin:
1. İzleyicinin derdi (soru)
2. Şaşırtan bir rakam ya da gerçek
3. "Şunu yanlış yapıyorsun" tarzı bir uyarı
4. Sonucu önce göster, nasılı sonra
5. Tek cümlelik net bir vaat

Her hook 12 kelimeyi geçmesin. Hook'un cevabını ikinci cümlede verme:
merak açık kalsın.
```

---

## Adım 3. 1 saatte çek

Haftanın çekimini tek oturumda bitiriyorsun. Takvime haftada bir, hep aynı gün 1 saatlik blok koy. Her fikri 2 formatta çek: konuşan kafa ve ekran kaydı. Gövdeyi bir kere çekiyorsun, hook'u beş kez.

Benim önerdiğim akış (süreleri kendi hızına göre ayarla):

| Dakika | Ne yapıyorsun |
|---|---|
| 0-10 | Işık, ses ve telefon ayarı. Senaryoları yan yana aç |
| 10-30 | Konuşan kafa: her fikrin gövdesini bir kez çek |
| 30-45 | Her fikrin 5 hook'unu art arda çek |
| 45-55 | Ekran kaydı: gösterdiğin şeyleri kaydet |
| 55-60 | Dosyaları adlandır ve tek klasöre at |

Kurguyu da Claude'a bırakabilirsin: 7 adımlık yöntem [remotion.md](remotion.md) (REMOTION) rehberinde.

---

## Adım 4. Deneme reels

Önce takipçin olmayanlar görsün, sonra karar ver.

1. Her versiyonu (5 hook) deneme olarak paylaş. Deneme reels, takipçi olmayanlara gösterilir.
2. 48 saat bekle. Erken karar verme. (Bu benim kuralım, Instagram'ın koyduğu bir süre değil.)
3. İzlenme süresine ve kaydetmeye bak, kazananı ana akışa koy.

**Not:** Deneme seçeneği telefondaki Instagram uygulamasında var. Bizim denememizde (26 Kasım 2026) Meta Business Suite ve instagram.com bu seçeneği sunmadı. İlk paylaşımdan önce telefondaki uygulamada seçeneği kendin kontrol et.

---

## Adım 5. Tutanı tekrar kullan

Sıfırdan fikir aramak yerine kazananı büyütüyorsun.

1. Kendi hesabında en çok kaydedilen reels'leri seç.
2. Aynı fikri yeni hook ve yeni formatla yeniden çek. Fikir aynı kalıyor.
3. Tutmayı bırakana kadar paylaş. Her tekrar yeni bir deneme.

Claude'a şunu yaptırabilirsin:

```text
Kendi hesabımdaki en çok kaydedilen 5 reel'in listesi aşağıda. Her biri
için aynı fikri farklı bir formatla (örnek: konuşan kafa yerine liste)
ve yeni bir hook'la yeniden kurgula. ses.md dosyamı oku, benim ağzımdan yaz.

[Listeyi buraya yapıştır]
```

---

## İpuçları

- **Listeyi büyütme:** 10 hesap yeter. Daha fazlası seni analiz felcine sokar.
- **Kurguyu otomatikle:** çekim 1 saat, kurgu da elle yapılırsa sistem çöker. [remotion.md](remotion.md) rehberine bak.
- **Ses dosyasını güncelle:** Claude'un yazdığı bir cümleyi beğenmezsen düzeltmekle kalma, nedenini `ses.md` dosyasına ekle.

> Deneme reels bilgisi bizim 26 Kasım 2026 gözlemimize dayanıyor; Instagram bunu değiştirebilir.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
