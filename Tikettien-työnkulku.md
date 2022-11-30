Tikettien työnkulku menee suunnilleen seuraavasti:

## Bugit

* Kun ongelmaa on tutkittu ja kommentoitu -> **Kommentoitu**
   * Ongelma voi myös ratketa suoraan tässä vaiheessa, joten silloin -> **Ratkaisu ehdotettu**
* Kun ongelma on todettu toimenpiteitä vaativaksi (asiantuntijaryhmä, pääkäyttäjät, tuotepäällikkö tai kehittäjäryhmä), mutta sitä ei ole vielä vastuutettu kenellekkään -> **Tehtävä**
* Tuotepäällikkö/kehittäjäryhmä vastuuttavat **Tehtävä** -tilaisen tiketin hoitamisen, jolloin tiketti nimetään vastuuhenkilölle
* Kun ongelmaa selvitetään tai siihen on ratkaisu tekeillä, vastuutettu henkilö muuttaa tiketin -> **Työn alla**
* Kun ongelma on ratkaistu ja se pitää testata, vastuutettu henkilö muuttaa tiketin -> **Testattava**
* Tiketin avaaja testaa ratkaisun toimivuuden ja kommentoi tikettiä, vastuutettu henkilö muuttaa tiketin tilan kommenttien saannin jälkeen
   * jos vaatii lisää muutoksia, tilaksi takaisin -> **Työn alla** ja kun muutokset on tehty -> **Testattava**
   * jos vaatii päivityksen -> **Seuraavaan päivitykseen**
   * jos voidaan tehdä ilman päivitystä -> **Ratkaisu ehdotettu**
* Kun ongelma on ratkaistu ja viety tuotantoon, tiketin avaaja sulkee tiketin varmistettuaan korjauksen toimivuuden -> **Valmis**
* Jos ongelmaan on ratkaisu, mutta se saadaan tuotantoon esim. seuraavassa versionpäivityksessä -> **Odottaa** + siirretään tiketti Versionvaihto-repositorioon ja nimetään tiketin avaajalle, joka testaa ongelman versionpäivityksen valmisteluvaiheessa.

## Kehitysehdotukset

* Kun kehitysehdotus tehdään, laitetaan sille tilaksi -> **Asiantuntijaryhmään**
* Kun asiantuntijaryhmä on arvioinut, toteutetaanko ehdotus
  * Jos toteutetaan -> **Tehtävä**
  * Jos ei toteuteta -> **Valmis**
  * Jos toteutetaan yhteisössä -> **Odottaa** + siirretään tiketti Versionvaihto-repositorioon ja nimetään tiketin avaajalle, joka testaa ongelman versionpäivityksen valmisteluvaiheessa.
Kun ongelmaa selvitetään tai siihen on ratkaisu tekeillä, vastuutettu henkilö muuttaa tiketin -> **Työn alla**
* Kun kehitysehdotus on ratkaistu ja se pitää testata, vastuutettu henkilö muuttaa tiketin -> **Testattava**
* Kun kehitysehdotus on ratkaistu, tiketin avaaja ja 1-2 muun kimpan pääkäyttäjää testaa ratkaisun toimivuuden ja kommentoi tikettiä, vastuutettu henkilö muuttaa tiketin tilan
   * jos vaatii päivityksen -> **Seuraavaan päivitykseen**
   * jos voidaan tehdä ilman päivitystä -> **Ratkaisu ehdotettu**
* Kun kehitysehdotus on ratkaistu ja viety tuotantoon, tiketin avaaja sulkee tiketin varmistettuaan korjauksen toiminnan -> **Valmis**

## Tukipyynnöt

* Kun tukipyyntö tehdään, sille ei laiteta mitään tilaa
* Kehittäjäryhmä/tuotepäällikkö arvioi, onko pyyntö toteutettavissa ja millä aikataululla.
  * Jos tehtävissä ja ei ole tiettyä määräpäivää, vastuutetaan tukipyyntö toiselle viikon päivystäjistä ja laitetaan tilaksi -> **Tehtävä**
  * Jos tehtävässä on tietty määräpäivä, vastuutetaan tiketti kyseisen viikon päivystäjälle ja laitetaan tilaksi -> **Tehtävä**
* Kun tukipyyntö otetaan työn alle, vastuuhenkilö muuttaa tilaksi -> **Työn alla**
* Kun tukipyyntö on toteutettu, vastuuhenkilö muuttaa tilan
  * Jos vaatii testausta -> **Testattava**
  * Jos ei vaadi testausta -> **Ratkaisu ehdotettu**
* Tukipyynnön avaaja testaa tai tarkistaa, että haluttu toimenpide on toteutettu pyynnön mukaisesti.
  * Jos kaikki on kunnossa, muuttaa tukipyynnön avaaja tilaksi -> **Valmis**
  * Jos tukipyynnössä on vielä tehtävää, muuttaa tukipyynnön avaaja tilaksi -> **Kommentoitu**
* Jos tukipyyntö palautuu ratkaisijalle kommentoituna ja pitää tehdä lisää töitä, toistetaan yllä mainittuja vaiheita, kunnes tiketin avaaja hyväksyy lopputuloksen ja muuttaa tukipyynnön tilaksi -> **Valmis**