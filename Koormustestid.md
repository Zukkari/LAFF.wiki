# Koormustestid
## Lost & Found Foundation'i tulemused enne optimeerimist
![](http://imgur.com/SqBhJbqhttp://imgur.com/SqBhJbq)

Antud test oli tehtud kasutades [Online stress testi]( http://loadimpact.com/)
* Testiti 50 virtuaalkasutajaga. 
* Nagu näha serveri vastuse aeg kasutajate suurenedes suhteliselt ei muutunud.
* Saadetud andmete maht 50 kasutaja peale on alla 3 MB, seega antud aspekt optimiseerimist ei vaja.
* Aspekt, mis vajab parandamist, on päringute arv, mida optimiseerimise käigus vähendatakse

## Testplaan
Kuna Online stress test on tasuline resurss, teeme enda põhilisi stress teste kasutades JMeter 3.2 tarkvara.

### Kuidas testimine toimub?
JMeter'i abil tehakse 20 threadi (virtuaalset kasutajat), neid lastakse serverisse 0,1 sekundilise intervalliga. 
Iga kasutaja peab tegema järgmisi tegevusi:
* Logima keskkonda sisse (suunatakse pealehele)
* Minema postituste lehele
* Ühe postituse reitingut tõstma ja siis sama postituse reitingu alandama (kuna kasutaja siseneb üks ja see sama, siis vaja, et lõppude lõpuks oleks tulemus selline nagu oli enne testi)
* Minema lisa postituse lehele
* Lisama suvalise sisuga postituse lehele
* Minema enda profiililehele
* Minema arendajatiimi tutvustavale lehele
* Kasutama otsingut suvalise sõne jaoks (näiteks like)
* Kustutama lisatud postitust
* Välja logima
