# Kasutatud võtted

### 1. [Andmete surumine (3p)](https://courses.cs.ut.ee/2017/vl/spring/Main/AndmeteSurumine) - võte 2.1
Kui mingi kasutaja lisab andmebaasi informatsiooni (teisisõnu lisab uue postituse), teine kasutaja, kellel on avatud postituste lehekülg, näeb, et tekkis uus postitus ülesse. Kuvatakse kõige viimasem postitus, mis andmebaasi sisestati, seega kui sisestada mitu postitust, kuvatav postitus postituste lehel muutub (et kasutajat mitte üle ujutada uude postitustega). Lisaks muutub nüüd ka postituste number dünaamiliselt. Mõlema jaoks kasutatud long pollingut.

Töötab järgmiselt, kasutaja teeb päringut serverisse, päring jääb rippuma (võib igavesti rippuda, timeout puudub) ning kui server vastab, laetakse uut infot juurde. 

Javascript fail, mis pöördub serveri poole (asub (public/js/polling.js)
![](http://i.imgur.com/1NBS8Ji.png)

Vastust serverist vahendab AjaxController (asub (app/http/Controllers/AjaxController.php)
![](http://i.imgur.com/hYAUtky.png)

Uue info kuvamine kasutaja ekraanil
![](http://i.imgur.com/sVpz6is.png)

Võrguaktiivsuse monitooring, data pushi tähistab siin kaks viimast rida
![](http://i.imgur.com/WWX2YCv.png)

### 2. [Pangalingi kasutamine (3p)](https://courses.cs.ut.ee/2017/vl/spring/Main/PangalingiKasutamine) - võte 2.2

### 3. [Autentimine (ID-kaart) (6p)](https://courses.cs.ut.ee/2017/vl/spring/Main/Autentimine) - võte 3.1

### Funktsionaalsuseks enda profiili vaatamine eraldi lehel ja pangalingi kasutamine
# Iga etapi punktid
* [(X)HTML kehtivus (2p)](https://courses.cs.ut.ee/2017/vl/spring/Main/Kehtivus)
* Kujundus, sisu ja loogika on eraldatud (CSS, HTML, Javascript, server-side code, andmebaas) (2p)
* [CSS kehtivus (2p)](https://courses.cs.ut.ee/2017/vl/spring/Main/Kehtivus)
* Veebilehitsejate tugi (1p)
* Aknasuuruste tugi (1p)
* [Vastavus WCAG 2.0 standardile (Tase AA) (1p)](http://www.w3.org/TR/WCAG20/)
* Heade praktikate järgimine (3p)