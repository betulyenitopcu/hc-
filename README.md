# HCI E-Commerce Web Sitesi

HCI (Human-Computer Interaction) prensipleriyle tasarlanmış modern bir e-ticaret web sitesi. Wehkamp.nl benzeri yapıda, Türkçe dil desteği ve kullanıcı girişi özellikleri ile geliştirilmiştir.

## 🎯 Uygulanan HCI Prensipleri

### 1. **Visibility (Görünürlük)**
- Sepet durumu header'da her zaman görünür
- Ürün fiyatları ve indirimler net şekilde gösterilir
- Filtreler ve sıralama seçenekleri erişilebilir
- Stok durumu açıkça belirtilir

### 2. **Feedback (Geri Bildirim)**
- Sepete ekleme işlemleri anında geri bildirim verir
- Miktar değişiklikleri anında yansır
- Hover efektleri ve animasyonlar kullanıcı eylemlerini onaylar
- Başarılı işlemler için görsel geri bildirimler

### 3. **Constraints (Kısıtlamalar)**
- Miktar seçimi mantıklı aralıklarda (1-10)
- Fiyat filtreleri mantıklı sınırlar içinde
- Stokta olmayan ürünler için satın alma engellenir

### 4. **Mapping (Eşleme)**
- Sıralama seçenekleri mantıklı ve anlaşılır
- Kategori filtreleri net kategorilere ayrılmış
- Navigasyon mantıklı ve sezgisel

### 5. **Consistency (Tutarlılık)**
- Tüm sayfalarda aynı header ve navigasyon
- Buton stilleri ve renkler tutarlı
- Tipografi ve spacing tutarlı

### 6. **Affordance (Kullanılabilirlik)**
- Tıklanabilir öğeler görsel olarak belirgin
- Butonlar hover efektleri ile tıklanabilir olduğunu gösterir
- Ürün kartları tıklanabilir olduğunu gösterir

### 7. **Error Prevention (Hata Önleme)**
- Stokta olmayan ürünler için satın alma engellenir
- Miktar seçimi sınırlı aralıkta
- Boş sepet durumu ele alınır

### 8. **Recognition vs Recall (Tanıma vs Hatırlama)**
- Sepet içeriği localStorage'da saklanır (kullanıcı verilerini hatırlar)
- Yıldız rating sistemi tanınabilir
- Görsel ipuçları ile kullanıcı hatırlamak zorunda kalmaz

## 🚀 Kurulum

```bash
# Bağımlılıkları yükle
npm install

# Geliştirme sunucusunu başlat
npm run dev

# Production build
npm run build
```

## 📁 Proje Yapısı

```
src/
├── components/       # Yeniden kullanılabilir bileşenler
│   ├── Header.jsx
│   └── ProductCard.jsx
├── pages/           # Sayfa bileşenleri
│   ├── HomePage.jsx
│   ├── ProductDetail.jsx
│   ├── Cart.jsx
│   ├── Login.jsx
│   ├── Register.jsx
│   ├── Profile.jsx
│   └── Favorites.jsx
├── context/         # React Context
│   ├── CartContext.jsx
│   ├── AuthContext.jsx
│   └── FavoritesContext.jsx
├── data/           # Mock veriler
│   └── products.js
├── App.jsx         # Ana uygulama
└── main.jsx        # Giriş noktası
```

## 🎨 Özellikler

- ✅ **Kullanıcı Girişi/Kayıt Sistemi** - Demo hesaplarla giriş yapabilme
- ✅ **Kullanıcı Profili** - Hesap bilgileri ve yönetimi
- ✅ **Favoriler** - Beğenilen ürünleri kaydetme
- ✅ **Kategori Menüsü** - Wehkamp benzeri kategori navigasyonu
- ✅ **Responsive tasarım** - Mobil uyumlu
- ✅ **Ürün listeleme ve filtreleme** - Kategori ve fiyat filtreleri
- ✅ **Ürün detay sayfası** - Detaylı ürün bilgileri
- ✅ **Sepet yönetimi** - LocalStorage ile kalıcı sepet
- ✅ **Modern ve temiz UI/UX** - Wehkamp benzeri tasarım
- ✅ **Erişilebilirlik özellikleri** - Focus states, ARIA labels

## 🛠️ Kullanılan Teknolojiler

- React 18
- React Router DOM
- Tailwind CSS
- Vite
- Lucide React (İkonlar)

## 📝 Notlar

- Bu proje frontend odaklıdır, backend entegrasyonu yoktur
- Ürün verileri mock data olarak sağlanmıştır
- Sepet ve favoriler localStorage'da saklanır
- Kullanıcı girişi demo amaçlıdır (gerçek API yok)
- Ödeme işlemi demo amaçlıdır

## 🔐 Demo Hesaplar

Giriş yapmak için aşağıdaki demo hesapları kullanabilirsiniz:

- **E-posta:** demo@example.com / **Şifre:** demo123
- **E-posta:** test@test.com / **Şifre:** test123

Veya yeni bir hesap oluşturabilirsiniz (şifre en az 6 karakter olmalıdır).

