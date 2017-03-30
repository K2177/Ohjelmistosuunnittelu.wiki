### Testitapaus ID: 2
* Testitapauksen suunnittelija: Teo Häkkinen
* Luontipvm : 30.3.2017
### Päivityshistoria
* Versio 1.0 - 30.3.2017 - Testitapaus luotu
### Testin kuvaus
Testataan, että toimiiko opiskelijan opinnäytetyön poisto-ominaisuus.
### Lähde testille
Opiskelija on saattanut lähettää väärän dokumentin tai haluaa poistaa lähettämänsä opinnäytetyön muusta syystä. Tiedosto olisi siis hyvä saada järjestelmästä poistettua uutta lähetystä varten.
### Testin tavoite
Opiskelija saa opinnäytetyönsä poistettua.
### Alkutilanne: 
Opiskelijalla on järjestelmässä dokumenttitiedosto.
### Testiaskeleet
Askel + odotettu tulos
1. Poistetaan tiedosto. Tiedosto poistuu järjestelmästä.
2. Lähetetään uusi dokumentti. Järjestelmä näyttää uuden eikä vanhaa.
### Testin lopputilanne
Vanha opinnäytetyö on poistettu ja uusi on luettavissa/arvioitavissa.
### Testin "tuomio"/tulos:
* PASS: Vanha opinnäytetyö poissa ja tilalle saatu uusi.
* FAIL: Vanha opinnäytetyö edelleen järjestelmässä.