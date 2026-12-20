# 4. Proje Kapsamı ve MVP

## MVP (Minimum Viable Product) nedir?

MVP, uygulamanın temel fikrini gerçek kullanıcılarla sınamaya yetecek en sade, çalışan sürümüdür. TnfsMobil'in sınamak istediği temel fikir şudur:

> **"Kullanıcıya sulama zamanını hatırlatmak ve sulamayı tek dokunuşla kaydettirmek, bitkilerin düzenli sulanmasını sağlar mı?"**

Bu soruyu cevaplamak için yalnızca dört özellik yeterlidir. Diğer her şey sonraki sürümlere bırakılmıştır.

## MVP Sürümü

| # | Özellik | Neden MVP'de? |
|---|---|---|
| 1 | **Bitki ekleme:** ad, hazır listeden tür seçimi (veya "Diğer"), sulama aralığı, profil fotoğrafı | Takip edilecek bir bitki olmadan uygulama işe yaramaz. Hazır liste, deneyimsiz kullanıcının aralık bilmeme sorununu çözer. |
| 2 | **Bitkilerim ekranı:** her bitki için sonraki sulama tarihi ve gecikme uyarısı | "Ne zaman sulayacağım?" sorusunun cevabı uygulamanın ana değeridir. |
| 3 | **Sulama hatırlatma bildirimi** | Problemin kaynağı unutmaktır; hatırlatma olmadan takip yine kullanıcıya kalır. |
| 4 | **"Suladım" işaretleme** ve son sulama tarihinin kaydı (bildirimden ve uygulamadan) | Takvimin kendiliğinden ilerlemesi uygulamayı basit bir alarmdan ayıran özelliktir. |

Bu dört özelliği destekleyen zorunlu yardımcı işlevler de MVP kapsamındadır: bitki düzenleme/silme, bitki detay ekranı, verilerin cihazda kalıcı saklanması.

## Sonraki Sürümlere Bırakılanlar

| Özellik | Bırakılma gerekçesi |
|---|---|
| Gübreleme, saksı değiştirme ve güneşe çıkarma hatırlatmaları | Temel fikir sulama üzerinden sınanabilir; diğer bakım türleri aynı altyapıyla sonradan eklenebilir. |
| Büyüme fotoğrafı zaman çizelgesi | Faydalı ama takip probleminin çözümüne doğrudan katkı sağlamaz; depolama yükünü artırır. |
| Fotoğraftan bitki ve hastalık tanıma (yapay zekâ) | Geliştirme maliyeti yüksektir ve çoğu zaman internet gerektirir. |
| Hesap açma, bulut yedekleme, cihazlar arası eşitleme | Sunucu altyapısı gerektirir; hesapsız ve çevrimdışı çalışma ilkesiyle çelişir. |
| Hava durumuna göre sulama önerisi | İnternet ve konum gerektirir; ev içi bitkiler için etkisi sınırlıdır. |
| Bildirim saatini seçme (ayarlar ekranı) | MVP'de sabit saat (09:00) yeterlidir; kullanıcı geri bildirimine göre eklenecektir. |

## Kapsam Özeti

| | MVP | Sonraki sürümler |
|---|---|---|
| Ekran sayısı | 4 (Bitkilerim, Bitki Ekle/Düzenle, Tür Seçimi, Bitki Detayı) + sistem bildirimi | Ayarlar, büyüme zaman çizelgesi |
| Cihaz özellikleri | Bildirim, kamera/galeri, yerel depolama | Konum (hava durumu), internet |
| Veri | Yerel JSON + cihaz içi depolama | Bulut yedekleme |
| Hesap | Yok | İsteğe bağlı hesap |
