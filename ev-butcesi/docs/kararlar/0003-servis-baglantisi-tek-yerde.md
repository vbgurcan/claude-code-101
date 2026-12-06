# 0003 · Servise bağlı her şey tek parçada

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** R-027, R-030, R-031, R-015, I-013, I-015, I-018

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Servis ücretsiz hakkı kısabilir, kaldırabilir ya da modeli emekliye ayırabilir (R-027). Kullanıcı uygulamanın tek bir servise kilitlenmesini istemiyor. 2026-12-06'da "değiştirilebilir" sözünü şöyle açıkladı: servise bağlı her şey kodda tek bir yerde toplansın; servis değişince yalnız o parça yeniden yazılsın. Kullanıcının uygulama içinden servis seçmesi istenmedi.

## Karar
1. Servisle konuşan tek parça P-10 "belge okuyucu"dur. Servisin adı, adresi, model adı ve hata kodları yalnız P-10'da tanımlanır. P-09 servisin adını, P-13'teki tarayıcı güvenlik politikası (CSP) servisin adresini P-10'daki tanımdan alır. Servise özgü tek ek metin, P-14'teki anahtar alma kılavuzudur.
2. P-10'un dışa bakan biçimi sabittir:
   - **Girdi:** kapatılmış ve onaylanmış görüntü(ler) ile anahtar.
   - **Çıktı:** ya ham öneri (tarih, toplam, satıcı, para birimi, kalemler, önerilen kategori) ya da şu dört nedenden biri: internet yok, anahtar girilmemiş, anahtar geçersiz, ücretsiz kullanım hakkı bitmiş (I-015).
3. Gemini hata kodlarının nedenlere eşlenmesi (K-0002'deki kodlar; 2026-12-06):
   | Servis yanıtı | Gösterilen neden |
   | --- | --- |
   | Bağlantı kurulamadı | internet yok |
   | Anahtar kayıtlı değil (istek gönderilmez) | anahtar girilmemiş |
   | 401, 400 ya da 403 (anahtar hatası; `FREE_TIER_VERIFICATION_REQUIRED` hariç, o aşağıdaki satırda) | anahtar geçersiz |
   | 429 `quota_exceeded` | ücretsiz kullanım hakkı bitmiş |
   | 429 `rate_limit_exceeded`, 503 | "Servis şu an yoğun, biraz sonra tekrar dene." Bu, I-015'teki dört nedenin dışında kalan sade bir uyarıdır (kullanıcı onayı, 2026-12-06). Belge okuma kapanmaz; elle kayıt sürer |
   | 403 `FREE_TIER_VERIFICATION_REQUIRED` | anahtar geçersiz; yanında anahtar kılavuzuna yönlendirme (telefonla doğrulama) gösterilir (kullanıcı onayı, 2026-12-06) |
   İki resmî sayfa anahtar hatası için farklı kod söylüyor (401 ve 400/402/403). Hepsi "anahtar geçersiz"e eşlenir; 2. iterasyondaki denemede gerçek yanıt görülür.
4. Otomatik yeniden deneme yoktur (R-030). Görüntü P-08'de, kullanıcıya gösterilmeden önce küçültülür. P-10 onaylanan görüntüyü değiştirmeden gönderir (I-029).
5. P-10, belge ekleme yolu seçilmeden önce belge okumanın açık olup olmadığını (internet, anahtar) söyler; böylece bu iki neden akışın başında yazılır (I-015).
6. Servisin ham hata metni kullanıcıya gösterilmez ve log'a yazılmaz. Anahtar da log'a yazılmaz (R-015, 04-kurallar çalışma kuralı 8).

## Alternatifler
- **Kullanıcı uygulamada servis seçsin:** Kullanıcı istemedi. Her servis ayrı test, koşul kontrolü ve ekran metni demek.
- **Servis kodunu ekranlara dağıtmak:** Servis değişince bütün uygulamaya dokunmak gerekirdi; R-027 çözülmezdi.

## Sonuçlar
- R-027 "Ertele"den "Çöz"e geçer. Servis değişirse P-10'un kodu ve tanımları, P-14'teki anahtar kılavuzu metni ve servis kararı (K-0002'nin yerini alan yeni kayıt) değişir; P-09 ve P-13 tanımı P-10'dan aldığı için kendiliğinden güncellenir.
- I-015'teki dört neden tek bir eşleme tablosundan gelir. Yanlış eşleme riski (R-031) kabul edilmiş durumda.
- Servis değiştirilirse I-016'daki "servisin adı" gösterimi yeni servis için bir kez daha gösterilmelidir. Varsayım: bu, yeni servis kararında ayrıca yazılır.
