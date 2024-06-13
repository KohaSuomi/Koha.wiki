## Finna-Koha -kirjanmerkit

Selaimeen voi luoda kirjanmerkin, jolla pääse siirtymään Finnan tietuesivulta Kohaan saman teoksen tietuesivulle tai varaussivulle.

Lisää uusi kirjanmerkki ja kopioi alta osoitteeksi alla oleva JavaScript-rimpsu. Rimpsuun kannattaa sitä ennen muokata kimpan tunnisteet oikeaksi outin tunnisteiden tilalle esim. muistiossa.

Finna-kirjanmerkki, jolla pääsee siirtymään Finnan tietuesivulta Kohan varaussivulle:
```
javascript:(function(){var path = window.location.href;if(path.includes("finna.fi/Record/")){ var tietueid = path.split("Record/outi.").pop().split(/[^0-9]/).reverse().pop();window.open('https://outi.koha-suomi.fi/cgi-bin/koha/reserve/request.pl?biblionumber=' + tietueid);}})()
```

Finna-kirjanmerkki, jolla pääsee siirtymään Finnan tietuesivulta Kohan tietuesivulle:

```
javascript:(function(){var path = window.location.href;if(path.includes("finna.fi/Record/")){ var tietueid = path.split("Record/outi.").pop().split(/[^0-9]/).reverse().pop();window.open('https://outi.koha-suomi.fi/cgi-bin/koha/catalogue/detail.pl?biblionumber=' + tietueid);}})()
```

Finna-Koha-kirjanmerkkien lisääminen 

 

## Vanhan kirjanmerkin päivitys 

Klikkaa hiiren oikealla näppäimellä muokattavaa kirjanmerkkiä ja valitse avautuvasta valikosta _Muokkaa kirjanmerkkiä_. 

Kopioi yltä haluamasi rimpsu (omaan kimppaan sopivaksi muokattuna) ja liitä kirjanmerkin se Osoite-kenttään vanhan tiedon päälle ja Tallenna. 

![Kirjanmerkin muokkaaminen](https://github.com/KohaSuomi/Koha/assets/33121325/f8653afa-6390-4df6-93e4-7f7f6cd97e49)
 

## Uuden kirjanmerkin lisäys 

Uuden kirjanmerkin lisääminen ns. tyhjästä onnistuu, jos näkyvillä on kirjanmerkkipalkki. Klikkaa tällöin hiiren oikealla näppäimellä kirjanmerkkipalkkia ja valitse avautuvasta valikosta _Lisää kirjanmerkki_. 

Anna kirjanmerkille nimi ja kopioi yltä haluamasi linkki (omaan kimppaan sopivaksi muokattuna) Osoite-kenttään. Tallenna sen jälkeen. 

 
![kuva](https://github.com/KohaSuomi/Koha/assets/33121325/00adb8f9-289e-4dea-8ba8-187d2ee9ba9f)
 

Jos kirjanmerkkipalkki ei ole näkyvissä, saa sen esille klikkaamalla selaimen osoiterivin viereistä tyhjää tilaa, jolloin avautuu valikko. Valitse sieltä Kirjanmerkkipalkki -> Näytä aina. 

Toinen reitti on kolmen viivan valikko oikeasta yläreunasta -> Kirjanmerkit – Näytä kirjanmerkkipalkki. 