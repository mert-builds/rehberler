# After Effects açmadan hareketli tasarım: MOTION rehberi

Claude'a "bir video yap" dersen ortalama bir sonuç alırsın. Bu rehberde Claude'un videoyu kodla çizmesini, markana uymasını, müziğe kilitlenmesini ve kendi çıktısına bakıp düzeltmesini sağlayan 4 adım var. Her adımın komutu ve sonunda Claude'a yapıştıracağın hazır prompt yazıyor.

Video burada React kodu: her kare bir bileşen. Claude videoyu değil, videoyu çizen kodu yazıyor. Araç [Remotion](https://www.remotion.dev). Adım adım kurulum için [remotion.md](remotion.md) (REMOTION) rehberine de bak.

> Komutlar Remotion'ın resmi dokümanlarından 7 Aralık 2026'da kontrol edildi. Remotion bireyler ve en çok 3 kişilik şirketler için ücretsiz; ayrıntı için [remotion.dev/license](https://www.remotion.dev/license).

---

## 4 adım

| # | Adım | Ne yapıyorsun |
|---|---|---|
| 1 | **Kod her kareyi çizer** | Remotion projesi aç, önizlemeyi çalıştır |
| 2 | **Sıradanlığı kır** | Marka dosyası, yasak listesi, tek vurgu rengi ver |
| 3 | **Yay ve ritim** | Hareketi fizikle, kesmeyi müzikle ayarla |
| 4 | **Claude kareye baksın** | Kare al, Claude baksın, düzelt, tekrar render |

---

## Adım 1. Kod her kareyi çizer

Terminalde yeni bir Remotion projesi aç:

```bash
npx create-video@latest
```

Remotion'ın dokümanı, soru sormadan boş bir proje açmak için şunu da veriyor:

```bash
npx create-video@latest --yes --blank my-video
cd my-video
```

Önizleme (Remotion Studio) için proje klasöründe:

```bash
npm run dev
```

Remotion'ın dokümanı, Remotion Studio'yu bu komutla başlatmanı söylüyor. Studio'da videonu önizliyorsun. Kaynaklar: [create-video](https://www.remotion.dev/docs/cli/create-video), [Studio](https://www.remotion.dev/docs/studio).

---

## Adım 2. Sıradanlığı kır

Kural vermezsen ortalama tasarım gelir. Üç şey veriyorsun:

1. **Marka dosyası:** renkler, fontlar, logo.
2. **Yasak listesi:** Claude'un yapmaması gerekenler.
3. **Tek vurgu rengi:** başka renk yok.

`marka.md` şablonu:

```text
# Marka dosyası

## Renkler
- Arka plan: (yaz, örnek: #0B0B0C)
- Metin: (yaz, örnek: #F5F2EA)
- Vurgu rengi (TEK): (yaz, örnek: #FF6A1A)
- Başka renk kullanma.

## Fontlar
- Başlık: (yaz)
- Gövde: (yaz)
- Sayılar ve komutlar: (yaz)

## Logo
- Dosya: public/logo.svg
- Köşede, en fazla ekranın %10'u

## Yasak listesi
- Ortalanmış gradyan yazı yok
- Rastgele emoji yok
- Metni ekran kenarına yaklaştırma
- Aynı anda 2'den fazla şey hareket etmesin
- (kendi yasaklarını ekle)
```

Bizde tek turuncu ve üç font var; Claude her videoda bu dosyayı okuyor. Claude'a bunu her seferinde söylemek yerine projenin `CLAUDE.md` dosyasına "Her videoda önce marka.md dosyasını oku" diye ekle.

---

## Adım 3. Yay ve ritim

Hareket fizikle, kesme müzikle.

**Yay animasyonu.** Remotion'da `spring()` hazır. Dokümanına göre `spring()` fizik tabanlı bir animasyon ilkelidir (physics-based animation primitive). Hareket süreyle değil, yayın fiziğiyle belirleniyor: sertliği ayarlıyorsun. `stiffness` (sertlik, varsayılan 100) animasyonun ne kadar zıplayacağını etkiliyor; `damping` (sönümleme, varsayılan 10) animasyonun ne kadar sert yavaşladığını belirliyor; sönümlemeyi artırırsan zıplama azalır. Ayrıntı: [remotion.dev/docs/spring](https://www.remotion.dev/docs/spring).

**Vuruşu kareye çevir.** Müziğin BPM'ini kare numarasına çeviriyorsun:

```text
bir vuruşun kare sayısı = fps x 60 / BPM
```

Örnek: 30 fps ve 120 BPM için 30 x 60 / 120 = 15. Yani her 15 karede bir vuruş. Kesmeleri bu karelere kilitle, efekt seslerini de aynı karelere koy.

Claude'a şunu söyleyebilirsin:

```text
Müziğim 120 BPM, video 30 fps. Her vuruşun kare numarasını hesapla ve
kesmeleri bu karelere kilitle. Hareketleri spring() ile yap; süreyi değil
stiffness ve damping değerlerini ayarla.
```

---

## Adım 4. Claude kareye baksın

Render al, bak, düzelt, tekrar. Temiz çıkana kadar döner.

1. **Kareleri çıkar.** Remotion'ın `still` komutu tek bir kareyi görsele çeviriyor. Komut: `npx remotion still <proje-girişi> <kompozisyon-id> <çıktı>`, kare numarası `--frame` ile veriliyor:

```bash
npx remotion still MyComp out/kare120.png --frame=120
```

(`MyComp` yerine kendi kompozisyonunun adını yaz; Remotion'ın dokümanındaki örneklerde de bu ad geçiyor.) Her efektin başından ve sonundan bir kare al. Doküman, `--frame` için varsayılanın 0 olduğunu, -1'in son kareyi verdiğini söylüyor. Kaynak: [remotion still](https://www.remotion.dev/docs/cli/still).

2. **Claude görüntüye baksın.** Çıkan PNG dosyalarını Claude'a göster: taşma, boşluk, okunmayan yazı var mı?
3. **Düzelt ve tekrar render al.** Videoyu MP4 yapmak için:

```bash
npx remotion render MyComp out/video.mp4
```

Komut yapısı dokümanda `npx remotion render <proje-girişi> <kompozisyon-id> <çıktı>` şeklinde. Kaynak: [remotion render](https://www.remotion.dev/docs/cli/render).

**Döngü testi:** döngü olarak paylaşacağın videoda son kareyi ilk kareyle karşılaştır; ikisi birbirine bağlanmıyorsa Claude'a düzelttir. Biz her slaytı paylaşmadan önce bu testten geçiriyoruz.

---

## Hazır prompt

Remotion projen açıkken, `marka.md` hazırken Claude'a şunu yapıştır:

```text
Remotion ile 6 saniyelik döngü video yap: marka dosyamdaki renk ve fontlar, tek vurgu rengi, yay animasyonu, kesmeler 120 BPM'e kilitli. Her render'dan sonra karelere bak ve düzelt.
```

Claude, `marka.md` dosyasını okuyup videoyu yazıyor, kareleri çıkarıp bakıyor, düzeltiyor. Sonuç: kodla çizilmiş, sıfır keyframe'li bir video. Bu carousel de aynı yöntemle yapıldı.

---

## İpuçları

- **Önce tek kare:** tam render uzun sürebilir. Önce `npx remotion still` ile bak.
- **Yasak listesi büyüsün:** Claude'un yaptığı her can sıkıcı şeyi `marka.md` yasak listesine ekle.
- **Lisans:** Remotion bireyler ve 3 kişilik şirketler için ücretsiz; daha büyük şirketlerde ücretli lisans gerekiyor ([remotion.dev/license](https://www.remotion.dev/license)).

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
