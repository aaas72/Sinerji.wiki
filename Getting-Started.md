# Hızlı Başlangıç

Bu bölüm, danışman hocamızın projeyi yerel ortamda çalıştırarak teknik akışı doğrudan inceleyebilmesi için hazırlanmıştır.

## Ön Koşullar

- Node.js 20 veya üzeri
- npm 10 veya üzeri
- PostgreSQL 14 veya üzeri

## 1) Arka Uç Servisini Çalıştırma

1. Terminali server klasöründe açın.
2. Bağımlılıkları yükleyin:

```bash
npm install
```

3. server klasörü altında .env dosyasını oluşturun:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/sinerji_db?schema=public"
JWT_SECRET="change-me"
JWT_EXPIRES_IN="1d"
PORT=5000
NODE_ENV="development"
```

4. Prisma işlemlerini çalıştırın:

```bash
npx prisma generate
npx prisma db push
```

5. İsteğe bağlı örnek veri ekleme:

```bash
npx ts-node prisma/seed_strong.ts
```

6. Geliştirme sunucusunu başlatın:

```bash
npm run dev
```

Varsayılan arka uç adresi: http://localhost:5000

## 2) Ön Yüzü Çalıştırma

1. İkinci bir terminali client klasöründe açın.
2. Bağımlılıkları yükleyin:

```bash
npm install
```

3. client klasörü altında .env.local dosyasını oluşturun:

```env
NEXT_PUBLIC_API_URL="http://localhost:5000/api"
```

4. Uygulamayı başlatın:

```bash
npm run dev
```

Varsayılan ön yüz adresi: http://localhost:3000

## 3) Hızlı Doğrulama

- Sağlık kontrolü isteği:

```http
GET http://localhost:5000/health
```

- Beklenen çıktı:

```json
{ "status": "ok", "database": "connected" }
```

## Sık Karşılaşılan Durumlar

- Veritabanı bağlantı hatası: DATABASE_URL değerini ve PostgreSQL servis durumunu doğrulayın.
- JWT hatası: JWT_SECRET değişkeninin tanımlı olduğundan emin olun.
- CORS: Geliştirme ortamında tüm origin değerlerine izin verilmektedir; üretimde sınırlandırma önerilir.
