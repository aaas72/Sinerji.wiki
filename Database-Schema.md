# Veritabanı Şeması

Veritabanı yönetim sistemi: PostgreSQL
ORM aracı: Prisma

Bu bölüm, projenin veri modelini akademik inceleme için özetlemektedir.

## Temel Varlıklar

- User
  - Alanlar: email, password_hash, role
  - Tekil profil ilişkisi: StudentProfile veya CompanyProfile

- StudentProfile
  - Öğrenciye ait kişisel ve akademik alanlar
  - İlişkiler: beceriler, başvurular, tavsiyeler

- CompanyProfile
  - Şirkete ait tanımlayıcı alanlar
  - İlişkiler: görevler, yazılan tavsiyeler

- Skill
  - Benzersiz beceri adı

- StudentSkill
  - Öğrenci ve beceri arasındaki çoktan çoğa ilişki
  - Ek alanlar: category, level

- Task
  - Şirket tarafından oluşturulan görev kaydı
  - Ödül türü, son tarih, çalışma biçimi gibi alanlar içerir

- TaskSkill
  - Görev ve beceri arasındaki ilişki
  - Ek alanlar: level, is_required, years_of_experience

- Submission
  - Öğrencinin göreve yaptığı başvuru
  - Durum, içerik, tahmini bütçe ve ai_match_score alanlarını içerir

- Review
  - Başvurunun değerlendirme kaydı
  - Alanlar: rating, feedback

- Badge
  - Başarı veya değerlendirme sonrası atanabilen rozet

- AwardedBadge
  - Review ile Badge arasındaki ilişki tablosu

- Recommendation
  - Şirketin öğrenciye yazdığı tavsiye kaydı

## İlişki Özeti

- User ile StudentProfile veya CompanyProfile arasında bire bir ilişki
- StudentProfile ile Skill arasında çoktan çoğa ilişki (StudentSkill üzerinden)
- CompanyProfile ile Task arasında bire çok ilişki
- Task ile Skill arasında çoktan çoğa ilişki (TaskSkill üzerinden)
- Task ile Submission arasında bire çok ilişki
- Submission ile Review arasında bire bir ilişki
- Review ile Badge arasında çoktan çoğa ilişki (AwardedBadge üzerinden)
- CompanyProfile ve StudentProfile tarafında Recommendation ile bire çok ilişki

## Prisma Komutları

```bash
npx prisma generate
npx prisma db push
npx prisma migrate dev
npx prisma studio
```
