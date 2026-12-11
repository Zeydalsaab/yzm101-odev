# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** ZAID OSAMAH TALIB ALSAAB
* **Öğrenci Numarası:** 240411603
* **Seçilen Senaryo:** Senaryo B (Öğrenci Not Değerlendirme)

## 1. Problem Tanımı ve Süreç

Bu programda öğrencinin vize ve final notu girilir. Vizenin %40'ı ile finalin %60'ı toplanıp ortalama hesaplanır. Ortalama 40'ın altındaysa "Kaldı" yazılır, değilse ortalamaya göre harf notu (AA, BA, BB, CB, CC, DD) yazılır.

## 2. Sözde Kod (Pseudocode)

```text
BAŞLA
  GİRDİ: vize, final
  ort = vize * 0.4 + final * 0.6
  EĞER ort < 40 İSE: ÇIKTI "Kaldı"
  DEĞİLSE EĞER ort >= 90 İSE: ÇIKTI "AA"
  DEĞİLSE EĞER ort >= 80 İSE: ÇIKTI "BA"
  DEĞİLSE EĞER ort >= 70 İSE: ÇIKTI "BB"
  DEĞİLSE EĞER ort >= 60 İSE: ÇIKTI "CB"
  DEĞİLSE EĞER ort >= 50 İSE: ÇIKTI "CC"
  DEĞİLSE: ÇIKTI "DD"
BİTİR
```

## 3. Akış Şeması (Flowchart)

![Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

* **Akış Şeması Aracı:** Python (matplotlib)
* **Kısa Değerlendirme:** En çok akış şemasında harf notlarının karar kutularını düzgün çizmekte zorlandım. GitHub kullanmayı da ilk defa öğrendim, biraz karışık geldi.

## 5. Depo Bağlantısı

https://github.com/Zeydalsaab/yzm101-odev
