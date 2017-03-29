Opiskelija palauttaa opinnäytetyön ensimmäisen version.

![](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/UseCase1.png)

Laatija: Teo Häkkinen

### Käyttäjäroolit:
* Opiskelija - Luku- ja kirjoitusoikeudet.
* Arvostelija 1 - Luku- ja kirjoitusoikeudet.
### Esitiedot/ehdot	
Opiskelija tunnistautuu palveluun ja lähettää ensimmäisen version opinnäytetyöstään sovellukseen. Arvostelija saa ilmoituksen palautuksesta ja arvostelee opinnäytetyön.

### Käyttötapauksen kuvaus
1. Opiskelija lähettää opinnäytetyönsä sovellukseen.
2. Sovellus ilmoittaa arvostelijalle opinnäytetyön saapumisesta arvosteltavaksi.
3. Arvostelija kuittaa saaneensa opinnäytetyön arvosteluun.
### Poikkeukset
* Opinnäytetyön lähettämisen aikana tapahtuu virhe, (tiedonsiirto/vääränlainen tiedostotyyppi) järjestelmä ilmoittaa virheestä ja pyytää yrittämään uudelleen.
* Kuitatessa tulee virhe (oletettavasti yhteysvirhe), tulee ilmoitus virheestä ja kehottaa/pyytää kuittaamaan uudelleen.

### Lopputulos
Opinnäytetyön arvosteluprosessi on alkanut.