# 0009 · Ağ sınırı ve ücretsiz statik yayın

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** I-018, R-002, R-008, R-036, R-001

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Tarayıcı uygulamasının kod dosyaları bir HTTPS adresinden yüklenmek zorunda (K-0001). 00-amac.md'ye göre sunucu işletmiyoruz ve kullanıcıların kayıtlarını ya da anahtarlarını tutmuyoruz. Dışarı yalnız belge okuma servisine veri çıkmalı (I-018). Bir kütüphane veriyi dışarı gönderebilir (R-002). Kullanıcı 2026-12-06'da ücretsiz statik yayını seçti ve hesap güvenliğinin çalışma kuralı olmasını kabul etti; R-036'yı ve iki adımlı doğrulamayı onayladı.

## Karar
1. Kod dosyaları ücretsiz bir statik yayın hizmetinden sunulur. Orada yalnız kod durur; kayıt, anahtar, ad ya da adres durmaz. Hizmetin adı ve koşulları 6. adımda seçilip resmî sayfasından tarihiyle kontrol edilir.
2. Uygulamanın bütün dosyaları (kütüphaneler ve metin tanıma dil verisi dahil) uygulamayla birlikte yayınlanır. Çalışırken dış kaynaktan (CDN) dosya yüklenmez.
3. Tarayıcı güvenlik politikası (CSP), uygulamanın yalnız Gemini API adresine bağlanmasına izin verir. Başka bir adrese istek tarayıcı tarafından engellenir (I-018, R-002).
4. Analitik, çökme raporu ve reklam kütüphanesi yoktur (R-002; 04-kurallar çalışma kuralı 6).
5. Yayın hesabına yalnız kullanıcı erişir; Claude yayınlamaz. Hesapta iki adımlı doğrulama açıktır (R-036; 04-kurallar çalışma kuralı 9).
6. `ozel/` ve `girdiler/` depo dışında kalır (`.gitignore:2-5`). Paylaşmadan önce `guvenlik-denetcisi` çalıştırılır (R-008).

## Alternatifler
- **Kendi sunucumuz:** 00-amac.md ile çelişir.
- **Dosyaları kullanıcının bilgisayarından sunmak:** Telefonun her yerden HTTPS ile erişebileceği bir adres olmazdı.
- **Kütüphaneleri dış kaynaktan (CDN) yüklemek:** Dışarıya ek bağlantı açar (I-018) ve dışarıdan değiştirilmiş kodun anahtarı okumasına yol açabilir (K-0005).

## Sonuçlar
- R-002 ve R-008 için yapı karşılığı oluşur. Ağ trafiğinin yalnız Gemini adresine gittiği bitti tanımında kontrol edilir.
- Yeni risk R-036 (yayın hesabının ele geçirilmesi) çözülür. Kalan risk: hesap yine de ele geçirilirse kod değiştirilip anahtar ve kayıtlar okunabilir; K-0005'teki zayıflık budur.
- Yayın hizmetinin koşulları henüz kontrol edilmedi (6. adım).
