### Testitapaus ID: 5
* Testitapauksen suunnittelija: Teo Häkkinen
* Luontipvm : 30.3.2017
### Päivityshistoria
* Versio 1.0 - 30.3.2017 - Testitapaus luotu
### Testin kuvaus
Testataan ruuhkanhallintaa. Kuinka monta samanaikaista kirjautumista järjestelmä sietää.
### Lähde testille
Palvelulla on todennäköisesti ajoittain monta yhtäaikaista käyttäjää.
### Testin tavoite
Tutkia sovelluksen toimivuutta rasituksen alaisena.
### Alkutilanne: 
Palvelu pystyssä, mutta irti julkisesta liikenteestä.
### Testiaskeleet
Askel ja odotettu tulos
1. Rasitetaan sovellusta eriasteisilla hyökkäyksillä, pyritään samanaikaisesti kirjautumaan ja käyttämään sovellusta.
### Huomioitava testin aikana
* Missä vaiheessa kirjautuminen/käyttö ei toimi enää normaalisti?
### Testin lopputilanne
Sovelluksen toiminta pysyi vakaana x-määrään yhteyksiä asti.
### Testin "tuomio"/tulos:
* PASS: Sovellus toimii vaadittavan/tarpeellisen käyttäjämäärän alaisena.
* FAIL: Sovellus ei kestä vaadittavaa käyttäjämäärää