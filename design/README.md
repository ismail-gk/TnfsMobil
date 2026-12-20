# design/ – Arayüz Tasarımı ve Akış Çıktıları

Hedef platform: **Android 14 (API 34) ve üzeri telefonlar**

| # | Kriter | Dosya(lar) |
|---|---|---|
| 1 | Proje Android 14 (API 34) ve üzeri telefonlara göre hazırlanmıştır | Tüm ekranlar 412×915 dp telefon çerçevesinde, Material Design 3 ile |
| 2 | Wireframe (tel kafes) çizimleri | [wireframes/](wireframes/) – W0…W5 |
| 3 | Kullanıcı akışı (User Flow) | [user-flow.png](user-flow.png) |
| 4 | Ekran tasarımları – 2 farklı tasarım yaklaşımı | [mockups/yaklasim-A-liste/](mockups/yaklasim-A-liste/), [mockups/yaklasim-B-bugun/](mockups/yaklasim-B-bugun/) |
| 4a | Tüm temel ekranların dikey (portrait) görünümleri | `*-dikey.png` |
| 4b | Tüm temel ekranların yatay (landscape) görünümleri | `*-yatay.png` |
| 4c | Ekran içerikleri ve kullanılan bileşenlerin listesi | [bilesenler.md](bilesenler.md) |
| 5 | Ekranlar arası geçişler (Navigation) | [navigation-A.png](navigation-A.png), [navigation-B.png](navigation-B.png) |

## Ekran Listesi

**Yaklaşım A – Liste odaklı**

| Kod | Ekran | Dikey | Yatay |
|---|---|---|---|
| A0 | Bitkilerim (ilk açılış, boş liste) | ✓ | ✓ |
| A1 | Bitkilerim | ✓ | ✓ |
| A2 | Bitki Ekle / Düzenle | ✓ | ✓ |
| A3 | Tür Seçimi | ✓ | ✓ |
| A4 | Bitki Detayı | ✓ | ✓ |
| A5 | Sistem bildirimi | ✓ | – (sistem arayüzü) |

**Yaklaşım B – "Bugün" odaklı, alt menülü**

| Kod | Ekran | Dikey | Yatay |
|---|---|---|---|
| B1 | Bugün | ✓ | ✓ |
| B2 | Bitkilerim (ızgara) | ✓ | ✓ |
| B3 | Bitki Ekle / Düzenle | ✓ | ✓ |
| B4 | Tür Seçimi (alt sayfa) | ✓ | ✓ |
| B5 | Bitki Detayı | ✓ | ✓ |

Ekranlardaki bitki görselleri, kullanıcının çekeceği fotoğrafların yerini tutan çizimlerdir.
