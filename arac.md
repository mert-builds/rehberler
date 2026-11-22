# GTA 6 yayınlarından dikey kısa video: ARAÇ rehberi

Bu rehberde, uzun bir yayını ya da videoyu dikey (9:16) kısa videoya çeviren 4 hazır araç var. Ayrıca bizim kendi yaptığımız beşinci araç, GTAHunter6, için kendi rehberlerine bağlantı veriyorum. Her aracın lisansı, ne istediği ve nasıl kurulacağı yazıyor.

> Yıldız sayıları ve lisanslar [GitHub](https://github.com) üzerinden, gereksinimler her aracın kendi README dosyasından 22 Kasım 2026'da okundu. Sayılar her gün değişir.

---

## Önemli: izin

**Yayın klipleri için yayıncının izni ya da kampanya şartları gerekir.** Bir yayıncının yayınından kesilen klibi paylaşmak ve özellikle gelir elde etmek için yayıncının izni, ya da varsa yayıncının resmi klip kampanyasının şartları gerekir. Bu araçlar yalnızca keser; yayınlama hakkını sana vermez. Yayınlamadan önce kanalın kurallarına bak, emin değilsen yayıncıya sor.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/arac.md

Önce bana araçların listesini ve bilgisayarımın hangisine uyduğunu
göster, hangisini kurmak istediğimi sor. Her kurulumdan önce izin iste.
```

3. Claude bilgisayarına (Windows, Mac, Docker var mı) bakıp sana uyanı önerir. Birini seç.

---

## Araçlar

| # | Araç | Ne yapıyor | Lisans | Yıldız | Gerekenler |
|---|---|---|---|---|---|
| 1 | **OpenShorts** | Uzun videodan dikey kısa video. Yüz takipli 9:16 kırpma, altyazı ve kanca başlık | MIT | 9.636 | Docker, 8 GB+ RAM, kendi Gemini anahtarın |
| 2 | **SupoClip** | En iyi anları puanlıyor. Yapay zekâ klip puanı, kelime senkron altyazı | SupoClip Noncommercial (ticari değil) | 3.989 | Docker, AssemblyAI anahtarı, bir LLM anahtarı ya da Ollama |
| 3 | **Cutawan** | Masaüstü uygulaması, Docker yok. Konuşmacıya göre kadraj, animasyonlu altyazı | MIT | 87 | Windows, Apple Silicon Mac ya da Linux, bir yapay zekâ bağlantısı |
| 4 | **Clips Kitty** | Tamamen yerel, Windows için. Twitch, Kick, YouTube. Kelime senkron altyazı | AGPL-3.0 | 566 | Windows 10/11, 16 GB RAM, NVIDIA ekran kartı önerilir |
| + | **GTAHunter6** (bizim yaptığımız) | Chat'in patladığı anı bulur | Açık rehber ve kod | | Python 3.9 veya üstü, `ffmpeg`, `yt-dlp` |

Bağlantılar:

1. OpenShorts: [github.com/mutonby/openshorts](https://github.com/mutonby/openshorts)
2. SupoClip: [github.com/FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip)
3. Cutawan: [github.com/JeremySNR/cutawan](https://github.com/JeremySNR/cutawan)
4. Clips Kitty: [github.com/ColinGPT9/clips-studio](https://github.com/ColinGPT9/clips-studio) (uygulama adı Clips Kitty, depo adı clips-studio)
5. GTAHunter6: [gta6.md](https://github.com/mert-builds/rehberler/blob/main/gta6.md) (kurulum) ve [klip.md](https://github.com/mert-builds/rehberler/blob/main/klip.md) (nasıl çalıştığı). Bunları yeniden yazmadım, oradan oku.

### Araç araç

**1. OpenShorts.** README'ye göre kendi bilgisayarında kurulum ücretsiz (MIT), filigran yok. Kendi Gemini, ElevenLabs ve fal.ai anahtarlarını getiriyorsun; kendi makinene Docker ile kuruyorsun. Bulut sürümü de var ve ücretli planı aylık 12 dolardan başlıyor; bu rehber yalnızca kendi bilgisayarına kurulumu anlatıyor. İki kişi aynı karedeyse ekranı ikiye bölüp altyazıyı ortaya koyuyor.

**2. SupoClip.** Lisansı standart açık kaynak değil. README'ye göre ticari olmayan kendi kurulumu ve bireysel üreticiler (para kazanan kanalları dahil) için ücretsiz; şirketler, ajanslar, ekip kullanımı ve müşteri işi için yazılı izin gerekiyor. GitHub bu lisansı tanımıyor, o yüzden lisansa mutlaka kendin bak: [LICENSE](https://github.com/FujiwaraChoki/supoclip/blob/main/LICENSE). LLM olarak Gemini, GPT, Claude ya da yerel Ollama seçebiliyorsun.

**3. Cutawan.** Normal bir kurulum dosyası: Docker, filigran ve dakika ücreti yok. İlk açılışta yapay zekâ bağlantısı seçiyorsun (ChatGPT girişi, OpenAI uyumlu API anahtarı, OpenRouter) ya da yalnızca yerel altyazı. Mac sürümü Apple Silicon (M1 ve üstü); imzasız olduğu için ilk açılışta macOS "Yine de Aç" isteyebilir. Intel Mac için kurulum dosyası yok.

**4. Clips Kitty.** Sadece Windows. Ollama ve Whisper ile yerelde çalışıyor, API ücreti yok. README en az Windows 10/11 ve 16 GB RAM istiyor; ekran kartı şart değil ama NVIDIA RTX 2060 ve üstü işi hızlandırıyor. En kolay kurulum: [Microsoft Store](https://apps.microsoft.com/detail/9NB6XT7DSQZZ). Ya da `winget install ColinGPT9.ClipsKitty`.

**5. GTAHunter6 (bizim aracımız).** Sohbetin patladığı anı bulup klip kesiyor: mesaj sayısı değil, kaç farklı kişinin yazdığını sayıyor. Her klibi patlamadan 25 saniye önce başlatıyor. Kod ve kurulum: [gta6.md](https://github.com/mert-builds/rehberler/blob/main/gta6.md).

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Docker | OpenShorts ve SupoClip için | [docker.com](https://www.docker.com/get-started/). Cutawan ve Clips Kitty için gerekmiyor |
| API anahtarı | OpenShorts (Gemini), SupoClip (AssemblyAI + bir LLM) | Yerel çalıştırmak istersen SupoClip için Ollama; Cutawan için "yalnızca yerel altyazı" |
| Windows PC | Clips Kitty için | 16 GB RAM, NVIDIA ekran kartı önerilir |
| Python 3.9 veya üstü, `ffmpeg`, `yt-dlp` | GTAHunter6 için | Ayrıntı [gta6.md](https://github.com/mert-builds/rehberler/blob/main/gta6.md) içinde |
| Claude Code | Kurulumu senin yerine yapsın istersen | [claude.com/claude-code](https://claude.com/claude-code) |

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Hepsini kurma; kullanıcının bilgisayarına uyan aracı öner ve onun seçimini al. API anahtarını kullanıcıdan iste; kendi başına oluşturma ya da bir yere yazma.

### Adım 1. Bilgisayarı tanı

```bash
uname -s; uname -m; docker --version; python3 --version; ffmpeg -version | head -1
```

Windows'ta PowerShell ile `docker --version` ve `winget --version` dene. Kullanıcıya şunu söyle:

- Docker var ve 8 GB+ RAM: OpenShorts ya da SupoClip.
- Docker yok, masaüstü uygulama istiyor: Cutawan (Windows, Apple Silicon Mac, Linux).
- Windows PC, 16 GB RAM, API ücreti ödemek istemiyor: Clips Kitty.
- Twitch ya da YouTube yayın kaydından sohbet patlamasına göre klip: GTAHunter6 (gta6.md rehberine yönlendir).

### Adım 2. Yasal uyarıyı oku

Kullanıcıya şunu söyle: yayın kliplerini yayınlamak için yayıncının izni ya da kampanya şartları gerekir. Onay almadan devam etme.

### Adım 3. Seçilen aracı kur

Her komuttan önce izin iste.

```bash
# OpenShorts (Docker)
git clone https://github.com/mutonby/openshorts.git
cd openshorts
docker compose up --build
# Sonra tarayıcıda http://localhost:5175 aç. Ayrıntı: README

# SupoClip (Docker)
git clone https://github.com/FujiwaraChoki/supoclip.git
cd supoclip
# Kökte .env dosyası oluştur: ASSEMBLY_AI_API_KEY, LLM, GOOGLE_API_KEY (README'deki örneğe bak)
docker-compose up -d
# Sonra tarayıcıda http://localhost:3107 aç

# Clips Kitty (Windows)
winget install ColinGPT9.ClipsKitty
```

- **Cutawan:** [Releases](https://github.com/JeremySNR/cutawan/releases/latest) sayfasından işletim sistemine uygun dosyayı (Windows `.exe`, macOS `.dmg`, Linux `.AppImage`) indirip çalıştır. İlk açılış sihirbazı yapay zekâ bağlantısını soruyor.
- **SupoClip:** `.env` içine anahtarları kullanıcıdan alıp yaz; anahtarları sohbette yankılama.
- **GTAHunter6:** [gta6.md](https://github.com/mert-builds/rehberler/blob/main/gta6.md) rehberini oku ve oradaki "Claude için kurulum talimatı" bölümünü uygula.

Kontrol: OpenShorts için `http://localhost:5175`, SupoClip için `http://localhost:3107` açılıyor; Cutawan ve Clips Kitty uygulama penceresi açılıyor.

### Adım 4. İlk deneme

Kullanıcıdan izni olan kısa bir video ya da kendi yayınının kaydını iste ve bir klip çıkarttır. Çıkan klibi birlikte izleyin, altyazı ve kadrajı kontrol edin.

---

## İpuçları

- **Önce kısa bir videoyla dene:** uzun yayın saatler sürebilir; 10-15 dakikalık bir kayıtla ayarı doğrula.
- **Çıkan klibi izle:** kadraj yüzü kaçırabilir, altyazı yanlış duyabilir. Yayınlamadan önce bir kez baştan sona izle.
- **Ücretsiz = sıfır maliyet değil:** bazıları kendi API anahtarını ister (OpenShorts, SupoClip). Anahtarın kullanım ücreti kendi hesabına yazılır; limitini kontrol et.
- **Lisansı oku:** SupoClip şirketlere kapalı, Clips Kitty AGPL-3.0. Bir işte kullanacaksan lisansı kendin kontrol et.
- **Kazanç garanti değil:** klibin izlenip izlenmeyeceği yayıncıya, içeriğe ve sana bağlı.
