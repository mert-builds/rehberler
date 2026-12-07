# Markana maskot, tek bir görsel dosyası olmadan: MASKOT rehberi

Bu, Tuğla. Turuncu bir tuğla, iki nokta göz, sarı baret. 12 ifadesi, 6 kıyafeti, 4 durumu var ve yay fiziğiyle zıplıyor. Hepsi tek bir HTML dosyasında, saf SVG ve JavaScript ile çiziliyor. Projede tek bir PNG ya da JPG yok.

Bu rehberde Tuğla'yı yaptıran promptun tamamı ve kodun kendisi var. Kodu indirip açabilir ya da promptu kendi markana göre değiştirip Claude'a kendi maskotunu yaptırabilirsin.

---

## Kod

Dosya: [maskot/tugla.html](maskot/tugla.html)

1. Dosyayı indir (GitHub'da dosyayı açıp sağ üstteki indirme düğmesine bas).
2. Tarayıcıda aç. Tuğla zıplamaya başlıyor; her zıplayışta ifade değişiyor, 12 zıplamada bir kıyafet değişiyor.
3. Tek bir sahneyi görmek için adresin sonuna `?view=` ekle:

| Adres eki | Ne gösteriyor |
|---|---|
| `?view=hero` | Tuğla, tek başına |
| `?view=shape` | Ölçüler: en-boy oranı 1,6, köşe yarıçapı 28 |
| `?view=outfits` | 6 kıyafet |
| `?view=faces` | 12 ifade |
| `?view=motion` | Zıplamanın 5 pozu |
| `?view=states` | 4 durum |
| `?view=terminal` | Uygulama içinde kullanım örneği |

Dosya internete bağlanmıyor, dışarıdan bir şey yüklemiyor.

### Kendi sayfanda kullan

Her şey tek fonksiyondan çıkıyor. Fonksiyon SVG kodu döndürüyor, sen de onu sayfana koyuyorsun:

```js
document.querySelector('#maskot').innerHTML =
  drawTugla({ expression: 'heyecanlı', outfit: 'parti' });

// Bir iş sürerken:
el.innerHTML = drawTugla({ state: 'çalışıyor' });
// İş bitince:
el.innerHTML = drawTugla({ state: 'bitti' });
```

- **expression:** mutlu, şaşkın, uykulu, kızgın, utangaç, heyecanlı, düşünceli, göz kırpan, üzgün, kararlı, gülen, şüpheli (bir de düz `normal` var)
- **outfit:** baret (varsayılan), kep, aşçı, kulaklık, parti, bere
- **state:** bekliyor, düşünüyor, çalışıyor, bitti

Zıplama, sabit süreli bir animasyon değil. Kodun başındaki `SPRING = { k: 170, c: 12 }` satırı yayın sertliğini (k) ve sönümlemesini (c) belirliyor. `c`'yi büyütürsen Tuğla daha az sekiyor, `k`'yi büyütürsen daha hızlı toparlanıyor.

---

## Prompt

Tuğla'yı Claude'a bu promptla yaptırdık. Kendi maskotun için adı, şekli, renkleri ve listeleri değiştir:

```text
Markam için tek dosyalık bir maskot yap: adı Tuğla, turuncu bir tuğla,
iki nokta göz, sarı baret. Sadece SVG ve JavaScript, görsel dosyası yok.

Şekil kuralı: gövde oranı 1,6'ya 1, köşe yarıçapı sabit, gözlerin arası
gövdenin üçte biri. Bu ölçüleri hiçbir pozda değiştirme.

6 kıyafet ekle: baret, mezuniyet kepi, aşçı şapkası, kulaklık, parti
şapkası, bere. Gövde ve gözler aynı kalsın, sadece şapka değişsin.

12 ifade yap: mutlu, şaşkın, uykulu, kızgın, utangaç, heyecanlı,
düşünceli, göz kırpan, üzgün, kararlı, gülen, şüpheli. Sadece göz, kaş
ve ağız ile.

Zıplama animasyonu ekle: havalanırken uzasın, yere değince ezilsin,
sonra yay gibi geri toplansın. Değerleri elle değil, yay fiziğiyle
hesapla.

4 durum ekle: bekliyor, düşünüyor (baloncuk), çalışıyor (anahtar ve
kıvılcım), bitti (onay işareti). Hepsini tek fonksiyondan çiz:
drawTugla({ expression, outfit, state }).

Sayfayı açınca Tuğla zıplasın ve her zıplayışta ifade değiştirsin.
Adrese ?view=faces gibi bir ek yazınca tek bir sahneyi sabit göstersin.
```

---

## Kendi maskotunu yaparken

- **Önce şekli kilitle.** Oranları ve göz aralığını ilk mesajda ver. Sonradan değişirse her ifade ve kıyafet yeniden bozulur.
- **Az detay, çok ifade.** İki nokta göz yeterli. Karakteri yüz değil, kaş ve ağız taşıyor.
- **Claude çıktıya baksın.** "Sayfanın ekran görüntüsünü al, kesilen ya da üst üste binen bir şey var mı bak, düzelt" de. Tuğla'daki şapka ve etiket hatalarını Claude böyle buldu.
- **Logo değil, karakter.** Maskotu yükleme ekranına, boş sayfalara ve "bitti" mesajlarına koy. Durum değiştikçe tepki versin.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
