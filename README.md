Türkçe | [English](README.en.md)

# Doğal Gaz Dağıtımında Çevrimiçi Faturalama

<p align="center">
  <img src="docs/casio-it-9000.jpg" alt="Üstünde termal yazıcı bulunan Casio IT-9000 el terminali" width="240"><br>
  <sub>Casio IT-9000, üstünde dahili termal yazıcısıyla. Ürün görseli: Casio.</sub>
</p>

**Vaka çalışması, 2012.** Bir doğal gaz dağıtım şirketi, saha faturalamasını çevrimdışından çevrimiçine taşıdı. Sayaç
okuma görevlisi sayacın barkodunu okutuyor, fatura merkezde hesaplanıp mobil ağ üzerinden geliyor ve abonenin kapısında
basılıyordu.

| | |
|---|---|
| **Ölçek** | Ayda on binlerce fatura |
| **Cihaz** | Casio IT-9000 endüstriyel el terminali: barkod okuyucu, dahili yazıcı, GPS, kamera, mobil veri |
| **İstemci** | C#, .NET Compact Framework 3.5, Windows Mobile, P/Invoke ile yerel (native) çağrılar |
| **Sunucu tarafı** | SOAP web servisleri, MS SQL Server ve Oracle 11g |
| **Rolüm** | Terminalleri satın aldım; istemci ve sunucu yazılımını tasarlayıp geliştirdim |

El terminalinde çalışan özgün istemci, hassas değerleri maskelenmiş olarak [`legacy/`](legacy/) klasöründe. Sunucu
tarafı bu depoda yer almıyor.

## Problem

Çevrimdışı faturalamada terminal ile fatura sistemi ancak eşitleme yapıldığında aynı bilgiye sahip olur. O ana kadar
basılan fatura eski veriye dayanabilir, merkez de sahada ne olduğunu göremez.

Çevrimiçine geçmek bunu çözer, ama zorluğu cihaza taşır. Cihaz mobil bağlantıya bağımlı hâle gelir, birçok donanımla
aynı anda konuşur, pille çalışır ve sayacın başında ayakta duran biri tarafından rahatça
kullanılabilmelidir.

## Nasıl çalışıyor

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

### Fatura kesme akışı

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

Terminal endeksi gönderir, gelen yanıtı basar. **Hesaplamanın tamamı sunucudadır.** Tarife ve vergi kuralları tek yerde
durur, fiyat değiştiğinde sahadaki cihazları güncellemek gerekmez.

## İstemcinin yaptıkları

- **Faturalama:** Fatura keser, son faturayı yeniden basar, önceki faturaları listeleyip suretini çıkarır. Son fatura
  aynı sayaca aitse yeniden kesmeden önce onay ister.
- **Abone sorgulama:** Sayaç veya abone numarasıyla çalışır, ödenmemiş faturaları da gösterir.
- **Saha bildirimleri:** Sunucudan gelen listeden seçilen bildirimi basar.
- **Konum takibi:** GPS konumunu baz istasyonu bilgisiyle birlikte gönderir. Takip açıldığında varsayılan aralık beş
  dakikadır.
- **SMS ile uzaktan komut:** Yetkili bir telefon takibi açıp kapatabilir, aralığını değiştirebilir, son faturayı yeniden
  bastırabilir veya terminali yeniden başlatabilir. Yetkili olsun olmasın gelen her mesaj kaydedilir.
- **Fotoğraf:** Sahada fotoğraf çeker ve yazılı açıklama ekler.
- **Erişim kontrolü:** Hem cihazın donanım kimlikleri hem de kullanıcının girişi doğrulanır. Girişler kaydedilir.

## Terminalin çevresindeki sistem

- **Saha takibi:** Terminallerin GPS konumu Google Haritalar üzerinde izleniyordu.
- **Görüntü sunucusu:** Terminal kamerasıyla çekilen fotoğraflar sunucuya aktarılıyordu.
- **Banka entegrasyonu:** Bankalarla entegrasyon ve eşzamanlı fatura aktarımı için web servisleri hazırladım.

## Tasarım kararları

| Karar | Gerekçe | Bedeli |
|---|---|---|
| İnce istemci, hesaplama sunucuda | Fiyat ve vergi için tek doğru kaynak | Bağlantı yoksa fatura kesilemez |
| Görevi ayarlanabilen tetik tuşları | Tek elle yalnızca okuma, sorgulama veya doğrudan faturalama | Yönetilecek daha çok durum |
| Komut kanalı olarak SMS | Veri bağlantısına ve web servisine bağlı değil | Güven, gönderen numaraya dayanır |
| GPS ile birlikte baz istasyonu bilgisi | GPS konum bulamadığında yaklaşık yer verir | Düşük hassasiyet |
| Mobil modülün uygulama tarafından açılıp kapatılması, kısılmış ekran ışığı | Sahada daha uzun pil ömrü | Açılışta ek bekleme |

## Bugün olsa neyi farklı yapardım

- **Önce çevrimdışı.** Her fatura için bağlantı şart koşmak yerine okumaları cihazda kuyruğa alır, mükerrer kaydı önleyen
  bir işlem anahtarıyla (idempotency key) eşitlerdim.
- **Gerçek iletişim güvenliği.** HTTPS ve cihaz başına kısa ömürlü belirteç (token) kullanırdım. 2012'deki istemci düz
  HTTP ve tek bir ortak servis hesabı kullanıyordu.
- **İmzalı uzaktan komutlar.** Gönderen numara taklit edilebilir, tek kontrol bu olmamalı.
- **Daha küçük parçalar.** Ana form 3.000 satırı aşıyor. Donanım, faturalama ve ekranlar arayüzlerin (interface)
  arkasında ayrı katmanlarda olmalı ki fatura akışı terminal olmadan test edilebilsin.
- **Eşzamansız çağrılar.** Servis yanıt verene kadar arayüz bekliyor.

Bugün de donanımla yazılımın buluştuğu yerde çalışıyorum. Cihaz güvenliği ve test konusundaki güncel yaklaşımım için
[MCPWatch](https://github.com/suleymangunel/MCPWatch) projesine bakabilirsiniz.

## Türkiye'de ilkler

- Casio IT-9000'i Türkiye'de ticari bir uygulamada kullanan ilk geliştirici oldum.
- TL simgesini (₺) terminalde ekranda ve çıktıda kullanılacak şekilde gömdüm. Bunu yapan ilk şirket olduk, başkaları da
  çözümü izledi. Faturada simge, `AbakuTLSymSans` yazı tipindeki `0xA8` karakteriyle günlük harcama ve fatura toplamı
  için basılıyor: [`AnaFRM.cs`](legacy/OFMC/AnaFRM.cs#L1165-L1166).

  ```csharp
  g.DrawString(((char)0xA8).ToString(), new Font("AbakuTLSymSans", 13 - 1, FontStyle.Regular), ...); // fatura toplamı
  ```

## Depo yapısı

| Yol | İçerik |
|---|---|
| [`legacy/OFMC`](legacy/OFMC) | El terminali istemcisi |
| [`legacy/OFMC/AnaFRM.cs`](legacy/OFMC/AnaFRM.cs) | Ana ekran: faturalama, yazdırma, GPS, SMS, kamera |
| [`legacy/OFMC/LoginFRM.cs`](legacy/OFMC/LoginFRM.cs) | Cihaz ve kullanıcı girişi |
| [`legacy/OFMC/Program.cs`](legacy/OFMC/Program.cs) | Açılış, mobil modül, tuşlar ve klavye ışığı |
| [`legacy/OFMC/Web References`](legacy/OFMC/Web%20References) | Servis sözleşmeleri (WSDL) |
| [`legacy/OFMCSetup`](legacy/OFMCSetup) | Kurulum projesi |

Kod yalnızca inceleme amacıyla yayımlanmıştır, açık kaynak lisansı yoktur. Yayımlamadan önce nelerin değiştirildiği
[`legacy/README.md`](legacy/README.md) dosyasında.

## Yazar

**Süleyman Günel**, 1990'lardan beri yazılım geliştiriyor. Şubat 1994'te TÜBİTAK'ın "Ayın Genç Programcısı"
seçildi.
[suleymangunel.com](https://suleymangunel.com) · [LinkedIn](https://www.linkedin.com/in/suleymangunel) ·
[GitHub](https://github.com/suleymangunel)
