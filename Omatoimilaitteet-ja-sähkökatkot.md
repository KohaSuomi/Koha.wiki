Kerätään tänne toimittajien vastaukset siitä, miten omatoimikoneet reagoivat sähkökatkoihin.

## Mikroväylä
Tässä tietoa sähkökatkoksista ja niiden vaikutuksesta meidän toimittamaan omatoimijärjestelmään, sekä automaatteihin (alla siis puhutaan vain ohjausyksiköstä mutta sama pätee automaatteihinkin pitkälti)..

### Lähtökohta:

Omatoimen ohjausyksikön sisällä on Windows tietokone, jolla isoin rooli siinä toimiiko järjestelmä sähkökatkon jälkeen vain ei.


### Lyhyt sähkökatkos (alla 10-30 sekuntia)

Ohjausyksikön Windows tietokone sammuu, mutta ei todennäköisesti pysty käynnistymään, koska sen virtalähteen virrantaso ei ole ehtinyt kulumaan nollaan.

Toimenpide: Kirjastohenkilökunnan pitää käydä käynnistämässä pc ohjausyksikön sisältä (päävirrat 0ff/0 asentoon, odotetaan 40sec, päävirrat On/I asentoon, kone käynnistyy kun saa virrat)

 
### Pitkä sähkökatkos (yli 30 sekuntia)

Ohjausyksikön Windows tietokone sammuu ja kun sähköt palaavat se käynnistyy automaattisesti. Kun kone on käynnistynyt, käynnistyy omatoimiohjelma, joka käy käynnistyksen yhteydessä tarkistamassa hallintajärjestelmästä (bma.fi) mikä aikataulu juuri silloin on ja siirtyy sen mukaiseen tilaan (ot, auki, kiinni).

Sähkökatkon aikana meidän järjestelmän releet menevät virrattomaksi jolloin kaikki ohjauksen sähkölukolle häviävät. Lukkojen ohjaukset pitäisi olla kytketty siten (sähkölukkoasentajan toimesta), että kun releohjaukset häviävät ovet menevät lukkoon. Tämä on kuitenkin hyvä teidän varmistaa teidän sähkölukkotoimittajalta tai HALLITULLA testillä, me opastamme tässä lisää, kuinka se tehdään.

 
### Sähkökatkosten aiheuttamat riskit/ongelmat

Sähkökatkokset lisäävät riskiä laiterikkoihin – ohjausyksikön pc on haavoittuvaisin, mutta myös virtalähteitä tai muuta laitteistoa voi mennä rikki, varsinkin ylijännite piikeistä, joita voi tulla kun sähkö tulevat takaisin
Sähkökatkot voivat aiheuttaa Windows tietokoneen Windows käyttöjärjestelmäongelmia, ts. Windows menee sekaisin ja ei osaa enää startata. Nämä tapahtuvat yleensä silloin, jos koneella on menossa Windows päivitys (pyritty ajastamaan yöaikaan päivitykset). Päivityksen keskellä tapahtuva sähkökatkos voi sekoittaa Windows käyttöjärjestelmän ja ei osaa enää käynnistyä.
 

Sähkökatkot aiheuttavat ongelmia myös verkkoyhteyksien muodossa. Voi olla, että meidän laitteisto toimii, niin kuin pitää, mutta se ei pääse verkkoon koska kirjaston kytkin tai jossain muualla palvelin on mennyt alas/vioittunut.

 
Joistain kirjastoista on tullut kyselyä, että voidaanko suorittaa sähkökatkostesti, että rakennuksesta ajetaan yht’äkkiä kaikki virrat alas…

Me emme suosittele tekemään sähkökatkostestiä käytännössä todellisella sähkökatkoksella. Me voimme teille koulutusmielessä järjestää sähkökatkoksen kaltaisen tilanteen!

Sähkökatkos/sähkökatkosharjoitus lisää aina laitehajoamis/Windows-ongelma -riskiä ja pahimmassa tapauksessa se tuo kirjastolle turhia lisäkuluja, kun joudutaan tulemaan paikanpäälle korjaamaan, jos käy niin huono tuuri.

UPS varavirtalaitteella saadaan sähkökatkosten varalle turvaa, laitteisto pysyy käynnissä ja voidaan välttää lyhyen (alle 10-30s) sähkökatkoksen tuomat ongelmat ja laiterikko riskin.

## LYNGSOE SYSTEMS

Ohjaukset on toteutettu niin, että jos sähköt katkeavat tai omatoimijärjestelmän ohjausyksikkö muusta syystä sammuu tai vikaantuu, menevät ovet lukkoon.  

Tietokoneille, jollainen on myös automaateissa ja kirjakaapeissa, ei sähköjen katkaiseminen tietokoneen käynnissä ollessa tee hyvää. Yleensä siitä ei aiheudu ongelmia, mutta riippuen siitä, mitä tietokone on sähkökatkon tapahtuessa tekemässä, saattaa käyttöjärjestelmä tai Lyngsoe Systemsin ohjelmistojen käyttämä tietokanta vioittua. Sähkökatkon päätyttyä automaatit ja omatoimikirjastojen ohjausyksiköt käynnistyvät automaattisesti, jos käyttöjärjestelmä on edelleen kunnossa. Tämän jälkeen käynnistyvät myöskin Lyngsoe Systemsin ohjelmistot, jos tietokanta/kannat ovat edelleen ehjät. 

Joissain kirjastoissa on hankittu UPS-laitteita turvaksi sähkökatkojen ja ukkosen varalta. Ne on tavallisesti toimittanut kirjaston tai kaupungin ICT-osasto tai ICT-yhteistyökumppani 

