# Ortam ve Dagitim

## Ortam Degiskenleri

### Backend (`server/.env`)

```env
DATABASE_URL="postgresql://user:password@localhost:5432/sinerji_db?schema=public"
JWT_SECRET="change-me"
JWT_EXPIRES_IN="1d"
PORT=5000
NODE_ENV="production"
```

### Frontend (`client/.env.local`)

```env
NEXT_PUBLIC_API_URL="https://your-api-domain.com/api"
```

## Projeyi Build Etme

### Backend

```bash
cd server
npm ci
npm run build
npm run start
```

### Frontend

```bash
cd client
npm ci
npm run build
npm run start
```

## Production Onerileri

- `JWT_SECRET` icin guclu bir deger kullanin.
- Herkese acik CORS yerine izin verilen origin listesini tanimlayin.
- Production ortaminda HTTPS kullanin.
- `server/logs/` altindaki loglari izleyin.
- Veritabani icin yedekleme stratejisi belirleyin.

## GitHub Wiki'ye Yayinlama

### Yontem 1: Arayuzden (En Hizlisi)

1. GitHub reposunda **Wiki** sekmesini acin.
2. `Home` sayfasini olusturup `wiki/Home.md` icerigini yapistirin.
3. Diger sayfalari su adlarla olusturun:
   - `Getting-Started`
   - `Architecture`
   - `Backend-API`
   - `Database-Schema`
   - `Deployment-and-Environment`
   - `Contributing`

### Yontem 2: Git ile

```bash
git clone https://github.com/<org>/<repo>.wiki.git
cd <repo>.wiki
# Bu projedeki wiki/ klasoru icerigini buraya kopyalayin
# Home.md dosyasinin bulundugundan emin olun

git add .
git commit -m "Add initial project wiki"
git push
```
