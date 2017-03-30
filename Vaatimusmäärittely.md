# Vaatimusmäärittely
## Sisällysluettelo
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-ja-profiilikuvaukset)
* [Sidosryhmäkuva](#sidosryhmäkuva)
* [Asiakaspolku](#asiakaspolku)
* [Yleinen käyttötapaus](#yleiset-käyttötapaukset)
* [Toiminnalliset vaatimukset](#palveluun-liittyvät-toiminnalliset-vaatimukset)
* [Ei-toiminnalliset vaatimukset](#palveluun-liittyvät-ei-toiminnalliset-vaatimukset)
* [MockUp](#mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet)
* [Testauksen vaatimukset](#testauksen-vaatimukset)
* [Lähteet](#dokumentit-standardit-ja-lähteet)

## Johdatus
### Palvelukuvaus
Tarkoituksena on suunnitella ohjelmisto, jolla opinnäytetyön arvioinnin voisi hoitaa sähköisesti.
### Vaatimusmäärittelyn tilaaja
Kyberturvallisuuslinjan koulutusvastaava Karo Saharinen.
### Vaatimusmäärittelyn toimittaja
Teo Häkkinen, K2177.

## Asiakastarina
Opiskelija on työstänyt opinnäytetyönsä ja se olisi tarkoitus saada arvioitua. Opiskelija kirjautuu arviointisovellukseen ja palauttaa opinnäytetyönsä. Parin päivän kuluttua opiskelija saa sähköpostia, jossa todetaan työssä olevan hieman korjattavaa. Opiskelija kirjautuu jälleen sovellukseen ja tarkastaa palautetusta työstä arvostelijoiden jättämät kommentit. Kommenttien ja ehdotusten avulla opiskelija tekee tarvittavat muutokset/parannukset ja merkitsee työnsä muokatuksi. Myöhemmin opiskelija saa ilmoituksen työn arvioinnin valmistumisesta.

## Sidosryhmät ja profiilikuvaukset
[Profiilikuvaukset](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Profiilikuvaukset)

## Sidosryhmäkuva
![Sidosryhmäkuva](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/Sidosryhmäkuva.png)

## Asiakaspolku
Opiskelija työstää opinnäytetyön tilaajalle, jonka hän lataa arviointipalveluun. Koulutusvastaava saa tiedon latauksesta ja opinnäytetyö siirtyy arvioitavaksi. Työ saa korjaus- ja parannusehdotuksia. Opiskelija uudistaa opinnäytetyönsä ehdotusten avustamana ja lähettää päivitetyn version arvioitavaksi uudelleen. Arviointi päättyy vasta siinä vaiheessa, kun opinnäytetyö todetaan valmiiksi.

![](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/Asiakaspolku.png)


## Yleiset käyttötapaukset
![](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/1.versio.png)

[Käyttötapaus 1](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Käyttötapaus-1)

![](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/Arviointi.png)

[Käyttötapaus 2](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Käyttötapaus-2)


## Palveluun liittyvät toiminnalliset vaatimukset
ID|Vaatimuksen kuvaus
--|--
TV001|Sovelluksen tulee ilmoittaa kuittauksesta.
TV002|Sovelluksen tulee ilmoittaa jos jokin ei tapahdu määräajassa.
TV003|Sovelluksen tulee hyväksyä opiskelijalta tiedostoina vain dokumentteja.
TV004|Opinnäytetyö pitää pystyä päivittämään/poistamaan.
TV005|Opinnäytetyö pitää olla luettavissa ilman erillisiä sovelluksia.
TV006|Opiskelijan tulee antaa vertaisarvioijan tiedot.
TV007|Opiskelijan tulee antaa opinnäytetyön tilaajan tiedot.
TV008|Opiskelijan pitää pystyä muuttamaan vertaisarvioijan tietoja.
TV009|Koulutusvastaavan pitää pystyä muokkaamaan arvioijien tietoja.
TV010|Arvosanojen keskiarvo käyttäjälle kahden desimaalin tarkkuudella


## Palveluun liittyvät ei-toiminnalliset vaatimukset
ID|Vaatimuksen kuvaus
--|--
ETV001|Tuki kaikille yleisimmille selaimille.
ETV002|Sähköposti-ilmoitus oleellisille osapuolille tapahtumista.
ETV003|Tietokannan varmuuskopiointi
ETV004|Sovelluksen pitää päästä JAMKin tietokantaan.
ETV005|Arvioinnin päätyttyä tiedot siirretään arkistoon.

### Suorituskyky
ID|Vaatimuksen kuvaus
--|--
SK001|Ruuhkanhallinta
SK002|Kevyt rakenne (vähän raskaita elementtejä, ei turhia animaatioita)

### Tietoturva
ID|Vaatimuksen kuvaus
--|--
TT001|Salattu yhteys
TT002|Kaksiosainen todennus

## MockUp-prototyyppi
![Fluid UI](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/fluid_logo.png)

[MockUp](https://www.fluidui.com/editor/live/livePreview/cF84c3gwTlNKYkt0Qlp1RjBTenR6MTNDTzhXZHc3aURUNQ)

## TouchPoint
![](https://raw.githubusercontent.com/K2177/Ohjelmistosuunnittelu/master/Images/TouchPoint.png)


## Tärkeimmät tunnistetut ominaisuudet
* [Ilmoitus määräajasta](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Ominaisuus-1)
* [Ensimmäinen tarkastus](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Ominaisuus-2)
* [Arvostelu](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Ominaisuus-3)

## Testauksen vaatimukset
### Testattavuus
ID|Vaatimuksen kuvaus|Kategoria
--|--|--
TV001|[Kuittaaminen](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Testitapaus-1)|Toiminnallinen vaatimus
TV004|[Opinnäytetyön poistaminen](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Testitapaus-2)|Toiminnallinen vaatimus
TV008|[Tietojen muuttaminen](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Testitapaus-3)|Toiminnallinen vaatimus
ETV001|[Selaimet](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Testitapaus-4)|Ei toiminnallinen vaatimus
SK001|[Ruuhkanhallinta](https://github.com/K2177/Ohjelmistosuunnittelu/wiki/Testitapaus-5)|Suorituskyky

## Dokumentit, standardit ja lähteet
*Lähteet*

Lähde|Kuvaus|Linkki
--|--|--
Wikipedia|Vaatimusmäärittely|https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusmäärittely