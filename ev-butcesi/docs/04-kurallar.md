# 04 · Kurallarım

> Adım 4: Mesleğinin kuralları. Claude her üretimde bunlara uyar.
> Ders çıkarma adımında (9) kalıcı dersler buraya eklenir.

- **Tarih:** 2026-12-06 · **Durum:** Onaylandı (kullanıcı, 2026-12-06)

## Mesleğimin kuralları

### Gerçek belgelerle çalışma (R-016)
Kullanıcı ilk üç kuralı 2026-12-06'da (1. adım), dördüncüsünü 2026-12-06'da (3. adım soruları) onayladı.
1. Claude gerçek bir fişi ya da faturayı okumaz.
2. Belge kapatma aracını (I-027) Claude çalıştırmaz; kullanıcı çalıştırır.
3. Kapatılmış kopyayı `girdiler/` klasörüne kullanıcı koyar.
4. Kullanıcı kopyayı `girdiler/` klasörüne koymadan önce ona gözle bakar. Beş bilgiden (TC kimlik no, kart no, IBAN, ad, adres) hiçbiri okunamamalıdır.

### Gizli bilgi ve dış bağlantılar
5. Testlerde yalnız sahte veri kullanılır. Gerçek anahtar koda, depoya ya da log'a girmez (R-001, R-008).
6. Bir kütüphane eklenmeden önce ağ erişimine bakılır. Analitik, çökme raporu ve reklam kütüphanesi eklenmez. Eklenen kütüphanenin sürümü ve lisansı tarihiyle yazılır (R-002).
7. Belge okuma servisine bağlı kod yalnız P-10 "belge okuyucu" parçasında durur. Servisin adı ve adresi yalnız orada tanımlanır; başka parçalar oradan alır (R-027, K-0003).
8. Hassas değerler (anahtar, belge metni, okunan değerler, ad, adres) log'a ve hata mesajına yazılmaz (R-015, R-001).
9. Yayın hesabına yalnız kullanıcı erişir; Claude yayınlamaz. Hesapta iki adımlı doğrulama açıktır (R-036, K-0009).
10. Servisin koşulları, kotası ve fiyatı her sürümden önce resmî sayfasından yeniden kontrol edilir ve kontrol tarihiyle yazılır. Kontrol edilemeyen bilgi "doğrulanamadı" diye yazılır (R-027, R-012, CLAUDE.md doğruluk kuralları).

## Bitti tanımı (Definition of Done)
> Her ihtiyacın kendi kabul kriterine ek olarak, HER iş için geçerli ortak şartlar.

- İlgili ihtiyacın kabul kriteri karşılandı ve kanıtı (test çıktısı ya da ölçüm) gösterildi.
- Her parça, karar ya da plan adımı dayandığı ihtiyaç ya da risk numarasını taşıyor.
- Değişen dokümanlar güncellendi.
- `dokuman-bekcisi` çalıştırıldı; bulgu yok ya da bulgular kapatıldı.
- Tasarımdan sonra ve teslimden önce `tutarlilik-denetcisi`, her iterasyonun sonunda `test-denetcisi`, yayından ve teslimden önce `guvenlik-denetcisi` çalıştırıldı.
- Yeni ya da değişen ekran metinleri sade Türkçe ve I-022'ye uygun.
- Ağa dokunan bir değişiklikte, uygulamanın yalnız belge okuma servisinin adresine bağlandığı görüldü (R-002, I-018).
- Depoda gerçek belge, gerçek anahtar ya da kişisel bilgi yok.
- "Bitti" denirken neyin doğrudan görüldüğü (dosya, komut çıktısı, test) ve neyin yorumlandığı ayrı yazıldı.
- Kullanıcı onayladı.

## Biçim kuralları
- Kullanıcının gördüğü her metin sade Türkçedir. Servisin ham hata mesajı gösterilmez; I-015'teki nedenlere çevrilerek gösterilir (kullanıcı kuralı, 2026-12-06).
- Tutar "1.234,56 TL", tarih "GG.AA.YYYY" biçiminde gösterilir (kullanıcı onayı, 2026-12-06).
- Dokümanlar Türkçe yazılır; koddaki adlar (değişken, fonksiyon, dosya) İngilizcedir (kullanıcı onayı, 2026-12-06).

## Dosya adları
- Küçük harf, kelimeler arasında tire, boşluk ve Türkçe karakter yok: `ekim-gider-tablosu.xlsx`.
  Neden: "Turkish I problem" (ı/I, i/İ büyük-küçük harf dönüşümü), bozuk görünen karakterler ve web adresleri.
- Sabit ve az sayıdaki çekirdek dokümanlar iki haneli: `00-` … `09-` (bu set büyümez).
- Sayısı büyüyen seriler (kararlar) dört haneli: `0001-`, `0002-` … `9999-`. Baştaki sıfırlar sıralamayı korur;
  genişliği baştan cömert seçeriz, çünkü sonradan değiştirmek bütün dosyaların adını ve linklerini değiştirmek demektir.
- Planlar ve dersler tarihle başlar: `2026-10-15-...`; aynı gün birden fazlaysa `2026-10-15-02-...`.
- Ham malzeme `girdiler/` altında ve değiştirilmez; teslim edilen her şey `ciktilar/` altında.
- **Açık soru (2026-12-06):** `docs/planlar/0000-plan-sablonu.md` ve `docs/dersler/0000-ders-sablonu.md` `0000-` ile başlıyor; yukarıdaki kural planların ve derslerin tarihle başlamasını istiyor. Şablonlar bu kurala bağlı mı, yoksa istisna mı? Kullanıcı kararıyla bu adımda adlarına dokunulmadı.

## Öğrenilen dersler (kalıcı)
<!-- docs/dersler/ altındaki retrolardan onaylananlar. -->
-
