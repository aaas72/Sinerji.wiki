# Arka Uç API Referansı

Bu bölüm, danışman hocamızın sistemin dışa açılan servis sözleşmesini doğrudan inceleyebilmesi amacıyla hazırlanmıştır.

Temel adres:

```text
http://localhost:5000/api
```

Kimlik doğrulama başlığı:

```http
Authorization: Bearer <token>
```

## Sağlık Kontrolü

- GET /health
	- api öneki olmadan çalışır
	- uygulama ve veritabanı bağlantı durumunu döndürür

## Kimlik Doğrulama Servisleri

- POST /api/auth/register
- POST /api/auth/login

## Öğrenci Servisleri

Bu grup token ile korunur.

- GET /api/students/task/:taskId/matches (Company rolü)
- GET /api/students/me (Student rolü)
- GET /api/students/me/stats (Student rolü)
- PATCH /api/students/me (Student rolü)
- POST /api/students/skills (Student rolü)
- DELETE /api/students/skills/:skillId (Student rolü)

## Şirket Servisleri

Bu grup token ile korunur.

- GET /api/companies/me (Company rolü)
- GET /api/companies/me/stats (Company rolü)
- PATCH /api/companies/me (Company rolü)
- GET /api/companies/:id (giriş yapmış kullanıcı)

## Görev Servisleri

Bu grup token ile korunur.

- GET /api/tasks/recommended (Student rolü)
- GET /api/tasks
- GET /api/tasks/:taskId
- GET /api/tasks/company/my-tasks (Company rolü)
- GET /api/tasks/company/:companyId
- POST /api/tasks (Company rolü)
- PATCH /api/tasks/:taskId (Company rolü)
- DELETE /api/tasks/:taskId (Company rolü)

## Başvuru Servisleri

Bu grup token ile korunur.

- POST /api/submissions/task/:taskId (Student rolü)
- GET /api/submissions/my (Student rolü)
- GET /api/submissions/task/:taskId (Company rolü)
- GET /api/submissions/:id (kimliği doğrulanmış kullanıcı)
- PATCH /api/submissions/:id (Company rolü)

## Değerlendirme Servisleri

Bu grup token ile korunur.

- POST /api/reviews/submission/:submissionId (Company rolü)
- GET /api/reviews/submission/:submissionId (kimliği doğrulanmış kullanıcı)

## Tavsiye Servisleri

Bu grup token ile korunur.

- POST /api/recommendations (Company rolü)
- GET /api/recommendations/student/:studentId (kimliği doğrulanmış kullanıcı)

## Beceri ve Rozet Servisleri

- GET /api/skills
- GET /api/badges

## Postman Koleksiyonu

Test amaçlı hazır koleksiyon dosyası:

- server/docs/postman_collection.json
