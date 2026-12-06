# 01 · İhtiyaçlar

> Adım 1: Ne istiyorum? Her ihtiyaç numaralıdır ve ölçülebilir bir **kabul kriteri** (acceptance criteria) taşır:
> o ihtiyacın "bitti" sayılması için neyin doğru olması gerektiği. Kontrol adımında (8) bu kriterler tek tek işaretlenir.
> Her iş için geçerli ortak "bitti tanımı" (Definition of Done) ise `04-kurallar.md` içindedir.

Durum: Kullanıcı tarafından onaylandı (2026-12-06).

## Kayıt

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-001 | Gelir ya da gider elle girilir. | Tür (gelir/gider), tarih, toplam tutar ya da kategoriden biri boşsa kayıt oluşmaz ve hangi alanın boş olduğu yazılır. Açıklama, satıcı ve ödeme yöntemi (nakit / kart / havale) boş bırakılabilir. Tutar TL'dir, en fazla iki ondalıkla girilir. Tarih bugünün tarihiyle gelir; bugünden sonraki bir tarih girilirse kayıt oluşmaz ve nedeni yazılır. | Yüksek |
| I-002 | Belgeden okunan kayıtta kalemler saklanır. | Onaylanan bir fişte her kalem ad, adet ve tutarla kayıtta görünür. İndirim eksi tutarlı bir kalem olarak gösterilir ve kalem toplamından düşülür. | Orta |
| I-003 | Kategoriler hazır bir listeyle başlar; kullanıcı yenisini ekleyip adını değiştirebilir. | İlk açılışta gider kategorileri tam olarak şunlardır: market, ulaşım, fatura, yemek, sağlık, diğer. Gelir kategorileri: maaş, kira geliri, diğer. Gelir kaydında yalnızca gelir kategorileri, gider kaydında yalnızca gider kategorileri seçilebilir. Her kaydın tam olarak 1 kategorisi olur. Yeni kategori eklenebilir. Bir kategorinin adı değiştirilince eski kayıtlarda da yeni ad görünür. | Yüksek |
| I-004 | Kategori silinebilir; silmeden önce içindeki kayıtların nereye taşınacağı sorulur. | İçinde kayıt olan bir kategori, hedef kategori seçilmeden silinmez. Silmeden sonra toplam kayıt sayısı değişmez ve kayıtların hepsi hedef kategoride görünür. Boş bir kategori için yalnızca "emin misin?" diye sorulur. Hem gider hem gelir listesindeki "diğer" kategorisi silinemez. | Orta |
| I-005 | Gider belgesi üç yoldan eklenir: kamerayla fiş, galeriden fiş, PDF fatura. | Üç yolun her biriyle en az 1 belge eklenip öneri ekranına ulaşılır. Gelir kaydında belge ekleme yolu bulunmaz. | Yüksek |
| I-006 | Belgeden okunan her şey önce öneri olarak gösterilir; kullanıcı onaylamadan kaydedilmez. | Öneri ekranındaki her alan düzenlenebilir. Onaydan önce kayıt sayısı değişmez. "Vazgeç" seçilirse kayıt oluşmaz. Kategori de öneri olarak gelir ve yalnızca gider kategorilerinden biri olur; kullanıcı onaylar ya da değiştirir. | Yüksek |
| I-007 | Belge okuma süresi. | Kullanıcının kendi telefonunda (orta seviye bir telefon), belge eklendikten sonra öneri ekranı 15 saniyenin altında açılır. Bu süre fiş fotoğrafı ve 1–2 sayfalık PDF fatura için geçerlidir ve I-028'deki kapatma işlemini de kapsar. Ölçüm 5 fiş ve 5 PDF ile yapılır; 10 denemenin 10'u da 15 saniyenin altında kalmalıdır. | Orta |
| I-008 | Okunamayan belgede elle tamamlama yapılabilir. | Hiçbir alan okunamazsa "belge okunamadı" yazar. Belge kısmen okunursa okunan alanlar dolu, okunamayanlar boş gelir; kullanıcı boş alanları elle doldurup kaydedebilir. | Orta |
| I-009 | Kalem toplamı belgedeki toplamla tutmazsa fark gösterilir; kararı kullanıcı verir. | Kalemlerin toplamı belgedeki toplamdan farklıysa öneri ekranında fark TL olarak gösterilir. Kullanıcı toplamı ya da kalemleri düzeltebilir veya farkı olduğu gibi bırakıp kaydedebilir. | Orta |
| I-010 | Belgenin aslı saklanmaz. | Onaydan ya da vazgeçmeden sonra fotoğraf ve PDF, defterin verisinde bulunmaz. Galeriden seçilen asıl fotoğraf silinmez, ona dokunulmaz. | Yüksek |
| I-011 | Kaydedilmiş bir kaydın her alanı düzenlenebilir. | Kalemler dahil her alan değiştirilebilir. Değişiklik, ay özeti yeniden açıldığında toplamlara yansır. | Orta |
| I-012 | Kayıt, onay alındıktan sonra silinir. | "Emin misin?" sorusu onaylanmadan kayıt silinmez. Onaylanınca kayıt listeden ve ay özetinden çıkar. Silinen kayıt geri getirilemez. | Yüksek |
| I-025 | Aynı belge iki kez eklenirse uyarı verilir; kararı kullanıcı verir. | Tarihi, toplam tutarı ve satıcısı mevcut bir kayıtla aynı olan bir belge onaylanmak istenince "bu belge daha önce kaydedilmiş olabilir" uyarısı çıkar. Kullanıcı "yine de kaydet" ya da "vazgeç" seçmeden kayıt oluşmaz. Uyarı fiş ve PDF fatura için geçerlidir. | Orta |
| I-026 | TL olmayan bir belge gelirse uyarı verilir. | Belgede TL dışında bir para birimi görülürse uyarı çıkar. Toplam tutar boş gelir; kalemlerin adı ve adedi dolu, tutarları boş gelir. Kullanıcı TL tutarını elle girmeden kayıt oluşmaz. | Orta |

## Belge okuma koşulları ve gizlilik

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-013 | Her kullanıcı kendi anahtarını girer. | Anahtar girilebilir, değiştirilebilir ve silinebilir. Anahtar telefonda saklanır; telefondan yalnızca I-018'deki gibi belge okuma servisine, kimlik doğrulama için gönderilir. | Yüksek |
| I-014 | Belge okuma bir servisin ücretsiz kullanım hakkıyla çalışır. | Belge okumayı açmak için ücretli bir plan ya da ödeme bilgisi gerekmez. | Yüksek |
| I-015 | Belge okuma yalnızca internet ve anahtar varken açıktır; açık değilse nedeni yazar. | Dört durumun her birinde ayrı bir neden yazılır: internet yok, anahtar girilmemiş, anahtar geçersiz, ücretsiz kullanım hakkı bitmiş. Bu durumların her birinde elle kayıt çalışmaya devam eder. Servis geçici olarak yoğunsa ayrıca "Servis şu an yoğun, biraz sonra tekrar dene." uyarısı yazılır. Servis anahtar için telefonla doğrulama isterse "anahtar geçersiz" nedeninin yanında anahtar kılavuzuna yönlendirilir. | Yüksek |
| I-016 | Belgenin nereye gönderildiği ilk kullanımda söylenir. | İlk belge gönderilmeden önce belgenin gönderileceği servisin adı ve koşullarının kısa bir özeti gösterilir. Bu gösterilmeden hiçbir belge gönderilmez. Sonraki okumalarda tekrar gösterilmez. | Yüksek |
| I-028 | Kişisel bilgiler, belge gönderilmeden önce telefonda kapatılır. | Fiş fotoğrafında ve fatura PDF'inde şu bilgiler belge okuma servisine gönderilmeden önce telefonda kapatılır: TC kimlik numarası, kart numarası, IBAN, kullanıcının adı ve adresi. Sahte verilerle hazırlanmış 10 belgelik deneme setinde (5 fotoğraf, 5 PDF; her belgede bu beş bilginin hepsi var) gönderilen kopyada bu değerlerin hiçbiri ne görüntüde ne metin olarak okunabilir. Belgenin kapatılmamış hali telefondan dışarı gönderilmez. Kapatma tamamlanamazsa belge gönderilmez ve nedeni yazılır; elle kayıt çalışmaya devam eder. Kullanıcının adı ya da adresi defterde girilmemişse kapatma tamamlanamamış sayılır; belge gönderilmez ve nedeni yazılır. Tarih, toplam tutar, kalemler ve satıcı adı kapatılmaz; deneme setinde bu alanlar öneri ekranına gelir. Kullanıcı adını ve adresini deftere kendisi girer; bu bilgiler yalnızca telefonda durur ve yedek dosyasına girmez. | Yüksek |
| I-029 | Kapatılmış kopya, gönderilmeden önce kullanıcıya gösterilir. | Her belgede kapatılmış kopya ekranda gösterilir. Kullanıcı "gönder" demeden belge gönderilmez. "Vazgeç" seçilirse belge gönderilmez, kayıt oluşmaz, elle kayıt çalışmaya devam eder. I-007'deki 15 saniyeye kullanıcının bu ekranda beklediği süre dahil edilmez. | Yüksek |
| I-030 | Uzun ya da büyük belge işlenmez. | 2 sayfadan uzun bir PDF ya da 10 MB'tan büyük bir dosya seçilirse belge işlenmez ve hiçbir yere gönderilmez; nedeni sade Türkçe yazılır. Elle kayıt çalışmaya devam eder. | Orta |

## İnternetsiz çalışma ve verinin yeri

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-017 | Belge okuma dışındaki her şey internetsiz eksiksiz çalışır. | Telefon uçak modundayken şunlar çalışır: kayıt ekleme, düzenleme ve silme; kayıt listesi; ay özeti ve geçmiş aylar; kategori yönetimi; yedek alma ve geri yükleme. | Yüksek |
| I-018 | Kayıtlar yalnızca telefonda durur. | Kayıtlar, kategoriler, kullanıcının adı ve adresi hiçbir sunucuya gönderilmez. Dışarıya yalnızca belge okuma servisine giden veri çıkar: I-028'e göre kapatılmış ve I-029'a göre kullanıcının onayladığı belge, bir de kimlik doğrulama için anahtar. Anahtar başka hiçbir yere gönderilmez. | Yüksek |

## Ay sonu görünümü

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-019 | Ayın toplam geliri, toplam gideri ve aradaki fark gösterilir. | Seçilen takvim ayı için bu üç değer gösterilir. Fark, gelirden gider çıkarılarak hesaplanır. Bir deneme veri setinde elle yapılan hesapla kuruşu kuruşuna aynı çıkar. | Yüksek |
| I-020 | Giderler kategorilere göre toplanır ve her kategorinin geçen aya göre farkı gösterilir. | Her gider kategorisi için ayın toplamı ve geçen aya göre farkı (+/− TL) gösterilir. Geçen ay kaydı olmayan bir kategoride geçen ayın toplamı 0 kabul edilir. Deneme veri setinde elle yapılan hesapla aynı çıkar. | Yüksek |
| I-021 | Geçmiş aylara dönülebilir. | İlk kaydın yapıldığı aya kadar geri gidilebilir. Her ayın özeti yalnızca o ayın kayıtlarından hesaplanır. | Orta |
| I-022 | Yatırım tavsiyesi verilmez. | Hiçbir ekranda yatırım ya da finans ürünü öneren bir metin bulunmaz. Bu, ekran metinleri tek tek gözden geçirilerek doğrulanır. | Yüksek |

## Yedek

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-023 | Kayıtlar dosyaya yedeklenir. | Bütün kayıtlar (kalemler dahil) ve kategoriler tek bir dosyaya yazılır. Dosyada anahtar, kullanıcının adı ve adresi bulunmaz. Dosya yalnızca yedek olarak kullanılır; başka bir programda açılabilmesi gerekmez. | Yüksek |
| I-024 | Yedekten geri yükleme yapılır ve mevcut kayıtların yerini alır. | Geri yüklemeden önce "telefondaki kayıtlar silinecek, emin misin?" diye sorulur. Onaylanırsa geri yükleme sonrasında kayıt sayısı, kategoriler ve ay toplamları yedeğin alındığı andakiyle aynıdır. Telefondaki anahtar, kullanıcının adı ve adresi korunur. Bozuk ya da yanlış bir dosya seçilirse telefondaki kayıtlar hiç değişmez. | Yüksek |

## Geliştirme aracı (bilgisayarda; uygulamanın parçası değil)

| No | İhtiyaç | Kabul kriteri | Öncelik |
| --- | --- | --- | --- |
| I-027 | Gerçek bir belgedeki kişisel bilgiler, belge `girdiler/` klasörüne konmadan önce kullanıcının bilgisayarında kapatılır. | Araç kullanıcının bilgisayarında çalışır ve hiçbir dış servise veri göndermez. Fiş fotoğrafında ve fatura PDF'inde şu bilgileri kapatır: TC kimlik numarası, kart numarası, IBAN, kullanıcının adı ve adresi. I-028'deki 10 belgelik sahte deneme setinde kapatılmış kopyada bu değerlerin hiçbiri ne görüntüde ne metin olarak okunabilir. Kapatılmış kopya yeni bir dosyadır; asıl dosya `ozel/` içinde, araç çalışmadan önceki haliyle birebir aynı kalır. Araç `girdiler/` klasörüne yazmaz. Ekrana yalnızca kaç yerin kapatıldığını yazar (örneğin "7 yer kapatıldı"); bulduğu değerleri ne ekrana ne herhangi bir dosyaya (kayıt/log dahil) yazar. Kapatılacak yer bulunamazsa "0 yer kapatıldı" yazar ve kopyayı yine oluşturur. Kullanıcının adı ve adresi araca kullanıcı tarafından verilir ve `ozel/` dışına çıkmaz. | Yüksek |

## Açık sorular
<!-- Henüz cevaplanmamış sorular. Cevaplandıkça yukarıya taşınır. -->
- Kayıt listesinde arama ve süzme (tarih, kategori, tutar). Kullanıcı kararıyla şimdilik eklenmedi.
- Defter açılırken kilit (PIN ya da parmak izi). Kullanıcı kararıyla şimdilik eklenmedi.
- Uzun süredir yedek alınmadıysa hatırlatma. Kullanıcı kararıyla şimdilik eklenmedi.

## Değişiklik talepleri
> Kapsam onaylandıktan sonra gelen her yeni istek buraya yazılır ve aynı adımlardan geçer:
> ihtiyaç + kabul kriteri → risk kontrolü → plan → yap → kontrol. Doğrudan işe atlanmaz.

| Tarih | Talep | Gerekçe / kimden | Durum (bekliyor / onaylandı / reddedildi / tamamlandı) |
| --- | --- | --- | --- |
| 2026-12-06 | Kira ve abonelikler gibi düzenli giderler her ay kendiliğinden eklensin. | Kullanıcı. Not: "kendiliğinden" ifadesi `00-amac.md` "Ne YAPMIYORUZ?" listesindeki "Kullanıcı onayı olmadan otomatik kayıt oluşturmak" maddesiyle çatışabilir; onaysız mı, öneri + onay mı olacağı açık. Gider kategorilerinde "kira" yok ("kira geliri" gelir kategorisi); kira giderinin kategorisi açık. | bekliyor |
| 2026-12-06 | I-018: anahtarın belge okuma servisine gönderildiği yazılsın. | Kullanıcı; 2. adımda bulunan tutarsızlık (I-018 ile I-015). | onaylandı |
| 2026-12-06 | I-029: kapatılmış kopya gönderilmeden önce gösterilip onaylansın. | Kullanıcı; R-009, R-010 kararı. | onaylandı |
| 2026-12-06 | I-028: ad ya da adres girilmemişse kapatma tamamlanamamış sayılsın. | Kullanıcı; R-011 kararı. | onaylandı |
| 2026-12-06 | I-006: belgeden gelen kayıtta kategori de öneri olarak gelsin. | Kullanıcı; R-024 kararı. | onaylandı |
| 2026-12-06 | I-013: anahtarın telefonda saklandığı ve yalnızca belge okuma servisine kimlik doğrulama için gönderildiği yazılsın. | Kullanıcı; I-018 değişikliğinden sonra dokuman-bekcisi'nin bulduğu tutarsızlık (I-013 ile I-018). | onaylandı |
| 2026-12-06 | I-024: aynı telefonda geri yüklemede kullanıcının adı ve adresi de korunsun (açık sorudan kabul kriterine taşındı). | Kullanıcı; 3. adım soruları, R-011 (K-0004). | onaylandı |
| 2026-12-06 | Yeni I-030: 2 sayfadan uzun PDF ya da 10 MB'tan büyük dosya işlenmesin, gönderilmesin, nedeni yazılsın. | Kullanıcı; 3. adım soruları, R-006 (K-0010). | onaylandı |
| 2026-12-06 | I-016: servisin adının yanında koşullarının kısa bir özeti de gösterilsin. | Kullanıcı; tutarlılık denetçisinin bulgusu üzerine Claude'un önerisi (K-0002). | onaylandı |
| 2026-12-06 | I-015: servis yoğunken "Servis şu an yoğun" uyarısı yazılsın; telefonla doğrulama hatasında anahtar kılavuzuna yönlendirilsin. | Kullanıcı; tutarlılık denetçisinin bulgusu üzerine Claude'un önerisi (K-0003, R-031). | onaylandı |
