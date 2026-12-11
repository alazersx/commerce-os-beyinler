# Kasa şablonu (ortak bilgi klasörü)

"Kasa", beyinlerin ortak hafızasıdır: düz metin (Markdown) dosyalarından oluşan bir klasör. Bir not uygulamasında (örn. Obsidian) ya da basit bir klasör olarak tutabilirsiniz.

## Yapı

```
kasa-sablonu/
  00_GENEL/                          ortak şirket bilgisi
  02_PAID_MEDIA/                     Reklam Beyni
  03_CREATIVE_STUDIO/                Kreatif Beyin
  04_ECOMMERCE_CRO/                  Site Beyni
  08_CORPORATE_COMMUNICATIONS/       İletişim Beyni
  09_STRATEGY_BUSINESS_DEVELOPMENT/  Strateji Beyni
  10_GROWTH/                         Growth Beyni
  11_DEVELOPMENT/                    Develop Beyni
  13_PRODUCT_HUNTING/                Ürün Avcısı Beyni
  14_FINANCE/                        Finans Beyni
  99_ARCHIVE/                        eski çalışmalar
  ORTAK_TAMPON/                      bekleyen.md: kasaya aktarılmayı bekleyen özetler
```

Numaralardaki boşluklar (01, 05, 06, 07, 12) kendi ekleyeceğiniz başka departmanlar içindir; gerekmiyorsa boş bırakın.

## Her departman klasöründeki dosyalar

**Tasarım dosyaları** (sahibin yazdığı, beyinin değiştirmediği): `AGENT.md` (kim, rolü), `OBJECTIVE.md` (hedefler), `INPUTS.md` (neyi okur), `OUTPUTS.md` (neyi üretir), `TOOLS.md` (hangi araçlar), `PERMISSIONS.md` (yapabilir / yapamaz / onay ister).

**Çalışma (runtime) dosyaları** (beyinin güncellediği): `STATE.md` (şu anki durum), `INBOX.md` (gelen istekler), `OUTBOX.md` (giden çıktılar), `TASK_QUEUE.md` (sıradaki işler), `RUN_HISTORY.md` (sadece sona ekleme yapılan kayıt).

## Kurallar

- Beyinler yalnızca **çalışma dosyalarına** yazar; tasarım dosyalarını sahibi değiştirir.
- Yazmadan önce mevcut içerik okunur ve birleştirilir; hiçbir şey silinmez. `RUN_HISTORY.md` sadece sona eklenir.
- Gizli bilgi (anahtar, şifre, kod), müşteri kişisel verisi ve ödeme bilgisi kasaya hiç yazılmaz.
- Onay gerektiren iş yalnızca sahibin kararı gerekiyorsa açılır.
