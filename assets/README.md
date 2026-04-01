# Medya Klasörü Yapısı

Bu klasör, Sinerji Wiki içinde kullanılacak görselleri düzenli biçimde saklamak için oluşturulmuştur.

## Önerilen Alt Klasörler

- `assets/architecture/`  
  Sistem mimarisi, bileşen etkileşimi ve akış diyagramları.

- `assets/erd/`  
  Veritabanı şeması ve ER diyagramları.

- `assets/auth/`  
  Kimlik doğrulama, rol kontrolü ve yetkilendirme akışları.

- `assets/matching/`  
  Beceri eşleştirme, skor hesaplama ve karar destek ekranları.

- `assets/uml/use-case/`  
  Kullanıcı rolleri ve sistem kullanım senaryoları.

- `assets/uml/sequence/`  
  İş akışı ve etkileşim sıraları (Sequence Diagram).

## Dosya Adlandırma Kuralı

- Küçük harf kullanın.
- Boşluk yerine kısa çizgi kullanın.
- Açıklayıcı ve kısa adlar tercih edin.

Örnekler:

- `architecture-overview.png`
- `er-diagram.png`
- `auth-flow.png`
- `matching-modal.png`
- `use-case-diagram.png`
- `task-submission-sequence-diagram.png`
- `matching-modal-sequence-diagram.png`

## Wiki İçinde Kullanım Örnekleri

```md
![Sistem Mimarisi](assets/architecture/architecture-overview.png)
```

```html
<img src="assets/erd/er-diagram.png" alt="ER Diyagramı" width="900">
```

```md
![Kullanım Senaryoları](assets/uml/use-case/use-case-diagram.png)
```

```md
![Başvuru Süreci](assets/uml/sequence/task-submission-sequence-diagram.png)
```
