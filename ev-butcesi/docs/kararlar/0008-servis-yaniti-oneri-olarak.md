# 0008 · Servisin yanıtı yalnız veri olarak işlenir ve öneri olarak gösterilir

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** I-002, I-006, I-008, I-009, I-025, I-026, R-007, R-017, R-018, R-019, R-020, R-022, R-023, R-024, R-025, R-035

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Belgeden okunan her şey önce öneri olarak gösterilmeli; kullanıcı onaylamadan kaydedilmemeli (I-006). Servis yanlış okuyabilir (R-017–R-019, R-035), değer uydurabilir (R-020) ya da belgedeki metin servise talimat gibi davranabilir (R-007). Gemini JSON şemasıyla yapılandırılmış yanıt verebiliyor (`aistudio.google.com/docs/structured-output`, 2026-12-06; K-0002).

## Karar
1. **İstek:** P-10 servise sabit bir JSON şeması verir: tarih, toplam tutar, satıcı, para birimi, kalemler (ad, adet, tutar), önerilen kategori. İstekte şunlar söylenir:
   - Okunamayan alanı boş bırak.
   - KDV satırları kalem değildir.
   - KDV, ara toplam, NAKİT ve PARA ÜSTÜ satırları toplam değildir.
   - İndirimi eksi tutarlı kalem yaz.
   - Faturada "fatura tarihi"ni al.
   - Kategoriyi yalnız verilen gider kategorileri listesinden seç.
2. **Yanıt yalnız veridir (P-11):**
   - Şemaya uymayan alan atılır.
   - Metin alanları talimat olarak yorumlanmaz.
   - Tutarlar kuruşa çevrilir; Türk yazımı ("1.234,56") doğru çözülür (R-007, R-017).
3. **Denetimler:**
   - Okunamayan alan boş gelir. Hiçbir alan yoksa "belge okunamadı" yazar (I-008, R-020).
   - Kalem toplamı belgedeki toplamdan farklıysa fark TL olarak belirgin gösterilir (I-009, R-019, R-025, R-035).
   - Para birimi TL değilse uyarı çıkar. Toplam ve kalem tutarları boş gelir; kullanıcı TL tutarını girmeden kayıt oluşmaz (I-026, R-023).
   - Önerilen kategori gider kategorilerinden biri değilse boş gelir (I-006, R-024).
   - Gelecekteki tarihte, P-04'teki kural nedeni yazar (I-001, R-018).
   - Tarih, toplam ve satıcı mevcut bir kayıtla aynıysa "bu belge daha önce kaydedilmiş olabilir" uyarısı çıkar. Satıcı karşılaştırması büyük/küçük harfe ve "A.Ş." gibi unvan eklerine duyarsızdır (I-025, R-022).
4. **Öneri ekranı:** her alan düzenlenebilir. Onaydan önce kayıt sayısı değişmez. "Vazgeç" kayıt oluşturmaz (I-006).

## Alternatifler
- **Serbest metin yanıtı alıp ayrıştırmak:** Yanlış okuma ve talimat gibi davranan metin riski (R-007) artardı.
- **Kategoriyi telefonda kurallarla belirlemek:** Kullanıcı kategorinin öneri olarak gelmesini seçti (R-024); servis zaten belgeyi okuyor.

## Sonuçlar
- R-007, R-017–R-020, R-022–R-024 ve R-035 için yapı karşılığı oluşur. Asıl doğrulama, deneme setindeki sahte belgelerle yapılır.
- R-025 kabul edilmiş durumda; fark belirgin gösterilir.
- Yanıt şeması P-10'un sabit çıktı biçimidir (K-0003); servis değişirse şema aynı kalır.
