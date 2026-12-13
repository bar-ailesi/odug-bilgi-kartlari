# Odug Bilgi Kartları

Çocuklar için Türkçe bilim soru-cevap kartları ve evde yapılabilecek güvenli deneyler. Bu veriler [Odug](https://bar-ailesi.github.io/odug/) uygulamasının içinden çıkarıldı. Odug, Bar ailesinden çocuklara yönelik, internetsiz, reklamsız ve veri toplamayan açık kaynak bir bilim uygulamasıdır.

Türkçede çocuklara uygun dille yazılmış, kaynağı belli, açık lisanslı bilim soru-cevap verisi çok az. Bu set, eğitim uygulaması, sohbet botu ya da sesli okuma metni hazırlayanlar için bir başlangıç olsun diye paylaşıldı.

**117 soru-cevap kartı · 24 deney · 4 bilim alanı**

| Alan | Kart | Deney |
|---|---|---|
| Biyoloji Laboratuvarı | 29 | 6 |
| Fizik Atölyesi | 32 | 6 |
| Kimya Mutfağı | 27 | 6 |
| Gökyüzü Gözlemevi | 29 | 6 |

## Dosyalar

| Dosya | İçerik |
|---|---|
| `kartlar.jsonl` | Her satır bir kart: soru, cevap, anahtar kelimeler, tür, ilgili deney |
| `kartlar.csv` | Aynı kartlar, tablo biçiminde (anahtar kelimeler `; ` ile ayrılmış) |
| `deneyler.jsonl` | Her satır bir deney: soru, tahmin seçenekleri, doğru tahmin, "neden böyle oldu" açıklaması, evde deneme malzemeleri, adımları ve güvenlik notu |

### Kart alanları

| Alan | Açıklama |
|---|---|
| `kimlik` | `paket_sıra`, ör. `biyoloji_09` |
| `paket` / `paket_adi` | Bilim alanı |
| `tur` | `bilgi` (105), `guvenlik` (8: evde deney, elektrik, kimyasallar, Güneş'e bakmak), `tanitim` (4: Odug'un kendini tanıtması) |
| `soru` | Çocuğun sorabileceği biçimde soru |
| `cevap` | 2–4 cümlelik, çocuğa uygun cevap |
| `anahtar_kelimeler` | Odug'un soruyu bu karta bağlarken kullandığı sözcükler ve kalıplar |
| `ilgili_deney` | Kartın bağlı olduğu deneyin adı (varsa) |

Örnek kart:

```json
{
 "kimlik": "biyoloji_09",
 "paket": "biyoloji",
 "paket_adi": "Biyoloji Laboratuvarı",
 "tur": "bilgi",
 "soru": "Patates tuzlu suda neden küçülür?",
 "cevap": "Osmoz, suyun bir zardan geçerek az tuzlu taraftan çok tuzlu tarafa akmasıdır. Çok tuzlu suya konan patates su kaybeder, küçülür ve yumuşar. Saf suda ise su alır ve sertleşir.",
 "anahtar_kelimeler": [
  "osmoz",
  "patates",
  "tuzlu",
  "tuz",
  "turşu",
  "büzül"
 ],
 "ilgili_deney": "Patates ve tuzlu su"
}
```

Örnek deney:

```json
{
 "kimlik": "kimya_lahana",
 "paket": "kimya",
 "paket_adi": "Kimya Mutfağı",
 "ad": "Lahana suyu ile asit-baz",
 "soru": "Mor lahana suyuna limon suyu damlatırsak rengi ne olur?",
 "tahminler": [
  "Pembe-kırmızı olur",
  "Yeşil olur",
  "Değişmez"
 ],
 "dogru_tahmin": "Pembe-kırmızı olur",
 "neden": "Mor lahananın içinde renk değiştiren bir boya vardır. Bu boya asitlerde pembe-kırmızı, nötr sularda mor, bazlarda ise mavi-yeşil olur. Limon ve sirke asittir, bu yüzden lahana suyu pembeleşir. Karbonat ve sabun bazdır, lahana suyunu yeşile çevirir. Rengi değişerek asit mi baz mı olduğunu gösteren maddelere belirteç denir.",
 "olculen": "Lahana suyunun rengi",
 "degistirilebilen": [
  {
   "ad": "Damlatılan",
   "secenekler": [
    "Limon suyu",
    "Sirke",
    "Saf su",
    "Karbonatlı su",
    "Sabunlu su"
   ]
  }
 ],
 "evde_malzeme": [
  "Yarım mor lahana",
  "Sıcak su (bir büyük döksün)",
  "Süzgeç, şeffaf bardaklar",
  "Limon suyu, sirke, karbonat, sabunlu su"
 ],
 "evde_adimlar": [
  "Bir büyüğün lahanayı doğrayıp sıcak suda bekletmesini ve süzmesini iste.",
  "Mor suyu birkaç bardağa paylaştır.",
  "Her bardağa farklı bir sıvı ekle.",
  "Renkleri karşılaştır ve not al."
 ],
 "evde_guvenlik": "Yalnız bu listedeki mutfak malzemelerini kullan. Çamaşır suyu, kireç çözücü gibi temizlik ürünlerini asla kullanma ve karıştırma. Sıcak suyu bir büyük döksün."
}
```

## Nasıl hazırlandı?

- Cevaplar Odug için yazıldı ve uygulamada kullanılıyor. Bilgiler 7–12 yaş için sadeleştirildi; sayılar ve olgular (ör. sesin hızı, Ay'ın turu, gezegen sırası) genel kabul gören değerlerdir.
- Sorular bu veri seti için kartlara eklendi. Her sorunun Odug'un kendi eşleştiricisinde doğru karta gittiği denendi: **117/117**.
- Güvenlik kartları bilerek öne alınır. Örneğin "temizlik ürünlerini karıştırırsam ne olur?" sorusu her zaman uyarı kartına gider.
- Deneylerin "evde dene" bölümleri yalnız mutfakta bulunan güvenli malzemeleri kullanır ve her biri bir büyükle birlikte yapılmak üzere yazıldı.

## Sınırlar

- Bu bir ders kitabı değildir; her konuyu kapsamaz. Kartlar Odug'un dört laboratuvarındaki deneylerin çevresinde toplanır.
- Çocuklara yönelik bir ürün içinde kullanacaksanız metinleri kendi yaş grubunuza göre bir eğitimciyle gözden geçirin.
- Tanıtım kartları Odug'a özgüdür; başka bir uygulamada kullanırken çıkarın ya da değiştirin.

## Kullanım fikirleri

- Çocuklara yönelik soru-cevap ya da quiz uygulamaları
- Türkçe sohbet botlarının çocuk diline uygunluğunu sınamak için örnek cevaplar
- Sesli okuma (TTS) için kısa, temiz Türkçe metinler. Odug'da bu kartların hepsi seslendirilmiştir; sesler [Odug deposundaki](https://github.com/bar-ailesi/odug) `ses/` klasöründe, aynı lisansla.

## Lisans

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.tr): Kaynak göstererek ("Bar Ailesi — Odug Bilgi Kartları"), ticari olmayan amaçlarla, aynı lisansla paylaşmak koşuluyla kullanabilir, değiştirebilir ve dağıtabilirsiniz. Odug uygulamasındaki metinlerle aynı lisanstır.

## Katkı

Yanlış ya da eksik bir bilgi gördüyseniz bir Issue açın. Yeni kart önerileri de memnuniyetle karşılanır: soru, 2–4 cümlelik cevap ve bilginin kaynağıyla birlikte.

Hazırlayan: **Bar Ailesi** · Bar Evreni · insanlara yardım için geliştirilen Türkçe yapay zekâ · [@bar.evreni](https://www.instagram.com/bar.evreni/)

Diğer araçlar: [Odug](https://bar-ailesi.github.io/odug/) · [Türkçe Okunuş Sözlüğü](https://github.com/bar-ailesi/turkce-okunus-sozlugu) · [Türkçe Seslendirme Denetçisi](https://github.com/bar-ailesi/turkce-seslendirme-denetcisi)

Bar Ailesi'nin bütün araçları: **[bar-ailesi.github.io](https://bar-ailesi.github.io/)**
