# sosyalmedialicense

[PrinceX Suite](https://github.com/exababy/sosyalmedia) (sosyal medya içerik otomasyon paneli) için **cihaz kayıt listesi**.
Depoda kod yoktur; tek işlevsel dosya `license` dosyasıdır.

## Ne işe yarar?

PrinceX Suite, geçerli bir lisans anahtarına ek olarak cihazın bu listede kayıtlı olmasını ister. Uygulama
`license` dosyasını bu deponun varsayılan dalından (`raw.githubusercontent.com/exababy/sosyalmedialicense/HEAD/license`)
kimlik doğrulamasız indirir ve cihazın **kayıt kodunu** listede arar. Bu yüzden:

- dosyanın adı (`license`) ve depodaki konumu değişmemelidir,
- depo herkese açık kalmalıdır,
- dosya bulunamazsa liste boş sayılır ve hiçbir cihaz kayıtlı kabul edilmez.

## Dosya biçimi

Her satır bir cihazdır; `#` işaretinden sonrası açıklamadır, boş satırlar yok sayılır.

| Satır | Açıklama |
|---|---|
| `<kayıt kodu>` | Önerilen. HWID ile lisans anahtarından üretilen 64 haneli (SHA-256, onaltılık) kod |
| `<HWID> <lisans anahtarı>` | Düz yazım. Anahtarın içinde müşteri adı ve e-postası bulunduğu ve depo herkese açık olduğu için önerilmez |

## Cihaz ekleme ve iptal

1. Müşteri uygulamada lisans anahtarını girer. Cihaz kayıtlı değilse ekranda HWID ve kayıt kodu görünür
   (Ayarlar → Lisans bölümünde de vardır); "Kopyala" ile alınır.
2. Kayıt kodunu `license` dosyasına yeni bir satır olarak ekleyin; `#` sonrasına kimin cihazı olduğunu not edebilirsiniz.
3. Müşteri "Tekrar denetle"ye basar. GitHub dosyayı birkaç dakika önbellekte tutabilir.

Kayıt kodu, `sosyalmedia` deposundaki lisans aracıyla da üretilebilir:

```bash
dotnet run --project tools/SocialPanel.LicenseTool -- register --hwid XXXX-XXXX-XXXX-XXXX --key "SMP1-…"
```

Bir satırı silmek o cihazın lisansını iptal eder. Uygulama listeyi açılışta ve 6 saatte bir yeniler; listeye
ulaşamazsa son başarılı doğrulama 7 gün geçerli kalır. İptal, açık uygulamalarda en geç 6 saat, internete bağlı
olmayan cihazlarda en geç 7 gün içinde etkili olur.

Lisans anahtarı üretimi ve doğrulamanın ayrıntıları için `sosyalmedia` deposunun README dosyasındaki "Lisans" bölümüne bakın.
