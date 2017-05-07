## Optieerimine
# Näitjad enne optimeerimist:

![mobile](https://i.imgur.com/SXdOH2N.png)
![desktop](https://i.imgur.com/kkfumU4.png)
![stats](http://i.imgur.com/SqBhJbq.png)

# Võtted kasutatud optimeerimiseks:
- Javascripti minimeerimine
- CSS minimeerimine
- Lisasine failidele ka 'EXPIRE' headerid, et staatilisi faile korduvalt ei laetaks
- Optimeerisime pilte (surusime kokku)
- Failide saatmiseks kasutatakse nüüd ka g-zip failide suuruse vähendamiseks.
- Päringute arvu vähendamiseks: kasutaja hääled (nii upvote kui downvote) laetakse nüüd ühe korraga, postituste reiting on eellaetud (endiselt iga postituse kohta tehti päring), longpollingut veidi modifitseeritud, et see kiiremini laeks

# Mida me ei saa teha:
- Minimeerida HTML - php kasutamise tõttu (selle asemel kasutame serveril g-zip)
- Laadida javascripti siis, kui leht on laaditud. See on tehtav mõnede scriptide puhul, kuid teised nõuavad laadimist siis kui leht laeb, kuna neid käivitatakse lehe laadimise ajal.
- Mõnel teisel lehel on ka piltide optimeerimine - tegime seda ja selle käigus piltide suurused tegelikult tõusid veelgi, seega võte ei omanud mingit mõtet
- Laadida css lehe laadimise lõpus, kuna siis hakkab lehe sisu hüppama, mida ei tohiks juhtuda.


Viimast proovisime erinevalt parandada, preloud justkui lahendas meie probleemi ja mõni leht sai isegi 100%
![](http://i.imgur.com/FzWozhH.png)
Paraku antud lahendus töötas korrektselt vaid Chrome veebilehitsejas, teised veebilehitsejad ei saanud css'i korrektselt ära laadida, seega pidime antud lahendusest loobuma.

# Lehe näitajad peale optimeerimist:
![mobiil](https://i.imgur.com/k7Bf0fZ.png)
![desktop](https://i.imgur.com/VPds8m4.png)


# YSlow näitajad pärast optimeerimist (kõik põhilised lehed)
### Postituste leht
![postituste leht](http://i.imgur.com/gR8FJ1W.png)
Javascript on tehtud väikseks, aga validaatorile ei meeldi, et kasutatud on script tage. Paraku teatud scripti osad peavad jooksma just teatud kohas, seega selliste tagide kasutamine on vältimatu!
### Pealeht
![pealeht](http://i.imgur.com/sAcTcwQ.png)
### Postituste lisamise leht
![postituse lisamine](http://i.imgur.com/igCB1mp.png)
### Meid tutvustav leht
![meist](http://i.imgur.com/3bsWUYQ.png)
Antud lehekülg saab vähem punkte google mapsi tõttu, kuna see teeb palju requeste ja üldse tekitab peavalu
### Profiilileht
![profiilileht](http://i.imgur.com/D8mR80r.png)


