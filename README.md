# Taşlı Tekel – Web Sitesi

**Canlı site:** https://cnock.github.io/tasli-tekel/ · Kültür Mahallesi Tekel, Kepez / Antalya · WhatsApp: 0554 026 05 42

Kepez Kültür Mahallesi (Antalya) için tek sayfalık, WhatsApp üzerinden sipariş alan web sitesi.
Kurulum ya da derleme gerektirmez; GitHub Pages ile doğrudan yayınlanır.

## Yayına alma (GitHub Pages)
1. Depoda **Settings → Pages** bölümüne girin.
2. **Source:** "Deploy from a branch", **Branch:** `main`, klasör `/ (root)` seçip kaydedin.
3. Birkaç dakika sonra site şu adreste açılır: `https://cnock.github.io/tasli-tekel/`

> Depo adı ya da kullanıcı adı farklıysa `index.html`, `robots.txt`, `sitemap.xml` ve `404.html`
> içindeki `https://cnock.github.io/tasli-tekel/` adresini yeni adresle değiştirin.

## Google'da üst sıralara çıkmak için yapılması gerekenler
Sitedeki teknik SEO hazır. Sıralamayı asıl belirleyen adımlar ise işletme sahibinin yapması gerekenler:

1. **Google İşletme Profili** (en önemlisi): "Kültür Mahallesi tekel" gibi yerel aramalarda en üstte
   harita sonuçları çıkar. Profili sahiplenin (business.google.com), **web sitesi** alanına bu sitenin
   adresini, telefonu `0554 026 05 42` olarak girin. Kategoriyi doğru seçin, çalışma saatlerini ve
   fotoğrafları ekleyin, müşterilerden yorum isteyin ve yorumlara cevap verin.
2. **Google Search Console** (search.google.com/search-console): "URL ön eki" ile site adresini
   ekleyin. Doğrulama için verilen `<meta name="google-site-verification" ...>` etiketini
   `index.html` içinde `<head>` bölümüne yapıştırın. Ardından `sitemap.xml` dosyasını gönderin ve
   ana sayfa için "Dizine eklenmeyi iste" deyin.
3. **Kendi alan adı** (önerilir): Örneğin `taslitekel.com`. Alan adını aldıktan sonra Settings → Pages →
   Custom domain bölümüne yazın, DNS ayarlarını GitHub'ın gösterdiği şekilde yapın ve yukarıdaki
   adresleri yeni alan adıyla değiştirin.
4. **Ad, adres, telefon her yerde aynı olsun**: Google, Yandex Haritalar, Apple Haritalar, Instagram
   ve diğer rehberlerde işletme adı, adres ve telefon bu sitedekiyle birebir aynı yazılmalı.
5. **Bağlantılar**: Instagram/Facebook profiline ve WhatsApp Business profiline site linkini ekleyin.

## Ayarlar
`index.html` dosyasının sonundaki `<script>` bölümünde:
- `CONFIG.minOrder`: minimum sipariş tutarı (TL). `minOrderOnlyDelivery: true` yapılırsa sadece adrese teslimde sorulur.
- `CONFIG.payments`: kabul edilen ödeme şekilleri.
- `CONFIG.districts`: adrese teslim yapılan ilçeler (şu an yalnızca Kepez). Başka ilçe eklenecekse mahalle listesi de `MAHALLE` içine eklenmelidir.
- `CATALOG`: sipariş listesindeki ürünler.
  "Ürünlerimiz" bölümü ziyaretçide bu listeden otomatik oluşur; `index.html` içindeki yazılı kopyası
  (`<div id="prods">`) arama motorları içindir, `CATALOG` değişince o da güncellenmelidir.

Sayfadaki "Sık Sorulan Sorular" bölümü ve `<head>` içindeki JSON-LD de minimum tutar ve ödeme
şekillerini yazar; ayarları değiştirirseniz bu metinleri de güncelleyin.

Mahalle listesi [turkey-neighbourhoods](https://github.com/muratgozel/turkey-neighbourhoods)
(MIT lisansı, PTT verisi) paketinden alınmıştır.

## Yasal not
4733 sayılı Kanun m.8 (alkollü içki ve tütünün internet, telefon vb. yollarla tüketiciye satışı),
4207 sayılı Kanun (tütün ürünlerinin internet/telefonla satışı ve reklamı) ve 4250 sayılı Kanun m.6
(alkollü içkilerin reklamı ve tanıtımı; 7584 sayılı Kanun ile 20.06.2026'da güncellendi) nedeniyle
sitede alkollü içki ve tütün ürünlerine yer verilmemiştir. Bu ürünleri siteye veya sipariş listesine
eklemeyin. Kesin değerlendirme için bir hukukçuya danışın.
