# 1. Uygulama Fikri ve Amacı

## Uygulama ne işe yarayacak?

TnfsMobil, evdeki saksı bitkilerinin sulama zamanını takip eden bir mobil uygulamadır. Kullanıcı bitkisini bir kez ekler; uygulama bir sonraki sulama tarihini hesaplar, zamanı geldiğinde bildirim gönderir ve sulama yapıldığında yeni tarihi kendiliğinden belirler.

## Hangi problemi çözüyor?

Evde bitki besleyen birçok kişi sulama gününü unutuyor ya da emin olamadığı için bitkiyi gereğinden sık suluyor. Sonuç çoğu zaman aynı: bitki ya kuruyor ya da kökleri çürüyor.

Problemin kaynağı bilgi eksikliğinden çok **takip eksikliği**dir. Her bitkinin sulama aralığı farklıdır (bir sukulent iki üç haftada bir su isterken bir barış çiçeği haftada bir ister) ve birkaç bitkinin farklı takvimlerini akılda tutmak zordur. TnfsMobil bu takibi kullanıcının yerine yapar.

## Mevcut çözümlerden farkı

| Yaklaşım | Eksikliği | TnfsMobil'in yaklaşımı |
|---|---|---|
| Telefonun genel alarm/hatırlatıcı uygulaması | Her bitki için ayrı ayrı tekrar eden alarm kurmak gerekir; sulama yapıldığında takvim kaymaz. | Sulama işaretlendiğinde sonraki tarih otomatik hesaplanır. |
| Kapsamlı bitki bakım uygulamaları | Hesap açma, internet bağlantısı ve çok sayıda özellik ister; ilk kullanım karmaşıktır. | Hesapsız ve internetsiz çalışır, tek odak noktası sulamadır. |
| Akılda tutmak / kâğıda not almak | Unutulur, gecikme fark edilmez. | Gecikme bitki kartında açıkça gösterilir ve ertesi gün tekrar hatırlatılır. |

## Hedef Kullanıcı Kitlesi

**Birincil kullanıcı:** Evinde birkaç (genellikle 2–10 arası) saksı bitkisi olan, yoğun tempoda yaşayan ve bitki bakımı konusunda uzman olmayan kişiler.

**Kullanım koşulları:**

| Koşul | Tasarıma etkisi |
|---|---|
| Yoğun gün içinde, kısa anlarda kullanım | Asıl işlem ("Suladım") bildirimden tek dokunuşla yapılabilmeli; uygulamayı açmak zorunlu olmamalı. |
| Bitkinin başında, çoğu zaman tek elle | Önemli butonlar başparmağın rahat ulaştığı alt bölgede ve büyük dokunma alanlarıyla yer almalı. |
| Bitki bakımı konusunda bilgi azlığı | Kullanıcı sulama aralığını bilmek zorunda kalmamalı; hazır listeden seçilen türle aralık kendiliğinden gelmeli. |
| İlk kurulumdan sonra seyrek uygulama açılışı | Ana ekran ilk bakışta "hangi bitki ne zaman sulanacak" sorusunu cevaplamalı. |

**Örnek kullanıcı (persona):**
> Zeynep, 22 yaşında bir üniversite öğrencisi. Yurttan eve çıktığında odasına üç bitki aldı. Sınav dönemlerinde bitkileri unutuyor, aklına geldiğinde de "en son ne zaman sulamıştım?" diye düşünüyor. Bir bitkisini fazla sulamaktan kaybetti. Ondan bir şey öğrenmesini isteyen değil, ona sadece zamanı geldiğinde haber veren bir uygulama istiyor.
