# 0001 · Platform: tarayıcıdan açılıp ana ekrana eklenen uygulama

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** R-033, I-017, I-018

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Telefonun işletim sistemi yazılı değildi (R-033). Varsayım olarak iPhone'da kendi telefona kurmanın ücretli bir geliştirici hesabı gerektirebileceği not edilmişti. Kullanıcı 2026-12-06'da şunu söyledi: mağazaya koymak istemiyor; uygulama Android'de de iPhone'da da tarayıcıdan açılıp ana ekrana eklensin, iki telefon için tek kod olsun.

## Karar
- Ev Bütçesi, tarayıcıda çalışan ve ana ekrana eklenen bir web uygulaması (PWA) olarak yapılır. Android ve iPhone için tek kod yazılır.
- Uygulama mağazaya konmaz.
- İlk açılıştan sonra uygulama internetsiz açılır; belge okuma dışındaki her şey internetsiz çalışır (I-017, P-01).
- Kod dosyaları ücretsiz statik yayından gelir (K-0009); kullanıcı verisi orada tutulmaz (I-018).

## Alternatifler
- **Yalnız Android uygulaması:** iPhone kullanıcısı dışarıda kalırdı. Kullanıcı iki telefonu da istedi.
- **Yalnız iPhone uygulaması:** Varsayım: kalıcı kurulum için yıllık ücretli geliştirici hesabı gerekebilir. Doğrulanmadı; kullanıcı mağazasız yolu seçtiği için kontrol edilmedi.
- **İki platformda çalışan, kuruluma dayalı tek kod tabanı:** Kurulum ve imzalama yükü mağaza ya da geliştirici hesabı sorununu geri getirirdi.

## Sonuçlar
- R-033 çözülür: platform seçildi, mağaza ve kurulum ücreti gündemden çıktı. Varsayım: tarayıcıdan ana ekrana eklemek ücretli hesap gerektirmez; kontrol adımında (8) iki telefonda da görülür.
- İşletim sisteminin güvenli anahtar deposu kullanılamaz; R-001'in önlemi değişir (K-0005).
- Veri tarayıcı deposunda durur. Tarayıcının veriyi kendiliğinden silip silmediği ve telefonun bulut yedeğine girip girmediği doğrulanamadı (R-013, R-034; K-0004).
- Telefonda metin tanıma tarayıcıda yapılacağı için süre riski artar (R-032). Süre, 2. iterasyonun başında ölçülür.
- Uygulama sunucusuz olduğu için servis tarayıcıdan doğrudan çağrılmak zorunda (K-0002).
