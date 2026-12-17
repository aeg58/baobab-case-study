<div align="center">

# BAOBAB — Yayıncılık Platformu

**Çizgi roman ve resimli kitap yayınevi Baobab Yayınları için katalog sitesi ve içerik yönetim paneli**

![Durum](https://img.shields.io/badge/durum-Ekim%202026'dan%20beri%20canl%C4%B1da-2e7d32)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma)
![SQLite](https://img.shields.io/badge/SQLite-003b57?logo=sqlite&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js-5-7c3aed)
![Docker](https://img.shields.io/badge/Docker-GHCR-2496ed?logo=docker&logoColor=white)

Black Wool Project · **Developer** · Canlı site: **[baobabyayinlari.com](https://baobabyayinlari.com)** · [English](README.md)

<img src="docs/screenshots/02-book-page.jpg" alt="Canlı sitede bir kitap sayfası" width="900">

</div>

> **Bu depo hakkında.** BAOBAB, Black Wool'da geliştirilen ticari bir ürün; kaynak kodu gizli. Bu bir
> vaka çalışmasıdır. Herkese açık ekran görüntüleri 28 Ekim 2026'da canlı siteden çekildi. Kitap
> kapakları ve iç sayfalar Baobab Yayınları'na aittir ve yalnız yayınevinin kendi sitesinde
> göründükleri hâliyle yer alır.

---

## Özet

| | |
|---|---|
| **Müşteri** | Baobab Yayınları — çizgi roman, grafik roman ve resimli kitaplar |
| **Canlıda** | Ekim 2026'dan beri, yayınevinin kendi alan adında; içeriği yayınevi kendisi giriyor ve güncelliyor |
| **Herkese açık site** | Kitap kataloğu, tarayıcıda sayfa önizlemeli kitap sayfaları, yazarlar ve çizerler, etkinlikler, yazılar, satış noktaları, bülten |
| **Yönetim paneli** | Kitaplar, yazarlar, koleksiyonlar, ana sayfa vitrini, etkinlikler, yazılar, medya kütüphanesi, sayfa başına SEO, sürüm geçmişli yasal metinler, aboneler |
| **Kod tabanı** | 39 ilişkisel model · 60 ekran · ~67.900 satır TypeScript (src ve scripts, 16 Aralık 2026) · 1.921 commit |
| **Arama görünürlüğü** | Sayfa başına metadata, site haritası, robots, yapılandırılmış veri (JSON-LD), `llms.txt` |
| **Satış** | Sipariş, ödeme, iade, kargo ve iade talebi modellendi; ödeme akışı önizlemede, müşteriye henüz açık değil |

<sub>Kod tabanı sayıları 16 Aralık 2026'da ana daldan ölçüldü.</sub>

---

## Sorun

Yayınevinin kataloğu her sezon büyüyor: yeni kitaplar ve ciltler, aynı zamanda çizer olan yazarlar,
çevirmenler, etkinlikler, okuma listeleri. Bu projeden önce sitedeki her değişiklik teknik birini
gerektiriyordu. Yayınevi, kitaplarından biri gibi okunan bir site istedi — görsel, sakin, kapaklara
ve sayfalara odaklı — ve kendi çalışanlarının yeni bir kitap yayımlayabildiği, ana sayfa vitrinini
değiştirebildiği ya da bir yasal metni güncelleyebildiği bir panel: **koda dokunmadan** ve zaten
paylaşılmış ya da arama motorlarına girmiş bağlantıları bozmadan.

## Ne yaptık

| Alan | Ne yapar |
|---|---|
| **Katalog** | Kategoriler, etiketler, koleksiyonlar (ör. çok satanlar), ilgili kitaplar, ebat ve sayfa sayısıyla kitaplar |
| **Kitap sayfası** | Kendi oranında kapak, rolleriyle katkı verenler (yazar, çizer, çevirmen), tanıtım ve küçük resimli, tam ekran açılabilen **sayfa çevirmeli önizleme** |
| **Yazarlar ve çizerler** | Çalıştıkları her kitaba bağlı profiller |
| **İçerik** | Kitaplara bağlı yazılar ve etkinlikler; görselleri sitenin kendi kütüphanesinden gelen zengin metin editörü |
| **Ana sayfa vitrini** | Panelden sıralanan kahraman slaytları ve ana sayfa bölümleri |
| **SEO** | Sayfa başına başlık ve açıklama, site haritası, robots, JSON-LD (`Book`, `Person`, `Event`, `Article`, `Organization`, `BreadcrumbList`…), yapay zekâ tarayıcıları için `llms.txt` |
| **Yasal metinler** | Gizlilik, kullanım koşulları ve KVKK metinleri panelden düzenlenir, her değişiklik bir sürüm olarak saklanır |
| **Bülten** | Abonelik ve tek tıkla abonelikten çıkış; aboneleri CSV/Excel olarak dışa aktarma |
| **Satış (önizleme)** | Fiyat, indirim ve stok hareketleri; sipariş, ödeme, iade, kargo ve iade talebi modelleri; paketleme fişi çıktısı — müşteriye henüz açık değil |

---

## Ekranlar

<table>
<tr>
<td width="50%"><img src="docs/screenshots/01-catalogue.jpg" alt="Katalog"><br><sub><b>Katalog.</b> Resimli giriş alanı ve altındaki kitap listesi panelden yönetiliyor.</sub></td>
<td width="50%"><img src="docs/screenshots/03-book-preview-flipbook.jpg" alt="Sayfa önizlemesi"><br><sub><b>Sayfa çevirmeli önizleme.</b> Okur örnek sayfaları tarayıcıda, küçük resimlerle ve tam ekranda geziyor.</sub></td>
</tr>
</table>

### Yönetim paneli

Yayınevi çalışanları işe göre kurulmuş bir panelde çalışıyor: pano genellikle yapılmak istenen
işlerle açılıyor ve her düzenleyici değişikliğin sitede ne zaman görüneceğini yazıyor.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/04-admin-dashboard.jpg" alt="Yönetim panosu"><br><sub><b>Pano.</b> Sitenin durumu tek bakışta (duyuru, vitrin slaytları, ana sayfa bölümleri, menü, SEO alanları, yasal metinler) ve her sık iş için bir kart.</sub></td>
<td width="50%"><img src="docs/screenshots/05-admin-book-editor.jpg" alt="Kitap düzenleyici"><br><sub><b>Kitap düzenleyici.</b> Ad, alt başlık ve tanıtım; kapak yüklemeden ya da medya kütüphanesinden, kapak kırpılmasın diye önerilen 2:3 ölçü açıklamasıyla.</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/06-admin-seo.jpg" alt="SEO alanları"><br><sub><b>SEO alanları.</b> Sabit sayfalar için uzunluk sayaçlı başlık ve açıklama, odak anahtar kelime notu ve Google önizlemesi; kitap, yazar, yazı ve etkinlik sayfalarının SEO'su kendi kayıtlarında.</sub></td>
<td><img src="docs/screenshots/07-admin-legal-editor.jpg" alt="Yasal metin düzenleyici"><br><sub><b>Yasal metinler.</b> KVKK, gizlilik ve kullanım koşulları canlı önizlemeli, sıralanabilir parçalar olarak düzenleniyor; kaydetmek "son güncelleme" tarihini yazıyor ve önceki hâli revizyon geçmişine alıyor.</sub></td>
</tr>
</table>

<sub>Panel görüntüleri 28 Ekim 2026'da çekildi; panel adresi kapatıldı.</sub>

---

## Mimari

```mermaid
flowchart LR
    V[Ziyaretçi] -->|HTTPS| C[Caddy<br/>TLS]
    E[Yayınevi çalışanı] -->|HTTPS /admin| C
    C --> A[Next.js 16 uygulaması<br/>konteyner]
    A -->|Prisma 7 · better-sqlite3| DB[(SQLite<br/>bağlı birim)]
    A --> M[(Medya kütüphanesi<br/>bağlı birim)]
    subgraph Server[Linux sunucu]
      C
      A
      DB
      M
    end
    GH[GitHub Actions] -->|sınavlar → imaj| R[GHCR]
    R -->|onaylı etiket çekilir| A
```

Herkese açık sayfalar sunucuda üretilip önbelleğe alınıyor; paneldeki yazmalar Zod ile girdiyi
doğrulayan, Prisma üzerinden yazan ve sonra **yalnız etkilediği sayfaları** yeniden üreten
**server action**'lar. Böylece yeni bir kitap katalogda, yazarının sayfasında ve site haritasında
yeni bir sürüm çıkmadan görünüyor; geri kalan her şey önbellekte kalıyor.

---

## Mühendislik kararları

### 1. Kitap, yazar ya da yazının adresi değişince paylaşılmış bağlantı kırılmıyor

Kitaplar, yazarlar ve yazılar bir **adres (slug) geçmişi** tutuyor. Yayınevi bir kaydın adını
değiştirip yeni adresi kabul ettiğinde eski adres saklanıyor ve kalıcı yönlendirmeyle yenisine
gidiyor; ad birkaç kez değişse de bütün eski adresler en sonuncuya çıkıyor. Karar yayınevinde: ad
değişince panel adresin de değişip değişmeyeceğini soruyor (kutu varsayılan olarak işaretli; işaret
kaldırılırsa adres olduğu gibi kalıyor). Bir kitap eski adresine dönerse o geçmiş kaydı aynı yazma
işleminde siliniyor.

```mermaid
flowchart LR
    O["/kitaplar/eski-ad"] --> Q{adres var mı?}
    Q -- evet --> P[kitabı göster]
    Q -- hayır --> H{geçmişte var mı?}
    H -- evet --> R308["kalıcı yönlendirme → /kitaplar/yeni-ad"]
    H -- hayır --> N[404]
```

### 2. Zengin metin editöre güvenilmeden, sunucuda temizleniyor

Tiptap editöründen gelen HTML olduğu gibi saklanmıyor. Sunucuda izinli etiket listesinden
geçiriliyor; görseller yalnız sitenin kendi medya kütüphanesinden gelebiliyor (dış adres yok,
dolayısıyla izleme pikseli ya da karışık içerik yok) ve dış bağlantılar yeni sekmede, yönlendiren
adresi sızdırmadan açılıyor.

### 3. Görseller düzene uyuyor, düzen görsellere değil

Yüklemede `sharp` her kapağın gerçek en/boy oranını ve baskın rengini okuyor. Kitap sayfası kapağı
kırpmak yerine kendi oranında çerçeveliyor, listeler tarayıcıya doğru görsel boyunu önceden
söylüyor (sayfa kaymıyor) ve kullanılabilir bir aralığa yumuşatılmış baskın renk o kitabın
sayfasının vurgu rengi oluyor.

### 4. Giriş denemeleri sınırlı

Parolalar bcrypt ile saklanıyor. Hatalı girişler e-posta **ve** IP çiftine göre sayılıyor; çok
fazla denemeden sonra o çift bir süre kilitleniyor. Böylece sınırsız denemeyle parola tahmin
edilemiyor ve her denemede çalışan bcrypt karşılaştırmasıyla sunucu yorulamıyor.

### 5. İmaj ancak sınavlar geçince var oluyor

CI hattı Docker imajını derlemeden önce satış ve önbellek sınavlarını şeması kurulu boş bir
veritabanında çalıştırıyor; yalnız başarılı bir çalışma, commit'iyle etiketlenmiş bir imaj
üretiyor. İmaj veritabanısız derleniyor ve kullandığı GitHub Actions eylemleri sürüm etiketiyle
değil commit özetiyle sabitleniyor. Sunucu, ayarında yazan imaj etiketini çalıştırıyor; denenmiş
bir sürümü canlıya almak ya da geri dönmek, açık bir onaydan sonra tek bir etiketi değiştirmek
demek — yeniden derlemek değil.

---

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Ön yüz | Next.js 16 (App Router, Server Components), React 19, TypeScript, Tailwind CSS 4, Motion, react-pageflip |
| Arka uç | Server action'lar, Prisma ORM 7, SQLite (better-sqlite3), Auth.js 5, Zod 4, bcrypt |
| İçerik | Tiptap 3 editörü, sanitize-html, sharp, write-excel-file |
| Dağıtım | Docker, GitHub Actions → GHCR, Caddy, bağlı veri birimleri |

---

## Rolüm

Black Wool ekibinde geliştirici. Herkese açık site ve panel boyunca özellikler geliştirdim, dağıtım
hattını tasarlayıp kurdum — GitHub Actions'ın derleyip yayımladığı Docker imajı, bağlı veri
birimleriyle Caddy arkasında — ve siteyi çalışma arkadaşımla birlikte yayınevinin alan adında
canlıya aldım.

## Bu depoda olmayanlar

Kaynak kod, erişim bilgileri, panel adresleri, abone ve sipariş verileri.
