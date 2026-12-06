# 02 · Riskler

- **Sürüm:** 1 · **Tarih:** 2026-12-06 · **Durum:** Kararlar kullanıcı tarafından verildi (2026-12-06)

> Adım 2: Neler ters gidebilir? Claude riskleri önerir, **kararı sen verirsin**: çöz / kabul et / ertele.
> Unutma: yapay zekâ her riski görmez. Mesleğinin bildiğin risklerini sen ekle.
>
> Olasılık ve etki değerleri Claude'un yorumudur; bir ölçüme dayanmaz. R-034 ve R-035 kullanıcı tarafından eklendi.

## Güvenlik

| No | Risk | Olasılık | Etki | Önlem | Karar | Etkilediği ihtiyaç |
| --- | --- | --- | --- | --- | --- | --- |
| R-001 | Anahtar telefondan sızar: düz metin saklanır, log'a ya da hata mesajına yazılır, ekranda açık görünür. | Orta | Yüksek | Anahtar işletim sisteminin güvenli anahtar deposunda tutulur. Log'a, hata mesajına ve yedeğe yazılmaz. Girildikten sonra maskeli gösterilir. Bunlar testle doğrulanır. | Çöz | I-013, I-023 |
| R-002 | Uygulamaya eklenen bir kütüphane (analitik, çökme raporu, reklam) veriyi dışarı gönderir. | Orta | Yüksek | Bu tür kütüphane eklenmez. Her kütüphane eklenmeden önce ağ erişimine bakılır. Ağ trafiği izlenerek yalnızca belge okuma servisine gidildiği doğrulanır. | Çöz | I-018 |
| R-003 | Telefon kaybolur ya da başkasının eline geçer; defter, ad ve adres görülür. | Orta | Orta | Telefonun kendi ekran kilidine güvenilir; anahtar güvenli depodadır. Uygulama kilidi "Açık sorular"da, kullanıcı kararıyla şimdilik yok (01-ihtiyaclar.md, Açık sorular). | Kabul et | I-018, I-028 |
| R-004 | Yedek dosyası şifresiz; buluta ya da mesajla taşınırsa harcama geçmişi ve satıcılar okunabilir. | Orta | Orta | Testle dosyada anahtar, ad ve adres olmadığı doğrulanır (I-023). Kullanıcı kararı: yedek dosyasının nerede saklanacağı kullanıcının sorumluluğundadır. | Kabul et | I-023 |
| R-005 | Bozuk ya da kasıtlı hazırlanmış bir yedek, geri yüklemede veriyi yarıda bırakır ya da uygulamayı çökertir. | Düşük | Yüksek | Dosya önce tamamen okunup doğrulanır. Değişim tek seferde (ya hep ya hiç) yapılır; başarısızsa eski veri olduğu gibi kalır. | Çöz | I-024 |
| R-006 | Zararlı ya da çok büyük PDF/görüntü okuyucu kütüphaneyi çökertir ya da telefonu dondurur. 2 sayfadan uzun PDF'te davranış yazılı değil. | Düşük | Orta | Bakımlı ve güncel kütüphane kullanılır. 3. adımda yeniden açılır. | Ertele | I-005, I-007 |
| R-007 | Servisin yanıtı beklenmeyen biçimde gelir (ör. belgedeki metin servise talimat gibi davranır). | Düşük | Düşük | Yanıt yalnızca veri olarak işlenir, beklenen alanlara göre doğrulanır. Gelen her şey öneri olarak gösterilir (I-006). | Çöz | I-006 |
| R-008 | Geliştirme sırasında gizli bilgi (gerçek anahtar, `ozel/` içeriği) koda ya da depoya girer. | Orta | Yüksek | Anahtar koda yazılmaz. Git kurulunca `ozel/` depo dışında bırakılır. Paylaşmadan önce `guvenlik-denetcisi` çalıştırılır. | Çöz | I-013, I-027 |
| R-034 | Telefon kaybolur, bozulur ya da değişirse ve yedek alınmadıysa bütün kayıtlar kaybolur; defterin tek kopyası telefondadır (00-amac.md, "Ne YAPMIYORUZ?"). | Orta | Yüksek | Yedek alma ve geri yükleme (I-023, I-024). Yedek elle alınır; hatırlatma kullanıcı kararıyla şimdilik yok (01-ihtiyaclar.md, Açık sorular). Yedeğin nerede saklanacağı kullanıcının sorumluluğundadır (bkz. R-004). | Çöz | I-023, I-024 |

## Gizlilik ve kişisel bilgi

| No | Risk | Olasılık | Etki | Önlem | Karar | Etkilediği ihtiyaç |
| --- | --- | --- | --- | --- | --- | --- |
| R-009 | Telefondaki kapatma bir değeri kaçırır (farklı yazımlar; bulanık fotoğrafta metin tanıma hatası) ve değer servise açık gider; uygulama kapatmayı "tamamlandı" sanır. | Yüksek | Yüksek | Kullanıcı riski kabul etti. Önlem: kapatılmış kopya gönderilmeden önce kullanıcıya gösterilir, onayı olmadan gönderilmez (I-029). Ayrıca biçim ve kontrol hanesi doğrulaması (kart: Luhn, IBAN: TR + mod-97, TC kimlik no: kontrol haneleri) ve deneme setinde farklı yazımlar. | Kabul et | I-028, I-029, I-018 |
| R-010 | Listede olmayan kişisel bilgiler kapatılmadan gider: telefon, e-posta, alıcı vergi no, abone/tesisat/müşteri no, kartın son 4 hanesi, sadakat kartı no, araç plakası. | Yüksek | Orta | Kullanıcı riski kabul etti; I-028 listesi beş bilgide kalır. Önlem: gönderilmeden önce kullanıcıya gösterim ve onay (I-029). | Kabul et | I-028, I-029 |
| R-011 | Ad ve adres girilmemiş ya da geri yüklemede silinmişse ad ve adres kapatılamaz ama belge yine de gönderilir. | Orta | Yüksek | Kullanıcı kararı: ad ya da adres girilmemişse kapatma tamamlanamamış sayılır, belge gönderilmez, nedeni yazılır (I-028). I-024'teki ad/adres açık sorusu açık kalır. | Çöz | I-028, I-024 |
| R-012 | Belge okuma servisi gönderilen kopyayı saklar, ürün geliştirme ya da model eğitiminde kullanır veya yurt dışında işler; kapatılmış kopyada da satıcı, mağaza adresi ve alınanlar görünür. | Orta | Orta | Servis seçilirken ücretsiz planın veri kullanım koşulları okunup tarihiyle yazılacak; henüz kontrol edilmedi. KVKK değerlendirmesi yapılmadı. 3. adımda yeniden açılır. | Ertele | I-016, I-018 |
| R-013 | Telefonun otomatik bulut yedeği (Android uygulama verisi yedeği, iCloud) defteri, adı ve adresi kullanıcının bulut hesabına kopyalar (00-amac.md: otomatik bulut yedeği yapılmaz). | Yüksek | Yüksek | Varsayım: Android'de bu yedek varsayılan olarak açıktır; sürüme göre kontrol edilecek. Uygulama verisi otomatik yedekten hariç tutulur; testle doğrulanır. | Çöz | I-018, I-028 |
| R-014 | Belgenin kapatılmamış hali telefonda iz bırakır: galeriye kaydedilen kamera fotoğrafı, geçici dosya, çökme sonrası artık dosya. | Orta | Yüksek | Kamera görüntüsü galeriye yazılmaz. Geçici dosyalar onay/vazgeç sonrasında ve her açılışta silinir. Test: akış sonunda uygulama klasöründe belge dosyası yoktur. | Çöz | I-010, I-028 |
| R-015 | Hata ayıklama kayıtları (log) belge metnini, okunan değerleri, adı ve adresi yazar. | Orta | Yüksek | Yayın sürümünde hassas değer log'a yazılmaz; kontrol listesine eklenir. | Çöz | I-018, I-028 |
| R-016 | Geliştirme sırasında gerçek belge kapatılmadan Claude'a ya da bir dış servise ulaşır; I-027 aracı bir değeri kaçırabilir ya da atlanabilir. | Orta | Yüksek | 2026-12-06'da onaylanan üç çalışma kuralı 4. adımda 04-kurallar'a yazılır: Claude gerçek belgeyi okumaz; aracı kullanıcı çalıştırır; kopyayı `girdiler/` klasörüne kullanıcı koyar. Öneri (4. adımda konuşulacak): kullanıcı kopyayı `girdiler/` klasörüne koymadan önce gözle bakar. | Çöz | I-027 |

## Belgenin yanlış okunması

| No | Risk | Olasılık | Etki | Önlem | Karar | Etkilediği ihtiyaç |
| --- | --- | --- | --- | --- | --- | --- |
| R-017 | Toplam tutar yanlış okunur: "1.234,56" yanlış çözülür; KDV, ara toplam, "NAKİT" ya da "PARA ÜSTÜ" satırı toplam sanılır. | Yüksek | Yüksek | Öneri ekranında onay (I-006). Kalem toplamı farkı (I-009). Deneme setinde Türk yazımları ve bu satırlar bulunur. | Çöz | I-006, I-009, I-019, I-020 |
| R-018 | Tarih yanlış okunur: gün/ay karışır, son ödeme ya da dönem tarihi belge tarihi sanılır; gelecekteki tarih I-001 nedeniyle kaydı engeller. | Orta | Orta | Tarih öneri ekranında görünür. Faturada "fatura tarihi" önceliklidir. Gelecekteki tarihte neden yazılır (I-001). | Çöz | I-001, I-019, I-021 |
| R-019 | Kalemler yanlış okunur: kısaltılmış adlar, adet × birim fiyat karışması, tartılı ürün, indirim satırının kaçırılması ya da artı okunması. | Yüksek | Orta | I-009 farkı gösterir. İndirimin eksi kalem olması kuralı (I-002) deneme setinde sınanır. | Çöz | I-002, I-009 |
| R-020 | Servis belgede olmayan değer uydurur; I-008'deki "okunamayan boş gelir" kuralı bozulur. | Orta | Orta | Varsayım: servis yapay zekâ tabanlı bir model olacak; henüz seçilmedi. Servise okuyamadığını boş bırakması söylenir; yanıt beklenen alanlara göre doğrulanır; tutarsızlık I-009 ile yakalanır. | Çöz | I-008, I-006 |
| R-021 | Kapatma gerekli alanları da kapatır: uzun rakam dizisi kuralı tutarı ya da tarihi yakalar; kullanıcının adı satıcı adında geçer. R-009 ile ters yönde gerilim vardır. | Orta | Orta | Deneme setinde bu çakışmalar bulunur; I-028'deki "bu alanlar kapatılmaz" ölçütü test edilir. | Çöz | I-028, I-008 |
| R-022 | Satıcı adı tutarsız okunur (ticari unvan ↔ marka). Mükerrer kontrolü aynı belgeyi kaçırır ya da yanlış uyarı verir; elle girilip sonra belgeyle eklenen kayıt çift sayılır. | Orta | Orta | Uyarıda kararı kullanıcı verir (I-025). Satıcı karşılaştırması büyük/küçük harf ve "A.Ş." gibi unvan eklerine duyarsız yapılır. | Çöz | I-025, I-019 |
| R-023 | Para birimi yanlış algılanır: TL fişinde sembol yoktur ya da farklı yazılır; yabancı belgedeki EUR/USD kaçar ve tutar TL diye kaydedilir. | Düşük | Orta | Deneme setine yabancı para birimli sahte belge konur. | Çöz | I-026 |
| R-024 | Belgeden gelen kayıtta kategorinin nasıl belirleneceği yazılı değildi. | Orta | Orta | Kullanıcı kararı: kategori de öneri olarak gelir; kullanıcı onaylar ya da değiştirir (I-006). | Çöz | I-001, I-006, I-020 |
| R-025 | Öneri ekranı alışkanlıkla, kontrol edilmeden onaylanır. | Yüksek | Orta | I-009'daki fark belirgin gösterilir. | Kabul et | I-006, I-009 |
| R-026 | Fiş fotoğrafı kötüdür: solmuş termal kâğıt, buruşukluk, eğiklik, bulanıklık, uzun fiş. | Yüksek | Düşük | Elle tamamlama çalışır (I-008). | Kabul et | I-005, I-008 |
| R-035 | Fişin altındaki KDV satırları kalem değildir, toplamın içindedir; model onları kalem sanıp kalem toplamına eklerse toplam yanlış çıkar. (R-017'de KDV toplam sanılır, burada kalem.) | Yüksek | Orta | KDV satırı kalem sayılmaz. Sahte verili ya da kapatılmış örnek fişle test edilir. Kaçarsa I-009 farkı gösterir. | Çöz | I-002, I-009, I-019 |

## Maliyet ve kota

| No | Risk | Olasılık | Etki | Önlem | Karar | Etkilediği ihtiyaç |
| --- | --- | --- | --- | --- | --- | --- |
| R-027 | Servis ücretsiz hakkı kısar, kaldırır ya da modeli emekliye ayırır; belge okuma durur, I-014 sağlanamaz. | Orta | Yüksek | Hak bitince I-015'teki neden yazılır, elle kayıt sürer. Servise bağlı kodun tek yerde toplanması ve ücretsiz plan koşulları 3. adımda yeniden açılır. | Ertele | I-014, I-015 |
| R-028 | Ücretsiz hak aylık belge sayısına yetmez. | Bilmiyorum (servis seçilmedi) | Orta | 3. adımda aylık belge sayısı sorulup kotayla hesaplanarak karşılaştırılır. | Ertele | I-014, I-015 |
| R-029 | Anahtar, faturalandırması açık bir hesaba aitse ücretsiz hak bitince ücretlendirme başlayabilir. | Düşük | Yüksek | Anahtar alma kılavuzunda ödeme bilgisi olmayan hesap önerilir. Uygulama yalnızca ücretsiz plana açık modeli çağırır. | Çöz | I-014 |
| R-030 | Kota boşa harcanır: yeniden deneme döngüsü, küçültülmemiş görüntüler, aynı belgenin tekrar gönderilmesi; mobil veri de harcanır. | Orta | Orta | Otomatik yeniden deneme yok ya da sınırlı. Görüntü gönderilmeden önce küçültülür. | Çöz | I-014, I-007 |
| R-031 | Hata nedenleri karışır: hız sınırı "hak bitti", geçici arıza "anahtar geçersiz" diye yazılır. | Orta | Düşük | Servisin hata kodları olabildiğince doğru nedene eşlenir. | Kabul et | I-015 |
| R-032 | Okuma 15 saniyeyi aşar; ölçüt 10'da 10 olduğundan tek yavaş deneme başarısızlıktır. | Orta | Orta | Kapatma süresi ayrı ölçülür. Görüntü küçültülür. 3. adımda servis seçilirken süre ölçülür. | Ertele | I-007 |
| R-033 | Telefonun işletim sistemi yazılı değil. Varsayım: iOS'ta kendi telefona kurmak geliştirici hesabı ve yıllık ücret gerektirebilir. | Bilmiyorum | Orta | Platform kararı 3. adımda; ücretler o zaman tarihiyle kontrol edilir. | Ertele | Genel |

## 3. adımda yeniden açılacaklar
Kullanıcı kararıyla şu riskler, servis ve yapı seçilirken (3. adım) yeniden ele alınır: R-006, R-012, R-027, R-028, R-032, R-033.

## Değişiklik geçmişi
> Bir riskin kararı değişirse eski satırı silme; buraya tarih, eski karar, yeni karar ve nedeniyle ekle, sürümü artır.

| Tarih | Risk | Eski karar | Yeni karar | Neden |
| --- | --- | --- | --- | --- |
| | | | | |
