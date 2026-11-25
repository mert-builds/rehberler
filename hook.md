# Instagram için 13 ücretsiz Claude skill'i: instagram-agent-skill

[instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill), bir Instagram hesabını yönetmek için yazılmış 13 Claude skill'i. GitHub'da ~9 bin yıldız, MIT lisanslı. Kayıt yok, API anahtarı yok, hiçbir şey bağlamıyorsun.

## Kurulum

Claude'a şunu yapıştır:

```
https://github.com/Jakeschincariol/instagram-agent-skill

Install this skill, then confirm /ig-reel works.
```

Ya da Claude Code'da kendin kur:

```bash
git clone https://github.com/Jakeschincariol/instagram-agent-skill.git
cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/
```

Sonra 10 dakikanı `templates/voice.md` dosyasına ayır: kendi konuşma tarzını yaz ya da Claude'a 3 videonu verip "bunlardan voice.md yaz" de. Bütün skill'ler bu dosyayı okuyor.

## En çok işine yarayacak üçü

- **/ig-viral**: Senin alanında tutan videoları buluyor. Takipçi sayısına göre değil, videonun o hesabın normal izlenmesinin kaç katı izlendiğine göre sıralıyor. 3 katın üstü sinyal sayılıyor. Senin tarayıcında, senin hızında okuyor; şifreni istemiyor.
- **/ig-reel**: Fikrini 26 hook kalıbıyla yazıyor, hook'u sen çekmeden önce puanlıyor, sonra script ve zamanlı akış çıkarıyor.
- **/ig-caption**: Açıklamanı yazıyor ve akışta "... devamı"ndan önce görünen ilk ~125 karakteri sana gösteriyor.

Diğerleri: /ig-carousel, /ig-story, /ig-profile (profilini 100 üzerinden puanlıyor), /ig-plan, /ig-human, /ig-comment, /ig-reply, /ig-dm, /ig-repurpose, /ig-audit.

## Dürüst not

- Hiçbir şeyi senin yerine paylaşmıyor. Yazıyorlar, sen paylaşıyorsun.
- Yazarın kendi testine göre hook puanlayıcı kötü hook'ları iyi yakalıyor ama iki iyi hook'tan hangisinin tutacağını tahmin edemiyor. Zayıf hook'ları çekmeden ele, gerisini kendi istatistiklerin söylesin.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
