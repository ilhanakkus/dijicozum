# Tanıtım maili: onaylı format ve gönderim yöntemi

**Onaylı format (12 Kasım 2026):** [mail-sablonu-guzellik.html](mail-sablonu-guzellik.html)
Demo olarak ilhanakkus@gmail.com'a gönderildi ve beğenildi. Bu formatı değiştirmeden kullanın.

- Konu: `{{SALON}} için küçük bir fikir: randevular kendiliğinden gelsin`
- Gönderen: `merhaba@dijicozum.com` (Gmail'de "Kimden" olarak tanımlı)
- İçerik: samimi giriş → 2 ekran görüntüsü (müşteri ekranı, salon paneli) → SMS hatırlatma → turuncu "örneği deneyin" düğmesi → ücretsiz özel örnek teklifi → imza → "çıkar" satırı
- Görseller: `https://dijicozum.com/assets/mail/guzellik-hasta.jpg` ve `guzellik-panel.jpg` (maile gömülü değil, siteden yüklenir; site yayında olmalı)
- Demo linki: `https://dijicozum.com/demo/randevu-guzellik?kn={{SALON_URL}}&utm_source=eposta&utm_medium=soguk3&utm_campaign=guzellik` (demo başlığında salonun adı görünür)

**Diş klinikleri uyarlaması:** [mail-sablonu-dis.html](mail-sablonu-dis.html). Yapı aynı; görseller `randevu-hasta.jpg` / `randevu-panel.jpg` (diş demosu), link `demo/randevu-dis?kn=...&utm_campaign=dis-klinikleri`, konu `{{KLINIK}} için küçük bir fikir: boş kalan koltuklar azalsın`. Aday listesi: [sektor-dis-klinikleri.md](sektor-dis-klinikleri.md). A ve B grubu için gözlem cümlesi şablonun başında yazıyor.

## Doldururken

- `{{SALON}}` = salon adı, `{{SALON_URL}}` = URL kodlanmış hali (boşluk `%20`).
- Türkçe eki her salon için elle kontrol edin: "Talin Güzellik Merkezi'nin", ama "Mabel Güzellik'in".
- Aday listesi: `tools/build_leads.py` (A önceliği: e-postası var, online randevusu yok).

## Nasıl gönderilir

- **Gmail web arayüzünden (Chrome)** gönderin: yeni ileti → Kimden `merhaba@dijicozum.com` → HTML gövdeyi yapıştırın. Görseller ve düğme korunur.
- Gmail API/bağlayıcı aracıyla göndermeyin: `<img>` etiketlerini ve düğme arka planını siler.
- Turkticaret webmail'den de HTML olarak gönderilebilir (30 Ekim diş maili böyle gitti).

## Gönderim kaydı

| Tarih | Alıcı | Not |
|---|---|---|
| 28 Eyl 2026 | Filiz Karslıoğlu Cilt Atölyesi | Eski, görselsiz metin. Yanıt yok. |
| 12 Kas 2026 | ilhanakkus@gmail.com | Onaylı formatın demosu. |
| 12 Kas 2026 | ilhanakkus@gmail.com | Diş şablonunun demosu (Mithatpaşa Dent örneğiyle, A grubu cümlesi). |

### Diş klinikleri kampanyası: 12 Kasım 2026, 10:47–10:51 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Klinik} için küçük bir fikir: boş kalan koltuklar azalsın`. 18 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | Klinik | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Mithatpaşa Dent | info@mithatpasadent.com | A | – |
| 2 | Minedent | iletisim@minedent.net | A | – |
| 3 | Dentaplant | info@dentaplant.com.tr | A | – |
| 4 | MDC Diş | iletisim@mdcdent.com | A | – |
| 5 | ÖzbuDent | info@ozbudent.com | A | – |
| 6 | Yenitepe Diş | yenitepedis@gmail.com | A | – |
| 7 | Eyrice Diş | info@eyricedis.com | A | – |
| 8 | DentRoyal | info@dentroyalclinic.com | B | – |
| 9 | DentisLife | info@dentislife.com | B | – |
| 10 | Dent Oran | info@dentoran.com | B | – |
| 11 | Ersöz Diş | info@ersozdis.com | B | – |
| 12 | Arıdent | info@arident.com.tr | B | – |
| 13 | Dentsahil | iletisim@dentsahil.com | B | – |
| 14 | DentAtaşehir | info@dentatasehir.com | B | – |
| 15 | İzmir Dental Klinik | bilgi@izmirdisklinik.com | B | – |
| 16 | Evrensel Diş | info@evrenseldis.com.tr | B | – |
| 17 | DentLeon | info@dentleon.com | B | – |
| 18 | OPC Klinik | info@opcklinik.com | B | – |

Yanıt takibi: Gmail'de `to:merhaba@dijicozum.com` + bu alan adlarından gelen mailler ve "boş kalan koltuklar" konulu yanıtlar; ayrıca geri dönen (bounce) mailler.

Fizyoterapi şablonunun demosu: 12 Kas 2026, ilhanakkus@gmail.com (Ataşehir Fizik Tedavi örneğiyle, A grubu cümlesi).

Pilates şablonunun demosu: 12 Kas 2026, ilhanakkus@gmail.com (Zeo Pilates örneğiyle, A grubu cümlesi).

Veteriner şablonunun demosu: 12 Kas 2026, ilhanakkus@gmail.com (İstanbulVet örneğiyle, A grubu cümlesi).

Lazer şablonunun demosu: 12 Kas 2026, ilhanakkus@gmail.com (Ata Estetik örneğiyle, A grubu cümlesi).

### Güzellik merkezleri kampanyası: 12 Kasım 2026, 11:03–11:06 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Salon} için küçük bir fikir: randevular kendiliğinden gelsin`. Onaylı güzellik şablonu; B grubunda açılış cümlesi "randevu taleplerini formla alıp sonra arayarak onayladığınızı gördüm." 14 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı. Liste: [sektor-guzellik-merkezleri.md](sektor-guzellik-merkezleri.md).

| # | Salon | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | New You Güzellik Merkezi | newyou.guzellik@gmail.com | A | – |
| 2 | Talin Güzellik Merkezi | info@talinguzellikmerkezi.com | A | – |
| 3 | Kadıköy Güzellik Merkezi | info@kadikoyguzellikmerkezi.com | A | 15 Kas: Geri döndü (kesin; alıcı sunucu "Domain not found", 13 Kas'tan beri gecikiyordu) |
| 4 | Mabel Güzellik | randevu@mabelguzelliksalonu.com | A | – |
| 5 | Dermopark VIP | info@dermoparkvip.com | A | – |
| 6 | Dore Güzellik | info@doreguzellikeskisehir.com | A | – |
| 7 | Este Lórien | info@estelorien.com.tr | A | – |
| 8 | Mediplast Güzellik Merkezi | info@mediplast.com.tr | A | – |
| 9 | Derma Lazer | info@dermalazer.com | A | – |
| 10 | Başakşehir Beauty | info@basaksehirbeauty.com | A | – |
| 11 | Tülay Kalmaz Beauty Center | kalmaztulay@gmail.com | A | – |
| 12 | Sevil Muradova Güzellik Merkezi | info@sevilmuradova.com | B | – |
| 13 | Lima Estetik | info@limaestetik.com | B | – |
| 14 | Evolusi Güzellik | info@evolusiguzellik.com | B | – |

### Fizyoterapi merkezleri kampanyası: 12 Kasım 2026, 12:22–12:24 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Merkez} için küçük bir fikir: yarıda kalan seanslar azalsın`. Şablon: [mail-sablonu-fizyo.html](mail-sablonu-fizyo.html). 16 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı. Liste: [sektor-fizyoterapi.md](sektor-fizyoterapi.md).

| # | Merkez | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Ataşehir Fizik Tedavi | info@atasehirfiziktedavi.com | A | – |
| 2 | M Terapi | mterapi@outlook.com | A | – |
| 3 | Ulus Fizyoterapi | info@ulusfizyoterapi.com | A | – |
| 4 | Fizyonef | info@nefizyoterapi.com | A | – |
| 5 | Diafiz | info@diafiz.com | A | – |
| 6 | Borfiz | bilgi@borfiz.com.tr | A | – |
| 7 | Nilüfer Fizyoterapi | info@niluferfizyoterapi.com | A | – |
| 8 | Fizyovela | info@fizyovela.com | A | 12 Kas: Geri döndü (adres yok). Sitede ayrıca fizyovela@gmail.com yazıyor. |
| 9 | FizyoSuite | bilgi@fizyosuite.com | A | 15 Kas: Geri döndü (kesin; alıcı sunucu "Domain not found", 13 Kas'tan beri gecikiyordu) |
| 10 | Maltepe Fizik Tedavi | maltepefiziktedavi06@gmail.com | A | – |
| 11 | Enerji Tıp Merkezi | bilgi@enerjitipmerkezi.com | A | – |
| 12 | Fzt. Fatma Aslan | info@fizyoterapistfatmaaslan.com | A | – |
| 13 | Atafiz | info@atafiz.com | B | – |
| 14 | Akdeniz Deva | info@akdenizdeva.com | B | – |
| 15 | FizyoNatural | fizyonatural@gmail.com | B | – |
| 16 | Yusuf Onkol Fizik Tedavi | info@yusufonkol.com | B | – |

### Pilates stüdyoları kampanyası: 12 Kasım 2026, 13:05–13:09 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Stüdyo} için küçük bir fikir: ders programı WhatsApp'tan çıksın`. Şablon: [mail-sablonu-pilates.html](mail-sablonu-pilates.html). B grubunda açılış cümlesi "rezervasyonları telefon, WhatsApp ya da form üzerinden aldığınızı gördüm." 19 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı. Liste: [sektor-pilates.md](sektor-pilates.md).

| # | Stüdyo | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Terapilates | info@terapilates.com.tr | A | – |
| 2 | Zeo Pilates | info@zeopilates.com | A | – |
| 3 | Naura Pilates Studio | info@naurapilates.com.tr | A | – |
| 4 | RiseUp Pilates | iletisim@riseuppilates.com | A | 12 Kas: Geri döndü (adres yok; e-posta alan adı sitenin riseup-pilates.com adresinden farklı) |
| 5 | Burcu Yanardağ Pilates | yanardag.burcu@hotmail.com | A | – |
| 6 | Gen Pilates | bilgi@genpilates.com | A | – |
| 7 | Plus Pilates | info@pluspilatespt.com | A | – |
| 8 | Beşiktaş Stüdyo | bilgi@besiktasstudyo.com.tr | A | – |
| 9 | The Cove Pilates | info@thecovepilates.com | A | – |
| 10 | Slimlife Studio | info@slimlifestudio.com.tr | A | – |
| 11 | Joya Studio | info@joyastudio.net | A | – |
| 12 | Aqua Pilates | info@aquapilates.com.tr | A | – |
| 13 | Ankara Pilates | info@ankarapilates.net | A | – |
| 14 | Fizyofiplus | info@fizyofiplus.com | B | – |
| 15 | Reformer İstanbul | bilgi@reformeristanbul.com | B | – |
| 16 | Sun Reformer Pilates | sunreformerpilates@gmail.com | B | – |
| 17 | Pera Pilates | perapilates@gmail.com | B | – |
| 18 | Studio Love Pilates | info@studiolovepilates.com | B | – |
| 19 | PiaForm | piaform@hotmail.com | B | – |

### Veteriner klinikleri kampanyası: 12 Kasım 2026, 13:37–13:41 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Klinik} için küçük bir fikir: aşı zamanı gelen hastalar kaçmasın`. Şablon: [mail-sablonu-veteriner.html](mail-sablonu-veteriner.html). B grubunda açılış cümlesi "randevuları telefon, WhatsApp ya da form üzerinden aldığınızı gördüm." 17 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı. Liste: [sektor-veteriner.md](sektor-veteriner.md).

| # | Klinik | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Ataşehir Veteriner Kliniği | info@atasehirveteriner.com | A | – |
| 2 | Vet34 | iletisim@vet34.com | A | – |
| 3 | Leylek Vet | info@leylekvet.com | A | – |
| 4 | Papyon Veteriner | papyonveteriner@gmail.com | A | – |
| 5 | Vetasgon Kartal Veteriner | info@vetasgonkartalveteriner.com | A | – |
| 6 | Anemon Veteriner Kliniği | info@anemonveteriner.com | A | – |
| 7 | Heka Veteriner Kliniği | hekavet@gmail.com | A | – |
| 8 | İstanbulVet | info@istvetklinik.com | A | – |
| 9 | Kadıköy Veteriner | bilgi@kadikoyveteriner.net | A | – |
| 10 | Apex Veteriner Kliniği | info@apexvet.com.tr | A | – |
| 11 | Ortivet | info@ortivet.com | A | – |
| 12 | Borvet | info@borvet.com | A | – |
| 13 | Rönesans Veteriner | ronesansvet35@gmail.com | A | – |
| 14 | Vetes Veteriner | hi@vetesveteriner.com | A | – |
| 15 | Vetrium Hayvan Hastanesi | info@ankaravetrium.com | A | – |
| 16 | Anatolia Hayvan Hastanesi | anatolia@anatoliapet.com | B | – |
| 17 | Vega Veteriner Kliniği | bilgi@vegaveterinerklinigi.com | B | – |

### Lazer epilasyon ve medikal estetik kampanyası: 12 Kasım 2026, 13:53–13:56 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web). Konu: `{Merkez} için küçük bir fikir: seans paketleri yarıda kalmasın`. Şablon: [mail-sablonu-lazer.html](mail-sablonu-lazer.html). B grubunda açılış cümlesi "randevuları telefon, WhatsApp ya da form üzerinden aldığınızı gördüm." 11 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı. Liste: [sektor-lazer.md](sektor-lazer.md).

| # | Merkez | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Ata Estetik | info@ataestetik.com | A | – |
| 2 | Ankara Lazer | ankaralazer@gmail.com | A | – |
| 3 | Laserlab | iletisim@laserlab.tr | A | – |
| 4 | Million Hair Clinic | info@millionhairclinic.com | A | 15 Kas: Geri döndü (kesin; alıcı sunucu "Domain not found", 13 Kas'tan beri gecikiyordu) |
| 5 | Clinika Estetik | info@clinikaestetik.com | A | – |
| 6 | Bakırköy Lazer | info@bakirkoylazer.com | A | – |
| 7 | MediDerm | info@mediderm.com.tr | A | – |
| 8 | Novar Poliklinik | info@novarpoliklinik.com | A | 12 Kas: Otomatik yanıt ("gönderiniz ulaştı, ilgili departman dönecek"); 1 Ara: hatırlatma mailine aynı otomatik yanıt; gerçek yanıt bekleniyor |
| 9 | Dr. Beauty Laser | info@drbeautylaser.com | A | – |
| 10 | Aslı Eralp Lazer ve Güzellik | doktoraslieralp@gmail.com | B | – |
| 11 | Kent Güzellik Merkezi | kentguzellikbursa@hotmail.com | B | – |

### İşitme cihazı merkezleri: demo kopyası (12 Kasım 2026)

Şablon [mail-sablonu-isitme.html](mail-sablonu-isitme.html), Duyses İşitme örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-isitme.md](sektor-isitme.md).

### İşitme cihazı merkezleri kampanyası: 12 Kasım 2026, 14:27–14:32 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web, uygulama içi tarayıcı). Konu: `{Merkez} için küçük bir fikir: kontrol zamanı gelen hastalar kaçmasın`. 13 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | Merkez | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Duyses İşitme | info@duyses.com.tr | A | |
| 2 | İyi Duy İşitme | iyiduyisitme@gmail.com | A | |
| 3 | Başkent Ses İşitme | baskentsesisitme@gmail.com | A | |
| 4 | Frekans İşitme | frekansisitmemerkezi@gmail.com | A | |
| 5 | Nokta İşitme | bilgi@noktaisitme.com | A | |
| 6 | Ege İşitme Cihazları | info@egeisitmecihazlari.com | A | |
| 7 | Sesplus İşitme | info@sesplus.com.tr | A | |
| 8 | Antalya İşitme Cihazları Merkezi | info@antalyaisitme.com | A | |
| 9 | Diyalog İşitme | diyalogisitme@gmail.com | A | |
| 10 | İstanbul İşitme Merkezi | info@istanbulisitme.com | A | |
| 11 | Uzman İşitme Merkezi | bakirkoy@uzmanisitme.com.tr | A | |
| 12 | Teta Ses | info@tetases.com.tr | B | |
| 13 | Neva İşitme | info@nevaisitme.com | B | |

Yanıt takibi: "kontrol zamanı gelen hastalar" konulu yanıtlar, bu alan adlarından gelen mailler ve geri dönenler.

### Tenis kulüpleri: demo kopyası (12 Kasım 2026)

Şablon [mail-sablonu-tenis.html](mail-sablonu-tenis.html), Maçka Tenis örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-tenis.md](sektor-tenis.md).

### Tenis kulüpleri ve okulları kampanyası: 12 Kasım 2026, 15:11–15:15 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web, uygulama içi tarayıcı). Konu: `{İşletme} için küçük bir fikir: kort ve dersler WhatsApp'tan çıksın`. 18 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | İşletme | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Özel Tenis Kursu | info@ozelteniskursu.com | A | |
| 2 | Tennis Club | info@tennisclub.com.tr | A | |
| 3 | Performans Tenis Akademisi | info@pta.com.tr | A | |
| 4 | Maçka Tenis | mackatenis@gmail.com | A | |
| 5 | Genç Tenis Akademisi | info@genctenisakademi.com | A | |
| 6 | Optimum Tenis Akademisi | info@optimumtenis.com.tr | A | 2 Ara: Olumsuz – hatırlatma mailine "İlgilenmiyoruz, çok teşekkür ederiz." |
| 7 | Metropol Tenis Akademi | info@metropoltenisakademi.com | A | |
| 8 | BTA Tenis Akademisi | bilgi@basaksehirtenis.com | A | |
| 9 | Koşuyolu Tenis Kursu | bilgi@teniskursu.com.tr | A | |
| 10 | Ataşehir Tenis Akademisi | bilgi@atasehirtenisakademisi.com.tr | A | |
| 11 | Atmaca Tenis Akademi | info@atatenis.com.tr | A | |
| 12 | Çayyolu Tenis Kursu | can@cayyolutenis.com | A | |
| 13 | İncek Tennis Plus | incektennisplus@gmail.com | A | |
| 14 | İzmir Tenis Okulu | teniscioguz@gmail.com | A | |
| 15 | Bornova Tenis Kursu | destek@bornovatenis.com | A | |
| 16 | Tenis Atölyesi Akademi | info@tenisatolyesi.com | A | |
| 17 | Efor Tenis Kulübü | info@efortenis.com | A | |
| 18 | LD Tenis Okulları | info@ldtenis.com | A | |

### Binicilik kulüpleri: demo kopyası (12 Kasım 2026)

Şablon [mail-sablonu-binicilik.html](mail-sablonu-binicilik.html), Akademi Binicilik Kulübü örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Not: konu pilates kampanyasıyla aynı ("ders programı WhatsApp'tan çıksın"); yanıt takibinde alan adına göre ayrılmalı. Aday listesi: [sektor-binicilik.md](sektor-binicilik.md).

### Binicilik kulüpleri kampanyası: 12 Kasım 2026, 15:34–15:38 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web, uygulama içi tarayıcı). Konu: `{Kulüp} için küçük bir fikir: ders programı WhatsApp'tan çıksın` (pilates kampanyasıyla aynı konu; yanıtları alan adına göre ayırın). 17 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | Kulüp | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Anatolia Atlı Spor | anatoliaatlispor@gmail.com | A | |
| 2 | Akademi Binicilik Kulübü | info@akademibinicilik.com.tr | A | |
| 3 | Han Atlı Spor Kulübü | info@hanatlisporkulubu.com | A | |
| 4 | İshaklı Atlı Spor | ishakliatlispor@gmail.com | A | |
| 5 | Avcılar Binicilik | mehyurda@gmail.com | A | |
| 6 | İstanbul Binicilik Kulübü | info@istanbulbinicilik.com | A | |
| 7 | Valmenti Equestrian | info@valmentiequestrian.com | A | |
| 8 | Hara Atlı Spor Kulübü | info@harabinicilik.com | A | |
| 9 | Manej Urla | hello@manejurla.com | A | |
| 10 | Bursa Atlı Spor Kulübü | info@bursaatlispor.com | A | |
| 11 | Antalya At Çiftliği | info@antalyaatciftligi.com | A | |
| 12 | Güçlübey Binicilik Merkezi | info@guclubey.com.tr | A | |
| 13 | Hayberk Country Club | bilgi@hayberk.com | A | |
| 14 | Çankaya Binicilik | info@cankayabinicilik.com | B | |
| 15 | Polo Binicilik | info@polobinicilik.com.tr | B | |
| 16 | Doğuşlu Binicilik Kulübü | info@doguslubinicilik.com | B | |
| 17 | Uludağ Binicilik | info@uludagbinicilik.com | B | |

### Dans okulları: demo kopyası (12 Kasım 2026)

Şablon [mail-sablonu-dans.html](mail-sablonu-dans.html), VeDans örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-dans.md](sektor-dans.md).

### Dans okulları kampanyası: 12 Kasım 2026, 16:05–16:10 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web, uygulama içi tarayıcı). Konu: `{Okul} için küçük bir fikir: özel dersler WhatsApp'tan çıksın`. 23 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | Okul | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | VeDans | info@vedans.com | A | |
| 2 | Dans Akademi | info@dansakademi.com.tr | A | |
| 3 | X Dans Akademi | bilgi@xdans.com | A | |
| 4 | ODADans | info@odadans.com | A | 2 Ara: Olumsuz – hatırlatma mailine "şu an için ihtiyacımız bulunmuyor" (Ozan Aydemir) |
| 5 | Mavidans | bilgi@mavidans.com | A | |
| 6 | YUA Dans Atölyesi | yuadansatolyesi@gmail.com | A | |
| 7 | Büşra & Emek Dans Akademi | info@bedansakademi.com | A | |
| 8 | Havana Studio | info@havanastudio.com.tr | A | |
| 9 | Tolga Han Dans | info@tolgahandansbahcesehir.com | A | |
| 10 | Tango Nar | info@tangonar.com | A | |
| 11 | Flex Dans Akademi | info@flexakademi.com | A | |
| 12 | Trio Dans Akademisi | triodans@gmail.com | A | |
| 13 | Salsa Ankara Dans | info@salsaankaradans.com.tr | A | |
| 14 | Mady Dans Okulları | info@madydans.com | A | |
| 15 | Yumlu Akademi | info@yumluakademi.com | A | |
| 16 | İzmir Dans Atölyesi | izmirdansatolyesi@gmail.com | A | |
| 17 | Aura Sahne Sanatları | aurasahnesanatlari@gmail.com | A | |
| 18 | Viadance | infoviadance@gmail.com | A | |
| 19 | Nüans Dans ve Sanat Evi | info@nuansdans.com.tr | A | |
| 20 | Eskişehir Danset | danseteskisehir26@gmail.com | A | |
| 21 | Yıldız Dans Akademi | info@yildizdansakademi.com | B | |
| 22 | Stüdyo Dans & Bale | info@studyodansbale.com | B | 15 Kas: Geri döndü (kesin; alıcı sunucu "Domain not found", 13 Kas'tan beri gecikiyordu) |
| 23 | Max Dance Studio | maxdance@maxdance.com.tr | B | |

### Dalış okulları: demo kopyası (12 Kasım 2026)

Şablon [mail-sablonu-dalis.html](mail-sablonu-dalis.html), "Örnek Dalış Okulu" ile doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-dalis.md](sektor-dalis.md).

### Dalış okulları kampanyası: 12 Kasım 2026, 19:33–19:42 (TSİ)

Gönderen: `merhaba@dijicozum.com` (Gmail web, tam ekran yazma sayfası; alıcı adres satırından). Konu: `{Okul} için küçük bir fikir: kurs ve tekne kayıtları WhatsApp'tan çıksın`. 31 mail, her biri tek alıcılı; gönderilmiş klasöründe doğrulandı.

| # | Okul | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Bahçeşehir Diving | info@bahcesehirdiving.com | A | |
| 2 | Arden Diving | ardendiving@gmail.com | A | |
| 3 | Ayışığı Diving | info@ayisigidiving.com | A | |
| 4 | Divepark Gökçeada | info@divepark.net | A | |
| 5 | Stingray Diving | info@stingraydiving.com | A | |
| 6 | Yunus Diving | info@yunusdiving.com | A | |
| 7 | Turkuaz Dive Center | info@turkuazdivecenter.com | A | |
| 8 | Duck Dalış Merkezi | duckdalismerkezi@gmail.com | A | |
| 9 | Rota Dalış Merkezi | info@rotadalismerkezi.com | A | |
| 10 | Dive Academy Bodrum | diveacademybodrum@gmail.com | A | |
| 11 | Diving Kaleiçi | info@divingkaleici.com | A | |
| 12 | ScubaDo | info@scubado.com.tr | A | |
| 13 | Bougainville | info@bougainville.com.tr | A | |
| 14 | Octopus Kemer | ali@octopus-kemer.com | A | |
| 15 | Kalkan Dive Centre | info@kalkandiving.com | A | |
| 16 | The Divers' Club | info@thediversclub.com.tr | A | |
| 17 | Marmaris Dalış Merkezi | info@marmarisdc.com | A | |
| 18 | Marmara Sualtı Merkezi | marmarasualti@gmail.com | A | |
| 19 | Fethiye Diving Centre | fethiyedivingcentre@gmail.com | A | |
| 20 | Egesub | info@egesub.com | A | |
| 21 | Nereids Dalış Merkezi | sualti@nereidsdalismerkezi.com | A | |
| 22 | Antalya Scuba Diving | info@antalyascubadiving.com | A | |
| 23 | Motif Dalış Merkezi | info@motifdalis.com | A | |
| 24 | Guru Dive | info@gurudive.com | A | |
| 25 | İbrice Dalış Merkezi | iletisim@ibricedalismerkezi.com | A | |
| 26 | Mavi İnci Dalış | maviincidalis@maviincidalis.com | A | |
| 27 | Kanyon Diving | kanyondiving@gmail.com | B | |
| 28 | Elite Diving Centre | info@elitedivingcentre.com | B | |
| 29 | Lykia World Diving Centre | info@lykiaworlddivingcentre.com | B | |
| 30 | Alien Diving Academy | info@aliendivingacademy.com | B | |
| 31 | Mermaid Diving Club | info@mermaiddivingclub.com | B | |

### Pet kuaförleri: demo kopyası (13 Kasım 2026)

Şablon [mail-sablonu-pet.html](mail-sablonu-pet.html), Petzz Pet Kuaför örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-pet.md](sektor-pet.md) (13 salon: 12 A, 1 B).

### Kampanya 12: pet kuaförleri (13 Kasım 2026, 12:00–12:03 TSİ)

Şablon [mail-sablonu-pet.html](mail-sablonu-pet.html); `merhaba@dijicozum.com` adresinden Gmail web (tam ekran yazma, `to=` ile) gönderildi, her biri tek alıcı, 13/13 gönderilmiş klasöründe doğrulandı. Konu: "{Salon} için küçük bir fikir: bakım randevuları WhatsApp'tan çıksın".

| # | Salon | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | Petzz Pet Kuaför | info@petzzkuafor.com | A | |
| 2 | Patice Pet Kuaför | bilgi@paticepetkuafor.com | A | |
| 3 | Pink Pouf Pet Kuaför | bilgi@pinkpouf.com | A | |
| 4 | Hachiko Pet Coiffeur & Spa | info@elifiremhachiko.com | A | |
| 5 | Şirine Pet Kuaför | info@sirinepetkuafor.com | B | |
| 6 | Bee Pet Kuaför | petgroomerebru@gmail.com | A | 5 Ara: Olumsuz – hatırlatma mailine "şu an hem e-ticaret sitemiz hem randevu sistemimiz yapılıyor, ilginiz için teşekkürler" (Ebru K) |
| 7 | Kabarcık Patiler Pet Kuaförü | info@kabarcikpatiler.com | A | |
| 8 | Patiş Pet Kuaför | patispetkuafor@gmail.com | A | |
| 9 | Patipet Kuaför | info@patipetkuafor.com | A | |
| 10 | Pawty Pet Kuaförü | info@pawtypetkuafor.com | A | |
| 11 | Norveç Pet Kuaför | info@norvecpet.com.tr | A | |
| 12 | Mutlu Patiler | iletisim@mutlupatilerbursa.com | A | |
| 13 | Pet Kuaför Ezgi | info@petkuaforezgi.com | A | |

Yanıt takibine eklendi (12 kampanya, 210 işletme).

### Psikoloji merkezleri: demo kopyası (13 Kasım 2026)

Şablon [mail-sablonu-psikoloji.html](mail-sablonu-psikoloji.html), Ataşehir Psikoloji örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-psikoloji.md](sektor-psikoloji.md) (24 merkez: 23 A, 1 B).

### Kampanya 13: psikoloji merkezleri (13 Kasım 2026, 12:35–12:40 TSİ)

Şablon [mail-sablonu-psikoloji.html](mail-sablonu-psikoloji.html); `merhaba@dijicozum.com` adresinden Gmail web (tam ekran yazma, `to=` ile) gönderildi, her biri tek alıcı, 24/24 gönderilmiş klasöründe doğrulandı. Konu: "{Merkez} için küçük bir fikir: seans randevuları WhatsApp'tan çıksın".

| # | Merkez | Alıcı | Grup |
|---|---|---|---|
| 1 | Ataşehir Psikoloji | info@atasehirpsikoloji.com.tr | A |
| 2 | Renas Psikoloji | info@renaspsikoloji.com | A |
| 3 | Psikoterapi Atölyesi | merhaba@psikoterapiatolyesi.com.tr | A |
| 4 | Kilya Psikoloji | info@kilyapsikoloji.com | A |
| 5 | Kalamış Psikoloji | kalamispsikoloji@gmail.com | A |
| 6 | Cem Gümüş Psikoloji | destek@cemgumus.com | A |
| 7 | Psikoloji Bakırköy | info@psikolojibakirkoy.com.tr | A |
| 8 | Onix Psikoloji | info@onixpsikoloji.com | A |
| 9 | Şişli Terapi Enstitüsü | info@sisliterapi.com | A |
| 10 | Üsküdar Psikoloji | info@uskudarpsikolog.org | A |
| 11 | Özne Psikoloji | oznepsikoloji2024@gmail.com | A |
| 12 | Aven Psikoloji | info@avenpsikoloji.com | A |
| 13 | Rola Psikoloji | info@rolapsikoloji.com | A |
| 14 | Ankara Psikolog Merkezi | info@ankarapsikologmerkezi.com | B |
| 15 | İzmir Şans Psikoloji | izmirsanspsikoloji@gmail.com | A |
| 16 | Eka Psikoloji | info@ekapsikoloji.com | A |
| 17 | Yankı Psikoloji | destek@yankipsikoloji.com | A |
| 18 | Dünya Danışma Merkezi | info@dunyadanismamerkezi.com | A |
| 19 | Aybros Psikoloji | info@aybrospsikoloji.com | A |
| 20 | İDA Psikoloji | bilgi@idapsikoloji.com | A |
| 21 | Bornova Pedagog | psikolojiizmir@gmail.com | A |
| 22 | Sade Psikoloji | info@sadepsikoloji.com.tr | A |
| 23 | Bursa Pozitif Yaşam | bursapozitifyasam@gmail.com | A |
| 24 | Mia Psikoloji | bilgi@miapsikolojibursa.com | A |

Yanıt takibine eklendi (13 kampanya, 234 işletme).

### Oto detailing: demo kopyası (13 Kasım 2026)

Şablon [mail-sablonu-detailing.html](mail-sablonu-detailing.html), Automix Detailing örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-detailing.md](sektor-detailing.md) (14 stüdyo, hepsi A).

### Kampanya 14: oto detailing (13 Kasım 2026, 13:05–13:09 TSİ)

Şablon [mail-sablonu-detailing.html](mail-sablonu-detailing.html); `merhaba@dijicozum.com` adresinden Gmail web (tam ekran yazma, `to=` ile; uygulama tarayıcısı kapalı olduğu için Chrome üzerinden) gönderildi, her biri tek alıcı, 14/14 gönderilmiş klasöründe doğrulandı. Konu: "{Stüdyo} için küçük bir fikir: araç randevuları WhatsApp'tan çıksın".

| # | Stüdyo | Alıcı | Grup |
|---|---|---|---|
| 1 | Pendik Auto Detailing | info@pendikautodetailing.com | A |
| 2 | X10 Car Detailing | x10detailing@gmail.com | A |
| 3 | Car City Detailing | info@carcitydetailing.com | A |
| 4 | Enkar Garage | enkargarage@gmail.com | A |
| 5 | İstanbul Araç Seramik Kaplama | info@istanbularacseramikkaplama.com | A |
| 6 | Automix Detailing | info@automix.tr | A |
| 7 | Çankaya Garage | info@cankayagarage.com | A |
| 8 | DBY Detailing | dbydetailing@gmail.com | A |
| 9 | CS Detailing | info@izmirdetailing.com | A |
| 10 | İzmir PPF Merkezi | info@izmirppfmerkezi.com | A |
| 11 | Finish Auto Detailing | info@finishautodetailing.com | A |
| 12 | BeCar Studio | becarstudio.tr@gmail.com | A |
| 13 | Master Garage | info@mastergarage.com.tr | A |
| 14 | Mersin Çizik Onarım | iletisim@mersincizikonarim.com | A |

Yanıt takibine eklendi (14 kampanya, 248 işletme).

### Dil kursları: demo kopyası (13 Kasım 2026)

Şablon [mail-sablonu-dil.html](mail-sablonu-dil.html), SDM Dil Okulu örneğiyle doldurulup `merhaba@dijicozum.com` adresinden (Gmail web, Chrome) ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi; gönderilmiş klasöründe doğrulandı. Aday listesi: [sektor-dil.md](sektor-dil.md) (13 kurs, hepsi A).

### Kampanya 15: dil kursları (13 Kasım 2026, 14:10–14:14 TSİ)

Şablon [mail-sablonu-dil.html](mail-sablonu-dil.html); `merhaba@dijicozum.com` adresinden Gmail web (tam ekran yazma, `to=` ile, Chrome) gönderildi, her biri tek alıcı, 13/13 gönderilmiş klasöründe doğrulandı. Konu: "{Kurs} için küçük bir fikir: ders randevuları WhatsApp'tan çıksın".

| # | Kurs | Alıcı | Grup | Yanıt |
|---|---|---|---|---|
| 1 | SDM Dil Okulu | info@sdm.com.tr | A | – |
| 2 | Yabancıdan Özel Ders | bilgi@yabancidanozelders.com | A | – |
| 3 | Englishbox | bakirkoy@englishbox.com.tr | A | – |
| 4 | İngiliz Akademi | info@ingilizakademi.com.tr | A | 8 Ara: Geri döndü (geçici) – hatırlatma maili teslim edilemedi, "450 Domain not found"; Gmail 9 Ara'ya kadar yeniden deniyor (ilk mail 13 Kas'ta sorunsuz gitmişti); 9 Ara: ikinci gecikme bildirimi; 10 Ara: Geri döndü (kesin; hatırlatma maili teslim edilemedi, "450 Domain not found") |
| 5 | Just English | info@justenglishtr.com | A | 13 Kas: Otomatik yanıt ("e-postanız ulaştı, ilgili departmana iletildi, dönüş sağlanacak"); 7 Ara: hatırlatma mailine aynı otomatik yanıt; gerçek yanıt bekleniyor |
| 6 | Just For Speaking | info@justforspeaking.com | A | – |
| 7 | TAÇ Yabancı Dil Kursu | info@kizilaytacdil.com | A | – |
| 8 | IFB Türkiye | info@ifb-turkiye.com | A | – |
| 9 | Bilişsel Akademi | info@bilisselakademi.com | A | – |
| 10 | OYDEM Dil Okulları | oydem@oydem.com.tr | A | – |
| 11 | Önder Dil Okulu | info@onderdil.com | A | – |
| 12 | Language Zone | info@languagezone.com.tr | A | – |
| 13 | British Express | antalyabritishexpress@gmail.com | A | – |

Yanıt takibine eklendi (15 kampanya, 261 işletme).

## Teslim edilebilirlik testi (26.11.2026)

261 maile hiç gerçek yanıt gelmeyince kontrol edildi.

- Gmail "farklı gönder" ayarı merhaba@ için zaten smtp.turkticaret.net:587 (TLS) kullanıyor.
- mail-tester.com sonucu **8.9/10** (dil şablonunun sade hali):
  - SPF pass (31.186.18.74, turkticaret)
  - DKIM pass (selector `mail`, d=dijicozum.com)
  - DMARC pass (p=none)
  - Kara listede değil, kırık link yok.
- Puan kırılan yerler:
  - HTML_IMAGE_ONLY_24 (+1.3): az metin, çok görsel.
  - List-Unsubscribe başlığı yok.
- Sonuç: Kimlik doğrulama sorunu yok, DNS'te değişiklik gerekmiyor. Yanıt alınamamasının sebebi büyük olasılıkla içerik ve kanal: görselli, tanıtım havasındaki mailler Gmail'de "Promosyonlar" sekmesine düşüyor, ayrıca soğuk mail yanıt oranı düşük.
- Sonraki adım: görselsiz, kısa, düz metin hatırlatma maili; günde 30–40 gönderim; Instagram/WhatsApp kanalını denemek.

### Hatırlatma maili: demo kopyası (26.11.2026)

[mail-sablonu-hatirlatma.html](mail-sablonu-hatirlatma.html) kullanıcının isteğiyle görselli: tek görsel, kısa metin, sonunda bir soru. SDM Dil Okulu örneğiyle doldurulup merhaba@'dan ilhanakkus@gmail.com'a `[DEMO]` konusuyla gönderildi. Asıl gönderim, her işletmenin ilk mail dizisinde "Yanıtla" ile yapılacak; günde en fazla 30–40 mail. Onay bekleniyor.

### Hatırlatma kampanyası, 1. gün (26.11.2026)

Kullanıcı onay verdi ("Gönder"). Gönderilen: 35/35, kuyruğun 1–35. satırları (diş, güzellik, fizyoterapinin ilk 4'ü). Hepsi ilk mailin dizisinde "Re:" yanıtı olarak, merhaba@'dan gitti; gönderilmiş klasöründe 35 dizi doğrulandı. Kuyruk: [hatirlatma-kuyruk.md](hatirlatma-kuyruk.md); kalan 220 işletme ~7 günde gönderilecek.

### Hatırlatma kampanyası, 2. gün (30.11.2026)

- 27.11'deki zamanlanmış çalışma yalnızca Diafiz'i (satır 36) gönderdi, sonra API bağlantı hatasıyla düştü; kuyruğa işlenmemişti. Gmail'de doğrulandı, satır "27 Kas" olarak işaretlendi.
- Akdeniz Deva (satır 43) atlandı: 26.11'de WhatsApp'tan olumlu yanıt ("olabilir") vermişti; hatırlatma maili uygunsuz olurdu.
- Gönderim öncesi Gmail'de gerçek yanıt yok (yalnızca Hepsiburada/Instagram bildirimleri).
- Gönderilen: 35/35, kuyruğun 37–42 ve 44–72. satırları (fizyoterapi, pilates, veterinerin ilk 9'u). Hepsi ilk mailin dizisinde "Re:" yanıtı, merhaba@'dan, tek alıcı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/11/30` araması 35 dizi döndürdü, gönderim sayısıyla eşit.
- Kalan: 183 işletme (73–255).

### Hatırlatma kampanyası, 3. gün (01.12.2026)

- Gönderim öncesi Gmail'de gerçek yanıt ya da geri dönen mail yok.
- Gönderilen: 35/35, kuyruğun 73–107. satırları (veterinerin son 8'i, lazer, işitme, tenisin ilk 4'ü). Hepsi ilk mailin dizisinde "Re:" yanıtı, merhaba@'dan, tek alıcı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/01` araması 35 dizi döndürdü, gönderim sayısıyla eşit.
- Kalan: 148 işletme (108–255).

### Hatırlatma kampanyası, 4. gün (02.12.2026)

- Gönderim öncesi Gmail'de yeni gerçek yanıt ya da geri dönen mail yok (Novar Poliklinik'in 1.12'deki otomatik yanıtı zaten kayıtlı).
- Gönderilen: 35/35, kuyruğun 108–142. satırları (tenisin son 14'ü, binicilik, dansın ilk 4'ü). Hepsi ilk mailin dizisinde "Re:" yanıtı, merhaba@'dan, tek alıcı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/02` araması 35 dizi döndürdü, gönderim sayısıyla eşit.
- Kalan: 113 işletme (143–255).

### Hatırlatma kampanyası, 5. gün (03.12.2026)

- Gönderimden önce Gmail'e yeni gerçek yanıt ya da geri dönen mail gelmemiş. ODADans ve Optimum Tenis retleri 2.12'de zaten işlenmişti.
- Gönderilen: 34 mail, kuyruğun 143–163 ve 165–177. satırları (dansın son 18'i, dalışın 16'sı). Hepsi ilk mailin dizisinde "Re:" yanıtı olarak, merhaba@ adresinden ve tek alıcıya gitti.
- Divepark Gökçeada (satır 164) gönderilmedi. İlk mailin konusunda yalnızca "Divepark" yazıyor, kuyruktaki ad konuda geçmiyor. Kural gereği durduruldu. Satır "beklemede" olarak işaretlendi; gönderilip gönderilmeyeceğine kullanıcı karar verecek.
- ScubaDo'da (satır 172) "İleti gönderildi" bildirimi yakalanamadı. Gmail'de mailin gittiği doğrulandı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/03` araması 34 dizi döndürdü. Sayı gönderilen mail sayısıyla aynı.
- Kuyruktaki 108–142. satırlarda bozuk "|| 2 Ara" sütun biçimi düzeltildi.
- Kalan: 78 işletme (178–255), bunlara satır 164 dahil değil.

### Hatırlatma kampanyası, 6. gün (04.12.2026)

- Gönderimden önce Gmail'e işletmelerden gerçek yanıt ya da geri dönen mail gelmemiş; gelen kutusunda yalnızca bildirim ve bültenler var.
- Gönderilen: 35/35, kuyruğun 178–212. satırları (dalışın son 14'ü, pet kuaförün 13'ü, psikolojinin ilk 8'i). Hepsi ilk mailin dizisinde "Re:" yanıtı olarak, merhaba@ adresinden ve tek alıcıya gitti; 35'inde de "İleti gönderildi" bildirimi alındı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/04` araması 35 dizi döndürdü. Sayı gönderilen mail sayısıyla aynı.
- Kalan: 43 işletme (213–255), bunlara satır 164 (Divepark Gökçeada, beklemede) dahil değil.

### Hatırlatma kampanyası, 7. gün (07.12.2026)

- Gönderimden önce Gmail'e işletmelerden yeni gerçek yanıt ya da geri dönen mail gelmemiş. Bee Pet Kuaför reddi 5.12'de zaten işlenmişti.
- Gönderilen: 35/35, kuyruğun 213–247. satırları (psikolojinin son 16'sı, detailing'in 14'ü, dil okullarının ilk 5'i). Hepsi ilk mailin dizisinde "Re:" yanıtı olarak, merhaba@ adresinden ve tek alıcıya gitti.
- İstanbul Araç Seramik Kaplama'da (satır 233) "İleti gönderildi" bildirimi yakalanamadı ve döngü durdu. Gmail'de mailin gittiği doğrulandı, gönderim 234'ten devam etti.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/07` araması 35 dizi döndürdü. Sayı gönderilen mail sayısıyla aynı.
- Kalan: 8 işletme (248–255), bunlara satır 164 (Divepark Gökçeada, beklemede) dahil değil.

### Hatırlatma kampanyası, 8. gün (08.12.2026)

- Gönderimden önce Gmail'e işletmelerden yeni gerçek yanıt ya da geri dönen mail gelmemiş. Just English'in 7.12'deki otomatik yanıtı zaten kayıtlı.
- Gönderilen: 8/8, kuyruğun 248–255. satırları (dil okullarının son 8'i). Hepsi ilk mailin dizisinde "Re:" yanıtı olarak, merhaba@ adresinden ve tek alıcıya gitti; 8'inde de "İleti gönderildi" bildirimi alındı.
- Doğrulama: `in:sent "gözden kaçmış olabilir" after:2026/12/08` araması 8 dizi döndürdü. Sayı gönderilen mail sayısıyla aynı.
- Kuyrukta gönderilmemiş satır kalmadı. Satır 164 (Divepark Gökçeada) hâlâ "beklemede"; kullanıcı kararı bekleniyor.
