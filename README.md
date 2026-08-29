# AeroOpt — Uçak İçi Sistem Yerleştirme Optimizasyonu

AeroOpt, uçak gövdesi içindeki bileşenlerin (motor, batarya, aviyonik, yakıt tankları, koltuklar vb.) uygun konumlarını belirlemek amacıyla geliştirilmiş bir **bitirme projesidir**. Projede evrimsel ve sürü tabanlı optimizasyon algoritmaları kullanılarak birden fazla mühendislik hedefi aynı anda ele alınır.

Sistem; **ağırlık merkezi (CG) dengesi**, fiziksel kısıtlamalar (**çakışma ve gövdeden taşma**), **sıcaklık güvenliği**, **titreşim güvenliği** ve **yakıt tüketimine bağlı CG değişimi** gibi kriterleri birlikte değerlendirir. Sonuçlar hem terminal üzerinden detaylı analiz çıktılarıyla hem de tarayıcı tabanlı interaktif 3D görselleştirme ile sunulur.

> **Not:** Bu depo, ortak geliştirilen bitirme projesinin Yusuf Eren Aykurt'un GitHub profilinde sergilenen kopyasıdır.  
> Orijinal ortak çalışma deposu: <https://github.com/ismailcolakk13/aeroOpt>

## Proje Ekibi

- İsmail Çolak
- Mehmet Can Çalışkan
- Yusuf Eren Aykurt

---

## İçindekiler

1. [Proje Hakkında](#proje-hakkında)
2. [Özellikler](#özellikler)
3. [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
4. [Sistem Gereksinimleri](#sistem-gereksinimleri)
5. [Kurulum](#kurulum)
6. [Çalıştırma](#çalıştırma)
   - [Terminal (CLI) Modu](#terminal-cli-modu)
   - [Web Arayüzü](#web-arayüzü)
7. [Proje Yapısı](#proje-yapısı)
8. [Algoritmalar](#algoritmalar)
9. [Fitness Fonksiyonu ve Ceza Sistemi](#fitness-fonksiyonu-ve-ceza-sistemi)
10. [Mühendislik Analizi](#mühendislik-analizi)
11. [Test Paketi](#test-paketi)
12. [Konfigürasyon ve Parametreler](#konfigürasyon-ve-parametreler)
13. [Bilinen Kısıtlamalar](#bilinen-kısıtlamalar)
14. [API Referansı](#api-referansı)
15. [Lisans](#lisans)

---

## Proje Hakkında

Bu proje, bir uçağın gövde içi sistem yerleştirme problemini **çok amaçlı bir optimizasyon problemi** olarak ele alır. Gerçek bir uçak tasarım sürecinde; motor, batarya, aviyonik kutular, yakıt tankları, koltuklar ve diğer bileşenlerin gövde içine yerleştirilmesi uçuş güvenliği, yapısal bütünlük ve performans açısından kritik bir mühendislik kararıdır.

Problem kapsamında:

- Her bileşen belirli bir bölgeye (burun, gövde, kuyruk, tavan, taban) yerleştirilebilir.
- Bazı bileşenler sabit konumdadır ve yerinden oynatılamaz (örneğin motor ve pilot koltukları).
- Bileşenler birbirleriyle çakışmamalı ve gövde dışına taşmamalıdır.
- Isıya ve titreşime hassas parçalar motordan yeterince uzak olmalıdır.
- Ağırlık merkezi (CG) belirlenen hedef aralıkta kalmalıdır.
- Yakıt tüketildikçe oluşan CG kayması (drift) mümkün olduğunca düşük tutulmalıdır.

Cessna 172 tipi bir hafif uçak referans alınarak varsayılan bileşen seti oluşturulmuştur. Bununla birlikte kullanıcı kendi bileşenlerini ve gövde parametrelerini de tanımlayabilir.

---

## Özellikler

- Dört farklı optimizasyon yaklaşımı:
  - Genetik Algoritma (GA)
  - Parçacık Sürüsü Optimizasyonu (PSO)
  - NSGA-II
  - Hibrit NSGA-II + PSO
- Terminal tabanlı interaktif kullanım (`main.py`)
- FastAPI tabanlı web arayüzü
- İnteraktif Plotly 3D görselleştirme
- Uçak gövdesi, bölgeler, bileşenler ve CG konumunun görselleştirilmesi
- CG sapması ve yakıt tüketimine bağlı CG drift analizi
- Sıcaklık ve titreşim güvenlik kontrolleri
- Hazır Cessna 172 preset konfigürasyonu
- Otomatik test paketi
- Her algoritma için çoklu çalıştırma ve CSV sonuç çıktısı
- Farklı yakıt doluluk seviyelerinde CG hesabı

---

## Proje Görselleri

### Web Arayüzü

Kullanıcılar uçak geometrisini, bileşenleri, mühendislik kısıtlarını ve optimizasyon parametrelerini web arayüzü üzerinden yapılandırabilir.

![AeroOpt Web Interface](docs/screenshots/web-interface.png)

### Optimizasyon Sonuçları

Optimizasyon tamamlandığında fitness skoru, ağırlık merkezi, yakıt kaynaklı CG kayması, sıcaklık ve titreşim güvenliği gibi mühendislik çıktıları raporlanır.

![AeroOpt Optimization Results](docs/screenshots/optimization-results.png)

### 3D Uçak Yerleşim Görselleştirmesi

Optimizasyon sonucunda elde edilen bileşen yerleşimi ve hesaplanan ağırlık merkezi interaktif 3D model üzerinde incelenebilir.

![AeroOpt 3D Visualization](docs/screenshots/3d-visualization.png)

---
## Kullanılan Teknolojiler

- **Python**
- **FastAPI**
- **Uvicorn**
- **NumPy**
- **Matplotlib**
- **Plotly**
- **HTML**
- **CSS**
- **JavaScript**

---

## Sistem Gereksinimleri

- **Python 3.9 veya üzeri** (Python 3.10+ tavsiye edilir)
- **pip**
- Modern bir web tarayıcısı (Chrome, Firefox veya Edge)
- Windows, macOS veya Linux

---

## Kurulum

### 1. Projeyi klonlayın

```bash
git clone https://github.com/yusuferenaykurtt/aeroOpt.git
cd aeroOpt
```

Alternatif olarak GitHub üzerinden ZIP dosyasını indirip arşivi bir klasöre çıkarabilirsiniz.

### 2. Sanal ortam oluşturun

Sanal ortam kullanımı zorunlu değildir ancak proje bağımlılıklarını sistem paketlerinden ayırdığı için tavsiye edilir.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

Sanal ortam aktif olduğunda terminal satırının başında `(.venv)` ifadesini görürsünüz.

### 3. Bağımlılıkları yükleyin

```bash
pip install -r requirements.txt
```

Bu komut proje için gerekli Python paketlerini kurar.

---

## Çalıştırma

Proje iki farklı şekilde kullanılabilir:

1. Terminal (CLI) üzerinden
2. Web arayüzü üzerinden

### Terminal (CLI) Modu

Varsayılan Cessna 172 bileşen setiyle simülasyonu başlatmak için:

```bash
python main.py
```

Çalıştırıldığında kullanıcıdan algoritma seçmesi istenir:

```text
[Pilot] Bu simülasyon için pilot kilosu: 92.3 kg

--- SİMÜLASYON BAŞLATILIYOR ---

Lütfen çalıştırmak istediğiniz algoritmayı seçin:

1 - Genetik Algoritma (GA)
2 - Parçacık Sürüsü Optimizasyonu (PSO)
3 - NSGA-II (Çok Amaçlı Optimizasyon)
4 - Karma (Hybrid) NSGA-II + PSO

Seçiminiz (1/2/3/4):
```

Algoritma tamamlandığında:

1. Terminalde detaylı mühendislik analizi gösterilir.
2. CG sapması, yakıt drift'i, sıcaklık ve titreşim profilleri raporlanır.
3. 3D Plotly görselleştirmesi tarayıcıda açılır.

3D görselleştirmeyi devre dışı bırakmak için:

```bash
NO_VIZ=1 python main.py
```

> Windows ortamında çevre değişkeni tanımlama yöntemi kullanılan terminale göre farklılık gösterebilir.

### Web Arayüzü

Web sunucusunu başlatmak için:

```bash
python app.py
```

veya:

```bash
uvicorn app:app --reload
```

Ardından tarayıcınızda şu adresi açın:

```text
http://localhost:8000
```

Web arayüzünde:

- Gövde uzunluğu, çapı ve hedef CG aralığı ayarlanabilir.
- Yakıt kapasitesi, sıcaklık ve titreşim limitleri değiştirilebilir.
- Hazır Cessna 172 preset'i kullanılabilir.
- Kullanıcı kendi bileşen listesini oluşturabilir.
- Bileşenlerin ağırlığı, boyutu, bölgesi ve hassasiyet bilgileri düzenlenebilir.
- Algoritma, popülasyon büyüklüğü ve nesil sayısı seçilebilir.
- Optimizasyon doğrudan arayüzden başlatılabilir.
- Sonuçlar kartlar ve interaktif 3D model üzerinden incelenebilir.

---

## Proje Yapısı

```text
aeroOpt/
│
├── app.py                       # FastAPI web sunucusu
├── main.py                      # Terminal tabanlı çalıştırma noktası
├── requirements.txt             # Python bağımlılıkları
├── test_suite.py                # Otomatik test paketi
│
├── algoritmalar/                # Optimizasyon algoritmaları
│   ├── __init__.py
│   ├── ga.py                    # Genetik Algoritma
│   ├── pso.py                   # Parçacık Sürüsü Optimizasyonu
│   ├── nsga2.py                 # NSGA-II
│   └── nsga2_pso_hybrid.py      # Hibrit NSGA-II + PSO
│
├── modeller/                    # Veri modelleri
│   ├── __init__.py
│   ├── aircraft.py              # Uçak gövde modeli
│   └── komponent.py             # Bileşen veri sınıfı
│
├── yardimcilar/                 # Yardımcı fonksiyonlar
│   ├── __init__.py
│   ├── yardimciFonksiyonlar.py  # Fitness, çakışma ve bölge kontrolleri
│   ├── gorsellestirici.py       # Plotly 3D görselleştirme
│   └── yerlesimAnaliz.py        # Mühendislik analizi
│
└── static/                      # Web arayüzü
    ├── index.html
    ├── style.css
    └── script.js
```

---

## Algoritmalar

Projede dört farklı optimizasyon algoritması uygulanmıştır. Algoritmalar aynı temel değerlendirme yapısını kullanır ancak çözüm uzayında arama yöntemleri farklıdır.

### 1. Genetik Algoritma (GA)

Klasik evrimsel optimizasyon yaklaşımıdır. Bir popülasyon oluşturulur ve her nesilde daha başarılı bireylerin özellikleri çaprazlama ve mutasyon ile sonraki nesillere aktarılır.

- Turnuva seçimi (`k=3`)
- Elitizm: en iyi %20 doğrudan sonraki nesle aktarılır
- Adaptif mutasyon:
  - erken nesillerde daha geniş keşif (`0.3`)
  - ilerleyen nesillerde daha hassas arama (`0.1`)

### 2. Parçacık Sürüsü Optimizasyonu (PSO)

Her parçacık kendi en iyi konumuna (`pbest`) ve sürünün global en iyi konumuna (`gbest`) göre hareket eder.

- Adaptif atalet katsayısı: `0.9` → `0.4`
- Sıkışma durumunda sürünün en kötü %30'u yeniden başlatılır
- Maksimum hız: her eksende `20 cm/nesil`

### 3. NSGA-II

İki hedef eş zamanlı olarak minimize edilir:

1. Ceza puanı
2. CG hatası

Non-dominated sıralama ve crowding distance kullanılarak Pareto frontu oluşturulur. Son çözüm, normalize edilmiş ideal noktaya yakınlığa göre belirlenir.

### 4. Hibrit NSGA-II + PSO

NSGA-II'nin çok amaçlı sıralama mekanizmasını PSO'nun hız tabanlı arama yöntemiyle birleştirir. Ayrıca GA tabanlı çaprazlama ve mutasyon operatörleri kullanılır.

- Global non-dominated arşiv (maksimum 200 çözüm)
- PSO lider çözüm yönlendirmesi
- Her nesilde GA tabanlı çözüm enjeksiyonu
- Sıkışma durumunda yeniden başlatma ve artırılmış mutasyon

Mevcut proje tasarımında hibrit yaklaşım, diğer algoritmalara kıyasla genel olarak daha kararlı ve yüksek kaliteli sonuçlar üretmektedir.

---

## Fitness Fonksiyonu ve Ceza Sistemi

Her bileşen yerleşimi çeşitli mühendislik kriterlerine göre puanlanır.

### Ceza Kalemleri

| Kriter | Ceza Miktarı | Açıklama |
|---|---:|---|
| Bileşen çakışması | `-10.000 / çift` | İki parçanın kutu geometrileri üst üste geldiğinde |
| Gövdeden taşma | `-5.000 / parça` | Gövde sınırlarının dışına çıkan parçalar |
| Titreşim ihlali | `-(ihlal²) × 50` | Motora fazla yakın hassas parçalar |
| Sıcaklık ihlali | `-(ihlal²) × 60` | Motora fazla yakın ısıya hassas parçalar |
| Bölge ihlali | `-100 / cm` | Tanımlı bölge dışına çıkan parçalar |
| CG sapması | `-1000 × ortalama hata` | Beş yakıt seviyesi üzerinden ortalama |
| Yakıt tankı drift | `-(sapma²) × 25` | Tankın CG hedef merkezinden uzaklığı |

### Ödül Kalemleri

| Kriter | Ödül Miktarı | Açıklama |
|---|---:|---|
| Aviyonik yakınlığı | `+2 / cm` (maks. 100) | Aviyonik 1 ve 2'nin birbirine yakınlığı |
| Batarya merkeziliği | `+1.5 / cm` (maks. 150) | Ana bataryanın uçak merkezine yakınlığı |
| Ekstra güvenlik marjı | `+1 / cm` (maks. 50) | Hassas parçaların limitin ötesinde güvenli uzaklığı |
| Yakıt tankı simetrisi | `+10 / cm` (maks. 150) | Sol ve sağ tankın simetrik yerleşimi |

---

## Mühendislik Analizi

Simülasyon sonuçlarında aşağıdaki kontroller raporlanır:

### CG Hedef Kontrolü

Hesaplanan ağırlık merkezi koordinatlarının hedef aralığa uzaklığı değerlendirilir.

- `2 cm` altı sapma: çok iyi
- `15 cm` altı sapma: kabul edilebilir

### Yakıt Tankı Etkisi

Yakıt tanklarının hedef CG merkezine uzaklığı değerlendirilir. Tankların merkezden uzak olması, yakıt tüketimi sırasında uçak dengesini olumsuz etkileyebilir.

### Fiziksel İhlal

Bileşen çakışmaları ve gövde dışına taşmalar kontrol edilir.

### Sıcaklık Profili

Isıya hassas bileşenlerin motora olan uzaklığı sıcaklık güvenlik limitiyle karşılaştırılır.

### Titreşim Profili

Titreşime hassas bileşenlerin motora olan uzaklığı değerlendirilir.

### Denge Analizi (CG Drift)

Yakıt tankları dolu ve boşken CG'nin X eksenindeki değişimi hesaplanır.

- `2 cm` altı: mükemmel
- `5 cm` üzeri: kritik

---

## Test Paketi

Dört algoritmayı istatistiksel olarak karşılaştırmak için:

```bash
python test_suite.py
```

Test paketi:

1. GA, PSO, NSGA-II ve hibrit algoritmayı 10'ar kez çalıştırır.
2. Her çalıştırmada skor ve tasarım durumunu kaydeder.
3. Sıcaklık ve titreşim risklerini raporlar.
4. Sonuçları `test_results.csv` ve `test_results.txt` dosyalarına yazar.
5. Terminalde algoritma bazında özet tablo gösterir.

Test sırasında 3D görselleştirme otomatik olarak devre dışı bırakılır (`NO_VIZ=1`).

> Test süresi uzun olabilir. 4 algoritma × 10 çalıştırma × 50 nesil × 100 birey yaklaşık 200.000 fitness değerlendirmesi anlamına gelir.

---

## Konfigürasyon ve Parametreler

### Gövde Parametreleri

| Parametre | Varsayılan | Açıklama |
|---|---:|---|
| Gövde Uzunluğu | 300 cm | Burundan kuyruğa toplam uzunluk |
| Gövde Çapı | 60 cm | Gövdenin en geniş noktasındaki dış çap |
| Hedef CG X (Min/Max) | 90-110 cm | Kabul edilen X aralığı |
| Hedef CG Y | 0 cm | Simetri ekseni |
| Hedef CG Z | 0 cm | Orta yükseklik |
| Maks. Yakıt Ağırlığı | 50 kg | Tam depodaki toplam yakıt kütlesi |
| Sıcaklık Limiti | 30 cm | Isıya hassas parçaların motora minimum uzaklığı |
| Titreşim Limiti | 50 cm | Titreşime hassas parçaların motora minimum uzaklığı |

### Algoritma Parametreleri

| Parametre | Varsayılan | Açıklama |
|---|---:|---|
| Popülasyon Büyüklüğü | 100 | Her nesildeki birey sayısı |
| Nesil Sayısı | 50 | Algoritmanın çalışacağı nesil sayısı |

Popülasyon büyüklüğünü ve nesil sayısını artırmak çözüm kalitesini iyileştirebilir ancak işlem süresini uzatır.

### Bileşen Parametreleri

Her bileşen için:

- **ID:** Benzersiz tanımlayıcı
- **Ağırlık:** kg cinsinden kütle
- **Boyut:** `(X, Y, Z)` formatında cm cinsinden dış boyutlar
- **İzin Verilen Bölgeler:** `BURUN`, `GOVDE`, `KUYRUK`, `TAVAN`, `TABAN`
- **Sabit Pozisyon:** Kilitli bileşenler için `(X, Y, Z)` koordinatı
- **Kilitli:** Bileşenin hareket ettirilip ettirilemeyeceği
- **Titreşim Hassasiyeti:** Motordan uzak tutulması gereken bileşen
- **Sıcaklık Hassasiyeti:** Motor ısısına karşı korunması gereken bileşen

### Gövde Bölgeleri

| Bölge | X Aralığı | Z Aralığı | Tipik Parçalar |
|---|---:|---|---|
| BURUN | 0-45 cm | Tam daire | Motor, kamera |
| GOVDE | 45-255 cm | Tam daire | Batarya, koltuklar, bagaj, yakıt tankları |
| KUYRUK | 255-300 cm | Tam daire | Servo |
| TAVAN | 45-255 cm | Üst yarı (`z > 0`) | Aviyonikler |
| TABAN | 45-255 cm | Alt yarı (`z < 0`) | Ağır bileşenler |

---

## Bilinen Kısıtlamalar

- Gövde geometrisi basitleştirilmiş silindirik + konik bir model kullanır. Kanat geçiş bölgeleri ve kapı açıklıkları gibi gerçek uçak gövdesi detayları modellenmemiştir.
- Yakıt tankları kanat içinde konumlanmasına rağmen mevcut modelde gövde AABB sınırları kapsamında değerlendirilir. Bu nedenle yakıt tankları ile gövde bileşenleri arasındaki bazı çakışma kontrolleri bilinçli olarak devre dışı bırakılmıştır.
- Kilitli parçalar arasındaki bazı örtüşmeler fiziksel model gereği muaf tutulmuştur.
- Pilot ağırlığı her çalıştırmada `80-100 kg` arasında rastgele belirlenir. Bu durum farklı pilot ağırlıklarının denge üzerindeki etkisini simüle eder ancak sonuçların tamamen deterministik olmasını engeller.
- Web arayüzü aynı anda birden fazla simülasyon çalıştırmayı desteklemez.

---

## API Referansı

Web sunucusu iki ana endpoint sağlar.

### `POST /api/run-simulation`

Simülasyon parametrelerini JSON olarak alır, seçilen algoritmayı çalıştırır ve sonuçları döndürür.

İstek içeriğinde:

- Gövde parametreleri
- Bileşen listesi
- Algoritma seçimi
- Solver ayarları

bulunur.

### `GET /api/get-3d-view`

Son çalıştırılan simülasyonun 3D Plotly görselleştirmesini tam sayfa HTML olarak döndürür.

Henüz bir simülasyon çalıştırılmadıysa `404` döndürür.

---

## Lisans

Bu proje bir bitirme projesi kapsamında geliştirilmiştir.

Akademik amaçlı kullanım için kaynak gösterilmesi tavsiye edilir. Yeniden kullanım veya dağıtım yapılmadan önce proje ekibinin hakları ve mevcut lisans koşulları dikkate alınmalıdır.

---

## Proje Ekibi

Bu çalışma aşağıdaki ekip üyeleri tarafından ortak olarak geliştirilmiştir:

- **İsmail Çolak**
- **Mehmet Can Çalışkan**
- **Yusuf Eren Aykurt**

Orijinal ortak çalışma deposu: <https://github.com/ismailcolakk13/aeroOpt>
