# 👁️ haze-vision

[🇬🇧 English](../README.md)

Kaydettiğiniz kişileri kameradan, kendi bilgisayarınızda tanır.

> 🚧 **Yapım aşamasında: burada henüz kod yok.** İlk hâli kendi sistemimizde çalışıyor, sizin de kurabileceğiniz bir
> araca dönüştürüyoruz.

## Kimin işine yarar?

- Asistanınız sizi adınızla karşılasın istiyorsanız
- Kapıdaki ya da masadaki kamera aileyi yabancıdan ayırsın istiyorsanız
- Yüz eşleştirmenin nasıl çalıştığını kendi verinizle öğreniyorsanız

## Nasıl görünecek

```text
tanıdık yüz    ->  "Hoş geldin Ayşe."
tanımadığı yüz ->  "Tanımadığım biri."
```

Bugün kendi asistanımızın kamerası böyle görüyor. Kasa ekranındaki kendi yüzüne bakıp "Tanımıyorum" diyor.

<img src="images/unknown-face.jpg" width="480" alt="Kamera görüntüsü: kasa ekranındaki yüz çerçeve içinde ve &quot;Tanımıyorum&quot; etiketiyle">

## Nasıl davranacak

- Yalnızca izin verdiğiniz kamerayı açar, izni geri alınca durur.
- Tahmin yürütmez: emin olmadığı yüz tanınmamış kalır.
- Görüntüler ve yüz kayıtları cihazınızda kalır.

Kullanılan teknoloji: Python

Kod ve kurulum rehberi birlikte gelecek. Şu durumu da kapsasın dediğiniz bir şey varsa issue açın, Türkçe
olur.

## Lisans

[Apache License 2.0](../LICENSE)

Diğer projeler ve videolar: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
