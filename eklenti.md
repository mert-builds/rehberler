# Premiere'den Blender'a, konuşarak düzenle: EKLENTİ rehberi

Claude'u video, ses ve 3D programlarına bağlayan 7 açık kaynak eklenti var. Bu rehberde her birinin ne işe yaradığı, lisansı, neye ihtiyaç duyduğu ve kurulum komutları yazıyor. Eklentilerin hepsi ücretsiz; ama bağlandıkları programların bir kısmı ücretli. Aşağıda hangisinin ücretli olduğunu açıkça yazdım.

Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> Yıldız sayıları ve lisanslar [GitHub](https://github.com) üzerinden 7 Aralık 2026'da okundu. Sayılar her gün değişir.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/eklenti.md

Önce bana 7 eklentinin listesini göster ve hangi programları
kullandığımı sor. Sadece onlar için kurulum yap. Her kurulumdan
önce izin iste.
```

3. Claude listeyi gösterir; sadece kullandığın programların eklentisini seç. Hepsini kurmak zorunda değilsin.
4. Kurulum bitince Claude Code'u (ve ilgili programı) kapatıp yeniden aç.

DaVinci Resolve için daha ayrıntılı bir rehber zaten var: [resolve.md](resolve.md) (RESOLVE).

---

## 7 eklenti

| # | Eklenti | Ne yapıyor | Lisans | Yıldız | Program ücretli mi? |
|---|---|---|---|---|---|
| 1 | **Premiere Pro MCP** | Claude, Premiere projeni açar ve düzenler. 283 Premiere aracı | MIT | 1.006 | Evet, Premiere Pro Adobe aboneliği ister |
| 2 | **After Effects MCP** | Açık After Effects'e bağlanır, projeyi okur, düzenler, render alır | MIT | 206 | Evet, After Effects Adobe aboneliği ister |
| 3 | **DaVinci Resolve MCP** | Kurguyu ve renk ayarını konuşarak yaptırır. Resolve'un resmi Scripting API'sini kullanır | MIT | 4.623 | Tam kontrol Resolve Studio ister (ücretli); ücretsiz sürümde kısıtlı |
| 4 | **Final Cut MCP** | Timeline'ı FCPXML ile okur ve yazar. Canlı modda açık uygulamaya gönderir | MIT | 173 | Evet, Final Cut Pro ücretli ve sadece Mac |
| 5 | **VectCutAPI** | CapCut taslağı üretir, sen CapCut'ta açarsın. İçinde MCP sunucusu var | Apache-2.0 | 2.415 | Eklenti ücretsiz. CapCut'ın kendi aracı değil, topluluk projesi |
| 6 | **Blender MCP** | Claude, Blender'da Python yazarak sahne kurar | GPL-3.0 | 37.603 | Hayır, eklenti de Blender da ücretsiz |
| 7 | **Ableton MCP** | Parça açar, klip dizer: müziği konuşarak yaparsın | MIT | 3.515 | Evet, Ableton Live ücretli |

Bağlantılar (slayttaki sırayla):

1. Premiere Pro MCP: [github.com/hetpatel-11/Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP)
2. After Effects MCP: [github.com/kumoproductions/mcp-aftereffects](https://github.com/kumoproductions/mcp-aftereffects)
3. DaVinci Resolve MCP: [github.com/samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp)
4. Final Cut MCP: [github.com/DareDev256/fcp-mcp-server](https://github.com/DareDev256/fcp-mcp-server)
5. VectCutAPI: [github.com/sun-guannan/VectCutAPI](https://github.com/sun-guannan/VectCutAPI)
6. Blender MCP: [github.com/ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)
7. Ableton MCP: [github.com/ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp)

### Kısa notlar

- **Premiere Pro MCP:** README, Premiere Pro 2020 ve sonrası, Node.js 20+ istiyor. Premiere, Claude (ya da başka istemci) ve paket aynı bilgisayarda olmalı. README macOS'te doğrulandığını, Windows için kurulum kontrollerinin GitHub Actions'ta yapıldığını yazıyor.
- **After Effects MCP:** Windows ya da macOS, After Effects 2024-2026, Node.js 24+. Tek After Effects çalıştırıyorsan After Effects tarafında bir şey kurmak gerekmiyor. macOS ilk kullanımda After Effects'i kontrol etmek için izin isteyebilir.
- **DaVinci Resolve MCP:** Resolve Studio'da Preferences > General > External scripting using ayarını Local yap. README'ye göre ücretsiz sürümde bu ayar işe yaramıyor, ayrı bir köprü betiği gerekiyor. README macOS'te doğrulandığını yazıyor. Claude Code README'de test edilmiş istemciler arasında.
- **Final Cut MCP:** README, Final Cut Pro for Mac 10.4 ve sonrası ile Python 3.10+ istiyor. iPad uygulamasında FCPXML yolu yok. Canlı mod sadece macOS'te.
- **VectCutAPI:** CapCut ya da Jianying'de açabileceğin bir taslak klasörü üretiyor. README, `save_draft` ile oluşan `dfd_` klasörünü CapCut'ın taslaklar klasörüne kopyalamanı söylüyor. Python 3.10+ ve FFmpeg gerekiyor.
- **Blender MCP:** README, Blender 3.0+ ve Python 3.10+ istiyor. Eski adı `blender-mcp`; hâlâ çalışıyor.
- **Ableton MCP:** README, Ableton Live 10 ve üstünü istiyor. İki MCP sunucusunu aynı anda çalıştırma uyarısı var: Cursor ve Claude Desktop'tan sadece birinde çalıştır.

### Bonus: Adobe'nin resmi Claude bağlantısı

Adobe de kendi resmi Claude bağlantısını duyurdu: "Adobe for creativity", 28 Nisan 2026. Adobe'nin blog yazısına göre Photoshop, Illustrator, Premiere, Lightroom, Express, InDesign, Firefly ve Stock'u kapsıyor: [blog.adobe.com](https://blog.adobe.com/en/publish/2026/04/28/adobe-for-creativity-connector). Yukarıdaki topluluk eklentileri bundan bağımsız.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Eklentileri bağlayan istemci | [claude.com/claude-code](https://claude.com/claude-code) |
| Node.js | Premiere, After Effects ve DaVinci eklentileri için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`). After Effects için 24+, Premiere için 20+ |
| uv | Final Cut, Blender ve Ableton eklentileri için | Mac: `brew install uv` ([uv'nin sayfası](https://docs.astral.sh/uv/getting-started/installation/)) |
| Python 3.10+ | VectCutAPI, Blender ve Final Cut için | Mac'te `python3 --version` ile bak |
| FFmpeg | VectCutAPI için | Mac: `brew install ffmpeg` |
| Kullandığın program | Eklenti sadece bağlanıyor, programı kurmuyor | Ücretli olanlar yukarıdaki tabloda |

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Hangi programları kullandığını sor ve sadece onların eklentisini kur; hepsini kendi başına kurma. Her komuttan önce kullanıcıdan onay al. README'de olmayan bir komut uydurma; emin olmadığın adım için kullanıcıya repo'nun README'sini göster.

### Adım 1. Programları kontrol et

```bash
node --version; python3 --version; uv --version; ffmpeg -version | head -1
```

Eksik olanı söyle, izin alıp kur (Mac: `brew install node uv ffmpeg`).

### Adım 2. Listeyi göster, seçim al

Yukarıdaki 7 eklentiyi (ad + tek satır açıklama + program ücretli mi) göster. Kullanıcı hangi programları kullanıyorsa onları seçsin.

### Adım 3. Seçilenleri kur

Komutlar her repo'nun README'sinden alındı.

```bash
# 1. Premiere Pro MCP
npm install -g adobe-premiere-pro-mcp
premiere-pro-mcp --install-cep
premiere-pro-mcp --doctor
# Sonra Premiere'i yeniden başlat, Window > Extensions > MCP Bridge (CEP) panelini aç,
# kurulumun gösterdiği klasörü ayarla ve köprüyü başlat.

# 2. After Effects MCP (önce After Effects'i aç ve projeyi yükle)
claude mcp add aftereffects -- npx -y @kumoproductions/mcp-aftereffects

# 3. DaVinci Resolve MCP (Resolve Studio'da önce External scripting using = Local yap)
npx davinci-resolve-mcp setup

# 4. Final Cut MCP
claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server

# 5. VectCutAPI
git clone https://github.com/sun-guannan/VectCutAPI.git
cd VectCutAPI
python -m venv venv-capcut
source venv-capcut/bin/activate
pip install -r requirements.txt
pip install -r requirements-mcp.txt
cp config.json.example config.json

# 6. Blender MCP
uvx mcp-for-blender setup
# Claude Code'a elle eklemek istersen:
claude mcp add blender uvx mcp-for-blender

# 7. Ableton MCP
claude mcp add AbletonMCP uvx ableton-mcp
uvx --from ableton-mcp ableton-mcp-install-script
# Sonra Ableton Live'ı aç: Settings/Preferences > Link, Tempo & MIDI >
# Control Surface = AbletonMCP, Input ve Output = None.
```

Notlar:

- VectCutAPI için MCP sunucusunu başlatma ve `mcp_config.json` ayarı README'deki "MCP Integration Guide" bölümünde (`python mcp_server.py`, `command: python3`). README'de Claude Code için hazır bir `claude mcp add` satırı yok; kullanıcıya o bölümü göster, komut uydurma.
- Premiere ve DaVinci kurulumları programın içinde ek adım istiyor (yukarıdaki yorumlara bak). Bu adımları kullanıcıyla birlikte yap.
- Blender kurulumundan sonra AI uygulamasını tamamen kapatıp yeniden aç, sonra Blender'ı aç.

### Adım 4. Bitir

Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle. Her eklenti için bir deneme cümlesi öner, örnek:

- Premiere Pro MCP: "Premiere bağlantısını doğrula, projedeki dizileri listele."
- Blender MCP: "Blender'da turuncu bir küp ve altında beyaz bir zemin kur."
- DaVinci Resolve MCP: "Açık projedeki zaman çizelgelerini listele."

---

## İpuçları

- **Önce kopya üzerinde dene:** eklentiler projeni değiştirebilir. Gerçek projenin yedeğini al, ilk denemeyi bir kopyada yap.
- **Hepsini kurma:** her eklenti Claude'a bir kapı daha açar. Sadece kullandığın programlarınkini kur.
- **Güvenlik:** bunlar Claude'un yetkileriyle çalışır. Kurmadan önce repo sayfasına bak.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
