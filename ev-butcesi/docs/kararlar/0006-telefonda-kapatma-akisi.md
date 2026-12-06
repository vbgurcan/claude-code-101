# 0006 · Kişisel bilgiler telefonda kapatılır; servise yalnız görüntü gider

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** I-010, I-028, I-029, R-009, R-010, R-011, R-014, R-015, R-021, R-032

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
I-028'e göre TC kimlik numarası, kart numarası, IBAN, kullanıcının adı ve adresi, belge gönderilmeden önce telefonda kapatılmalı. Kapatılmış kopya kullanıcıya gösterilmeli ve onayı olmadan gönderilmemeli (I-029). Kapatma bir değeri kaçırabilir (R-009, kabul edildi) ya da gerekli alanları da kapatabilir (R-021). Bir PDF'te görüntünün altında gizli bir metin katmanı bulunabilir; görüntüyü boyamak o metni silmez.

## Karar
1. **Akış (P-07 → P-08 → P-09):**
   - Fotoğraf olduğu gibi alınır; PDF'in her sayfası görüntüye çevrilir.
   - Telefonda metin tanıma yapılır.
   - Bulucular çalışır.
   - Bulunan yerler görüntünün üzerine opak kutularla boyanır.
   - Görüntü gönderilecek boyuta küçültülür (R-030).
   - Ortaya çıkan yeni görüntü kullanıcıya gösterilir. Kullanıcının onayladığı görüntü, gönderilen görüntünün aynısıdır (I-029).
2. **Servise giden kopya her zaman yalnız görüntüdür.** PDF'in kendisi ya da metin katmanı gönderilmez. Böylece boyanan bir değer gizli metinde kalamaz.
3. **Bulucular:**
   - TC kimlik numarası: 11 hane + kontrol haneleri.
   - Kart numarası: Luhn denetimi.
   - IBAN: "TR" + mod-97 denetimi.
   - Kullanıcının adı ve adresi: P-03'teki değerlerle karşılaştırma; büyük/küçük harf ve Türkçe harf farklarına duyarsız.
   Kontrol hanesi denetimi, tutar ve tarih gibi alanların yanlışlıkla kapatılmasını azaltır (R-021). Tarih, toplam tutar, kalemler ve satıcı adı kapatılmaz (I-028).
4. **Ön koşul:** ad ya da adres girilmemişse kapatma tamamlanmamış sayılır, belge gönderilmez, nedeni yazılır (I-028, R-011). Kapatma herhangi bir nedenle tamamlanamazsa da belge gönderilmez. Her iki durumda elle kayıt çalışmaya devam eder.
5. **İz bırakmama:** belgenin aslı ve kopyası yalnız bellekte tutulur. Depoya ve galeriye yazılmaz; akış bitince bırakılır (I-010, R-014). Bulunan değerler log'a yazılmaz (R-015).
6. **Metin tanıma kütüphanesi şu koşulları sağlamalı:**
   - Ağa çıkmadan, tamamen telefonda çalışmalı.
   - Türkçe dil verisi uygulamayla birlikte gelmeli, dışarıdan indirilmemeli (R-002).
   Kütüphanenin adı, sürümü ve lisansı 6. adımda seçilip tarihiyle kontrol edilir.
7. **Süre:** 2. iterasyonun başında, kapatma aracından önce 5 sahte fiş ve 5 sahte PDF ile ölçülür (R-032, I-007). 15 saniye tutmazsa bu karar yeniden açılır.

## Alternatifler
- **PDF'i boyayıp PDF olarak göndermek:** Gizli metin katmanında değer kalabilir; I-028'deki "ne görüntüde ne metin olarak okunabilir" ölçütü riske girer.
- **Kapatmayı servise bırakmak:** I-028 ile çelişir; kapatılmamış belge telefondan çıkardı.
- **Yalnız biçim kuralıyla bulmak (kontrol hanesi denetimi olmadan):** Uzun rakam dizileri tutar ya da tarih alanlarını yakalayabilir (R-021).

## Sonuçlar
- I-028 ve I-029 için yapı kurulur. R-011, R-014 ve R-021 çözülür.
- R-009 ve R-010 kabul edilmiş durumda; son güvence kullanıcının kopyaya bakıp onaylamasıdır (I-029).
- Tarayıcıda kamerayla çekilen fotoğrafın galeriye düşüp düşmediği doğrulanamadı (R-014). Kontrol adımında (8) iki telefonda sınanır.
- Aynı çekirdek bilgisayardaki kapatma aracında da kullanılır (K-0007).
