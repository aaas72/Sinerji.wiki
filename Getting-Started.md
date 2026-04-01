# Hizli Baslangic

## Gereksinimler

- Node.js 20+
- npm 10+
- PostgreSQL 14+

## 1) Backend'i Calistirma

1. Terminali `server/` klasoru icinde acin.
2. Bagimliliklari yukleyin:

```bash
npm install
```

3. `server/` altinda `.env` dosyasi olusturun:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/sinerji_db?schema=public"
JWT_SECRET="change-me"
JWT_EXPIRES_IN="1d"
PORT=5000
NODE_ENV="development"
```

4. Prisma'yi hazirlayin:

```bash
npx prisma generate
npx prisma db push
```

5. (Opsiyonel) Ornek veri seed islemi:

```bash
npx ts-node prisma/seed_strong.ts
```

6. Sunucuyu baslatin:

```bash
npm run dev
```

Varsayilan backend adresi: `http://localhost:5000`

## 2) Frontend'i Calistirma

1. Ikinci bir terminali `client/` klasorunde acin.
2. Bagimliliklari yukleyin:

```bash
npm install
```

3. `client/` altinda `.env.local` dosyasi olusturun:

```env
NEXT_PUBLIC_API_URL="http://localhost:5000/api"
```

4. Uygulamayi baslatin:

```bash
npm run dev
```

Varsayilan frontend adresi: `http://localhost:3000`

## 3) Hizli Kontrol

- Sunucu saglik kontrolu:

```http
GET http://localhost:5000/health
```

Beklenen yanit:

```json
{ "status": "ok", "database": "connected" }
```

## Yaygin Sorunlar

- Veritabani baglanti hatasi: `DATABASE_URL` dogru mu ve PostgreSQL calisiyor mu kontrol edin.
- JWT hatasi: `JWT_SECRET` degiskeninin tanimli oldugundan emin olun.
- CORS: Gelistirme ortami icin su anda tum origin'lere izin verilmektedir.
