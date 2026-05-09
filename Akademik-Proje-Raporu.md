# 1. Kapak / Başlık Sayfası

Proje Adı: Sinerji

Belge Türü: Lisans Bitirme Projesi Teknik Dokümantasyon ve İlerleme Raporu

Hazırlayan: [Öğrenci Ad Soyad]

Danışman: [Danışman Ünvan Ad Soyad]

Bölüm / Fakülte: [Bölüm Adı] / [Fakülte Adı]

Üniversite: [Üniversite Adı]

Tarih: Nisan 2026

# 2. Özet (Abstract)

Sinerji, öğrencileri ve şirketleri gerçek dünyadaki görevler üzerinden bir araya getiren; beceri eşleştirme ve çoklu rol (Student / Company / Admin) desteği sunan bir platformdur.

Bu doküman, lisans bitirme projesi kapsamında geliştirilen Sinerji platformunun teknik ve akademik değerlendirme sürecini desteklemek amacıyla hazırlanmıştır. Dokümanda projenin problem alanı, amaçları, kapsamı, gereksinimleri, sistem mimarisi, kullanılan teknolojiler, mevcut geliştirme durumu ve gelecek yol haritası bütüncül bir çerçevede sunulmaktadır.

Proje halen aktif geliştirme aşamasındadır. Bu nedenle belge; tamamlanan işlevleri, doğrulanan mimari kararları ve henüz geliştirilmekte olan modülleri ayrıştırarak danışman değerlendirmesine açık, izlenebilir bir ilerleme görünümü sağlamayı hedefler.

# 3. İçindekiler (Table of Contents)

1. Kapak / Başlık Sayfası
2. Özet (Abstract)
3. İçindekiler (Table of Contents)
4. Giriş (Introduction)
5. Problem Tanımı ve Önemi (Problem Statement and Significance)
6. Amaçlar ve Hedefler (Objectives and Goals)
7. Kapsam ve Sınırlamalar (Scope and Limitations)
8. Gereksinim Analizi (Requirements Analysis – Functional and Non-Functional Requirements)
9. Sistem Tasarımı ve Mimarisi (System Design and Architecture)
10. Kullanılan Teknolojiler ve Araçlar (Technologies and Tools / Tech Stack)
11. Kullanıcı Rolleri ve Özellikler (User Roles and Features – current and planned)
12. Mevcut Geliştirme Durumu ve İlerleme (Current Development Status and Progress)
13. Gelecek Çalışmalar ve Yol Haritası (Future Work and Roadmap)
14. Sonuç (Conclusion)
15. Kaynakça (References)

# 4. Giriş (Introduction)

Dijital dönüşümün hızlanmasıyla birlikte öğrencilerin gerçek proje deneyimi edinmesi ve şirketlerin doğru adaylara erişmesi kritik bir ihtiyaç haline gelmiştir. Geleneksel başvuru süreçlerinde özgeçmiş tabanlı değerlendirme, beceri uyumu ve görev gereksinimleri açısından çoğu zaman yetersiz kalmaktadır.

Sinerji projesi, bu boşluğu kapatmak üzere görev temelli bir etkileşim modeli sunar. Platform; öğrenci profilleri, şirket görev ilanları, başvuru yönetimi, beceri eşleştirme ve değerlendirme mekanizmalarını tek bir sistemde birleştirerek hem teknik hem operasyonel verimlilik sağlamayı amaçlar.

Bu rapor, danışman incelemesini kolaylaştıracak şekilde proje yaşam döngüsünün mevcut durumunu ve sonraki adımlarını sistematik olarak belgelendirir.

# 5. Problem Tanımı ve Önemi (Problem Statement and Significance)

<details>
<summary>Problem Tanımı</summary>

Mevcut staj ve görev eşleştirme süreçlerinde aşağıdaki temel sorunlar gözlenmektedir:

- Aday değerlendirmesinin çoğunlukla statik özgeçmiş bilgisine dayanması.
- Görev gereksinimleri ile aday becerileri arasında ölçülebilir bir eşleştirme mekanizmasının eksikliği.
- Şirketlerin yüksek başvuru hacmi içinde uygun adayları hızlı ayıklayamaması.
- Öğrencilerin profil yeterliliği tamamlanmadan başvuru yapması nedeniyle kalite düşüşü.

</details>

<details>
<summary>Önemi</summary>

Bu sorunların çözümü aşağıdaki katkıları sağlar:

- Öğrenciler için daha adil ve ölçülebilir fırsat erişimi.
- Şirketler için daha isabetli aday seçimi ve zaman tasarrufu.
- Akademik açıdan rol tabanlı, veri odaklı ve genişlemeye uygun bir yazılım mimarisi örneği.

</details>

# 6. Amaçlar ve Hedefler (Objectives and Goals)

<details>
<summary>Genel Amaç</summary>

Öğrenci-şirket etkileşimini görev tabanlı ve beceri odaklı biçimde yöneten, çoklu rol destekli ve genişletilebilir bir web platformu geliştirmek.

</details>

<details>
<summary>Özel Hedefler</summary>

1. Öğrenci ve şirket rollerine uygun güvenli kimlik doğrulama ve yetkilendirme sağlamak.
2. Görev oluşturma, listeleme, başvuru ve değerlendirme süreçlerini uçtan uca dijitalleştirmek.
3. Becerilere dayalı eşleştirme ile başvuru önceliklendirmesi üretmek.
4. Şirket tarafında karar destekleyici bir inceleme deneyimi sunmak.
5. Gelecekte veri odaklı iyileştirmelere açık bir altyapı kurmak.

</details>

<details>
<summary>Başarı Ölçütleri</summary>

- Temel rol akışlarının hatasız çalışması.
- Görev-başvuru döngüsünün tamamlanabilir olması.
- Eşleştirme skorunun sistem genelinde tutarlı şekilde üretilmesi.
- Dokümantasyon ve kod yapısının danışman denetimine uygun olması.

</details>

# 7. Kapsam ve Sınırlamalar (Scope and Limitations)

<details>
<summary>Kapsam Dahili</summary>

- Rol tabanlı kullanıcı yönetimi (Student, Company).
- Öğrenci profil ve beceri yönetimi.
- Şirket görev yönetimi.
- Başvuru oluşturma ve değerlendirme.
- Temel beceri eşleştirme ve skor üretimi.
- Tavsiye mekanizması (recommendation) için temel altyapı.

</details>

<details>
<summary>Kapsam Dışı / Ertelenen Konular</summary>

- Gelişmiş makine öğrenmesi tabanlı öneri modeli.
- Çok dilli arayüz ve kapsamlı uluslararasılaştırma.
- Mobil uygulama istemcisi.
- Gelişmiş analitik ve raporlama panelleri.

</details>

<details>
<summary>Mevcut Sınırlamalar</summary>

- Eşleştirme algoritmasının bazı modüllerde sadeleştirilmiş uygulanması.
- Bazı karar destek bileşenlerinin kullanıcı arayüzünde henüz tamamlanmamış olması.
- Test kapsamının geliştirme süreci ilerledikçe genişletilmesi gerekliliği.

</details>

# 8. Gereksinim Analizi (Requirements Analysis – Functional and Non-Functional Requirements)

<details>
<summary>Fonksiyonel Gereksinimler</summary>

**Kimlik ve Erişim**

- Kullanıcılar kayıt olabilir ve giriş yapabilir.
- Sistem rol tabanlı yetkilendirme uygular.
- Korumalı endpointler yalnızca yetkili roller tarafından erişilir.

**Öğrenci İşlevleri**

- Profil bilgilerini görüntüleme ve güncelleme.
- Beceri ekleme, güncelleme ve silme.
- Görevlere başvuru oluşturma.
- Kendi başvurularını izleme.

**Şirket İşlevleri**

- Şirket profili yönetimi.
- Görev oluşturma, güncelleme, silme.
- Göreve ait başvuruları görüntüleme.
- Başvuruyu onaylama veya reddetme.
- Öğrenciye tavsiye yazma.

**Eşleştirme ve Sıralama**

- Görev gereksinimleri ile öğrenci becerileri arasında eşleştirme.
- Başvurularda AI uyum skorunun hesaplanması.
- Şirket ekranında başvuruların skora göre sıralanması.

</details>

<details>
<summary>Fonksiyonel Olmayan Gereksinimler</summary>

- Güvenlik: JWT tabanlı kimlik doğrulama, rol bazlı erişim kontrolü.
- Kullanılabilirlik: Basit ve rol odaklı kullanıcı akışları.
- Sürdürülebilirlik: Katmanlı mimari ve modüler servis yapısı.
- Performans: Listeleme ve sıralama işlemlerinde kabul edilebilir yanıt süreleri.
- Genişletilebilirlik: Yeni rol, modül ve puanlama kurallarının eklenebilir olması.

</details>

<details>
<summary>Veri ve Doğrulama Gereksinimleri</summary>

- Zorunlu alanlar için sunucu tarafı doğrulama.
- Profil tamamlama kriterleri sağlanmadan kritik işlemlerin engellenmesi.
- Tutarlılık için ilişkisel veri modelinin korunması.

</details>

# 9. Sistem Tasarımı ve Mimarisi (System Design and Architecture)

Sistem, monorepo yaklaşımıyla istemci ve sunucu katmanlarına ayrılmıştır:

- Ön yüz: Next.js tabanlı web uygulaması.
- Arka uç: Express tabanlı REST API.
- Veri katmanı: PostgreSQL + Prisma ORM.

<img src="assets/architecture/architecture-overview.png" alt="Sistem Mimarisi Diyagramı" width="800">

<details>
<summary>Arka Uç Katmanları</summary>

- Routes: Endpoint ve middleware zinciri.
- Controllers: İstek-karşılama ve iş akışı yönlendirme.
- Services: İş kuralları ve veri erişim koordinasyonu.
- Prisma katmanı: Kalıcı veri işlemleri.

</details>

<details>
<summary>Ön Yüz Katmanları</summary>

- Sayfa katmanı (App Router).
- Ortak UI bileşenleri.
- Servis katmanı ile API istemcisi.
- Durum yönetimi ve kullanıcı geri bildirim mekanizmaları.

</details>

<details>
<summary>Eşleştirme ve Karar Destek Modali</summary>

Eşleştirme modali, sistem mimarisinin karar destek katmanının kullanıcıya açılan yüzünü temsil eder. Bu modül;

- Öğrenci becerileri ile görev gereksinimlerini karşılaştırır.
- Eşleşme oranını ve eksik yetenekleri görünür hale getirir.
- Şirket tarafında başvuru değerlendirme kararını destekler.
- Gerektiğinde tavsiye (recommendation) akışına bağlanabilir.

Bu bileşen, sadece görsel bir arayüz değil; aynı zamanda eşleştirme motorundan gelen analitik sonuçların sunulduğu işlevsel bir mimari elemandır.

</details>

Temel varlıklar:

- User
- StudentProfile
- CompanyProfile
- Task
- Skill
- StudentSkill
- TaskSkill
- Submission
- Review
- Recommendation
- Badge ve AwardedBadge

<img src="assets/erd/erd-diagram.png" alt="ER Diyagramı" width="800">

<details>
<summary>Güvenlik Tasarımı</summary>

- JWT token doğrulaması.
- Rol tabanlı erişim kısıtları.
- Sunucu tarafı doğrulama ve merkezi hata yönetimi.

</details>

<img src="assets/auth/authorization-flow.png" alt="Yetkilendirme Akış Diyagramı" width="800">

# 10. Kullanılan Teknolojiler ve Araçlar (Technologies and Tools / Tech Stack)

<details>
<summary>Ön Yüz Teknolojileri</summary>

- Next.js
- React
- TypeScript
- Tailwind CSS
- React Hook Form
- Zod

</details>

<details>
<summary>Arka Uç Teknolojileri</summary>

- Node.js
- Express
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT tabanlı kimlik yönetimi

</details>

<details>
<summary>Geliştirme Araçları</summary>

- Git ve GitHub
- Postman
- ESLint
- Nodemon

</details>

<details>
<summary>Teknoloji Seçim Gerekçesi</summary>

| Teknoloji | Seçim Gerekçesi |
|---|---|
| Next.js | Bileşen tabanlı yapı, modern yönlendirme, üretim olgunluğu |
| Express | Hafif, esnek ve REST geliştirmeye uygun sunucu çatısı |
| Prisma | Tip güvenli ORM ve hızlı geliştirme avantajı |
| PostgreSQL | Güçlü ilişkisel modelleme ve veri bütünlüğü |
| TypeScript | Tip güvenliği, bakım kolaylığı ve hata azaltma |

</details>

# 11. Kullanıcı Rolleri ve Özellikler (User Roles and Features – current and planned)

<details>
<summary>Student Rolü</summary>

**Mevcut Özellikler**

- Profil oluşturma ve güncelleme
- Beceri yönetimi
- Göreve başvuru oluşturma
- Başvuru geçmişini görüntüleme

**Planlanan Özellikler**

- Eşleşme nedenini açıklayan detay paneli
- Profil güçlendirme önerileri
- Başvuru kalite puanı geri bildirimi

</details>

<details>
<summary>Company Rolü</summary>

**Mevcut Özellikler**

- Görev oluşturma ve yönetme
- Başvuru listesini görüntüleme
- AI uyum skoruna göre sıralama
- Başvuru onay/reddetme

**Planlanan Özellikler**

- Eşleştirme açıklama modali (skill gap, zorunlu beceri eksikleri)
- Karar destekli gelişmiş aday inceleme akışı
- Onay sonrası entegre tavsiye oluşturma deneyimi

</details>

<details>
<summary>Admin Rolü</summary>

**Mevcut Durum**

- Arayüzde rol zemini mevcuttur.
- Tüm yönetim senaryoları henüz tamamlanmamıştır.

**Planlanan Özellikler**

- Kullanıcı ve içerik denetimi
- Sistem ayarları ve raporlama
- Moderasyon araçları

</details>

# 12. Mevcut Geliştirme Durumu ve İlerleme (Current Development Status and Progress)

<details>
<summary>Tamamlanan Ana Bileşenler</summary>

- Kimlik doğrulama ve rol tabanlı koruma
- Öğrenci ve şirket profil yönetimi
- Görev yaşam döngüsü (oluşturma, listeleme, güncelleme, silme)
- Başvuru oluşturma ve temel değerlendirme
- AI uyum skorunun başvuruya yansıtılması
- Temel teknik dokümantasyon ve viki altyapısı

</details>

<details>
<summary>Devam Eden Bileşenler</summary>

- Eşleştirme modülünün tüm uçlarda tek motorla tutarlı hale getirilmesi
- Şirket tarafı karar destek modali
- Tavsiye akışının onay sürecine daha sıkı entegrasyonu

</details>

<details>
<summary>Teknik Borç ve İyileştirme Alanları</summary>

- Eşleştirme hesabında tekrar eden kodun merkezileştirilmesi
- Test kapsamının artırılması
- Hata mesajlarının rol ve senaryo bazında standartlaştırılması

</details>

<details>
<summary>İlerleme Özeti</summary>

| Alan | Durum | Not |
|---|---|---|
| Kimlik ve Yetkilendirme | Büyük ölçüde tamamlandı | Üretim sertleştirmesi devam ediyor |
| Görev Yönetimi | Tamamlandı | İyileştirme ve UX düzenlemeleri açık |
| Başvuru Yönetimi | Tamamlandı | Karar destek katmanı güçlendiriliyor |
| Eşleştirme Modülü | Kısmen tamamlandı | Tutarlılık ve açıklanabilirlik çalışmaları sürüyor |
| Akademik Dokümantasyon | İlerledi | Yol haritası odaklı güncellemeler yapılacak |

</details>

# 13. Gelecek Çalışmalar ve Yol Haritası (Future Work and Roadmap)

<details>
<summary>Kısa Vadeli Hedefler (1–3 Hafta)</summary>

1. Eşleştirme hesaplamasını tek servis altında toplamak.
2. Şirket başvuru ekranına eşleştirme açıklama modali eklemek.
3. AI skorunu etkileyen metrikleri görünür ve doğrulanabilir yapmak.
4. En kritik akışlar için birim ve entegrasyon testlerini artırmak.

</details>

<details>
<summary>Orta Vadeli Hedefler (1–2 Ay)</summary>

1. Tavsiye sürecini onay akışıyla bütünleştirmek.
2. Öğrenci tarafında profil iyileştirme öneri sistemi geliştirmek.
3. Yönetim (admin) modülünü temel denetim işlevleriyle etkinleştirmek.

</details>

<details>
<summary>Uzun Vadeli Hedefler</summary>

1. Veri odaklı gelişmiş öneri/eşleştirme modeli.
2. Ölçeklenebilirlik için performans optimizasyonları.
3. Akademik çıktı olarak karşılaştırmalı metrik analizi ve sonuç raporlaması.

</details>

<details>
<summary>Yol Haritası Tablosu</summary>

| Dönem | Hedef | Beklenen Çıktı |
|---|---|---|
| Sprint 1 | Eşleştirme motoru birleştirme | Tutarlı skor üretimi |
| Sprint 2 | Şirket inceleme modali | Açıklanabilir karar desteği |
| Sprint 3 | Test ve kalite iyileştirme | Daha güvenilir sürüm |
| Sprint 4 | Admin ve raporlama temeli | Genişletilebilir yönetim altyapısı |

</details>

# 14. Sonuç (Conclusion)

Sinerji projesi, öğrenci-şirket etkileşimini görev ve beceri odaklı bir çerçevede ele alan, akademik değerlendirmeye uygun teknik temeller üzerine kurulmuş bir platformdur. Mevcut geliştirme düzeyi; temel işlevlerin çalışır durumda olduğunu, kritik modüllerin önemli ölçüde tamamlandığını ve kalan geliştirmelerin net bir yol haritasıyla planlandığını göstermektedir.

Projenin halen aktif geliştirme aşamasında olması, bu raporu aynı zamanda canlı bir ilerleme belgesi haline getirmektedir. Özellikle eşleştirme modülünün açıklanabilir ve tutarlı hale getirilmesiyle birlikte sistemin hem teknik doğruluğu hem de karar destek değeri belirgin biçimde artacaktır.

Bu kapsamda Sinerji, lisans bitirme projesi bağlamında hem uygulanabilir bir yazılım ürünü hem de akademik açıdan değerlendirilebilir bir mühendislik çıktısı sunmaktadır.

# 15. Kaynakça (References)

1. Sommerville, I. Software Engineering. Pearson.
2. Pressman, R. S., & Maxim, B. R. Software Engineering: A Practitioner’s Approach.
3. IEEE Std 830 ve güncel SRS dokümantasyon yaklaşımları.
4. Next.js Resmi Dokümantasyonu. https://nextjs.org/docs
5. Express.js Resmi Dokümantasyonu. https://expressjs.com
6. Prisma Resmi Dokümantasyonu. https://www.prisma.io/docs
7. PostgreSQL Resmi Dokümantasyonu. https://www.postgresql.org/docs
8. OWASP Top 10 Güvenlik Rehberi. https://owasp.org/www-project-top-ten/
