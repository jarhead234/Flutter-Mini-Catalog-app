## Mini Katalog Uygulaması

Bu proje, Flutter günlük eğitiminde verilen **“Mini Katalog Uygulaması”** yönergesine göre hazırlanmıştır.

### Proje Hakkında

- **Ana sayfa**: Ürün listesi, arama alanı ve kategori filtreleri
- **Ürün detay ekranı**: Seçilen ürünün görseli, adı, fiyatı ve açıklaması
- **Basit sepet simülasyonu**: Detay ekranındaki “Sepete Ekle” butonu ile app bar’daki sepet sayısı artar (state güncelleme)
- **JSON veri kaynağı**: `assets/products.json` dosyasından ürünler okunur

### Klasör Yapısı (Özet)

- `lib/main.dart` – Uygulama girişi, `MaterialApp`, route tanımları
- `lib/models/product.dart` – Ürün veri modeli
- `lib/data/product_repository.dart` – JSON’dan ürünleri okuyan repository
- `lib/data/cart_state.dart` – Basit `ValueNotifier` tabanlı sepet state’i
- `lib/screens/home_screen.dart` – Ürün listesinin ve arama/filtre alanlarının olduğu ana ekran
- `lib/screens/product_detail_screen.dart` – Ürün detayları ve “Sepete Ekle” butonu

### Kurulum ve Çalıştırma

1. Flutter SDK kurulu olduğundan emin olun.
2. Proje klasöründe terminal açın:

```bash
flutter pub get
flutter run
```

### Eğitim Kapsamı ile Uyum

- Stateless / Stateful widget örnekleri
- Sayfalar arası geçiş ve **Navigator** kullanımı
- **Named Route + Route Arguments** ile detay ekranına veri gönderme
- JSON’dan veri okuma ve listeleme
- Basit arama ve filtreleme mantığı
- Basit state güncelleme (sepet sayacı simülasyonu)

