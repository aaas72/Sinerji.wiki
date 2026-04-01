# Veritabani Semasi (Prisma)

Veritabani: PostgreSQL
ORM: Prisma

## Temel Varliklar

- `User`
  - Temel alanlar: `email`, `password_hash`, `role`
  - Tek bir profile baglanir: StudentProfile veya CompanyProfile.

- `StudentProfile`
  - Ogrenci bilgileri: `full_name`, `university`, sosyal baglantilar, uygunluk vb.
  - Iliskiler: Skills, Submissions, Recommendations.

- `CompanyProfile`
  - Sirket bilgileri: `company_name`, `website_url`, `industry` vb.
  - Iliskiler: Tasks, yazilan Recommendations.

- `Skill`
  - Benzersiz beceri adi.

- `StudentSkill`
  - Ogrenci ile beceri arasinda N:N iliski tablosu.
  - `category` ve `level` alanlari vardir.

- `Task`
  - Sirketin olusturdugu gorev; `reward_type`, `deadline`, `work_type` gibi alanlar icerir.

- `TaskSkill`
  - Task ile Skill arasinda iliski tablosu (`level`, `is_required`).

- `Submission`
  - Ogrencinin goreve basvurusu; durum, icerik ve `ai_match_score` gibi alanlari tutar.

- `Review`
  - Submission degerlendirmesi (`rating`, `feedback`).

- `Badge`
  - Degerlendirme sonrasi verilebilen rozet.

- `AwardedBadge`
  - Review ile Badge arasindaki baglanti tablosu.

- `Recommendation`
  - Sirketin ogrenci icin yazdigi tavsiye.

## Iliski Ozeti

- User 1:1 StudentProfile veya CompanyProfile.
- StudentProfile N:M Skill (`StudentSkill` ile).
- CompanyProfile 1:N Task.
- Task N:M Skill (`TaskSkill` ile).
- Task 1:N Submission.
- Submission 1:1 Review.
- Review N:M Badge (`AwardedBadge` ile).
- CompanyProfile 1:N Recommendation ve StudentProfile 1:N Recommendation.

## Yarali Prisma Komutlari

```bash
npx prisma generate
npx prisma db push
npx prisma migrate dev
npx prisma studio
```
