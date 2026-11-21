# Claude'u akıllandıran 13 skill: SKILL rehberi

Claude için on binlerce skill var. Bu rehberde, benim bilgisayarımda kurulu ve kullandığım 13 tanesi var: ne işe yaradıkları, nereden geldikleri ve tek komutla nasıl kurulacakları.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> Hepsi ücretsiz ve açık kaynak. Kurulum sayıları [skills.sh](https://skills.sh) sitesinden, 21 Kasım 2026'da okundu.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/skill.md

Önce bana 13 skill'in listesini göster ve hangilerini kurmak
istediğimi sor. Her kurulumdan önce izin iste.
```

3. Claude listeyi gösterir; istediklerini seç. Hepsini de kurabilirsin.
4. Kurulum bitince Claude Code'u kapatıp yeniden aç. Skill'ler konu açılınca kendiliğinden devreye girer.

---

## 13 skill

### Claude'u akıllandır

| # | Skill | Ne yapıyor | Kaynak | Kurulum |
|---|---|---|---|---|
| 1 | **grill-me** | Plan ya da prompt sağlamlaşana kadar sana sorular soruyor | [mattpocock/skills](https://github.com/mattpocock/skills) | 1.6M |
| 2 | **caveman** | Claude'u kısa konuşturuyor, çok daha az token harcıyor | [juliusbrussee/caveman](https://github.com/juliusbrussee/caveman) | 640.9K |
| 3 | **agent-browser** | Gerçek bir tarayıcı açıp senin yerine tıklıyor, form dolduruyor, ekran görüntüsü alıyor | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | 1.6M |
| 4 | **find-skills** | Her iş için en uygun skill'i bulup öneriyor | [vercel-labs/skills](https://github.com/vercel-labs/skills) | 4.5M |

### Tasarım

| # | Skill | Ne yapıyor | Kaynak | Kurulum |
|---|---|---|---|---|
| 5 | **anti-ui-slop** | Arayüzlerdeki o sıradan "yapay zekâ yapmış" görünümü engelliyor | [github/awesome-copilot](https://github.com/github/awesome-copilot) | 1.5K |
| 6 | **web-design-guidelines** | Sitene profesyonel tasarım kurallarını uygulatıyor | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 889.9K |
| 7 | **canvas-design** | Afiş ve görsel tasarımlarını bir seviye yükseltiyor | [anthropics/skills](https://github.com/anthropics/skills) | 137.2K |

### Görünür ol

| # | Skill | Ne yapıyor | Kaynak | Kurulum |
|---|---|---|---|---|
| 8 | **seo-audit** | Siteni Google için denetleyip ne düzeltmen gerektiğini söylüyor | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 262.2K |
| 9 | **ai-seo** | Aynı işi ChatGPT ve yapay zekâ aramaları için yapıyor | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 171.0K |

### Video

| # | Skill | Ne yapıyor | Kaynak | Kurulum |
|---|---|---|---|---|
| 10 | **video-lens** | İstediğin YouTube videosunu özetleyip zaman damgalı rapor çıkarıyor | [kar2phi/video-lens](https://github.com/kar2phi/video-lens) | 1.6K |
| 11 | **video-use** | Videolarını sohbet ederek kesip biçiyor: altyazı, renk, kesim | [browser-use/video-use](https://github.com/browser-use/video-use) | 6.4K |

### İş

| # | Skill | Ne yapıyor | Kaynak | Kurulum |
|---|---|---|---|---|
| 12 | **content-strategy** | Tüm içerik planını çıkarıyor | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 183.6K |
| 13 | **pricing** | Ürününe ya da hizmetine ne fiyat koyacağını hesaplıyor | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 96.2K |

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Skill'leri kullanan | [claude.com/claude-code](https://claude.com/claude-code) |
| Node.js | `npx skills` kurulum aracı için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`) |

Bazı skill'ler ilk kullanımda ek kurulum ister. Claude, skill'i ilk kullandığında eksik olanı söyler:

- **agent-browser:** kendi tarayıcı aracı (`npm i -g agent-browser && agent-browser install`).
- **video-use:** `ffmpeg` ve bir ElevenLabs API anahtarı (yazıya dökme için; [elevenlabs.io](https://elevenlabs.io/app/settings/api-keys)).
---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Kurulumlar kullanıcı düzeyinde (global) olsun.

### Adım 1. Node.js kontrolü

```bash
node --version && npx --version
```

Yoksa kullanıcıdan izin alıp kur (Mac: `brew install node`).

### Adım 2. Listeyi göster, seçim al

Kullanıcıya yukarıdaki 13 skill'i (ad + tek satır açıklama) göster. Hangilerini istediğini sor. "Hepsi" derse 13'ünü kur.

### Adım 3. Seçilenleri kur

Her skill için bu komutu çalıştır (`-g` = kullanıcı düzeyinde, `-a claude-code` = Claude Code için, `-y` = onay sorma):

```bash
npx skills add mattpocock/skills -s grill-me -g -a claude-code -y
npx skills add juliusbrussee/caveman -s caveman -g -a claude-code -y
npx skills add vercel-labs/agent-browser -s agent-browser -g -a claude-code -y
npx skills add vercel-labs/skills -s find-skills -g -a claude-code -y
npx skills add github/awesome-copilot -s anti-ui-slop -g -a claude-code -y
npx skills add vercel-labs/agent-skills -s web-design-guidelines -g -a claude-code -y
npx skills add anthropics/skills -s canvas-design -g -a claude-code -y
npx skills add coreyhaines31/marketingskills -s seo-audit -g -a claude-code -y
npx skills add coreyhaines31/marketingskills -s ai-seo -g -a claude-code -y
npx skills add kar2phi/video-lens -s video-lens -g -a claude-code -y
npx skills add browser-use/video-use -s video-use -g -a claude-code -y
npx skills add coreyhaines31/marketingskills -s content-strategy -g -a claude-code -y
npx skills add coreyhaines31/marketingskills -s pricing -g -a claude-code -y
```

Bir döngü içinde çalıştırıyorsan her komuta `</dev/null` ekle; yoksa `npx` döngünün girdisini okur ve sadece ilk satır kurulur.

Kontrol: `ls ~/.claude/skills` kurulan her skill'in klasörünü gösteriyor.

### Adım 4. Bitir

Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle. Sonra her skill için bir deneme cümlesi öner, örnek:

- grill-me: "Bu planı grill-me ile sorgula."
- video-lens: "Şu YouTube videosunu özetle: <link>"
- pricing: "Hizmetime ne fiyat koymalıyım?"

---

## İpuçları

- **Az ama doğru:** her skill Claude'a talimat ekler. İhtiyacın olmayanı kurma; `npx skills remove <ad>` ile kaldırabilirsin.
- **Güvenlik:** skill'ler Claude'un yetkileriyle çalışır. Kurmadan önce kaynağına bak; skills.sh her sayfada güvenlik denetimi sonucunu gösteriyor.
- **Güncelleme:** `npx skills update` hepsini günceller.
