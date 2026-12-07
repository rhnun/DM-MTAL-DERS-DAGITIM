# DM MTAL Ders Dağıtım (`v26.12.7`)

**Mesleki ve Teknik Anadolu Liseleri (MTAL)** için geliştirilmiş; Türkçe arayüzlü, yapay zekâ / kısıt programlama tabanlı (Google OR-Tools CP-SAT) **Otomatik Haftalık Ders Programı, Atölye/Grup Bölünmesi, Nöbet Rotasyonu, Ek Ders Puantaj ve e-Okul Aktarım Sistemi**.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(Pardus%2FDebian)%20%7C%20macOS-blue)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v26.12.7-green)
![Dil](https://img.shields.io/badge/Aray%C3%BCz-T%C3%BCrk%C3%A7e-red)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-MTAL-DERS-DAGITIM/releases/latest)** sayfasından indirin:

| İşletim Sistemi | İndirilecek Dosya | Hızlı Başlatma |
| :--- | :--- | :--- |
| **Windows (10 / 11)** | `DM-MTAL-Ders-Dagitim-v26.12.7-Windows.zip` | Arşivi açın → `KUR_VE_KISAYOL_OLUSTUR.bat` veya `BASLAT.bat` çift tıklayın |
| **Linux (Pardus / Debian / Ubuntu)** | `DM-MTAL-Ders-Dagitim-v26.12.7-Linux-Pardus.tar.gz` | Arşivi açın → `bash KISAYOL_OLUSTUR.sh` veya `bash baslat.sh` çalıştırın |
| **macOS (Apple Silicon & Intel)** | `DM-MTAL-Ders-Dagitim-v26.12.7-macOS.zip` | Arşivi açın → `KISAYOL_OLUSTUR.command` veya `BASLAT.command` çalıştırın |

> **Görselli Kullanım Kılavuzu (PDF):** Her paketin içinde ve bu depoda bulunan **[DM_MTAL_Kullanim_Kilavuzu.pdf](DM_MTAL_Kullanim_Kilavuzu.pdf)** dosyasını inceleyebilirsiniz.

---

## Ekran Görüntüleri

### Yenilenen Kontrol Paneli (Ortalanmış Okul Başlığı, Görsel Yerleşke Binaları & Sade Açılır-Kapanır Kartlar)
![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png)

### Otomatik Ders Dağıtım Motoru (OR-Tools CP-SAT) & İnteraktif Haftalık Program
![Otomatik Dağıtım ve Haftalık Program](docs/screenshots/04_otomatik_dagitim.png)

| Şube Düzenleme (Okutulacak Dersler, BEP & MEB Grup) | Nöbet Dağıtımı (Nöbetçi İdareci & Seçmeli Rotasyon) |
| :---: | :---: |
| ![Şube Düzenleme](docs/screenshots/03_sube_duzenle.png) | ![Nöbet Dağıtımı](docs/screenshots/05_nobet_dagitimi.png) |

| Büyük Özet, Okul Genel Çarşaf & Ek Ders Puantaj | Modern 3B Partikül Logolu Giriş Ekranı |
| :---: | :---: |
| ![Büyük Özet](docs/screenshots/06_buyuk_ozet.png) | ![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png) |

---

## Öne Çıkan Özellikler

### 1. Modern Arayüz & Meslek Liselerine (MTAL) Özel Planlama Motoru
- **Yenilenen Kontrol Paneli & Görsel Okul Yerleşkesi:** Okul binaları **5 farklı mimari ikon** (*Ana Bina, Yedek Bina, Pansiyon, Atölye, Diğer*) ile görsel yerleşke haritasında çizilir; **Atölye/Derslikler** ve **Nöbet Dağılımı** ekranlarıyla tek merkezden tam senkronize çalışır. Yönetim kartları sade görünüm için varsayılan kapalı gelir ve animasyonla açılır.
- **Full HD, 2K (QHD) ve 4K (UHD) Çözünürlük Uyumu:** Tüm ekranlar, tablolar, modallar ve 3B partikül logolu giriş ekranı yüksek çözünürlüklü monitörlere otomatik ölçeklenir; Gündüz ve Gece temaları desteklenir.
- **100+ Öğretmen Ölçeğinde Otomatik Dağıtım:** Google OR-Tools CP-SAT motoru ile çakışmasız, pencere (boş saat) minimize edilmiş, pedagojik kurallara uygun dağıtım.
- **Şubeye Özel Okutulacak Dersler & Çift Yönlü Rehberlik Senkronizasyonu:** Her şubede okutulacak dersler seçilebilir; Sınıf Rehber Öğretmeni ile *Rehberlik ve Yönlendirme* dersi çift yönlü otomatik senkronize edilir ve uyuşmazlıklarda uyarı verir.
- **Akıllı Ders Atamaları:** Geniş pencere, seviye/alan/bina filtreleri, planlanan ders durum noktaları (`🟢/🟡/🔴`) ve otomatik mükerrer ders tespiti.
- **MEB Atölye / Laboratuvar Grup Kuralları & BEP ≥ 2 Denetimi:** 9. sınıf ve 10–12. sınıf MEB grup ölçeği ile kaynaştırma (BEP ≥ 2) zorunlu bölünme kuralı otomatik hesaplanır ve denetlenir.
- **5 Günlük Değişken Zil Çizelgesi & 12. Sınıf Staj Günleri:** Her gün için 16 saate kadar farklı ders/teneffüs/öğle arası tanımlanabilir; staj günlerine kesinlikle okul dersi konulmaz.

### 2. İnteraktif Düzenleme, Nöbet, Tarayıcıda PDF Önizleme & Güvenli Güncelleme
- **Sürükle-Bırak Program Düzenleyici:** Çakışma kontrollü el ile yerleştirme, blok kilitleme ve çoklu versiyon (Kaydet / Farklı Kaydet / Geri Dön).
- **Öğretmen Nöbet Dağıtımı, Günlük Nöbetçi İdareci & Seçmeli Rotasyon:** Ders programına bağlı otomatik nöbet dağıtımı, her gün için 1–2 sorumlu Müdür Yardımcısı (Nöbetçi İdareci) satırı ve *"Raporlu Yerine Kimi Yazayım?"* yedek öneri aracı.
- **Tarayıcıda Doğrudan PDF Önizleme & Öğretmen İmza Listesi:** Tüm PDF çıktıları yeni sekmede doğrudan önizlenir. Alan/branş filtreli, tek A4 sayfaya otomatik sığan **Öğretmen Toplantı/İmza Listesi (PDF & Excel)** dahildir.
- **Okul Genel Çarşaf, MEB Ek Ders / Puantaj & e-Okul Çıktısı:** Web, A3/A4 Türkçe PDF, Excel ve CSV çıktıları.
- **Tarih Tabanlı Sürümleme (`YY.A.G`) & Otomatik Veri Aktarımı:** Yeni sürüm kurulduğunda eski sürümdeki okul veritabanı (`.mtaldb`) otomatik tespit edilir ve tek tıkla yeni sürüme aktarılır.

---

## Kurulum Adımları

### Windows (10 / 11)
1. Bilgisayarınızda **Python 3.10 veya üzeri** kurulu olmalıdır ([python.org](https://www.python.org/downloads/) — kurulumda **"Add python.exe to PATH"** kutucuğunu işaretleyin).
2. `DM-MTAL-Ders-Dagitim-v26.12.7-Windows.zip` dosyasını sabit bir klasöre çıkartın (örn. `C:\DM-MTAL\`).
3. **`KUR_VE_KISAYOL_OLUSTUR.bat`** dosyasına çift tıklayın *(ilk kurulumda kütüphaneler otomatik indirilir; eski sürüm varsa yedekleme sorulur)*.
4. Sonraki açılışlarda masaüstündeki **DM MTAL Ders Dağıtım** kısayoluna çift tıklamanız yeterlidir.

### Linux (Pardus / Debian / Ubuntu)
1. Gerekli sistem paketini kurun (kurulu değilse):
   ```bash
   sudo apt update && sudo apt install -y python3 python3-venv python3-pip
   ```
2. Arşivi çıkartın ve klasöre girin:
   ```bash
   tar -xzf DM-MTAL-Ders-Dagitim-v26.12.7-Linux-Pardus.tar.gz
   cd DM-MTAL-Linux-Pardus
   ```
3. Masaüstü kısayolu oluşturun:
   ```bash
   bash KISAYOL_OLUSTUR.sh
   ```
4. Programı başlatmak için masaüstü kısayoluna çift tıklayın veya `bash baslat.sh` çalıştırın.

### macOS
1. Bilgisayarınızda **Python 3.9 veya üzeri** kurulu olmalıdır (`python3 --version`).
2. `DM-MTAL-Ders-Dagitim-v26.12.7-macOS.zip` arşivini açın.
3. **`BASLAT.command`** (veya masaüstü kısayolu için **`KISAYOL_OLUSTUR.command`**) dosyasına sağ tıklayıp **Aç** deyin.

---

## İlk Giriş Bilgileri
- Program açıldığında tarayıcıda otomatik olarak `http://127.0.0.1:8000` adresi açılır.
- **Varsayılan Yönetici:** Kullanıcı adı `admin` • Şifre `admin123`
- İlk girişten sonra sol alttaki **Hesap** menüsünden şifrenizi değiştirmeniz önerilir.

---

## Yeni Sürüme Güncelleme (Otomatik Veri Aktarımı)
Yeni bir sürüm yayınlandığında program size **10 gün önceden** bildirim gösterir:
1. Üstteki güncelleme bandındaki **💾 Güncelleme İçin Yedekle** butonuna tıklayın (veya yeni sürüm kurulumunda sorulan yedekleme onayına **Evet** deyin).
2. **[Releases](https://github.com/rhnun/DM-MTAL-DERS-DAGITIM/releases/latest)** sayfasından yeni sürüm paketini indirip açın ve başlatın.
3. Yeni sürüm ilk açılışta eski verilerinizi otomatik algılayarak **"Önceki sürümdeki verileri yeni sürüme aktarmak istiyor musunuz?"** diye soracaktır — **Evet** dediğinizde tüm okul verileriniz ve kullanıcı şifreleriniz tek tıkla aktarılır.

---

## İletişim ve Destek
- **Geliştirici:** Orhan Uzan
- **Telefon / WhatsApp:** +90 544 828 7064
- **E-posta:** orhanuzan@gmail.com
