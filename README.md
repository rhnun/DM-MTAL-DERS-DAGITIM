# DM MTAL Ders Dağıtım (`v2.2.1`)

**Mesleki ve Teknik Anadolu Liseleri (MTAL)** için geliştirilmiş; Türkçe arayüzlü, yapay zekâ / kısıt programlama tabanlı (Google OR-Tools CP-SAT) **Otomatik Haftalık Ders Programı, Atölye/Grup Bölünmesi, Nöbet Rotasyonu, Ek Ders Puantaj ve e-Okul Aktarım Sistemi**.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(Pardus%2FDebian)%20%7C%20macOS-blue)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v2.2.1-green)
![Dil](https://img.shields.io/badge/Aray%C3%BCz-T%C3%BCrk%C3%A7e-red)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-DERS-PLANLAYICI/releases/latest)** sayfasından indirin:

| İşletim Sistemi | İndirilecek Dosya | Hızlı Başlatma |
| :--- | :--- | :--- |
| **Windows (10 / 11)** | `DM-MTAL-Ders-Dagitim-v2.2.1-Windows.zip` | Arşivi açın → `KUR_VE_KISAYOL_OLUSTUR.bat` veya `BASLAT.bat` çift tıklayın |
| **Linux (Pardus / Debian / Ubuntu)** | `DM-MTAL-Ders-Dagitim-v2.2.1-Linux-Pardus.tar.gz` | Arşivi açın → `bash KISAYOL_OLUSTUR.sh` veya `bash baslat.sh` çalıştırın |
| **macOS (Apple Silicon & Intel)** | `DM-MTAL-Ders-Dagitim-v2.2.1-macOS.zip` | Arşivi açın → `KISAYOL_OLUSTUR.command` veya `BASLAT.command` çalıştırın |

> **Görselli Kullanım Kılavuzu (PDF):** Her paketin içinde ve bu depoda bulunan **[DM_MTAL_Kullanim_Kilavuzu.pdf](DM_MTAL_Kullanim_Kilavuzu.pdf)** dosyasını inceleyebilirsiniz.

---

## Ekran Görüntüleri

### Kontrol Paneli (Okul Ayarları, 5 Günlük Zil Çizelgesi, Toplu Excel & Yedekleme)
![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png)

### Otomatik Ders Dağıtım Motoru (OR-Tools CP-SAT) & İnteraktif Haftalık Program
![Otomatik Dağıtım ve Haftalık Program](docs/screenshots/04_otomatik_dagitim.png)

| Şube Düzenleme (MEB Grup, BEP & Zaman Tablosu) | Ders Programına Bağlı Nöbet Dağıtımı & Rotasyon |
| :---: | :---: |
| ![Şube Düzenleme](docs/screenshots/03_sube_duzenle.png) | ![Nöbet Dağıtımı](docs/screenshots/05_nobet_dagitimi.png) |

| Büyük Özet, Okul Genel Çarşaf & Ek Ders Puantaj | Güvenli Giriş Ekranı |
| :---: | :---: |
| ![Büyük Özet](docs/screenshots/06_buyuk_ozet.png) | ![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png) |

---

## Öne Çıkan Özellikler

### 1. Meslek Liselerine (MTAL) Özel Planlama Motoru
- **100+ Öğretmen Ölçeğinde Otomatik Dağıtım:** Google OR-Tools CP-SAT motoru ile çakışmasız, pencere (boş saat) minimize edilmiş, pedagojik kurallara uygun dağıtım.
- **MEB Atölye / Laboratuvar Grup Kuralları:**
  - **9. Sınıf:** 10–20 öğrenci → 1 grup, 21–30 → 2 grup, 31+ → 3 grup.
  - **10, 11, 12. Sınıf:** 8–16 öğrenci → 1 grup, 17–24 → 2 grup, 25–32 → 3 grup, 33+ → 4 grup.
  - **Kaynaştırma (BEP) Kuralı:** 1'den fazla (≥ 2) BEP raporlu öğrencisi bulunan şubelerin atölye/laboratuvar dersleri sınıf mevcuduna bakılmaksızın otomatik bölünür; en az 2 farklı öğretmen ve 2 farklı fiziki ortam zorunlu kılınır.
- **5 Günlük Değişken Zil Çizelgesi:** Haftanın her günü için farklı ders saati sayısı (16 saate kadar), farklı ders/teneffüs süreleri ve öğle arası tanımlanabilir.
- **12. Sınıf İşletmede Beceri Eğitimi (Staj):** Staj günlerine kesinlikle ders konulmaz; PDF ve çarşaf programlarda otomatik işaretlenir.

### 2. İnteraktif Düzenleme, Nöbet, Raporlama & Güvenli Güncelleme
- **Sürükle-Bırak Program Düzenleyici:** Çakışma kontrollü el ile yerleştirme, blok kilitleme ve çoklu versiyon (Kaydet / Farklı Kaydet / Geri Dön).
- **Öğretmen Nöbet Dağıtımı & Seçmeli Rotasyon:** Ders programına bağlı otomatik nöbet dağıtımı ve *"Raporlu Yerine Kimi Yazayım?"* yedek öneri aracı.
- **Okul Genel Çarşaf, MEB Ek Ders / Puantaj & e-Okul Çıktısı:** Web, A3/A4 Türkçe PDF, Excel ve CSV çıktıları.
- **Akıllı Sürüm Yükseltme & Otomatik Veri Aktarımı:** Yeni sürüm kurulduğunda eski sürümdeki okul veritabanı (`.mtaldb`) otomatik tespit edilir ve tek tıkla yeni sürüme aktarılır.
- **Tek Dosya Veritabanı Yedekleme (`.mtaldb`) ve Excel / CSV Toplu İçe Aktarım.**

---

## Kurulum Adımları

### Windows (10 / 11)
1. Bilgisayarınızda **Python 3.10 veya üzeri** kurulu olmalıdır ([python.org](https://www.python.org/downloads/) — kurulumda **"Add python.exe to PATH"** kutucuğunu işaretleyin).
2. `DM-MTAL-Ders-Dagitim-v2.2.1-Windows.zip` dosyasını sabit bir klasöre çıkartın (örn. `C:\DM-MTAL\`).
3. **`KUR_VE_KISAYOL_OLUSTUR.bat`** dosyasına çift tıklayın *(ilk kurulumda kütüphaneler otomatik indirilir; eski sürüm varsa yedekleme sorulur)*.
4. Sonraki açılışlarda masaüstündeki **DM MTAL Ders Dağıtım** kısayoluna çift tıklamanız yeterlidir.

### Linux (Pardus / Debian / Ubuntu)
1. Gerekli sistem paketini kurun (kurulu değilse):
   ```bash
   sudo apt update && sudo apt install -y python3 python3-venv python3-pip
   ```
2. Arşivi çıkartın ve klasöre girin:
   ```bash
   tar -xzf DM-MTAL-Ders-Dagitim-v2.2.1-Linux-Pardus.tar.gz
   cd DM-MTAL-Linux-Pardus
   ```
3. Masaüstü kısayolu oluşturun:
   ```bash
   bash KISAYOL_OLUSTUR.sh
   ```
4. Programı başlatmak için masaüstü kısayoluna çift tıklayın veya `bash baslat.sh` çalıştırın.

### macOS
1. Bilgisayarınızda **Python 3.9 veya üzeri** kurulu olmalıdır (`python3 --version`).
2. `DM-MTAL-Ders-Dagitim-v2.2.1-macOS.zip` arşivini açın.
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
2. **[Releases](https://github.com/rhnun/DM-DERS-PLANLAYICI/releases/latest)** sayfasından yeni sürüm paketini indirip açın ve başlatın.
3. Yeni sürüm ilk açılışta eski verilerinizi otomatik algılayarak **"Önceki sürümdeki verileri yeni sürüme aktarmak istiyor musunuz?"** diye soracaktır — **Evet** dediğinizde tüm okul verileriniz ve kullanıcı şifreleriniz tek tıkla aktarılır.

---

## İletişim ve Destek
- **Geliştirici:** Orhan Uzan
- **Telefon / WhatsApp:** +90 544 828 7064
- **E-posta:** orhanuzan@gmail.com
