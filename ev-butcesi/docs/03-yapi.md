# 03 · Yapı

> Adım 3: Nasıl olacak? İşin nasıl organize edileceği. Yazılımda mimari, öğretmenlikte ders/sınav yapısı,
> muhasebede tablo ve kategori düzeni, kurguda bölüm akışı.

- **Sürüm:** 1 · **Tarih:** 2026-12-06 · **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- Kısaltmalar: I = ihtiyaç (`01-ihtiyaclar.md`), R = risk (`02-riskler.md`), K = karar kaydı (`kararlar/`), P = bu dosyadaki parça.

## Özet
Ev Bütçesi, Android'de ve iPhone'da tarayıcıdan açılıp ana ekrana eklenen tek kodlu bir web uygulamasıdır (PWA). Mağazaya konmaz (K-0001). Bütün veri telefondaki tarayıcı deposunda durur (K-0004). Dışarı tek bir yere bağlanılır: belge okuma servisi Google Gemini API (K-0002). Servise bağlı kod tek bir parçada (P-10) toplanır. Servis değişirse P-10 ve P-14'teki anahtar alma kılavuzunun metni değişir; servisin adı ve adresi P-10'da tanımlanır, öbür parçalar onları oradan alır (K-0003). Kişisel bilgiler belge gönderilmeden önce telefonda kapatılır (K-0006).

## Genel akış

**Elle kayıt** (I-001, I-011, I-012, I-017)
Ekran → P-04 kayıt ve kategori işlemleri → P-02 defter deposu → P-05 ay özeti

**Belgeden kayıt** (I-005–I-010, I-013–I-016, I-025, I-026, I-028, I-029, I-030)
0. Belge ekleme yolu seçilmeden önce P-10'a belge okumanın açık olup olmadığı sorulur: internet var mı, anahtar girilmiş mi? Açık değilse nedeni hemen yazılır, elle kayıt sürer (I-015). Anahtarın geçersiz olduğu ya da hakkın bittiği ancak servis yanıt verince anlaşılır (adım 4).
1. P-07 belge alma: kamera, galeri ya da PDF. Dosya boyutu dosya açılmadan, PDF sayfa sayısı PDF açılırken denetlenir (I-030); PDF sayfaları görüntüye çevrilir.
2. P-08 kapatıcı: ad ve adres P-03'ten alınır; yoksa akış durur ve nedeni yazılır (I-028, R-011). Kişisel bilgiler görüntünün üzerine boyanır. Görüntü gönderilecek boyuta burada küçültülür; böylece kullanıcıya gösterilen kopya, gönderilenle aynıdır (I-029, R-030).
3. P-09 gönderim onayı: ilk kullanımda servisin adı söylenir (I-016). Her belgede kapatılmış kopya gösterilir; kullanıcı "gönder" ya da "vazgeç" der (I-029).
4. P-10 belge okuyucu: internet ve anahtar yeniden kontrol edilir (I-015). Kullanıcının onayladığı görüntü olduğu gibi, anahtarla birlikte servise gönderilir (I-018).
5. P-11 yanıt doğrulayıcı ve öneri ekranı: yanıt yalnız veri olarak işlenir ve denetlenir. Öneri gösterilir; kullanıcı onaylamadan kayıt oluşmaz (I-006).
6. P-02 defter deposu: onaylanan kayıt yazılır.

Belgenin aslı ve kapatılmış kopyası yalnız bellekte tutulur; depoya yazılmaz. Onay ya da vazgeçmeden sonra bırakılır (I-010, R-014).

**Yedek** (I-023, I-024): P-06 ↔ dosya. Yedek yalnız P-02'yi kapsar; P-03 yedeğe girmez ve geri yüklemede korunur.

## Parçalar

| No | Parça | Görevi | Dayandığı | Karar |
| --- | --- | --- | --- | --- |
| P-01 | Uygulama kabuğu | Ekranlar, internetsiz açılma (önbellek), ana ekrana ekleme | I-017, R-033 | K-0001 |
| P-02 | Defter deposu | Kayıtlar, kalemler, kategoriler. Tutarlar kuruş cinsinden tamsayı tutulur (kuruş hatası olmasın) | I-001–I-004, I-011, I-012, I-017, I-018, I-019 | K-0004 |
| P-03 | Gizli ayarlar deposu | Anahtar (şifreli), kullanıcının adı ve adresi. Defterden ayrıdır, yedeğe girmez, geri yüklemede korunur | I-013, I-023, I-024, I-028, R-001, R-011 | K-0004, K-0005 |
| P-04 | Kayıt ve kategori işlemleri | Zorunlu alanlar, gelecek tarih engeli, en fazla 2 ondalık, gelir/gider kategori ayrımı, hazır kategoriler, kategori ekleme ve yeniden adlandırma (eski kayıtlarda yeni ad), "diğer" silinemez, taşıyarak silme, silme onayı | I-001, I-003, I-004, I-011, I-012 | — |
| P-05 | Ay özeti hesaplayıcı | Ayın geliri, gideri, farkı; kategori toplamları ve geçen aya göre fark; geçmiş aylar | I-019, I-020, I-021 | K-0004 |
| P-06 | Yedek | Kayıtları (kalemler dahil) ve kategorileri tek dosyaya yazar. Geri yüklemeden önce dosyanın tamamını okuyup doğrular; değişim ya hep ya hiç yapılır | I-023, I-024, R-005, R-034 | K-0004 |
| P-07 | Belge alma | Kamera, galeri, PDF. 10 MB'tan büyük dosya açılmadan, 2 sayfadan uzun PDF açılırken reddedilir. PDF sayfasını görüntüye çevirir (bu dönüştürme P-12'de de kullanılır). Galerideki asıl fotoğrafa dokunmaz | I-005, I-010, I-030, R-006, R-014, R-030 | K-0010 |
| P-08 | Kapatıcı (çekirdek) | Telefonda metin tanıma. TC kimlik no, kart no (Luhn), IBAN (TR + mod-97), ad ve adres bulma. Bulunan yerleri görüntünün üzerine boyama. Görüntüyü gönderilecek boyuta küçültme. Çıktı yalnız görüntüdür (içinde metin katmanı yoktur) | I-028, R-009, R-010, R-011, R-021 | K-0006 |
| P-09 | Gönderim onayı | İlk kullanımda servisin adı (adı P-10'dan alır) ve koşullarının kısa bir özeti (kullanıcı onayı, 2026-12-06). Her belgede kapatılmış kopya, "gönder" ya da "vazgeç" | I-016, I-029, R-012 | K-0002, K-0006 |
| P-10 | Belge okuyucu (servise bağlı tek parça) | Belge okumanın açık olup olmadığını söyler (internet, anahtar). Onaylanan görüntüyü olduğu gibi servise gönderir, yanıtı alır. Hata kodlarını I-015'teki dört nedene çevirir; servis yoğunken ayrıca "Servis şu an yoğun, biraz sonra tekrar dene." uyarısını verir (K-0003; kullanıcı onayı, 2026-12-06). Otomatik yeniden deneme yapmaz. Yalnız ücretsiz modeli çağırır. Servisin adını, adresini ve model adını tek yerde tanımlar | I-013, I-014, I-015, I-018, R-027, R-029, R-030, R-031 | K-0002, K-0003 |
| P-11 | Yanıt doğrulayıcı ve öneri ekranı | Şema denetimi; okunamayan alan boş gelir; kalem toplamı farkı; KDV satırı kalem değildir; para birimi kontrolü; mükerrer uyarısı; kategori önerisi yalnız gider kategorilerinden | I-002, I-006, I-008, I-009, I-025, I-026, R-007, R-017–R-024, R-035 | K-0008 |
| P-12 | Kapatma aracı (bilgisayarda; uygulamanın parçası değil) | P-07'nin PDF→görüntü dönüştürmesini ve P-08 çekirdeğini kullanıcının bilgisayarında ağsız çalıştırır. Kapatılmış kopyayı yeni bir görüntü dosyası olarak üretir (PDF'te sayfa başına bir görüntü); yalnız "N yer kapatıldı" yazar | I-027, R-016 | K-0007 |
| P-13 | Ağ sınırı ve yayın | Kod dosyaları ücretsiz statik yayından gelir. Tarayıcı güvenlik politikası (CSP) yalnız Gemini adresine bağlantıya izin verir; adres yayın hazırlanırken P-10'daki tanımdan alınır. Dış kaynaktan (CDN) dosya, analitik ve çökme raporu yoktur. Yayın hesabı güvenliği | I-018, R-002, R-008, R-036 | K-0009 |
| P-14 | Ekran metinleri | Bütün ekran metinleri tek yerde, sade Türkçe. Anahtar alma kılavuzu da buradadır | I-015, I-016, I-022, R-029, 04-kurallar (biçim) | — |

## Veri

| Varlık | Alanlar | Dayandığı |
| --- | --- | --- |
| Kayıt | tür (gelir/gider), tarih, toplam tutar (kuruş), kategori, açıklama, satıcı, ödeme yöntemi (nakit/kart/havale) | I-001, I-003 |
| Kalem | kayda bağlı; ad, adet, tutar (kuruş; indirimde eksi) | I-002 |
| Kategori | ad, tür (gelir/gider), silinebilir mi ("diğer" silinemez) | I-003, I-004 |
| Gizli ayarlar (ayrı depo) | şifreli anahtar, kullanıcının adı, adresi, "servis bilgisi gösterildi" işareti | I-013, I-016, I-028 |

Belge görüntüsü ya da PDF hiçbir varlıkta yoktur (I-010).

## Ağ sınırı
Telefondan dışarı yalnız şunlar çıkar: P-08 ile kapatılmış ve P-09'da kullanıcının onayladığı görüntü, bir de kimlik doğrulama için anahtar. İkisi de yalnız Gemini API adresine gider (I-018). Bu sınır tarayıcı güvenlik politikasıyla (CSP) zorlanır (P-13). Kod dosyaları yayın adresinden yüklenir; o adrese kullanıcı verisi gönderilmez.

## "Çöz" denen risklerin karşılığı

| Risk | Yapıdaki karşılığı | Karar |
| --- | --- | --- |
| R-001 | P-03: anahtar şifreli; log, hata mesajı ve yedekte yok; maskeli | K-0005 |
| R-002 | P-13: CSP yalnız Gemini adresine izin verir; analitik/çökme raporu/reklam yok; 04-kurallar çalışma kuralı 6 | K-0009 |
| R-005 | P-06: önce tam doğrulama, sonra tek seferde değişim | K-0004 |
| R-006 | P-07: 2 sayfa / 10 MB sınırı (I-030) | K-0010 |
| R-007 | P-11: yanıt yalnız veri; şemaya uymayan alan atılır | K-0008 |
| R-008 | 04-kurallar çalışma kuralları 5 ve 9; `ozel/` ve `girdiler/` depo dışında (`.gitignore:2-5`) | K-0009 |
| R-011 | P-08: ad ya da adres yoksa belge gönderilmez; P-03: geri yüklemede ad ve adres korunur | K-0006, K-0004 |
| R-014 | P-07: belge yalnız bellekte; depoya ve galeriye yazılmaz. Tarayıcıda kamerayla çekilen fotoğrafın galeriye düşüp düşmediği **doğrulanamadı**; kontrol adımında sınanır | K-0006 |
| R-015 | P-08, P-10, P-11: hassas değer log'a yazılmaz; 04-kurallar çalışma kuralı 8 | K-0003, K-0006 |
| R-016 | P-12 ve 04-kurallar çalışma kuralları 1–4 | K-0007 |
| R-017 | P-11: Türk sayı yazımı ("1.234,56"); KDV, ara toplam, NAKİT, PARA ÜSTÜ satırları toplam sayılmaz; fark gösterilir | K-0008 |
| R-018 | P-11: faturada "fatura tarihi" öncelikli; gelecek tarihte neden yazılır (P-04) | K-0008 |
| R-019 | P-11: indirim eksi kalem; fark gösterilir | K-0008 |
| R-020 | P-10 isteği ve P-11: okunamayan alan boş gelir; uydurulmuş değer şemaya ve farka takılır | K-0008 |
| R-021 | P-08: kontrol hanesi doğrulaması; tarih, toplam, kalem ve satıcı alanları kapatılmaz | K-0006 |
| R-022 | P-11: satıcı karşılaştırması büyük/küçük harfe ve "A.Ş." gibi eklere duyarsız; kararı kullanıcı verir | K-0008 |
| R-023 | P-11: para birimi kontrolü; TL dışında uyarı (I-026) | K-0008 |
| R-024 | P-11: kategori önerisi yalnız gider kategorilerinden | K-0008 |
| R-027 | P-10: servise bağlı kod tek parçada; servis adı ve adresi orada tanımlı | K-0003 |
| R-029 | P-10: yalnız ücretsiz model çağrılır; P-14: anahtar alma kılavuzu faturalandırması olmayan projeyi önerir | K-0002 |
| R-030 | P-10: otomatik yeniden deneme yok; P-08: görüntü küçültülür; P-07: sınır | K-0003, K-0010 |
| R-033 | P-01: tarayıcıdan ana ekrana eklenen tek kodlu uygulama | K-0001 |
| R-035 | P-11: KDV satırı kalem sayılmaz | K-0008 |
| R-036 | P-13: yayın hesabına yalnız kullanıcı erişir, iki adımlı doğrulama; 04-kurallar çalışma kuralı 9 | K-0009 |

"Ertele" denen riskler (bkz. `02-riskler.md`):
- R-028: kullanıcı kota sayılarını verince hesaplanır.
- R-032: 2. iterasyonun başında ölçülür.
- R-013: tarayıcı verisinin telefonun bulut yedeğine girip girmediği doğrulanamadı. Kontrol adımında (8) iki telefonda sınanır, karar sonra verilir (K-0004).
- R-034: yedek (P-06) ve kalıcı depolama izni (P-02) önlem olarak yapıda var. Tarayıcının veriyi kendiliğinden silip silmediği doğrulanamadı; kontrol adımında sınanır, karar sonra verilir (K-0004).

 "Kabul et" denen riskler ve yapıdaki önlemleri: R-003 → yapıda karşılığı yok, telefonun ekran kilidine güveniliyor (P-03'te anahtar şifreli); R-004 → P-06 yedekte anahtar, ad ve adres bulunmadığı testle doğrulanır; R-009 → P-08 kontrol haneleri + P-09; R-010 → P-09; R-012 → P-09 + K-0002; R-025 → P-11 fark gösterimi; R-026 → P-11 elle tamamlama; R-031 → P-10 hata eşlemesi.

## Önerilen iterasyon sırası
Kesin sıra 6. adımda (plan) belirlenir.
1. **1. iterasyon:** P-01, P-02, P-03, P-04, P-05, P-06, P-13, P-14. (P-03 burada, çünkü geri yükleme ad ve adresi korumalı; I-024.) Elle kayıt, kategoriler, ay özeti, yedek ve internetsiz çalışma.
2. **2. iterasyon:** Önce süre denemesi yapılır: kapatma aracından önce 5 sahte fiş ve 5 sahte PDF ile süre ölçülür (R-032, I-007). Aynı denemede tarayıcıdan Gemini çağrısının çalışıp çalışmadığı (CORS) da sınanır (K-0002). 15 saniye tutmazsa ya da çağrı çalışmazsa yapı kararlarına dönülür. Deneme geçerse P-12, P-07, P-08, P-09, P-10 ve P-11 yapılır.

## Varsayımlar ve doğrulanamayanlar
- Varsayım: tarayıcıdan ana ekrana eklemek için ücretli bir geliştirici hesabı gerekmez (K-0001). Kontrol adımında telefonda görülür.
- Doğrulanamadı: tarayıcı verisinin kendiliğinden silinmesi ve telefonun bulut yedeğine girmesi (R-013, R-034). Kullanıcı kararıyla kontrol edilmedi (2026-12-06).
- Doğrulanamadı: Gemini'nin tarayıcıdan doğrudan çağrılabilmesi, ücretsiz kota, anahtar alırken kart istenip istenmediği (K-0002).

## Taslaklar
- Yok.
