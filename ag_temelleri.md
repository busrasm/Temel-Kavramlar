## IP – Port – DNS – TCP – UDP nedir?

### 1. IP (Internet Protocol)
IP adresi, internete bağlı olan her cihazın (bilgisayar, telefon, sunucu) sahip olduğu benzersiz bir kimlik numarasıdır.
Verinin nereye gideceğini belirler.
IPv4: Geleneksel 32 bitlik adresleme (Örn: 192.168.1.1)
IPv6: Adreslerin tükenmesiyle ortaya çıkan, çok daha geniş kapasiteli 128 bitlik adresleme (Örn: 2001:0db8:85a3:0000:0000:8a2e:0370:7334)
IP adresleri kullanım amaçlarına göre ikiye ayrılır. (Statik IP, Dinamik IP)
Statik IP: Hiç değişmeyen, sabit adrestir. Genellikle web sunucuları veya şirket ağları için kullanılır.
Dinamik IP: İnternete her bağlandığında değişebilen geçici adrestir. Evdeki modemlerimiz genellikle servis sağlayıcıdan(ISS) dinamik IP alır.

### 2. Port
Bir cihazın tek bir IP adresi vardır ancak içinde aynı anda çalışan birçok uygulama (web tarayıcı, Spotify, Zoom) olabilir. 
Port, verinin cihaz içindeki hangi uygulamaya teslim edileceğini belirler.
Tanınmış (Well-Known) Portlar (0 - 1023): İnternetin temel servisleri için ayrılmıştır.
    80: HTTP (Standart web trafiği)
    443: HTTPS (Güvenli web trafiği)
    21: FTP (Dosya aktarımı)
    22: SSH (Güvenli uzaktan yönetim)
    25: SMTP (E-posta gönderimi)

Kayıtlı (Registered) Portlar (1024 - 49151): Belirli şirketlerin veya uygulamaların kullanımı için ayrılmıştır.
    3306: MySQL Veritabanı

Dinamik / Özel Portlar (49152 - 65535): Bilgisayarınızın geçici işlemler için rastgele kullandığı portlardır.

### 3. DNS (Domain Name System)
DNS, insanların kullandığı web sitesi isimlerini bilgisayarların anladığı IP adreslerine çeviren bir sistemdir.
Bir web sitesine gitmek istediğimizde, bilgisayar şu adımları izler:
    Yerel Önbellek (Cache): Bilgisayar önce "Ben bu siteye daha önce gittim mi?" diye kendi hafızasına bakar.
    DNS Çözücü (Resolver): Eğer hafızasında yoksa, internet servis sağlayıcının DNS sunucusuna sorar.
    Kök Sunucular (Root Servers): Çözücü cevabı bilmiyorsa, dünyanın en tepesindeki "Kök Sunuculara" gider. Kök sunucu ona ".com" veya ".net" gibi uzantıların nerede olduğunu söyler.
    TLD Sunucuları (Top-Level Domain): .com sunucusuna gidilir ve "'sitenin_bağlantı_adresi' nerede?" diye sorulur.
    Yetkili Sunucu (Authoritative Name Server): Son olarak, o sitenin gerçek IP adresini tutan sunucuya ulaşılır ve kesin sonuç alınır.

### 4. TCP (Transmission Control Protocol) 
IP adresi verinin hangi bilgisayara gideceğini bulurken, TCP o verinin karşı tarafa eksiksiz, hatasız ve doğru sırada ulaşmasını sağlar.
TCP, veri göndermeye başlamadan önce karşı tarafın müsait olup olmadığını ve veri almaya hazır olup olmadığını teyit eder. Buna 3-Way Handshake (Üçlü El Sıkışma) denir:
    SYN (Senkronize): Gönderici, alıcıya "Seninle bağlantı kurmak istiyorum, hazır mısın?" der.
    SYN-ACK (Onay): Alıcı, "Evet hazırım, bağlantıyı kabul ediyorum" der.
    ACK (Bilgi): Gönderici, "Tamam, anlaştık, veriyi göndermeye başlıyorum" der.
Her veri paketinin bir "checksum" (kontrol toplamı) vardır. Eğer paket yolda bozulursa, TCP bunu fark eder ve paketin yeniden gönderilmesini sağlar.
Veri paketleri internette farklı yollardan gidebilir ve alıcıya karışık sırada ulaşabilir. TCP, paketlerin üzerine numara koyar ve alıcı tarafta onları doğru sıraya dizer.
Eğer gönderici çok hızlı veri gönderiyor ve alıcı bunu işleyemiyorsa, TCP hızı yavaşlatarak ağın çökmesini engeller.
Eğer bir paket yolda kaybolursa, TCP "Bana 5 numaralı paket gelmedi, tekrar gönder" diyerek eksikleri tamamlar.
Verinin bir bitinin bile kaybolmasının felaket olacağı durumlarda TCP kullanılır. (Web Sayfaları, Dosya İndirme, E-posta...)
Bu kadar kontrol ve onay mekanizması bir maliyet getirir. Canlı yayınlar veya online oyunlar gibi saniyenin onda birinin bile önemli olduğu yerlerde bu yüzden tercih edilmez.

### UDP (User Datagram Protocol)
TCP'nin aksine amacı veriyi olabildiğince hızlı bir şekilde karşı tarafa göndermektir.
Bağlantısızdır (Connectionless): Veriyi göndermeden önce alıcının orada olup olmadığını veya hazır olup olmadığını kontrol etmeden paketi gönderir.
Hata Kontrolü Yoktur: Paketin yolda kaybolması, bozulması veya yanlış sırada gitmesi UDP için sorun değildir.
Düşük Gecikme (Latency): Onay mekanizmaları ve paket başlıkları çok küçük olduğu için (8 byte) işlem yükü çok azdır.
Yayın (Broadcast) Yeteneği: Veriyi tek bir noktadan aynı anda birçok kişiye gönderebilir.
"Veri kaybolsa da olur ama gecikme olmasın" denilen her yerde kullanılır. (Online Oyunlar, Canlı Yayın ve Görüntülü Konuşma, DNS Sorguları, VoIP)


## Paket yapısı nasıl çalışır?
Bir paket genel olarak üç ana kısımdan oluşur:
    Header (Üstbilgi): Paketin "etiketidir". Paketin nereye gideceği, nereden geldiği, hangi protokolü kullandığı ve kaçıncı parça olduğu burada yazar.
    Payload (Veri/Yük): Asıl göndermek istediğin veridir.
    Trailer/Footer (Altbilgi): Paketin sonuna eklenen hata kontrol kodudur. Verinin yolda bozulup bozulmadığını denetler (CheckSum).
Kapsülleme (Encapsulation) Süreci:
    Veri (Data): Sen "Merhaba" yazdın.
    Segment (TCP/UDP): Verinin başına Port numaraları eklenir. (Hangi uygulamaya gideceği belli oldu).
    Paket (IP): Segmentin başına IP adresleri eklenir. (Hangi bilgisayara gideceği belli oldu).
    Frame (Ethernet): Paketin başına MAC adresleri (cihazın fiziksel adresi) eklenir.
    Bits (Fiziksel): Her şey 0 ve 1'lere dönüştürülüp kablo veya Wi-Fi üzerinden gönderilir.


## Ping, traceroute, nslookup ne işe yarar?
Ağ dünyasında her şey yolunda gitmediğinde veya bir şeylerin nasıl çalıştığını merak ettiğimizde bu üç aracı kullanırız.

### 1. Ping
Ping, bir ağdaki cihazın (sunucu, bilgisayar, modem) ulaşılamaz olup olmadığını kontrol etmek için kullanılan en temel araçtır.
Adını sonarlardaki ses yansımasından alır.
Bilgisayar karşı tarafa küçük bir veri paketi (ICMP Echo Request) gönderir. Karşı taraf bu paketi alırsa "Buradayım" diye yanıt (ICMP Echo Reply) döner.

Ne İçin Kullanılır:
İnternet bağlantın var mı?
Bağlantı ne kadar hızlı? (Latency/Gecikme - ms cinsinden).
Veri paketleri yolda kayboluyor mu? (Packet Loss).

### 2. Traceroute
Bir web sitesine bağlanırken paketler doğrudan gitmez; dünyadaki birçok yönlendiriciden (router) geçer.
Traceroute, verinin bilgisayarımızdan çıkıp hedefe ulaşana kadar uğradığı tüm durakları (hop) listeler.
Her durağın IP adresini ve o durağa ulaşmanın ne kadar sürdüğünü gösterir. TTL (Time to Live) değerini kullanarak her adımda bir sonraki cihazın kimliğini ortaya çıkarır.

Ne İçin Kullanılır:
Bağlantı yavaşsa, yavaşlığın tam olarak hangi noktada (hangi ülkede veya hangi sunucuda) başladığını bulmak için.
Ağdaki kopukluğun yerini tespit etmek için.

### 3. Nslookup
Nslookup (Name Server Lookup), DNS'i doğrudan sorgulamamızı sağlayan araçtır.
Bir alan adı yazdığımızda (google.com gibi), DNS sunucularına gidip bu ismin arkasındaki IP adresini getirir.
Tam tersi şekilde, bir IP adresinin hangi isme ait olduğunu da bulabilir.

Ne İçin Kullanılır:
DNS ayarlarının doğru çalışıp çalışmadığını kontrol etmek.
Bir web sitesinin hangi IP'de barındığını (A kaydı) veya e-postalarının nereye yönlendirildiğini (MX kaydı) görmek.