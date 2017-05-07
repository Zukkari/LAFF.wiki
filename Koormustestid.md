# Koormustestid
## Lost & Found Foundation'i tulemused enne optimeerimist
Enne optimeerimist peamist probleemi valmistas kindlasti postitus lehekülg, mis endas sisaldabki enamuse veebirakenduse sisust. 
Kuna enamus optimeerimisest tehti enne, kui jõudlusteste, on vähe informatsiooni, kuidas veebirakendus talus suuremaid pingeid enne. 
![](http://i.imgur.com/2bTavSR.png)
Ülevalpool asuv pilt kujutab ette Jmeter'i abil 20 virtuaalse kasutajaga ühekordsel läbimisel postituste lehekülge ja mõndasid alamlehekülgi. Nagu näha laadis postituste lehekülg väga aeglaselt, maksimaalselt peaaegu 7 sekundit ja keskmiselt üle 3 sekundi. Ülikooli serveri suure koormatuse tõttu oli vahepeal sarnase testi maksimaalne näitaja üle 8 sekundi (paraku pole säilinud ekraanitõmmist sellest).


## Testplaan
**Allpoololev on testitud juba optimeeritud rakenduse peal**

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
* Kustutama enda lisatud postituse
* Kasutama otsingut suvalise sõne jaoks (tähtis on, et sõned on neljatähelised maksimaalselt ning erinevad, seega tulemused on tõesti erinevad, leht 0 postitusega laeb kiiremini kui leht 25 postitusega)
* Minema arendajatiimi tutvustavale lehele


### Koostatud testplaan
Testplaani koostamiseks kasutasime Jmeter'i recording controlleri abi

![](http://i.imgur.com/Jr3xHwc.png)

### Testplaani seletus
#### Request Defaults
Siia kirjutame algväärtuse testimiseks, kustkohast see algab. Meie juhul https://lostaf.cs.ut.ee/. 
Defaultsi kasutamine aitab meil edaspidi vältida kordusi serveri nime kirjutades

#### Once Only Controller 
Selle kasutame sisse logimiseks, vajalik selleks, et logida iga threadiga (kasutajaga) vaid korra, logimine pole funktsionaalsus, mida testitakse. Selle all on logimisvorm - vorm, mis autoriseerides ette tuleb ja autoriseerumine ise - kasutaja andmete saatmine serverisse.

#### Regular Expression Extractor
See aitab meil pääseda läbi serveri token kaitses. Igal sisselogimisel peab kasutama erinevat tokenit, seega ei saa me panna ühe fikseeritud väärtuse tokenile ja loota, et sisenemine saidile õnnestub. Seega, me logides iga kord jätame õige tokeni meelde ja suuname just selle edasi, et server ei arvaks, et me oleme ründajad.

#### 450/lisamiseLeht - liikumine postituste lisamise lehele
#### 451/PostituseÜleslaadimine - juhusliku sõne generaatoriga loodud sisuga lehe üleslaadimine veebirakendusse
#### 453/PostitusLehele - liikumine postituse lehele enda postitust vaatama
#### 454/kasutajaHääled - see on päring, mida peab tegema selleks, et saada adekvaatselt postitusi hinnata, seega ei saa seda välja lõigata
#### 499/upVote - Testkasutaja võtab kindla postituse ja tõstab selle reitingu 1 võrra
#### 500/downVote - Testkasutaja võtab sama postituse ja alandab reitingu 2 võrra (eelolev samm tühistatakse)
#### 501/neutralVote - Testkasutaja vajutab uuesti "downvote" nupule ja tema hääl tühistatakse (muutub neutraalseks)
#### 503/profile/noname - Testkasutaja liigub enda profiililehele
#### 518/kustutaPostitus - Testkasutaja kustutab eelpoolloodud postituse
#### 506/search - Testkasutaja testib otsingut suvalise 4 tähelise sõnega
#### 507/meist - Testkasutaja liigub arendajaid tutvustavale leheküljele
#### Summary Report/Response Time Graph/View Results in Table/Graph Results - testide tulemuste kujutamine
#### Constant Throughput Timer - Taimer, mis määrab, mitu tegevust tehakse minutis ühe kasutaja (threadi) poolt. Meie juhul peab tegevus toimuma kord 10 sekundi jooksul ehk minutis 6 tegevust. 

### Tulemused pärast optimeerimist
**Ülevaatlikumate tulemuste saamiseks jooksutati teste erinevalt**

Märgitud on testi alguse kellaeg, kuna serveri kiirus sõltub kõvasti kellaajast ja sellest, kui koormatud see on

#### Case 1: 20 kasutajat, ilma taimerita, iga kasutaja kordab kõiki tegevusi (v.a logimine) 100 korda - 05.05.2017 16.46
![](http://i.imgur.com/JJ9h9EG.png)
Nagu näha keskmine aeg ja maksimaalne aeg võrreldes esimese testiga on märkimisväärselt paranenud. Eriti postituse lehekülje laadimine. Keskmiselt 194 ms jooksul. Märkimisväärne võit võrreldes optimiseerimiseelsete tulemustega.

![](http://i.imgur.com/EcNoaFI.png)
Antud testi sümboliseeriv graafik, intervalliks on võetud 5000 ms 

#### Case 2: 20 kasutajat taimerita ühekordne test - 05.05.2017 17.27
![](http://i.imgur.com/PWkOsmB.png)

Antud test on loodud selleks, et võrrelda täpselt samadel tingimustel (v.a kellaeg) postituse lehekülje laadimist kõige esimese testiga (optimeerimiseelne).

![](http://i.imgur.com/8rn3K6k.png)
Testi kujutav graafik, intervall 100 ms

Nagu näha tulemused on sarnased Case 1'ga

#### Case 3: 20 kasutajat koos taimegia (intervall 10 sekundit iga tegevuse vahel) 20 kordusega - algus 05.05.2017 17.33,  lõpp 05.05.2017 18.09
![](http://i.imgur.com/VEpUkMP.png)
Nagu näha, antud testi puhul näitab veebirakendus palju halvemaid tulemusi, kui teiste puhul. Võimalik, et see on seotud pika intervalliga (peaaegu 37 minutit), mille jooksul test tehti. Neid tulemusi võiks pidada kõige lähedamateks reaalsele olukorrale, kuna koormus veebirakendusele on pidev ja pikaajaline ning see kujutab endast olukorda, kuidas reaalselt veebirakendus koormust hakkab taluma.

![](http://i.imgur.com/syRX4kw.png)
Eriti pakuvad huvi profiili lehele (punakas-pruun) ja postituste lehe laadimine (lilla). Üldiselt püsivad nad enamuse ajast stabiilselt sõltumata koormusest, aga vahepeal hüppavad järsku mõneks minutiks. Keeruline on öelda, millest selline "hüpe" tingitud on. Võimalik, et koormusega ülikooli serveris.

### Online koormus test 100 kasutajaga 5 minuti jooksul - testitakse postituste lehekülge
Laadimise aeg ei sõltu eriti kasutajate arvust ja on keskmiselt 600-750 ms nagu ka Case 3 näitas
Kasutajate arvu ja lehekülje laadimisaja graafik 
![](http://i.imgur.com/ZJ2CoL9.png)
![](http://i.imgur.com/UbiLlQx.png)









