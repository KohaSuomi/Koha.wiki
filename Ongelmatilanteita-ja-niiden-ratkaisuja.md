## Kohan hidastuminen/jumiin meneminen
* Tietokannan taulussa on mahdollisesti table lock
* Tietokannassa on käynnissä jumiin jäänyt kysely
  * Tarkista löytyykö kannasta jokin pitkään kestänyt kysely
  * Pysäytä kysely ajamalla komento kill <kyselyn id>

## Tietueen avaaminen Kohassa johtaa 500 virheseen
* Tarkista onko tietue tuplana biblio- ja deletedbiblio-tauluissa

## Tietue ei indeksoidu

## Finna-haravointi ei toimi
* Tämä saattaa näkyä Kohan lokeissa seuraavana virheilmoituksena
  * DBIC result _type  isn't of the _type BiblioMetadata at /home/koha/Koha/Koha/BiblioUtils.pm line 149.
* Tarkista onko biblio- ja deletedbiblio-tauluissa tupla-arvoja
* Tarkista tietueen MARC (jos tarkka tietue ei ole tiedossa, tiedustele sitä Finnalta)
  * Tietueelta saattaa puuttua esim. 942-kentän osakentät