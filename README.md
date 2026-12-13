SyncPro V18 neler yapabiliyor (Windows İçin):

Klasör senkronizasyonu

İki klasörü (yerel, harici disk, ağ klasörü) karşılaştırıp eşitler. Soldaki A, sağdaki B klasörüdür.
Üç mod var:
Tek yönlü yansıt: A'yı B'ye aynen kopyalar, B'de fazla olanları siler.
Tek yönlü kopyala: A'dan B'ye kopyalar, hiçbir şey silmez.
Çift yönlü: Eksik dosyaları iki tarafa da taşır. Aynı dosyanın iki farklı sürümü varsa yeni olan kazanır, silme yapmaz.
Alt klasörlerle birlikte çalışır.
Bir dosyanın aynı sayılması için adı ve boyutu eşleşmesi yeterlidir. İstersen "Değiştirilme tarihini de karşılaştır" kutusunu işaretleyip tarih farkını da değişiklik sayabilirsin.

Analiz ve liste

"Analiz Et" ile önce neyin değişeceğini gösterir, hiçbir dosyaya dokunmaz.
A ve B klasörleri aynı anda taranır, liste çok dosyada bile takılmadan açılır.
Aynı dosya iki tarafta aynı satırda yan yana görünür (ad, boyut, tarih).
Yeşil satırlar eşleşen ve senkronize edilmeyecek dosyalardır.
Sol taraf lavanta, sağ taraf krem renkte. Ortadaki sütun kalın çizgilerle ayrılmıştır.
Filtreler: Tümü, Yapılacaklar, Eşleşenler, Atlananlar, A → B, B → A, Silinecekler.
Altta toplam dosya, eşleşen, yapılacak, atlanan sayıları ve aktarılacak boyut yazar.

İstemediklerini atlama

Her satırda ortada bir düğme var (→, ←, ✕). Basınca o dosya atlanır, üzeri çizilir ve gri olur. Tekrar basınca geri döner.
Birden çok satır seçip "Seçilileri Atla" veya "Seçilileri Dahil Et" ile toplu işlem yapabilirsin.

Senkronizasyon sırasında

Üstte canlı bir panel var: dönen simge, o anki iş, genel yüzde çubuğu, kopyalanan boyut, hız, geçen süre ve kalan süre.
Her dosyanın kendi satırında ayrı bir yüzde çubuğu dolar.
Biten dosya yeşile döner, ✓ alır, hedef tarafta adı ve boyutu belirir.
Liste çalışan dosyayı otomatik takip eder.
"Durdur" ile işlemi bırakabilirsin. Yarım kalan dosya silinir.
Kopyalama güvenlidir: dosya önce geçici adla yazılır, bitince yerine konur. Çalışan işlem sırasında kesilse bile eski dosya bozulmaz.
Dosya tarihleri kopyalanır.

Diğer özellikler

Otomatik çalıştırma: Her N dakikada bir kendiliğinden analiz edip senkronize eder.
Silme onayı: Yansıt modunda silinecek dosya varsa önce sorar.
Günlük: Altta renkli bir günlük paneli var (hata kırmızı, başarı yeşil). Her şey %APPDATA%\SyncPro\sync.log dosyasına da yazılır, menüden açılır.
Ayarlarını (klasörler, mod, otomatik çalışma) hatırlar.
Pencerede ve kurulum kaydında sürüm numarası görünür.

Kurulum

Tek .bat dosyası, çift tıklayınca kurulur.
Yönetici izni ister, gizli çalışır, yüzdeli çubuk gösterir, sonunda kırmızı "Kurulum Tamamlandı" yazar ve 3 saniye sonra kapanır.
Programı kurulum sırasında kendi bilgisayarında derler. Eski sürümü kaldırıp yenisini kurar.
Masaüstü ve Başlat menüsüne logolu kısayol ekler. "Programlar ve Özellikler"den kaldırılabilir.

Yapamadıkları

Bulut hizmetleriyle (Google Drive, OneDrive vb.) bağlantı yok.
Dosya içeriğini karşılaştırmaz (hash/doğrulama yok), yalnızca ad, boyut ve istenirse tarih.
Çift yönlü modda bir tarafta silinen dosyayı diğer tarafa taşımaz, o dosyayı yeni sayıp geri getirir.
Sürümler arasında geri dönüş (versiyonlama), şifreleme veya zamanlama takvimi yok.

Windows'ta çalıştırıp deneyemediğim için bazı ayrıntılar (özellikle son sürümdeki klasör satırı) senin ekranında farklı görünebilir. Bir yer yanlış çıkarsa ekran görüntüsünü gönder, düzelteyim.
