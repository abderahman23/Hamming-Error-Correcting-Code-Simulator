## Proje Hakkında

Bu proje, **Hamming Error Correcting Code (ECC)** algoritmasının çalışma mantığını görsel olarak simüle eden etkileşimli bir web uygulamasıdır.

Simülatör sayesinde kullanıcı;

* Hamming Code oluşturabilir,
* Belleğe yazılan veriyi görebilir,
* İstenilen bit üzerinde yapay hata oluşturabilir,
* Sendrom (Syndrome) hesaplayarak hatayı tespit edebilir,
* Hatalı biti otomatik olarak düzeltebilir.

Uygulama tamamen istemci tarafında (Client Side) çalışmaktadır ve herhangi bir sunucu veya internet bağlantısına ihtiyaç duymaz.

---

# Özellikler

## 1. Veri Girişi

* 8 Bit
* 16 Bit
* 32 Bit veri desteği

Veri giriş yöntemleri

* Binary (0-1)
* Hexadecimal → Otomatik Binary dönüşümü
* Rastgele veri oluşturma

---

## 2. Hamming Code Oluşturma

Program otomatik olarak gerekli parity bitlerini hesaplar.

Parity bit sayısı aşağıdaki formüle göre bulunur.

```
2^k ≥ m + k + 1
```

Burada;

* m = Veri biti
* k = Parity biti

Desteklenen uzunluklar

| Veri   | Parity | Toplam |
| ------ | ------ | ------ |
| 8 Bit  | 4      | 12 Bit |
| 16 Bit | 5      | 21 Bit |
| 32 Bit | 6      | 38 Bit |

Parity bitleri ve veri bitleri farklı renklerle gösterilir.

* Veri bitleri → Mor
* Parity bitleri → Pembe

Ayrıca her bit kendi etiketiyle gösterilir.

Örneğin

```
P1
P2
D1
P4
D2
D3
D4
...
```

---

## 3. Bellek Simülasyonu

Program Hamming kodunun bellekte nasıl kullanıldığını aşağıdaki akış diyagramı ile gösterir.

```
Data In
      │
      ▼
Hamming Encoder
      │
      ▼
Memory
      │
      ▼
Hamming Decoder
      │
      ▼
Compare
      │
      ▼
Corrector
      │
      ▼
Data Out
```

Ayrıca;

* M (Veri biti sayısı)
* K (Parity biti sayısı)

değerleri de ekranda gösterilir.

---

## 4. Yapay Hata Oluşturma

Kullanıcı istediği bit pozisyonunda hata oluşturabilir.

Örneğin;

```
5. bit
```

seçilirse

```
0 → 1

veya

1 → 0
```

şeklinde değiştirilir.

Hatalı bit

* Kırmızı renkle
* Animasyonlu olarak

vurgulanır.

---

## 5. Hata Tespit ve Düzeltme

Program tüm parity bitlerini yeniden hesaplar.

Oluşturulan sendrom kelimesi kullanılarak

```
Syndrome = Hata Pozisyonu
```

elde edilir.

Örneğin

```
Syndrome

0101₂

=

5
```

ise

5. bit hatalıdır.

Program otomatik olarak

* hatalı biti bulur,
* düzeltir,
* düzeltilen biti yeşil renkle gösterir.

---

# Sekmeler

## Görsel Simülasyon

Bu bölümde

* Orijinal veri
* Hamming Code
* Hatalı veri
* Düzeltilmiş veri

bit seviyesinde gösterilir.

---

## Hesaplama Detayları

Bu sekmede

* Bit pozisyonları
* Parity hesaplamaları
* XOR işlemleri
* Kontrol matrisi
* Sendrom hesabı

ayrıntılı olarak gösterilir.

---

## Bellek Diyagramı

Bu bölüm Hamming algoritmasının bilgisayar belleğinde nasıl çalıştığını görsel olarak açıklar.

---

# Kullanım Adımları

## 1. Veri Boyutu Seç

* 8 Bit
* 16 Bit
* 32 Bit

---

## 2. Veri Gir

İsterseniz

* Binary

veya

* Hexadecimal

değer girilebilir.

Alternatif olarak

**Rastgele Veri Oluştur**

butonu kullanılabilir.

---

## 3. Hamming Code Oluştur

Program otomatik olarak

* parity bitlerini hesaplar
* Hamming kodunu üretir.

---

## 4. Belleğe Yaz

Kod belleğe kaydedilir.

---

## 5. Yapay Hata Oluştur

İstenilen bit numarası girilir.

Program ilgili biti tersine çevirir.

---

## 6. Hata Tespit & Düzelt

Program

* Sendrom hesaplar
* Hatalı biti bulur
* Otomatik düzeltir
* Sonucu kullanıcıya gösterir.

---

# Hamming Algoritması

## Kodlama

```
1. Parity bit sayısını hesapla.

2. Parity bitlerini
1
2
4
8
16
...
pozisyonlarına yerleştir.

3. Veri bitlerini kalan yerlere yerleştir.

4. Her parity biti için XOR işlemini yap.

5. Parity bitlerini hesaplanan değerlere ata.
```

---

## Sendrom Hesabı

```
1. Parity bitlerini yeniden hesapla.

2. Hesaplanan değerleri mevcut parity bitleri ile karşılaştır.

3. Farklı olan parity bitlerinin değerlerini topla.

4. Toplam

0 ise

Hata yoktur.

0'dan farklıysa

Sonuç hata pozisyonudur.
```

---

# Teknolojiler

Bu proje aşağıdaki teknolojiler kullanılarak geliştirilmiştir.

* HTML5
* CSS3
* JavaScript (Vanilla)

Herhangi bir framework kullanılmamıştır.

---

# Proje Yapısı

```
Hamming_Code_Simulator.html
```

Tüm

* HTML
* CSS
* JavaScript

tek dosya içerisinde bulunmaktadır.

Kurulum gerektirmez.

---

# Gereksinimler

* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari

İnternet bağlantısı gerekmez.

Tamamen çevrimdışı çalışır.

---

# Demo Video İçeriği

Video süresi önerisi:

**3–5 dakika**

İçerik

1. Projenin tanıtımı

2. 8 Bit örneği

* Veri oluşturma
* Hamming Code
* Hata ekleme
* Düzeltme

3. 16 Bit örneği

4. 32 Bit örneği

5. Hesaplama detayları

6. Sonuç

---


* Demo Video Linki

https://youtu.be/uv3CsAT9SZI
