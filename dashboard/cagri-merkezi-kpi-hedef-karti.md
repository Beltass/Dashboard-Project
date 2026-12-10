# Çağrı Merkezi KPI Hedef Kartı (Birleşik Sürüm)

> Bu kart, çağrı merkezi operasyonunda ve Umay V2 yapay zekâ asistanında izlenecek KPI'ların
> tek referans kaynağıdır. Her metrik için tanım, formül, hedef, renk bantları (🟢 / 🟡 / 🔴),
> ölçüm sıklığı ve sahibi verilir.
>
> Sürüm: 2.0 · Tarih: 2026-12-10 · Gözden geçirme: aylık (hedef revizyonu çeyreklik)
>
> Kaynaklar: Bu kart iki ayrı taslağın birleştirilmesiyle oluşturuldu.
> `AI-Executive-Assistant` deposundaki 24 KPI'lık hedef kartı (kapsam, formül, sahip, denge kuralları)
> ve bu depodaki 10 KPI'lık dashboard kartı (görsel eşikler). Çelişen eşiklerin nasıl çözüldüğü
> Bölüm 9'da listelenmiştir.

## 1. Okuma Kuralları

- Hedef: operasyonun taahhüt ettiği değer. Yeşil = hedefte; Sarı = izlenmeli; Kırmızı = aksiyon gerektirir.
- Bantlar çakışmaz. "≤ %5" yeşil ise sarı bant "> %5 – %8" olarak okunur.
- Değer tipleri ayrı tutulur: Hedef (kurumca onaylanmış), Referans (sektör genel aralığı, onaylanmamış),
  Baseline (kendi ölçülmüş geçmiş değerimiz), Gerçekleşen (raporlanan değer). Bunlar aynı satırda karıştırılmaz.
- Tanımı farklı iki metrik birleştirilmez. Örneğin operasyon geneli "Transfer Oranı" (birimler arası aktarım)
  ile Umay "Canlıya Aktarım Oranı" farklı paydalara sahiptir.
- Hız metrikleri her zaman kalite ve müşteri metrikleriyle birlikte okunur (Bölüm 7).

## 2. Erişilebilirlik ve Hız

| KPI | Formül | Referans | 🟢 Hedef | 🟡 Uyarı | 🔴 Kritik | Sıklık | Sahip |
|---|---|---|---|---|---|---|---|
| Servis Seviyesi (SL) | 20 sn içinde yanıtlanan ÷ yanıtlanan + eşik sonrası terk edilen | 80/20 | ≥ %80 | %70 – < %80 | < %70 | Gerçek zamanlı / Günlük | WFM |
| Ort. Yanıt Hızı (ASA) | Toplam bekleme süresi ÷ yanıtlanan çağrı | ~28 sn | ≤ 20 sn | > 20 – 40 sn | > 40 sn | Günlük | WFM |
| Terk Oranı | Yanıtlanmadan bırakılan ÷ kuyruğa giren çağrı | %5–8 | ≤ %5 | > %5 – %8 | > %8 | Günlük | WFM |
| Kuyrukta Ort. Bekleme | Kuyrukta geçen toplam süre ÷ kuyruğa giren çağrı | — | ≤ 30 sn | > 30 – 60 sn | > 60 sn | Günlük | WFM |
| Hat Bloke Oranı | Hatlar dolu olduğu için ulaşamayan ÷ toplam arama girişimi | < %2 | ≤ %2 | > %2 – %5 | > %5 | Günlük | Telekom / IT |

## 3. Verimlilik ve Operasyon

| KPI | Formül | Referans | 🟢 Hedef | 🟡 Uyarı | 🔴 Kritik | Sıklık | Sahip |
|---|---|---|---|---|---|---|---|
| Ort. İşlem Süresi (AHT) | (Konuşma + Bekletme + ACW) ÷ yanıtlanan çağrı | ~300–360 sn | ≤ kuyruk hedefi¹ | Hedef +%1 – +%20 | > Hedef +%20 | Günlük | Takım Lideri |
| Çağrı Sonrası İş (ACW) | Toplam ACW süresi ÷ yanıtlanan çağrı | 30–60 sn | ≤ 45 sn | > 45 – 90 sn | > 90 sn | Günlük | Takım Lideri |
| Doluluk (Occupancy) | Çağrıyla meşgul süre ÷ oturum açık süre | %75–85 | %80 – %85 | %75 – < %80 veya > %85 – %90 | < %75 veya > %90 | Günlük | WFM |
| Kullanım (Utilization) | Üretken süre ÷ ödenen toplam süre | %60–70 | ≥ %65 | %55 – < %65 | < %55 | Haftalık | WFM |
| Program Uyumu (Adherence) | Plana uygun geçen süre ÷ planlanan süre | %85–90 | ≥ %90 | %85 – < %90 | < %85 | Günlük | WFM |
| Transfer Oranı (birimler arası) | Başka birime aktarılan ÷ yanıtlanan çağrı | ~%10 | ≤ %10 | > %10 – %15 | > %15 | Haftalık | Operasyon |
| Eskalasyon Oranı | Üst seviyeye taşınan ÷ yanıtlanan çağrı | < %10 | ≤ %8 | > %8 – %12 | > %12 | Haftalık | Operasyon |

¹ AHT için tek doğru değer yoktur; hedef kuyruk ve çağrı nedeni bazında baseline'dan belirlenir.
Kuyruk hedefi onaylanana kadar başlangıç referansı 300 sn'dir. Hedefin %30'undan fazla altına düşen
AHT de incelenir: erken kapatma ve çözümsüz bitiş riskine işaret edebilir.

## 4. Kalite ve Çözüm

| KPI | Formül | Referans | 🟢 Hedef | 🟡 Uyarı | 🔴 Kritik | Sıklık | Sahip |
|---|---|---|---|---|---|---|---|
| İlk Temasta Çözüm (FCR) | 7 gün içinde aynı konuda tekrar temas olmadan kapanan talep ÷ toplam talep | %70–75 | ≥ %75 | %65 – < %75 | < %65 | Haftalık | Kalite / Operasyon |
| Tekrar Temas Oranı | 7 gün içinde aynı konuda yeniden temas eden ÷ toplam talep | < %20 | ≤ %15 | > %15 – %25 | > %25 | Haftalık | Kalite |
| Kalite Skoru (QA) | Değerlendirilen çağrıların ortalama kalite puanı | %85–90 | ≥ %90 | %80 – < %90 | < %80 | Haftalık | Kalite |
| Uyum / Regülasyon İhlali | Zorunlu senaryo, KVKK veya regülasyon ihlali sayısı | 0 | 0 | 1–2 kritik olmayan | ≥ 1 kritik | Haftalık | Kalite / Uyum |

FCR ve Tekrar Temas aynı 7 günlük pencereyle ölçülür; bu sayede iki metrik birbiriyle tutarlı kalır.
Ölçüm, sistem kaydına (CRM tekrar temas eşleşmesi) dayanmalıdır; yalnızca anket beyanına dayalı FCR ayrı etiketlenir.

## 5. Müşteri Deneyimi

| KPI | Formül | Referans | 🟢 Hedef | 🟡 Uyarı | 🔴 Kritik | Sıklık | Sahip |
|---|---|---|---|---|---|---|---|
| CSAT | 4–5 puan veren ÷ toplam anket yanıtı | ~%80 | ≥ %85 | %75 – < %85 | < %75 | Haftalık | CX |
| NPS | %Tavsiye eden (9–10) − %Eleştiren (0–6) | +30…+40 | ≥ +40 | +20 … +39 | < +20 | Aylık | CX |
| Müşteri Eforu (CES) | "Sorunumu kolayca çözdüm" ortalaması (1–7) | ~5,0 | ≥ 5,5 | 4,5 – < 5,5 | < 4,5 | Aylık | CX |
| Anket Yanıt Oranı (operasyon geneli) | Tamamlanan anket ÷ gönderilen anket | %10–15 | ≥ %15 | %8 – < %15 | < %8 | Aylık | CX |

## 6. Umay V2 Yapay Zekâ Asistanı

Bu bölüm Umay V2 sürekli iyileştirme çalışmasının referansıdır. Umay için kurumca onaylanmış hedef
değerler henüz yoktur. Hedef sütunu, ilk 4 haftalık baseline ölçülüp yetkili ekip onayladıktan sonra
doldurulacaktır. Tabloda sayısal değer yer alan satırlar sektör referansı ya da sıfır tolerans kuralıdır.

| KPI | Formül | Referans / Kural | Hedef | Sıklık | Sahip |
|---|---|---|---|---|---|
| Kill Rate (Containment) | Umay'ın karşılayıp canlı temsilciye aktarmadan sonlandırdığı çağrı ÷ Umay'ın karşıladığı toplam çağrı | Sesli bot referansı %40–60 | Baseline sonrası | Günlük | Umay Ürün |
| Doğrulanmış Kill Rate | Kill Rate çağrılarından 7 gün içinde aynı niyetle tekrar temas etmeyenler ÷ Umay'ın karşıladığı toplam çağrı | Kill Rate ile arasındaki fark izlenir | Baseline sonrası | Haftalık | Umay Ürün / Kalite |
| Canlıya Aktarım Oranı | Canlı temsilciye aktarılan ÷ Umay'ın karşıladığı toplam çağrı | = 1 − Kill Rate | Baseline sonrası | Günlük | Umay Ürün |
| Gereksiz Aktarım Oranı | QA'da "gereksiz" sınıflanan aktarım ÷ değerlendirilen aktarım | Azalan trend | Baseline sonrası | Haftalık | Kalite |
| Erken Kapanma / Kopma Oranı | Talep sonuçlanmadan biten (müşteri kapattı, sistem düştü) çağrı ÷ Umay'ın karşıladığı toplam çağrı | Kill Rate'in alt kümesidir; azalan trend | Baseline sonrası | Günlük | Umay Ürün / IT |
| Niyet Tanıma Doğruluğu | Birincil niyeti doğru tanınan ÷ değerlendirilen çağrı | — | Baseline sonrası | Haftalık | AI Ekibi |
| Bilgi Doğruluğu | Hatalı, eksik veya yanıltıcı bilgi içermeyen ÷ değerlendirilen çağrı | — | Baseline sonrası | Haftalık | Kalite |
| Kritik Hata Sayısı | Yanlış işlem/finansal yönlendirme, KVKK veya güvenlik hatası | 0 tolerans | 0 | Günlük | Kalite / Uyum |
| Umay AHT | Umay çağrı süresi ortalaması, niyet bazında | Niyet bazlı baseline | Baseline sonrası | Günlük | Umay Ürün |
| Umay FCR | Umay'da başlayıp 7 gün içinde aynı niyetle tekrar temas olmadan kapanan ÷ Umay'ın karşıladığı toplam | Operasyon FCR ile aynı pencere | Baseline sonrası | Haftalık | Kalite |
| Anket Sunulma Oranı | Anket teklif edilen ÷ ankete uygun çağrı² | — | Baseline sonrası | Günlük | CX / Umay Ürün |
| Anket Katılım Oranı | Tamamlanan anket ÷ anket teklif edilen çağrı | — | Baseline sonrası | Günlük | CX |
| Umay CSAT | 4–5 puan veren ÷ Umay anket yanıtı | Operasyon CSAT ile aynı ölçek | Baseline sonrası | Haftalık | CX |

² Ankete uygun çağrı: kurumun anket kuralına göre anket sunulması gereken çağrı (örneğin canlıya
aktarılmamış ve müşteri tarafından erken kapatılmamış). Bu tanım kurumca onaylanmalıdır; onaylanana
kadar payda "Umay'da sonlanan çağrı" olarak raporlanır ve bu durum raporda belirtilir.

Ölçüm kuralları:
- Kill Rate tek başına başarı göstergesi değildir. Aktarılmadan biten çağrı çözülmüş sayılmaz;
  Doğrulanmış Kill Rate ile birlikte raporlanır.
- Gerekli bir aktarımı bastırarak Kill Rate yükseltmek hedef sayılmaz. Regülasyon, güvenlik ve
  müşterinin açık temsilci talebi kaynaklı aktarımlar Gereksiz Aktarım Oranı'na dahil edilmez.
- Anket Sunulma ve Anket Katılım oranları ayrı raporlanır, tek bir "anket oranı" olarak birleştirilmez.

## 7. Denge Kuralları

| Baskı altındaki metrik | Yan etki riski | Denge kuralı |
|---|---|---|
| AHT ↓ | FCR ↓, CSAT ↓, Tekrar Temas ↑ | AHT yalnızca FCR ve CSAT sabit kalırken veya artarken düşürülür |
| Kill Rate ↑ | Doğrulanmış Kill Rate ↓, Tekrar Temas ↑, CSAT ↓ | Kill Rate artışı Doğrulanmış Kill Rate ile birlikte raporlanır |
| Occupancy > %90 | Tükenmişlik, Attrition ↑, Kalite ↓ | Doluluk %80–85 bandında tutulur |
| Servis Seviyesi ↑ | Temas başına maliyet ↑ | SL hedefi segment değeriyle orantılı belirlenir |
| Terk Oranı ↓ | Yapay kuyruk yönetimi, ASA ↑ | Terk, ASA ve SL birlikte izlenir |
| Anket Sunulma ↑ | Uygunsuz anlarda anket, katılım ↓ | Sunulma ve Katılım birlikte izlenir |

## 8. Maliyet ve Çalışan

| KPI | Formül | Referans | 🟢 Hedef | 🟡 Uyarı | 🔴 Kritik | Sıklık | Sahip |
|---|---|---|---|---|---|---|---|
| Temas Başına Maliyet | Toplam operasyon maliyeti ÷ temas sayısı | Sektöre göre | ≤ bütçe | > bütçe – +%10 | > bütçe +%10 | Aylık | Finans / Operasyon |
| Temsilci Devir Hızı (Attrition) | Yıllık ayrılan temsilci ÷ ortalama temsilci sayısı | %30–45 | ≤ %25 | > %25 – %35 | > %35 | Aylık | İK |
| Çalışan Bağlılığı (eNPS) | %Tavsiye eden − %Eleştiren (temsilci) | — | ≥ +20 | 0 … +19 | < 0 | Çeyreklik | İK |
| Devamsızlık | Plansız devamsızlık süresi ÷ planlanan süre | < %5 | ≤ %5 | > %5 – %8 | > %8 | Aylık | İK / WFM |
| Yetkinliğe Ulaşma Süresi | Yeni temsilcinin hedef performansa ulaşma süresi | 60–90 gün | ≤ 60 gün | 61–90 gün | > 90 gün | Çeyreklik | Eğitim / İK |

Dijital kanallar (opsiyonel): Chat ilk yanıt ≤ 30 sn (🟡 > 30–60 sn, 🔴 > 60 sn); E-posta ilk yanıt ≤ 4 saat
(🟡 > 4–8 saat, 🔴 > 8 saat). Self-servis oranı Umay bölümündeki Kill Rate ile aynı mantıktadır; çift
sayımı önlemek için sesli kanalda yalnızca Kill Rate kullanılır.

## 9. Birleştirme Kararları

| Konu | Dashboard kartı (10 KPI) | AI-Executive-Assistant kartı (24 KPI) | Birleşik karar | Gerekçe |
|---|---|---|---|---|
| NPS bantları | ≥ 50 / 30–49 / < 30 | ≥ +40 / +20…+39 / < +20 | ≥ +40 / +20…+39 / < +20 | Referans aralık +30…+40; ≥ 50 hedefi referansın üstünde ve başlangıç için agresif |
| Program Uyumu | ≥ %90 / %85–89 / < %85 | ≥ %90 / %80–89 / < %80 | ≥ %90 / %85 – < %90 / < %85 | %80'e kadar sarı bandı fazla geniş; plan sapması erken görünmeli |
| Occupancy alt bandı | < %75 kritik | < %70 kritik | < %75 kritik | %70–75 atıl kapasite maliyeti yüksek |
| AHT | Sabit ≤ 300 sn | Kuyruğa özel, ±%10 | Kuyruğa özel; 300 sn başlangıç referansı; alt sınır kontrolü | Tek AHT hedefi farklı çağrı nedenlerini gizler |
| Bant sınırları | %5–8 gibi çakışan bantlar | Aynı sorun | "> %5 – %8" biçimi | Bir değer tek banda düşmeli |
| FCR adı / tanımı | "İlk Çağrıda Çözüm", formülsüz | "First Call Resolution" | First Contact Resolution, 7 gün penceresi | Çok kanallı yapıda doğru terim; Tekrar Temas ile tutarlı |
| AHT Türkçe karşılığı | Ort. İşlem Süresi | Ort. Görüşme Süresi | Ort. İşlem Süresi | AHT bekletme ve ACW'yi de kapsar |
| "Meşguliyet" terimi | Occupancy için | Bloke oranı için | Occupancy = Doluluk; Bloke = Hat Bloke Oranı | Aynı kelimenin iki anlamı karışıklık yaratıyordu |
| Kuzey Yıldızı formülü | Yok | FCR × CSAT × SL ağırlığı | Kaldırıldı | Ağırlık tanımsız, ölçülemez; Umay için Doğrulanmış Kill Rate izlenir |
| Bot Containment | Yok | Dijital, ≥ %50 hedef | Umay bölümünde Kill Rate; hedef baseline sonrası | Kurumca onaylanmamış bir hedef referans gibi sunulmamalı |
| Umay KPI'ları | Yok | Yok | Bölüm 6 eklendi | Proje kapsamındaki Kill Rate, gereksiz aktarım, anket sunulma/katılım, bilgi doğruluğu |

## 10. Uygulama Notları

1. İlk 4 hafta baseline ölçülür; hedefler baseline ve kurum onayıyla revize edilir.
2. SL, AHT, FCR ve Kill Rate kuyruk, kanal ve niyet bazında ayrıştırılır; genel ortalama sorunları gizler.
3. Her 🔴 için önceden tanımlı müdahale planı bulunur (ek kapasite, yönlendirme, koçluk, Umay akış düzeltmesi).
4. Ritim: günlük operasyon panosu (hız, erişim, Kill Rate), haftalık kalite kurulu (FCR, QA, gereksiz aktarım),
   aylık liderlik gözden geçirmesi (CX, maliyet, İK, iyileştirme projelerinin etkisi).
5. Tanımlar (ACW, terk, occupancy, ankete uygun çağrı, tekrar temas eşleşmesi) sistem genelinde standartlaştırılır.
6. Dashboard (`cagri-merkezi-kpi-dashboard.html`) bu kartın çekirdek 10 KPI'ını gösterir; eşikler bu kartla aynıdır.

## 11. Kısaltmalar

| Kısaltma | Açılım |
|---|---|
| SL | Service Level, Servis Seviyesi |
| ASA | Average Speed of Answer, Ortalama Yanıt Hızı |
| AHT | Average Handling Time, Ortalama İşlem Süresi |
| ACW | After Call Work, Çağrı Sonrası İş |
| FCR | First Contact Resolution, İlk Temasta Çözüm |
| QA | Quality Assurance, Kalite Güvence |
| CSAT | Customer Satisfaction, Müşteri Memnuniyeti |
| NPS | Net Promoter Score, Net Tavsiye Skoru |
| CES | Customer Effort Score, Müşteri Eforu Skoru |
| WFM | Workforce Management, İş Gücü Yönetimi |
| eNPS | Employee Net Promoter Score, Çalışan Tavsiye Skoru |
| Kill Rate | Umay'ın canlı temsilciye aktarmadan sonlandırdığı çağrı oranı (containment) |
