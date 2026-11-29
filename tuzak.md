# Uygulamanı yapay zeka kopyacılarına karşı korumak: BLA

[BLA](https://github.com/qybaihe/bla) (Blind LLM Agents), yayına çıkardığın uygulamayı yapay zekayla tersine mühendisliğe karşı koruyan açık kaynak bir araç. MIT lisanslı, GitHub'da ~7,2 bin yıldız. Sitesi: [bla.tools](https://bla.tools/).

## Ne yapıyor?

Yapay zeka ajanları bir uygulamanın paketini açıp kodunu okuyabiliyor ve iş mantığını kopyalayabiliyor. BLA, yayından hemen önce uygulamanın içine sahte anahtarlar, yem kodlar ve gerçekmiş gibi görünen sahte akışlar yerleştiriyor. Kodu çözmeye kalkan ajan bu sahte izlerin peşinde koşuyor ve token yakıyor.

Senin kullanıcıların aynı uygulamayı kullanıyor. BLA'nın kendi 16 test hedefinin hepsi girdi/çıktı eşdeğerliği testini geçiyor. Yine de yayından önce kendi testlerini çalıştır.

Desteklediği şeyler: JavaScript/TypeScript, Electron (ASAR), WASM, Python, native binary'ler, SQLite, GGUF ve Safetensors model dosyaları, Android DEX, Unity IL2CPP.

## Kurulum

İki yol var. İkisi için de Node.js lazım (README Node ^22.23.4 ya da 24 ve üstünü öneriyor).

**1. Claude Code, Codex ya da Cursor ile (en kolayı):**

```bash
npx bla-agents setup
```

Bu komut BLA'yı Claude Code, Codex, Cursor, Gemini CLI ve diğer ajanlara kaydediyor. Sonra ajanına şunu yaz:

```
Harden my software against REA
```

Ajan gerisini kendisi yürütüyor. Sertleştirilmiş dosyaları build çıktısının üstüne yazmadan önce sana soruyor, sonra testlerini çalıştırıyor.

**2. Komut satırından:**

Önce projenin build'ini al. BLA, build'in ürettiği çıktıyı hedefliyor; kaynak koduna dokunmuyor.

```bash
npx bla-agents harden .            # sertleştirilmiş kopyayı .bla-hardened/ klasörüne yazar, henüz hiçbir şey yayına girmez
npx bla-agents harden . --apply    # yayına al: build çıktısını sertleştirilmiş dosyalarla değiştirir
npx bla-agents harden . --restore  # geri al: orijinal build çıktısını yerine koyar
```

`--apply` yalnızca build çıktısının üstüne yazıyor, kaynağa dokunmuyor ve orijinalleri proje dışında saklıyor.

## Dürüst notlar

- Kopyalamayı imkansız yapmıyor. Daha pahalı ve daha karışık hale getiriyor.
- Bağımsız bir test (BLA v3.6.0, [issue #319](https://github.com/qybaihe/bla/issues/319)) ajanın 1,86 ile 3,58 kat daha fazla input token harcadığını ölçmüş. Ajanın yeniden kurduğu uygulama korumalı 15 denemenin hepsinde 12 fonksiyonel kontrolü yine de geçmiş.
- README'deki 300 ile 2.800 kat rakamı BLA'nın kendi tahmin aracından çıkıyor, canlı bir ölçüm değil.
- Tersine mühendislik ajanının sınırlarının çoğu, çağıranın yükseltebildiği varsayılan ayarlar. Kararlı bir saldırgan bu sınırları yükseltebilir.
- Her format gerçek bir tersine mühendislik ajanına karşı denenmiş değil. Python, Android DEX ve Unity IL2CPP için kalkanlar var ama bunlar README'de "designed-for" olarak işaretli, yani denenmemiş.
- Yalnızca kendi yazılımını korumak için. Başkasının uygulamasına kullanma.

## Linkler

- Repo: [github.com/qybaihe/bla](https://github.com/qybaihe/bla)
- Site ve rehberler: [bla.tools](https://bla.tools/)
- npm: [bla-agents](https://www.npmjs.com/package/bla-agents)

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
