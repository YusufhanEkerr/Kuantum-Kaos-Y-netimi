# KUANTUM KAOS YÖNETİMİ (Quantum Chaos Management)

> "Omega Sektörü"ne hoş geldiniz. Burası evrenin en kararsız maddelerinin saklandığı yer.

Bu proje, Nesneye Yönelik Programlama (OOP) prensiplerini pekiştirmek amacıyla geliştirilmiş bir Kuantum Veri Ambarı Simülasyonudur. Proje kapsamında C#, Java, Python ve JavaScript dilleri kullanılarak aynı mimari yapı (Inheritance, Polymorphism, Encapsulation, Interface Segregation) her dil için ayrı ayrı uygulanmıştır.

-------------------------------------------------------------------------
ÖĞRENCİ BİLGİLERİ
-------------------------------------------------------------------------
* Ad Soyad:      Yusufhan
* Öğrenci No:    Eker
* Ders:          NESNEYE YÖNELİK PROGRAMLAMA
* Teslim Tarihi: 04.12.2025
-------------------------------------------------------------------------

PROJE HAKKINDA
Simülasyonda, bir "Kuantum Ambarı"nın vardiya amiri rolünü üstleniyorsunuz. Göreviniz, depoya gelen kararsız maddeleri analiz etmek ve stabiliteleri sıfırın altına düşmeden günü tamamlamaktır.

Eğer herhangi bir nesnenin stabilitesi 0 veya altına düşerse, "Kuantum Çöküşü" (Quantum Collapse) gerçekleşir ve sistem kendini imha eder (Game Over).

KULLANILAN TEKNOLOJİLER VE DİLLER
Proje aşağıdaki 4 farklı programlama dili ile hazırlanmıştır:
1. C# (.NET Core / Console Application)
2. Java (JDK / Console Application)
3. Python (Script)
4. JavaScript (Node.js Environment)

-------------------------------------------------------------------------
MİMARİ YAPI VE OOP PRENSİPLERİ
-------------------------------------------------------------------------

1. Soyutlama (Abstraction) & Kapsülleme (Encapsulation)
   - KuantumNesnesi (Abstract Class): Tüm maddelerin atasıdır.
   - Özellikler: ID, Stabilite (0-100 arası sınırlandırılmıştır), TehlikeSeviyesi.
   - Metotlar: AnalizEt() (Abstract), DurumBilgisi() (Virtual).

2. Arayüz Ayrımı (Interface Segregation)
   - IKritik (Interface): Sadece tehlikeli maddelerin (Karanlık Madde, Anti Madde) uyguladığı, acil durum soğutma yeteneği kazandıran arayüz.
   - Metot: AcilDurumSogutmasi() (+50 Stabilite sağlar).

3. Kalıtım (Inheritance) & Çok Biçimlilik (Polymorphism)
   - VeriPaketi: Standart nesne. Analiz edildiğinde az stabilite kaybeder (5 birim).
   - KaranlikMadde: Tehlikeli nesne (IKritik). Analiz sırasında 15 birim stabilite kaybeder.
   - AntiMadde: En tehlikeli nesne. Analiz edildiğinde 25 birim kaybeder ve uyarı verir.

4. Özel Hata Yönetimi (Custom Exception Handling)
   - KuantumCokusuException: Stabilite <= 0 olduğunda fırlatılan özel hata sınıfıdır. Yakalandığında simülasyonu sonlandırır.

-------------------------------------------------------------------------
DOSYA YAPISI
-------------------------------------------------------------------------
root/
│
├── CSharp/               # C# Proje Dosyaları (Program.cs vb.)
├── Java/                 # Java Proje Dosyaları (KuantumAmbari.java)
├── Python/               # Python Scripti (main.py)
├── JavaScript/           # Node.js Scripti (app.js)
└── README.txt            # Proje Dokümantasyonu

-------------------------------------------------------------------------
NASIL ÇALIŞTIRILIR?
-------------------------------------------------------------------------
Her dil kendi klasörü içerisinde konsol uygulaması olarak çalıştırılır.

C# İÇİN:
> dotnet run

JAVA İÇİN:
> javac KuantumAmbari.java
> java KuantumAmbari

PYTHON İÇİN:
> python main.py

JAVASCRIPT (NODE.JS) İÇİN:
> node app.js

-------------------------------------------------------------------------
OYNANIŞ KURALLARI
-------------------------------------------------------------------------
1. Yeni Nesne Ekle: Rastgele bir VeriPaketi, KaranlikMadde veya AntiMadde üretir.
2. Listele: Envanterdeki tüm nesnelerin anlık durumunu gösterir.
3. Analiz Et: Seçilen ID'ye sahip nesneyi işler. Stabilite düşer.
4. Soğutma Yap: Sadece IKritik arayüzüne sahip nesneleri soğutur. (Type Checking kontrolü yapılır).

"Evrenin kaosuyla dans ederken dikkatli olun, amirim."