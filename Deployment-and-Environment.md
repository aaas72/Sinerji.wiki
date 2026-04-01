# Ortam Değişkenleri ve Dağıtım

Bu bölüm, projenin çalıştırma ortamını ve yayınlama yaklaşımını akademik raporlama düzeyinde özetler.

## Ortam Değişkenleri

### Arka Uç

Konum: server/.env

```env
DATABASE_URL="postgresql://user:password@localhost:5432/sinerji_db?schema=public"
JWT_SECRET="change-me"
JWT_EXPIRES_IN="1d"
PORT=5000
NODE_ENV="production"
```

### Ön Yüz

Konum: client/.env.local

```env
NEXT_PUBLIC_API_URL="https://your-api-domain.com/api"
```

## Derleme ve Çalıştırma

### Arka Uç

```bash
cd server
npm ci
npm run build
npm run start
```

### Ön Yüz

```bash
cd client
npm ci
npm run build
npm run start
```

## Üretim Ortamı Önerileri

- JWT_SECRET için güçlü ve tahmin edilmesi zor bir değer kullanılmalıdır.
- CORS politikası açık bırakılmamalı, izin verilen origin listesi sınırlandırılmalıdır.
- Üretim ortamında HTTPS zorunlu tutulmalıdır.
- Sunucu günlükleri düzenli izlenmeli ve arşivlenmelidir.
- Veritabanı için düzenli yedekleme ve geri dönüş planı tanımlanmalıdır.

## GitHub Viki Yayınlama Yöntemleri

### Yöntem 1: Web Arayüzü

1. Depodaki Wiki sekmesi açılır.
2. Home sayfasına Home.md içeriği eklenir.
3. Diğer sayfalar ilgili dosya adları ile oluşturulur.

### Yöntem 2: Git ile

```bash
git clone https://github.com/<org>/<repo>.wiki.git
cd <repo>.wiki
# wiki klasöründeki md dosyalarını buraya kopyalayın

git add .
git commit -m "Update Turkish academic wiki"
git push
```
