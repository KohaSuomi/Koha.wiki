Tikettien työnkulku menee suunnilleen seuraavasti:

## Bugit

* Kun ongelmaa on tutkittu ja kommentoitu -> **Kommentoitu**
   * Ongelma voi myös ratketa suoraan tässä vaiheessa, joten silloin -> **Ratkaisu ehdotettu**
* Kun ongelma on todettu toimenpiteitä vaativaksi (asiantuntijaryhmä, pääkäyttäjät, tuotepäällikkö tai kehittäjäryhmä), mutta sitä ei ole vielä vastuutettu kenellekkään -> **Tehtävä**
* Tuotepäällikkö/kehittäjäryhmä vastuuttavat Tehtävä-statuksella olevan tiketin hoitamisen, jolloin tiketti nimetään vastuuhenkilölle
* Kun ongelmaa selvitetään tai siihen on ratkaisu tekeillä, vastuutettu henkilö muuttaa tiketin -> **Työn alla**
* Kun ongelma on ratkaistu ja se pitää testata, vastuutettu henkilö muuttaa tiketin -> **Testattava**
* Kun ongelma on ratkaistu ja tiketin avaaja on testannut ratkaisun toimivaksi, tiketin avaaja kommentoi testauksenta tulokseen ja vastuuhenkilö muuttaa tiketin tilan
   * jos vaatii päivityksen -> **Seuraavaan päivitykseen**
   * jos voidaan tehdä ilman päivitystä -> **Ratkaisu ehdotettu**
* Kun ongelma on ratkaistu ja viety tuotantoon, tiketin avaaja sulkee korjauksen testattuaan tiketin -> **Valmis**
* Jos ongelmaan on ratkaisu, mutta se saadaan tuotantoon esim. seuraavassa versionpäivityksessä -> **Odottaa** + siirretään tiketti Versionvaihto-repositorioon ja nimetään tiketin avaajalle, joka testaa ongelman versionpäivityksen valmisteluvaiheessa.

## Kehitysehdotukset

* Kun kehitysehdotus tehdään, laitetaan sille tilaksi -> **Asiantuntijaryhmään**
* Kun asiantuntijaryhmä on arvioinut, toteutetaanko ehdotus
   ** Jos toteutetaan -> ** Tehtävä**
   ** Jos ei toteuteta -> **Valmis**

## Tukipyynnöt