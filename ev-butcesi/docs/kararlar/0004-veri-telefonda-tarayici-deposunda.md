# 0004 · Veri telefonda, tarayıcı deposunda

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** I-017, I-018, I-019, I-023, I-024, R-005, R-011, R-013, R-034

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Kayıtlar yalnız telefonda durmalı (I-018) ve internetsiz eksiksiz çalışmalı (I-017). Platform tarayıcı uygulaması olduğu için veri tarayıcının depolama alanında tutulacak (K-0001). Ay toplamları kuruşu kuruşuna doğru çıkmalı (I-019). Yedek, anahtarı, adı ve adresi içermemeli (I-023). Kullanıcı 2026-12-06'da şunu kararlaştırdı: geri yüklemede ad ve adres korunur (I-024).

## Karar
1. Defter (kayıtlar, kalemler, kategoriler) tarayıcının yerel veritabanında tutulur (P-02).
2. Tutarlar kuruş cinsinden tamsayı olarak saklanır ve hesaplanır. Ondalıklı sayı yuvarlama hatası olmaz (I-019, I-020).
3. Anahtar, ad ve adres defterden ayrı bir depoda durur (P-03). Yedek yalnız defteri kapsar. Geri yükleme yalnız defteri değiştirir; anahtar, ad ve adres korunur (I-023, I-024).
4. Geri yükleme (P-06):
   - Önce dosyanın tamamı okunur ve doğrulanır.
   - Değişim tek seferde, ya hep ya hiç yapılır.
   - Bozuk ya da yanlış dosyada telefondaki kayıtlar hiç değişmez (R-005).
5. Uygulama tarayıcıdan kalıcı depolama izni ister (R-034).
6. **Doğrulanamadı** (kullanıcı kararıyla kontrol edilmedi, 2026-12-06):
   - Tarayıcı bu veriyi kendiliğinden silebilir mi (uzun süre açılmayınca ya da yer azalınca)? (R-034)
   - Telefonun bulut yedeği bu veriyi kopyalar mı? (R-013)
   İkisi de kontrol adımında (8) iki telefonda sınanır. R-013 ve R-034 o zamana kadar "Ertele" durumundadır (kullanıcı kararı, 2026-12-06); kararları sınama sonucuna göre verilir.

## Alternatifler
- **Tarayıcının basit anahtar-değer deposu:** İşlemler ya hep ya hiç yapılamaz (R-005) ve boyut sınırı dardır.
- **Tutarları ondalıklı sayı olarak tutmak:** Kuruş farkları çıkabilir; I-019'daki "kuruşu kuruşuna" ölçütü riske girer.
- **Ad ve adresi de yedeğe koymak:** I-023 ile çelişir.

## Sonuçlar
- I-017, I-018, I-019, I-023, I-024 için veri temeli kurulur.
- R-005 ve R-011 çözülür (geri yükleme ad ve adresi silmez).
- R-013'ün eski önlemi ("Android'de uygulama verisi otomatik yedekten hariç tutulur") tarayıcı uygulamasında uygulanamaz. Önlem "doğrulanamadı; telefonda sınanır" olarak değişir ve karar sınamaya kadar "Ertele" olur.
- R-034: veri kaybı riski yedekle karşılanır. Tarayıcının veriyi silme davranışı bilinmediği için yedeğin önemi artar. Karar sınamaya kadar "Ertele" olur.
