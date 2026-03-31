\# 📊 Sales Dashboard | Power BI



Bu proje, veri görselleştirme becerilerimi sergilemek ve modern iş zekası (BI) raporlama tekniklerini uygulamak amacıyla geliştirilmiş kapsamlı bir \*\*Satış Analizi Dashboard\*\* çalışmasıdır.



\## 🎥 Proje Önizlemesi

Aşağıdaki animasyonda raporun interaktif özelliklerini ve sayfalar arası geçişleri görebilirsiniz:



!\[Sales Dashboard Demo](./images/download.gif)



\---



\## 🚀 Proje Hakkında

Bu çalışmada kullanılan veri seti yapay zeka yardımıyla oluşturulmuş olup, rapor \*\*4 ana sayfadan\*\* oluşmaktadır:



\* 📉 \*\*Genel Görünüm:\*\* Şirketin genel performans metrikleri (KPI).

\* 📉 \*\*Müşteri Analizi:\*\* Müşteri segmentasyonu ve satın alma davranışları.

\* 📉 \*\*Ürün Analizi:\*\* En çok satan ürün grupları ve ürün bazlı kârlılık.

\* 📉 \*\*Bölge Analizi:\*\* Coğrafi performans ve lokasyon bazlı satış trendleri.



\## 🔧 Teknik Detaylar \& Mimari



\### Veri Modelleme (Star Schema)

Proje kapsamında veriler, performans ve ölçeklenebilirlik için \*\*Yıldız Şeması (Star Schema)\*\* mimarisine uygun olarak modellenmiştir.



\* \*\*Fact Table:\*\* Satış işlemlerini içeren ana tablo (İşlem verileri).

\* \*\*Dimension Tables:\*\* Ürün, Müşteri ve Bölge tabloları.

\* \*\*Time Intelligence:\*\* Zaman bazlı analizler için özel takvim tablosu.



\### Kullanılan Özellikler

\* \*\*DAX Hesaplamaları:\*\* Satış tutarı, maliyet, kârlılık, büyüme oranı (YoY/MoM) gibi dinamik hesaplamalar.

\* \*\*Bookmark \& Selection:\*\* Sayfalar arası akıcı geçişler ve dinamik görünümler.

\* \*\*Dinamik Parametreler:\*\* Kullanıcı tercihlerine göre değişen rapor metrikleri.



\## 🛠️ Kurulum ve Kullanım

1\. Bilgisayarınızda \*\*Power BI Desktop\*\* yüklü olduğundan emin olun.

2\. Bu repoyu klonlayın veya `.pbix` uzantılı dosyayı indirin.

3\. Dosyayı açarak veri modelini, DAX formüllerini ve görselleştirme tekniklerini inceleyebilirsiniz.



\---



\## 📂 Klasör Yapısı

Proje dosyaları aşağıdaki hiyerarşiye göre düzenlenmiştir:



```text

├── Data/               # Projede kullanılan ham veri dosyası

├── images/                # Dashboard ekran görüntüleri

│   └── download.gif

├── PowerBI\_Report/     # .pbix uzantılı Power BI rapor dosyası

└── README.md           # Proje açıklamaları

