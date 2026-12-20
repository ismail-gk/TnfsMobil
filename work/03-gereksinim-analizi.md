# 3. Gereksinim Analizi

## 3.1 Uygulamanın çalışması için hangi verilere ihtiyaç var?

Uygulama üç veri yapısıyla çalışır. Tamamı cihazda saklanır; sunucu veya internet bağlantısı gerekmez.

### a) Bitki türü (hazır liste – salt okunur)

Uygulamayla birlikte gelen yerel bir JSON dosyasından okunur. Örnek veri: [bitki-turleri.json](bitki-turleri.json)

| Alan | Tür | Açıklama |
|---|---|---|
| `id` | metin | Türün benzersiz kimliği (ör. `monstera`) |
| `ad` | metin | Türkçe yaygın adı (ör. "Deve Tabanı") |
| `latinAd` | metin | Bilimsel adı (ör. *Monstera deliciosa*) |
| `onerilenAralikGun` | sayı | Önerilen sulama aralığı, gün cinsinden |
| `ipucu` | metin | Kısa bakım notu (ör. "Toprağın üst 2–3 cm'si kuruyunca sulayın.") |

> Sulama aralıkları genel ve yaklaşık değerlerdir. Gerçek ihtiyaç mevsime, ışığa, saksı boyutuna ve ortam sıcaklığına göre değişir. Bu nedenle kullanıcı önerilen değeri her zaman değiştirebilir.

### b) Bitki (kullanıcının eklediği)

| Alan | Tür | Zorunlu | Açıklama |
|---|---|---|---|
| `id` | metin | Evet | Benzersiz kimlik |
| `ad` | metin | Evet | Kullanıcının verdiği ad (ör. "Salondaki Monstera") |
| `turId` | metin | Hayır | Hazır listeden seçilen türün kimliği; "Diğer" seçildiyse boş |
| `sulamaAraligiGun` | sayı | Evet | 1–60 gün arası |
| `fotoUri` | metin | Hayır | Profil fotoğrafının cihazdaki dosya yolu |
| `sonSulamaTarihi` | tarih | Evet | En son sulama tarihi |
| `eklenmeTarihi` | tarih | Evet | Bitkinin uygulamaya eklendiği tarih |

**Hesaplanan değerler (saklanmaz):**
- `sonrakiSulama = sonSulamaTarihi + sulamaAraligiGun`
- `gecikmeGun = bugün − sonrakiSulama` (pozitifse bitki gecikmiştir)

### c) Sulama kaydı

| Alan | Tür | Açıklama |
|---|---|---|
| `bitkiId` | metin | Sulanan bitki |
| `tarih` | tarih | Sulama tarihi |

Detay ekranındaki "son sulamalar" listesini besler.

---

## 3.2 İşlevsel Gereksinimler (Functional Requirements)

*Uygulamanın **ne yapması** gerektiğini tanımlar.*

| No | Gereksinim | İlgili senaryo |
|---|---|---|
| İG-01 | Kullanıcı ad, tür, sulama aralığı ve fotoğraf bilgisiyle yeni bitki ekleyebilmeli. | US-01 |
| İG-02 | Kullanıcı bitki türünü hazır listeden seçebilmeli ve listede isimle arama yapabilmeli. | US-02 |
| İG-03 | Tür seçildiğinde sulama aralığı önerilen değerle otomatik dolmalı ve değiştirilebilmeli. | US-02 |
| İG-04 | Listede olmayan bitkiler için "Diğer" seçeneğiyle sulama aralığı elle girilebilmeli. | US-03 |
| İG-05 | Kullanıcı bitkiye kamerayla çektiği ya da galeriden seçtiği bir profil fotoğrafı ekleyebilmeli. | US-01 |
| İG-06 | "Bitkilerim" ekranı tüm bitkileri, sonraki sulama tarihine göre sıralı olarak göstermeli. | US-04 |
| İG-07 | Sulama günü gelen her bitki için bildirim gönderilmeli. | US-05 |
| İG-08 | Bildirimdeki "Suladım" butonu, uygulama açılmadan sulamayı kaydedebilmeli. | US-06 |
| İG-09 | Kullanıcı bitki kartından ve detay ekranından sulamayı işaretleyebilmeli. | US-07 |
| İG-10 | Sulama işaretlendiğinde son sulama tarihi kaydedilmeli ve sonraki tarih yeniden hesaplanmalı. | US-06, US-07 |
| İG-11 | Sulama tarihi geçen bitkilerin kartında "X gün gecikti" uyarısı gösterilmeli. | US-08 |
| İG-12 | Sulaması işaretlenmeyen bitki için ertesi gün bir kez daha hatırlatma gönderilmeli. | US-08 |
| İG-13 | Kullanıcı bitkiyi düzenleyebilmeli ve onay alındıktan sonra silebilmeli. | US-09 |
| İG-14 | Bitki detay ekranında son sulama tarihleri listelenmeli. | US-07 |

## 3.3 İşlevsel Olmayan Gereksinimler (Non-functional Requirements)

*Uygulamanın işlevlerini **ne kadar iyi, hangi koşullarda ve hangi sınırlar içinde** yerine getirmesi gerektiğini tanımlar.*

| No | Kategori | Gereksinim |
|---|---|---|
| İOG-01 | Platform | Uygulama Android 14 (API 34) ve üzeri sürümlerde çalışmalı. |
| İOG-02 | Çevrimdışı çalışma | Uygulamanın hiçbir işlevi internet bağlantısı ya da kullanıcı hesabı gerektirmemeli. |
| İOG-03 | Kalıcılık | Bitkiler, fotoğraflar ve sulama kayıtları uygulama kapatıldığında veya telefon yeniden başlatıldığında kaybolmamalı. |
| İOG-04 | Güvenilir hatırlatma | Planlanmış hatırlatmalar telefon yeniden başlatıldıktan sonra yeniden kurulmalı. |
| İOG-05 | Performans | "Bitkilerim" ekranı 50 bitkiye kadar 1 saniye içinde açılmalı. |
| İOG-06 | Hızlı işlem | Bildirimden sulama işaretlemek tek dokunuşla, uygulamayı açmadan tamamlanmalı. |
| İOG-07 | Pil tüketimi | Hatırlatmalar günde bir kez yapılan bir kontrolle planlanmalı; uygulama arka planda sürekli çalışmamalı. |
| İOG-08 | Depolama | Profil fotoğrafları kaydedilmeden önce küçültülmeli (ör. en uzun kenar 1080 px) ve bitki silindiğinde fotoğrafı da silinmeli. |
| İOG-09 | Gizlilik | Fotoğraflar ve veriler yalnızca cihazda kalmalı; hiçbir veri dışarı gönderilmemeli. |
| İOG-10 | İzin yönetimi | Bildirim izni reddedilirse uygulama çalışmaya devam etmeli; ana ekranda izni açmaya yönlendiren bir uyarı gösterilmeli. |
| İOG-11 | Ekran yönü | Tüm temel ekranlar hem dikey hem yatay görünümde düzgün çalışmalı. |
| İOG-12 | Erişilebilirlik | Dokunma alanları en az 48×48 dp olmalı, metin/arka plan kontrastı WCAG AA seviyesini sağlamalı ve sistem yazı boyutu büyütüldüğünde arayüz bozulmamalı. |
| İOG-13 | Kullanılabilirlik | Yeni bir bitki, ilk kez kullanan biri tarafından 1 dakikadan kısa sürede eklenebilmeli. |
| İOG-14 | Dil | Arayüz dili Türkçe olmalı. |

## 3.4 Kullanılacak Mobil Cihaz Özellikleri

| Özellik | Nerede kullanılır? | Gerekli izin / not |
|---|---|---|
| **Bildirimler** | Sulama hatırlatmaları ve bildirimdeki "Suladım" eylemi | Android 13 ve sonrasında `POST_NOTIFICATIONS` izni çalışma anında istenir. |
| **Arka plan zamanlayıcı** | Günlük sulama kontrolü ve hatırlatmaların planlanması | Tam saatli alarm (`SCHEDULE_EXACT_ALARM`) gerekmez; Android 14'te bu izin yeni uygulamalara varsayılan olarak verilmez. Hatırlatmanın birkaç dakika kayması sulama için sorun oluşturmaz. |
| **Yeniden başlatma algılama** | Telefon açıldığında hatırlatmaların yeniden kurulması | `RECEIVE_BOOT_COMPLETED` |
| **Kamera** | Bitkinin profil fotoğrafını çekmek | Sistem kamera uygulaması üzerinden çekim yapılabilir. |
| **Fotoğraf seçici (galeri)** | Var olan bir fotoğrafı profil fotoğrafı yapmak | Android'in fotoğraf seçicisi kullanılırsa depolama izni gerekmez. |
| **Yerel depolama** | Bitkiler, sulama kayıtları ve fotoğraflar | Uygulamanın kendi depolama alanı kullanılır; ek izin gerekmez. |

**Bilerek kullanılmayan özellikler:** Konum, internet, kullanıcı hesabı. Bunlar uygulamanın amacına katkı sağlamaz; kullanmamak hem gizliliği hem pil ömrünü korur.

## 3.5 Varsayımlar ve Açık Kararlar

- **Bildirim saati:** MVP'de günlük hatırlatmalar sabit bir saatte (09:00) gönderilir. Kullanıcının bildirim saatini seçebileceği bir ayar ekranı sonraki sürüme bırakılmıştır.
- **Aynı güne düşen birden fazla bitki:** Her bitki için ayrı bildirim gönderilir; böylece her bildirimdeki "Suladım" butonu tek bir bitkiye karşılık gelir. Android aynı uygulamanın bildirimlerini kendiliğinden gruplar.
- **Gecikmede tekrar hatırlatma:** Karar notuna uygun olarak gecikme durumunda yalnızca bir kez (ertesi gün) tekrar hatırlatılır; sonraki günlerde gecikme sadece uygulama içindeki uyarıyla gösterilir.
