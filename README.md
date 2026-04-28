# Mars Rover Üzerinde Edge Computing Destekli Kestirimci Bakım Sistemi

**Edge AI · IoT · Gömülü Sistemler · Kestirimci Bakım · Gerçek Zamanlı Haberleşme**

Bu proje, Mars Rover benzeri otonom kara araçlarında sensör verilerini yerel olarak işleyerek arıza belirtilerini erken tespit etmeyi amaçlayan bir Edge AI ve kestirimci bakım sistemidir. Sistem; sensörlerden gelen verileri Python tabanlı servislerle işler, yapay zeka modeliyle anomali analizi yapar ve kullanıcıya gerçek zamanlı izleme imkânı sunar.

---

## Problemin Tanımı

Mars Rover ve benzeri otonom sistemlerde arıza tespiti kritik bir konudur. Özellikle bağlantının zayıf olduğu, gecikmenin yüksek olduğu veya buluta erişimin her zaman mümkün olmadığı ortamlarda sistemin yerel olarak karar verebilmesi gerekir.

Bu projede ele alınan temel problemler:

- Sensörlerden gelen verilerin gerçek zamanlı takip edilmesi
- Arıza oluşmadan önce belirtilerin fark edilmesi
- Bulut bağlantısına bağımlı kalmadan yerel karar alınması
- Motor, sensör ve çevresel veriler üzerinden sistem durumunun analiz edilmesi
- Otonom sistemlerde güvenli çalışma mantığının desteklenmesi

---

## Çözüm Yaklaşımı

Projede sensörlerden alınan veriler edge cihaz tarafında işlenir. Böylece sistem, verileri önce buluta göndermek zorunda kalmadan yerel olarak analiz yapabilir.

Kullanılan temel yaklaşım:

- Edge Computing ile yerel veri işleme
- Yapay zeka modeliyle anomali/kestirimci bakım analizi
- Python tabanlı server yapısı
- WebSocket/API tabanlı gerçek zamanlı haberleşme
- Sensör verilerine göre sistem durumunun değerlendirilmesi
- Rover hareket ve kontrol komutlarının server tarafında yönetilmesi

Bu yapı sayesinde sistem, olası arıza durumlarını daha erken fark edebilir ve gerekli durumlarda güvenli çalışma mantığını destekleyebilir.

---

## Sistem Mimarisi

Genel sistem mimarisi aşağıdaki akış üzerine kurulmuştur:

```text
Sensörler
   |
   v
Arduino Nano / Gömülü Kart
   |
USB Serial / Veri Aktarımı
   |
   v
Raspberry Pi / Edge Device
   |
   |-- Python Server
   |-- FastAPI / WebSocket Haberleşmesi
   |-- Yapay Zeka Modeli
   |-- Sensör Verisi İşleme
   |-- Rover Kontrol Mantığı
   |
   v
Kullanıcı Arayüzü / Dashboard
```

Bu mimaride sensör verileri önce yerel cihaz üzerinde toplanır. Ardından Python servisleri üzerinden işlenerek hem yapay zeka modeline aktarılır hem de kullanıcı arayüzüne gönderilir.

---

## Donanım Bileşenleri

Projede kullanılan başlıca donanım bileşenleri:

- Raspberry Pi / Edge cihaz
- Arduino Nano
- BTS7960 motor sürücü
- DHT11 sıcaklık ve nem sensörü
- GY-271 manyetik alan sensörü
- Motor kontrol devreleri
- Sensör bağlantı modülleri

---

## Yapay Zeka ve Kestirimci Bakım

Projede kestirimci bakım yaklaşımı için sensör verileri üzerinden modelleme yapılmıştır. Model, sistemin çalışma davranışını analiz ederek normal dışı durumları ayırt etmeye yardımcı olur.

Kullanılan veri kaynakları:

- Sensör verileri
- Motor durumu
- Sıcaklık ve çevresel değerler
- Hareket ve titreşim bilgileri
- Sistem çalışma verileri

Model dosyaları ve ölçekleme dosyaları proje içerisinde yer almaktadır:

```text
model.pkl
scaler.pkl
sensor_data.csv
tugba_icin_veri.csv
```

---

## Kullanıcı Arayüzü ve Haberleşme

Sistemde gerçek zamanlı veri aktarımı için WebSocket/API tabanlı bir iletişim yapısı hedeflenmiştir. Bu yapı sayesinde sensörlerden gelen veriler anlık olarak takip edilebilir ve rover kontrol komutları server üzerinden yönetilebilir.

Arayüz ve haberleşme tarafında hedeflenen özellikler:

- Canlı telemetri takibi
- Sensör verilerinin görüntülenmesi
- Rover hareket komutlarının gönderilmesi
- Anomali durumlarının kullanıcıya aktarılması
- Server üzerinden gerçek zamanlı veri akışı
- Edge cihaz ile kullanıcı arayüzü arasında iletişim

---

## Projedeki Katkım

Bu projede haberleşme altyapısı, Python tabanlı server yapısı, sensör verilerinin aktarımı ve edge cihaz tarafındaki veri akışının düzenlenmesi üzerine çalışılmıştır. Ayrıca WebSocket/API mantığıyla gerçek zamanlı veri iletişimi, rover kontrol komutlarının server tarafında yönetilmesi ve yapay zeka modelinden gelen çıktıların sistem akışına dahil edilmesi süreçlerine katkı sağlanmıştır.

Çalışılan başlıca noktalar:

- Sensörlerden gelen verilerin Python servisleriyle alınması
- Server tarafında veri akışının düzenlenmesi
- WebSocket/API mantığıyla gerçek zamanlı iletişim yapısının kurulması
- Rover kontrol ve hareket komutlarının server tarafında yönetilmesi
- Edge cihaz üzerinde çalışan servislerin organize edilmesi
- Yapay zeka modelinden gelen çıktıların sistem akışına dahil edilmesi

---

## Proje Dosya Yapısı

```text
mars-rover-edge-ai/
│
├── docs/
│   ├── Sunum.pptx
│   └── NesnelerinInterneti.pdf
│
├── ai_bridge.py
├── api_server.py
├── bts7960.py
├── client.py
├── controlServer.py
├── dht11Test.py
├── gy271Test.py
├── manuel_test.py
├── model_egitimi.py
├── motorFull.py
├── rover_motion_server.py
├── sensorFull.py
├── serialNano.py
├── server.py
├── tahmin_motoru.py
├── titresimTest.py
├── webSocket.py
├── ws_chat_sensor.py
│
├── model.pkl
├── scaler.pkl
├── sensor_data.csv
├── tugba_icin_veri.csv
│
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```

---

## Kullanılan Teknolojiler

### Backend & Haberleşme

- Python
- FastAPI
- WebSocket
- Serial haberleşme
- Server tabanlı veri akışı

### Yapay Zeka & Veri İşleme

- Scikit-learn
- Pandas
- NumPy
- Pickle model dosyaları

### Gömülü Sistem & IoT

- Arduino Nano
- Raspberry Pi / Edge cihaz
- Sensör modülleri
- Motor kontrol yapısı

### Arayüz

- JavaScript
- React.js
- Web tabanlı dashboard yaklaşımı

---

## Kurulum ve Çalıştırma

Projeyi klonlayın:

```bash
git clone https://github.com/elifsuperisan/mars-rover-edge-ai.git
cd mars-rover-edge-ai
```

Python tarafında gerekli kütüphaneleri kurmak için örnek komut:

```bash
pip install fastapi uvicorn pandas numpy scikit-learn
```

API sunucusunu çalıştırmak için:

```bash
python api_server.py
```

WebSocket veya kontrol sunucusu için ilgili Python dosyaları ayrı ayrı çalıştırılabilir:

```bash
python webSocket.py
python controlServer.py
python rover_motion_server.py
```

---

## Dokümantasyon

Proje sunumu ve rapor dosyaları `docs/` klasörü altında tutulmuştur.

```text
docs/
├── Sunum.pptx
└── NesnelerinInterneti.pdf
```

---

## Öne Çıkan Özellikler

- Bulut bağımlılığı yok
- Milisaniyelik karar süresi
- Otonom güvenlik mekanizması
- Offline çalışabilme
- Edge AI entegrasyonu
- Endüstriyel güvenlik yaklaşımı

---

## Kaynaklar

- Liu et al. (2008) - *Isolation Forest*
- Shi et al. (2016) - *Edge Computing*
- Mobley (2002) - *Predictive Maintenance*
- FastAPI · React · Scikit-learn · PostgreSQL Dokümantasyonları

---

<img width="600" height="382" alt="Ekran görüntüsü 2026-01-05 204415" src="https://github.com/user-attachments/assets/1d0c2471-9a6c-4dff-900b-83022e254d53" />
