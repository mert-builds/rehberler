# Tek prompt, tam site: SİTE rehberi

Dört prompt, dört site. Her biri Claude'un tek seferde yazdığı tek bir `index.html` dosyası: görsel yok, build yok, her şey CSS, SVG ve canvas.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, siteyi o yazıyor.

> Satır sayıları, üretilen `index.html` dosyalarında `wc -l` ile 21 Kasım 2026'da sayıldı.

---

## En kolay yol: rehberi Claude'a okut

1. Bilgisayarında boş bir klasör aç (örnek: `sitem`).
2. O klasörde terminali aç ve `claude` yazıp Claude Code'u başlat.
3. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için talimat" bölümünü uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/site.md

Önce bana 4 sitenin listesini göster ve hangisini istediğimi sor.
Seçtiğimin promptunu kullanarak tek bir index.html yaz,
sonra bana nasıl açacağımı söyle.
```

4. Claude hangisini istediğini sorar. Birini seç.
5. Claude `index.html` dosyasını klasöre yazar. Çift tıkla, tarayıcıda açılır.

Dilersen aşağıdaki promptları kendin kopyalayıp Claude'a yapıştırabilirsin.

---

## 4 prompt, 4 site

Her promptu Claude'a olduğu gibi yapıştır. Prompt 4 benim markam için yazılmış: kendi markanın adını, renklerini ve işini yaz.

### Prompt 1. Kervan: balon turu

Şafakta bir balon turu. Kaydırdıkça farklı hızda yükselen yedi balon. Sonuç: 1 prompt, 1 dosya, **99 satır**.

```text
Kervan'ı tek index.html olarak yap: Kapadokya'da şafak uçuşu, mor-kayısı gökyüzü, kaydırdıkça farklı hızda yükselen yedi balon, peri bacası siluetleri.
```

Sitenin yazıldığı tam sürüm (İngilizce):

```text
Build "Kervan" as one self-contained index.html: a dawn hot-air-balloon flight in Cappadocia. Purple-to-apricot sky, a soft rising sun, seven striped balloons floating at different depths that drift up at different speeds as you scroll, layered fairy-chimney silhouettes at the bottom. Serif headline "Güneşten önce havalan.", a 3-step section and a booking footer. Turkish copy.
```

### Prompt 2. Demlik: çay evi

Bir bardak Karadeniz. Buharı tüten çay bardağı ve kayan çay terasları. Sonuç: 1 prompt, 1 dosya, **87 satır**.

```text
Demlik'i tek index.html olarak yap: krem zemin, CSS ile çizilmiş buharı tüten ince belli bardak, kaydırınca kayan çay terasları, kısa koyu menü.
```

Tam sürüm (İngilizce):

```text
Build "Demlik" as one self-contained index.html: a Black Sea tea house. Cream background, a tulip tea glass with steam on a saucer drawn in CSS, a tea-terrace section where green rows slide at different speeds on scroll, a dark short menu with prices, serif display type. Turkish copy.
```

### Prompt 3. Kuzey: gözlemevi

Gökyüzü burada başlar. Derinlikli yıldız alanı, salınan kutup ışıkları, kaydırdıkça dönen teleskop. Sonuç: 1 prompt, 1 dosya, **92 satır**.

```text
Kuzey'i tek index.html olarak yap: dağda bir gözlemevi, derinlikli yıldız alanı, salınan kutup ışıkları, kaydırdıkça dönen teleskop.
```

Tam sürüm (İngilizce):

```text
Build "Kuzey" as one self-contained index.html: a mountain night observatory. Full-screen canvas starfield with depth parallax and twinkle, aurora bands that sway, outline headline "Gökyüzü burada başlar.", an observing-log table and a telescope eyepiece that turns with scroll. Turkish copy.
```

### Prompt 4. Moonwalk: epoksi zemin

Kendi markam, tek prompt. Akan metalik epoksi dalgaları, ortaya gelince 3D eğilen kaplama kartları. Sonuç: 1 prompt, 1 dosya, **100 satır**.

```text
Moonwalk Epoxy için tek index.html: siyah, lacivert, altın; Oswald; akan metalik epoksi dalgaları, ortaya gelince 3D eğilen kaplama kartları.
```

Tam sürüm (İngilizce):

```text
Build a landing page for Moonwalk Epoxy Pros as one self-contained index.html: black > navy > gold > white palette, Oswald, tagline "Premium Floor Arts". Hero canvas of flowing metallic-epoxy waves (navy with gold veins) that move with scroll, three finish tiles that tilt in 3D as they pass the middle of the screen, a 4-step process and a quote footer. English copy.
```

Kendi markan için: "Moonwalk Epoxy" yerine marka adını, renk ve yazı tipini, "kaplama kartları" yerine kendi hizmetlerini yaz.

| Site | Konu | Satır |
|---|---|---|
| Kervan | Balon turu | 99 |
| Demlik | Çay evi | 87 |
| Kuzey | Gözlemevi | 92 |
| Moonwalk | Epoksi zemin | 100 |

---

## Seç · yapıştır · düzelt · yayınla

| Adım | Ne yapıyorsun |
|---|---|
| **Seç** | Görünümü ve hissi seç: yukarıdaki dört siteden hangisi sana yakın |
| **Yapıştır** | Promptun tamamını Claude Code'a yapıştır |
| **Düzelt** | Adını ve renklerini kendine göre değiştirttir |
| **Yayınla** | Tek dosyayı tek linke çevir |

Beğenene kadar tekrarla: "başlığı büyüt", "renkleri değiştir", "menüye bir madde ekle" gibi isteklerle Claude'a düzelttir.

> İpucu: Sitelerde görsel dosyası yok. Her şey CSS, SVG ve canvas ile çiziliyor; bu yüzden dosya tek parça ve küçük.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Prompttan `index.html` yazan | [claude.com/claude-code](https://claude.com/claude-code) |
| Bir tarayıcı | Siteyi açmak için | Dosyaya çift tıklaman yeter |
| Yayın için bir yer (isteğe bağlı) | Tek dosyayı linke çevirmek için | Tek `index.html` bir statik site barındırmada (ör. GitHub Pages) çalışır; Claude'dan kurmasını isteyebilirsin |

Ücret: promptlar ücretsiz. Claude Code'un kendi kullanım koşulları geçerli.

---

## Claude için talimat

> Claude: bu bölümü sırayla uygula. Dosya yazmadan ve bir şey yayınlamadan önce kullanıcıdan izin iste.

### Adım 1. Seçim

Kullanıcıya dört siteyi (Kervan, Demlik, Kuzey, Moonwalk) tek satır açıklamayla göster. Hangisini istediğini sor. Moonwalk'u seçerse kendi markasının adını, renklerini ve işini sor ve promptta değiştir.

### Adım 2. Siteyi yaz

Seçilen sitenin yukarıdaki Türkçe promptunu temel al. Kuralları şunlar:

- Tek bir `index.html`, çalışma klasörüne yazılsın.
- Harici görsel, kütüphane ya da build adımı olmasın; yalnızca CSS, SVG ve canvas.
- Kaydırmaya tepki veren hareket (paralaks, dönen ya da eğilen öğeler) çalışsın.
- Metinler kullanıcının diliyle yazılsın (Kervan, Demlik, Kuzey için Türkçe).

Kontrol: `ls index.html` dosyayı gösteriyor ve `wc -l index.html` satır sayısını yazıyor.

### Adım 3. Göster ve düzelt

Kullanıcıya dosyayı tarayıcıda nasıl açacağını söyle (Mac: `open index.html`). Düzeltme isteklerini al, uygula. Kullanıcı isterse tek dosyayı bir statik barındırmaya yüklemesine yardım et; önce izin al.

---

## İpuçları

- **Önce tek istek:** promptu olduğu gibi yapıştır, sonra düzelt. Baştan uzun prompt yazmana gerek yok.
- **Kendi sitene çevir:** adı, renkleri, yazı tipini ve bölümleri değiştirmek yeterli.
- **Dosya tek parça:** e-postayla gönderebilir, istediğin yere yükleyebilirsin.
