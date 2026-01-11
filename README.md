# RumeliLearn - Online Eğitim Platformu

RumeliLearn, kullanıcıların çeşitli kategorilerde online kursları keşfedip takip edebildiği, modern ve kullanıcı dostu bir eğitim platformudur. Bu proje, Web Teknolojileri dönem projesi kapsamında **React JS** kullanılarak geliştirilmiştir.

##  Proje Hakkında

Platform; kurs kataloğu, detaylı kurs sayfaları, eğitmen başvurusu, kullanıcı ilerleme takibi ve favoriler gibi temel online eğitim özelliklerini barındırır. Bordo ve Beyaz renk temasının hakim olduğu premium bir tasarım anlayışıyla hazırlanmıştır.

Proje **Mock Veri (Fake Data)** ile çalışmaktadır ve herhangi bir Backend bağlantısı gerektirmez. Tüm veriler (kullanıcı oturumu, kurs kayıtları, favoriler) tarayıcının `LocalStorage` biriminde saklanır.

## Kullanılan Teknolojiler

*   **React JS (v19):** Kullanıcı arayüzü kütüphanesi (Vite ile).
*   **React Router DOM (v7):** Sayfa yönlendirmeleri ve dinamik route yönetimi.
*   **Context API:** Global state yönetimi (Kullanıcı oturumu, Kurs verileri, Favoriler).
*   **Tailwind CSS (v4):** Modern ve responsive stil tanımlamaları.
*   **Local Storage:** Veri kalıcılığı ve kullanıcı ayarlarının saklanması.
*   **Lucide React:** Modern ikon seti.

##  Özellikler

### 1. Ana Sayfa (`/`)
*   Öne çıkan kurslar için **Slider** alanı.
*   Popüler kurslar ve kategorilerin listelenmesi.
*   "Eğitmen Ol" çağrı alanı.
*   Kullanıcı dostu arama çubuğu.

### 2. Kurs Listesi (`/kurslar`)
*   Tüm kursların grid yapısında gösterimi.
*   **Filtreleme:** Kategoriye (Yazılım, Tasarım vb.) ve Seviyeye göre (Başlangıç, İleri).
*   **Sıralama:** Fiyata (Artan/Azalan) ve Puana göre.

### 3. Kurs Detay (`/kurs/:id`)
*   Kurs tanıtım görseli, başlık, açıklama ve istatistikler.
*   **Accordion** yapısında detaylı müfredat görüntüleme.
*   Eğitmen bilgileri ve öğrenci yorumları.
*   **İşlevler:** Favorilere Ekleme ve Kursa Kayıt Olma.

### 4. Kurslarım (`/kurslarim`)
*   Kullanıcının kayıt olduğu kursların listesi.
*   Her kurs için dinamik **İlerleme Çubuğu (Progress Bar)**.
*   Dersleri "Tamamlandı" olarak işaretleyebilme ve ilerlemeyi anlık takip etme.

### 5. Profil ve Kişiselleştirme (`/profil`, `/favoriler`)
*   Kullanıcı profil bilgilerini görüntüleme ve güncelleme.
*   Toplam öğrenme süresi ve tamamlanan kurs istatistikleri.
*   Favori kursların yönetimi.

### 6. Ek Sayfalar
*   **Hakkımızda (`/hakkimizda`):** Platform vizyon ve misyonu.
*   **Eğitmen Başvuru (`/egitmen-ol`):** Eğitmen olmak isteyenler için başvuru formu.

##  Kurulum ve Çalıştırma

Projeyi yerel bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin:

1.  **Projeyi Klonlayın:**
    ```bash
    git clone https://github.com/kullaniciadi/RumeliLearn.git
    cd RumeliLearn
    ```

2.  **Gerekli Paketleri Yükleyin:**
    ```bash
    npm install
    ```

3.  **Projeyi Başlatın:**
    ```bash
    npm run dev
    ```

4.  Tarayıcınızda verilen yerel adrese (genellikle `http://localhost:5173`) gidin.

## 📂 Dosya Yapısı


src/
├── components/      # Tekrar kullanılabilir bileşenler (Navbar, CourseCard, Button vb.)
├── context/         # Global state (UserContext, CourseContext)
├── data/            # Mock veriler (courses.json, user.json)
├── pages/           # Sayfa bileşenleri (Home, CourseDetail, About vb.)
├── App.jsx          # Ana uygulama ve Route tanımları
└── main.jsx         # Giriş noktası ve Context Provider sarmalayıcıları


## Kullanıcı Senaryoları 

1.  **Kurs Keşfi:** Ana sayfadan bir kategori seçin, listelenen kurslardan birine tıklayıp detay sayfasına gidin.
2.  **Kayıt ve İlerleme:** Kurs detay sayfasında "Kursa Kaydol" butonuna basın. "Kurslarım" sayfasına giderek ilerleme çubuğunu görün. Müfredattan dersleri işaretleyerek %'lik dilimin arttığını doğrulayın.
3.  **Favoriler:** Beğendiğiniz bir kursu kalp ikonuna basarak favorilere ekleyin ve "Favoriler" sayfasında görüntülendiğini teyit edin.
4.  **Profil Güncelleme:** Profil sayfasına gidip "Profili Düzenle" diyerek bilgilerinizi güncelleyin.

