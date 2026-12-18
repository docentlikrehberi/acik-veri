# Doçentlik Rehberi — açık veri

Türkiye'de doçentlik başvurusu ve üniversite atama kriterleri için makinece okunabilir veri. Kaynak site: https://docentlikrehberi.com/ · katalog: https://docentlikrehberi.com/veri

Dosyalar sitedeki uçların anlık kopyasıdır; her veri seti resmî kaynağa (ÜAK, YÖK) bağlanır. Bağlayıcı olan resmî metindir.

| Dosya | Veri seti | Canlı adres |
|---|---|---|
| `data/facts.json` | Doçentlik olguları (facts.json) | https://docentlikrehberi.com/facts.json |
| `data/tablo10.json` | ÜAK Tablo 10 puan tablosu (tablo10.json) | https://docentlikrehberi.com/tablo10.json |
| `data/universite-atama-kriterleri.json` | Üniversite atama kriterleri dizini | https://docentlikrehberi.com/universite-atama-kriterleri.json |
| `data/universite-atama-kriterleri.csv` | Üniversite atama kriterleri dizini | https://docentlikrehberi.com/universite-atama-kriterleri.csv |

## Doçentlik olguları (facts.json)

Doçentlik başvurusunun sayısal kurallarını (asgari puanlar, üst sınırlar, dönem tarihleri, ücret) tek cümlelik olgular olarak verir; her olgu resmî kaynağa ve sitedeki sayfaya bağlanır.

- Biçim: JSON
- Güncelleme: Puan tablosu yapılandırması ve dönem kayıtlarından istek anında üretilir; tablo ya da dönem değiştiğinde çıktı da değişir.
- Alanlar:
  - `id`: Olgunun kararlı anahtarı.
  - `cumle`: Olgunun tek cümlelik ifadesi.
  - `deger`: Sayı ya da tarih.
  - `birim`: puan, adet, oran, tarih veya TL.
  - `donem`: Olgunun ait olduğu dönem.
  - `kaynak`: Resmî kaynağın adresi.
  - `sayfa`: İlgili site sayfasının yolu.

## ÜAK Tablo 10 puan tablosu (tablo10.json)

ÜAK Tablo 10 (Sağlık Bilimleri) maddeleri ve bentleri: asgari puanlar, üst sınırlar ve bent başına puanlar, dönem ve kaynak bilgisiyle.

- Biçim: JSON
- Güncelleme: Sitedeki puan tablosu yapılandırmasından istek anında üretilir; tablo yeni dönemle güncellendiğinde değişir.
- Alanlar:
  - `maddeler[].madde / baslik`: Madde numarası ve başlığı.
  - `maddeler[].asgariPuan / ustSinir`: Maddenin asgari puanı ve toplam üst sınırı (yoksa null).
  - `bentler[].bent / puan`: Bentin anahtarı ve bent başına puan (okunamadıysa null).
  - `alanlar`: Alan sözlüğü (maddeler, bentler).
  - `kaynak`: Resmî tablonun adresi.

## Üniversite atama kriterleri dizini

YÖK listesindeki 181 üniversite için tür, resmî belge adresi, sitede özet olup olmadığı, belge tarihleri ve doçent ile dr. öğretim üyesi yabancı dil hücresi. Dil hücresi yalnız tek ve koşulsuz eşikte sayı taşır; diğerlerinde "Koşullu — sayfaya bakın" yazar.

- Biçim: JSON ve CSV (UTF-8, BOM’lu)
- Güncelleme: Sitedeki üniversite sayfalarından ve YÖK listesinin okunmuş sürümünden üretilir; yeni üniversite eklenince ya da liste güncellenince değişir. Çıktıda listenin okunma tarihi yazar.
- Alanlar:
  - `universite`: Üniversite adı (sitede özeti varsa sayfadaki ad; yoksa YÖK listesindeki ad).
  - `tur`: YÖK listesindeki tür: devlet ya da vakıf.
  - `yokBelgeUrl`: YÖK atanma ölçütleri listesindeki resmî belgenin adresi.
  - `sitedeOzet`: Sitede bu üniversitenin atama kriterleri özeti var mı.
  - `sitedeSayfa`: Özet sayfasının mutlak adresi; özet yoksa boş.
  - `belgeTarihleri`: Belge notunda geçen tarihler (GG.AA.YYYY); kabul ve yürürlük ayrımı yapılmaz.
  - `docentDil, drOgrDil`: Dil hücresi (dizin sayfasındaki kuralla aynı).

## Lisans ve atıf

Veriler [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) lisansıyla yayımlanır: kaynak gösterilerek serbestçe kullanılabilir, değiştirilebilir ve dağıtılabilir.

Önerilen atıf: Doçentlik Rehberi, "<veri seti adı>", https://docentlikrehberi.com/veri (erişim tarihi).

## Hata bildirimi

Bir değer resmî kaynakla uyuşmuyorsa bu depoda issue açın ya da https://docentlikrehberi.com/destek formunu kullanın.
