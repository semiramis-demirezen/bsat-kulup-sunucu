# BSAT - Kulüp Sunucusu

## Proje Bilgileri

- Öğrenci: Semiramis Demirezen
- Port: 8027
- İşletim sistemi: Ubuntu

## Adım 0 - Depo Hazırlığı

GitHub üzerinde herkese açık bir depo oluşturdum.
SSH bağlantısı ile depoyu bilgisayarıma indirdim.

## Adım 1 - Makineyi Tanıma

free, df, nproc ve ip komutları ile bilgisayarın
bellek, disk, işlemci ve ağ bilgilerini inceledim.
Çıktıları kanitlar/1-makine.txt dosyasına kaydettim.

## Adım 2 - Kulüp Klasörü

groupadd komutu ile kulup grubunu oluşturdum.
usermod komutu ile kendi kullanıcımı gruba ekledim.
/srv/kulup klasörünü oluşturdum.
chown ile klasörün sahibini ve grubunu değiştirdim.
chmod ile klasörün izinlerini 775 olarak ayarladım.
Sonuçları kanitlar/2-klasor.txt dosyasına kaydettim.

## Adım 3 - Web Sunucusu

apt komutu ile Nginx web sunucusunu kurdum.
systemctl ile servisin çalışma durumunu kontrol ettim.
Nginx ayar dosyasında portu 8027, sayfa dizinini
/srv/kulup olarak değiştirdim.
nginx -t komutu ile ayarları test ettim.
Servisi yeniden başlattım ve otomatik başlatmayı etkinleştirdim.
Servis durumunu ve ayar dosyasını kanitlar klasörüne kaydettim.

## Adım 4 - Duyuru Betiği ve Cron

duyurular.txt dosyasında kulüp duyurularını oluşturdum.
Bash betiği ile duyuru sayısını ve güncelleme tarihini
alarak HTML sayfası oluşturdum.
chmod ile betiğe çalıştırma izni verdim.
Cron ile betiğin her 5 dakikada bir çalışmasını sağladım.
Yeni bir duyuru ekleyerek otomatik güncellemeyi test ettim.
Sonuçları kanitlar/4-cron.txt dosyasına kaydettim.

## Adım 5 - Ağ Kontrolü

ss ve grep komutları ile sunucunun 8027 numaralı
TCP portunu dinlediğini kontrol ettim.
curl komutu ile HTTP 200 OK yanıtını aldım.
Kulüp sayfasını tarayıcıda açarak duyuruları kontrol ettim.
Sonuçları kanitlar/5-ag.txt dosyasına kaydettim.

## Adım 6 - Sistem Günlükleri

journalctl komutu ile Nginx servisinin son 5 günlük
kaydını inceledim.
tail komutu ile erişim günlüğünün son 5 satırını aldım.
IP adreslerini, istek yöntemlerini, tarihleri ve
HTTP yanıt kodlarını kontrol ettim.
Sonuçları kanitlar/6-gunluk.txt dosyasına kaydettim.

## Adım 7 - Yedekleme

Ev dizinimde yedek klasörünü oluşturdum.
tar komutu ile /srv/kulup klasörünü sıkıştırılmış
ve tarihli bir arşiv olarak yedekledim.
date komutu ile arşivin adını otomatik oluşturdum.
Arşivin içeriğini çıkarmadan kontrol ettim.
Sonuçları kanitlar/7-yedek.txt dosyasına kaydettim.

## Yapay Zekâ Kullanımı

Komutların kullanımını öğrenmek, betikteki eksik kısımları tamamlamak,
karşılaştığım hataları çözmek ve terminal çıktılarını yorumlamak için 
ChatGPT'den destek aldım. Kurulumları, dosya düzenlemelerini, komutların 
uygulanmasını ve GitHub işlemlerini kendi bilgisayarımda gerçekleştirdim. 
Her adımda kullandığım komutların ne işe yaradığını öğrenmeye ve elde ettiğim  
sonuçları anlamaya çalıştım.
