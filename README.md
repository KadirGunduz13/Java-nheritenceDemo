# Java Inheritance (Kalıtım) Demo 🧬

Bu depo, Nesne Yönelimli Programlamanın (OOP) temel yapı taşlarından biri olan **Kalıtım (Inheritance)** kavramını Java programlama dili ile örneklendiren interaktif bir konsol uygulamasıdır. Proje, sınıflar arası hiyerarşinin nasıl kurulacağını, ortak özelliklerin nasıl paylaşılacağını ve alt sınıfların ebeveyn sınıfları nasıl özelleştirebileceğini pratik bir şekilde göstermektedir.

## 🚀 Öğrenim Kazanımları ve OOP Prensipleri

Bu projede aşağıdaki temel Nesne Yönelimli Programlama kavramları uygulanmıştır:
*   **Kalıtım (`extends`):** Alt sınıfların (`Yazilimci`, `Yonetici`), üst sınıfın (`Calisan`) özelliklerini (ad, soyad, id) ve metotlarını devralması.
*   **Method Overriding (`@Override`):** Alt sınıfların, miras aldıkları `bilgileriGoster()` metodunu kendi ihtiyaçlarına göre ezerek (override) yeniden tanımlaması.
*   **`super` Anahtar Kelimesi:** Alt sınıfların constructor (yapıcı) metotlarında ve ezilen metotların içinde ebeveyn sınıfın özelliklerine/metotlarına `super()` ile erişim sağlaması.

## 📂 Sınıf Yapısı ve Mimari

Proje içerisindeki sınıflar ve görevleri şu şekildedir:

*   **`Calisan.java` (Üst / Süper Sınıf):** Sistemdeki tüm çalışanların sahip olduğu ortak özellikleri (`name`, `surname`, `id`) ve ortak metotları (`bilgileriGoster()`) barındıran temel sınıftır.
*   **`Yazilimci.java` (Alt Sınıf):** `Calisan` sınıfından miras alır. Kendine özgü `languages` (bildiği diller) özelliğini ve `formatAt()` metodunu barındırır.
*   **`Yonetici.java` (Alt Sınıf):** `Calisan` sınıfından miras alır. Kendine özgü `numberOfResponsiblePeople` (sorumlu olduğu kişi sayısı) özelliğini ve `zamYap()` metodunu içerir.
*   **`Main.java` (Çalıştırıcı Sınıf):** Kullanıcı ile etkileşime girilen, terminal üzerinden çalışan türünün seçildiği ve ilgili sınıflara ait nesnelerin üretilip metotlarının çağrıldığı menü kontrol merkezidir.

## 💻 Kurulum ve Çalıştırma

Projenin kaynak kodları `src` klasörü içerisinde yer almaktadır. Kendi ortamınızda derleyip çalıştırmak için şu adımları izleyebilirsiniz:

### 1. Repoyu Klonlayın
```bash
git clone [https://github.com/KadirGunduz13/Java-InheritenceDemo.git](https://github.com/KadirGunduz13/Java-InheritenceDemo.git)
cd Java-InheritenceDemo/src
```

### 2. Sınıfları Derleyin
```bash
javac *.java
```

### 3. Uygulamayı Başlatın
```bash
java Main
```

## ⚙️ Kullanım Örneği

Uygulamayı çalıştırdığınızda aşağıdaki gibi interaktif bir menü ile karşılaşırsınız:

```Plaintext
Çalışanlar Programına Hoşgeldiniz...
**************************************
İslemler...
1. Yazılımcı İşlemleri
2. Yönetici İşlemleri
Çıkış için q'ya basınız
**************************************
İşlemi Seçiniz : 1
Yazılımcı İşlemlerine Hoşgeldiniz...
**************************************
1. Format At
2. Bilgileri Göster
Çıkış için q'ya basınız...
**************************************
İşlemi Seçiniz : 2
Çalışan Bilgileri...
Ad: Kadir
Soyad: Gündüz
ID: 13
Yazılımcının bildiği diller: Java, Python, C#
```

### 👨‍💻 Geliştirici

**Kadir Gündüz - Yazılım Mühendisliği Öğrencisi**
