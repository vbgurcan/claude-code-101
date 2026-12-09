# Bölüm 4 · Prompt'lar ve cevaplarım

Claude Code Masterclass 101, 4. bölüm: ihtiyaçlar ve riskler. Videoda gönderdiğim bütün mesajlar, kayıttaki sırasıyla. "Sıra sizde" bölümünde aynı mesajları kullanırsanız sonraki bölümlerde aynı projeyle ilerleriz.

- Başlangıç dosyası (3. bölüm sonu): https://github.com/vbgurcan/claude-code-101/archive/refs/tags/bolum-03.zip
- Bu bölümün sonu: https://github.com/vbgurcan/claude-code-101/archive/refs/tags/bolum-04.zip

Claude'un soruları her seferinde aynı sırayla ya da aynı sözlerle gelmeyebilir. Cevabı sorunun konusuna göre seçin.

## 1. adım · İhtiyaçlar (birinci oturum)

**Altı parçalı prompt** (yeni oturum, mod Manual):

```text
Hedef: Dokuz adımın 1. adımını bitirelim. Amaç yazıldı; şimdi Ev Bütçesi'nin ihtiyaçlarını ve kabul kriterlerini birlikte çıkaralım.
Rol: Deneyimli bir iş analistisin; ben müşteriyim.
Bağlam: Amaç ve kapsam docs/00-amac.md dosyasında. Herkes defterini kendi telefonunda, kendi verisiyle tutacak; ben de öyle. Bir sunucu işletmek ve kimsenin verisini tutmak istemiyorum. Belge okuma ücretsiz bir yolla çalışmalı.
Sınır: Henüz kod yazma, teknoloji ya da yapı seçme. Soruları tek tek sor. Benim söylemediğim bir ihtiyacı kendin ekleme; önermek istersen "Öneri:" diye ayrı sor.
Doğrulama: Her ihtiyacın ölçülebilir bir kabul kriteri olsun. "Hızlı", "kolay" gibi ölçülemeyen bir kelime görürsen bana sor ve sayıya çevir.
Çıktı: Sorular bitince docs/01-ihtiyaclar.md taslağını (I-001'den numaralı, kabul kriterli, öncelikli) ve 00-amac.md'deki "Ne YAPMIYORUZ" listesine eklenecekleri sohbette göster. Onaylamadan hiçbir dosyaya yazma.
```

**Sorulara cevaplarım** (öneri düğmelerine basmadım, cevapları yazdım):

1. Bir kayıt neyi içerir?
```text
Zorunlu: tür (gelir ya da gider), tarih, toplam tutar ve kategori. İsteğe bağlı: açıklama, satıcı, ödeme yöntemi (nakit, kart, havale). Belgeden okunduysa kalemler de dursun: ad, adet, tutar.
```
2. Belgenin aslı saklansın mı?
```text
Hayır. Belge okunsun, kayıt kalsın; fotoğrafın ve PDF'in kendisi saklanmasın.
```
3. Kategoriler
```text
B. Hazır liste şöyle başlasın: market, ulaşım, fatura, yemek, sağlık, diğer. Kendi kategorimi ekleyip düzenleyebileyim. Bir fişin tek kategorisi olsun; fişteki deterjan da market sayılsın. Gelir kategorileri ayrı olsun: maaş, kira geliri, diğer.
```
4. Kategori silme
```text
C. Silinebilsin; silmeden önce kayıtların hangi kategoriye taşınacağını bana sorsun.
```
5. Belgeden okunan bilgiler nasıl kaydedilsin?
```text
B. Fişi kamerayla ya da galeriden, faturayı PDF olarak ekleyeyim. Okunan her şey önce bana öneri olarak gelsin; ben onaylamadan kaydedilmesin. Okuması hızlı olsun. Belge okunamazsa okunamadığını söylesin; okuyabildiği alanlar dolu kalsın, gerisini elle gireyim. Kalemlerin toplamı fişin toplamını tutmazsa farkı göstersin, kararı ben vereyim. İndirim eksi kalem sayılsın.
```
6. "Hızlı" kaç saniye demek?
```text
Fiş fotoğrafında da 1–2 sayfalık fatura PDF'inde de belgeyi ekledikten sonra öneri ekranı 15 saniyenin altında açılsın. Kendi telefonumda ölçülsün; marka önemli değil, sıradan bir orta seviye telefon say.
```
7. İnternet bağlantısı
```text
Elle kayıt, kayıtlara bakma ve ay sonu görünümü internet yokken de eksiksiz çalışsın. Belge okuma yalnız internet ve anahtar varken açık olsun; değilse nedenini yazsın.
```
8. "Anahtar" ne demek?
```text
Her kullanıcı kendi anahtarını kendisi alıp girsin. Ücretsiz bir yol olsun: bir servisin ücretsiz kullanım hakkıyla çalışsın; hak biterse okuma kapansın ve nedenini yazsın, elle kayıt çalışmaya devam etsin. Fotoğrafın ya da PDF'in okunmak için dış servise gitmesini kabul ediyorum; ilk kullanımda nereye gittiği bana söylensin.
```
9. Ay sonu görünümü
```text
Ayın toplam geliri, toplam gideri ve aradaki fark; giderlerin kategorilere göre toplamı ve geçen aya göre farkı. Dönem takvim ayı olsun; geçmiş aylara da dönüp bakabileyim. Yatırım tavsiyesi vermesin.
```
10. Kayıt düzeltme ve silme
```text
Varsayımın doğru. Kaydın her alanı, kalemler dahil, düzenlenebilsin. Silmede B olsun: önce "emin misin?" diye sorsun, sonra silsin.
```
11. Telefon değişirse ya da kaybolursa
```text
B. Yalnız telefonumda dursun. Telefonu değiştirirsem ya da tarayıcının verisi silinirse kaybolmasın diye kayıtları dosyaya yedekleyip geri yükleyebileyim. Dosya yalnız yedek olarak kalsın; Excel'de açılması gerekmiyor.
```
12. Geri yükleme nasıl çalışsın?
```text
A. Kategoriler yedeğe girsin, anahtar girmesin; yeni telefonda anahtarı yeniden gireyim. Kalan küçük ayrıntılarda makul bir varsayım yap; taslakta bunları açık soru olarak göster.
```

**Taslaktaki açık sorulara cevabım:**

```text
Açık sorulara cevaplarım:
1. Evet, bütün tutarlar TL ve kuruşlu. Döviz kapsam dışı; TL olmayan bir belge gelirse uyarsın, tutarı TL olarak elle gireyim.
2. Evet. Ayrıca gelecek bir tarih kabul edilmesin.
3. Gelir belgesi okunmasın; geliri elle gireceğim.
5. Evet; ama "diğer" kategorisi silinemesin.
9. Evet, kategori yönetimi, yedek alma ve geri yükleme de internetsiz çalışsın.
11. Yalnız örnekti; nerede çalışacağına 3. adımda karar veririz.
Kalanlarda (4, 6, 7, 8, 10) varsayımlarını onaylıyorum.
Öneriler: Aynı fiş iki kez eklenirse uyarsın, kararı ben vereyim; bunu kabul kriteriyle ekle. Arama ve süzme, açılış kilidi ve yedek hatırlatması şimdilik eklenmesin, açık soru olarak kalsın.
Bunları taslağa işle; taslağı şimdi yeniden gösterme.
```

**Claude'un bilemeyeceği iki ihtiyaç:**

```text
Taslakta iki ihtiyaç eksik; bunları sen bilemezdin.
Birincisi, geliştirirken kullanacağımız küçük bir araç. Gerçek bir fişi ya da faturayı girdiler klasörüne koymadan önce TC kimlik numarasını, kart numarasını, IBAN'ı, adımı ve adresimi benim bilgisayarımda kapatsın. Belgeyi sen okuma; aracı sen yaz, belgeyi araç kapatsın. Kapatılmış kopya yeni bir dosya olsun, aslı ozel klasöründe kalsın. Aracı ben çalıştırırım, sen çalıştırmazsın; kopyayı girdiler klasörüne de ben koyarım. Araç bulduğu bilgiyi ekrana yazmasın, yalnız kaç yeri kapattığını söylesin.
İkincisi, aynı kapatma uygulamanın içinde de olsun: fişin fotoğrafı ya da faturanın PDF'i okunmak için gönderilmeden önce bu bilgiler telefonda kapatılsın.
İkisini kabul kriteriyle ihtiyaçlara ekle ve taslağı yeniden göster.
```

**Kapı 1** (açık sorulardaki numaralar sizin taslağınızda farklıysa kendi taslağınıza göre yazın):

```text
Açık sorulardaki varsayımlarını onaylıyorum (4–6, 8–13, 15, 16); öncelikleri de onaylıyorum. 14: Ad ve adres yedek dosyasına girmesin; yeni telefonda yeniden gireyim. İki öneriyi de kabul ediyorum: aracı "Ne üretilecek?" bölümüne ekle; üç çalışma kuralı 4. adımda 04-kurallar.md'ye yazılsın.
İhtiyaçları ve kapsamı onaylıyorum. 01-ihtiyaclar.md'yi yaz ve 00-amac.md'deki "Ne YAPMIYORUZ" listesini güncelle. 01-ihtiyaclar.md'deki "Açık sorular" ve "Değişiklik talepleri" bölümlerini şablondaki yapısıyla koru.
```

**Değişiklik talebi:**

```text
Aklıma bir şey geldi: kira ve abonelikler gibi düzenli giderler her ay kendiliğinden eklensin.
```

```text
Şimdi çözme. Yalnız "Değişiklik talepleri" tablosuna "bekliyor" durumuyla yaz. Bulduğun çelişkiyi ve kira kategorisini gerekçe sütununa kısa not olarak ekle; bu talebi sonra ele alacağız.
```

## 2. adım · Riskler (ikinci oturum)

**Risk prompt'u** (kenar çubuğunda ev-butcesi yanındaki + ile yeni oturum):

```text
Dokuz adımın 2. adımı: neler ters gidebilir? docs/00-amac.md ve docs/01-ihtiyaclar.md dosyalarını oku.
Şu başlıklarda riskleri çıkar: güvenlik, gizlilik ve kişisel bilgi, belgenin yanlış okunması, maliyet ve kota.
Her risk için olasılık, etki, önerilen önlem ve etkilediği ihtiyacın numarası olsun.
Çıktı: docs/02-riskler.md taslağını sohbette göster. Kararları (çöz, kabul et, ertele) ben vereceğim; onaylamadan yazma.
```

**Claude'un görmediği iki risk:**

```text
Listede bulamadığım riskler var. Bunları ekle ve taslağı yeniden göster:
- Telefon kaybolur, bozulur ya da değişirse ve yedek alınmadıysa bütün kayıtlar kaybolur; defterin tek kopyası telefonda. Önlem: yedek alma ve geri yükleme (I-023, I-024).
- Fişin altındaki KDV satırları kalem değildir, toplamın içindedir. Model onları kalem sanıp kalem toplamına eklerse toplam yanlış çıkar. Önlem: KDV satırı kalem sayılmaz; örnek fişle test edilir.
```

**Kapı 2 · risk kararlarım** (risk numaraları sizin taslağınızda farklıysa kararı riskin konusuna göre verin):

```text
Kararlarım: R-001 çöz, R-002 çöz, R-003 kabul et, R-004 kabul et, R-005 çöz, R-006 ertele, R-007 çöz, R-008 çöz, R-009 kabul et, R-010 kabul et, R-011 çöz, R-012 ertele, R-013 çöz, R-014 çöz, R-015 çöz, R-016 çöz, R-017 çöz, R-018 çöz, R-019 çöz, R-020 çöz, R-021 çöz, R-022 çöz, R-023 çöz, R-024 çöz, R-025 kabul et, R-026 kabul et, R-027 ertele, R-028 ertele, R-029 çöz, R-030 çöz, R-031 kabul et, R-032 ertele, R-033 ertele, R-034 çöz, R-035 çöz.
Notlarım:
- R-009 ve R-010: Kapatma bir bilgiyi kaçırabilir; bunu kabul ediyorum. Önlem: kapatılmış kopya gönderilmeden önce bana gösterilsin, ben bakıp onaylayayım.
- R-011: Ad ve adres girilmemişse bu "kapatma tamamlanamadı" sayılsın, belge gönderilmesin.
- R-024: Belgeden gelen kayıtta kategori de öneri olarak gelsin, ben onaylayayım.
- R-004: Yedek dosyasını nerede sakladığım benim sorumluluğum.
- Ertelenenler 3. adımda, servis ve yapı seçilirken yeniden açılsın.
- I-018'deki anahtar tutarsızlığını önerdiğin gibi düzelt.
- "Öneri (yeni ihtiyaç)" yazan diğer önlemleri şimdilik ekleme.
Kararları tabloya işle ve taslağı göster.
```

**Onay:**

```text
I-029'daki I-007 cümlesini kabul ediyorum; R-016'daki maddeyi 4. adımda konuşuruz. Kararlarım bu şekilde. 02-riskler.md'yi yaz; sürüm 1 ve bugünün tarihi olsun. 01-ihtiyaclar.md'ye yalnız Taslak 2'deki dört değişikliği "onaylandı" durumuyla işle; bunların dışında yeni ihtiyaç ekleme. 02-riskler.md'deki "Değişiklik geçmişi" bölümünü koru: bir riskin kararı sonra değişirse eski satır silinmez, oraya yazılır.
```

**Doküman bekçisinin bulduğu tutarsızlık:**

```text
Evet, I-013'ü önerdiğin metinle düzelt ve Değişiklik talepleri tablosuna "onaylandı" durumuyla bir satır ekle.
```
