# Sistem Mimarisi

## Genel Mimari Yaklaşım

Sinerji, istemci ve sunucu sorumluluklarını birbirinden ayıran monorepo yaklaşımı ile geliştirilmiştir. Bu tercih; bakım kolaylığı, ölçeklenebilirlik ve akademik olarak izlenebilir bir yapı sağlamaktadır.

- client: Next.js App Router, React, TypeScript
- server: Express, TypeScript, Prisma ORM
- tests: ayrık test alanı

## İstek Yaşam Döngüsü

### Genel Sistem Mimarisi

<img src="assets/architecture/architecture-overview.png" alt="Genel Sistem Mimarisi" width="800">

1. Kullanıcı ön yüzde etkileşim başlatır.
2. Ön yüz, yapılandırılmış API adresi üzerinden arka uca istek gönderir.
3. Sunucu, isteği güvenlik ve kimlik doğrulama middleware katmanlarından geçirir.
4. Controller katmanı iş kurallarını uygular.
5. Prisma üzerinden PostgreSQL ile veri erişimi gerçekleştirilir.
6. Sonuç istemciye standartlaştırılmış yanıt olarak döner.

### Veritabanı Varlık İlişki Diyagramı (ERD)

<img src="assets/erd/erd-diagram.png" alt="Veritabanı ERD" width="800">

### Yetkilendirme Akış Diyagramı

<img src="assets/auth/authorization-flow.png" alt="Yetkilendirme Akışı" width="800">


## Arka Uç Katmanları

- Routes: endpoint tanımları ve middleware zinciri
- Middlewares:
  - protect: Bearer token doğrulaması
  - restrictTo: rol tabanlı erişim kontrolü
  - errorHandler: merkezi hata yönetimi
- Controllers: iş mantığı uygulamaları
- Prisma: veri erişim ve modelleme katmanı

## Ön Yüz Katmanları

- App Router yapısı:
  - auth grubu: giriş ve kayıt ekranları
  - main grubu: sistemin ana kullanım akışları
- Bileşen yapısı:
  - components/layout: yapısal düzen bileşenleri
  - components/ui: tekrar kullanılabilir arayüz bileşenleri
- Servis katmanı:
  - services altındaki dosyalar ile API iletişimi
- Durum ve yardımcı mekanizmalar:
  - hooks ve context bileşenleri

## Rol Modeli

- Student: profil yönetimi, beceri tanımlama, görevlere başvuru
- Company: şirket profili yönetimi, görev oluşturma, başvuru değerlendirme
- Admin: arayüzde yer alan yönetim alanları; arka uçta etkinleştirilen route yetkilerine bağlıdır

## Akademik Değerlendirme Notu

Katmanlı yapı; sorumlulukların ayrışmasını, kodun test edilebilirliğini ve değişikliklerin izlenebilirliğini artırmaktadır. Bu, dönem projesi değerlendirme kriterleri açısından sürdürülebilir bir teknik temel sunar.
