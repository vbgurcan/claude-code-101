# Bölüm 5 · Prompt'lar ve cevaplarım

Claude Code Masterclass 101, 5. bölüm: yapı, kurallar ve plan (dokuz adımın 3–6. adımları). Videoda gönderdiğim bütün mesajlar ve sorulara verdiğim cevaplar, kayıttaki sırasıyla. "Sıra sizde" bölümünde aynı cevapları kullanırsanız sonraki bölümlerde aynı projeyle ilerleriz.

- Başlangıç dosyası (4. bölüm sonu): https://github.com/vbgurcan/claude-code-101/archive/refs/tags/bolum-04.zip
- Bu bölümün sonu: https://github.com/vbgurcan/claude-code-101/archive/refs/tags/bolum-05.zip

Claude'un soruları her seferinde aynı sırayla ya da aynı sözlerle gelmeyebilir. Cevabı sorunun konusuna göre seçin. Soru kartında "(Önerilen)" yazan seçenek kendiliğinden seçili gelir; aşağıda "seçtim" dediğim yerde başka bir şey yazmadım.

## Hazırlık

Yeni bir oturum, mod **Manual**. Model menüsünde **Opus**, effort **High** (değiştirmedim). Sonra mod menüsünden **Plan**.

## 3, 4 ve 5. adım · Yapı, kurallar, kararlar (Plan modu)

**Altı parçalı prompt:**

```text
Hedef: Dokuz adımın 3, 4 ve 5. adımlarını bitirelim: Ev Bütçesi nasıl yapılacak, hangi kurallarla ve neden böyle.
Rol: Deneyimli bir yazılım mimarısın; ben müşteriyim, kararları ben veriyorum.
Bağlam: İhtiyaçlar docs/01-ihtiyaclar.md, riskler docs/02-riskler.md dosyasında; ikisi de onaylı. Riskler dosyasındaki "3. adımda yeniden açılacaklar" listesini bu adımda konuşacağız. R-016'daki çalışma kuralları 04-kurallar.md'ye yazılmayı bekliyor. Belge okuma servisi ileride değiştirilebilmeli; uygulamayı tek bir servise kilitlemek istemiyorum. Benim kuralım: kullanıcının gördüğü her metin sade Türkçe olsun.
Sınır: Kod yazma, hiçbir şey kurma. Önce açık kalan konuları bana tek tek sor. Servisin koşulları, ücretsiz kota ve fiyat gibi değişebilen bilgileri servisin resmî sayfasından kontrol et ve kontrol tarihini yaz; kontrol edemiyorsan "doğrulanamadı" yaz. İhtiyaçlarda olmayan bir şey eklemek istersen "Öneri:" diye ayrı sor.
Doğrulama: Yapıdaki her parça ve her karar dayandığı ihtiyacı ya da riski numarasıyla göstersin. "Çöz" denen her riskin yapıda bir karşılığı olsun.
Çıktı: Tek bir plan: docs/03-yapi.md, docs/04-kurallar.md (bitti tanımı dahil), her önemli karar için docs/kararlar/ altında bir karar kaydı (karar şablonundaki biçimde; durumu ben onaylayana kadar "Önerildi") ve 02-riskler.md'de değişen kararlar (eski karar silinmeden, değişiklik geçmişine yazılarak).
```

**Claude sormadan web sayfası okumaya kalkınca** (on sekiz sayfa onay bekliyordu): Stop'a bastım ve şunu gönderdim:

```text
Dur. Prompt'ta önce açık konuları bana tek tek sormanı istedim. Önce soruları sor. Platformu ve servisi birlikte seçtikten sonra yalnız seçilen servisin resmî sayfalarına bak.
```

**Sorulara cevaplarım:**

1. Ev Bütçesi hangi telefonda çalışacak? (Other)
```text
Mağazaya koymak istemiyorum. Android'de de iPhone'da da tarayıcıdan açılıp ana ekrana eklenen bir uygulama olsun; iki telefon için tek kod.
```
2. Servisin değişebilmesi ne demek? → **Kodda tek yer (Önerilen)** seçtim.
3. Ayda kaç belge? (Other)
```text
Ayda en fazla 60 fiş ve 10 PDF fatura.
```
4. Hangi servisle başlayalım? → **Google Gemini API** seçtim. Ardından gelen web sayfası kartlarının hepsi Google'ın resmî sayfalarıydı; her birine **Allow once**. Başka bir siteye kart gelirse **Deny**.
5. Servisin veri koşulları (Gemini'de kalalım mı?) (Other)
```text
Kabul ediyorum. Servise yalnız kapatılmış kopya gidiyor; kullanıcı göndermeden önce görüp onaylıyor (I-029) ve servisin adı ilk kullanımda söyleniyor (I-016). Koşulları ve kontrol tarihini karar kaydına yaz; R-012'nin kararını buna göre güncelle.
```
6. Anahtar nerede saklansın? → **Kabul, önlemi güncelle** seçtim.
7. Uygulamanın dosyaları nereden yayınlansın? → **Ücretsiz statik yayın (Önerilen)** seçtim.
8. Tarayıcı defteri siler mi, bulut yedeği kopyalar mı? → **Hayır, doğrulanamadı yaz** seçtim (telefonda sınayacağız).
9. Büyük ya da bozuk PDF? → **Sınırı aşan reddedilsin (Önerilen)** seçtim.
10. Kopyaya gözle bakmak kural olsun mu? → **Evet, kural olsun** seçtim.
11. Ad ve adres bilgisi? → **Korunsun (Önerilen)** seçtim.
12. Ücretsiz kota sayıları? → **Ben bakarım, sonra karar** seçtim.
13. 15 saniye ölçütü (Other)
```text
Ölçmeden karar vermeyelim, ama planın ilk işi olmasın. İkinci iterasyonun başında, kapatma aracından önce 5 sahte fiş ve 5 sahte PDF ile küçük bir deneme yapılsın; süre orada ölçülsün. 15 saniye tutmazsa yapı kararlarına geri dönelim.
```

**Planı okudum, Revise ile üç ek gönderdim:**

```text
Üç ek:
1. R-012'ye ve 0002 karar kaydına ikinci engeli karar olarak yaz: koşullar API'yi geliştiriciler için tanımlıyor, tüketici kullanımı için değil. Uygulamayı yalnız kendi evimiz, kendi anahtarımızla kullanacak; mağazaya koymuyoruz, başkasına dağıtmıyoruz. Koşulların buna izin verip vermediğini doğrulayamadıysan "doğrulanamadı" yaz.
2. KVKK değerlendirmesini şimdilik ertele; yayına almadan önce, kontrol adımında yeniden bakalım. Bunu R-012'ye yaz.
3. Plandaki önerileri onaylıyorum: R-036 ve iki adımlı doğrulama, tutar ve tarih biçimi, Türkçe doküman ve İngilizce kod adları, 10 MB sınırı.
```

Yeni planda üç satırı gördükten sonra **Accept**. Claude dosyaları yazdı, iki denetçiyi kendiliğinden çalıştırdı.

**Denetçilerin sorusu** (veri kaybı ve bulut yedeği riskleri "Çöz" mü kalsın?) → **Ertele olsun** seçtim.

**Kalan kararlar:**

```text
Kalan kararlar:
1. Üç öneriyi onaylıyorum: koşulların kısa özeti, "Servis şu an yoğun" uyarısı ve telefonla doğrulama hatasında anahtar kılavuzu.
2. 00-amac.md'deki cümleye "(I-028'deki beş bilgi)" eklensin.
3. Şablon adlarına bu adımda dokunma; bunu açık soru olarak yaz.
Düzelttiğin satırları göster.
```

**Kapı 3:**

```text
Kapı 3: yapıyı, kuralları ve karar kayıtlarını onaylıyorum. 03-yapi, 04-kurallar ve 0001–0010 karar kayıtlarının durumunu "Onaylandı" yap, tarihini yaz.
```

## 6. adım · Plan (aynı oturum, yeniden Plan modu)

**Altı parçalı prompt:**

```text
Hedef: Dokuz adımın 6. adımı: işi iterasyonlara bölüp ilk iterasyonun planını çıkaralım.
Rol: Deneyimli bir yazılım ekibi liderisin; ben müşteriyim.
Bağlam: İhtiyaçlar, riskler, yapı, kurallar ve kararlar docs klasöründe, onaylı. Önce çalışan en küçük hâli istiyorum; belge okuma ilk iterasyonda olmasın.
Sınır: Kod yazma, hiçbir şey kurma. Planı docs/planlar/0000-plan-sablonu.md biçiminde hazırla.
Doğrulama: Her adım karşıladığı ihtiyacı numarasıyla ve nasıl doğrulanacağını (hangi kabul kriteri, hangi test) yazsın.
Çıktı: Önce iterasyonların listesi, her birinde hangi ihtiyaçların olduğu; sonra ilk iterasyonun adım adım planı. Onaylarsam docs/planlar/ altına bugünün tarihiyle (YYYY-AA-GG-iterasyon-1.md) kaydet.
```

**Sorulara cevaplarım:**

1. İlk iterasyon ne kadar küçük olsun? → **Defter + yedek (Önerilen)** seçtim.
2. Yayın hizmeti? → **GitHub Pages** seçtim. Gelen web sayfası kartlarının hepsi `docs.github.com`; her birine **Allow once**.
3. Programlama dili, veritabanı kütüphanesi ve test aracı ne zaman seçilsin? → **Planın ilk adımında (Önerilen)** seçtim.
4. Ücretsiz hesapta yayın yalnız herkese açık depodan; hangi dosyalar açık olsun? → **Yalnız yayın dosyaları (Önerilen)** seçtim.

Planı okudum (iterasyonlar, ilk iterasyonun on dört adımı, her adımın ihtiyacı ve doğrulaması), Revise gerekmedi, **Accept**. Plan `docs/planlar/` altına tarihli adıyla yazıldı.

## Tezgâhı temizlemek

```text
/context
```

```text
/clear
```

```text
/context
```

Temizlemeden önce sorduğum tek soru: önemli olan her şey dosyada mı? Sonunda oturumu arşivledim.
