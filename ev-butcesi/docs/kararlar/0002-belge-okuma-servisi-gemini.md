# 0002 · Belge okuma servisi: Google Gemini API ücretsiz katmanı

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** R-012, R-027, R-028, R-029, I-013, I-014, I-015, I-016, I-018

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Servisin şu koşulları sağlaması gerekiyordu:
- Kart bilgisi istemeyen ücretsiz kullanım hakkı (I-014).
- Sunucumuz olmadığı için tarayıcıdan doğrudan çağrılabilme (K-0001).
- Görüntü okuyabilme. Kapatma telefonda yapılıp PDF de görüntüye çevrildiği için görüntü yeterli (K-0006).
- Ayda en fazla 70 belgeye yetecek hak: 60 fiş + 10 PDF fatura (kullanıcı, 2026-12-06; R-028).

Kullanıcı 2026-12-06'da Google Gemini API'yi seçti.

## Resmî sayfa kontrolü (kontrol tarihi: 2026-12-06)
Sayfaları bir alt ajan okudu; aşağıdakiler onun raporundan alındı. `ai.google.dev/gemini-api/docs/...` adresleri `aistudio.google.com/docs/...` adresine yönleniyor.

| Bilgi | Kaynak | Durum |
| --- | --- | --- |
| Ücretsiz katman var. "Ücretli hizmet" yalnızca faturalandırması açık bir Cloud projesiyle başlıyor. | `aistudio.google.com/docs/pricing`, `aistudio.google.com/docs/terms` | Doğrulandı |
| Ücretsiz katmanda gönderilen içerik Google ürünlerini geliştirmek için kullanılıyor; insanlar okuyup işaretleyebiliyor; "kişisel bilgi göndermeyin" uyarısı var. | `aistudio.google.com/docs/terms` (yürürlük: 23 Mart 2026) | Doğrulandı |
| API'nin kullanımı "profesyonel ya da iş amacıyla geliştirme yapanlar" için tanımlanıyor, "tüketici kullanımı için değil". | `aistudio.google.com/docs/terms` | Doğrulandı |
| Kullanmak için en az 18 yaşında olmak gerekiyor. | `aistudio.google.com/docs/terms` | Doğrulandı |
| Türkiye desteklenen ülkeler arasında. AB, İngiltere ve İsviçre'deki kullanıcılara yalnız ücretli hizmet sunulabiliyor (bizi etkilemiyor). | `aistudio.google.com/docs/available-regions`, `aistudio.google.com/docs/terms` | Doğrulandı |
| Sınırlar anahtar başına değil, proje başına uygulanıyor. Günlük hak gece yarısı (Pasifik saati) sıfırlanıyor. Sınırlar garanti edilmiyor ve değişebiliyor. | `aistudio.google.com/docs/rate-limits` | Doğrulandı |
| Hata kodları: 429 `rate_limit_exceeded` (dakika sınırı), 429 `quota_exceeded` (günlük hak), 401 (anahtar eksik, geçersiz ya da süresi dolmuş), 403 (proje kısıtlı; `FREE_TIER_VERIFICATION_REQUIRED` telefonla doğrulama istiyor), 503 (servis meşgul). | `aistudio.google.com/docs/api-errors`, `aistudio.google.com/docs/troubleshooting` | Doğrulandı; sorun giderme sayfası anahtar hatası için 400/402/403 diyor, iki sayfa çelişiyor |
| Google, anahtarın tarayıcı kodunda açık tutulmamasını ve araya bir sunucu konmasını öneriyor. | `aistudio.google.com/docs/api-key` | Doğrulandı |
| JSON şemasıyla yapılandırılmış yanıt alınabiliyor. | `aistudio.google.com/docs/structured-output` | Doğrulandı |
| Görüntü türleri PNG, JPEG, WEBP, HEIC, HEIF; satır içi gönderimde istek başına toplam 20 MB. | `aistudio.google.com/docs/image-understanding` | Doğrulandı |
| Görüntü girişi olan, ön sürüm olmayan ücretsiz model adayları: `gemini-4-hydrogen` (model kartında görüntü girişi var), `gemini-3.8-flash` (kararlı; görüntü girişi kontrol edilmedi). Ön sürüm modeller en az 2 hafta önceden haber verilerek kaldırılabiliyor. | `aistudio.google.com/docs/pricing`, `aistudio.google.com/docs/models`, `aistudio.google.com/docs/deprecations` | Doğrulandı |
| Görüntü okuyan ücretsiz modellerin dakikalık ve günlük sınırları. Rate-limits sayfası canlı değerler için `aistudio.google.com/rate-limit` adresine bağlantı veriyor; o sayfa okunmadı. | — | Doğrulanamadı |
| Ücretsiz anahtar alırken kart istenip istenmediği. | — | Doğrulanamadı |
| Tarayıcıdan doğrudan çağrının (CORS) çalışıp çalışmadığı. | — | Doğrulanamadı |
| Ücretsiz katmanda verinin ne kadar süre saklandığı. | — | Doğrulanamadı |

## Karar
1. Belge okuma servisi Google Gemini API'nin ücretsiz katmanıdır. Her kullanıcı kendi anahtarını girer (I-013).
2. **Birinci engel kabul edildi:** ücretsiz katmanda içerik ürün geliştirmede kullanılabilir ve insanlar okuyabilir. Kullanıcının gerekçesi şöyle:
   - Servise yalnız kapatılmış kopya gider (I-028).
   - Kullanıcı kopyayı göndermeden önce görüp onaylar (I-029).
   - Servisin adı ilk kullanımda söylenir (I-016).
   Kapatılmış kopyada da satıcı, mağaza adresi ve alınanlar görünür (R-012). Kullanıcı bunu kabul etti (2026-12-06).
3. **İkinci engel karar olarak yazıldı:** koşullar API'yi tüketiciler için değil, geliştiriciler için tanımlıyor. Uygulama yalnız kendi evimizde, kendi anahtarlarımızla kullanılacak; mağazaya konmuyor, başkasına dağıtılmıyor (kullanıcı, 2026-12-06). **Koşulların bu kullanıma izin verip vermediği doğrulanamadı.**
4. **KVKK değerlendirmesi ertelendi.** Yayına almadan önce, kontrol adımında (8) yeniden bakılır (kullanıcı, 2026-12-06).
5. Ön sürüm (preview) model kullanılmaz. Model 6. adımda, resmî sayfada görüntü girişi ve ücretsiz katmanı doğrulanmış kararlı adaylardan seçilir. Model adı P-10'da tek bir yerde tutulur.
6. Anahtar alma kılavuzu (P-14), faturalandırması açık olmayan bir proje önerir; uygulama yalnız ücretsiz modeli çağırır (R-029). Kılavuz, 403 doğrulama hatasında ne yapılacağını (telefonla doğrulama) da söyler (kullanıcı onayı, 2026-12-06).
7. P-09'daki ilk kullanım ekranı servisin adını ve koşullarının kısa bir özetini sade Türkçe gösterir (I-016; özet için kullanıcı onayı, 2026-12-06).
8. Tarayıcıdan doğrudan çağrı 2. iterasyonun başındaki denemede sınanır. Çalışmazsa bu karar yeniden açılır.

## Alternatifler
- **Mistral ve Groq:** Kullanıcı Gemini'yi seçtiği için resmî sayfalarına bakılmadı. Benim bildiklerim doğrulanmadı.
- **Araya bir sunucu koymak (Google'ın önerisi):** 00-amac.md "sunucu işletmek yok" kararıyla çelişir.
- **Ücretli katman:** Veri ürün geliştirmede kullanılmazdı, ama I-014 ve 00-amac.md (ücretli belge okuma yok) ile çelişir.

## Sonuçlar
- R-012 "Ertele"den "Kabul et"e geçer (02-riskler.md, değişiklik geçmişi). Koşulların ev içi kullanıma izin verip vermediği ve KVKK açık kalır.
- R-027'deki servis koşulları sorusu cevaplandı; servis değişirse yalnız P-10 değişir (K-0003).
- R-028 "Ertele" kalır: kota doğrulanamadı. Kullanıcı AI Studio'daki sınırlara kendisi bakıp sayıları verecek; ayda 70 belge o sayılarla hesaplanır.
- Google'ın "anahtarı tarayıcıda tutmayın" önerisi R-001'e not olarak işlenir (K-0005).
- Koşullar değişebilir; her sürümden önce yeniden kontrol edilir (04-kurallar, çalışma kuralı 10).
