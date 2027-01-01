# Dilekçeler Teatisi – Takip Paneli

Mahkeme kalemleri ve hukuk büroları için dilekçe teatisi, cevap süreleri ve ön inceleme takibi yapan, bağımlılıksız ve çevrimdışı çalışan bir web uygulaması.

**Yazar:** [hasmetdurak](https://github.com/hasmetdurak)  
**Depo:** [github.com/hasmetdurak/teati](https://github.com/hasmetdurak/teati)

## Özellikler

- **Takip görünümleri:** Tüm dosyalar, Devam edenler, Yaklaşanlar, Bitenler, Bekletici meseleler, Yurtdışındakiler ve Tarihi geçenler.
- **Dosya yönetimi:** Yeni dosya ekleme, satıra tıklayarak düzenleme, doğrulama ve iki adımlı silme. Tabloda dosyaların solundaki onay kutusuyla tek veya çok dosya seçme; seçim çubuğundan “Seçileni sil” / “Tümünü sil” ile onaylı toplu silme.
- **Teati adımları:** Asıl, karşı ve birleşen dosyalar için dava dilekçesi, cevap dilekçesi, cevaba cevap ve ikinci cevap tebliğ durumları; tebliğ tarihine göre süre sonu hesabı. Dava dilekçesi adımında davacı tebliğ tarihi yalnızca kayıt amacıyla tutulur; en fazla 5 davalı için ayrı ad ve tebliğ tarihi girilebilir, davalı adları asıl/karşı/birleşen dava satırlarına otomatik yansıtılır, cevap süresi davalıların en son tebliğ tarihinden işler. Karşı dava dilekçesi, cevap ve cevaba cevap adımları tamamlandığında aynı tarihli karşılık gelen asıl dava adımları otomatik doldurulur; karşı adım geri alınırsa otomatik doldurulan hedef de geri alınır.
- **HMK süre motoru:** 14 günlük cevap süresi; hafta sonu ve resmî tatil uzaması; adli tatilde (20 Temmuz–31 Ağustos) sürenin 7 Eylül’e uzaması; arefe günü (13:00’ten sonra tatil) uyarısı; basit yargılamada 2. ve 3. adımların kilitlenmesi. Dosya başına isteğe bağlı **cevap süresi uzatma** (1–30 gün, varsayılan 14) seçilebilir; uzatma yalnızca cevap süresine ve ilk cevap adımına uygulanır, tüm dava satırlarını kapsar ve adli tatil düzeltmesi son adımda yapılır.
- **Dosya notları:** İkinci cevap ile ön inceleme arasındaki **Not ekle** düğmesiyle tarih/saatli çoklu not ekleme ve silme. Eklenen son not tablodaki Notlar bölümünde önizleme olarak görünür; uzun notlar tıklanarak açılan pencerede tamamı okunabilir. Notlar dosyanın tüm alt satırlarında ortaktır; yalnızca uygulama verisinde ve JSON yedeğinde saklanır, CSV/Excel’e aktarılmaz.
- **Dava türü ve usul:** Dosya başına dava türü, yargılama usulü (yazılı/basit) ve adli tatil uygulanıp uygulanmayacağı; dava türü seçimine göre otomatik öneri.
- **Ön inceleme takibi:** Ön inceleme tarihi ve durumu; yaklaşan, planlanan ve tarihi geçen dosyaların otomatik ayrılması.
- **Bekletici mesele (HMK m.165):** Dosyaya bekletici mesele mahkemesi, esas numarası ve son sorma tarihi eklenebilir. Son sorma tarihinden sonraki ilk ayın 1’inden itibaren her ay akıbet sorma hatırlatması gösterilir; “Soruldu” işaretlenince tarih bugüne çekilir.
- **Yurtdışı tebligat:** Dosyaya ülke, konsolosluk, başlangıç ve son sorma tarihi eklenebilir. Son sorma (yoksa başlangıç) tarihinden itibaren 3 ayda bir akıbet sorma hatırlatması gösterilir; “Soruldu” işaretlenince tarih bugüne çekilir.
- **Bildirimler:** Sabah açılışta bugün ön incelemesi yapılacak dosyaların bildirimi; 17:00 sonrası ön incelemesi geçen ve “Yapıldı” işaretlenmemiş dosyalar için kalıcı kritik uyarı kartı ve masaüstü bildirimi; bekletici meseleler için aylık, yurtdışı tebligatlar için 3 aylık akıbet hatırlatması. Bildirim izni ve test düğmeleri Ayarlar’dadır.
- **Takvim:** Görünüm ve İşlemler gibi üst düzey menü bölümü; ay bazında ön inceleme yoğunluğu ve güne tıklayınca o günün dosyalarını listeleme. Yapılan dosyalar soluk gösterilir, tamamlanan günler gri kalır; aylık sayaç yalnızca bekleyen dosyaları sayar.
- **Arama:** Esas no, taraflar, konu, bekletici mahkeme/esas ve yurtdışı ülke/konsolosluk alanlarında anlık arama.
- **İçe aktarma:** Excel (.xlsx/.xls) ve CSV dosyalarından şablon eşleme, önizleme, sayfa seçimi; mevcut dosyaları atla veya güncelle. UYAP çok satırlı rapor biçimi otomatik tanınır. 40 sütunlu yeni biçimde dava dilekçesi davalı tebliğleri, bekletici mesele, yurtdışı tebligat ve cevap süresi uzatma alanları da aktarılır; eski 17/26/38 sütunlu dosyalar mevcut bekletici/yurtdışı/uzatma bilgilerini silmez.
- **Dışa aktarma ve yedek:** Excel, CSV ve JSON yedeği indirme; JSON yedeğinden geri yükleme; örnek verileri sıfırlama. Düzenli yedek alınmadıysa JSON yedeği hatırlatıcı bandı gösterilir.
- **Ayarlar:** Mahkeme kalemi / hukuk bürosu modu, kurum ve kullanıcı bilgileri, Sistem / Açık / Koyu tema, masaüstü bildirim izni ve testi.
- **Arayüz:** Minimal/kompakt düzen, sabit tablo başlığı ve iç kaydırmalı liste, masaüstünde üst menüde Takvim kısayolu, mobil uyumlu menü ve alt gezinme çubuğu, yazdırma desteği.

## Hızlı Kullanım

- **Tek tıkla tarayıcıda aç (kurulum yok):** [hasmetdurak.github.io/teati](https://hasmetdurak.github.io/teati/)
- **Tek tıkla bilgisayara indir:** [teati.zip (son sürüm)](https://github.com/hasmetdurak/teati/releases/latest/download/teati.zip) — indirdiğiniz ZIP'i bir klasöre çıkarın ve `Baslat.cmd` dosyasına çift tıklayın.

## Kurulum ve Çalıştırma

Kurulum veya derleme adımı yoktur; harici npm paketi kullanılmaz. SheetJS (`vendor/xlsx.full.min.js`) depoya dahildir.

### Windows (önerilen)

İndirdiğiniz ZIP'i bir klasöre çıkarın (içinden çalıştırmayın). Klasördeki `Baslat.cmd` dosyasına çift tıklayın. Node.js kuruluysa yerel sunucu başlar ve tarayıcıda açılır; kurulu değilse `index.html` doğrudan açılır.

### Terminal

```powershell
node server.js
```

Varsayılan adres: `http://localhost:4173/`. Farklı port için `PORT` ortam değişkenini kullanın:

```powershell
$env:PORT=5000; node server.js
```

Tarayıcının otomatik açılmaması için `--no-open` veya `TEATI_NO_OPEN=1` kullanın.

### Doğrudan dosyadan

`index.html` tarayıcıda çift tıklanarak da açılabilir. Excel içe/dışa aktarma özellikleri için yerel sunucu önerilir.

## Verilerin Saklanması

Tüm veriler yalnızca kullanılan tarayıcıda (`localStorage`) saklanır; hiçbir sunucuya veya dış servise gönderilmez.

- Dosya verisi: `teati.v1.data`
- Tema tercihi: `teati.v1.theme`
- Bildirim ve yedek hatırlatıcı durumu: `teati.v1.notified.morning`, `teati.v1.notified.evening`, `teati.v1.notified.bekletici`, `teati.v1.notified.yurtdisi`, `teati.v1.lastBackup`, `teati.v1.backup.dismissed`

Tarayıcı verilerini temizlemek kayıtlı dosyaları ve bildirim/yedek hatırlatıcı durumunu da siler. Önemli veriler için düzenli olarak **Dışa aktar / yedek → JSON yedeği** indirmeniz önerilir; panel yedek alınmadıysa veya son yedek 7 günden eskiyse üstte hatırlatıcı gösterir.

Çevrimiçi sürüm (`hasmetdurak.github.io/teati`) ile bilgisayara indirilen sürüm farklı tarayıcı adreslerinde çalıştığı için verileri ayrı saklar. İki sürüm arasında veri taşımak için JSON yedeğini kullanın.

## Kullanım

1. İlk açılışta 100 örnek dosya yüklenir. Kendi verilerinizle başlamak için **Ayarlar → Veriler** bölümünden örnek verileri sıfırlayabilir veya kendi dosyalarınızı içe aktarabilirsiniz.
2. **Yeni dosya** ile kayıt ekleyin; tablodaki bir satıra tıklayarak düzenleyin. Dosya formunda dava türünü seçtiğinizde yargılama usulü ve adli tatil alanları önerilen değerlerle güncellenir; basit yargılamada 2. ve 3. adımlar kilitlenir.
3. Bir dosyadaki teati adımlarını (Asıl, karşı, birleşen) modal içinde yönetin: Dava dilekçesi için davacı ve davalı tebliğlerini, ardından cevap, cevaba cevap ve ikinci cevap adımlarını girin. Adım durumları ve tebliğ tarihleri süre sonu, arefe ve ön inceleme uyarılarını besler. Gerekirse **Cevap süresi uzatılsın** seçeneğiyle 1–30 gün (varsayılan 14) ek süre verin. Karşı dava adımları tamamlandığında ilgili asıl dava adımları otomatik dolar ve kilitlenir. Tablodaki **Not ekle** düğmesiyle dosyaya tarih/saatli notlar ekleyin veya silin; son not satırda önizlenir, tamamını okumak için nota tıklayın.
4. Düzenleme modalında **Bekletici mesele (HMK m.165)** veya **Yurtdışı tebligat** kutusunu işaretleyin; açılan alt pencerede mahkeme/esas veya ülke/konsolosluk ve tarih bilgilerini girin. Sol menüdeki **Bekletici meseleler** ve **Yurtdışındakiler** bölümleri ilgili dosyaları listeler.
5. **İçe aktar** ekranından Excel/CSV şablonunu indirip doldurun veya UYAP raporunu doğrudan yükleyin; dosyayı önizleyip içe aktarın.
6. **Dışa aktar / yedek** ekranından Excel, CSV veya JSON yedeği indirin.
7. **Ayarlar** ekranından kullanım modunu, kurum bilgilerinizi, temayı ve masaüstü bildirim iznini yönetin. Bildirimler için tarayıcı izni gerekir; izin verildiyse sabah ön inceleme listesi, 17:00 sonrası kritik dosyalar ve akıbet sorma hatırlatmaları masaüstü bildirimi olarak da gösterilir.

`Esc` tuşu açık olan alt pencereyi veya modalı kapatır.

## Dava Dilekçesi ve Notlar Kuralları

- **Dava dilekçesi:** Davacı tebliğ tarihi yalnızca kayıt amacıyla tutulur ve cevap süresini başlatmaz. Davalılar için ad (opsiyonel) ve tebliğ tarihi girilebilir; en fazla 5 davalı kaydı bulunur. Düzenleme ekranında her zaman en az bir davalı adı alanı görünür; tek davalıda kaldırma düğmesi yoktur. Bir satırda girilen davalı adları asıl, karşı ve birleşen davaların Dava dilekçesi adımına otomatik işlenir; tebliğ tarihleri her dava satırında ayrı tutulur. Satır genelindeki Dava tebliğ tarihi, davalıların en son geçerli tebliğ tarihidir. Hiçbir davalı tebliğ tarihi yoksa Dava adımından cevap süresi hesaplanmaz.
- **Durumlar:** Dava adımı `Tamamlandı` için tebliğ tarihi zorunlu değildir; ancak cevap ve sonraki adımlar `Tamamlandı` ise tebliğ tarihi gerekir. Dava adımı `Yok` seçiliyse davacı, davalı ve tebliğ bilgisi tutulmaz. Bir adım `Yok` ise sonraki adımlar da `Yok` olmalıdır.
- **Notlar:** Dosya başına en fazla 100 not, not başına en fazla 1000 karakter saklanır. Notlar alt satırlarda ortaktır; CSV ve Excel dışa aktarımında yer almaz, JSON yedeğiyle korunur.
- **Cevap süresi uzatma:** Dosya düzeyindedir ve tüm dava satırlarına uygulanır. Etkinse gün alanı boş bırakıldığında 14 gün kullanılır; 1–30 dışındaki veya tam sayı olmayan değerler reddedilir. Uzatma yalnızca Dava dilekçesi tebliğinden hesaplanan cevap süresini ve ilk cevap adımını etkiler; tamamlanmış cevap adımından sonraki süreler etkilenmez.
- **Karşı dava otomatik senkronu:** Karşı Dava → Asıl Cevap, Karşı Cevap → Asıl Cevaba Cevap ve Karşı Cevaba Cevap → Asıl İkinci Cevap eşlenir. Basit usulde ikinci ve üçüncü hedefler ile hedef adımlarda `Yok` zinciri otomatik doldurulmaz; kullanıcının elle girdiği farklı tarihli hedefler ezilmez.

## Bekletici Mesele ve Yurtdışı Tebligat Kuralları

- **Bekletici mesele:** Bekletici mesele işaretli dosyalar için mahkeme ve esas numarası zorunludur. Son sorma tarihi boşsa dosya hatırlatma listesindedir. Son sorma tarihinden sonraki ilk ayın 1’inden itibaren dosya yeniden hatırlatılır; “Soruldu” seçildiğinde son sorma tarihi bugüne çekilir. Bekletici meseleler için masaüstü bildirimi ay başına bir kez gösterilir.
- **Yurtdışı tebligat:** Yurtdışı tebligat işaretli dosyalar için ülke ve konsolosluk zorunludur. Sonraki hatırlatma tarihi, son sorma tarihine (yoksa başlangıç tarihine) 3 ay eklenerek hesaplanır; ay sonu taşması ayın son gününe kırpılır. Tarih yoksa dosya hatırlatma listesindedir. “Soruldu” seçildiğinde son sorma tarihi bugüne çekilir ve başlangıç tarihi boşsa doldurulur.
- Hatırlatma kartları tüm görünümlerin ve takvimin üstünde gösterilir; karttaki dosya numarasına tıklayarak dosyayı açabilir, “Soruldu” düğmesiyle hatırlatmayı kapatabilirsiniz.

### HMK m.165 – Bekletici sorun

> MADDE 165 – (1) Bir davada hüküm verilebilmesi, başka bir davaya, idari makamın tespitine yahut dava konusuyla ilgili bir hukuki ilişkinin mevcut olup olmadığına kısmen veya tamamen bağlı ise mahkemece o davanın sonuçlanmasına veya idari makamın kararına kadar yargılama bekletilebilir. (2) Bir davanın incelenmesi ve sonuçlandırılması başka bir davanın veya idari makamın çözümüne bağlı ise mahkeme, ilgili tarafa görevli mahkemeye veya idari makama başvurması için uygun bir süre verir. Bu süre içinde görevli mahkemeye veya idari makama başvurulmadığı takdirde, ilgili taraf bu husustaki iddiasından vazgeçmiş sayılarak esas dava hakkında karar verilir.

## İçe Aktarma Biçimi

İçe aktarma ekranındaki **Şablon indir** düğmeleriyle CSV veya Excel şablonu indirebilirsiniz. Zorunlu alanlar: yıl, esas numarası ve temel dosya bilgileri. Karşı ve birleşen dosyalar için ek satırlar aynı dosya altında birleştirilir. Başlık eşleme büyük/küçük harf ve Türkçe karakter farklarını tolere eder.

Dışa aktarma ve şablon biçimi 40 sütundur: temel bilgiler (5) + dava dilekçesi (12: `Dava Durumu`, `Dava Davacı Tebliğ` ve 1–5 numaralı davalılar için `Ad`/`Tebliğ` çiftleri) + cevap adımları (6) + ön inceleme/dosya alanları (6) + bekletici mesele (4) + yurtdışı tebligat (5) + cevap süresi uzatma (2: `Cevap Uzatma`, `Cevap Uzatma Gün`). `Notlar` sütunu yoktur. Bayraklar `evet`/`hayır`, tarihler `gg.aa.yyyy` biçimindedir; uzatma bayrağı `evet` ve gün boşsa 14 kullanılır. Dava sütunlarını içermeyen eski 17 veya 26 sütunlu dosyalar içe aktarıldığında eski üç adımlı veri Dava + cevap adımlarına dönüştürülür; eski 38 sütunlu dosyalar da okunur ve mevcut dosyalardaki bekletici mesele, yurtdışı tebligat ve cevap süresi uzatma bilgileri korunur.

### UYAP raporu

UYAP’tan alınan çok satırlı dosya listesi doğrudan yüklenebilir. İlk satırlarda `Dosya No` ve `Kayıt/Tebliğ Bilgisi` başlıkları bulunmalıdır. `Dosya No` dolu olan satırlar yeni dosyayı başlatır; altındaki boş dosya numaralı satırlar aynı dosyanın tarafları ve dilekçe kayıtlarıdır.

- `Dava Türü` sütunu dava türü sözlüğüyle eşleştirilir.
- `DAVACI`, `DAVALI`, `DAVACI-KARŞI DAVALI`, `DAVALI-KARŞI DAVACI`, `TALEP EDEN` ve `VELİ` sıfatları ilgili taraf alanlarına yazılır; davalı bilgisi yoksa alan `Hasımsız` olarak doldurulur.
- `Dava Dilekçesi` kaydı, davacı ve davalı tarafların ayrı kayıt/tebliğ tarihleriyle Dava dilekçesi adımına aktarılır; cevap süresi davalıların en son tebliğ tarihinden hesaplanır. `Cevap Dilekçesi`, `Cevaba Cevap`, `2. Cevap`, `Delil Dilekçesi`, `Beyan Dilekçesi` ve `Karşı Dava Dilekçesi` kayıt/tebliğ tarihleri ilgili adım durumlarına ve süre hesabına aktarılır.
- Karşı dava ve birleşen dosya satırları otomatik oluşturulur; `Anlaşmalı` veya `Hasımsız` dosyalarda dört adım da `Yok` olarak işaretlenir.

## Testler

```powershell
npm test
```

`tests/run.js` bağımlılıksız olarak şunları doğrular: örnek veri dağılımı, şablon CSV ayrıştırma, atla/güncelle mantığı ve UYAP çok satırlı rapor aktarımı, depolama/yedekleme/bildirim hatırlatıcı durumu, HMK adli tatil–arefe–basit usul süre hesabı, cevap süresi uzatma normalize/doğrulama/süre hesabı ve 40 sütunlu aktarımı, karşı davadan asıl davaya otomatik adım senkronu, dava türü sözlüğü ve bildirim listeleri, bekletici mesele ve yurtdışı tebligat kuralları/filtreleri/aktarımı, Dava dilekçesi çoklu davalı ve süre kuralları, notların JSON yedeğinde korunup CSV/Excel’e aktarılmaması, eski 17/26/38 sütunlu biçimlerle alanların korunması, CSV dışa→içe aktarma turu, XLSX yazma/okuma, arayüz yardımcıları (uzatma etiketi ve tamamlanan takvim günü dahil), uygulama modülünün yüklenmesi, dosya referansları ve yerel sunucu davranışları.

## Proje Yapısı

```text
teati/
├─ Baslat.cmd          Windows hızlı başlatıcı
├─ index.html          Uygulama giriş noktası
├─ server.js           Bağımlılıksız yerel statik sunucu
├─ package.json        Script ve yazar bilgisi
├─ css/
│  └─ app.css          Tüm arayüz stilleri (tema, mobil, yazdırma)
├─ js/
│  ├─ core.js          HMK süre motoru, dava adımları/notlar, dava türü sözlüğü, bekletici/yurtdışı kuralları ve alanlar
│  ├─ mock.js          Örnek veri üretimi
│  ├─ store.js         localStorage, ayarlar, yedek ve bildirim hatırlatıcı yönetimi
│  ├─ import.js        Excel/CSV ve UYAP içe/dışa aktarma, başlık eşleme
│  ├─ ui.js            Tablo, takvim, etiketler, arefe işareti ve açıklama bileşenleri
│  └─ app.js           Uygulama denetleyicisi, modallar, hatırlatma kartları, bildirimler ve olaylar
├─ tests/
│  └─ run.js           Node tabanlı test paketi
└─ vendor/
   └─ xlsx.full.min.js SheetJS 0.20.3 (çevrimdışı Excel desteği)
```

## Teknolojiler

- Saf HTML, CSS ve JavaScript (çerçeve kullanılmaz)
- Node.js yerleşik modülleriyle statik sunucu
- SheetJS 0.20.3 (Excel okuma/yazma)
- `localStorage` ile çevrimdışı veri saklama

## Yazar

**hasmetdurak** — [github.com/hasmetdurak](https://github.com/hasmetdurak)

Bu proje, dilekçe teatisi ve ön inceleme süreçlerini tek ekrandan takip etmek için geliştirilmiştir.
