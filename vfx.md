# Stüdyosuz film sahnesi: MiniMax H3 + ComfyUI ile yerel VFX

Kendini basit bir çekimle kaydediyorsun, yapay zeka seni bir ormana, çöle ya da 3D bir odaya yerleştiriyor. Bunu yapan model MiniMax H3; VFX sanatçısı Mickmumpitz bunun için ücretsiz ComfyUI iş akışları paylaştı. Model indirilebilir ve kendi bilgisayarında çalışıyor, ama güçlü bir ekran kartı istiyor.

> Bilgiler 6 Aralık 2026'da kaynaklardan okundu.

## Kaynaklar

| Ne | Link | Not |
|---|---|---|
| MiniMax H3 (model) | [github.com/MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) | 12.528 yıldız. Ağırlıklar indirilebilir, "MiniMax H3 Community License" (OSI onaylı açık kaynak lisansı değil) |
| ComfyUI için model dosyaları | [huggingface.co/comfy-org/minimax-h3](https://huggingface.co/comfy-org/minimax-h3) | bf16, int8, fp8 sürümleri, LoRA'lar, ControlNet |
| ComfyUI resmî kurulum rehberi | [docs.comfy.org: MiniMax H3](https://docs.comfy.org/tutorials/video/minimax/minimax-h3) | İş akışları: Template Library → Video |
| Mickmumpitz'in ücretsiz iş akışları | [mickmumpitz.ai](https://mickmumpitz.ai/posts/new-video-free-166463119) | Patreon üzerinden, ücretsiz gönderi |
| Mickmumpitz özel node'ları | [ComfyUI-Mickmumpitz-Nodes](https://github.com/mickmumpitz/ComfyUI-Mickmumpitz-Nodes) | MIT |

## Ne lazım?

- [ComfyUI](https://www.comfy.org) (0.30.1 veya üstü)
- Güçlü bir NVIDIA ekran kartı. Bir incelemeye göre örnek iş akışı optimize edilmeden 48 GB üstü VRAM istiyor; topluluğun daha az VRAM isteyen iş akışları var. Ekran kartın zayıfsa bulut GPU kiralamak daha mantıklı.
- Bol disk alanı (model dosyaları büyük).

## Kurulum

1. ComfyUI'yi kur ve güncelle.
2. ComfyUI Manager'dan şu node paketlerini ekle: KJNodes, VideoHelperSuite, Mickmumpitz Nodes.
3. Model dosyalarını Hugging Face sayfasından indirip ComfyUI'nin `models` klasörüne koy (resmî rehber hangi dosyanın nereye gideceğini yazıyor).
4. Mickmumpitz'in iş akışı dosyasını ComfyUI'ye sürükle. Kendi rehberinde "ref2va" modelini kullanmanı söylüyor.

Bunu Claude'a da yaptırabilirsin: Claude Code'u aç, bu sayfanın linkini yapıştır ve "ComfyUI'ye MiniMax H3 kurulumunu adım adım yap" de.

## Neler yapabiliyorsun?

- Çekimini referans verip kendini başka bir mekâna yerleştirmek.
- Prompt'u değiştirerek sahneyi yönlendirmek.
- Görsel (9'a kadar), video (3'e kadar) ve hatta ses (3'e kadar) referansı vermek.
- Tam kontrol için sahneyi Blender'da kurup referans olarak vermek (Mickmumpitz'in iş akışında anlatılıyor).

Videoda "her çekimi kontrol etmenin 7 yolu var" dedim; bu sayı Mickmumpitz'in kendi anlatımından, herkese açık bir sayfada listelenmiş halini bulamadık.

## Bilmen gerekenler

- Yerelde çıkış 768p. 2K çıkış için MiniMax'ın ücretli API'si gerekiyor.
- Her üretim 4-15 saniyelik klip; uzun sahneler parça parça üretiliyor.
- İş akışları ve model ücretsiz ama elektrik, ekran kartı ya da bulut GPU maliyeti sana ait.

Bunun gibi gurme bilgiler için takip et: [@mert.builds](https://www.instagram.com/mert.builds/)
