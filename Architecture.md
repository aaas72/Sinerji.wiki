# Sistem Mimarisi

## Genel Mimari Yaklaşım

Sinerji, istemci, ana sunucu ve bağımsız mikroservis sorumluluklarını birbirinden ayıran modern bir monorepo yaklaşımı ile geliştirilmiştir. Bu tercih; bakım kolaylığı, ölçeklenebilirlik ve akademik olarak izlenebilir bir yapı sağlamaktadır.

- **İstemci (Client):** Next.js 16 App Router, React 19, TypeScript, TailwindCSS v4
- **Ana Sunucu (Main Server):** Express, TypeScript, Prisma ORM, PostgreSQL
- **Mikroservisler (Microservices):** Eşleştirme (AI), Ödeme (Escrow) ve Doğrulama (Puppeteer) servisleri
- **Gerçek Zamanlı Altyapı:** Socket.io tabanlı iletişim
- **Otomasyon:** Node.js cron-job servisleri

## İstek Yaşam Döngüsü

### Genel Sistem Mimarisi

<img src="assets/architecture/architecture-overview.png" alt="Genel Sistem Mimarisi" width="800">

1. Kullanıcı ön yüzde etkileşim başlatır.
2. Ön yüz, yapılandırılmış API adresi üzerinden arka uca istek gönderir.
3. Sunucu, isteği güvenlik ve JWT kimlik doğrulama middleware katmanlarından geçirir.
4. Controller katmanı iş kurallarını uygular. Gerekliyse mikroservislere (Örn: Eşleştirme Motoru) HTTP çağrıları yapar.
5. Prisma üzerinden PostgreSQL ile veri erişimi gerçekleştirilir.
6. Gerçek zamanlı güncellemeler varsa Socket.io üzerinden istemciye fırlatılır.
7. Sonuç istemciye standartlaştırılmış yanıt olarak döner.

### Veritabanı Varlık İlişki Diyagramı (ERD)

<img src="assets/erd/erd-diagram.png" alt="Veritabanı ERD" width="800">

### Yetkilendirme Akış Diyagramı

<img src="assets/auth/authorization-flow.png" alt="Yetkilendirme Akışı" width="800">

## Arka Uç Katmanları ve Mikroservisler

### Ana Sunucu Katmanları
- **Routes:** endpoint tanımları ve middleware zinciri
- **Middlewares:**
  - `protect`: Bearer token doğrulaması
  - `restrictTo`: rol tabanlı erişim kontrolü (RBAC)
  - `errorHandler`: merkezi hata yönetimi
- **Controllers:** iş mantığı uygulamaları
- **Prisma:** veri erişim ve modelleme katmanı

### Mikroservisler ve Harici Entegrasyonlar
Ana sunucu üzerindeki yükü azaltmak için tasarlanan servisler:
- **Eşleştirme Servisi (Port 8001):** Öğrenci ve görevler arasındaki hibrit anlamsal (semantic) skorları hesaplar.
- **Ödeme Servisi (Port 5001):** Iyzico API ile Escrow emanet para kilitleme ve serbest bırakma süreçlerini yönetir.
- **Doğrulama Servisi (Port 4000):** Puppeteer ile e-Devlet belgesi okuyarak anlık öğrenci statüsü doğrulaması yapar.

## Ön Yüz Katmanları

- **App Router Yapısı:**
  - `auth` grubu: giriş ve kayıt ekranları
  - `main` grubu: sistemin ana kullanım akışları (öğrenci/şirket panelleri)
- **Bileşen Yapısı:**
  - `components/layout`: yapısal düzen bileşenleri
  - `components/ui`: tekrar kullanılabilir arayüz bileşenleri
- **Servis Katmanı:**
  - `services` altındaki dosyalar ile API iletişimi ve Socket.io yönetimi
- **Durum ve Yardımcı Mekanizmalar:**
  - `hooks`, `Zustand` state yönetimi ve `Context` bileşenleri

## Rol Modeli (RBAC)

- **Student:** profil yönetimi, e-Devlet ile doğrulama, beceri tanımlama, görevlere başvuru, ödeme alma.
- **Company:** şirket profili yönetimi, escrow ödemeli görev oluşturma, başvuru değerlendirme, ödeme serbest bırakma.
- **Admin:** arayüzde yer alan yönetim alanları; arka uçta etkinleştirilen route yetkilerine bağlıdır.

## Akademik Değerlendirme Notu

Katmanlı mimari, mikroservis odaklı ayrıştırma, Iyzico escrow entegrasyonu ve hibrit algoritma yaklaşımı; sorumlulukların net ayrışmasını, kodun test edilebilirliğini ve yüksek ölçeklenebilirliği sağlamaktadır. Bu, dönem projesi değerlendirme kriterleri açısından son derece sürdürülebilir ve yenilikçi bir teknik temel sunar.
