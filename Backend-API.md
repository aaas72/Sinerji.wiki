# API Referansi (Backend)

Base URL:

```text
http://localhost:5000/api
```

Kimlik dogrulama:

```http
Authorization: Bearer <token>
```

## Health

- `GET /health` (`/api` disinda) uygulama ve veritabani sagligini kontrol eder.

## Auth

- `POST /api/auth/register`
- `POST /api/auth/login`

## Students

(Tum endpointler token ile korunur)

- `GET /api/students/task/:taskId/matches` (Company)
- `GET /api/students/me` (Student)
- `GET /api/students/me/stats` (Student)
- `PATCH /api/students/me` (Student)
- `POST /api/students/skills` (Student)
- `DELETE /api/students/skills/:skillId` (Student)

## Companies

(Tum endpointler token ile korunur)

- `GET /api/companies/me` (Company)
- `GET /api/companies/me/stats` (Company)
- `PATCH /api/companies/me` (Company)
- `GET /api/companies/:id` (Giris yapmis kullanici)

## Tasks

(Tum endpointler token ile korunur)

- `GET /api/tasks/recommended` (Student)
- `GET /api/tasks`
- `GET /api/tasks/:taskId`
- `GET /api/tasks/company/my-tasks` (Company)
- `GET /api/tasks/company/:companyId`
- `POST /api/tasks` (Company)
- `PATCH /api/tasks/:taskId` (Company)
- `DELETE /api/tasks/:taskId` (Company)

## Submissions

(Tum endpointler token ile korunur)

- `POST /api/submissions/task/:taskId` (Student)
- `GET /api/submissions/my` (Student)
- `GET /api/submissions/task/:taskId` (Company)
- `GET /api/submissions/:id` (Authenticated)
- `PATCH /api/submissions/:id` (Company)

## Reviews

(Tum endpointler token ile korunur)

- `POST /api/reviews/submission/:submissionId` (Company)
- `GET /api/reviews/submission/:submissionId` (Authenticated)

## Recommendations

(Tum endpointler token ile korunur)

- `POST /api/recommendations` (Company)
- `GET /api/recommendations/student/:studentId` (Authenticated)

## Skills

- `GET /api/skills`

## Badges

- `GET /api/badges`

## Postman

Hazir collection dosyasi:

- `server/docs/postman_collection.json`

Bu dosyayi Postman'a import ederek endpointleri hizli test edebilirsiniz.
