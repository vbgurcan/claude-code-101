# 0007 · Kapatma aracı, uygulamanın kapatma çekirdeğini kullanır

- **Tarih:** 2026-12-06
- **Durum:** Onaylandı (kullanıcı, 2026-12-06)
- **Dayandığı ihtiyaç / risk:** I-027, I-028, R-016, R-009

> Bir karar değişirse bu dosyayı silme. Durumunu "Yerini aldı" yap ve yeni bir karar kaydı aç.

## Bağlam
Geliştirme sırasında gerçek bir belgedeki kişisel bilgiler, belge `girdiler/` klasörüne konmadan önce kullanıcının bilgisayarında kapatılmalı (I-027). Aracı kullanıcı çalıştırır ve kopyaya gözle bakar (04-kurallar, çalışma kuralları 1–4). Uygulamadaki kapatma (I-028) aynı beş bilgiyi kapatır ve aynı 10 belgelik deneme setiyle ölçülür.

## Karar
1. Kapatma aracı (P-12), uygulamanın kapatma çekirdeğini (P-08) ve P-07'deki PDF→görüntü dönüştürmesini kullanır. Bulucular, boyama ve dönüştürme tek bir yerde yazılır; iki yerde ayrı ayrı yazılmaz.
2. Kapatılmış kopya bir görüntü dosyasıdır; PDF'te sayfa başına bir görüntü üretilir. Böylece boyanan bir değer gizli metin katmanında kalamaz (K-0006).
3. Araç kullanıcının bilgisayarında ağsız çalışır; hiçbir dış servise veri göndermez.
4. Araç asıl dosyayı yalnız okur. Kapatılmış kopyayı yeni bir dosya olarak `girdiler/` dışına yazar. Ekrana yalnız kaç yer kapatıldığını yazar ("N yer kapatıldı"); bulduğu değerleri ne ekrana ne bir dosyaya yazar (I-027).
5. Ad ve adres araca kullanıcı tarafından verilir ve `ozel/` dışına çıkmaz (I-027).
6. Aracın çalışma biçimi (komut satırı ya da yerel bir sayfa) 6. adımda seçilir.

## Alternatifler
- **Ayrı bir kapatma aracı yazmak:** İki ayrı kod iki ayrı hata kaynağı olurdu. Deneme setinde geçen biri, diğerinde kaçırabilirdi.
- **Hazır bir dış araç:** Ağa çıkıp çıkmadığı ve değer yazıp yazmadığı ayrıca doğrulanmalıydı; I-027'deki "değerleri hiçbir yere yazmaz" ölçütünü sağlamak zorlaşırdı.

## Sonuçlar
- R-016 için teknik karşılık oluşur; asıl güvence 04-kurallar'daki dört çalışma kuralıdır.
- Çekirdekteki bir iyileştirme hem uygulamaya hem araca yansır.
- Araç, 2. iterasyonda süre denemesinden sonra yapılır (03-yapi, iterasyon sırası).
