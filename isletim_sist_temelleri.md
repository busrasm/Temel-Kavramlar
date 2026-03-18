## Kernel Nedir?
Donanım ile uygulamalar arasındaki köprü görevini üstlenir.

Hangi uygulamanın ne kadar RAM kullanacağına, işlemcinin o an kime vakit ayıracağına o karar verir. -> Kaynak Yönetimi
Klavye, fare, disk sürücüsü gibi parçalarla iletişimi sağlar. -> Donanım Erişimi
RAM'i parsel parsel böler ve uygulamaların birbirinin verisine karışmasını engeller. -> Hafıza Yönetimi
Yeni bir USB taktığında onu tanıyan ve sisteme bağlayan mekanizmanın başıdır. -> Cihaz Yönetimi

#### Kernel katmanları:
Kullanıcı Katmanı: Uygulamalar burada çalışır.
Kernel Katmanı: Donanıma erişimi olan alan burasıdır.
Donanım: CPU, RAM, Disk gibi fiziksel parçalar.

Kernel'da bir hata (bug) olursa Mavi Ekran (BSOD) ya da sistemin komple donması gerçekleşir.
Kısaca kodları elektriksel sinyallere dönüştürüp işlemciye yaptıran güç Kernel'dir.

## Süreç (process) – iş parçacığı (thread) farkı
Bilgisayarında çalışan her bir program aslında bir Process'tir.

#### Süreç Nedir
Her sürecin kendine ait bir hafıza alanı (RAM bölgesi) vardır. 
Bir süreç diğerinin verilerine kafasına göre erişemez.
Bir süreci başlatmak veya kapatmak işletim sistemi için maliyetlidir (zaman ve kaynak ister).

#### Thread nedir
Bir sürecin içinde aynı anda birden fazla iş yapılmasını sağlayan alt birimlerdir.
Bir sürecin en az bir tane "Main Thread"i (Ana İş Parçacığı) vardır.
Aynı sürecin içindeki tüm thread’ler aynı hafıza alanını kullanır. Yani aynı değişkenlere, dosyalara erişebilirler.
Thread oluşturmak, koca bir süreci başlatmaktan çok daha hızlıdır.
Eğer bir thread içinde ciddi bir hata (segmentation fault gibi) olursa, bütün süreç patlar.


## Bellek yönetimi nasıl yapılır?
İşletim sistemi her sürece sanki bilgisayardaki tüm RAM sadece onaymış gibi davranır. Buna Sanal Bellek denir.
Kernel, bu sanal adresleri fiziksel RAM adreslerine haritalar. Eğer RAM yetmezse, sabit diskin bir kısmını RAM gibi kullanmaya başlar (buna da Swap/Takas alanı diyoruz).

RAM, Page (Sayfa) adı verilen küçük, eşit boyutlu bloklara bölünür.
Bir uygulama çalıştığında, ihtiyacı olan veriler bu sayfalara yerleştirilir.
Veriler RAM'de yan yana durmak zorunda değildir; bir parçası RAM'in başında, diğeri sonunda olabilir.

Stack (Yığın): Geçici ve hızlı yerdir. Fonksiyonların içindeki yerel değişkenler burada tutulur. İş bitince otomatik temizlenir. "LIFO" (Son giren ilk çıkar) mantığıyla çalışır.
Heap (Öbek): Daha büyük ve "başıboş" alandır. Dinamik olarak yer ayırdığın veriler burada tutulur. Burayı temizlemek zordur.

Garbage Collector (GC) kullanılmayan, artık hiçbir yerle bağlantısı kalmamış verileri tespit eder ve RAM'den atar.


## CPU zamanlayıcıları nedir?
aynı anda 50 tane program açıkken hepsinin sanki aynı anda çalışıyormuş gibi görünmesini sağlayan yapıya CPU Scheduler (İşlemci Zamanlayıcı) diyoruz.
CPU bir saniyede milyarlarca işlem yapabilir ama bir anda sadece tek bir işe odaklanabilir. 
Zamanlayıcı, sıradaki işin hangisi olacağına karar verir ve görevleri saniyede binlerce kez değiştirir. Buna Context Switching (Bağlam Değişimi) diyoruz.

#### En Popüler Zamanlama Algoritmaları
###### FCFS (First-Come, First-Served):
İlk gelen ilk işini görür.
Sıkıntısı: Eğer öndeki iş çok uzunsa, arkadaki küçük işler ağaç olur (Convoy Effect).
###### SJF (Shortest Job First):
İşlemci, sıradaki işlerden hangisi en çabuk bitecekse onu seçer.
Sıkıntısı: Uzun süren işler hiç sıra alamayabilir (Starvation/Açlık).
###### Round Robin (RR):
Modern sistemlerde (Windows, Linux) en çok bu kullanılır. Her işe küçük bir zaman dilimi verilir.
Süre bitince iş tamamlanmasa bile işlemciden atılır, sıranın en arkasına geçer ve bir sonraki iş başlar. Bu sayede her şey "akıcı" görünür.
###### Priority Scheduling (Öncelik Tabanlı):
Bazı işler diğerlerinden daha önemlidir.Yüksek öncelikli olan her zaman yolu açar.


Eğer bu zamanlayıcılar olmasaydı:
Bir program donduğunda tüm bilgisayar kilitlenirdi.
Aynı anda iki yere girilemez; diğeri bitsin de öyle site açılsın diye beklerdin.
