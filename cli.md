# MCP'si olmayan programı Claude Code'a bağla: CLI-Anything

Claude'u MCP'lerle kullanmak çok işe yarıyor ama her programın MCP'si yok. [CLI-Anything](https://github.com/HKUDS/CLI-Anything) bu açığı kapatıyor: kullanmak istediğin programı inceliyor ve Claude Code'un o programı komutlarla kullanabileceği bir arayüz (CLI) hazırlıyor.

- Repo: [github.com/HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- Lisans: Apache-2.0 (açık kaynak, ücretsiz)
- Yıldız: 71.473 (6 Aralık 2026'da GitHub API'den okundu)

## Ne lazım?

- [Claude Code](https://claude.com/claude-code)
- Bağlamak istediğin program bilgisayarında kurulu olmalı (ör. GIMP, Blender, draw.io). CLI-Anything programı kurmuyor, kurulu programı komutla kullanılır hale getiriyor.

## 1. Kurulum

En kolay yol: Claude Code'u aç, bu sayfanın linkini yapıştır ve "bunu kur" de. Kendin kurmak istersen Claude Code içinde sırayla şunları yaz:

```
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

## 2. Bir programı Claude'a bağla

Claude Code içinde programın klasörünü ya da kaynak kodunun repo linkini ver:

```
/cli-anything ./gimp
/cli-anything https://github.com/blender/blender
```

CLI-Anything önce programı inceliyor, sonra Claude'un çağırabileceği komutları ve bunların nasıl kullanılacağını yazıyor. Bundan sonra Claude'a "şu görseli şöyle düzenle" gibi bir iş verdiğinde, programı bu komutlarla kullanıyor.

## 3. Hazır CLI'lar: CLI-Hub

Bazı programların CLI'ı hazır. Listesi [clianything.cc](https://clianything.cc/) sitesinde. Hazır olanı kurmak için:

```bash
pip install cli-anything-hub
cli-hub install gimp
```

Claude'un hub'ı kendisi kullanması için skill olarak da ekleyebilirsin:

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

## Repodaki örnekler

Repo README'sinde kayıtlı demolar var: CAD (FreeCAD), 3D sahne (Blender), diyagram (draw.io) ve bir oyunu ajanın oynaması. Videodaki demo görüntüleri bu README'den, hızlandırılmış hali.

## Bilmen gerekenler

- Program bilgisayarında kurulu değilse CLI-Anything onu çalıştıramaz.
- Her programda aynı derecede iyi sonuç vermeyebilir. Önce küçük bir işle dene, sonra büyüt.
- Claude'a komut çalıştırma izni veriyorsun. Önemli dosyaların yedeği olsun, Claude'un önerdiği komutları okuyup onayla.

Bunun gibi gurme bilgiler için takip et: [@mert.builds](https://www.instagram.com/mert.builds/)
