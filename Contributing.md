# Katkı ve Geliştirme Süreci

Bu bölüm, projeye yapılacak katkıların akademik kaliteyi koruyacak şekilde nasıl ilerletileceğini tanımlar.

## Önerilen Geliştirme Akışı

1. main dalından yeni bir çalışma dalı oluşturun.
2. Değişiklikleri mantıksal kapsamlara ayırın: arayüz, servis, veritabanı.
3. Yerel ortamda hem ön yüz hem arka uç doğrulaması yapın.
4. Açıklayıcı başlık ve kapsam içeren bir Pull Request açın.

## Kod Kalitesi İlkeleri

- TypeScript tabanlı geliştirme yaklaşımına bağlı kalınır.
- Dosya ve fonksiyon adları anlamlı ve tutarlı olmalıdır.
- Katmanlı mimari korunur; route, controller ve servis sorumlulukları karıştırılmaz.
- Mevcut kod standardı ve proje düzeni bozulmadan ilerlenir.

## Pull Request Öncesi Kontrol

- Arka uç tarafında TypeScript derleme hatası bulunmamalıdır.
- Ön yüz başarıyla derlenmeli ve çalıştırılabilmelidir.
- Yeni eklenen endpointler API referansına işlenmelidir.
- Veri modeli değişiklikleri veritabanı şeması sayfasına yansıtılmalıdır.

## Akademik İzlenebilirlik İçin Öneriler

- Önemli mimari kararlar kısa teknik notlar halinde kayıt altına alınmalıdır.
- Rol tabanlı erişim kararları değiştiğinde ilgili dokümantasyon eş zamanlı güncellenmelidir.
- Yeni modüller için temel doğrulama senaryoları ve beklenen çıktılar belirtilmelidir.
