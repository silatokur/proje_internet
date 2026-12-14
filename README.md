# Kampüs OBS - Öğrenci Yönetim Sistemi

Kampüs OBS, PHP ve MySQL kullanarak geliştirdiğim bir öğrenci yönetim sistemidir. Öğrenci ekleme, listeleme, arama, güncelleme ve silme gibi temel işlemlerin yapılabildiği bir web uygulamasıdır.

## Özellikler

* Yönetici giriş sistemi
* Yeni öğrenci kaydı ekleme
* Öğrencileri listeleme
* Öğrenci numarasına göre arama
* Öğrenci bilgilerini güncelleme
* Öğrenci kaydı silme
* Silme işlemi öncesinde onay penceresi
* Bölüm seçimi ve "Diğer" seçeneği
* Toplam öğrenci ve bölüm sayısını gösterme

## Kullanılan Teknolojiler

* PHP
* MySQL
* HTML5
* CSS3
* JavaScript
* XAMPP
* phpMyAdmin

## Ekran Görüntüleri

### Ana Sayfa
![Ana Sayfa](screenshots/anasayfa.png)

### Yönetici Girişi
![Giriş Yap](screenshots/giris.png)

### Öğrenci Listesi
![Öğrenci Listesi](screenshots/ogrenci_liste.png)

### Öğrenci Ekleme
![Öğrenci Ekle](screenshots/ogrenci_ekle.png)

## Proje Klasör Yapısı

```text
proje_internet/
├── screenshots/
│   ├── anasayfa.png
│   ├── giris.png
│   ├── ogrenci_ekle.png
│   └── ogrenci_liste.png
├── db.php
├── ekle.php
├── guncelle.php
├── index.php
├── liste.php
├── login.php
├── okul.png
├── okul.sql
├── README.md
├── sil.php
└── style.css
```

## Kurulum

Projeyi çalıştırmak için XAMPP kullanabilirsiniz.

1. Proje klasörünü XAMPP içerisindeki `htdocs` klasörüne atın:
   `C:/xampp/htdocs/proje_internet`

2. XAMPP üzerinden Apache ve MySQL'i başlatın.

3. phpMyAdmin'i açarak `okul` adında bir veritabanı oluşturun.

4. `okul` veritabanını seçip **İçe Aktar (Import)** sekmesinden proje klasöründeki `okul.sql` dosyasını yükleyin. `students` ve `kullanicilar` tabloları otomatik olarak oluşturulur.

5. `db.php` dosyasındaki veritabanı bağlantı bilgilerini kontrol edin.

6. Tarayıcıdan aşağıdaki adrese gidin:
   `http://localhost/proje_internet`

## Veritabanı

Projede `okul` isimli MySQL veritabanı kullanılmaktadır.

* **students:** Öğrenci adı, soyadı, numarası ve bölüm bilgilerini tutar.
* **kullanicilar:** Yönetici girişinde kullanılan kullanıcı adı ve şifre bilgilerini tutar.

## Geliştirici

**Meryem Sıla Tokur**
[GitHub](https://github.com/silatokur) • [LinkedIn](https://www.linkedin.com/in/meryem-s%C4%B1la-tokur-911570449/)
