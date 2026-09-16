Tässä dokumentissa kerrotaan, miten integraatiot Kohaan hoidetaan, miten integraatioihin käytettäviä rajapintoja avataan ja suljetaan sekä listataan erilaiset integraatiot kimpoittain.

Kohaan tehtävien integraatioiden kehitys ja käyttöönotot alkavat aina "kick-off" palaverilla. Katso erillinen [uusien integraatioiden ohje](https://koha-suomi.fi/dokumentaatio/uudet_integraatiot/). Automaattien ja ovikoneiden kytkemiseksi Kohaan kick-offia ei tarvita. Siihen on olemassa hyvin vakiintunut toimintamalli, joka on kuvattu erillisessä [SIP2-tunnusten käsittelyohjeessa](https://koha-suomi.fi/dokumentaatio/automaatit/#sip2-tunnusten-k%C3%A4sittelyohje).

## Rajapintojen avaaminen ja sulkeminen

Integraation tyypistä riippuen voidaan tarvita erilaisia toimenpiteitä. Rajapintaosoitteet saa tarvittaessa Koha-Suomelta. Muista aina päivittää Integraatiot-dokumentti ja informoida Koha-Suomea mahdollisista integraatioiden muutoksista.

### Rajapintojen avaaminen

- Jos integraatioon käytetään borrowers/status rajapintaa, pelkkä rajapintaosoitteiden toimittaminen integroitavan järjestelmän toimittajalle riittää. 
- Jos integraatioon käytetään oauthia + patrons/* (tai muita) endpointteja, tarvitaan riittävillä oikeuksilla oleva käyttäjätunnus ja sille API-avaimet eli client id (asiakkaan tunnus) ja client secret (avain). Pääkäyttäjä voi luoda avaimet Kohassa asiakastietojen "Muita toimintoja" -> "Hallinnoi API-avaimia" -> "Luo uusi client-id/secret -pari" -toiminnolla. Anna avaimelle kuvaus ja toimita clientid ja secret integroitavan järjestelmän toimittajalle onetimesecretillä tai turvasähköpostina. Huolehdithan ettei tunnus ole käytettävissä ennenkuin vastaanottaja vahvistaa saaneensa avaimet. Voit esimerkiksi antaa tunnukselle oikeudet vasta vahvistuksen jälkeen.
- Jos integraatioon käytetään SIP2oHTTPS:ää, pääkäyttäjä luo tunnuksen automaatille/ovikoneelle/Smartboxille [SIP2-tunnusten käsittelyohjeen](https://koha-suomi.fi/dokumentaatio/automaatit/#sip2-tunnusten-k%C3%A4sittelyohje) mukaisesti.
- Jos integraatioon käytetään Finna-APIa, täytyy asia hoitaa Finnan ja/tai palveluntarjoajan kanssa. Pääkäyttäjät tai Finna-pääkäyttäjät voivat hoitaa tämän. Kohan päässä palvelun tai laitteen käyttöönotto ei aiheuta toimenpiteitä. 
- Jos asiakkaan tunnistautuminen perustuu korttiavaruuteen tai korttisarjaan, täytyy asia hoitaa palveluntarjoajan päässä. Varsinaista integraatiota Kohaan ei tässä tapauksessa ole eikä palvelun tai laitteen käyttöönotto aiheuta toimenpiteitä Kohan päässä. 
- Jos kehitysvaiheessa tarvitsee antaa pääsy Kohan liittymiin ulkopuolisille toimijoille, tarvitaan sitä varten asiakasvarmenne. Koha-Suomi voi toimittaa rajoitettuja asiakasvarmenteita tätä tarkoitusta varten, kimpan henkilöstön käyttöön tarkoitettua asiakasvarmennetta ei saa antaa ulkopuolisille.

#### API-avaimien säännöllinen kierrättäminen

API-aivaimet olisi hyvä vaihtaa säännöllisesti kerran vuodessa.

#### Integraatioiden tarvitsemat oikeudet

- Finna (Discovery interface)
  - [koha-plugin-rest-di](https://github.com/NatLibFi/koha-plugin-rest-di?tab=readme-ov-file#required-user-permissions)
- Kaupunkisovellus (Hion Digital)
  - remaining_circulation_permissions
  - catalogue
  - view_borrower_infos_from_any_libraries
  - reserveforothers
- Kellutin
  - catalogue
  - report
- Puppe/Hankintakanava
  - catalogue
  - editcatalogue
  - budget_manage_all
  - order_manage
  - order_manage_all
  - vendors_manage
  - place_holds
  - plugins_report
  - edi_manage
- Toshiba MyPC
  - manage_patron_categories
  - api_validate_password
  - list_borrowers
  - view_borrower_infos_from_any_libraries
- Tunnistamo
  - borrowers
- Webkake
  - remaining_circulation_permissions
  - borrowers

### Rajapintojen sulkeminen

Joissain tapauksissa integroituja palveluja tai laitteita voi poistua käytöstä. Alapuolella tällaisten tapausten varalle toimintaohjeet.

- Jos integraatioon käytetään borrowers/status rajapintaa, on sulkeminen aina palveluntarjoajan homma. Kohan päästä palvelun tai laitteen poistaminen käytöstä ei aiheuta toimenpiteitä.
- Jos integraatioon käytetään oauthia + patrons/* (tai muita) endpointteja, niin sulkeminen voidaan tehdä perumalla palveluun tai laitteeseen liitetyn käyttäjätunnuksen API-avain tai poistamalla tunnus Kohasta. Pääkäyttäjät voivat hoitaa tämän.
- Jos integraatioon käytetään SIP2oHTTPS:ää, voidaan palvelun tai laitteen käyttämä tunnus poistaa Kohasta. Pääkäyttäjät voivat poistaa tunnuksen. Tässä tapauksessa tarvitsee avata myös tiketti tunnuksen poistamisesta, jotta tunnus voidaan poistaa myös SIP-palvelimelta. Jos tunnus halutaan säilyttää lokitietoja varten, voi siltä ottaa pois käyttäjäoikeudet, vaihtaa salasanan ja merkitä huomautuksiin, että tunnus ei ole käytössä. 
- Jos integraatioon käytetään Finna-APIa, täytyy asia hoitaa Finnan ja/tai palveluntarjoajan kanssa. Pääkäyttäjät tai Finna-pääkäyttäjät voivat hoitaa tämän. Kohan päässä palvelun tai laitteen poistaminen käytöstä ei aiheuta toimenpiteitä.
- Jos asiakkaan tunnistautuminen perustuu korttiavaruuteen tai korttisarjaan, täytyy asia hoitaa palveluntarjoajan päässä. Varsinaista integraatiota Kohaan ei tässä tapauksessa ole eikä palvelun tai laitteen poistaminen käytöstä aiheuta toimenpiteitä Kohan päässä.

## Kimppojen integraatiot

Alapuolella on listattuna Koha-kimppojen järjestelmäintegraatiot kimpoittain.

### Helle (09/2026)

__Koha-API__

* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Hublet - Koha-API borrowers/status
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages / IPSEC SIP2
* Viddla - Koha-API borrowers/status
* CloudNine - Koha-API borrowers/status
* Cineast - Koha-API borrowers/status


__Finna-API__

* Biblio - Finna-API
* Medici.tv - Finna-API
* PressReader - Finna API

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX 
* Kirjavälityksen verkkokauppa - EDItX

__Asiakasviestintä__

* Kirjeet - Print plugin, ei integraatiota
* Sähköpostit - Postfix relay, palvelukanava.fi
* Tekstiviestit - Telia

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota
* Naxos Music Library Jazz - korttiavaruus, ei integraatiota
* Naxos Music Library World - korttiavaruus, ei integraatiota

### Kirkes (5/2026)

__Koha-API__

* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Cineast - Koha-API borrowers/status
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages
* Kirjastokorttitulostus (Canon) - Koha-API borrowers/status
* Puppe - Koha-API acquisitions/funds, acquisitions/orders 
* MyPC - Koha-API oauth/token, auth/password/validation, patrons, patron_categories

__Finna-API__

* Medici-TV - Finna-API
* Rockway - Finna-API

__Hankinta__

* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX
* Hankintaportaali - EDItX

__Asiakasviestintä__

* Kirjeet (Suomi.fi) - KSMessaging, iPostPDF
* Sähköpostit - Postfix relay, palvelukanava.fi
* Tekstiviestit - Telia Kontakti SMS Sovellusten viestintäpalvelu

__Laskutus__

* Lowell
* Sarastia/S365T (Finvoice 3.0)
* Provincia/Raindance (CGI, Finvoice 3.0) 
* Monetra

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota
* Naxos Video Library - korttiavaruus, ei integraatiota

### Kyyti

__Finna-API__

* PressReader - Finna API

__Koha-API__

* Finna Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Haminan kaupunkisovellus (Hion Digital [ent. Geniem oy]) - Koha-API ?
* Cineast - Koha-API borrowers/status
* Kouvolan kaupunkisovellus (Punosmobile) - Koha-API borrowers/status
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages
* Timmi (Kouvola) - Koha-API borrowers/status
* Kirjastokorttitulostus (Kouvola, Kotka) - Koha-API borrowers/status, Canon

__Hankinta__

* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa EDItX
* Hankintaportaali EDItX

__Asiakasviestintä__

* Kirjeet - KSMessaging iPost/EPL, Posti Messaging / Print-plugin, ei integraatiota
* Tekstiviestit - ArenaInteractive oy
* Sähköpostit - Postfix relay, palvelukanava.fi

### Lappi (7.10.2025)

__Koha-API__

* Ceepos - Koha-API 
* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Hublet - Koha-API borrowers/status
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages
* Varaamo - Koha-API borrowers/status
* Cineast - Koha-API borrowers/status
* WebKake - Koha-API
* Smartbox - Koha-API sipmessages

__Finna-API__

* Medici.tv - Finna-API
* OverDrive - Finna API
* PressReader - Finna API
* Rockway - Finna-API
* ePress - IP-tunnistautuminen

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX

__Asiakasviestintä__

* Tekstiviestit - Link Mobility
* Kirjeet - KSMessaging iPostEPL, Posti messaging
* Sähköpostit - Postfix relay, palvelukanava.fi

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota

### Lastu (05/26)

__Koha-API__
* Cineast - Koha-API borrowers/status
* Hublet - Koha-API borrowers/status
* Finna - Koha-API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Lainaus- ja palautusautomaatit sekä ovikoneet (Lyngsoe & Mikro-Väylä) - Koha-API sipmessages
* Puppe - Koha-API
* Timmi - Koha-API borrowers/status

__Finna-API__

* PressReader

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX

__Laskutus__
* Raindance (CGI)

__Raportteri__
* RFID-harava -ohjelma

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus
* Naxos Music Library Jazz - korttiavaruus
* Rockway - korttiavaruus

__Asiakasviestintä__

* Tekstiviestit - DNA
* Kirjeet - Suomi.fi - KSMessaging/iPostPDF
* Sähköpostit - Postfix relay, palvelukanava.fi

### Lumme

__Koha-API__

* ePress - Koha-API borrowers/status
* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Hublet - Koha-API borrowers/status
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages
* Cineast - Koha-API borrowers/status
* Puppe (hankinnan saapumiskäsittely) - Koha-API acquisitions/funds, acquisitions/orders

__Finna-API__

* PressReader - Finna API

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX

__Asiakasviestintä__

* Kirjeet - KSMessaging iPostPDF, Posti messaging
* Tekstiviestit - Link Mobility
* Sähköpostit - Postfix relay, palvelukanava.fi

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota
* Naxos Music Library Jazz - korttiavaruus, ei integraatiota
* RedFox-sanakirjapalvelu -korttiavaruus, ei integraatiota

### OUTI (5/2026)

__Koha-API__

* Ceepos - Koha-API
* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha-API sipmessages
* Cineast - Koha-API borrowers/status
* Timmi - Koha-API borrowers/status
* WebKake - Koha-API (Poistuu käytöstä 5/2026)
* Aikalocker, palvelulokero - Koha-API borrowers/status

__Finna-API__

* Medici.tv - Finna API
* PressReader - Finna API
* Rockway - Finna API
* ePress - IP-tunnistautuminen

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX
* Puppe-tilaustenvastaanottotyökalu - Koha-API

__Asiakasviestintä__

* Kirjeet - KSMessaging iPostEPL, Posti messaging
* Tekstiviestit - Link Mobility
* Sähköpostit - Postfix relay, palvelukanava.fi

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota

__Laskutus__

* Monetra/Oulun kaupunki (Finvoice 3.0)
* Monetra/Raahen kaupunki (Finvoice 3.0)

### Siili (05/2026)

__Koha-API__

* Finna - Koha-API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* uusi Siilinjärvi kuntasovellus (Peanuts Group Oy, otettu käyttöön 21.8.2026) - Koha-API
* Lainaus- ja palautusautomaatit - Koha-API sipmessages
* Viddla - Koha-API borrowers/status

__Hankinta__

* Hankintaportaali - EDItX

__Asiakasviestintä__

* Sähköpostit - Postfix relay, palvelukanava.fi
* Tekstiviestit - LINK Mobility
* Kirjeet - Print-plugin, ei integraatiota

__Laskutus__

* ei integraatiota

### Vaara

__Koha-API__

* Ceepos - Koha-API
* Cineast - Koha-API borrowers/status
* Finna - Koha API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Joensuun kaupunkisovellus (HionDigital) - Koha-API
* Lainaus- ja palautusautomaatit sekä ovikoneet - Koha API sipmessages, IPSEC/SIP2
* Toveri-ovikoneet - Koha-API sstatus, Toveri-plugin
* WebKake - Koha-API
* Puppe (hankinnan saapumiskäsittely, tilausten luominen) - Koha-API acquisitions/funds, acquisitions/orders

__Finna-API__

* PressReader - Finna API
* Rockway-musiikkikoulu - Finna API

__Hankinta__

* Hankintaportaali - EDItX
* Kirjastopalvelun verkkokauppa - EDItX
* Kirjavälityksen verkkokauppa - EDItX

__Asiakasviestintä__

* Tekstiviestit - LinkMobility
* Sähköposti - Postfix relay, palvelukanava.fi
* Suomi.fi - KSMessaging/iPostPDF
* Kirjeet - KSMessaging/iPostEPL

__Muut (ei integraatiota)__

* Naxos Music Library - korttiavaruus, ei integraatiota
* Naxos Music Library Jazz - korttiavaruus, ei integraatiota
* Naxos Video Library - korttiavaruus, ei integraatiota

### Vaski

__Koha-API__

* Cineast - Koha-API borrowers/status
* Finna - Koha-API, kirjautuneen käyttäjän toiminnot ja saatavuustiedot / OAI-PMH
* Hublet - Koha-API borrowers/status
* Kellutin - Koha-API transfers
* Kirjastokorttitulostus - Koha-API borrowers/status, Canon
* Lainaus- ja palautusautomaatit, ovikoneet, Aikalocker (ent. Smartbox) - Koha-API sipmessages
* MyPC - Koha-API oauth/token, auth/password/validation, patrons, patron_categories
* Optima Locker - Koha-API borrowers/status
* Puppe (hankinnan saapumiskäsittely, tilausten luominen) - Koha-API acquisitions/funds, acquisitions/orders, holds
* Tunnistamo - Koha-API oauth, patrons/*

__Finna-API__

* PressReader - Finna-API
* Promentor - Finna-API
* Rockway - Finna-API
* Turku-sovellus - Finna-API

__Hankinta__

* Kirjastopalvelun verkkokauppa (Aarre) - EDItX
* Kirjavälityksen verkkokauppa (Kirjaväylä) - EDItX
* Hankintaportaali - EDItX

__Asiakasviestintä__

* Tekstiviestit - DNA
* Sähköposti - Postfix relay, palvelukanava.fi
* Kirjeet - KSMessaging iPostEPL, Posti Messaging

__Laskutus__

* Revire (ent. Suomen Kuntaperintä) ja Svea-perintä - Finvoice3

__Raportteri__
* Emaileri
* Kellutin (Weasel)
* Puppe (Broomworks)
* Rfid-harava -ohjelma
* Turun kaupungin Tietovarasto
