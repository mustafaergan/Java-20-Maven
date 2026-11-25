# Maven'a Giriş Örnekleri

Maven eğitiminde kullanılan küçük Java projeleri: Maven proje yapısı, yaşam döngüsü komutları (`clean`, `compile`, `package`, `install`) ve bir projeyi başka bir projeye bağımlılık olarak ekleme.

> **Not:** Bu depo 2017 yılında eğitim amaçlı yazıldı ve artık güncellenmiyor. Bağımlılıkları eskidir ve bilinen güvenlik açıkları içerir; üretimde kullanmayın.

## İçerik

| Klasör | Ne yapar |
|---|---|
| `maven/` | `mvn archetype` ile üretilmiş standart Maven projesi (`App` ve JUnit 3 testi) |
| `Marka/` | `Fabrika` sınıfını içeren küçük kütüphane; `mvn install` ile yerel depoya kurulur. Maven amaçlarının kısa açıklaması bu sınıfta yorum olarak durur |
| `Isletme/` | `Marka` projesini Maven bağımlılığı olarak kullanan uygulama (`Islem` sınıfı) |
| `RunProject/` | Maven'sız, düz bir Eclipse Java projesi: "Merhaba Dunya" yazan Swing penceresi |

## Teknolojiler

- Java 8
- Maven (`maven-compiler-plugin` 3.5.1)
- Gson 2.8.1 (`Marka`), JUnit 3.8.1 (`maven`)

## Çalıştırma

Bağımlılık örneği için önce kütüphaneyi kurup sonra onu kullanan projeyi derleyin:

```
cd Marka && mvn clean install
cd ../Isletme && mvn compile
```

Ardından `com.mustafaergan.isletme.Islem` sınıfını IDE'den çalıştırın.

`maven/` projesi için `mvn package` yeterlidir. `RunProject/` bir Maven projesi değildir; IDE'de `src` klasörünü kaynak klasörü yaparak `com.mustafaergan.Islem` sınıfını çalıştırabilirsiniz.
