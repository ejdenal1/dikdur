# Dik Dur

[English](README.md) · [Proje sayfası](https://ejdenal1.github.io/dikdur/) · [Windows için indir](https://github.com/ejdenal1/dikdur/releases/download/v1.0.0/DikDur-1.0.0-Setup.exe)

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-2C3A48)
![Son sürüm](https://img.shields.io/github/v/release/ejdenal1/dikdur?label=s%C3%BCr%C3%BCm&color=2C3A48)
![Lisans: tüm hakları saklı](https://img.shields.io/badge/lisans-t%C3%BCm%20haklar%C4%B1%20sakl%C4%B1-2C3A48)

Dik Dur, Windows 10/11 için bir duruş koçudur. Bilgisayar kamerasıyla nasıl
oturduğunu izler; kamburlaşınca ekranın köşesinde kısa bir uyarı gösterir,
dik otururken hiçbir şey göstermez. Uzun süre kesintisiz oturunca da mola
vermeni hatırlatır.

![Dik Dur panosu](docs/img/pano-tr.png)

## Farkı ne

Çoğu duruş uygulaması dırdır eder. Dik Dur tek bir kural üzerine kurulu:
**odağını bozmamalı.**

- Uyarı ancak 30 saniye kambur kalınca, saatte en fazla 4 kez çıkar; masada
  değilken hiç çıkmaz.
- Uyarı, yazı yazdığın uygulamadan klavyeyi hiçbir zaman almaz.
- Masana ya da telefonuna aşağı bakmak boyun uyarısı başlatmaz.
- Görüntü bilgisayarından çıkmaz; bilgisayarına da kaydedilmez.

## İndir

**[Windows için indir](https://github.com/ejdenal1/dikdur/releases/download/v1.0.0/DikDur-1.0.0-Setup.exe)** (Dik Dur 1.0.0, `DikDur-1.0.0-Setup.exe`,
86 MB). Windows 10 ya da 11 (64 bit) ve bir kamera gerekir.

1. Bağlantıyı Windows bilgisayarında aç; indirme hemen başlar.
2. Tarayıcın dosyayı sık indirilmediği için tutarsa, indirilenler listesinde
   dosyanın yanındaki seçeneklerden saklamayı seç.
3. Dosyayı çalıştır. Kurulum dosyası henüz kod imzalı değil; Windows
   SmartScreen "Windows bilgisayarınızı korudu" diyebilir. **Ek bilgi → Yine
   de çalıştır** seç. Yönetici izni gerekmez.

Windows 11'de **Akıllı Uygulama Denetimi** açıksa kurulum "Hata 4551: Uygulama
Denetimi ilkesi bu dosyayı engelledi" diyerek durur. Bu denetim imzasız
uygulamalara izin vermiyor; kurulum dosyası şimdilik imzasız olduğu için Dik
Dur o bilgisayarlara kurulamaz. Ayarı kapatmak bütün bilgisayarın korumasını
azaltır.

Bütün sürümler ve kurulum dosyalarının SHA-256 özetleri
[sürümler sayfasında](https://github.com/ejdenal1/dikdur/releases).

İlk açılışta bir buçuk dakikalık kalibrasyon istenir: yarım dakika her zamanki
gibi çalışırken dik oturursun, sonra üç kısa adımda (başını öne uzatma, ekrana
yaklaşma, yana yaslanma) her zamanki kamburluğunu gösterirsin. Hiç yapmadığın
bir hareketin adımını geçebilirsin; o kanal güvenli varsayılan eşikte kalır.

## Ne görürsün

- **Pano:** pencere bugünle açılır. Bugün ne kadar dik oturduğunu, kısa bir
  koç cümlesini, son yedi günü, geçen haftaya göre farkını, serini ve son
  sekiz haftanı gösterir. Yalnızca yerel `logs/` dosyalarındaki sayıları okur.
- **Köşe uyarısı:** ekranın köşesinde kendiliğinden kaybolan kısa bir ileti.
  Duruş ve mola uyarılarında yanıtlanacak düğme yoktur.
- **Köşe göstergesi (isteğe bağlı):** ekranın bir köşesinde küçük bir duruş
  simgesi; varsayılan kapalıdır. Ayarlardan açılır ve köşe seçilir. Başka bir
  uygulama tam ekrandayken ya da sunum varken gizlenir; odak almaz ve
  tıklamaları engellemez.

![Masaüstünde uyarı ve köşe göstergesi](docs/img/ekran-tr.png)

![Köşe göstergesinin durumları](docs/img/gosterge-tr.png)

![Kalibrasyon](docs/img/kalibrasyon-tr.png)

## Nasıl çalışır

1. **Duruş:** Google'ın MediaPipe Pose Landmarker modeli her kamera karesinde
   yüz ve omuz noktalarını bilgisayarının üstünde bulur. Kare hemen atılır.
2. **Beş kanal:** noktalar ölçekten bağımsız beş ölçüye dönüşür: boyun
   kısalması, başın öne düşmesi, ekrana yaklaşma, omuzların öne yuvarlanması
   ve yana yatma.
3. **Skor:** her kanal kendi eşiğiyle karşılaştırılır; en büyük oran duruş
   skorudur. Kalibrasyonda ölçülen kanalın eşiği kendi adımından gelir (baş
   öne düşmesi boyunla aynı adımda ölçülür; omuz kanalının eşiği sabittir) ve
   varsayılandan yalnızca sıkı olabilir: abartılı bir hareket eşiği
   gevşetmez. Tek istisna dik adımdaki doğal oynamandır; bir kanalın
   varsayılanını aşarsa o kanalın eşiği bu oynamaya uyar.
4. **Zamanlama:** kısa bir ısınma, masaya dönünce yerleşme süresi, 30 saniye
   kuralı ve saatlik uyarı bütçesi uyarının gösterilip gösterilmeyeceğine
   karar verir.

Kurallar, kaydedilmiş oturumlar koda yeniden oynatılarak ayarlandı; bir
değişiklik kimsenin ekranına ulaşmadan önce karşılaştırılabilir.

**Teknoloji:** Python 3.13, MediaPipe, OpenCV, Pillow ile çizilen Tkinter
arayüzü, PyInstaller ve Inno Setup. GitHub Actions her sürümde testleri koşar;
paketi temiz bir Windows makinesinde derler, kurar, kendi denetimini çalıştırır
ve kaldırır.

## Gizlilik

- **Görüntü asla kaydedilmez ve gönderilmez.** Kareler işlenir ve hemen atılır.
  Canlı kamera önizlemesi yalnızca kalibrasyon penceresinde gösterilir; hiçbir
  kare kaydedilmez ya da gönderilmez.
- Verilerin bilgisayarında kalır (`%LOCALAPPDATA%\DikDur`): yalnızca duruş
  skoru, süreler ve uyarılar gibi sayılar.
- Dik Dur yalnızca iki tür ağ isteği yapar:
  1. **Güncelleme denetimi:** günde bir kez GitHub'a yeni sürüm olup
     olmadığını sorar. GitHub bilgisayarının IP adresini görür. Ayarlardan
     ("Güncellemeleri denetle") kapatılır.
  2. **İsteğe bağlı kalibrasyon paylaşımı:** bir Google Formuna gider ve
     Google bilgisayarının IP adresini görür. Kalibrasyon penceresindeki
     paylaşım anahtarı her seferinde kapalı gelir ve açmak zorunlu değildir:
     kalibrasyon her iki durumda da yapılır. Anahtar kapalıyken hiçbir şey
     gönderilmez. Paylaştığın verinin silinmesini pencereden isteyebilirsin.
- **Anahtarı açarsan gönderilenler:** biçim sürümü, uygulama sürümü,
  arayüz dili, kalibrasyon günü (saatsiz), rastgele bir kurulum kimliği, dik
  duruş referans değerlerin ve bunların oynaklığı, rehberli adımların her
  birinde (başını öne uzatma, ekrana yaklaşma, yana yaslanma) beş kanalda
  ölçülen sapmalar ve hangi adımı geçtiğin (yalnızca sayı), ölçüm sayıları,
  her kanalın eşiğinin nereden geldiği ve kamera kare boyutu. Ad, e-posta,
  görüntü, ölçüm kaydı, dosya yolu ya da bilgisayar bilgisi gitmez.

## Tıbbi cihaz değildir

Dik Dur bir alışkanlık aracıdır. Herhangi bir rahatsızlığı teşhis etmez,
tedavi etmez ya da önlemez. Ağrın varsa bir sağlık uzmanına danış.

## Geri bildirim

https://forms.gle/Zj39qvtafPZauZE57 (pencerenin alt satırındaki "Geri
bildirim" bağlantısı da burayı açar).

## Lisans

Copyright (C) 2026 Deniz Yurd ([@ejdenal1](https://github.com/ejdenal1)).
Tüm hakları saklıdır.

Dik Dur'u indirmek ve kullanmak ücretsizdir, ama açık kaynak değildir. Bu
depo uygulamanın vitrinidir: belgeler, görseller ve kurulum dosyaları
burada; kaynak kodu özeldir. Programı kopyalamak, değiştirmek, dağıtmak ya
da satmak yazılı izin ister; koşulların tamamı için bkz. [LICENSE](LICENSE).
Uygulamadaki duruş modeli Google'ın MediaPipe Pose Landmarker modelidir,
Apache Lisansı 2.0 ile dağıtılır. Üçüncü taraf bileşenler ve lisansları,
kurulu programın yanındaki `THIRD-PARTY-NOTICES.txt` dosyasında listelenir.
