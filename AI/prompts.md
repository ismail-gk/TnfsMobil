# Yapay Zekâ Prompt Kaydı

- **Kullanılan araç:** Claude (Anthropic)
- **Tarih:** 20 Aralık 2026
- **Not:** Aşağıdaki promptlar sohbette yazıldığı biçimiyle, **değiştirilmeden** ve sırasıyla aktarılmıştır. Tek değişiklik: ilk prompttaki ders sunumu bağlantısı, depo herkese açık olduğu için `[ders sunumu bağlantısı]` olarak gizlenmiştir. Her promptun altında yapay zekânın cevabının kısa bir özeti yer alır.

---

## Bölüm 1 – Final kriterlerinin anlaşılması

### Prompt 1 · 16:10
> [ders sunumu bağlantısı] Mobil Programlama dersinin vize ve final notları mevcut. Vize notlarından sonrasını referans al. Final sınavı ile ilgili kritik bir slayt var ona mutlaka bak.

**Cevap özeti:** Sunuma bağlantı üzerinden erişilemediği (dosya veri koruma politikasıyla engelli) belirtildi; PDF, ekran görüntüsü veya metin olarak paylaşılması istendi.

### Prompt 2 · 16:16
> Sana slaytın sırayla ekran kaydını aldığım videoyu atıyorum
>
> *(Ek: sunumun ekran kaydı videosu)*

**Cevap özeti:** Videodan slayt kareleri çıkarılıp okundu. Vize sonrası konular (OOP nesneler, uygulama tasarımı ve gereksinimler, işlevsel/işlevsel olmayan gereksinimler, MVP, arayüz ve etkileşim tasarımı, yapay zekâya gereksinim aktarımı) özetlendi. Finalin yazılı sınav değil, `TnfsMobil` adlı public GitHub deposu üzerinden proje teslimi olduğu ve teslimat kontrol listesi çıkarıldı.

### Prompt 3 · 16:18
> Ne uygulaması yapacağımıza biz mi karar vereceğiz? Hoca sadece yapacağımız uygulamanın içinde istediği özellikleri mi belirtmiş?

**Cevap özeti:** Slaytlara göre uygulama fikrinin öğrenciye ait olduğu ("Öğrencilerin kendi uygulama fikirlerini tanımlaması"), mekân keşif uygulamasının sadece prompt yazımı örneği olduğu; hocanın teslim yapısını ve formatını belirlediği açıklandı.

### Prompt 4 · 16:18
> Bunu yapmamız için hangi programlara ihtiyacımız var?

**Cevap özeti:** GitHub (GitHub Desktop), Figma veya Penpot, diyagram aracı (FigJam / draw.io), Markdown için VS Code ve prompt kaydı önerildi; kod istenirse Node.js, React Native/Expo ve Android Studio gerektiği belirtildi.

### Prompt 5 · 16:19
> Tamam peki hocanın bu isteklerini sen tek başına yapabilir misin?

**Cevap özeti:** Dokümanların, tasarımların ve diyagramların yapay zekâ tarafından hazırlanabileceği; uygulama fikri, okul numarası ve GitHub işlemlerinin öğrencide kalacağı açıklandı.

### Prompt 6 · 16:23
> Önce bikaç tavsiye ver. karar vereyim sonra benim yapmam gerekenleri yaz gerisini sen hallet gerekirse github a bağlayayım seni. hoca promptu benim yazmamı istesede sen sanki ben yazmışım gibi bir prompt ver

**Cevap özeti:** Dört uygulama fikri önerildi. Öğrenci adına prompt yazılması isteği reddedildi; bunun yerine gerçek prompt kaydının kullanılacağı ve karar notunun öğrencinin kendi cümleleriyle yazılması gerektiği belirtildi, cevaplanacak sorular verildi.

### Prompt 7 · 16:24
> bi dk hoca kendisine bu sohbet dosyamızı atmamı istiyecek

**Cevap özeti:** Prompt kaydının zaten açık olması gerektiği belirtildi; `AI/` klasörüne metin dosyası olarak konulması önerildi.

### Prompt 8 · 16:26
> işte online teslim edeceğimiz için soruyorum promptları text olarak mı atacağız yoksa sohbet klasorünü mü?

**Cevap özeti:** Slaytta format belirtilmediği, `AI/` klasörüne metin dosyası olarak konmasının yeterli olduğu; emin olmak için hocaya sorulabileceği söylendi.

---

## Bölüm 2 – Uygulama fikrinin seçilmesi

### Prompt 9 · 16:28
> tamam o zaman sorun yok sen örnek promptlar hazırlarsın şimdi geri ne yapacağımıza dönelim. hocanın istediği gereksinimlere sahip bir kaç uygulama tavsiyesi ver

**Cevap özeti:** Prompt kaydının gerçek promptlardan oluşacağı tekrar belirtildi. Kriterlere uyan beş uygulama fikri (cihaz özellikleri, ekranlar ve bileşenlerle) tablo halinde sunuldu.

### Prompt 10 · 16:29
> yok başka neler olarabilir

**Cevap özeti:** Günlük hayat, kampüs, şehir ve VR/AR başlıklarında yeni fikirler sunuldu.

### Prompt 11 · 16:31
> su ve mola hatırlatıcısı olsun ama ekstra her su içişini kanıtlaman için bildirimi aldığında suyun fotoğrafını çekmesi gereksin kullanıcının

**Cevap özeti:** Fikrin güçlü yanları ve zayıf noktaları (fotoğrafın içmeyi kanıtlamaması, mola doğrulaması, izinler, depolama) belirtildi; karar notu soruları verildi.

### Prompt 12 · 16:32
> tamam yeni bir uygulama filri bulalım neler olabilir

**Cevap özeti:** Her birinde ayırt edici bir özellik bulunan yeni fikirler sunuldu.

### Prompt 13 · 16:33
> başka ne olabilir?

**Cevap özeti:** Ek fikirler ve seçimi kolaylaştıracak üç ölçüt (kendin kullanır mısın, 3–4 ekranla anlatılabiliyor mu, en az iki cihaz özelliği kullanıyor mu) verildi.

### Prompt 14 · 16:37
> Şöyle bir şey olsun öğrencilerin veya uzaktan çalışanları için çalışacak yer bulmaya uygun bir uygulama. Cafe, Kütüphane, Gençlik Merkezleri gibi yerleri bulabilecek bir ugulama. Hazır yerler olacak mesela belediyerlerin, gsb nin, kültür turizm bakanlığının vs. bunlar haricinde kullanıcılar da mekan ekleme ve değerlendirme yapabilecek. mesela bazı filtrelerde olacak. çalışma saatleri, ikram var mı, herkese açık mı, konforu nasıl, hijyen durumu ne, kantin var mı, ulaşım hatlarına yakın mı gibi gibi...

**Cevap özeti:** Fikrin hocanın mekân keşif örneğine benzerliği, kullanıcı ekleme/değerlendirme özelliğinin sunucu ve hesap gerektirmesi, veri kaynağı ve değerlendirme ölçütleri konusundaki açık noktalar belirtildi.

### Prompt 15 · 16:42
> eğer bu zorlayacaksa daha basit bir uygulama düşünelim zamanımız çok kısıtlı çünkü

**Cevap özeti:** Teslimin analiz ve tasarım olduğu için iş yükünü uygulamanın karmaşıklığından çok MVP kapsamının belirlediği açıklandı; daraltılmış bir MVP ve iki basit alternatif önerildi.

### Prompt 16 · 16:43
> ev bitki bakım olsun

**Cevap özeti:** Netleştirilmesi gereken konular (bakım bilgisinin kaynağı, fotoğrafın kullanımı, hatırlatma türleri, sulama işaretleme) ve karar notu soruları verildi.

---

## Bölüm 3 – Tasarım ve dokümantasyon

### Prompt 17 · 16:49 – Karar Notu
> Karar Notu – TnfsMobil (Ev Bitkisi Bakım Takibi)
>
> Uygulama hangi problemi çözüyor?
> Evde bitki besleyen birçok kişi sulama gününü unutuyor ya da bitkiyi fazla suluyor. Bu yüzden bitkiler kuruyor veya çürüyor. Uygulama her bitkinin ne zaman sulanacağını takip ediyor ve zamanı gelince hatırlatıyor.
>
> Hedef kullanıcı kim, hangi durumda kullanacak?
> Evinde birkaç saksı bitkisi olan, yoğun tempoda yaşayan ve bitki bakımı konusunda uzman olmayan kişiler. Bitkiyi uygulamaya bir kez ekleyecekler, sonrasında gelen bildirime bakıp suladıklarını işaretleyecekler.
>
> Bakım bilgisi hazır listeden mi gelecek, kullanıcı mı girecek?
> İkisi birlikte. Uygulamada yerel bir JSON dosyası olacak ve bu dosyada 15–20 yaygın bitki, önerilen sulama aralıklarıyla birlikte duracak. Kullanıcı bitkiyi bu listeden seçtiğinde aralık kendiliğinden dolacak ama istenirse değiştirilebilecek. Listede olmayan bitkiler için "Diğer" seçeneğiyle aralık elle girilecek.
>
> Fotoğraf ne için kullanılacak?
> Yalnızca bitkinin profil fotoğrafı için. Büyümeyi takip eden fotoğraf zaman çizelgesi sonraki sürümlere kaldı.
>
> Hatırlatmalar sadece sulama için mi?
> MVP'de evet. Gübreleme, saksı değiştirme ve güneşe çıkarma hatırlatmaları sonraki sürümlere kaldı.
>
> Sulama nasıl işaretlenecek, unutulursa ne olacak?
> Bildirimdeki "Suladım" butonuna tek dokunuşla ya da uygulamadaki bitki kartından işaretlenecek. İşaretlenince bir sonraki sulama tarihi yeniden hesaplanacak. Sulama unutulursa bitki kartında "X gün gecikti" uyarısı çıkacak ve ertesi gün hatırlatma bir kez daha gönderilecek.
>
> MVP'de mutlaka olması gereken özellikler
> 1. Bitki ekleme: isim, hazır listeden tür seçimi, sulama aralığı ve profil fotoğrafı
> 2. Bitkilerim ekranı: her bitki için sonraki sulama tarihi ve gecikme uyarısı
> 3. Sulama hatırlatma bildirimi
> 4. "Suladım" işaretleme ve son sulama tarihinin kaydı
>
> Bilerek sonraya bıraktıklarım
> * Gübreleme, saksı değiştirme ve güneş hatırlatmaları
> * Büyüme fotoğrafı zaman çizelgesi
> * Fotoğraftan bitki ve hastalık tanıma gibi yapay zekâ özellikleri
> * Hesap açma, bulut yedekleme ve cihazlar arası eşitleme
> * Hava durumuna göre sulama önerisi
>
> İstediğim tasarım hissi
> Sade, sakin ve ferah bir görünüm. Ana renkler yumuşak yeşil tonları ve açık zemin olacak. Bitkiler büyük, yuvarlak köşeli kartlarda duracak. Ekran sayısı az, metin kısa olacak ve en önemli bilgi olan "ne zaman sulanacak" ilk bakışta görülecek.

**Cevap özeti:** Karar notuna dayanarak şu çıktılar üretildi:
- `work/`: proje fikri ve amacı, hedef kitle ve persona, 10 kullanıcı senaryosu ve kabul kriterleri, veri modeli, 14 işlevsel ve 14 işlevsel olmayan gereksinim, cihaz özellikleri ve izinler, MVP tanımı, 20 bitkilik örnek JSON.
- `design/`: 6 wireframe; iki tasarım yaklaşımında (A: liste odaklı, B: "Bugün" odaklı alt menülü) dikey ve yatay mockup'lar; kullanıcı akışı diyagramı; iki navigasyon haritası; bileşen listesi.

Karar notunda belirtilmeyen iki konuda yapay zekâ varsayımda bulundu ve bunları `work/03-gereksinim-analizi.md` içinde "Varsayımlar ve Açık Kararlar" başlığı altında açıkça yazdı: bildirimlerin MVP'de sabit 09:00'da gönderilmesi ve aynı güne düşen bitkiler için ayrı bildirimler.

---

*Bu dosyaya, tasarım sürecinde yapılan sonraki her prompt aynı biçimde eklenmelidir.*
