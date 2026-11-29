# AstroLog – Amatőr Csillagászati Észlelési Napló

## Problémafelvetés (Problem Statement)
Az amatőr csillagászok éjszakai megfigyeléseik során különböző típusú égitesteket észlelnek eltérő légköri körülmények (fényszennyezés) és műszerek mellett. Ezek a jegyzetek papíron könnyen elkallódnak, és nehéz visszakövetni, hogy egy-egy égitestet mikor sikerült először megfigyelni.

Az **AstroLog** egy konzolos Java alkalmazás, amely megoldja ezt a problémát: a felhasználó észlelési alkalmakat (**sessionöket**) indíthat alapértelmezett vagy egyéni távcsövével, rögzítheti a látott égitesteket, a program pedig automatikusan nyilvántartja az újonnan „feloldott” (legelőször látott) objektumokat, pontozza és rangsorolja az észleléseket, majd fájlba menti az adatokat.

## Készítő
* **Feule Egon**

## Előfeltételek (Prerequisites)
* **Java 17** vagy újabb JDK
* **Apache Maven 3.8+**

## Fordítás és futtatás (Build & Run)
A projekt tiszta letöltés (clean checkout) után az alábbi Maven parancsokkal fordítható és indítható a gyökérkönyvtárból:

```bash
mvn clean compile
mvn exec:java