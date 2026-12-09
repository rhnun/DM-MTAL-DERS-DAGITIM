# DM MTAL Ders Dağıtım (`v26.12.10`)

**Mesleki ve Teknik Anadolu Liseleri (MTAL)** için geliştirilmiş; Türkçe arayüzlü, yapay zekâ / kısıt programlama tabanlı (Google OR-Tools CP-SAT) **Otomatik Haftalık Ders Programı, Atölye/Grup Bölünmesi, Nöbet Rotasyonu, Ortak Sınav Planlayıcı, Ek Ders Puantaj ve e-Okul Aktarım Sistemi**.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(Pardus%2FDebian)%20%7C%20macOS-blue)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v26.12.10-green)
![Dil](https://img.shields.io/badge/Aray%C3%BCz-T%C3%BCrk%C3%A7e-red)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-MTAL-DERS-DAGITIM/releases/latest)** sayfasından indirin:

| İşletim Sistemi | İndirilecek Dosya | Hızlı Başlatma |
| :--- | :--- | :--- |
| **Windows (10 / 11 — Önerilen Kurulum)** | `DM-MTAL-Ders-Dagitim-v26.12.10-Windows-Setup.exe` | Çift tıklayın → **İleri → Kur** *(Python kurulumu gerekmez, `C:\DM-MTAL` altına kurulur)* |
| **Windows (Taşınabilir Arşiv)** | `DM-MTAL-Ders-Dagitim-v26.12.10-Windows.zip` | Arşivi açın → `KUR_VE_KISAYOL_OLUSTUR.bat` veya `BASLAT.bat` çift tıklayın |
| **Linux (Pardus / Debian / Ubuntu)** | `DM-MTAL-Ders-Dagitim-v26.12.10-Linux-Pardus.tar.gz` | Arşivi açın → `bash KISAYOL_OLUSTUR.sh` veya `bash baslat.sh` çalıştırın |
| **macOS (Apple Silicon & Intel)** | `DM-MTAL-Ders-Dagitim-v26.12.10-macOS.zip` | Arşivi açın → `KISAYOL_OLUSTUR.command` veya `BASLAT.command` çalıştırın |

> **Görselli Kullanım Kılavuzu (PDF):** Her paketin içinde ve bu depoda bulunan **[DM_MTAL_Kullanim_Kilavuzu.pdf](DM_MTAL_Kullanim_Kilavuzu.pdf)** dosyasını inceleyebilirsiniz.

---

## Ekran Görüntüleri

### Yenilenen Füme / Antrasit Arayüz & Görsel Okul Yerleşkesi (Dalgalanan Türk Bayraklı Kurum Ana Binası)
![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png)

### Otomatik Ders Dağıtım Motoru (OR-Tools CP-SAT) & İnteraktif Haftalık Program
![Otomatik Dağıtım ve Haftalık Program](docs/screenshots/04_otomatik_dagitim.png)

| Veri Girişleri (Chrome Sekmeli) & Şube Düzenleme | Nöbet Dağıtımı (Nöbetçi İdareci & Seçmeli Rotasyon) |
| :---: | :---: |
| ![Veri Girişleri ve Şube Düzenleme](docs/screenshots/03_sube_duzenle.png) | ![Nöbet Dağıtımı](docs/screenshots/05_nobet_dagitimi.png) |

| Büyük Özet, Okul Genel Çarşaf & Ek Ders Puantaj | Füme / Antrasit 3B Partikül Logolu Giriş Ekranı |
| :---: | :---: |
| ![Büyük Özet](docs/screenshots/06_buyuk_ozet.png) | ![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png) |

| Gelişmiş Planlama İlişkileri & Esnek/Toplu Görevler | Tek Merkezli Chrome Sekmeli PDF & Excel Merkezi |
| :---: | :---: |
| ![İlişkiler ve Görevler](docs/screenshots/07_iliskiler_gorevler.png) | ![PDF ve Excel Merkezi](docs/screenshots/08_pdf_merkezi.png) |

---

## Öne Çıkan Özellikler

### 1. Sade Füme / Antrasit Tasarım & Meslek Liselerine (MTAL) Özel Planlama Motoru
- **Yeni Füme / Antrasit Kurumsal Arayüz & Daraltılabilir Sol Menü:** Göz yormayan nötr gri/füme palet, 9 ana öğeye sadeleştirilmiş daraltılabilir sol menü ve tüm modüllerde yekpare **Google Chrome tarzı sekmeli** ekran düzeni (*Veri Girişleri, İlişkiler & Görevler, Nöbet Dağıtımı, Büyük Özet, PDF & Excel Merkezi*). Full HD, 2K (QHD) ve 4K (UHD) ekranlara otomatik ölçeklenir.
- **Görsel Okul Yerleşkesi & Kurum Ana Binası:** Kurum Ana Binası çağdaş mimari cephe çizimi ve önünde hafifçe dalgalanan Türk Bayrağı ile öne çıkar; diğer 4 bina tipi (*Yedek Bina, Pansiyon, Atölye, Diğer*) sade monokrom çizimlerle **Atölye/Derslikler** ve **Nöbet Dağılımı** ekranlarıyla tek merkezden tam senkronize çalışır.
- **Birleştirilmiş 6 Sekmeli Veri Girişleri Merkezi:** *Programlar, Alanlar, Atölye & Derslik, Ders Havuzu, Şubeler* ve *Öğretmenler* tek sayfada, anlık aramalı tablolar ve satır içi açılır ekleme çekmeceleriyle yönetilir.
- **100+ Öğretmen Ölçeğinde Otomatik Dağıtım:** Google OR-Tools CP-SAT motoru ile çakışmasız, pencere (boş saat) minimize edilmiş, pedagojik kurallara uygun dağıtım.
- **9 Gelişmiş Planlama İlişkisi & Toplu/Esnek Görevler:** *Art arda olmasın, Aynı güne gelmesin, İlk/Son saat olmasın, Öğleden Önce / Öğleden Sonra önceliği, Önce A Dersi Sonra B Dersi (Sıralı İlişki), Bloklar Arasında En Az 1 Gün Boşluk* ve *Eş Zamanlı (Paralel) Ders* kuralları (Aktif/Pasif anahtarlı ve düzenlenebilir). Ayrıca tek seferde **Alan Zümresi toplu ekleme** ve çözücünün uygun boş saate yerleştirdiği **Esnek (Otomatik) Görevler**.
- **Şubeye Özel Okutulacak Dersler, Rehberlik Senkronu & MEB Grup / BEP Denetimi:** Her şubede okutulacak dersler işaretlenebilir; Sınıf Rehber Öğretmeni ile *Rehberlik ve Yönlendirme* dersi çift yönlü senkronize edilir. 9. ve 10–12. sınıf MEB atölye grup ölçeği ile kaynaştırma (`BEP ≥ 2`) zorunlu bölünme kuralı otomatik denetlenir.
- **5 Günlük Değişken Zil Çizelgesi & 12. Sınıf Staj Günleri:** Her gün için 16 saate kadar farklı ders/teneffüs/öğle arası tanımlanabilir; staj günlerine kesinlikle okul dersi konulmaz.

### 2. Yeni Nesil Rapor Sistemi, Ortak Sınav Planlayıcı, Gelişmiş Nöbet & Güvenli Güncelleme
- **Yeni Nesil Modern PDF & Excel Rapor Çizgisi (11 PDF + 7 Excel):** Tüm program, çarşaf, büyük özet, ek ders puantaj, e-Okul, nöbet, sınav ve imza listesi raporları **Füme / Antrasit** kurumsal başlık şeridi, ince kılavuz çizgileri, otomatik satır yüksekliği ölçümü (taşmasız/çakışmasız), yetim imza sayfası önleme ve tam Türkçe büyük harf desteğiyle yenilendi.
- **Ortak Sınav Planlayıcı (Füme Tema Uyumlu A3/A4 PDF & Excel):** 9–12. sınıflar için haftalık ortak sınav takvimi planlama; eşitlenmiş 1. ve 2. hafta başlıkları, temiz beyaz ders hücreleri, yumuşak pastel sınıf düzeyi vurguları, kelime bölünmesini önleyen akıllı PDF sığdırma ve alt köşede çevrimdışı gömülü Türkçe el yazısı başarı dileği.
- **Sürükle-Bırak Program Düzenleyici:** Çakışma kontrollü el ile yerleştirme, blok kilitleme ve çoklu versiyon (Kaydet / Farklı Kaydet / Geri Dön).
- **Öğretmen Nöbet Dağıtımı, Çoklu Görevlendirme, Renk Kodlu Seçici & Geçerlilik Tarihi:** Ders programına bağlı otomatik nöbet dağıtımı, günlük 1–2 sorumlu Müdür Yardımcısı satırı, **aynı görev yerine birden fazla öğretmen atama**, **renk kodlu aramalı nöbetçi seçici** (görev verilmemişler beyaz, 1 görevliler yeşil, 2+ görevliler sarı uyarı; muaf öğretmenler gizlenir), rapor alırken **geçerlilik başlangıç tarihi seçimi** (rotasyonda otomatik +7 gün), Yönetmelik Madde 90 alt notu ve WhatsApp PNG/JPG destekli *"Raporlu-İzinli Yerine Nöbetçi Derse Girsin"*.
- **Tek Merkezli PDF & Excel Merkezi (6 Chrome Sekmesi):** Tüm PDF, Excel ve CSV çıktıları tek merkezde toplandı (*Ders Programı, e-Okul Aktarım, Ek Ders Puantaj, Nöbet Çizelgeleri, Ortak Sınav, Öğretmen Listesi*). Tüm PDF raporları yeni tarayıcı sekmesinde doğrudan önizlenir ve **Sade / Siyah-Beyaz PDF** seçeneği desteklenir.
- **Tarih Tabanlı Sürümleme (`YY.A.G`) & Otomatik Veri Aktarımı:** Yeni sürüm kurulduğunda eski sürümdeki okul veritabanı (`.mtaldb`) otomatik tespit edilir ve tek tıkla yeni sürüme aktarılır.

---

## Kurulum Adımları

### Windows (10 / 11)
#### Yöntem A — Tek Tık Kurulum Sihirbazı (Önerilen, Python Gerekmez)
1. `DM-MTAL-Ders-Dagitim-v26.12.10-Windows-Setup.exe` dosyasını indirin ve çift tıklayın.
2. Türkçe kurulum sihirbazında **İleri → Kur** adımlarını izleyin *(gömülü Python 3.12 ve tüm kütüphaneler `C:\DM-MTAL` klasörüne otomatik kurulur)*.
3. Masaüstündeki **DM MTAL Ders Dağıtım** kısayoluna çift tıklayın — siyah konsol penceresi açılmadan doğrudan tarayıcıda açılır; tarayıcı kapatıldığında arka plandaki sunucu kendiliğinden kapanır.

#### Yöntem B — Taşınabilir ZIP Arşivi
1. Bilgisayarınızda **Python 3.10 veya üzeri** kurulu olmalıdır ([python.org](https://www.python.org/downloads/) — kurulumda **"Add python.exe to PATH"** kutucuğunu işaretleyin).
2. `DM-MTAL-Ders-Dagitim-v26.12.10-Windows.zip` dosyasını sabit bir klasöre çıkartın (örn. `C:\DM-MTAL\`).
3. **`KUR_VE_KISAYOL_OLUSTUR.bat`** dosyasına çift tıklayın.
4. Sonraki açılışlarda masaüstündeki **DM MTAL Ders Dağıtım** kısayoluna çift tıklamanız yeterlidir.

### Linux (Pardus / Debian / Ubuntu)
1. Gerekli sistem paketini kurun (kurulu değilse):
   ```bash
   sudo apt update && sudo apt install -y python3 python3-venv python3-pip
   ```
2. Arşivi çıkartın ve klasöre girin:
   ```bash
   tar -xzf DM-MTAL-Ders-Dagitim-v26.12.10-Linux-Pardus.tar.gz
   cd DM-MTAL-Linux-Pardus
   ```
3. Masaüstü kısayolu oluşturun:
   ```bash
   bash KISAYOL_OLUSTUR.sh
   ```
4. Programı başlatmak için masaüstü kısayoluna çift tıklayın veya `bash baslat.sh` çalıştırın.

### macOS
1. Bilgisayarınızda **Python 3.9 veya üzeri** kurulu olmalıdır (`python3 --version`).
2. `DM-MTAL-Ders-Dagitim-v26.12.10-macOS.zip` arşivini açın.
3. **`BASLAT.command`** (veya masaüstü kısayolu için **`KISAYOL_OLUSTUR.command`**) dosyasına sağ tıklayıp **Aç** deyin.

---

## İlk Giriş Bilgileri
- Program açıldığında tarayıcıda otomatik olarak `http://127.0.0.1:8000` adresi açılır.
- **Varsayılan Yönetici:** Kullanıcı adı `admin` • Şifre `admin123`
- İlk girişten sonra sol alttaki **Hesap** menüsünden şifrenizi değiştirmeniz önerilir.

---

## Yeni Sürüme Güncelleme (Otomatik Veri Aktarımı)
Yeni bir sürüm yayınlandığında program size **10 gün önceden** bildirim gösterir:
1. Üstteki güncelleme bandındaki **Güncelleme İçin Yedekle** butonuna tıklayın (veya yeni sürüm kurulumunda sorulan yedekleme onayına **Evet** deyin).
2. **[Releases](https://github.com/rhnun/DM-MTAL-DERS-DAGITIM/releases/latest)** sayfasından yeni sürüm paketini indirip açın ve başlatın.
3. Yeni sürüm ilk açılışta eski verilerinizi otomatik algılayarak **"Önceki sürümdeki verileri yeni sürüme aktarmak istiyor musunuz?"** diye soracaktır — **Evet** dediğinizde tüm okul verileriniz ve kullanıcı şifreleriniz tek tıkla aktarılır.

---

## İletişim ve Destek
- **Geliştirici:** Orhan Uzan
- **Telefon / WhatsApp:** +90 544 828 7064
- **E-posta:** orhanuzan@gmail.com
