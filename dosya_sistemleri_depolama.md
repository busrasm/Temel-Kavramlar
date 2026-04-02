## NTFS – ext4 – APFS farkları

### NTFS
Microsoft Windows NT ile başlatmıştır ve günümüzde tüm modern Windows sürümlerinde kullanılmaktadır.
Verilerin disk üzerinde nasıl saklanacağına, isimlendirileceğini ve yönetileceğini belirleyen gelişmiş bir dosya sistemidir.
Diğerlerinden ayıran en büyük fark her şeyin bir "DOSYA" olarak görülmesidir.
Diskteki her şeyin kaydı MFT denilen devasa bir tabloda tutulur.
Diske bir dosya kaydettiğinde, MFT'de ona bir numara verilir ve dosyanın boyutu, oluşturulma tarihi, izinleri gibi metadata bilgileri buraya işlenir.
Eğer dosya çok küçükse, NTFS bu dosyayı ayrı bir yere yazmak yerine direkt MFT kaydının içine gömer. Buna "resident attribute" denir ve diskin başka yerine gitmeye gerek kalmadığı için okuma hızı artar.

### ext4
ext4 (Fourth Extended Filesystem) Linux'ün güçlü bir kütüphanecisidir.
ext4, kendinden önceki ext2 ve ext3'ün üzerine inşa edilmiş, inanılmaz kararlı ve performanslı bir yapıdır.
    1. Extents: Eski sistemler (ext3 gibi) her veri bloğu için ayrı bir kayıt tutardı. Bu, büyük dosyalar da devasa bir adres listesi demekti.
                Extents sayesinde dosya sistemi çok daha az kayıt tutar, okuma hızı artar ve diskteki parçalanma (fragmentation) azalır.
    2. Journaling: Bilgisayarın aniden kapandığında, sistem açılırken tüm diski taramak yerine sadece günlüğe bakar ve yarım kalan işleri tamamlar.
                   Bu işlem çok hızlıdır.
    3. Gecikmeli Tahsis: Veri diske hemen yazılmak yerine bir süre RAM'de bekletilir.
                         İşletim sistemi bekleyerek verinin tam boyutunu görür ve diskin en uygun, en boş ve bitişik alanını seçer. Bu da diskin "parçalanmasını" (fragmentation) donanımsal düzeyde engeller.

### APFS
APFS (Apple File System) Apple'ın modern bir kütüphanecisidir.
    1. Copy-on-Write: 5 GB’lık bir dosyayı kopyaladığında işlem anında biter. Çünkü sistem veriyi gerçekten kopyalamaz, sadece aynı veriye bakan ikinci bir "işaretçi" (pointer) oluşturur.
    Kopya dosya üzerinde bir değişiklik yapılana kadar diskte ek yer kaplanmaz. Sadece değiştirilen kısımlar (bloklar) yeni bir yere yazılır.
    
    2. Snapshots: Bir güncelleme yapmadan önce snapshot alınır; eğer bir şeyler bozulursa, sistem saniyeler içinde o ana geri dönebilir.
    Bu işlem diskte neredeyse hiç yer kaplamaz çünkü sadece değişen verilerin takibi yapılır.

    3. Space Sharin: Eski sistemlerde (NTFS veya ext4 gibi) diski böldüğünde (partition), her bölümün boyutu sabittir. APFS'te ise "Container" yapısı vardır. Bir konteyner içindeki tüm bölümler boş alanı ortaklaşa kullanır.

APFS sadece SSD'ler için optimize edilmiştir. Eğer eski tip, içinde dönen disk olan bir HDD (Hard Disk) üzerine APFS kurulusa, sistem verileri disk üzerinde çok fazla dağıttığı için performans düşüşü yaşanabilir.

### FARKLARI
NTFS'nin işletim sistemi Windows, ext4'un Linux, APFS'nin ise macOS.
NTFS'nin odak noktası Güvenlik & Kararlılık, ext4'un Performans & Verimlili, APFS'nin ise Modern SSD Hızı.
NTFS'nin dosya boyutu 16 EB, ext4'un 16 TB, APFS'nin ise 8 EB.
NTFS'nin fiziksel yapısı MFT (Tablo) tabanlı, ext4'un İndis (Inode) tabanlı, APFS'nin ise Container tabanlıdır.

## Blok Yapısı nedir?
Bilgisayar bir veriyi okurken veya yazarken diske tek tek bitler halinde değil, belirli büyüklükteki "paketler" halinde erişir. İşte bu paketlere Blok (veya Cluster) denir.
Fiziksel disk (HDD veya SSD), veriyi Sektör adı verilen (genellikle 512 bayt) çok küçük parçalar halinde tutar. Ancak işletim sistemi için milyonlarca sektörü tek tek yönetmek çok yavaştır. Bu yüzden işletim sistemi, birkaç sektörü birleştirerek daha büyük bir birim olan Blok yapısını oluşturur.

Blok yapısı, donanım (disk) ile yazılım (işletim sistemi) arasındaki iletişim dilidir.$$\text{Toplam Disk Kapasitesi} = \text{Blok Sayısı} \times \text{Blok Boyutu}$$Eğer ileride kendi veri tabanı motorunu yazmak istersen veya bir sunucu optimize edeceksen, bu blok boyutlarıyla oynamak (Tuning) senin en önemli işlerinden biri olacak.

    1. Küçük Bloklar (Örn: 512 bayt)
    Avantaj: Çok küçük dosyalar saklarken diskte yer israfı olmaz.
    Dezavantaj: Büyük bir dosya okumak istediğinde işletim sistemi binlerce blokla uğraşmak zorunda kalır, bu da performansı düşürür.
    2. Büyük Bloklar (Örn: 64 KB)
    Avantaj: Büyük video dosyaları veya veri tabanları çok hızlı okunur çünkü tek seferde devasa veri çekilir.
    Dezavantaj: Eğer bloğun içine sadece 1 KB'lık bir metin dosyası yazarsan, geri kalan 63 KB boş kalır ve o alan başka hiçbir dosya tarafından kullanılamaz. Buna İç Parçalanma (Internal Fragmentation) denir.

Blok yapısı, donanım (disk) ile yazılım (işletim sistemi) arasındaki iletişim dilidir.
            Toplam Disk Kapasitesi = Blok Sayısı x Blok Boyutu

## HDD ve SSD çalışma prensipleri nelerdir?

HDD (Hard Disk Drive): Mekanik ve Manyetik:
    HDD'yi içinde plak dönen eski bir pikap gibi düşünebiliriz.
    İçinde dakikada binlerce kez ($5400$ veya $7200$ RPM) dönen manyetik diskler vardır.
    Bu plakaların üzerinde çok hızlı hareket eden bir iğne (kafa) bulunur. Veriyi okumak için bu iğne plağın doğru noktasına fiziksel olarak gider.
    Kafa, plak üzerindeki manyetik alanları değiştirerek veriyi $0$ ve $1$ olarak kaydeder veya okur.
    Fiziksel bir hareket olduğu için kafa doğru yere gidene kadar geçen süre (Seek Time) bir gecikme yaratır.

SSD (Solid State Drive): Tamamen Elektronik
    SSD'de hareket eden hiçbir parça yoktur. Her şey ışık hızıyla (elektrik sinyalleriyle) gerçekleşir.
    Veriler, "hücre" adı verilen mikroskobik odacıklara hapsedilen elektronlar sayesinde saklanır.
    Denetleyici (Controller), SSD'nin beynidir. Hangi verinin hangi hücreye yazılacağını yönetir.
    Veriyi okumak için bir iğnenin oraya gitmesine gerek yoktur; elektrik sinyali gönderilir ve hücredeki elektronun durumuna göre veri anında okunur.
    Fiziksel hareket olmadığı için rastgele veri okuma hızı HDD'ye göre kat kat yüksektir.

Kısacası; HDD fiziksel bir hareketle veriyi ararken, SSD elektriksel olarak veriye doğrudan ulaşır. Bu yüzden bilgisayar SSD takınca bir anda canlanır.

