    --- HİKAYE --


    İsim: Test Hikayesi
    Açıklama: Oyun motorunun özelliklerini test etmek için yazılmış basit hikaye.
    Versiyon: 0.1


    --- YERLER --- 


    Genel:

      İncelendiğinde: Burada pek bir şey yok.
      Koklandığında: Burada olağan dışı hiç bir koku yok.


    Köy Meydanı:

      Pozisyon: 0, 0
      Karakterler: Falcı Kadın, Yaşlı Dede

      İncelendiğinde: Köy meydanında bir dört yol ağzı. Daha önce gezip gördüğün 
      köylerden hiç de farklı değil burası. Ana cadde doğu-batı doğrultusunda
      uzanıyor. kuzey-güney doğrultusunda ise daha dar bir sokak kesiyor.

      Koklandığında: Burası kuru toprak ve toz kokuyor. Yakınlardaki büyük baş
      hayvanların kokusunu da alabiliyorsun.


    Köyün Kuzey Bitimi:

      Pozisyon: 0, -1

      İncelendiğinde: Köyün kuzey tarafındaki orman ile köy arasında kalan
      yoldasın. Kuzeydoğu tarafında dar bir yol ve ucunda bir ufak kulübe
      gözükmekte.


    Küçük Kulübe:

      Pozisyon: -1, -1
      İçeriyor: posta_kutusu

      İncelendiğinde: Beyaz bir kulübe, her ne kadar terk edilmiş gözükse çok
      zaman geçmemiş olmalı. Kapının önünde bir posta kutusu var.

      Açıldığında: (Gerekli: Kırmızı Anahtar) Anahtarı 


    --- NESNELER ---


    Posta Kutusu:

      İsim: Posta Kutusu
      İçeriyor: fatura
      Özellikler: kilitli

      Açıldığında:
      Posta kutusu seni pekde uğraştırmadan açılıyor. İçeride bir mektup var.


    Fatura:
       
       Özellikler: okunabilir

       Okunduğunda: Mirat Can Bayrak adına gelen bir fatura olduğunu görüyorsun. 
       Fatura 3 ay öncesine ait. Eve bu sürede hiç kimse gelmemiş olmalı.
