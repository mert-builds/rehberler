# Claude'a kurduğum 19 şey: EKİP rehberi

Claude Code benim CEO'm. Ona bir ekip kurdum: 19 araç, 4 departman, her birinin tek bir işi var. Bu rehberde hepsinin ne yaptığını, kaç kez çalıştığını, kaynağını ve nasıl kurulacağını anlatıyorum.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> **Çağrı sayıları** "son 60 günde Claude Code'da kaç kez çalıştı" demek. Kendi kullanımımdan 21 Kasım 2026'da ölçüldü; senin sayın farklı olur. Yıldız, lisans ve kurulum sayıları [GitHub](https://github.com) ve [skills.sh](https://skills.sh) üzerinden 22 Kasım 2026'da okundu.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/ekip.md

Önce bana 19 aracın listesini göster ve hangilerini kurmak
istediğimi sor. Her kurulumdan önce izin iste.
```

3. Claude listeyi gösterir; istediklerini seç. Hepsini kurmak zorunda değilsin.
4. Kurulum bitince Claude Code'u kapatıp yeniden aç.

---

## 19 şey, 4 departman

### 1. Kur & test et

Planla, gönder, müşteriden önce boz.

| # | Araç | Rolü | Ne yapıyor | Çağrı (60 gün) | Kaynak ve kurulum |
|---|---|---|---|---|---|
| 1 | **Superpowers** | Baş Planlamacı | Kod yazmadan önce işi planlar | 7 | [obra/superpowers](https://github.com/obra/superpowers) (MIT, 323.719 yıldız). Claude Code içinde: `/plugin install superpowers@claude-plugins-official` |
| 2 | **GitHub CLI** | Yayın Sorumlusu | PR açar, kodu gönderir | 114 | [cli/cli](https://github.com/cli/cli) (MIT, 47.130 yıldız). Mac: `brew install gh` |
| 3 | **Python** | Veri Analisti | Veriyi okur, scripti çalıştırır | 1510 | [python.org/downloads](https://www.python.org/downloads/) |
| 4 | **Node.js** | Script Koşucusu | JavaScript scriptlerini çalıştırır | 127 | [nodejs.org](https://nodejs.org). Mac: `brew install node` |
| 5 | **Xcode** | iOS Ustası | iPhone uygulamasını derler | 200 | [developer.apple.com/xcode](https://developer.apple.com/xcode/) (yalnızca Mac) |

### 2. Tasarla & canlandır

Yapay zekâ kokmasın, video da çıksın.

| # | Araç | Rolü | Ne yapıyor | Çağrı (60 gün) | Kaynak ve kurulum |
|---|---|---|---|---|---|
| 6 | **Remotion** | Video Mühendisi | React kodundan video çıkarır | 52 | [remotion-dev/skills](https://github.com/remotion-dev/skills) (7.733 yıldız). `npx skills add remotion-dev/skills`. Adım adım: [remotion.md](remotion.md) |
| 7 | **ffmpeg** | Kurgucu | Keser, birleştirir, sıkıştırır | 134 | [ffmpeg.org](https://ffmpeg.org). Mac: `brew install ffmpeg` |
| 8 | **Higgsfield** | Görsel Üretici | Kapak fotoğrafı ve görsel üretir | 125 | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (MIT, 2.038 yıldız). `npx skills add higgsfield-ai/skills`. Higgsfield hesabı gerekir |
| 9 | **frontend-design** | Tasarım Ortağı | Şablon görünümünü kırar | 1 | [anthropics/skills](https://github.com/anthropics/skills) içinde, skills.sh'te 1.150.774 kurulum. `npx skills add anthropics/skills -s frontend-design -g -a claude-code -y` |

### 3. Araştır & bul

Bütün web açık, kendi tarayıcımda.

| # | Araç | Rolü | Ne yapıyor | Çağrı (60 gün) | Kaynak ve kurulum |
|---|---|---|---|---|---|
| 10 | **Claude in Chrome** | Web Asistanı | Benim Chrome'umda tıklar, okur | 4181 | [Chrome eklentisi](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) ve [Claude Code rehberi](https://code.claude.com/docs/en/chrome) |
| 11 | **WebFetch** | Sayfa Okuyucu | Bir sayfayı temiz metne çevirir | 260 | Claude Code'un yerleşik aracı, kurulum yok ([araçlar listesi](https://code.claude.com/docs/en/tools-reference)) |
| 12 | **WebSearch** | Araştırmacı | Güncel bilgiyi bulur | 135 | Claude Code'un yerleşik aracı, kurulum yok ([araçlar listesi](https://code.claude.com/docs/en/tools-reference)) |
| 13 | **CourtListener** | Hukuk Arşivi | Mahkeme kararlarını tarar | 54 | Claude'a bağlanan bir bağlayıcı (connector). Veri kaynağı: [courtlistener.com](https://www.courtlistener.com/help/api/). Bağlayıcı kurulumu: [Claude yardım sayfası](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) |
| 14 | **yt-dlp** | Video İndirici | Referans videoyu indirir | 3 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense, 209.671 yıldız). Mac: `brew install yt-dlp` |

### 4. Ofisi yönet

Kimsenin istemediği işler, bir de token.

| # | Araç | Rolü | Ne yapıyor | Çağrı (60 gün) | Kaynak ve kurulum |
|---|---|---|---|---|---|
| 15 | **Claude Docs** | Yazı İşleri | Planı paylaşılır belgeye çevirir | 22 | Claude hesabına bağlanan bir bağlayıcı. Bağlayıcı kurulumu: [Claude yardım sayfası](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) |
| 16 | **Artifacts** | Sayfa Yayıncısı | Raporu tek linke çevirir | 25 | Claude hesabının özelliği; Claude Code'da benim hesabımda bir araç olarak geliyor. Senin hesabında çıkmayabilir |
| 17 | **Google Calendar** | Ajanda | Haftamı benden önce bilir | 4 | Claude bağlayıcısı. [Claude yardım sayfası](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) |
| 18 | **Gmail** | Posta Müdürü | Yanıt taslağını yazar | 3 | Claude bağlayıcısı. [Claude yardım sayfası](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) |
| 19 | **caveman** | Token Tasarrufçusu | Cevapları kısaltır, token kurtarır | | [juliusbrussee/caveman](https://github.com/juliusbrussee/caveman) (Apache-2.0, 121.979 yıldız). `npx skills add juliusbrussee/caveman -s caveman -g -a claude-code -y`. skills.sh'te 640.4K kurulum |

Slayttaki sıra ve sayılar aynı. `caveman` bir skill olduğu için çağrı sayısı yok.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Hepsini yöneten | [claude.com/claude-code](https://claude.com/claude-code) |
| Node.js | `npx skills` kurulum aracı için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`) |
| Homebrew (Mac) | `brew install` komutları için | [brew.sh](https://brew.sh) |
| Chrome ya da Edge | Claude in Chrome için | WSL'de çalışmıyor; ayrıntı [rehberde](https://code.claude.com/docs/en/chrome) |
| Claude hesabı | Bağlayıcılar (Gmail, Calendar, Docs, CourtListener) için | Hangi bağlayıcıların çıktığı hesabına ve planına göre değişir |
| Higgsfield hesabı | Higgsfield skill'i için | [higgsfield.ai](https://higgsfield.ai) |

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Hepsini kurma; kullanıcının işine yarayanı sor ve seçimini al. Hesap bağlamayı (Gmail, Calendar vb.) kendi başına yapma; kullanıcıya yardım sayfasını göster ve kendisinin bağlamasını iste.

### Adım 1. Node.js ve Homebrew kontrolü

```bash
node --version && npx --version; brew --version
```

Eksik olanı söyle, izin alıp kur.

### Adım 2. Listeyi göster, seçim al

Yukarıdaki 19 aracı (departman, ad, tek satır açıklama) göster. Hangilerini istediğini sor. Kullanıcının bilgisayarında zaten olanı (örneğin Node.js) atla.

### Adım 3. Seçilenleri kur

Her komuttan önce izin iste. `-g` kullanıcı düzeyinde, `-a claude-code` Claude Code için, `-y` onay sorma demek.

```bash
# Skill'ler
npx skills add remotion-dev/skills -g -a claude-code -y </dev/null
npx skills add higgsfield-ai/skills -g -a claude-code -y </dev/null
npx skills add anthropics/skills -s frontend-design -g -a claude-code -y </dev/null
npx skills add juliusbrussee/caveman -s caveman -g -a claude-code -y </dev/null

# Programlar (Mac)
brew install gh ffmpeg yt-dlp node
```

- **Superpowers** için kullanıcıdan Claude Code içinde şunu yazmasını iste (eklenti komutlarını kullanıcı girer): `/plugin install superpowers@claude-plugins-official`
- **Python, Xcode:** kullanıcıdan izin alıp kur; Xcode Mac App Store'dan ya da developer.apple.com üzerinden iner.
- **Claude in Chrome:** [rehberi](https://code.claude.com/docs/en/chrome) izle: eklenti Chrome Web Store'dan kurulur, sonra Claude Code'da bağlanır.
- **WebFetch, WebSearch:** kurulum yok, zaten yerleşik.
- **CourtListener, Claude Docs, Google Calendar, Gmail:** Claude hesabında bağlayıcı olarak eklenir. Kullanıcıya [yardım sayfasını](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) göster, kendisinin bağlamasını iste.
- **Higgsfield:** skill kurulumu README'ye göre Higgsfield CLI kurulumu ve girişini de ister; kullanıcıya sor.

Kontrol: `ls ~/.claude/skills` kurulan skill'lerin klasörlerini gösteriyor. Programlar için `gh --version`, `ffmpeg -version`, `yt-dlp --version`.

### Adım 4. Bitir

Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle. Her kurulan araç için bir deneme cümlesi öner:

- caveman: "Caveman moduna geç."
- GitHub CLI: "Bu değişikliklerle bir PR aç."
- ffmpeg: "Bu videonun ilk 10 saniyesini kes."

---

## İpuçları

- **Birinden başla:** 19'unu birden kurma. İşine en çok yarayacak bir tanesi ile başla, bir hafta kullan.
- **Her aracın tek işi var:** bir aracı ne için kurduğunu bil. Claude'a "bu iş için hangi aracı kullandın" diye sorabilirsin.
- **Güvenlik:** skill ve eklentiler Claude'un yetkileriyle çalışır. Kurmadan önce kaynağına bak. skills.sh her sayfada güvenlik denetimi sonucunu gösteriyor.
- **Bağlayıcılar kişisel veriye dokunur:** Gmail ve takvim bağlayınca Claude'un neleri okuyabileceğini yardım sayfasından kontrol et.
- **Sayılar benim:** çağrı sayıları benim kullanımım. Senin işin başka olacak; sayı bir sıralama değil, bir fikir.
