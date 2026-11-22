# Claude Code ile reel kurgusu: REMOTION rehberi

Bu rehber, Claude Code ve Remotion ile kamera kaydından reel çıkarmak için 7 adım. Video burada React kodu: her kare kodla çiziliyor, Claude da o kodu senin yerine yazıyor.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> Bu, benim kendi kurulumum: Claude Code + Remotion + whisper.cpp + ffmpeg. Komutlar ve sayılar 22 Kasım 2026'da [GitHub](https://github.com), [skills.sh](https://skills.sh) ve Remotion'ın kendi sayfalarından okundu.

---

## En kolay yol: rehberi Claude'a okut

1. Bilgisayarında boş bir klasör aç (örnek: `reel-projem`).
2. O klasörde terminali aç ve `claude` yazıp Claude Code'u başlat.
3. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/remotion.md

Her adımdan sonra ne yaptığını kısaca söyle. Bir şey kurman
gerekirse önce bana sor. Sonunda bana bir kamera kaydı sor.
```

4. Claude bir şey kurmak için izin isterse "evet" de.
5. Sonunda senden bir kamera kaydı (telefondan çekilmiş klip) isteyecek. Ver, altyazılı bir reel çıkarmaya başlasın.

Aşağısı, 7 adımın ne olduğu ve Claude'un uygulayacağı talimatlar.

---

## 7 adım

| # | Adım | Komut | Not |
|---|---|---|---|
| 1 | **Claude Code'u kur** | `npm i -g @anthropic-ai/claude-code` | Kurgunun hepsi terminalde olur. Kurduktan sonra proje klasöründe `claude` yaz. Mac, Windows, Linux |
| 2 | **Remotion projesi aç** | `npx create-video@latest` | Video = React. Önizleme için `npm run dev`. 1080x1920 (dikey), 30 fps. Şablon sorusuna **Blank** de |
| 3 | **Remotion skill'i ekle** | `npx skills add remotion-dev/skills` | Claude'a Remotion'ın resmi kurallarını öğretir (aşağıda hangi skill'ler geliyor) |
| 4 | **Klasörü kur** | (komut yok, klasör düzeni) | Claude'un dosyaları bulacağı yer belli olsun (aşağıda şablon) |
| 5 | **Altyazıyı çıkar** | whisper.cpp | Kelime kelime, bilgisayarında, internetsiz, ücretsiz. Türkçe destekli |
| 6 | **Önce kareye bak** | `npx remotion still Studio f120.png --frame=120` | Render'dan önce tek kare. Her efektin başından ve sonundan bir kare |
| 7 | **Render, sonra kontrol** | `npx remotion render Studio out/reel.mp4` | MP4 çıkar, ses seviyesini ölç (-14 LUFS), titreme testi yap, beğenmediğini Claude'a söyle |

### Adım 3'te gelen skill'ler

`remotion-dev/skills` ([GitHub](https://github.com/remotion-dev/skills), 22 Kasım 2026'da 7.733 yıldız) bir paket. İçinde 13 skill var; videoyu kurarken en çok işine yarayacaklar:

| Skill | Ne yapıyor | skills.sh kurulum sayısı |
|---|---|---|
| **remotion-best-practices** | Hepsini kapsayan ana skill. Hangisini seçeceğini bilmiyorsan bunu kullan | 881.4K |
| **remotion-markup** | Animasyon, zamanlama, yerleşim, yazı tipi, ses, medya elemanları | 387.1K |
| **remotion-captions** | Altyazı ve alt yazı kuralları | 393.7K |
| **remotion-create** | Yeni proje ya da kompozisyon açar | 394.8K |
| **remotion-studio** | Önizleme penceresini (Studio) açar | 356.5K |
| **remotion-render** | Video ya da tek kare render eder | 397.5K |

Kurulum sayıları [skills.sh](https://skills.sh/api/search?q=remotion) üzerinden 22 Kasım 2026'da okundu. Diğer skill'ler: `remotion-docs`, `remotion-interactivity`, `remotion-license`, `remotion-maps`, `remotion-multimedia`, `remotion-saas`, `remotion-upgrade`.

### Adım 4: klasör şablonu

```text
reel-projem/
  public/studio/   kamera kaydı, ses
  public/music/    arka plan müziği
  public/sfx/      ses efektleri
  plan/            her reelin ayar dosyası
  out/             çıkan videolar
```

Telefondan gelen klibi `public/studio/` içine at. Claude her şeyi bu klasörlerde arar.

### Adım 5: altyazı

[whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT lisans, 22 Kasım 2026'da 55.405 yıldız), OpenAI'nin Whisper modelinin bilgisayarında çalışan hali. Kendi kurulumumda bunu küçük bir script ile çağırıyorum: kamera kaydını verince her kelimenin başlangıç ve bitiş zamanını bir dosyaya yazıyor. O script bu repoda yok; Claude'a "whisper.cpp ile kamera kaydından kelime zamanlı altyazı çıkaran bir script yaz" demen yeterli. Yanlış duyduğu kelimeleri bir düzeltme listesine yaz, script her seferinde onları düzeltsin.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Her şeyi yapan | [claude.com/claude-code](https://claude.com/claude-code). Giriş gerekir; güncel plan koşulları için [code.claude.com/docs](https://code.claude.com/docs/en/overview) |
| Node.js | Remotion ve `npx` için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`) |
| `ffmpeg` | Ses ve video işleme | Mac: `brew install ffmpeg` |
| whisper.cpp | Altyazı çıkarmak için | [github.com/ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp). Model indirme betiği ve `whisper-cli` aracı README'de. `whisper-cli` yalnızca 16 bit WAV okuyor, videodan sesi önce WAV'a çevirmek gerekiyor (`ffmpeg`) |
| Bir kamera kaydı | Kurgulanacak malzeme | Telefondan çekilmiş dikey klip yeter |

**Remotion lisansı:** Remotion'ın kendi özel lisansı var. [remotion.dev/license](https://www.remotion.dev/license) sayfasına göre bireyler ve en çok 3 kişilik şirketler için ücretsiz; daha büyük şirketler için ücretli şirket lisansı gerekiyor. GitHub bu lisansı standart bir türde tanımıyor, bu yüzden "açık kaynak" yerine "ücretsiz kullanım koşullu" demek daha doğru. Kendi durumunu sayfadan kontrol et.

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Her adımın sonundaki kontrolü çalıştır; kontrol geçmezse bir sonraki adıma geçme, kullanıcıya sorunu ve çözümünü söyle. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Kurulumlar mümkünse kullanıcı düzeyinde olsun.

### Adım 1. Programları kontrol et

```bash
node --version && npx --version; ffmpeg -version | head -1; claude --version
```

Eksik olanı kullanıcıya söyle, izin alıp kur (Mac: `brew install node ffmpeg`). Kullanıcı bu rehberi Claude Code içinde açtığı için `claude` zaten kurulu; ayrıca kurma.

Kontrol: üç komut da bir sürüm yazdırıyor.

### Adım 2. Remotion projesini aç

Kullanıcıya proje klasörünün adını sor (öneri: `reel-projem`). İzin al, sonra:

```bash
npx create-video@latest
```

Şablon sorusunda **Blank** seç. Ayarlar dikey video için: 1080x1920, 30 fps. Soruları kullanıcıya sorarak ilerle; kendi başına seçme.

Kontrol: proje klasöründe `package.json` var ve `npm run dev` önizleme penceresini (Studio) açıyor.

### Adım 3. Remotion skill'lerini kur

```bash
npx skills add remotion-dev/skills -g -a claude-code -y </dev/null
```

Kontrol: `ls ~/.claude/skills` içinde `remotion-best-practices` klasörü var. Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle.

### Adım 4. Klasörleri oluştur

```bash
mkdir -p public/studio public/music public/sfx plan out
```

Kullanıcıya kamera kaydını `public/studio/` içine koymasını söyle.

### Adım 5. Altyazı aracını hazırla

Kullanıcıdan izin alıp whisper.cpp'yi kur: README'deki `download-ggml-model.sh` ile bir model indir, `cmake -B build` ile derle. Sonra, rehberdeki "Adım 5" notuna uygun, kamera kaydından kelime zamanlı altyazı çıkaran küçük bir script yaz (video sesini önce 16 bit WAV'a çevir). Türkçe için modeli `.en` olmayan (çok dilli) seç.

Kontrol: script, kamera kaydı için kelime ve zaman içeren bir dosya üretiyor ve kullanıcı birkaç kelimeyi okuyup doğruluğunu onaylıyor.

### Adım 6. Önce kare, sonra video

Kompozisyonu yazdıktan sonra render etmeden önce tek kare üret:

```bash
npx remotion still Studio f120.png --frame=120
```

Kareyi kullanıcıya göster. Her efektin başından ve sonundan bir kare bak. Hatayı karede düzelt.

### Adım 7. Render ve kontrol

```bash
npx remotion render Studio out/reel.mp4
```

Sonra sesi ölç (hedef -14 LUFS), titreme testi için birkaç kareyi yan yana kontrol et. Kullanıcı beğenmediğini söylerse düzelt ve tekrar render et. İlk render nadiren son render olur.

Kontrol: `out/reel.mp4` var ve kullanıcı videoyu açıp izledi.

---

## İpuçları

- **Her şey dosyada:** ne yaptığını görürsün. Claude'un yaptığı değişiklik bir dosyada durur, beğenmezsen geri alırsın.
- **Skill bir kere kurulur:** her projede çalışır; her yeni reel için yeniden kurmana gerek yok.
- **Kareyi düzeltmek, videoyu düzeltmekten hızlı:** saniyeler sürer, hata kareden belli olur.
- **Düzeltme listesi:** whisper bir kelimeyi hep yanlış duyuyorsa (isim, marka) listeye yaz; her reelde tekrar düzeltmezsin.
- **Güncelleme:** Remotion sürümünü yükseltmek için `remotion-upgrade` skill'i var.
