# TnfsMobil – Ev Bitkisi Bakım Takibi

**SAGE2002 Mobil Programlama – Final Sınavı Teslimi**

**Okul Numarası:** `BURAYA_OKUL_NUMARANI_YAZ`

---

## Proje Özeti

TnfsMobil, evinde saksı bitkisi besleyen ama sulama zamanlarını takip etmekte zorlanan kişiler için hazırlanmış bir Android uygulamasının analiz ve tasarım çalışmasıdır. Uygulama her bitkinin ne zaman sulanacağını hesaplar, zamanı geldiğinde bildirim gönderir ve kullanıcının sulamayı tek dokunuşla kaydetmesini sağlar.

- **Platform:** Android 14 (API 34) ve üzeri telefonlar
- **Geliştirme yaklaşımı:** React Native (çapraz platform)
- **Çalışma biçimi:** İnternet bağlantısı ve kullanıcı hesabı gerektirmez; tüm veriler cihazda saklanır.

## Depo Yapısı

```
TnfsMobil/
├── README.md                       → Bu dosya
├── work/                           → Proje analiz ve planlama dokümanları
│   ├── 01-proje-fikri-ve-amaci.md   → Uygulama fikri, çözülen problem, hedef kitle
│   ├── 02-kullanici-senaryolari.md  → Kullanıcı senaryoları (user stories)
│   ├── 03-gereksinim-analizi.md     → Veri ihtiyacı, işlevsel / işlevsel olmayan gereksinimler, cihaz özellikleri
│   ├── 04-kapsam-ve-mvp.md          → Proje kapsamı ve MVP tanımı
│   └── bitki-turleri.json           → Uygulamadaki hazır bitki listesinin örnek verisi
├── design/                         → Arayüz tasarımı ve akış çıktıları
│   ├── README.md                    → Tasarım klasörünün rehberi
│   ├── wireframes/                  → Tel kafes (wireframe) çizimleri
│   ├── mockups/
│   │   ├── yaklasim-A-liste/        → Tasarım yaklaşımı A: Liste odaklı (dikey + yatay)
│   │   └── yaklasim-B-bugun/        → Tasarım yaklaşımı B: "Bugün" odaklı, alt menülü (dikey + yatay)
│   ├── user-flow.png                → Kullanıcı akışı diyagramı
│   ├── navigation-A.png             → Yaklaşım A ekranlar arası geçiş haritası
│   ├── navigation-B.png             → Yaklaşım B ekranlar arası geçiş haritası
│   └── bilesenler.md                → Ekran içerikleri ve kullanılan mobil arayüz bileşenleri
└── AI/                             → Tasarım sürecinde kullanılan yapay zekâ promptları
    └── prompts.md
```

## Analiz Adımları (Özet)

| Adım | Doküman |
|---|---|
| 1. Uygulama fikri ve amacı | [work/01-proje-fikri-ve-amaci.md](work/01-proje-fikri-ve-amaci.md) |
| 2. Hedef kullanıcı kitlesi | [work/01-proje-fikri-ve-amaci.md](work/01-proje-fikri-ve-amaci.md#hedef-kullanıcı-kitlesi) |
| 3. Kullanıcı senaryoları | [work/02-kullanici-senaryolari.md](work/02-kullanici-senaryolari.md) |
| 4. Gereksinim analizi | [work/03-gereksinim-analizi.md](work/03-gereksinim-analizi.md) |
| 5. Proje kapsamı ve MVP | [work/04-kapsam-ve-mvp.md](work/04-kapsam-ve-mvp.md) |

## Tasarım Çıktıları (Özet)

| Çıktı | Konum |
|---|---|
| Wireframe çizimleri | [design/wireframes/](design/wireframes/) |
| Kullanıcı akışı (User Flow) | [design/user-flow.png](design/user-flow.png) |
| Ekran tasarımları – 2 farklı yaklaşım, dikey ve yatay | [design/mockups/](design/mockups/) |
| Ekranlar arası geçiş (Navigation) | [design/navigation-A.png](design/navigation-A.png), [design/navigation-B.png](design/navigation-B.png) |
| Ekran içerikleri ve bileşen listesi | [design/bilesenler.md](design/bilesenler.md) |
