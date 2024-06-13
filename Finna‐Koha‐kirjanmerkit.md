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
