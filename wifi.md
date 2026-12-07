# Modem ayarlarını Claude'a kontrol ettir: Claude Code + Chrome

İnternet yavaşladığında sorun her zaman hattında olmayabilir. Bazen sebep modemin Wi-Fi ayarlarıdır: cihazların yavaş banda takılması ya da komşularla aynı kanalı paylaşman gibi. Claude Code, Chrome eklentisiyle modeminin yönetim sayfasını açıp okuyabiliyor ve senin onayınla bu ayarları değiştirebiliyor.

- Resmî doküman: [Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome)
- Eklenti: [Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)
- Yardım sayfası: [Getting started with Claude in Chrome](https://support.claude.com/en/articles/12012173-getting-started-with-claude-in-chrome)

## Ne lazım?

- [Claude Code](https://claude.com/claude-code) ve ücretli bir Claude planı (Pro, Max, Team veya Enterprise). API anahtarıyla çalışmıyor, Claude Code içinde `/login` ile giriş yapman gerekiyor.
- Chrome ya da Edge tarayıcısı ve Claude in Chrome eklentisi.
- Modeminin yönetim sayfası (genelde `192.168.1.1` veya `192.168.0.1`) ve oraya giriş bilgilerin.

## 1. Kurulum (bir kerelik)

1. Claude in Chrome eklentisini Chrome'a ekle ve Claude hesabınla giriş yap.
2. Terminalde Claude Code'u Chrome bağlantısıyla başlat:

```
claude --chrome
```

## 2. Claude'a yazacağın mesaj

Önce şu mesajı olduğu gibi yapıştır:

```
Chrome'da modemimin yönetim sayfasını aç (192.168.1.1). Giriş ekranı gelirse dur, şifreyi ben gireceğim.
1. Önce bir hız testi sayfası açıp sonucu not et.
2. Kablosuz ayarlarını oku: hangi bantlar açık (2.4 GHz / 5 GHz), kanal ne, hangi cihazlar bağlı.
3. Ne değiştirmeyi önerdiğini tek tek yaz ve HER değişiklikten önce bana sor. Ben "evet" demeden hiçbir ayarı kaydetme.
4. Değişikliklerden sonra hız testini tekrar yap, önceki sonuçla yan yana göster.
5. Bağlı cihaz listesinde tanımadığım cihaz varsa bana göster, engellemeden önce sor.
```

Modem şifresini Claude'a yazma. Giriş ekranına geldiğinde Claude bekliyor, şifreyi kendin giriyorsun.

## Ne yapabilir, ne yapamaz?

- Yavaş banda (2.4 GHz) takılmış cihazları bulup, modemin izin veriyorsa hızlı banda (5 GHz) geçirebilir.
- Kalabalık bir kanaldaysan modemin izin veriyorsa daha sakin bir kanala geçebilir.
- Bağlı cihazları listeler, tanımadıklarını engelleyebilir (modemde bu özellik varsa).
- Hattının kendisi yavaşsa ya da modemin eskiyse bunu düzeltemez. Bu yöntem sadece Wi-Fi ayarlarıyla ilgili sorunları bulur.
- Her modemin menüsü farklı. Bazı internet sağlayıcılarının modemlerinde kanal ve bant ayarları kilitlidir.

## Bilmen gerekenler

- Bu gerçek bir cihazda gerçek bir değişiklik. Yanlış kanal, bant ya da engelleme bütün evin internetini düşürebilir. Başlamadan önce mevcut ayarların ekran görüntüsünü al, bir seferde tek şey değiştir.
- Yanlışlıkla kendi cihazını engellersen modemin sıfırlama düğmesiyle fabrika ayarlarına dönebilirsin ama tüm ayarların silinir.
- Chrome bağlantısı tarayıcındaki açık oturumları kullanır. Claude'un modem sayfasına dokunmasını istemediğin zamanlarda modemde oturumu açık bırakma.
- Claude her site için önce izin istiyor ("Claude in Chrome wants to..."). Ayar bazında onay istemesi için mesajında bunu açıkça yaz (yukarıdaki mesajda var).

Bunun gibi gurme bilgiler için takip et: [@mert.builds](https://www.instagram.com/mert.builds/)
