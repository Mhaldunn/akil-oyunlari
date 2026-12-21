# Akıl Oyunları

Hafıza ve refleks oyunları. Hepsi derleme gerektirmeyen statik HTML/CSS/JS. Giriş sayfası: `index.html`.

| # | Oyun | Klasör |
|---|------|--------|
| 1 | Sayı Hafızası | `sayi-hafiza/` |
| 2 | Klavye Hafızası | `klavye-hafiza/` |
| 3 | Renk Hafızası | `renk-hafiza/` |
| 4 | Kelime Avı | `kelime-avi/` |
| 5 | Telefon Hafızası | `telefon-hafiza/` |
| 6 | Renk mi Kelime mi? (Stroop) | `renk-kelime/` |
| 7 | Refleks Testi | `refleks/` |

## Site özellikleri
- **Oyuncu adı** ile giriş (e-posta yok). Her oyunun kendi skor tablosu var; her oyuncunun en iyi skoru gösterilir.
- **Günün meydan okuması:** her gün bir oyun seçilir, `?gunluk=1` ile açılınca herkes aynı turları oynar; ayrı bir günlük tablo tutulur.
- **Rozetler** ve **gelişim grafiği** (son 20 oyun).
- **Açık/koyu tema** ve **Türkçe/English** seçimi (ana sayfada).
- Zorluk yavaş artar: ilk seviyeler kolay ve süre bol, sonra adım adım zorlaşır.

## Dosyalar
- `ortak.css`: ortak görünüm ve temalar.
- `ortak.js`: oyuncu adı, skorlar, rozetler, günlük meydan okuma, dil, oyun ekranı yardımcıları.
- `ayarlar.js`: çevrimiçi skor tablosu ayarları (boşsa skorlar sadece o tarayıcıda tutulur).
- `supabase-kurulum.sql`: çevrimiçi skor tablosunun veritabanı kurulumu.

## Çevrimiçi skor tablosu (herkes aynı sıralamada)
1. https://supabase.com adresinde ücretsiz hesap açın ve yeni bir proje oluşturun.
2. Projede **SQL Editor**'ı açın, `supabase-kurulum.sql` içeriğini yapıştırıp **Run** deyin.
3. **Project Settings > API** sayfasından **Project URL** ve **anon public** anahtarını kopyalayın.
4. `ayarlar.js` içinde `supabaseUrl` ve `supabaseKey` alanlarına yapıştırıp kaydedin.

`anon` anahtarı herkese açık olacak şekilde tasarlanmıştır; tabloya sadece yeni skor eklenebilir ve okunabilir, değiştirme/silme kapalıdır. Kötü niyetli biri sahte skor gönderebilir; gerekirse Supabase panelinden satır silinebilir.

## Yayınlama (Vercel)
1. https://vercel.com adresinde **Add New > Project** deyin ve bu depoyu **Import** edin.
2. Framework olarak **Other** seçili kalsın, derleme ayarlarına dokunmayın, **Deploy** deyin.
3. Depoya her yeni değişiklik geldiğinde site kendiliğinden güncellenir.
4. Alan adı için Vercel projesinde **Settings > Domains** bölümünü kullanın.

## Arama motorları (SEO)
- Her sayfada Türkçe başlık ve açıklama var; İngilizce karşılıkları `data-en` içinde, dil İngilizce olunca `ortak.js` bunları değiştirir.
- Türkçe sayfa düz adreste, İngilizcesi `?lang=en` adresinde. Arama motoru botları `?lang=` yoksa her zaman Türkçe görür.
- `sitemap.xml` ve `robots.txt` kökte. Yeni oyun eklenince `sitemap.xml`'e de iki satır (TR ve `?lang=en`) eklenmeli.
- Paylaşım görseli: `og.png` (1200x630).
- Site adresi `https://www.reflexgamesplay.com` olarak yazıldı; alan adı değişirse sayfa başlıklarındaki adresler ve `sitemap.xml` güncellenmeli.
