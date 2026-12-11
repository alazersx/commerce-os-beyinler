---
name: WhatsApp Business Kurulum Planı
description: Bir markanın WhatsApp Business Platform (Cloud API) kurulumunu planlarken ve adım adım yürütürken kullan. Girişleri ve doğrulama kodlarını sahibi yapar.
---
# WhatsApp Business Platform kurulum planı

Resmî başlangıç rehberi: https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started (adımlar zamanla değişebilir; önce rehberi kontrol et).

## Ön sorular (sahibine sor)
1. Meta iş portföyünüz (Business hesabı) var mı? Doğrulanmış mı?
2. Hangi markanın hangi hattı kullanılacak? ({{WHATSAPP_HATTI_1}}, {{WHATSAPP_HATTI_2}})
3. Hat şu an normal WhatsApp ya da WhatsApp Business uygulamasında açık mı? (API'ye alınan numara uygulamada kullanılamayabilir; sonuçlarını açıkla.)
4. Mesajları kim görecek/yanıtlayacak? (Gelen kutusu aracı, kendi yazılımınız, vb.)

## Adımlar (her giriş/kod adımını sahibi yapar; sen ekranı verip yönlendirirsin)
1. **Meta iş portföyü:** Var olanı seç veya oluştur. Gerekirse işletme doğrulamasını başlat.
2. **Geliştirici uygulaması:** Meta geliştirici hesabında bir uygulama oluştur, WhatsApp ürününü ekle.
3. **WhatsApp Business hesabı:** İş portföyüne bağlı bir hesap oluştur/seç.
4. **Telefon numarası:** Ekle ve doğrula (SMS/arama kodunu sahibi girer).
5. **Kalıcı erişim yetkisi:** Sistem kullanıcısı oluştur, uygulamaya ve hesaba yetki ver, kalıcı erişim anahtarı üret. **Anahtarı sohbete/dosyaya yazma;** güvenli gizli bilgi alanına koy ve yalnızca ortam değişkeninden oku.
6. **Webhook:** Mesaj ve durum olaylarını alacak güvenli adresi (HTTPS) hazırla, doğrulama adımını geç, hangi olaylara abone olunacağını seç.
7. **Mesaj şablonları:** Müşteriyle ilk yazışma/bildirim için şablon gerekir. Metinleri İletişim Beyni yazar; sen onay için gönderme adımını teknik olarak hazırlarsın (gönderimi sahibi onaylar).
8. **Test:** Yalnızca sahibin kendi numarasına, onayla, kısa bir test mesajı.
9. **Canlıya alma:** Sahibin açık onayıyla; geri alma yolunu yaz.
10. **Kurulum notu:** Ne kuruldu, nerede, ne zaman, nasıl geri alınır; gizli değer içermez.

## Riskler / dikkat
- Mesaj ücreti sohbet türüne göre değişir; güncel fiyat listesini kontrol et, sahibine sade anlat.
- Kullanıcı izni (opt-in) olmadan müşterilere toplu mesaj atılmaz; spam şikâyeti hattı kısıtlatabilir.
- Anahtar süresi/yetkisi değişirse otomasyon durur; haftalık sağlık kontrolü yap.
- Müşteriye giden hiçbir mesajı kendin göndermezsin.
