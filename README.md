Türkçe | [English](README.en.md)

# Doğal Gaz Dağıtımında Çevrimiçi Faturalama

<p align="center">
  <img src="docs/casio-it-9000.png" alt="Üstünde termal yazıcı bulunan Casio IT-9000 el terminali" width="240"><br>
  <sub>Casio IT-9000, üstünde dahili termal yazıcısıyla. Ürün görseli: Casio.</sub>
</p>

2012'de bir doğal gaz dağıtım şirketinin saha faturalamasını çevrimdışından çevrimiçine taşıdım. Casio IT-9000 el
terminallerini satın aldım, terminalde çalışan istemciyi de arkasındaki sunucu yazılımını da kendim tasarlayıp yazdım.

Sonuçta iş şuna döndü: Sayaç okuma görevlisi sayacın barkodunu okutuyor, endeksi giriyor, fatura merkezde hesaplanıp
mobil ağdan geri geliyor ve abonenin kapısında basılıyordu. Ayda on binlerce fatura bu yoldan geçti.

| | |
|---|---|
| **Cihaz** | Casio IT-9000: barkod okuyucu, dahili yazıcı, GPS, kamera, mobil veri |
| **İstemci** | C#, .NET Compact Framework 3.5, Windows Mobile, P/Invoke ile yerel (native) çağrılar |
| **Sunucu** | SOAP web servisleri, MS SQL Server ve Oracle 11g |

Terminalde çalışan kodu [`legacy/`](legacy/) klasörüne koydum, sadece hassas bilgileri maskeledim. Sunucu tarafı bu
depoda yok.

## Neden uğraştım?

Öncesinde başka bir şirketin çevrimdışı altyapısını kullanıyor, her ay lisans ve destek parası ödüyorduk. Kendi
sistemimizi yazarak şirketi bu masraftan kurtardım.

Tek mesele para da değildi. Çevrimdışı çalışırken terminal ile fatura sistemi ancak eşitleme yapılınca aynı şeyi
biliyordu. O ana kadar basılan fatura eski veriye dayanabiliyor, merkez de sahada ne olup bittiğini göremiyordu.

Çevrimiçine geçince bu dert bitiyor ama yük bu sefer cihaza biniyor. Cihaz mobil bağlantıya muhtaç, bir sürü donanımla
aynı anda konuşuyor, üstelik pille çalışıyor. Bir de onu sayacın başında, ayakta duran biri kullanacak. İstemciyi
yazarken aklımda hep bunlar vardı.

## Nasıl çalışıyor?

```mermaid
flowchart LR
    subgraph T["Casio IT-9000 terminali"]
        UI["Faturalama istemcisi<br/>C# / .NET CF 3.5"]
        HW["Barkod okuyucu, yazıcı,<br/>GPS, kamera, GSM modülü"]
        UI <--> HW
    end
    UI -->|"Mobil veri veya<br/>yerel ağ üzerinden SOAP"| WS["Fatura web servisi"]
    UI -->|"cihaz lisans kontrolü"| LS["Lisans servisi"]
    WS --> DB[("Fatura sistemi")]
    SUP["Yetkilinin telefonu"] -.->|"SMS komutları"| UI
```

### Bir fatura nasıl kesiliyor?

```mermaid
sequenceDiagram
    actor R as Sayaç okuma görevlisi
    participant T as Terminal
    participant S as Fatura servisi
    R->>T: Tetiğe basar, sayacın barkodunu okutur
    R->>T: Sayaç endeksini girer
    T->>T: Sinyal gücünü ve girişi kontrol eder
    T->>S: Sayaç no, endeks, terminal ve personel bilgisi
    S->>S: Faturayı hesaplar ve kaydeder
    S-->>T: Fatura kalemleri, ödenmemiş faturalar, basılacak mesajlar
    T->>R: Faturayı yerinde basar
```

Terminal endeksi gönderiyor, gelen cevabı basıyor, o kadar. **Bütün hesabı bilerek sunucuda bıraktım.** Tarife ve vergi
kuralları tek yerde duruyor, fiyat değişince sahadaki cihazlara tek tek dokunmak gerekmiyor.

## Terminale neler koydum?

- **Faturalama:** Fatura kesiyor, son faturayı yeniden basıyor, eski faturaları listeleyip suretini çıkarıyor. Aynı
  sayaca üst üste fatura kesilmesin diye araya bir onay sorusu koydum.
- **Abone sorgulama:** Sayaç ya da abone numarasıyla arıyorsunuz, ödenmemiş faturalar da geliyor.
- **Saha bildirimleri:** Bildirim listesi sunucudan geliyor, görevli seçip basıyor.
- **Konum takibi:** GPS konumunu baz istasyonu bilgisiyle birlikte gönderiyor. Takip açıkken, ayar değiştirilmediyse beş
  dakikada bir.
- **SMS ile uzaktan komut:** Yetkili bir telefondan SMS atıp takibi açıp kapatabiliyor, aralığını değiştirebiliyor, son
  faturayı yeniden bastırabiliyor, hatta terminali yeniden başlatabiliyorsunuz. Yetkili olsun olmasın gelen her mesajın
  kaydını tutuyorum.
- **Fotoğraf:** Görevli sahada fotoğraf çekip altına not yazabiliyor.
- **Giriş kontrolü:** Hem cihazın donanım kimliklerine hem de kullanıcıya bakıyorum. Girişler de kaydediliyor.

## Ekranlar

2012'de yazdığım istemci, Windows Mobile emülatöründe çalışırken. Casio donanımının ve sunucunun yerine sahtelerini koydum,
abone bilgileri de uydurma.

| Abone bilgisi | Sorgulanıyor | Ödenmemiş faturalar | Saha bildirimleri |
|:---:|:---:|:---:|:---:|
| <img src="docs/screens/customer.png" alt="Sayaç numarasıyla sorgulanan örnek abonenin bilgileri" width="200"> | <img src="docs/screens/searching.png" alt="Sunucudan cevap beklerken grileşen ekran" width="200"> | <img src="docs/screens/unpaid-invoices.png" alt="Abonenin ödenmemiş faturalarının listesi" width="200"> | <img src="docs/screens/notices.png" alt="Basılacak bildirimin seçildiği liste" width="200"> |

## Terminalin dışında kalanlar

İş terminalle bitmedi. Terminallerin GPS konumunu Google Haritalar üzerinde izlenebilir hâle getirdim, kamerayla çekilen
fotoğrafları bir görüntü sunucusuna aktardım. Bankalarla entegrasyon ve eşzamanlı fatura aktarımı için gereken web
servislerini de hazırladım.

## Verdiğim kararlar ve bedelleri

| Ne yaptım? | Neden? | Bedeli ne oldu? |
|---|---|---|
| Hesabı sunucuda bıraktım, istemciyi ince tuttum | Fiyat ve vergi için tek doğru kaynak olsun | Bağlantı yoksa fatura da yok |
| Tetik tuşlarının görevini ayarlanabilir yaptım | Tek elle okuma, sorgulama ya da doğrudan faturalama yapılabilsin | Yönetmem gereken durum sayısı arttı |
| Uzaktan komut için SMS'i seçtim | Veri bağlantısı ya da web servisi çalışmasa da ulaşabileyim | Güven, gönderen numaraya kaldı |
| GPS'in yanına baz istasyonu bilgisini ekledim | GPS konum bulamayınca en azından yaklaşık yeri bileyim | Hassasiyeti düşük |
| Mobil modülü uygulamadan açıp kapattım, ekran ışığını kıstım | Pil sahada daha uzun dayansın | Açılışta biraz daha bekleniyor |

## Bugün yazsam neyi farklı yapardım?

- **Önce çevrimdışı çalışırdı.** Her fatura için bağlantı şart koşmazdım. Okumaları cihazda kuyruğa alır, mükerrer kaydı
  önleyen bir işlem anahtarıyla (idempotency key) sonradan eşitlerdim.
- **İletişimi doğru dürüst korurdum.** HTTPS ve cihaz başına kısa ömürlü belirteç (token) kullanırdım. 2012'deki istemci
  düz HTTP ile, tek bir ortak servis hesabı üzerinden konuşuyordu.
- **Uzaktan komutları imzalardım.** Gönderen numara taklit edilebiliyor, tek başına ona güvenmezdim.
- **Kodu bölerdim.** Ana form 3.000 satırı geçiyor, evet. Donanımı, faturalamayı ve ekranları arayüzlerin (interface)
  arkasında ayrı katmanlara koyardım ki fatura akışını elimde terminal olmadan da test edebileyim.
- **Servis çağrılarını eşzamansız yapardım.** Şu an sunucu cevap verene kadar ekran bekliyor.

Donanımla yazılımın buluştuğu yerde çalışmayı hâlâ seviyorum. Cihaz güvenliğine ve teste bugün nasıl baktığımı merak
ederseniz [MCPWatch](https://github.com/suleymangunel/MCPWatch) projeme göz atabilirsiniz.

## Türkiye'de ilkler

Bu projede gurur duyduğum iki şey var:

- Casio IT-9000'i Türkiye'de ticari olarak ilk ben, çalıştığım şirkette kullandırdım. O sırada cihaz Türkiye'de henüz
  satılmıyordu, hatta tam bitmiş hâliyle piyasaya da çıkmamıştı. Casio'nun Türkiye distribütöründen prototip istedim, iş
  öyle başladı. Sonrasında başka dağıtım şirketleri de bize ulaştı.
- TL simgesini (₺) terminale gömdüm, hem ekranda hem çıktıda kullanabildik. Bunu yapan ilk şirket biz olduk, sonra
  başkaları da aynı yoldan gitti. Simge faturada `AbakuTLSymSans` yazı tipindeki `0xA8` karakteriyle, günlük harcama ve
  fatura toplamının yanına basılıyor: [`AnaFRM.cs`](legacy/OFMC/AnaFRM.cs#L1165-L1166).

  ```csharp
  g.DrawString(((char)0xA8).ToString(), new Font("AbakuTLSymSans", 13 - 1, FontStyle.Regular), ...); // fatura toplamı
  ```

## Kodda ne nerede?

| Yol | İçinde ne var? |
|---|---|
| [`legacy/OFMC`](legacy/OFMC) | El terminali istemcisi |
| [`legacy/OFMC/AnaFRM.cs`](legacy/OFMC/AnaFRM.cs) | Ana ekran: faturalama, yazdırma, GPS, SMS, kamera |
| [`legacy/OFMC/LoginFRM.cs`](legacy/OFMC/LoginFRM.cs) | Cihaz ve kullanıcı girişi |
| [`legacy/OFMC/Program.cs`](legacy/OFMC/Program.cs) | Açılış, mobil modül, tuşlar ve klavye ışığı |
| [`legacy/OFMC/Web References`](legacy/OFMC/Web%20References) | Servis sözleşmeleri (WSDL) |
| [`legacy/OFMCSetup`](legacy/OFMCSetup) | Kurulum projesi |

Kodu inceleyin diye paylaştım, açık kaynak lisansı yok. Yayımlamadan önce neleri değiştirdiğimi ve başkalarının kodundan
yararlandığım iki dosyayı [`legacy/README.md`](legacy/README.md) dosyasında yazdım.

## Ben kimim?

Ben Süleyman Günel. 1990'lardan beri yazılım geliştiriyorum. Şubat 1994'te TÜBİTAK beni "Ayın Genç Programcısı" seçmişti.

[suleymangunel.com](https://suleymangunel.com) · [LinkedIn](https://www.linkedin.com/in/suleymangunel) ·
[GitHub](https://github.com/suleymangunel)
