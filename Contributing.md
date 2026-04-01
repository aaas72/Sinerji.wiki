# Projeye Katki

## Onerilen Workflow

1. `main` dalindan yeni bir branch olusturun.
2. Degisiklikleri mantiksal olarak ayirin (UI / API / DB).
3. Yerel ortamda test edin (Client + Server).
4. Acik ve net aciklamali bir Pull Request olusturun.

## Kod Standartlari

- TypeScript odakli gelistirme.
- Anlasilir dosya ve fonksiyon isimleri.
- Katmanli mimariyi bozmama (Route/Controller/Service).
- Projedeki mevcut yapi ve stil ile tutarlilik.

## PR Oncesi Kontrol Listesi

- Backend TypeScript hatasi vermeden calisiyor.
- Frontend build aliyor ve yerelde aciliyor.
- Yeni endpointler `Backend-API` sayfasinda dokumante edildi.
- Prisma degisiklikleri `Database-Schema` sayfasina eklendi.

## Dokumantasyon Icin Gelecek Iyilestirmeler

- Auth ve submission akislari icin sequence diagram ekleme.
- RBAC matrix bolumu ekleme.
- Her endpoint icin detayli request/response ornekleri ekleme.
