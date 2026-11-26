# En kolay içerik hilesi: tutan bir videonun formatını kopyala

İyi giden bir videonun neden tuttuğunu tahmin etmeye çalışmak yerine Claude Code'a analiz ettiriyorsun, o da aynı formatta kendi videonu üretiyor. Bunun için kullandığım repo hypit: 26 Kasım 2026 itibarıyla GitHub'da 31.561 yıldızı var ve repo kendini "Clone any viral video with AI agents" diye tanıtıyor.

Bu rehberde videodaki adımların hepsi, sonunda da Claude'a yapıştıracağın hazır komut var.

## Kullandığım parçalar

| Parça | Ne işe yarıyor |
|---|---|
| [Claude Code](https://claude.com/claude-code) | Bütün işi yapan ajan |
| [hypit](https://github.com/hypit-ai/hypit) | Videoyu çözüp sana şablon çıkaran skill (26 Kasım 2026 itibarıyla 31.561 yıldız) |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Videoyu render eden açık kaynak araç, HeyGen yapımı (90.714 yıldız) |
| Ses: klonla ya da kendin kaydet | Videonun sesi |
| [Rhubarb Lip Sync](https://github.com/DanielSWolf/rhubarb-lip-sync) | Sesten ağız hareketi çıkarıyor, maskotun konuşuyor (2.813 yıldız) |

## 1. hypit'i kur (bir kere)

Terminale yaz:

```bash
npx skills add hypit-ai/hypit -g
```

Bu, hypit'i Claude Code'a skill olarak ekliyor. İlk kullanımda Claude gerekli programı kendisi hazırlıyor. hypit ücretsiz; Claude Code ve kullandığın model servislerinin kendi ücretleri var. Lisansı standart bir açık kaynak lisansı değil ("Hypit Open Source License"), ticari kullanmadan önce repodaki LICENSE dosyasını oku.

## 2. Tutan bir videonun linkini yapıştır

Claude Code'u aç (`claude`) ve tutmuş bir reel'in linkini ver. Hypit videoyu açıyor ve neden tuttuğunu tek tek çıkarıyor: giriş (hook), tempo, altyazı, yerleşim, çağrı. Sonunda o videonun 1:1 şablonunu hazırlıyor. Şablon bir kez çıkınca aynı formatı istediğin kadar farklı konuyla kullanabilirsin.

## 3. HyperFrames'i ekle

Claude'a "github.com/heygen-com/hyperframes reposunu indir ve kur" de. Videoyu bununla render ettiriyorsun.

## 4. Sesi hazırla

İki yol var:

- **Sesini klonla.** Açık kaynak bir ses klonlama aracı anlattığım rehberde var: [alternatif.md](alternatif.md) içindeki VoiceStudio satırına bak.
- **Ya da kendin kaydet.** Metni kendi sesinle oku, dosyayı bilgisayara at. Daha doğal duruyor.

Sesi hazırlayınca dosyayı Claude'a ver ve "bu ses dosyasını kullan" de.

## 5. Maskotun varsa konuştur

Yüzsüz bir kanal yapıyorsan ve küçük bir dijital maskotun varsa, kelimeleri maskotun ağzıyla eşlemek için Rhubarb Lip Sync'i kullanmasını iste. Rhubarb sesi dinleyip her an hangi ağız şeklinin gerektiğini çıkarıyor, Claude da maskotun pozlarını buna göre değiştiriyor.

## 6. Görsellerini ver, videoyu kurdur

Beğendiğin reel'in görsellerini Claude indiriyor; kendi reel'inin linkini de verebilirsin. Hepsi hazır olunca "bunlarla videoyu kur" diyorsun, sonrasında render alıyorsun.

## Claude Code'a yapıştıracağın komut

Boş bir klasörde `claude` yaz ve şunu yapıştır:

```
Tutan bir videonun formatını kopyalayıp kendi videomu üretmek istiyorum.

1. Önce hypit skill'inin kurulu olduğunu kontrol et. Değilse şunu çalıştır:
   npx skills add hypit-ai/hypit -g
2. github.com/heygen-com/hyperframes reposunu indir ve kur. Videoyu bununla
   render edeceğiz.
3. Şu reel'in linkini sana veriyorum: <REEL LİNKİ>
   hypit ile videoyu çöz. Neden tuttuğunu tek tek listele: giriş (hook),
   tempo, altyazı stili, yerleşim, sonundaki çağrı. Sonra bu videonun 1:1
   şablonunu çıkar.
4. Konu: <KENDİ KONUN>. Şablonu bu konuya göre uyarla ve metni yaz.
   Metni bana göster, ben onaylamadan devam etme.
5. Ses: <SES DOSYASININ YOLU> dosyasını kullan. (Ses dosyam yoksa dur ve sor.)
6. Maskotum varsa: <MASKOT KLASÖRÜNÜN YOLU>. Kelimeleri maskotun ağzıyla
   eşlemek için github.com/DanielSWolf/rhubarb-lip-sync (Rhubarb) kullan.
7. Görseller: <GÖRSELLERİN KLASÖRÜ ya da LİNKİ>. Hepsini kullan.
8. Videoyu kur ve render et. Bitince dosyanın yolunu söyle.

Kurallar: Başkasının videosunu olduğu gibi kopyalama; sadece formatı
(yapıyı, temposu, yerleşimi) kullan, metin ve görseller benim olsun.
Bir şeyi bulamazsan uydurma, "bulunamadı" yaz.
```

## İpuçları

- **Formatı kopyala, videoyu değil.** Tutan şey çoğu zaman yapı: giriş, tempo, yerleşim. Metni ve görselleri kendine göre değiştir.
- **Önce metni onayla.** Render uzun sürebilir; metin yanlışsa baştan almak zorunda kalırsın.
- **Ses dosyası temiz olsun.** Arka plan gürültüsü ağız eşlemesini bozar.
- **Her aracın kendi şartları var.** Ses klonlama ve model servislerinin lisanslarını ticari işte kullanmadan önce kontrol et.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
