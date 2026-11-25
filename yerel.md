# Aboneliksiz, kendi bilgisayarında yapay zeka video: FreeVideo

[FreeVideo](https://github.com/FlashML-org/FreeVideo), MiniMax H3 video modelini kendi bilgisayarında çalıştıran açık kaynak bir uygulama. GitHub'da ~4,9 bin yıldız, kodu Apache-2.0 lisanslı.

## Ne lazım?

- NVIDIA ekran kartı: en az 8 GB video belleği ve 16 GB RAM (README: RTX 30 serisi ve üstü).
- Windows ve Linux destekleniyor. Mac (Apple silicon) sürümü deneme aşamasında.
- Mac'te yavaş: repo'nun kendi ölçümüne göre M5, 24 GB bellekli Mac'te 960x544, 10 saniyelik video yaklaşık 22 dakika sürüyor. Daha eski Mac'lerde daha uzun.

## Kurulum

Windows: [FreeVideo.exe](https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo.exe) indir, aç, **Install & launch**'a bas. Eksik modeller kendiliğinden iner.

Mac: [FreeVideo-Mac-arm64.dmg](https://github.com/FlashML-org/FreeVideo/releases/latest/download/FreeVideo-Mac-arm64.dmg) indir, Uygulamalar'a sürükle, aç. Apple henüz onaylamadığı için ilk açılışta macOS engelliyor; repodaki Mac rehberindeki adımlarla izin ver.

Linux ve diğer yollar: repodaki README.

Ya da Claude Code'a şunu de:

```
https://github.com/FlashML-org/FreeVideo reposunu README'deki adımlarla bilgisayarıma kur
ve ilk videoyu üretmeme yardım et.
```

## Claude Code ile video ürettirmek

v0.4.0'dan beri FreeVideo, Claude Code gibi bir yapay zeka ajanının kendi başına video üretmesine izin veriyor. Kurduktan sonra Claude'a "FreeVideo ile 5 saniyelik bir video üret" diyebilirsin.

## Bilmen gerekenler

- Kod Apache-2.0, ama model ağırlıklarının lisansı (MiniMax H3 Community License) bölge ve kullanım kısıtlamaları içeriyor. Ticari kullanmadan önce oku.
- Abonelik yok; elektrik ve donanım senden.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
