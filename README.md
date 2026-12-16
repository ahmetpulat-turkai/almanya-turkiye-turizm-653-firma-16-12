# Almanya → Türkiye: tur operatörü, acente, platform ve yat/gulet charter firmaları (16.12.2026)

Amaç: Almanya'dan Türkiye'ye tatil için turist yönlendiren ve/veya Türkiye'de yat/gulet/tekne kiralamayı Almanya pazarına pazarlayan firmaları listelemek (RentSailing için pazar araştırması).

**653 benzersiz firma** (808 ham satır, alan adına göre tekilleştirildi):

| Durum | Sayı | Anlamı |
|---|---|---|
| EVET (ana liste) | 185 | Resmî Impressum + bağımsız ikinci kaynak sayfası okundu |
| ADAY | 401 | Bir şart eksik (ikinci kaynak yok/okunamadı, Türkiye ilgisi belgesiz vb.), `eksik_nedeni` sütununda |
| HAYIR (elenen) | 67 | Ticari karşı taraf değil: dernek, medya, forum, iflas, aracı |

## Dosyalar
- `data/firmalar-almanya.csv` ve `.tsv`: aynı tablo, 653 satır. `sha256.txt` CSV'nin özeti.
- `RAPOR.md`: kategorili okunabilir rapor (ana liste tabloları, adaylar, elenenler).
- `YONTEM-VE-SINIRLAR.md`: yöntem, doğrulama etiketleri, bilinen eksikler.


## 13 kategoriye göre ayrım (güncelleme 16.12.2026)
653 firmanın her biri TEK bölümde; Türkiye merkezli firmalar (126) ayrı bölümde, ana iş kolu sütunda yazılı.
- `data/firmalar-13-kategori.csv` / `.tsv`: bölüm, firma, merkez, ana liste durumu, ikincil kategoriler, karar yöntemi.
- `KATEGORILER-13.md`: bölüm bölüm okunabilir tablo ve karar kuralları.

Kararlar 13 ayrı ajanın ad/tür sütununa dayalı sınıflandırmasıyla verildi; firma siteleri tek tek açılarak doğrulanmadı. 27 çakışma öncelik kuralıyla çözüldü, 101 firma yalnız "KISMEN", 32 firma eski kategoriden tahmini atandı, 4 firma sınıflandırılamadı (`karar_yontemi` sütunu).

| Bölüm | Firma |
|---|---|
| Online seyahat platformları (OTA) | 108 |
| Tur operatörleri | 148 |
| Seyahat acenteleri | 47 |
| Yat kiralama ve charter firmaları | 70 |
| Yat kiralama pazaryerleri | 49 |
| Denizcilik kulüpleri ve yelken okulları | 11 |
| Firmalar arası iş platformları (B2B) | 32 |
| Dernekler ve meslek birlikleri | 12 |
| Medya ve yayın kuruluşları | 28 |
| Turizm ve yatçılık fuarları | 7 |
| Sosyal medya ve reklam platformları | 5 |
| Alternatif pazarlama kanalları | 6 |
| Türkiye merkezli firmalar | 126 |
| Sınıflandırılamadı | 4 |

Sosyal medya, reklam ve alternatif pazarlama KANALLARI için ayrı araştırma ayrı depodadır: https://github.com/ahmetpulat-turkai/almanya-turkiye-sosyal-medya-alternatif-pazarlama-16-12

## Eski kategoriler (ilk ayrım)
| Kategori | EVET | ADAY | HAYIR |
|---|---|---|---|
| 1 Çevrimiçi platformlar, OTA, meta, ilan portalları | 25 | 89 | 2 |
| 2a Tur operatörleri ve seyahat organizatörleri | 69 | 70 | 8 |
| 2b Seyahat acenteleri (yerel ve Türk kökenli) | 23 | 24 | 2 |
| 3 Yat/tekne charter pazaryerleri, brokerlar, acenteler | 19 | 77 | 8 |
| 4 Yat/gulet charter organizatörleri (törn, flottille, gulet) | 7 | 28 | 4 |
| 5 Denizcilik kulüpleri, yelken okulları | 4 | 1 | 2 |
| 6 Dernek, medya, fuar, forum | 0 | 23 | 32 |
| 7 B2B, acente ağları, franchise, DMC | 21 | 12 | 7 |
| 8 Türkiye merkezli firmalar (Almanca satış) | 17 | 77 | 2 |

## Sütunlar
`no, kategori, ad, tur, web, merkez_ulke, tuzel_kisi, merkez_adres, turkiye_ilgisi, yat_ilgisi, iletisim_kanali, resmi_kaynak_url, ikinci_kaynak_url, ikinci_kaynak_turu, ana_liste, dogrulama, yeniden_kontrol, bulundugu_kumeler, eksik_nedeni, not`

`dogrulama`: doğrulandı / kısmen / doğrulanamadı / DÜZELTME (bağımsız yeniden kontrolde ilk kayıt düzeltildi). `yeniden_kontrol`: V1/V2/V3 = ayrı ajanla yeniden kontrolden geçti.

## Gizlilik notu
E-posta adresleri ve telefon numaraları bu herkese açık depoya KONMADI (kurumsal Impressum adresleri yerel dosyada duruyor). Hiçbir firmaya e-posta gönderilmedi.

## Önemli uyarılar
- Yeniden kontrolden geçen 51 kayıtta 10'u (yaklaşık %19) düzeltme gerektirdi; geçmeyen kayıtlarda da benzer hata olabilir.
- Hiçbir araştırma kümesinde "art arda 3 sorguda yeni firma çıkmıyor" ölçütü tam sağlanmadı; liste tam kapsam değildir. Çoğu arama yalnız Almanca yapıldı.
- Cloudflare / CAPTCHA / 403 / hız sınırı olan siteler okunmadı, aşılmadı (Click&Boat, Nautal, Happy Charter, Pitter, Dream Yacht, Tripadvisor, Expedia, Holidu, Boataround ve benzerleri). Bu firmalar "yok" değil "okunamadı"dır.
- Bu liste yalnız araştırma verisidir; e-posta pazarlaması için hukuki uygunluk (UWG §7) ayrıca değerlendirilmelidir.
