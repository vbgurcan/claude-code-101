# 0005 · Anahtar tarayıcıda şifreli saklanır

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** R-001, I-013, I-018, I-023

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
R-001'in önlemi "anahtar işletim sisteminin güvenli anahtar deposunda tutulur" diyordu. Tarayıcıdan açılan bir uygulama bu depoya erişemiyor (K-0001). Google da anahtarın tarayıcı kodunda açık tutulmamasını öneriyor (`aistudio.google.com/docs/api-key`, 2026-12-06; K-0002). Bizim durumumuzda anahtar kodun içinde değil; kullanıcının kendi telefonunda, kullanıcının kendi anahtarı olarak duruyor (I-013). Kullanıcı 2026-12-06'da aşağıdaki önlemi kabul etti.

## Karar
1. Anahtar, tarayıcının depolama alanında (P-03) şifreli tutulur.
2. Şifreyi çözen anahtar, tarayıcının şifreleme özelliğiyle dışarı okunamayacak biçimde oluşturulur.
3. Anahtar log'a, hata mesajına ve yedeğe yazılmaz (R-001, I-023, R-015).
4. Anahtar girildikten sonra ekranda maskeli gösterilir.
5. Anahtar yalnız belge okuma servisine, kimlik doğrulama için gönderilir (I-018). Bu sınır tarayıcı güvenlik politikasıyla da zorlanır (K-0009).
6. Bunlar testle doğrulanır.

## Alternatifler
- **İşletim sisteminin güvenli deposu:** Tarayıcı uygulamasında kullanılamıyor.
- **Anahtarı hiç saklamamak, her seferinde girdirmek:** I-013'teki "anahtar telefonda saklanır" ölçütüyle çelişir.
- **Anahtarı düz metin saklamak:** R-001'deki sızıntı riskini artırır.

## Sonuçlar
- R-001 "Çöz" olarak kalır; önlem tarayıcıya uygun hale gelir. Eski önlem değişiklik geçmişinde durur.
- **Bu önlem işletim sistemi deposundan zayıftır.** Uygulamanın kendi koduna zararlı bir kod karışırsa anahtar okunabilir. Bu yüzden dış kaynaktan kod yüklenmez ve yayın hesabı korunur (K-0009, R-002, R-036).
- R-003'teki "anahtar güvenli depodadır" ifadesi buna göre güncellenir.
