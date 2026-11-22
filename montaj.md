# Claude'u video editöre çevirmek: MONTAJ rehberi

Bu rehberde, Claude Code'u kurgucuya çeviren 7 GitHub reposu var. Her birinin ne işe yaradığı, lisansı, neye ihtiyaç duyduğu ve nasıl kurulacağı yazıyor. Sonda, bu carousel'i yaptığımız aracı da ekledim.

Kod bilmene gerek yok. Rehberi Claude Code'a okutuyorsun, kurulumu o yapıyor.

> Yıldız sayıları ve lisanslar [GitHub](https://github.com) üzerinden 22 Kasım 2026'da okundu. Sayılar her gün değişir.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/montaj.md

Önce bana 7 reponun listesini göster ve hangilerini kurmak
istediğimi sor. Her kurulumdan önce izin iste.
```

3. Claude listeyi gösterir; istediklerini seç. Hepsini kurmak zorunda değilsin.
4. Kurulum bitince Claude Code'u kapatıp yeniden aç.

---

## 7 repo

| # | Repo | Ne yapıyor | Lisans | Yıldız | Gerekenler |
|---|---|---|---|---|---|
| 1 | **ghost-editor** | Ham çekim girer, reel çıkar. Konuşan kafa kurgusu, 19 hazır stil | MIT | 678 | Apple Silicon Mac, yaklaşık 4 GB disk, ücretli Claude planı ile Claude Code |
| 2 | **ffmpeg-skill** | Kes, birleştir, altyazı ekle. 42 FFmpeg aracı, çıktıyı kendisi kontrol eder | MIT | 9.276 | `ffmpeg`, Python 3.10+, Node 16+. Claude Code, Cursor ya da Codex. Bulut ve API anahtarı yok |
| 3 | **claude-shorts** | Uzun videodan dikey kısa. Claude en iyi anları puanlıyor, animasyonlu altyazı | MIT | 463 | `ffmpeg`, Python 3.10+, Node.js 18+, Claude Code. Remotion ile render ediyor |
| 4 | **yt-dlp** | Videoyu web'den indirir. YouTube ve yüzlerce site | Unlicense | 209.671 | Python, `ffmpeg` (birleştirme için) |
| 5 | **Whisper** | Konuşmayı yazıya çevirir, Türkçe destekli. Kendi bilgisayarında çalışır | MIT | 113.229 | Python, `ffmpeg`. GPU şart değil |
| 6 | **threejs-skills** | Claude'a 3D öğretir: malzeme, ışık, shader, kamera hareketi | MIT | 4.335 | `npx` (Node.js) |
| 7 | **HyperFrames** | HTML yaz, video çıksın. Tarif et, proje gelsin | Apache-2.0 | 87.845 | Node.js 22+, `ffmpeg`. Claude Code eklentisi |
| + | **Remotion** (bizim kullandığımız) | Video = React. Bu carousel'in motoru | Özel lisans (aşağıya bak) | 74.760 | Node.js |

Her satır, slayttaki sırayla aynı. Bağlantılar:

1. ghost-editor: [github.com/kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor)
2. ffmpeg-skill: [github.com/kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
3. claude-shorts: [github.com/AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts)
4. yt-dlp: [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)
5. Whisper: [github.com/openai/whisper](https://github.com/openai/whisper)
6. threejs-skills: [github.com/CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills)
7. HyperFrames: [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
8. Remotion: [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion)

### Kısa notlar

- **ghost-editor:** Aracın kendisi ücretsiz, ama Claude Code ücretli bir Claude planı istiyor (README'de yazıyor). Linux ve Intel Mac denenmemiş. Kurulum sırasında ffmpeg, Node, Python, Whisper ve OpenCV de kuruluyor.
- **ffmpeg-skill:** README'ye göre bulut yok, API anahtarı yok, her şey bilgisayarında. Konuşmadan altyazı çıkarmak için ayrıca yerel bir konuşma motoru (örneğin `faster-whisper`) kurman gerekiyor.
- **claude-shorts:** README, NVIDIA ekran kartı öneriyor (hızlı yazıya dökme ve kodlama için). Kart yoksa işlemci ile de çalışıyor.
- **yt-dlp:** Eski sürüm YouTube'da hata veriyor; güncel tut. Video indirirken ilgili sitenin kurallarına ve telif hakkına dikkat et.
- **Whisper:** OpenAI'nin açık modeli. Kendi çalıştırmak için `pip install -U openai-whisper`.
- **threejs-skills:** three.js r186 sürümünü hedefliyor; Claude eski sürümün kodunu yazmasın diye var.
- **HyperFrames:** Apache-2.0, işlem başına ücret ve ticari kullanım eşiği yok (README'de yazıyor).

### Bu carousel'i bununla yaptık: Remotion

Bu carousel'in her slaytı Remotion ile, yani React koduyla çizildi. Remotion'ın özel bir lisansı var: [remotion.dev/license](https://www.remotion.dev/license) sayfasına göre bireyler ve en çok 3 kişilik şirketler için ücretsiz, daha büyük şirketler için ücretli şirket lisansı gerekiyor. GitHub bunu standart bir lisans olarak tanımıyor. Adım adım kurulum için [remotion.md](remotion.md) rehberine bak.

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Skill ve eklentileri kullanan | [claude.com/claude-code](https://claude.com/claude-code) |
| Node.js | `npx` ve çoğu repo için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`). HyperFrames için 22 ve üstü |
| Python 3.10+ | ffmpeg-skill ve claude-shorts için | Mac'te `python3 --version` ile bak |
| `ffmpeg` | Neredeyse hepsi için | Mac: `brew install ffmpeg` |
| Mac | ghost-editor için | Apple Silicon (M1 ve üstü) |

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Hangi repoları kuracağını kullanıcıya sor; hepsini kendi başına kurma. Her adımın sonundaki kontrolü çalıştır.

### Adım 1. Programları kontrol et

```bash
node --version; python3 --version; ffmpeg -version | head -1; yt-dlp --version
```

Eksik olanı söyle, izin alıp kur (Mac: `brew install node ffmpeg yt-dlp`). `yt-dlp` sürümü 90 günden eskiyse güncelle (`brew upgrade yt-dlp`).

### Adım 2. Listeyi göster, seçim al

Yukarıdaki 7 repoyu (ad + tek satır açıklama + gerekenler) göster. Kullanıcı bilgisayarına uymayan olursa (örneğin Intel Mac'te ghost-editor) uyar. Seçimi al.

### Adım 3. Seçilenleri kur

Her komuttan önce kullanıcıdan izin iste.

```bash
# 1. ghost-editor (Apple Silicon Mac). Repo, kendi INSTALL.md dosyasını izlemeni istiyor
git clone https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor
bash ~/.claude/skills/ghost-editor/scripts/doctor.sh
# doctor.sh'in "MISS" satırlarındaki komutları (izin alarak) çalıştır.
# Ayrıntı: ~/.claude/skills/ghost-editor/docs/INSTALL.md

# 2. ffmpeg-skill
npx ffmpeg-skill setup

# 3. claude-shorts
git clone https://github.com/AgriciDaniel/claude-shorts.git
cd claude-shorts && bash setup.sh && bash install.sh

# 4. yt-dlp
brew install yt-dlp

# 5. Whisper
pip install -U openai-whisper

# 6. threejs-skills
npx skills add cloudai-x/threejs-skills -g -a claude-code -y </dev/null

# 7. HyperFrames (Claude Code eklentisi)
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Notlar:

- `ghost-editor` için kullanıcıya Gemini anahtarı opsiyonunu da söyle (INSTALL.md'de anlatılıyor, ücretsiz katmanı var, kareler Google'a gönderilir). Anahtarı kullanıcıdan sormadan ekleme.
- `pip` "externally managed environment" derse `pip install --user` kullan ya da kullanıcıya sanal ortam (virtualenv) isteyip istemediğini sor.
- Bir döngü içinde `npx` çalıştırıyorsan her komuta `</dev/null` ekle.

### Adım 4. Bitir

Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle. Her repo için bir deneme cümlesi öner, örnek:

- ffmpeg-skill: "Bu videonun sessiz kısımlarını kes ve 9:16 yap."
- claude-shorts: "Bu uzun videodan en iyi 3 anı bul ve dikey kısa yap."
- ghost-editor: "Şu klibi Clean OS stilinde reele çevir."

---

## İpuçları

- **Hepsini kurma:** her skill ya da eklenti Claude'a talimat ekler. Önce iş akışına uyan bir ikisini dene.
- **Güvenlik:** bunlar Claude'un yetkileriyle çalışır. Kurmadan önce repo sayfasına bak.
- **Telif:** başkasının videosunu indirip kesiyorsan, yayınlamadan önce izin ve telif durumunu kontrol et.
- **Sıfırdan öğrenmek istersen:** Remotion ile kendi hattını kurmak için [remotion.md](remotion.md) rehberi.
