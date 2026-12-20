# Ekran İçerikleri ve Kullanılan Mobil Arayüz Bileşenleri

Tasarımlar Android'in **Material Design 3** kılavuzuna göre hazırlanmıştır. Hedef cihaz Android 14 (API 34) ve üzeri telefonlardır. Ekran görselleri 412×915 dp (dikey) ve 915×412 dp (yatay) çerçevelerde, 2.5× çözünürlükte üretilmiştir.

**Ortak tasarım dili:** yumuşak yeşil tonlar, açık zemin, büyük ve yuvarlak köşeli kartlar, kısa metinler. Sulama durumu her ekranda aynı renk koduyla gösterilir:

| Durum | Renk | Örnek |
|---|---|---|
| Gecikmiş | Turuncu zemin + uyarı simgesi | "2 gün gecikti" |
| Bugün | Mavi zemin + su damlası simgesi | "Bugün sulanmalı" |
| Yaklaşan | Gri zemin + takvim simgesi | "3 gün sonra" |

Renk tek başına bilgi taşımaz; her durumda simge ve metin de bulunur (renk körlüğü olan kullanıcılar için).

---

## Yaklaşım A – Liste Odaklı

Tek bir ana ekran ("Bitkilerim") ve oradan açılan alt ekranlardan oluşan **yığın (stack) navigasyonu**. Alt menü yoktur. Uygulama küçük olduğu için tüm bitkiler tek listede, sulaması en yakın olandan başlayarak sıralanır.

| Ekran | İçerik | Kullanılan bileşenler |
|---|---|---|
| **A0 · Bitkilerim (boş)** | İlk açılışta boş durum çizimi, açıklama, "İlk bitkini ekle" butonu; bildirim izni reddedildiyse uyarı şeridi | Top App Bar, **Banner** (izin uyarısı), Empty State, Filled Button |
| **A1 · Bitkilerim** | Bitki kartları: fotoğraf, ad, tür ve aralık, durum etiketi, "Suladım" butonu | Large Top App Bar, **RecyclerView** (liste), **CardView**, **Chip** (durum etiketi), Filled Tonal Button / Icon Button ("Suladım"), **Extended Floating Action Button** ("Bitki ekle") |
| **A2 · Bitki Ekle / Düzenle** | Profil fotoğrafı, Kamera ve Galeri butonları, ad alanı, tür seçimi, aralık ayarlayıcı (− / +), son sulama tarihi, kaydet butonu | Top App Bar (kapat), **ImageView** (dairesel), Tonal Button, **TextInputLayout** (Outlined Text Field), **Exposed Dropdown Menu** (tür), **Stepper** (iki Icon Button + sayı), **Date Picker** (son sulama), Filled Button |
| **A3 · Tür Seçimi** | Arama çubuğu, yaygın bitkiler listesi (ad, Latince ad, önerilen aralık), "Diğer" seçeneği | Top App Bar (geri), **Search Bar**, RecyclerView, List Item, Chip (gün sayısı) |
| **A4 · Bitki Detayı** | Fotoğraf, ad, tür, "Sonraki sulama" kartı, aralık ve son sulama bilgisi, bakım ipucu, son sulamalar listesi, "Suladım" butonu | Top App Bar (geri, düzenle, sil), CardView, List, Filled Button, **Dialog** (silme onayı) |
| **A5 · Bildirim** | Bitki adı, açıklama, küçük fotoğraf, "Suladım" eylem butonu; gecikme için tek seferlik tekrar hatırlatma | **Notification** (Notification Action ile) |

**Yatay görünüm uyarlamaları (A):**
- Bitkilerim: tek sütunlu liste → **iki sütunlu ızgara**; FAB sağ altta kalır.
- Bitki Ekle: fotoğraf alanı sola, form sağa alınır; "Kaydet" butonu üst çubuğa taşınır.
- Tür Seçimi: liste **iki sütuna** bölünür.
- Bitki Detayı: sol sütunda fotoğraf ve "Suladım", sağ sütunda durum ve geçmiş.

---

## Yaklaşım B – "Bugün" Odaklı, Alt Menülü

İki sekmeli **Bottom Navigation**. Uygulama açıldığında kullanıcıyı "Bugün" sekmesi karşılar: sadece ilgi bekleyen bitkiler büyük kartlarla gösterilir. Tüm bitkiler ikinci sekmede, fotoğraf ağırlıklı bir ızgarada yer alır. Tür seçimi ayrı bir ekran yerine **alt sayfa (bottom sheet)** olarak açılır.

| Ekran | İçerik | Kullanılan bileşenler |
|---|---|---|
| **B1 · Bugün** | Tarih ve özet başlık ("Bugün 2 bitki su bekliyor"), "Gecikenler" ve "Bugün" bölümlerinde büyük kartlar ve tam genişlik "Suladım" butonları, "Yaklaşanlar" kısa listesi | **Bottom Navigation**, CardView, Chip, Filled Button, List Item |
| **B2 · Bitkilerim** | İki sütunlu fotoğraf ızgarası, her kutucukta ad ve durum etiketi | Top App Bar, **RecyclerView (GridLayoutManager)**, CardView, Chip, Extended FAB, Bottom Navigation |
| **B3 · Bitki Ekle / Düzenle** | Üstte geniş fotoğraf alanı ve üzerinde kamera/galeri butonları, ad, tür, hazır aralık seçenekleri (3 / 5 / 7 / 10 / 14 / Özel), son sulama | ImageView, FAB (küçük, kamera), TextInputLayout, **Chip Group** (tekli seçim), Date Picker, Filled Button |
| **B4 · Tür Seçimi** | Bitki Ekle ekranının üzerinde açılan arama ve tür listesi | **Modal Bottom Sheet**, Search Bar, RecyclerView |
| **B5 · Bitki Detayı** | Üstte tam genişlik fotoğraf, bilgi etiketleri, sulama döngüsünü gösteren dairesel gösterge, son sulamalar zaman çizgisi, "Suladım" butonu | **Circular Progress Indicator** (sulama döngüsü), Chip, CardView, Filled Button |

**Yatay görünüm uyarlamaları (B):**
- Bottom Navigation yerine ekranın solunda **Navigation Rail** kullanılır (Material Design'ın geniş ekran önerisi). "Bitki ekle" butonu rail'in üstüne taşınır.
- Bugün: kartlar yan yana, "Yaklaşanlar" sağ sütunda.
- Bitkilerim: ızgara **dört sütuna** çıkar.
- Bitki Ekle ve Detay: fotoğraf sol yarıda, içerik sağ yarıda.
- Tür Seçimi: alt sayfa ekranın ortasında, sınırlı genişlikte açılır.

---

## İki Yaklaşımın Karşılaştırması

| Ölçüt | Yaklaşım A – Liste | Yaklaşım B – Bugün |
|---|---|---|
| Ana fikir | Tüm bitkiler tek listede, aciliyete göre sıralı | Önce "bugün ne yapmalıyım?", sonra tüm bitkiler |
| Navigasyon | Yığın (stack) – alt menü yok | Bottom Navigation (yatayda Navigation Rail) |
| Güçlü yanı | Sade, ekran sayısı az, öğrenmesi kolay | Acil işler öne çıkar; görsel ağırlıklı, daha "uygulama" hissi |
| Zayıf yanı | Bitki sayısı arttıkça liste uzar | Az bitkisi olan kullanıcı için iki sekme fazla gelebilir |
| Uygun olduğu kullanıcı | 2–6 bitkisi olan kullanıcı | Çok bitkisi olan, her gün kısa bakış atan kullanıcı |

## Neden bu bileşenler?

- **Extended FAB:** Ekrandaki tek ana eylemi (bitki eklemek) belirgin ve başparmağın ulaştığı yerde tutar.
- **Chip:** Durum bilgisini kısa, renkli ve simgeli biçimde verir; kart içinde az yer kaplar.
- **Bildirim eylemi:** Asıl görev olan "Suladım"ı uygulamayı açmadan tamamlatır (işlevsel olmayan gereksinim İOG-06).
- **Banner:** Bildirim izni reddedildiğinde uygulamayı engellemeden kullanıcıyı uyarır (İOG-10).
- **Stepper / Chip Group:** Sulama aralığını klavye açmadan, tek elle ayarlamayı sağlar.
- **Navigation Rail:** Yatay ekranda dikey alanı korur, içerik için genişlik bırakır.
- **Dokunma alanları:** Tüm butonlar ve ikonlar en az 48×48 dp'dir (İOG-12).
