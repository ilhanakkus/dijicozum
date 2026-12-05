# WhatsApp mesaj şablonu (kısa, samimi; onay bekliyor)

```
Merhaba, kolay gelsin 🙂 Ben İlhan.
{İşletme} için küçük bir online randevu sayfası hazırladım, bir bakar mısınız?
https://dijicozum.com/demo/randevu-{demo}?kn={İşletme_URL}&utm_source=whatsapp
Hoşunuza giderse sizin için ücretsiz kurarım.
```

## A/B deneyi: 1. tur (26.11.2026, 14:34–14:47)

Gönderen: 0545 157 93 11 (WhatsApp Business Web). Kuyruğun ilk 20 işletmesi sırayla A/B'ye bölündü.

- **A (link ile):** "Merhaba, kolay gelsin 🙂 Ben İlhan. {İşletme} için küçük bir online randevu sayfası hazırladım, bir bakar mısınız? {demo linki, utm_content=A} Hoşunuza giderse sizin için ücretsiz kurarım."
- **B (soru, link yok):** "Merhaba, kolay gelsin 🙂 Randevuları hâlâ WhatsApp'tan mı alıyorsunuz? Sizin için küçük bir online randevu sayfası hazırladım, incelemek ister misiniz?"
  - İlk 2 B mesajı (Tülay Kalmaz, Mithatpaşa Dent) eski sonla gitti: "göstereyim mi?". Kullanıcı ardından metni "incelemek ister misiniz?" olarak değiştirdi.

| İşletme | Numara | Grup | Durum (26.11 14:50) |
|---|---|---|---|
| New You Güzellik Merkezi | 0533 502 38 37 | A | gönderildi |
| Tülay Kalmaz Beauty Center | 0530 425 87 82 | B | gönderildi (eski son) |
| Ankara Lazer | 0506 484 89 34 | A | gönderildi |
| Mithatpaşa Dent | 0552 282 59 11 | B | gönderildi (eski son) |
| ÖzbuDent | 0541 673 22 80 | A | gönderildi |
| Eyrice Diş | 0505 771 14 96 | B | gönderildi; otomatik karşılama |
| DentRoyal | 0552 184 02 42 | A | iletilmedi (Meta API'li işletme hesabı, mesaj sohbette görünmüyor) |
| DentisLife | 0545 449 70 60 | B | gönderildi; otomatik karşılama |
| Dentsahil | 0553 777 24 45 | A | gönderildi |
| DentAtaşehir | 0533 486 55 41 | B | gönderildi; yanıt: "Teşekkürler" |
| İzmir Dental Klinik | 0544 502 42 84 | A | gönderildi |
| Evrensel Diş | 0530 660 48 86 | B | gönderildi |
| DentLeon | 0501 344 35 36 | A | gönderildi |
| OPC Klinik | 0501 357 70 70 | B | gönderildi |
| Talin Güzellik Merkezi | 0543 520 00 77 | A | gönderildi; otomatik karşılama |
| Mabel Güzellik | 0507 829 40 40 | B | gönderildi; otomatik karşılama |
| Dermopark VIP | 0552 397 56 53 | A | numara WhatsApp kullanmıyor |
| Dore Güzellik | 0545 425 53 98 | B | gönderildi |
| Mediplast Güzellik Merkezi | 0552 650 60 00 | A | gönderildi |
| Başakşehir Beauty | 0541 547 14 46 | B | gönderildi |

İletilen: 18 mesaj (A 8, B 10). Sonuçlar 28.11.2026'da değerlendirilecek; ölçüt, otomatik olmayan yanıtlar ve A linkine gelen tıklamalar.

## A/B deneyi: 2. tur (26.11.2026, 14:49–14:58)

Kuyruğun 21–34. satırları gönderildi (14 mesaj, A 7 / B 7): Sevil Muradova (A), Lima Estetik (B), Evolusi (A), Ata Estetik (B, otomatik karşılama), Clinika Estetik (A), MediDerm (B), Dr. Beauty Laser (A), M Terapi (B), Maltepe Fizik Tedavi (A), Burcu Yanardağ Pilates (B), PiaForm (A), İyi Duy İşitme (B), Başkent Ses İşitme (A), Diyalog İşitme (B, otomatik karşılama). Başakşehir Beauty (1. tur) otomatik karşılama gönderdi.
15:00–15:02'de kalan 6 işletmeye de gönderildi: Kalamış Psikoloji (A), Özne Psikoloji (B), İzmir Şans Psikoloji (A), Yenitepe Diş (B), Ataşehir Fizik Tedavi (A, otomatik karşılama), Ulus Fizyoterapi (B). Kuyruğun ilk 40 satırı bitti. Toplam 38 mesaj iletildi (A 18, B 20).

**İlk olumlu yanıt:** İyi Duy İşitme (B grubu) 14:57'de "olur" yazdı. 14:59'da demo linki gönderildi: randevu-isitme, kn=İyi Duy İşitme, utm_content=B.

## Tıklama takibi

`functions/demo/_middleware.js` (Cloudflare Pages Function) utm_source taşıyan her demo açılışını ntfy.sh/dijicozum-1d976faaf181 konusuna bildirir. Bildirimde işletme adı, demo, cihaz ve kaynak yer alır. Bu sayım çerez onayından bağımsızdır; önizleme botları (WhatsApp, Facebook vb.) sayılmaz.
- Telefonda anlık bildirim: ntfy uygulamasında bu konuya abone olun.
- Geçmiş: `curl -s "https://ntfy.sh/dijicozum-1d976faaf181/json?poll=1&since=12h"`. ntfy kayıtları 12 saat tutar.
- 14:56'daki PiaForm bildirimi, bot filtresinden önce WhatsApp önizlemesinden geldi; tıklama sayılmaz.

## 3. tur (26.11.2026, 15:10–15:30)

Kuyruğun 41–54. satırları: 13 mesaj iletildi (A 7 / B 6). İletilenler: Fizyonef (A), Enerji Tıp Merkezi (B), Fzt. Fatma Aslan (A), Akdeniz Deva (B), Yusuf Onkol Fizik Tedavi (A), Terapilates (B), Zeo Pilates (A), Naura Pilates (B), Gen Pilates (A), Plus Pilates (B), Beşiktaş Stüdyo (A), Aqua Pilates (B), Ankara Pilates (A).
- Aslı Eralp Lazer ve Güzellik: numara WhatsApp kullanmıyor.
- Duyses İşitme gönderilirken WhatsApp Web oturumu kapandı ve QR istedi. Gönderim durduruldu.
- Bekleyen 6 işletme: Duyses İşitme, Sesplus İşitme, Antalya İşitme Cihazları Merkezi, Uzman İşitme Merkezi, Teta Ses, Neva İşitme.

Günün toplamı: 51 mesaj iletildi (A 25, B 26).

## 26.11.2026 akşam: WhatsApp kısıtlaması

Kullanıcının bildirdiğine göre WhatsApp numarayı kısıtladı. Toplu gönderim durduruldu; kısıtlama kalkana kadar yeni soğuk mesaj gönderilmeyecek.

**Olumlu yanıt:** Akdeniz Deva Fizyoterapi (Antalya, 0552 750 71 71, B grubu) "olabilir" yazdı. Yanıtı kullanıcı kendisi gönderecek; demo linki: randevu-fizyoterapi, kn=Akdeniz Deva, utm_content=B.

## 27.11.2026: 4. tur (yavaş tempo, kısıtlama sonrası)

Kullanıcı numarayı yeniden bağladı. Güvenli tempo: günde en fazla 8 mesaj, yalnızca B metni (linksiz), mesajlar arası yaklaşık 90 sn, her gönderimde kısıtlama uyarısı kontrolü.
İletilenler (8, hepsi B): Sesplus İşitme, Antalya İşitme Cihazları Merkezi, Uzman İşitme Merkezi, Teta Ses, Neva İşitme, Ataşehir Psikoloji, Renas Psikoloji, Kilya Psikoloji (otomatik yanıt geldi).
- Duyses İşitme: 26.11'deki mesaj aslında iletilmiş (otomatik yanıt geldi), tekrar gönderilmedi.
- Uyarı ya da kısıtlama görülmedi.
- Sıradaki: kuyruk #64'ten devam.

## A/B deneyi: sonuç (28.11.2026)

1. turdaki 18 iletilen mesajın sohbetleri 28.11.2026'da WhatsApp Web'de okundu (yalnızca okuma, hiçbir mesaj gönderilmedi).

| İşletme | Grup | Sonuç |
|---|---|---|
| New You Güzellik Merkezi | A | yanıt yok |
| Ankara Lazer | A | yanıt yok |
| ÖzbuDent | A | yanıt yok |
| Dentsahil | A | yanıt yok |
| İzmir Dental Klinik | A | yanıt yok |
| DentLeon | A | otomatik karşılama (17:28, "bizi tercih ettiğiniz için teşekkür ederiz, size nasıl yardımcı olabiliriz") |
| Talin Güzellik Merkezi | A | otomatik karşılama |
| Mediplast Güzellik Merkezi | A | yanıt yok (sohbet boş görünüyor, mesaj DentRoyal gibi görünmüyor olabilir) |
| Tülay Kalmaz Beauty Center | B | yanıt yok |
| Mithatpaşa Dent | B | yanıt yok |
| Eyrice Diş | B | otomatik karşılama |
| DentisLife | B | otomatik karşılama (2 mesaj) |
| DentAtaşehir | B | gerçek yanıt: "Teşekkürler" (nazik ret) |
| Evrensel Diş | B | yanıt yok |
| OPC Klinik | B | yanıt yok |
| Mabel Güzellik | B | otomatik karşılama |
| Dore Güzellik | B | yanıt yok |
| Başakşehir Beauty | B | otomatik karşılama (Dr. Nadir Harmankaya kliniği) |

| | A (link ile) | B (soru, link yok) |
|---|---|---|
| Gerçek yanıt | 0 / 8 (%0) | 1 / 10 (%10) |
| İlgili yanıt | 0 | 0 |
| Otomatik karşılama | 2 | 4 |
| "İstemiyorum / çıkar" | 0 | 0 |

- 1. turda ilgilenen işletme çıkmadı. Tek gerçek yanıt DentAtaşehir'in "Teşekkürler"i; ek yanıt gerekmiyor.
- Sonraki turlardaki iki olumlu yanıt da B metnine geldi: İyi Duy İşitme ("olur", 26.11) ve Akdeniz Deva Fizyoterapi ("olabilir", 26.11). A metnine hiçbir turda gerçek yanıt gelmedi.
- A linkine gelen tıklamalar ölçülemedi: ntfy kayıtları 12 saat tutuyor, 26.11 tıklamaları silinmiş.
- **Karar önerisi:** Kuyruğun kalanına B metniyle ("Randevuları hâlâ WhatsApp'tan mı alıyorsunuz? … incelemek ister misiniz?") devam edilsin, linki yalnızca olumlu yanıt verenlere gönderilsin. Bu, kısıtlama sonrası belirlenen yavaş tempoyla da uyumlu (linksiz mesaj spam sayılma riskini azaltır).
- Örnek çok küçük (18 mesaj, en fazla 1 gerçek yanıt); fark istatistiksel olarak anlamlı değil. Sonuç yön gösterir, kesin değil.

- 30.11 kontrol: Kilya Psikoloji "Teşekkürler, şu anda ihtiyaç duymuyoruz" (ret, tekrar yazılmayacak). Diğer 7 B mesajına yanıt yok. İyi Duy ve Akdeniz Deva için yeni yanıt yok.

## 30.11.2026: 5. tur (8 B mesajı, yavaş tempo)

İletilenler (kuyruk #64–71, hepsi B): Cem Gümüş Psikoloji, Onix Psikoloji (otomatik karşılama), Şişli Terapi Enstitüsü, Üsküdar Psikoloji (otomatik karşılama, "dempsikoloji kurumsal numarası"), Rola Psikoloji, Ankara Psikolog Merkezi (otomatik karşılama, Klinik Psikolog Umut Kılıç), Eka Psikoloji, Yankı Psikoloji.
- Uyarı ya da kısıtlama görülmedi. Sıradaki: kuyruk #72.

## 01.12.2026: 6. tur (B metni, yavaş tempo)

Kuyruk #72–82. İletilen 7 mesaj (hepsi B): Dünya Danışma Merkezi, Aybros Psikoloji, Sade Psikoloji (otomatik karşılama), Papyon Veteriner, Heka Veteriner Kliniği, Rönesans Veteriner, Bakırköy Lazer.
- WhatsApp kullanmıyor (4, hepsi "cep" kaynaklı): Dent Oran, Este Lórien, Derma Lazer, Laserlab.
- 30.11 yanıtları: Eka Psikoloji "Teşekkürler, ilgilenmiyoruz" (ret); Yankı ve Üsküdar otomatik karşılama.
- Uyarı ya da kısıtlama yok. Sıradaki: #83 (Novar Poliklinik; e-postaya otomatik yanıt vermişti).

## 01.12.2026: Strateji değişikliği

- Neden: yaklaşık 360 e-posta ve 81 WhatsApp mesajına karşılık 2 olumlu yanıt; olumlu yanıt verenler bile demoyu açmadı. Güven (referans yok, "ücretsiz" şüphesi), hissedilmeyen dert, belirsiz fiyat ve herkese aynı mesaj eksik görüldü.
- Sıcak adaylara (İyi Duy, Akdeniz Deva) 01.12 13:10'da görüşme isteyen takip mesajı gönderildi: "Randevu örneğine bakabildiniz mi? Uygunsanız 5 dakikalık kısa bir görüşmede… Size hangi gün ve saat uyar?"
- Fiyat kullanıcı onayıyla siteye eklendi: randevu sistemi ilk ay ücretsiz, sonra aylık 499 TL, kurulum ücreti ve taahhüt yok.
- Soğuk mesajlar artık sektöre özel yazılacak; ilk sektör pilates.

### C metni (pilates stüdyoları)
"Merhaba, kolay gelsin 🙂 Paket seanslarını ve son dakika iptallerini hâlâ defter ya da WhatsApp'tan mı takip ediyorsunuz? Üyelerin boş derse kendisi yazıldığı, kalan seansını görebildiği küçük bir sayfa hazırladım. İlk ay ücretsiz, sonra aylık 499 TL. İncelemek ister misiniz?"
- Link yalnızca olumlu yanıt verene gider (demo: randevu-pilates).
- Kuyrukta yalnızca 4 gönderilmemiş pilates stüdyosu var (#128–131); yeni pilates adayları bulunacak.

## Yanıt kontrolü (2 Aralık 2026)
- Mail: ODADans ("şu an ihtiyacımız yok") ve Optimum Tenis ("ilgilenmiyoruz") hatırlatmaya ret verdi. Başka yanıt yok.
- WhatsApp: yeni gerçek yanıt yok. İyi Duy ve Akdeniz Deva takip mesajını henüz cevaplamadı. Papyon, Sade, Rönesans, Yankı, Dem otomatik yanıt.

## Pilates 1. tur (2 Aralık 2026, C metni, #234–241)
8/8 gönderildi, kısıtlama uyarısı yok: Art'y, Lena, Peony, Sihirli Çember, Montes, Jungle, Otro, So Chill (hepsi Ankara). Sıradaki: #242 Geyik Pilates.

## Yanıt kontrolü (5 Aralık 2026)
- Mail: Bee Pet Kuaför ret ("e-ticaret sitemiz ve randevu sistemimiz yapılıyor"). Önceki: ODADans, Optimum Tenis ret. Olumlu yanıt yok.
- WhatsApp pilates 1. tur (8): gerçek yanıt yok; Montes otomatik karşılama. İyi Duy ve Akdeniz Deva takibe cevap vermedi.
- Tespit: toplu soğuk mesaj (≈250 mail + ≈90 WhatsApp) 0 müşteri. Ret gerekçeleri "ihtiyaç yok / zaten yaptırıyoruz". Kanal değişikliği gerekiyor.

## Sıcak adaylar için özel sayfalar (5 Aralık 2026)
- https://dijicozum.com/demo/ozel/akdeniz-deva: kendi 6 hizmeti, Fzt. Serdar ve Nisa Beyza Mataracı, Pzt–Cum 09–19. Fiyat yazılmadı ("Merkezde belirlenir").
- https://dijicozum.com/demo/ozel/iyi-duy: ücretsiz test, Phonak deneme, SGK, teknik servis; Kerem Aydın ve Ali Sarıyıldız; hafta içi 09–18.
- noindex; bilgiler işletmelerin kendi sitelerinden. Henüz gönderilmedi, kullanıcı onayı bekleniyor.
