# Sistem Mimarisi

## Genel Bakis

Proje, frontend (Client) ve backend (Server) katmanlarini net ayiran bir Monorepo mimarisiyle kurulmustur.

- `client/`: Next.js App Router + React + TypeScript
- `server/`: Express + TypeScript + Prisma ORM
- `tests/`: Bagimsiz test alani

## Istek Akisi

1. Kullanici `client/` tarafinda arayuzle etkilesime girer.
2. Frontend, `NEXT_PUBLIC_API_URL` uzerinden API cagrisi yapar.
3. Sunucu istegi middleware zincirinden gecirir (guvenlik, logging, auth).
4. Controller katmani is mantigini calistirir.
5. Service/Prisma katmani PostgreSQL ile iletisim kurar.
6. Sonuc frontend'e geri doner.

## Backend Katmanlari

- Routes: Endpoint tanimlari ve middleware baglantilari.
- Middlewares:
  - `protect`: Bearer token dogrulamasi.
  - `restrictTo`: Role gore yetkilendirme.
  - `errorHandler`: Merkezilesmis hata yonetimi.
- Controllers: Use-case uygulamalari.
- Prisma: ORM ve veri modeli katmani.

## Frontend Katmanlari

- App Router (`client/app`):
  - `(auth)`: Giris ve kayit sayfalari.
  - `(main)`: Uygulamanin ana akisi.
- Components:
  - `components/layout`: Yapisal layout bilesenleri.
  - `components/ui`: Tekrar kullanilabilir UI bilesenleri.
- Services:
  - `services/api.ts` ve diger service dosyalari ile API iletisimi.
- Hooks ve Context:
  - `hooks/useAuth.ts`, `context/ToastContext.tsx` vb.

## Roller ve Yetkiler

- Student: Profil ve beceri yonetimi, gorevlere basvuru (submission).
- Company: Sirket profili, gorev olusturma, submission degerlendirme.
- Admin: Frontend yapisinda mevcut; backend yetkileri aktif route'lara baglidir.

## Gelistirme Notu

Yeni bir ozellik eklerken katman ayrimini korumaniz onerilir:
- Route + Controller + Service (gerektiginde) + Type + Client Service + UI.
