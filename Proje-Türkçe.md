Web Uygulaması İşlevsel Gereksinimleri
Genel Özellikler
Kullanıcı Kayıt ve Giriş Sistemi
Kullanıcılar (worker, foreman, admin) kayıt olabilmeli.
Kullanıcılar email ve şifre ile giriş yapabilmeli.
JWT (JSON Web Token) kullanarak oturum yönetimi yapılmalı.
Şifre unutma ve sıfırlama işlemleri.
Roller ve Yetkilendirme
Admin

Tüm kullanıcıları görüntüleyebilme ve yönetebilme.
Yeni kullanıcılar ekleyebilme ve var olan kullanıcıları silebilme.
Kullanıcı rollerini (worker, foreman) belirleyebilme ve değiştirebilme.
Kullanıcı kayıtlarını onaylama veya reddetme.
İşçilerin giriş ve çıkış saatlerini görüntüleyebilme.
QR kod oluşturma ve yönetme.
Foreman

İşçilerin giriş ve çıkışlarını takip edebilme.
İşyerine özgü QR kodları oluşturabilme.
QR kodun oluşturulduğu tarih, lokasyon ve oluşturulma bilgilerini görüntüleyebilme.
Worker

Kendi profillerini görüntüleyebilme ve güncelleyebilme.
Foreman tarafından oluşturulan QR kodları tarayarak işe başlayabilme ve işten çıkabilme.
Kendi giriş ve çıkış saatlerini görüntüleyebilme.
Kullanıcı İşlemleri
Kullanıcı Kayıt ve Onay

İşçiler ve formenler kayıt olabilmeli.
Yeni kayıt olan kullanıcıların admin onayı gerekmeli.
Kayıtlı kullanıcıların admin tarafından onaylanması veya reddedilmesi.
Kullanıcı bilgilerinin güncellenmesi ve düzenlenmesi.
Giriş ve Çıkış İşlemleri

İşçiler QR kod tarayarak işe giriş yapabilmeli.
İşçiler QR kod tarayarak işten çıkış yapabilmeli.
Giriş ve çıkış saatlerinin veritabanında saklanması.
QR Kod İşlemleri

Foreman, işyerine özgü QR kodları oluşturabilmeli.
QR kodlar şantiye adı, lokasyon ve oluşturulma tarihi bilgilerini içermeli.
QR kodlar işçilere gönderilebilmeli veya görüntülenebilmeli.
Veritabanı İşlemleri
Veritabanı Yapısı ve İşlemleri
MongoDB kullanarak kullanıcı ve giriş-çıkış kayıtlarının saklanması.
Kullanıcı bilgileri, roller ve giriş-çıkış zamanlarının ayrı koleksiyonlarda tutulması.
Veritabanı işlemlerinde güvenlik ve doğrulama sağlanması.
Kullanıcı Arayüzü
Ana Sayfa

Hoşgeldiniz mesajı ve uygulama hakkında bilgi.
Kayıt ve giriş seçenekleri.
Kullanıcı Panelleri

Admin paneli:
Kullanıcı listesi, onay bekleyen kullanıcılar ve kullanıcı yönetimi.
Kontrol listesi hazırlama,
İşçilerin giriş-çıkış kayıtları.
QR kod oluşturma ve yönetme.
Foreman paneli:
İşçilerin giriş-çıkış durumları.
QR kod oluşturma.
Kontrol listesi hazırlama,
Kontrol listesi onay/yapilacak-islemde-
Worker paneli:
Kendi giriş-çıkış kayıtları.
QR kod tarama ve işe başlama/bitirme.
Giriş ve Kayıt Sayfaları

Kullanıcıların email ve şifre ile kayıt ve giriş yapabilmesi.
Şifre sıfırlama işlemleri.
Teknik Özellikler
Teknik Gereksinimler
Backend: Java/Vaadin/Javascript
Frontend: Vaadin GUI/ IOS ve Android e uygun dernecek
JWT kullanarak güvenli oturum yönetimi.
Veritabanı işlemleri için PostgreSQL
Ek Özellikler
Gelişmiş Güvenlik

Kullanıcı şifrelerinin hashlenmesi.
JWT kullanarak oturum yönetimi ve yetkilendirme.
Giriş ve çıkış işlemlerinin güvenli şekilde saklanması.
Performans ve Ölçeklenebilirlik

API isteklerinin optimize edilmesi.
Veritabanı sorgularının performanslı şekilde yapılması.
