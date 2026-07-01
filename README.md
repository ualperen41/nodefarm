# 🌽 Node Farm 🥑

Node.js'in yerleşik (built-in) modülleri kullanılarak geliştirilmiş, herhangi bir framework içermeyen basit bir çiftlik/market ürünleri API'si. Ürün listesini kart görünümünde sunar ve her ürün için ayrı bir detay sayfası oluşturur.

## 🖼️ Ekran Görüntüleri

![](./nodefarm.gif)


## 📋 Özellikler

- Framework kullanılmadan (sadece `http`, `fs`, `url` modülleri ile) çalışan sunucu
- JSON veri dosyasından ürün bilgilerinin okunması
- HTML şablonlarına dinamik veri yerleştirme (template engine mantığı)
- Ürün listesi (kart görünümü) ve ürün detay sayfası
- Organik/organik olmayan ürün ayrımı

## 🛠️ Kullanılan Teknolojiler

- Node.js
- `http` modülü — sunucu oluşturmak için
- `fs` modülü — dosya okuma işlemleri için
- `url` modülü — gelen isteklerin path ve query parametrelerini ayrıştırmak için

## 📁 Proje Yapısı

```
node-farm/
├── dev-data/
│   └── data.json          # Ürün verileri
├── templates/
│   ├── overview.html      # Ürün listesi şablonu
│   ├── card.html          # Tekil ürün kartı şablonu
│   └── product.html       # Ürün detay sayfası şablonu
├── utils/
│   └── replaceTemplate.js # Şablon içindeki placeholder'ları veriyle değiştiren yardımcı fonksiyon
├── index.js                # Sunucu ve route mantığı
└── README.md
```

## 🚀 Kurulum

```bash
# Depoyu klonlayın
git clone https://github.com/kullanici-adi/node-farm.git

# Proje klasörüne girin
cd node-farm

# Sunucuyu başlatın
node index.js
```

Sunucu ayağa kalktığında terminalde şu mesajı göreceksiniz:

```
API 3000. portta çalışmaya başladı
```

Tarayıcınızdan `http://127.0.0.1:3000` adresine giderek projeyi görüntüleyebilirsiniz.

## 🔗 Endpoint'ler

| Method | Endpoint         | Açıklama                                    |
|--------|------------------|----------------------------------------------|
| GET    | `/urunler`       | Tüm ürünleri kart görünümünde listeler       |
| GET    | `/urun?id={id}`  | Belirtilen `id`'ye sahip ürünün detayını gösterir |

**Örnek:**

```
GET http://127.0.0.1:3000/urun?id=1
```

## 📦 Örnek Ürün Verisi

```json
{
    "id": 1,
    "productName": "Taze Havuç",
    "image": "🥕",
    "from": "Fransa",
    "nutrients": "B Vitamini, K Vitamini",
    "quantity": "20 🥕",
    "price": "20.00",
    "organic": true,
    "description": "blablablaasdsadasdasdasd"
}
```





## 🧩 Nasıl Çalışır?

1. Sunucu başlatıldığında `data.json` dosyasındaki ürün verileri belleğe okunur.
2. `/urunler` isteği geldiğinde, her ürün için `card.html` şablonu `replaceTemplate` fonksiyonu ile doldurulur ve `overview.html` içerisine yerleştirilir.
3. `/urun?id=` isteği geldiğinde, ilgili ürün `id` değerine göre bulunur ve `product.html` şablonu bu ürünün bilgileriyle doldurularak döndürülür.
4. Ürün organik değilse, kart/detay şablonundaki `not-organic` class'ı eklenerek görsel olarak farklılaştırılır.

## 📝 Geliştirilebilecek Noktalar

- [ ] Express.js gibi bir framework'e geçiş
- [ ] Statik dosyalar (CSS/resim) için ayrı bir route/middleware
- [ ] Hata yönetimi (404 sayfası, geçersiz id kontrolü)
- [ ] Veritabanı entegrasyonu (JSON dosyası yerine)

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir ve [MIT](https://opensource.org/licenses/MIT) lisansı ile paylaşılabilir.