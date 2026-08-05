# Çağrı Merkezi KPI Hedef Kartı

> Bu kart, bir çağrı merkezi operasyonunda takip edilmesi gereken temel performans
> göstergelerini (KPI), sektör standardı hedeflerini ve renk bantlı (yeşil / sarı /
> kırmızı) eşik değerlerini tanımlar. Aşağıdaki "Örnek Değer" sütunu yalnızca
> gösterim amaçlıdır; gerçek operasyon verisiyle değiştirilmelidir.

## Hedef Tablosu

| # | KPI | Tanım | Hedef (🟢 Yeşil) | Uyarı (🟡 Sarı) | Kritik (🔴 Kırmızı) | Örnek Değer |
|---|-----|-------|------------------|-----------------|---------------------|-------------|
| 1 | Servis Seviyesi (SL) | Çağrıların hedef sürede (20 sn) yanıtlanma oranı | ≥ %80 | %70–79 | < %70 | %83 🟢 |
| 2 | Ortalama Yanıt Süresi (ASA) | Çağrının yanıtlanmasına kadar geçen ort. süre | ≤ 20 sn | 21–40 sn | > 40 sn | 24 sn 🟡 |
| 3 | Terk Oranı (Abandon) | Yanıtlanmadan bırakılan çağrı oranı | ≤ %5 | %5–8 | > %8 | %4,2 🟢 |
| 4 | İlk Çağrıda Çözüm (FCR) | İlk temasta çözülen çağrı oranı | ≥ %75 | %65–74 | < %65 | %71 🟡 |
| 5 | Ortalama İşlem Süresi (AHT) | Konuşma + bekletme + son işlem ort. süresi | ≤ 300 sn | 301–360 sn | > 360 sn | 288 sn 🟢 |
| 6 | Müşteri Memnuniyeti (CSAT) | Memnun/çok memnun yanıt oranı | ≥ %85 | %75–84 | < %75 | %88 🟢 |
| 7 | Net Tavsiye Skoru (NPS) | Tavsiye edenler − etmeyenler | ≥ 50 | 30–49 | < 30 | 42 🟡 |
| 8 | Meşguliyet (Occupancy) | Temsilcinin çağrıyla geçen zaman oranı | %80–85 | %75–79 / %86–90 | < %75 / > %90 | %87 🟡 |
| 9 | Program Uyumu (Adherence) | Planlanan vardiyaya uyum oranı | ≥ %90 | %85–89 | < %85 | %92 🟢 |
| 10 | Kalite Skoru (QA) | Çağrı değerlendirme puan ortalaması | ≥ %90 | %80–89 | < %80 | %94 🟢 |

## Notlar

- **Servis Seviyesi** hedefi "80/20" formülüyle ifade edilir: çağrıların %80'i 20 saniye içinde yanıtlanmalı.
- **Meşguliyet (Occupancy)** çift yönlü bir metriktir: çok düşük olması atıl kapasiteye, çok yüksek olması temsilci yorgunluğu ve tükenmişliğe işaret eder; bu yüzden ideal bir *bant* olarak izlenir.
- **AHT** tek başına düşürülmesi gereken bir hedef değildir; FCR ve CSAT ile birlikte değerlendirilmelidir (çağrıyı erken kapatmak çözümü düşürebilir).
- Renk bantları operasyonun olgunluğuna ve müşteri segmentine göre kalibre edilmelidir; buradaki eşikler sektör genel referanslarıdır.
- "Örnek Değer" sütunundaki rakamlar simülasyondur; gerçek raporlama sistemi (ACD/WFM) verisiyle güncellenmelidir.
