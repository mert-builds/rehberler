# Siten kıpırdasın, tek komutla: ANİMASYON rehberi

Claude'a animasyon yaptırınca çoğu zaman ortalama bir sonuç alıyorsun: yanlış eğri, yanlış süre, takılan geçişler. Bu rehberde Claude'a animasyonu doğru öğreten 5 ücretsiz skill var. Her birinin ne yaptığı, lisansı, neye ihtiyaç duyduğu, kurulum komutu ve ilk denemen için bir ya da iki prompt yazıyor.

`animate` ve `apple-design` aynı repo'dan geliyor: tek kurulumda ikisi de geliyor.

> Yıldız sayıları ve lisanslar [GitHub](https://github.com) üzerinden 7 Aralık 2026'da okundu. Sayılar her gün değişir.

---

## En kolay yol: rehberi Claude'a okut

1. Terminali aç ve `claude` yazıp Claude Code'u başlat.
2. Aşağıdaki mesajı olduğu gibi yapıştır, Enter'a bas:

```text
Şu rehberi oku ve içindeki "Claude için kurulum talimatı" bölümünü
adım adım benim bilgisayarımda uygula:
https://raw.githubusercontent.com/mert-builds/rehberler/main/animasyon.md

Önce bana 5 skill'in listesini göster ve hangilerini kurmak
istediğimi sor. Her kurulumdan önce izin iste.
```

3. Claude listeyi gösterir; istediklerini seç.
4. Kurulum bitince Claude Code'u kapatıp yeniden aç.

---

## 5 skill

| # | Skill | Ne yapıyor | Lisans | Yıldız | Gerekenler |
|---|---|---|---|---|---|
| 1 | **animate** | Animasyonu sıfırdan, doğru sırayla kurar: eğri, süre, çıkış. Kodu da yazar | MIT | 63.274 | Claude Code, `npx` |
| 2 | **apple-design** | Apple tarzı akışkan, fiziksel hareket: yaylar, kaydırma jestleri, azaltılmış hareket desteği | MIT | 63.274 | Claude Code, `npx` |
| 3 | **remotion** | React kodundan video: Remotion'ın kuralları | Repo'da lisans dosyası yok (aşağıya bak) | 8.889 | Node.js, bir Remotion projesi |
| 4 | **reanimate** | Beğendiğin animasyonu URL, video ya da gif'ten kare kare kopyalar ve karşılaştırır | MIT | 3.468 | Bun 1.1+, Mac ya da Linux |
| 5 | **particle-system** | Konfeti, kar, duman, kıvılcım: WebGL ile ekran kartında parçacık efekti | MIT | 80 | Claude Code, `npx` |

Bağlantılar:

1. animate: [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills)
2. apple-design: [github.com/emilkowalski/skills](https://github.com/emilkowalski/skills) (animate ile aynı repo)
3. remotion: [github.com/remotion-dev/skills](https://github.com/remotion-dev/skills)
4. reanimate: [github.com/NiazMorshed2007/reanimate](https://github.com/NiazMorshed2007/reanimate)
5. particle-system: [github.com/iart-ai/webgl-animation-skills](https://github.com/iart-ai/webgl-animation-skills)

### Kısa notlar

- **animate ve apple-design:** Emil Kowalski'nin repo'sunda başka skill'ler de var. `npx skills@latest add emilkowalski/skills` hepsini kuruyor. Claude Code eklentisi olarak kurarsan skill'ler `/emil:` önekiyle çağrılıyor (örnek: `/emil:animate`); Claude isteğine uyunca kendiliğinden de devreye alıyor.
- **remotion:** GitHub repo'sunda lisans dosyası görünmüyor. Remotion'ın lisans sayfası şunu yazıyor: "Remotion is free to use for individuals and companies up to three people" yani bireyler ve 3 kişiye kadar şirketler için ücretsiz ([remotion.dev/license](https://www.remotion.dev/license)). Daha büyük şirketler için ücretli bir şirket lisansı var. Ayrıntı için o sayfaya bak.
- **reanimate:** İlk çalıştırmada sabit bir ffmpeg ve Playwright'ın Chromium'u iniyor, toplam yaklaşık 250 MB. API anahtarı gerekmiyor. README Windows'un denenmediğini yazıyor.
- **particle-system:** `webgl-animation-skills` paketinin içinden geliyor. README'ye göre aynı pakette shader-glsl ve threejs-animation skill'leri de var.

---

## Skill'ler ve ilk promptlar

### 1. animate

Skill kurulunca Claude Code'a şunu diyorsun:

```text
Bu projedeki "Satın al" butonuna basma animasyonu ekle. Önce bu
animasyonun gerçekten gerekli olup olmadığına karar ver, sonra eğriyi,
süreyi ve çıkış davranışını seç. Seçtiklerinin nedenini bir satırla yaz.
```

```text
Açılır menü şu an aniden beliriyor. Animate skill'ini kullanarak
yumuşak bir giriş ve çıkış yaz. Animasyon yarıda kesilirse (menü hızlıca
açılıp kapanırsa) takılmasın.
```

### 2. apple-design

```text
Alttan açılan bir panel (bottom sheet) yap. Parmakla aşağı çekince
kapansın, bırakırken hızı korusun, yay animasyonuyla dursun. apple-design
skill'ini kullan.
```

```text
Sitedeki kart geçişlerini Apple tarzı akışkan hale getir. Kullanıcı
"azaltılmış hareket" ayarını açtıysa animasyonları sadeleştir.
```

### 3. remotion

Önce bir Remotion projesi aç (`npx create-video@latest`), sonra proje klasöründe skill'i ekle:

```text
Remotion skill'ini kullanarak 6 saniyelik dikey (1080x1920) bir
intro yaz: logom ortada yaylanarak belirsin, altında başlık satırı
kayarak gelsin. Önce tek kare render alıp bak, sonra düzelt.
```

### 4. reanimate

```text
/reanimate https://example.com adresindeki hero bölümünün giriş
animasyonunu components/Hero.tsx dosyama kopyala.
```

```text
/reanimate ~/Downloads/loader.gif içindeki yükleniyor animasyonunu
birebir yakala, kendi logomla değiştir.
```

(İki örnek de reanimate README'sindeki kullanım biçimine uyuyor: ne istediğini, nerede olduğunu ve nereye koyacağını söylüyorsun.)

### 5. particle-system

```text
Landing sayfamın arka planına, fareyi takip eden bağlantılı noktalardan
oluşan bir takımyıldızı ağı yap. 2000 parçacıkta bile akıcı kalsın.
```

```text
Siparişi tamamlayınca ekranda konfeti patlasın: 3 saniye sürsün, sonra
kendiliğinden temizlensin.
```

---

## Gerekenler

| Ne | Neden | Not |
|---|---|---|
| Claude Code | Skill'leri kullanan | [claude.com/claude-code](https://claude.com/claude-code) |
| Node.js | `npx` ve Remotion için | [nodejs.org](https://nodejs.org) (Mac: `brew install node`) |
| Bun 1.1+ | Sadece reanimate için | [bun.sh](https://bun.sh). Mac ya da Linux |

---

## Claude için kurulum talimatı

> Claude: bu bölümü sırayla uygula. Kullanıcının bilgisayarına bir şey kurmadan önce izin iste. Hangi skill'leri kuracağını kullanıcıya sor; hepsini kendi başına kurma.

### Adım 1. Programları kontrol et

```bash
node --version; bun --version
```

Eksik olanı söyle, izin alıp kur. `bun` sadece reanimate için gerekiyor.

### Adım 2. Listeyi göster, seçim al

Yukarıdaki 5 skill'i göster (ad + tek satır açıklama + gerekenler). animate ve apple-design'ın aynı komutla geldiğini söyle. Seçimi al.

### Adım 3. Seçilenleri kur

```bash
# 1 ve 2. animate + apple-design (aynı repo, ikisi birden gelir)
npx skills@latest add emilkowalski/skills

# 3. remotion (bir Remotion projesinin içinde)
npx remotion skills add
# Remotion projesi yoksa:
npx skills add remotion-dev/skills

# 4. reanimate (Bun 1.1+, Mac ya da Linux)
npx skills add NiazMorshed2007/reanimate -g

# 5. particle-system
npx skills add iart-ai/webgl-animation-skills
```

Notlar:

- Alternatif olarak Emil Kowalski'nin skill'leri Claude Code eklentisi olarak da kurulabiliyor: `/plugin marketplace add emilkowalski/skills` ardından `/plugin install emil@emilkowalski`.
- Remotion skill'leri GitHub CLI ile de kurulabiliyor: `gh skill install remotion-dev/skills`.
- `reanimate` kurulumu `-a claude-code` eklenirse hangi ajanlar için kurulacağı sorusunu atlar.
- Bir döngü içinde `npx` çalıştırıyorsan her komuta `</dev/null` ekle.

### Adım 4. Bitir

Kullanıcıya Claude Code'u kapatıp yeniden açmasını söyle. Her skill için yukarıdaki "ilk promptlar" bölümünden bir örnek öner.

---

## İpuçları

- **Önce birini dene:** `animate` ile başla. Tek bir bileşende farkı gör, sonra diğerlerini ekle.
- **Hareketi kısıtla:** her şeyi animasyonlamak sitenin yavaş hissettirmesine yol açar. `animate` skill'i "animasyon gerekli mi?" diye sormak için de var.
- **Lisansa dikkat:** Remotion büyük şirketler için ücretli. İş yerinde kullanacaksan lisans sayfasını oku.

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
