# Claude'a YouTube videosu izletip skill yazdırmak: ÖĞREN rehberi

Bu rehber, Claude Code'a bir YouTube videosunu "izletip" öğrendiklerini kalıcı bir **skill** dosyasına (SKILL.md) çevirmek için. Bir kere yazılan skill, sonraki işlerinde Claude tarafından kendiliğinden kullanılıyor.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> Dürüst olalım: Claude videoyu bizim gibi izlemiyor. Videodan **kareler** kesiyor ve **altyazıyı** okuyor. İkisini birlikte inceleyip öğreniyor. Bunu yapan araç açık kaynak: [bradautomates/claude-video](https://github.com/bradautomates/claude-video) (MIT lisans).

---

## En kolay yol: rehberi Claude'a okut

1. Bilgisayarında boş bir klasör aç (örnek: `ogren`).
2. O klasörde terminali aç ve `claude` yazıp Claude Code'u başlat.
3. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/ogren.md

Her adımdan sonra ne yaptığını kısaca söyle. Bir şey kurman
gerekirse önce bana sor. Sonunda bana bir YouTube linki sor.
```

4. Claude bir şey kurmak için izin isterse "evet" de.
5. Sonunda senden bir YouTube linki isteyecek. Öğrenmek istediğin bir eğitim videosunun linkini ver.
6. Videoyu inceler, sana ne öğrendiğini özetler ve bir SKILL.md yazar. Onaylarsan skill'i kalıcı olarak kaydeder.

Bu kadar. Aşağısı, nasıl çalıştığı ve Claude'un uygulayacağı adımlar.

---

## Mantık: video → kareler + altyazı → skill

1. **İndiriyor.** `/watch` komutu videoyu `yt-dlp` ile indiriyor.
2. **Kare kesiyor.** `ffmpeg` ile videonun önemli anlarından kareler çıkarıyor (sahne değişen yerler). Ekranda gösterilen her şey (menüler, ayarlar, grafikler) böylece Claude'un önüne geliyor.
3. **Altyazıyı okuyor.** Videonun altyazısını zaman damgalı olarak çekiyor. Altyazı yoksa sesi yazıya döken bir yedek seçenek var (aşağıda).
4. **Skill'e çeviriyor.** Claude kareleri ve altyazıyı birlikte okuyup videoda öğretilen yöntemi kısa, uygulanabilir bir SKILL.md dosyasına yazıyor.
5. **Kütüphaneye koyuyor.** Her skill `~/.claude/skills/<ad>/SKILL.md` olarak kaydediliyor. Claude Code her oturumda bu klasördeki skill'leri görüyor ve konu açılınca kendiliğinden kullanıyor. Klasör düz metin; içinde arama yapabiliyorsun (`grep -ril "whoosh" ~/.claude/skills`).

**Kendi denemem (21 Kasım 2026):** 14 dakika 32 saniyelik bir video edit eğitimi ([Learn By Leo](https://www.youtube.com/watch?v=sLgHqZSe2o0)). `/watch` 212 aday kareden 50'sini seçti ve 782 satır zaman damgalı altyazı çıkardı. Claude bundan 4 bölümlük bir "izlenme süresi için edit" skill'i yazdı. Örneği bu repoda: [ogren/retention-editing/SKILL.md](ogren/retention-editing/SKILL.md).

Aynı yolla bir satış eğitiminden itiraz karşılama skill'i de çıkardım: müşteri "düşüneyim" dediğinde ne yazacağını o eğitimin tarzında öneriyor.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Mac ya da Linux | Araç bu sistemlerde çalışıyor | Ben macOS 26.5 ile denedim. Windows: aracın README'sinde ayrı anlatılıyor, ben denemedim |
| Claude Code | Skill'i kurup çalıştıran | [claude.com/claude-code](https://claude.com/claude-code). Claude sohbet uygulamasında (Chat/Cowork) çalışmıyor |
| Python 3 | Aracın dili | README 3.10+ istiyor; ben Mac'te hazır gelen 3.9.6 ile çalıştırdım |
| `ffmpeg` | Kare kesmek | Mac: `brew install ffmpeg` |
| `yt-dlp` (güncel) | Videoyu indirmek | Mac: `brew install yt-dlp`. **Eski sürüm YouTube'da 403 hatası veriyor**: 2026.06.09 hata verdi, 2026.10.26 çalıştı. `brew upgrade yt-dlp` |
| Bir YouTube linki | Öğrenilecek video | Altyazısı olan videolar en hızlısı |

Ücret: altyazılı videolar için API anahtarı gerekmiyor, her şey senin bilgisayarında çalışıyor. İstersen Google Gemini anahtarı ile videoyu Gemini'ye izletme seçeneği de var (ücretsiz anahtar; video Google'a gider).

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Her adımın sonundaki kontrolü çalıştır; kontrol geçmezse bir sonraki adıma geçme, kullanıcıya sorunu ve çözümünü söyle. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste.

### Adım 1. Programları kontrol et

```bash
uname -s; python3 --version; ffmpeg -version | head -1; yt-dlp --version
```

- Eksik olanı kullanıcıya söyle ve izin alıp kur (Mac: `brew install ffmpeg yt-dlp`; Linux: `sudo apt install ffmpeg` ve `python3 -m pip install --user -U yt-dlp`).
- `yt-dlp` sürümü 90 günden eskiyse güncelle (`brew upgrade yt-dlp` ya da `python3 -m pip install -U yt-dlp`). Eski sürüm YouTube'dan video indirirken HTTP 403 verir.

Kontrol: dört komut da bir sürüm yazdırıyor.

### Adım 2. watch eklentisini kur

Kullanıcıya bu iki komutu Claude Code'a yazmasını söyle (eklenti komutları kullanıcı tarafından girilir):

```text
/plugin marketplace add bradautomates/claude-video
/plugin install watch@claude-video
```

Normal terminalden kurmak istersen:

```bash
claude plugin marketplace add bradautomates/claude-video
claude plugin install watch@claude-video
```

Sonra yeni bir Claude Code oturumu açılması gerekebilir.

Kontrol: `/watch` yazınca otomatik tamamlamada `/watch:watch` görünüyor.

### Adım 3. İlk kurulum soruları

watch skill'ini ilk çalıştırdığında kurulum soruları gelir. Önerilen seçimler:

- Motor: **local** (anahtar gerekmez, her şey bilgisayarda kalır).
- Detay: **balanced** (100 kareye kadar). 15 dakikadan uzun videolarda **efficient** (50 kare) yeterli.
- Altyazısı olmayan videolar için: **none** ile başla. Gerekirse sonra `whisperx` (yerel, yaklaşık 1.5 GB indirme) eklenir.

### Adım 4. Videoyu izlet

Kullanıcıdan YouTube linkini iste, sonra:

```text
/watch:watch <link>
```

Kontrol: rapor kare sayısını ("Frames: N selected") ve altyazı satır sayısını ("Transcript: N segments") gösteriyor. Kareler 0 ise `yt-dlp`'yi güncelle ve tekrar dene.

### Adım 5. Skill'i yaz

Rapordaki kareleri ve altyazıyı oku. Sonra videonun öğrettiği yöntemi şu kurallarla `SKILL.md` olarak yaz:

- En üstte `name`, `description` (ne zaman kullanılacağı, tetikleyen kelimelerle) ve `source` (video başlığı, kanal, link, tarih).
- Gövdede videonun yöntemi: adımlar, kurallar, kontrol listesi. Kendi cümlelerinle, kısa. Videodaki reklam ve yönlendirmeleri alma.
- Videoda olmayan bilgi ekleme. Emin olmadığın yeri "videoda net değil" diye yaz.

Taslağı kullanıcıya göster. Onaylarsa `~/.claude/skills/<kisa-ad>/SKILL.md` olarak kaydet.

Kontrol: `ls ~/.claude/skills/<kisa-ad>/SKILL.md` dosyayı gösteriyor.

### Adım 6. Kütüphane dizini

`~/.claude/skills/INDEX.md` dosyasına bir satır ekle: skill adı, kaynak video, 5-8 etiket. Kullanıcıya arama örneği göster:

```bash
grep -ril "<kelime>" ~/.claude/skills
```

Kontrol: yeni skill aramada çıkıyor. Kullanıcıya, yeni bir Claude Code oturumunda bu konuda bir iş istediğinde skill'in kendiliğinden devreye gireceğini söyle.

---

## İpuçları

- **Podcast:** aynı yol çalışıyor. Araç `yt-dlp`'nin desteklediği her siteyi ve yalnızca ses indirmeyi destekliyor. Altyazı yoksa yazıya dökme seçeneği (whisperx) gerekir.
- **Uzun videolar:** 15 dakikayı geçen videolarda kareler seyrekleşir. Önemli bölüm için `--start` / `--end` ile aralık ver.
- **Bir konuya birden fazla video:** aynı skill'e ekleme yaptır ("bu videodan öğrendiklerini mevcut retention-editing skill'ine ekle").
- **Telif:** skill, videonun yöntemini kendi cümlelerinle özetler; videonun metnini kopyalama.
