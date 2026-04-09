# Go Book API

Bu proje, Go dilinde yazılmış basit bir REST API sunucusudur. Kitapları yönetmek için SQLite veritabanı kullanır.

## Özellikler

- Kitapları listele: GET /books (sayfalama, sıralama, arama ile)
- Tek kitap getir: GET /books/{id}
- Yeni kitap ekle: POST /books (JSON body ile, doğrulama ile)
- Kitap güncelle: PUT /books?id={id} (JSON body ile)
- Kitap sil: DELETE /books?id={id}
- Yayın tarihi desteği
- CORS desteği
- Veriler SQLite veritabanında kalıcı olarak saklanır

## Kurulum ve Çalıştırma

1. Go'yu yükleyin (1.21 veya üzeri).
2. Projeyi klonlayın veya indirin.
3. Terminalde proje dizinine gidin.
4. Bağımlılıkları yükleyin: `go mod tidy`
5. `go run main.go` komutunu çalıştırın.
6. Tarayıcıda http://localhost:8080/books adresine gidin.

Veritabanı otomatik olarak `books.db` dosyası olarak oluşturulur.

## API Kullanımı

### Kitapları Listele
```
GET /books?page=1&limit=10&sort=title&order=asc&search=kitap
```

### Tek Kitap Getir
```
GET /books/1
```

### Yeni Kitap Ekle
```
POST /books
Content-Type: application/json

{
  "title": "Kitap Adı",
  "author": "Yazar Adı",
  "published_date": "2023-01-01"
}
```

### Kitap Güncelle
```
PUT /books?id=1
Content-Type: application/json

{
  "title": "Yeni Kitap Adı",
  "author": "Yeni Yazar Adı",
  "published_date": "2023-01-01"
}
```

### Kitap Sil
```
DELETE /books?id=1
```

**Parametreler:**
- `page`: Sayfa numarası (varsayılan 1)
- `limit`: Sayfa başına öğe sayısı (varsayılan 10, max 100)
- `sort`: Sıralama alanı (id, title, author, published_date)
- `order`: Sıralama yönü (asc, desc)
- `search`: Arama sorgusu (başlık veya yazara göre)

## GitHub

Bu proje GitHub'da paylaşılabilir. Daha fazla özellik eklemek için katkıda bulunabilirsiniz!