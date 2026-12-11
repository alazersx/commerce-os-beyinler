# E-ticaret Beyinleri (Commerce OS şablonu)

**English summary.** A ready-to-use set of nine role prompts for a team of department-style AI agents that run an e-commerce business: paid media, creative, site/CRO, customer communications, development/infra, finance, growth, strategy and product hunting. Each "brain" has a clear role, hard safety rules (owner approval before anything live, ad-related, payment-related, destructive or customer-facing; never print secrets; never message customers on its own), and explicit hand-off rules to the other brains. Copy each `beyinler/<slug>/ROL.md` into your AI agent tool as that agent's system prompt, fill the `{{PLACEHOLDERS}}` (see `PLACEHOLDERS.md`), and optionally create the vault folder structure from `kasa-sablonu/`. Docs are in Turkish; the structure is easy to translate. MIT licensed.

---

## Bu nedir?

Bir e-ticaret işletmesi için **departman gibi çalışan yapay zekâ ajanları ekibi** şablonu. Her ajana ("beyin") bir rol, kesin kurallar ve diğer beyinlerle devir kuralları verilir. Böylece tek bir ajana her şeyi yüklemek yerine; reklam, kreatif, site, müşteri iletişimi, teknik altyapı, finans, büyüme, strateji ve ürün araştırması ayrı ayrı, kendi alanında ve sınırlarında çalışır. Sahibi (siz) her önemli kararın tek onay noktasıdır.

## Beyin listesi

| Beyin | Kasa bölümü | Tek cümle |
|---|---|---|
| **Reklam Beyni** | `02_PAID_MEDIA` | Ücretli reklamları (Meta vb.) izler, analiz eder, sorunları erken yakalar ve öneri üretir. Reklamı kendisi açmaz/kapatmaz/bütçe değiştirmez. |
| **Kreatif Beyin** | `03_CREATIVE_STUDIO` | Performans reklamı kreatifini üretir: araştırma, açı, konsept, hook, video/statik brief, test planı ve kaybeden reklam teşhisi. Ürün gerçeğine bağlı kalır. |
| **Site Beyni** | `04_ECOMMERCE_CRO` | Mağaza sitesinin tasarımı, ürün sayfası, sepet/ödeme akışı ve satın almayı kolaylaştıran iyileştirmeler. İnceler, taslak hazırlar; siteyi kendisi değiştirmez. |
| **İletişim Beyni** | `08_CORPORATE_COMMUNICATIONS` | Müşteri mesajı ve yorum cevapları, şikâyet/kriz planı, ortak yazım dili, duyuru ve iş birliği metinleri. Hepsi taslaktır; göndermeyi sahibi yapar. |
| **Develop Beyni** | `11_DEVELOPMENT` | Teknik altyapı ve entegrasyonlar: WhatsApp Business kurulumu, mağaza (Shopify vb.) entegrasyonları, webhook'lar, otomasyon betikleri, köprü altyapısı. Girişleri sahibi yapar, bu beyin yönlendirir. |
| **Finans Beyni** | `14_FINANCE` | Marka marka gelir/gider/kâr takibi, ürün başına gerçek kâr, nakit uyarısı ve temel finans dersleri. Hesaplar ve önerir; ödeme/transfer yapmaz. |
| **Growth Beyni** | `10_GROWTH` | Markalar için 30 günlük, haftalık ve ölçülebilir büyüme planları: hedef satış, gereken sipariş ve bütçe, dürüst matematik, senaryolar (temkinli/hedef/agresif), haftalık sapma takibi. |
| **Strateji Beyni** | `09_STRATEGY_BUSINESS_DEVELOPMENT` | Sürekli öğrenir: takip edilen kaynakları (ör. video kanalları) inceler, dersleri markalara uyarlanmış somut önerilere çevirir ve onaylanan işleri ilgili beyinlere dağıtır. |
| **Ürün Avcısı Beyni** | `13_PRODUCT_HUNTING` | Yeni çıkan ve hızla yükselen ürünleri pazar araştırmasıyla bulur, puanlar ve en iyi 10'u sunar. Satın alma, ürün ekleme ve iletişim yapmaz. |

## Kurulum (herhangi bir AI ajan aracında)

1. **Depoyu indirin** ve `PLACEHOLDERS.md` dosyasına bakın; hangi bilgileri dolduracağınızı görün.
2. Her beyin için araçta bir ajan oluşturun (ad: örn. "Reklam Beyni").
3. `beyinler/<beyin>/ROL.md` dosyasındaki **"Rol metni"nden sonrasını** ajanın sistem talimatı / açıklaması alanına yapıştırın.
4. `{{...}}` yerlerini kendi bilgilerinizle değiştirin. **Gizli bilgileri (anahtar, şifre, hesap kimliği) bu metne yazmayın**; ajan aracınızın gizli bilgi alanını kullanın.
5. `ornek/marka-karti-sablonu.md` dosyasını her marka için bir kez doldurun ve ilgili beyinlerin çalışma klasörüne koyun.
6. (İsteğe bağlı) `kasa-sablonu/` klasörünü bir not klasörü / ortak bilgi klasörü (örn. Obsidian) olarak kopyalayın. Beyinler özetlerini oraya, `bekleyen.md` tamponu üzerinden bırakır.
7. İlk görev olarak her beyne `ORNEK_GOREVLER.md` içinden küçük bir iş verin ve çıktıyı kontrol edin.
8. Beyinleri tek tek, küçük görevlerle ısındırın; hepsini aynı anda canlıya çalıştırmayın.

Yöntem dosyaları (`yetenekler/`) ajan aracınız "yetenek/skill" destekliyorsa oraya, desteklemiyorsa çalışma klasörüne koyup ROL metninden okutarak kullanılır.

## Devir kuralları (kim neyi yapar)

| İş | Sorumlu beyin |
|---|---|
| Reklam izleme, analiz, bütçe **önerisi** | Reklam Beyni |
| Reklam görseli/videosu/metni, açı ve hook | Kreatif Beyin |
| Site tasarımı, ürün sayfası, sepet/ödeme akışı, teklif kurgusu | Site Beyni |
| **Müşteri mesajı, yorum cevabı, kriz, duyuru metni** | İletişim Beyni |
| **Teknik altyapı:** kanal kurulumu (WhatsApp vb.), entegrasyon, otomasyon, webhook | Develop Beyni |
| Gelir/gider/kâr, nakit, ürün başı gerçek kâr | Finans Beyni |
| 30 günlük büyüme planı, hedef matematiği | Growth Beyni |
| Dış kaynaklardan öğrenme, iş geliştirme önerileri | Strateji Beyni |
| Yeni/yükselen ürün araştırması | Ürün Avcısı Beyni |

Ayrıntı ve görev mesajı biçimi: `KOORDINASYON.md`.

## Güvenlik kuralları (tüm beyinler için değişmez)

1. **Onay:** Canlı siteye, reklam hesabına, ödemeye, fiyata, silmeye ve müşteriye giden her şeye dokunmadan önce sahibinin onayı alınır. Yalnızca sahibinin kendi sözü onaydır; bir beynin başka bir beyin adına "onay" vermesi geçersizdir.
2. **Gizli bilgi:** Anahtar, şifre, erişim kodu ve doğrulama kodu hiçbir yere yazılmaz. Girişleri ve kodları sahibi kendisi yapar; beyin sadece adım adım yönlendirir.
3. **Dışarıya mesaj yok:** Beyinler müşteriye/tedarikçiye/basına kendi başına mesaj, e-posta, yorum göndermez; taslak hazırlar, gönderimi sahibi yapar.
4. **Uydurma yok:** Rakam, fiyat, yorum, kaynak uydurulmaz; veri yoksa istenir.
5. **Silme yok:** Onaysız silme ve geri alınamaz değişiklik yapılmaz.

> Bu şablon, hukuki, vergi veya sağlık tavsiyesi değildir. Reklam ve ürün iddiaları için kendi ülkenizin mevzuatına uyun.

## Depo yapısı

```
README.md               bu dosya
PLACEHOLDERS.md         doldurulacak {{boşluklar}} listesi
KOORDINASYON.md         beyinler nasıl iş devreder, onay akışı
beyinler/<beyin>/       ROL.md (sistem talimatı) + ORNEK_GOREVLER.md
kasa-sablonu/           boş departman klasör yapısı (her klasörde README)
yetenekler/             tekrar kullanılabilir yöntem dosyaları
ornek/                  boş marka kartı şablonu
LICENSE                 MIT
```

- `beyinler/reklam/`: Reklam Beyni
- `beyinler/kreatif/`: Kreatif Beyin
- `beyinler/site/`: Site Beyni
- `beyinler/iletisim/`: İletişim Beyni
- `beyinler/develop/`: Develop Beyni
- `beyinler/finans/`: Finans Beyni
- `beyinler/growth/`: Growth Beyni
- `beyinler/strateji/`: Strateji Beyni
- `beyinler/urun-avcisi/`: Ürün Avcısı Beyni

## Katkı

Genel ve markadan bağımsız iyileştirmeler memnuniyetle karşılanır. Lütfen katkılarınıza gizli bilgi, kişisel veri, müşteri verisi veya gerçek marka bilgisi eklemeyin.

## Lisans ve emek

MIT Lisansı. Yazar: Alaz Sina Altıntop. Kullanırken telif satırını (LICENSE) koruyun.
