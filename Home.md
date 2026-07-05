# Sinerji Proje Vikisi

Sinerji projesinin resmi teknik dokümantasyonuna hoş geldiniz.

Bu viki, özellikle projeyi akademik açıdan değerlendirecek danışman hocamızın hızlı ve sistematik inceleme yapabilmesi için hazırlanmıştır. İçerik; mimari kararları, teknik bileşenleri, veri modelini, API yapısını ve çalışma adımlarını açık biçimde sunar.

## İçindekiler

- [Akademik Proje Raporu](Akademik-Proje-Raporu)
- [Hızlı Başlangıç](Getting-Started)
- [Sistem Mimarisi](Architecture)
- [Arka Uç API Referansı](Backend-API)
- [Veritabanı Şeması](Database-Schema)
- [Ortam Değişkenleri ve Dağıtım](Deployment-and-Environment)
- [Katkı ve Geliştirme Süreci](Contributing)

## Projenin Kısa Tanımı

Sinerji; öğrenciler ile şirketleri gerçek görevler üzerinden bir araya getiren, rol tabanlı erişim ve hibrit yapay zeka eşleştirme algoritması (AI Matching) içeren bir yazılım ekosistemidir.

Temel teknik yapı:

- `client/`: Next.js 16, React 19 ve TypeScript tabanlı kullanıcı arayüzü
- `server/`: Express, TypeScript ve Prisma tabanlı ana servis katmanı
- `microservices/`: e-Devlet doğrulama (Puppeteer), Escrow ödeme yönetimi (Iyzico) ve AI eşleştirme motoru için bağımsız servisler.
- `tests/`: Ayrı test dosyaları
- **Veritabanı:** PostgreSQL
- **Gerçek Zamanlı İletişim:** Socket.io
- **Otomasyon:** Süresi dolan görevleri iptal eden Cron servisleri

## Akademik İnceleme Kapsamı

Bu dokümantasyon aşağıdaki başlıklarda değerlendirme yapılmasını kolaylaştırır:

- Yazılım mimarisi, mikroservis entegrasyonu ve katmanlı yapı tutarlılığı
- Rol tabanlı yetkilendirme (RBAC), JWT güvenliği ve Escrow emanet ödeme mantığı
- Veri modelinin normalizasyonu ve ilişki kurgusu
- Hibrit eşleştirme algoritmasının (Hard Score + Semantic NLP Score) yapısı
- API tasarımının okunabilirlik ve sürdürülebilirlik düzeyi
