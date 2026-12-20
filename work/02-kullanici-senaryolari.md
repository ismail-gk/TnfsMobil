# 2. Kullanıcı Senaryoları (User Stories)

Senaryolar "Bir … olarak, … istiyorum, böylece …" kalıbıyla yazılmıştır. Her senaryonun altında, senaryonun tamamlanmış sayılması için gereken **kabul kriterleri** yer alır.

---

## US-01 · Bitki ekleme

**Bir** bitki sahibi **olarak**, bitkimi adı, türü ve fotoğrafıyla uygulamaya eklemek **istiyorum**, **böylece** sulama takibine başlayabileyim.

**Kabul kriterleri:**
- Bitki adı ve sulama aralığı zorunlu alanlardır; fotoğraf isteğe bağlıdır.
- Bitki kaydedildiğinde "Bitkilerim" ekranındaki listede görünür.
- Kaydetme anında bitkinin "son sulama" tarihi olarak bugün kabul edilir ve bir sonraki sulama tarihi hesaplanır. (Kullanıcı isterse son sulama tarihini değiştirebilir.)

## US-02 · Hazır listeden tür seçme

**Bir** bitki bakımı konusunda deneyimsiz kullanıcı **olarak**, bitkimin türünü bir listeden seçmek **istiyorum**, **böylece** sulama aralığını kendim araştırmak zorunda kalmayayım.

**Kabul kriterleri:**
- Tür seçme ekranında 15–20 yaygın ev bitkisi listelenir ve isimle aranabilir.
- Bir tür seçildiğinde sulama aralığı alanı önerilen değerle kendiliğinden dolar.
- Kullanıcı önerilen aralığı değiştirebilir.

## US-03 · Listede olmayan bitki

**Bir** kullanıcı **olarak**, listede olmayan bir bitkiyi de ekleyebilmek **istiyorum**, **böylece** her bitkimi aynı uygulamada takip edebileyim.

**Kabul kriterleri:**
- Tür listesinde "Diğer" seçeneği bulunur.
- "Diğer" seçildiğinde sulama aralığı boş gelir ve kullanıcının gün cinsinden girmesi istenir.

## US-04 · Sulama zamanını görme

**Bir** yoğun kullanıcı **olarak**, uygulamayı açtığımda hangi bitkinin ne zaman sulanacağını ilk bakışta görmek **istiyorum**, **böylece** zaman kaybetmeyeyim.

**Kabul kriterleri:**
- Her bitki kartında "Bugün", "Yarın", "3 gün sonra" gibi okunması kolay bir sonraki sulama bilgisi yer alır.
- Liste, sulaması en yakın (ya da gecikmiş) bitkiden başlayarak sıralanır.

## US-05 · Sulama hatırlatması

**Bir** unutkan kullanıcı **olarak**, bitkimin sulama zamanı geldiğinde bildirim almak **istiyorum**, **böylece** uygulamayı açmayı hatırlamak zorunda kalmayayım.

**Kabul kriterleri:**
- Sulama günü gelen her bitki için bildirim gönderilir.
- Bildirimde bitkinin adı ve "Suladım" butonu yer alır.
- Bildirime dokunulduğunda uygulama ilgili bitkinin detay ekranında açılır.

## US-06 · Bildirimden sulama işaretleme

**Bir** kullanıcı **olarak**, bitkiyi suladığımı bildirimden tek dokunuşla işaretlemek **istiyorum**, **böylece** uygulamayı açmama gerek kalmasın.

**Kabul kriterleri:**
- Bildirimdeki "Suladım" butonuna dokunulduğunda son sulama tarihi bugün olarak kaydedilir.
- Bir sonraki sulama tarihi yeniden hesaplanır ve bildirim kapanır.

## US-07 · Uygulama içinden sulama işaretleme

**Bir** kullanıcı **olarak**, bildirimi kaçırsam bile sulamayı uygulamadan işaretleyebilmek **istiyorum**, **böylece** kayıtlarım doğru kalsın.

**Kabul kriterleri:**
- Bitki kartında ve bitki detay ekranında "Suladım" butonu bulunur.
- İşaretleme sonrası kart yeni sulama tarihiyle güncellenir.

## US-08 · Gecikme uyarısı

**Bir** kullanıcı **olarak**, sulamayı unuttuğum bitkileri açıkça görmek **istiyorum**, **böylece** hangi bitkinin acil ilgi beklediğini anlayayım.

**Kabul kriterleri:**
- Sulama tarihi geçmiş bitkinin kartında "X gün gecikti" uyarısı farklı bir renkle gösterilir.
- Sulama işaretlenmezse ertesi gün bir kez daha hatırlatma bildirimi gönderilir.

## US-09 · Bitki bilgilerini düzenleme ve silme

**Bir** kullanıcı **olarak**, bitkimin adını, fotoğrafını veya sulama aralığını değiştirmek ya da bitkiyi silmek **istiyorum**, **böylece** listem güncel kalsın.

**Kabul kriterleri:**
- Bitki detay ekranından düzenleme ekranına geçilebilir.
- Sulama aralığı değiştirildiğinde sonraki sulama tarihi yeniden hesaplanır.
- Silme işlemi bir onay penceresinden sonra gerçekleşir.

## US-10 · Verilerin korunması

**Bir** kullanıcı **olarak**, uygulamayı kapatıp açtığımda bitkilerimin ve sulama kayıtlarımın kaybolmamasını **istiyorum**, **böylece** her seferinde baştan girmek zorunda kalmayayım.

**Kabul kriterleri:**
- Tüm bitkiler, fotoğraflar ve son sulama tarihleri cihazda kalıcı olarak saklanır.
- Uygulama kapatılıp yeniden açıldığında veya telefon yeniden başlatıldığında veriler ve planlanmış hatırlatmalar korunur.
