## Optieerimine
# Näitjad enne optimeerimist:

![mobile](https://i.imgur.com/SXdOH2N.png)
![desktop](https://i.imgur.com/kkfumU4.png)
![stats](http://i.imgur.com/SqBhJbq.png)

# Võtted kasutatud optimeerimiseks:
- Javascripti minimeerimine
- CSS minimeerimine
- Lisasine failideele ka 'EXPIRE' headerid, et staatilisi faile korduvalt ei laetaks
- Optimeerisime pilte (surusime kokku)
- Failide saatmiseks kasutatakse nüüd ka g-zip failide suuruse vähendamiseks.

# Mida me ei saa teha:
- Minimeerida HTML - php kasutamise tõttu (selle asemel kasutame serveril g-zip)
- Laadida javascripti siis, kui leht on laaditud. See on tehtav mõnede scriptide puhul, kuid teised nõuavad laadimist siis kui leht laeb, kuna neid käivitatakse lehe laadimise ajal.
- Laadida css lehe laadimise lõpus, kuna siis hakkab lehe sisu hüppama, mida ei tohiks juhtuda.

# Lehe näitajad peale optimeerimist:
![mobiil](https://i.imgur.com/k7Bf0fZ.png)
![desktop](https://i.imgur.com/VPds8m4.png)