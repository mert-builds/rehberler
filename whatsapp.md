# Gece yarısı WhatsApp'tan randevu alan yapay zeka asistanı: Kapso + Claude Code

Müşteri gece 3'te sesli mesaj atıyor, kimse cevap vermiyor, müşteri gidiyor. Bu rehberde, mesaja cevap veren ve randevuyu kendisi oluşturan bir WhatsApp asistanını kod yazmadan kuruyorsun. Altyapı [Kapso](https://kapso.com/), kurulumu Claude Code yapıyor.

## Ne lazım?

- Bir [Kapso](https://kapso.com/) hesabı (ücretsiz plan yetiyor)
- [Claude Code](https://claude.com/claude-code)
- Node.js (`npx` komutu için)
- Asistanın çalışacağı bir WhatsApp numarası (deneme için Kapso'nun test numarası da olur)

## 1. Kapso'da ücretsiz hesap aç

[kapso.com](https://kapso.com/) üzerinden kaydol. Ücretsiz planda neler var ([fiyatlar sayfası](https://kapso.com/pricing)):

- Ayda 2.000 mesaj (gelen + giden)
- 1 bağlı WhatsApp numarası
- Sınırsız yapay zeka ajanı ve iş akışı
- 2 $ hoş geldin kredisi

Meta'nın kendi mesaj ücretleri ayrı. Müşterinin başlattığı konuşmalara verdiğin cevaplarda (servis mesajları) her numaranın ayda 1.000 ücretsiz mesajı var. Ayrıntılar [Kapso'nun fiyat SSS'sinde](https://docs.kapso.ai/docs/whatsapp/pricing-faq).

## 2. WhatsApp numaranı bağla

Önce denemek istersen test numarasıyla başla: **WhatsApp → Sandbox → Add Test Number**, kendi numaranı yaz, sonra WhatsApp'tan gelen 6 haneli kodu gönder (15 dakika geçerli).

Gerçek numara için: **Connected numbers → Connect new number**. Burada üç yol var. Instant setup ile Kapso'nun hazır, doğrulanmış numarasını alırsın. WhatsApp Business App seçeneği, işletme uygulamanı kullanmaya devam ederken numaranı bağlar. Bring your own SIM ise kendi hattın için.

Bağlantı Meta üzerinden yapılıyor. Bir Facebook hesabı, Meta Business Portfolio ve işletme bilgileri (ünvan, adres, telefon, web sitesi) lazım. Adımlar [burada](https://docs.kapso.ai/docs/how-to/whatsapp/connect-whatsapp).

## 3. Claude Code'a WhatsApp araçlarını kur

Terminalde tek komut:

```bash
npx skills add gokapso/agent-skills
```

Bu komut dört skill kuruyor: `integrate-whatsapp`, `automate-whatsapp` (iş akışları, ajanlar, fonksiyonlar), `observe-whatsapp` ve `integrate-whatsapp-calling`.

Claude'un Kapso hesabına erişmesi için Kapso panelinde **Integrations → API keys** kısmından bir API anahtarı oluştur, sonra:

```bash
export KAPSO_API_BASE_URL="https://api.kapso.ai"
export KAPSO_API_KEY="buraya-anahtarin"
```

İstersen Kapso'nun MCP sunucusunu da ekleyebilirsin:

```bash
claude mcp add --transport http kapso https://api.kapso.ai/mcp
```

Sonra Claude Code içinde `/mcp` yaz, tarayıcıdan giriş yap ve projeni seç.

## 4. Rehberi Claude'a yapıştır, "bunu kur" de

Claude Code'u aç, bu sayfanın tamamını yapıştır ve altına şunu yaz:

```
Bu rehberdeki WhatsApp asistanını benim için kur. İşletmem: [kuaför / berber / klinik ...].
Çalışma saatlerim: [ör. Pzt-Cmt 10:00-19:00]. Randevular [Google Calendar / başka bir takvim] üzerine düşsün.
```

Claude'un kuracağı akış:

1. Kapso'da gelen mesajı yakalayan bir iş akışı (Inbound Message Trigger) ve bir yapay zeka ajanı
2. Sesli mesajlar için Kapso'nun döktüğü metin: gelen ses kaydının yazıya dökülmüş hali mesajla birlikte geliyor (`message.kapso.transcript`)
3. Takvime bağlanan bir araç (webhook, Kapso fonksiyonu ya da MCP), ajan uygun saatleri buradan okuyup randevuyu buraya yazıyor
4. Müşteriye boş saatleri buton olarak gösterip seçilen saati onaylayan cevap

Kapso'nun kendi örnekleri arasında [Google Calendar'a bağlı yapay zeka ajanı](https://docs.kapso.ai/docs/workflows/examples) videosu da var, takvim kısmında takılırsan oraya bak.

## 5. Dene

Başka bir telefondan numarana sesli mesaj at: "Yarın saç kesimi için yer var mı?". Asistan mesajı dinlemeli, boş saatleri göstermeli ve seçtiğin saatle randevuyu oluşturmalı. Takvimde randevuyu gördüğünde kurulum tamam.

## Para kısmı

Bu sistemi kuaförlere, berberlere, kliniklere, güzellik salonlarına, yani randevuyla çalışan her işletmeye kurabilirsin. Kurulum ücretini bir kere alırsın, bakım ve destek ücretini her ay. Fiyatı işletmenin kaçırdığı müşteriye göre konuş.

## Dürüst notlar

- Ücretsiz plan ayda 2.000 mesajla sınırlı. Mesajı çok olan bir işletmede Pro plan (ayda 25 $) gerekebilir.
- Gerçek numara bağlamak Meta doğrulaması istiyor. İşletme bilgileri hazır değilse bu adım uzayabilir.
- Hazır bir "randevu asistanı" şablonu yok. Takvim bağlantısını Claude senin takvimine göre kuruyor, ilk denemede ayar gerekebilir.
- Müşteri verisi işlediğin için kişisel verilerin korunmasıyla ilgili kurallara (Türkiye'de KVKK) uyman gerekiyor.

## Linkler

- Kapso: [kapso.com](https://kapso.com/)
- Dokümantasyon: [docs.kapso.ai](https://docs.kapso.ai)
- Claude skill'leri: [github.com/gokapso/agent-skills](https://github.com/gokapso/agent-skills)
- Claude ile kurulum: [Build with AI](https://docs.kapso.ai/docs/build-with-ai)

---
Bunun gibi gurme bilgiler için takip et 👉 [@mert.builds](https://www.instagram.com/mert.builds/)
