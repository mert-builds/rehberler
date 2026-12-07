# Claude'a oyun yaptıran 5 ücretsiz araç

Kod bilmeden oyun fikrini denemek istiyorsan bu 5 açık kaynak araç Claude'u bir oyun stüdyosuna çeviriyor. Hepsi ücretsiz (MIT ya da Apache-2.0). Bazılarının görsel ve 3D üretimi için kendi API anahtarın gerekebiliyor, aşağıda tek tek yazdım.

> Yıldız sayıları 6 Aralık 2026'da GitHub API'den okundu. Sayılar her gün değişir.

| # | Araç | Ne yapıyor | Tür | Yıldız | Lisans |
|---|---|---|---|---|---|
| 1 | [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 49 ajanlı oyun stüdyosu şablonu | Şablon repo | 42.341 | MIT |
| 2 | [Godogen](https://github.com/htdt/godogen) | Oyunu Godot'ta kuruyor, görselleri ve 3D modelleri üretiyor | Skill | 7.567 | MIT |
| 3 | [Sprite Gen](https://github.com/aldegad/sprite-gen) | Tek çizimden yürüme, koşma, saldırı animasyonları | Skill + CLI | 4.527 | Apache-2.0 |
| 4 | [Unity MCP](https://github.com/CoplayDev/unity-mcp) | Claude'un Unity Editor'ü kullanması | MCP | 16.484 | MIT |
| 5 | [Godot MCP](https://github.com/Coding-Solo/godot-mcp) | Oyunu çalıştırıp hata çıktısını Claude'a veriyor | MCP | 6.919 | MIT |

## En kolay yol

Claude Code'u aç, bu sayfanın linkini yapıştır ve "bunlardan hangisi bana uyar, kur" de. Kendin kurmak istersen aşağıdaki komutlar.

## 1. Claude Code Game Studios

Claude'u yönetmenden QA test uzmanına kadar 49 ajanlı bir stüdyoya çeviren şablon (75 skill, hook'lar, stüdyo hiyerarşisi).

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git oyunum
cd oyunum
claude
```

Claude Code içinde `/start` yaz ya da fikrini tek cümleyle ver:

```
/prototype akşam olunca nadir balıkların yemi tuttuğu bir balık tutma oyunu
```

Sonuç bir prototip. Bitmiş, yayınlanmaya hazır bir oyun değil; üzerine konuşarak geliştiriyorsun.

## 2. Godogen

Claude Code ya da Codex için iki skill: oyunu Godot'ta (ayrıca Bevy, Babylon.js, three.js, HTML) kuruyor ve görselleri üretiyor.

```bash
npx skills add htdt/godogen
```

Bilmen gereken: görseller GPT-Image gibi ücretli API'lerle üretiliyor (kendi anahtarın). Yerel 3D, ses ve seslendirme üretimi için NVIDIA ekran kartı gerekiyor.

## 3. Sprite Gen

Kahramanının tek bir çizimini veriyorsun; yürüme, koşma, saldırı gibi animasyon satırlarını üretip arka planı temizliyor ve oyun motoruna hazır sprite sheet çıkarıyor.

```bash
git clone https://github.com/aldegad/sprite-gen.git
cd sprite-gen
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
```

Bilmen gereken: üretim için Codex/Grok aboneliği ya da `OPENAI_API_KEY` kullanıyor (kullandıkça ücret).

## 4. Unity MCP

Claude'un Unity Editor'ü doğal dille kullanmasını sağlıyor: sahneye obje ekleme, script yazma, ayar değiştirme.

1. Unity 2021.3+ ve Python 3.10+ (uv) kurulu olsun.
2. Unity'de Package Manager → "Add package from git URL":

```
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
```

3. Kurulum ayrıntıları: [coplaydev.github.io/unity-mcp](https://coplaydev.github.io/unity-mcp/)

## 5. Godot MCP

Claude'a Godot'u açtırıp oyunu çalıştırıyor ve hata çıktısını okutuyor. Hatayı Claude görüp düzeltiyor.

```bash
claude mcp add godot -- npx @coding-solo/godot-mcp
```

Godot ve Node.js kurulu olmalı. Not: bu repo bir süredir güncellenmiyor (son güncelleme Nisan 2026).

## Bilmen gerekenler

- Araçlar ücretsiz ama Claude Code için bir Claude planı gerekiyor; görsel/3D üretimi yapan araçlar kendi API maliyetini getirebilir.
- Hepsi "eklenti" değil: 1 şablon repo, 2 ve 3 skill, 4 ve 5 MCP sunucusu.
- Claude'a komut çalıştırma izni veriyorsun. Projeni git ile yedekle, önerilen komutları okuyup onayla.

Bunun gibi gurme bilgiler için takip et: [@mert.builds](https://www.instagram.com/mert.builds/)
