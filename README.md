# vaka-hazirlama

Claude için öğretim vakası (örnek olay) hazırlama skill'i. Her bölümden öğretim üyesiyle birlikte, adım adım, Harvard (HBS) vaka yöntemiyle sınıfta tartışılacak bir vaka dosyası kurar. Bunu yaparken vaka kurmayı da öğretir: iş bittiğinde hoca bir sonraki vakayı kendi başına kurabilmelidir.

Sağlık, hukuk, mühendislik, eğitim, işletme, sosyal bilimler, fen ve sanat dahil her alanda kullanılabilir. Araştırma yöntemi olarak vaka çalışması (makale, tez) için değildir.

## Ne üretir

- Vaka metni: bir iki sayfa, karar anında başlar ve karar anında kesilir
- Veri eki: seçenekleri karşılaştıran tablolar; gerçek ve kurgusal veri ayrı etiketlenir
- En az beş Sokratik soru
- Dört sütunlu tahta planı
- Öğretim notu: öğrenme hedefleri, ders öncesi hazırlık, dakikalı sınıf akışı, katılım tekniği, sık yapılan yanlış yorumlar, karar matrisi, rubrik, kapanış sentezi, yapay zekâ beyanı
- Kaynaklar: yalnızca gerçekten açılıp okunmuş sayfalar
- Hocaya özel yöntem özeti: "Bir sonraki vakayı kendiniz kurarken"

Öğrenciye dağıtılan kısım ile öğretim üyesine ait kısım dosyada ayrı tutulur.

## Nasıl çalışır

İş beş durakta ilerler. Her durakta skill kısa bir şey gösterir, hocanın kararını alır, sonra devam eder.

| Durak | Skill getirir | Hoca karar verir |
| --- | --- | --- |
| 1. Çerçeve | Dersi tanıma soruları, konudan üç vaka fikri | Bölüm, ders, konu, düzey, öğrenme hedefi, çalışma biçimi |
| 2. İkilem | Karar alıcı ve dengeli iki seçenek | İkilem gerçekçi mi, ne değişsin |
| 3. Veri ve saha | Doğrulanmış veri, eksikler, görüşme soruları | Kendi bilgisi, tanıdığı uygulayıcı, gerçek mi kurgu mu |
| 4. Vaka metni | Metin ve veri eki | Ton, ayrıntı, inandırıcı olmayan yerler |
| 5. Öğretim notu | Sorular, akış, tahta planı, rubrik, yöntem özeti | Süre, teknik, ağırlıklar, son onay |

Üç çalışma biçimi vardır:

- **Öğrenerek:** her durakta ilk denemeyi hoca yapar, skill değerlendirir ve düzeltir.
- **Birlikte (varsayılan):** taslağı skill çıkarır, gerekçesini anlatır, hoca karar verir.
- **Hızlı:** önce konu ve ikilem onayı, sonra tam taslak üzerinde düzeltme.

## İlkeler

- Vakanın sahibi hocadır. Dersi, konuyu, ikilemi ve son metni hoca belirler; alan bilgisinde son söz hocanındır.
- Bölüm, ders ve konu sorulmadan hiçbir şey önerilmez.
- Gerçek veri kaynağından doğrulanır. Bulunamayan veri uydurulmaz; ya çıkarılır ya da açıkça kurgusal diye etiketlenir.
- İki seçenek de savunulabilir olmalıdır. Sınıf ikiye bölünmüyorsa ikilem düzeltilir.
- Çözüm ve yazarın tercihi vaka metnine girmez.
- Gerçek saha verisi kullanılırsa kurum izni, bilgilendirilmiş onam ve KVKK şartları hatırlatılır.

## Kurulum

### claude.ai ve Claude masaüstü

1. [Releases](https://github.com/bgokalp10/vaka-hazirlama/releases/latest) sayfasından `vaka-hazirlama.zip` dosyasını indirin.
2. Claude'da Ayarlar içindeki Skills bölümünü açın ve zip dosyasını yükleyin.

Menü adları sürüme göre değişebilir. Güncelleme için yeni zip'i aynı yerden yeniden yüklemek yeterlidir.

### Claude Code

```bash
git clone https://github.com/bgokalp10/vaka-hazirlama.git
cp -r vaka-hazirlama/vaka-hazirlama ~/.claude/skills/
```

## Kullanım

Skill kurulduktan sonra Claude'a şunlardan birini yazmanız yeterlidir:

- "Dersime vaka lazım"
- "Vaka hazırla"
- "Örnek olay hazırla"
- "Vaka nasıl kurulur?"

Skill önce hangi bölümde, hangi ders için ve dersin hangi konusunda çalışacağınızı sorar. Elinizde rehber, şablon, görüşme notu ya da kurum verisi varsa konuşmaya ekleyin; vaka onların üzerine kurulur.

Mevzuat, istatistik, kılavuz gibi gerçek verilerin doğrulanması için Claude'un web aramasına erişimi olması gerekir. Word çıktısı isterseniz bunu belirtin.

## İstanbul Aydın Üniversitesi İİBF dersleri

Skill, İstanbul Aydın Üniversitesi İktisadi ve İdari Bilimler Fakültesinin 11 lisans programında yer alan 391 dersin izlenceleriyle birlikte gelir. Bu fakültede ders veriyorsanız dersinizin adını ya da kodunu söylemeniz yeterlidir. Skill, dersin amacını, öğrenme çıktılarını ve 14 haftanın konularını bulduğu için bunları size yeniden sormaz. Böylece vakayı hangi haftaya göre hazırlayacağınıza ve hangi öğrenme çıktısıyla ilişkilendireceğinize, bu bilgileri göz önünde bulundurarak birlikte karar verirsiniz.

- Bilgiler, üniversitenin herkese açık Eğitim Bilgi Sistemindeki (ebs.aydin.edu.tr) ders tanıtım formlarından alınmıştır ve her dersin Türkçe ve İngilizce formu ayrı bir dosyada yer alır.
- İngilizce formların tamamı ile Türkçe formların 153'ü 11 Kasım 2026'da, Türkçe formların kalan 238'i ise 11 Ağustos 2026'da alınmıştır. Her dosyanın başında alındığı tarih belirtilir. Formunuzu daha sonra güncellediyseniz ya da dersi formda belirtilenden farklı işliyorsanız bunu skill'e söyleyin; sizin verdiğiniz bilgi geçerli kabul edilir.
- Dosyalarda öğretim elemanlarının adları yer almaz; ayrıca program çıktıları tablosu ile ölçme ve iş yükü tabloları da alınmamıştır.
- EBS'de boş bırakılan alanlar dosyada "EBS'de boş" ifadesiyle gösterilir ve skill bu bilgileri size sorar.
- Başka bir fakültede ya da üniversitedeyseniz bu bölüm sizi etkilemez; skill, dersinizle ilgili bilgileri size sorarak ilerler.

## Dosyalar

- [`vaka-hazirlama/SKILL.md`](vaka-hazirlama/SKILL.md): skill'in yönergesi.
- [`vaka-hazirlama/dersler/iau-iibf/`](vaka-hazirlama/dersler/iau-iibf/): İstanbul Aydın Üniversitesi İİBF ders izlenceleri. [`INDEKS.md`](vaka-hazirlama/dersler/iau-iibf/INDEKS.md) ders dizinidir, `tr/` ve `en/` klasörlerinde her dersin Türkçe ve İngilizce formu durur.

## Lisans

[MIT](LICENSE)
