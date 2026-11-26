Listaus Koha-Suomen tietovarannoista.

| Nimi | Kuvaus | Käyttöpaikka | Linkki tietovarantoon | Tietovarannon ID | 
| --- | --- | --- | --- | --- |
| Koha| Nykyinen tuotanto| | [Koha](https://github.com/KohaSuomi/Koha) | KOHA |
| Koha-22x| Versionvaihto 2023 | | [Koha](https://github.com/KohaSuomi/Koha-22x) | K22 |
| Koha-23x| Versionvaihto 2024 kevät | | [Koha-23x](https://github.com/KohaSuomi/Koha-23x) | K23 |
| Koha-24.05 | Versionvaihto 2024 syksy| | [Koha-24.05](https://github.com/KohaSuomi/Koha-24.05) | K24 |
| Koha-25x | Versionvaihto 2026 | | [Koha-25x](https://github.com/KohaSuomi/Koha-25x) | KS25 |
| Koha-26x | Versionvaihto 2027 | | [Koha-26x](https://github.com/KohaSuomi/Koha-26x) | KS26 |
| Koha-translations| Koha-Suomen käännökset | | [Koha](https://github.com/KohaSuomi/Koha) | KTRAN |
| Koha MARC Conversion Tool| Marc conversion tool | | [koha-suomi-marc-conversion-tool](https://github.com/KohaSuomi/koha-suomi-marc-conversion-tool) | KSMCT |
| KSMessaging | Suomi.fi -viestit ja e-kirjeet | | [koha-suomi-messaging](https://github.com/KohaSuomi/koha-suomi-messaging) | KSM |

Listaus Kohan kanssa käytössä olevista liitännäisistä. Kuvaukseen lisätty tieto, missä liitännäistä käytetään.

| Nimi | Kuvaus | Käyttöpaikka | Linkki tietovarantoon | Tietovarannon ID | 
| --- | --- | --- | --- | --- |
|Add MARC field 001 | When cataloguing a new biblio record, automatically add field 001 if it is missing, by using the record biblionumber. |Paikalliskannat, Täti | [koha-plugin-add-marc-field-001](https://github.com/KohaSuomi/koha-plugin-add-marc-field-001) | KPM001 |
|Authorised values endpoints | Adds enpoints for fetching/modifying Koha authorised values data | Paikalliskannat, Täti| [koha-plugin-authorised-values](https://github.com/KohaSuomi/koha-plugin-authorised-values) | KPAV | 
|Auto Framework Code | Automatically figure out what framework code should be used for a record | Paikalliskannat| [koha-plugin-auto-framework-code](https://github.com/KohaSuomi/koha-plugin-auto-framework-code) | KPAFC |
|borrowers/status endpoint | Adds borrowers/status authentication endpoint to Koha-Suomi REST API | Paikalliskannat| [koha-plugin-borrowersstatus](https://github.com/KohaSuomi/koha-plugin-borrowersstatus) | KPBS |
|Ceepos-kassaintegraatio | Ceepos-kassaintegraatio | Paikalliskannat (vain, jos Ceepos on käytössä)| [koha-plugin-ceepos-integration](https://github.com/KohaSuomi/koha-plugin-ceepos-integration) | KPCPU |
|Delete Biblio Components | When deleting a biblio record, automatically delete the component biblios | Paikalliskannat, Täti| [koha-plugin-delete-biblio-components](https://github.com/KohaSuomi/koha-plugin-delete-biblio-components) |  KPDELC |
|EDItX-plugin | Adds EDItX functionality to Koha | Paikalliskannat| [koha-plugin-editx](https://github.com/KohaSuomi/koha-plugin-editx) | KPEDX |
|Import remote biblios | Import and stage records from remote server | Täti| [koha-plugin-import-remote-biblios](https://github.com/KohaSuomi/koha-plugin-import-remote-biblios) | KPIRB |
|IntranetUserJS: Add links to record in Finna | Finna-verkkokirjastolinkkien lisääminen ostoskoriin (cart) ja tietuenäytölle. Konfiguroitava. Lisää kimppakohtainen URL-alkuosa määrittelyssä. | Paikalliskannat| [koha-plugin-intranetjs-cart-link-to-record-in-finna](https://github.com/KohaSuomi/koha-plugin-intranetjs-cart-link-to-record-in-finna) | |
|IntranetUserJS: Alphabetize/prioritize advanced search languages | Aakkostaa ja priorisoi kielivalikot tarkassa haussa. Konfiguroitavissa. | Paikalliskannat, Täti| [koha-plugin-intranetjs-alphabetize-lang-adv-search](https://github.com/KohaSuomi/koha-plugin-intranetjs-alphabetize-lang-adv-search) | |
|IntranetUserJS: Changes to search page | Muutokset tiedonhakuun (otsikot eri kielillä aineistotyyppi-, hyllytarkenne- ja ikärajavälilehdille tiedonhaussa. Lisätään alasvetovalikoihin YKL, UDK, Päivittyvä julkaisu ja Kausijulkaisu) | Paikalliskannat, Täti| [koha-plugin-intranetjs-changes-to-search-page](https://github.com/KohaSuomi/koha-plugin-intranetjs-changes-to-search-page) | |
|IntranetUserJS: Checkout report link | Linkki lainatilastoraporttiin tietueen pääsivulla G1109. Lisää Määrittely-osioon käytettävän raportin numero. | Paikalliskannat| [koha-plugin-intranetjs-checkout-report-link](https://github.com/KohaSuomi/koha-plugin-intranetjs-checkout-report-link) | KPJSCRL |
|IntranetUserJS: Generate PIN codes | Luo määritetyille asiakastyypeille nelinumeroiset PIN-koodit salasanaksi | Paikalliskannat| [koha-plugin-intranetjs-generate-pin](https://github.com/KohaSuomi/koha-plugin-intranetjs-generate-pin) |  |
|IntranetUserJS: HoldID | Varaustunnuksen generointi ja sen siirtäminen pois asiakasmääreistä | Paikalliskannat| [koha-plugin-intranetjs-holdid](https://github.com/KohaSuomi/koha-plugin-intranetjs-holdid) | |
|IntranetUserJS: ItemHistoryReportLink | Lisää niteet-sivulle kunkin niteen tietoihin suoran linkin raporttiin, joka hakee kyseisen niteen havainnot. Raportti on lisättävä raporttikirjastoon ja raportin numero tulee konfiguroida liitännäisen asetuksiin. | Paikalliskannat | [koha-plugin-intranetjs-item-history-report-link](https://github.com/KohaSuomi/koha-plugin-intranetjs-item-history-report-link) | |
|IntranetUserJS: Qslip keyboard shortcut | Alt+P tulostaa pikakuitin (tämän päivän lainat/QSLIP) lainaussivulla | Paikalliskannat| [koha-plugin-intranetjs-qslip-key-shortcut](https://github.com/KohaSuomi/koha-plugin-intranetjs-qslip-key-shortcut) | |
|IntranetUserJS: Remove excess spaces | Poistaa ylimääräisiä välilyöntejä asiakkaan muokkausnäytön kentistä, niteen muokkausnäytön kentistä, kausijulkaisun vastaanottonäytön kentistä ja uuden tilauksen niteen muokkausnäytön kentistä | Paikalliskannat, Täti| [koha-plugin-intranetjs-remove-excess-spaces](https://github.com/KohaSuomi/koha-plugin-intranetjs-remove-excess-spaces) | |
|IntranetUserJS: Restrict patron modification by category | Rajaa tiettyjen asiakastyyppien muokkaamisen vain superlibrarian-oikeudelle (estää virkailijoita muuttamasta määritetyn käyttäjän etunimeä, sukunimeä ja kirjastokortin numeroa ja luomasta uusia määritettyä tyyppiä olevia käyttäjiä ja muuttamasta olemassa olevia käyttäjiä näiksi tyypeiksi). Määritettävissä. | Paikalliskannat| [koha-plugin-intranetjs-restrict-patron-modification](https://github.com/KohaSuomi/koha-plugin-intranetjs-restrict-patron-modification) | |
|IntranetUserJS: SessionExpiryNotice | | | [koha-plugin-intranetjs-session-expiry-notice](https://github.com/KohaSuomi/koha-plugin-intranetjs-session-expiry-notice) | |
|IntranetUserJS: Set defaults for Koha fields and checkboxes | Asettaa Kohaan oletusarvoja eri kentille ja valintaruuduille. Määriteltävä. | Paikalliskannat| [koha-plugin-intranetjs-set-defaults](https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults) | |
|IntranetUserJS: Show borrower barcode | Show borrower barcode in the borrower account information page | Paikalliskannat| [koha-plugin-intranetjs-moremember-borrower-barcode](https://github.com/KohaSuomi/koha-plugin-intranetjs-moremember-borrower-barcode) | |
|IntranetUserJS: Transfers to receive patron info to checkmark | Muuttaa asiakastiedot vastaanotettavat kuljetukset-raportilla oikein-merkiksi  |Paikalliskannat| [koha-plugin-intranetjs-transferstoreceive-patron-info-checkmark](https://github.com/KohaSuomi/koha-plugin-intranetjs-transferstoreceive-patron-info-checkmark) | |
|IntranetUserJS: Trim Z39.50 search terms | Trim the author and title fields in the Z39.50 search | Paikalliskannat, Täti| [koha-plugin-intranetjs-trim-z3950-search](https://github.com/KohaSuomi/koha-plugin-intranetjs-trim-z3950-search) | KPJSZ3950 |
|IntranetUserJS: Validate mobile numbers and uncheck messaging preferences | Puhelinnumeron muodon tarkistus ja turhien email/sms-viestitäppien poisto. Konfiguroitava. | Paikalliskannat| [koha-plugin-intranetjs-validate-mobile-uncheck-message-transports](https://github.com/KohaSuomi/koha-plugin-intranetjs-validate-mobile-uncheck-message-transports) | |
|IntranetUserJS: Hakuapuri | Hakuun apua Finton sanastoista | Paikalliskannat, Täti| [koha-plugin-intranetjs-search-helpers](https://github.com/KohaSuomi/koha-plugin-intranetjs-search-helpers) | |
|IntranetUserJS: Hold statistics | Varaussivun tilastot | Paikalliskannat| [koha-plugin-intranetjs-hold-statistics](https://github.com/KohaSuomi/koha-plugin-intranetjs-hold-statistics) | |
|Koha Self Service Permission API | This plugin implements Self Service Permission API for use with the Toveri access control device | Paikalliskannat (vain Vaara ja Lumme)| [koha-plugin-self-service](https://github.com/KohaSuomi/koha-plugin-self-service) | KPSS |
|Laskutustyökalu | Laskutustyökalu laskujen lähetykseen | Paikalliskannat| [koha-plugin-overdue-tool](https://github.com/KohaSuomi/koha-plugin-overdue-tool) | KPODUE |
|Nalkutin | When cataloguing a biblio record, validate it against the Finnish National Library MARC21 format | Paikalliskannat, Täti| [koha-plugin-nalkutin](https://github.com/KohaSuomi/koha-plugin-nalkutin) | KPNAL |
|OKM-raportointityökalu | OKM-tilastojen luomiseen ja tarkasteluun tarkoitettu työkalu. | Paikalliskannat| [koha-plugin-OKM-stats](https://github.com/KohaSuomi/koha-plugin-OKM-stats) | KPOKM |
|Raportteri | Tilastojen keräämiseen ja lähettämiseen tarkoitettu plugin | Paikalliskannat (vain tarvittaessa) | [koha-plugin-report-services](https://github.com/KohaSuomi/koha-plugin-report-services) | KPREP |
|REST API plugin for Koha for discovery interfaces | This plugin implements API endpoints required for the integration of advanced discovery interfaces with Koha. | Paikalliskannat| [koha-plugin-rest-di](https://github.com/KohaSuomi/koha-plugin-rest-di) | KPRDI |
|SIPoHTTP | Adds SIPoHTTP support for Koha | Paikalliskannat| [koha-plugin-SIPoHTTP](https://github.com/KohaSuomi/koha-plugin-SIPoHTTP) | KPSOH |
|SMS::Send::Arena::Driver | Send SMS messages to Arena interface | Paikalliskannat (vain, jos Arena käytössä)| [koha-plugin-sms-send-arena-driver](https://github.com/KohaSuomi/koha-plugin-sms-send-arena-driver) | KPSMSA |
|SMS::Send::DNA::Driver | Send SMS messages to DNA Viestit interface | Paikalliskannat (vain, jos DNA käytössä)| [koha-plugin-sms-send-dna-driver](https://github.com/KohaSuomi/koha-plugin-sms-send-dna-driver) | KPSMSD |
|SMS::Send::LinkMobility::Driver | Send SMS messages to LinkMobility interface | Paikalliskannat (vain, jos LinkMobility käytössä)| [koha-plugin-sms-send-link-mobility-driver](https://github.com/KohaSuomi/koha-plugin-sms-send-link-mobility-driver) | KPSMSL |
|SMS::Send::Telia::Driver | Send SMS messages to Telia interface | Paikalliskannat (vain, jos Telia käytössä)| [koha-plugin-sms-send-telia-driver](https://github.com/KohaSuomi/koha-plugin-sms-send-telia-driver) | KPSMST |
|Sotuteekki | Lisää ja tarkista hetuja. | Paikalliskannat| [koha-plugin-ssn-provider](https://github.com/KohaSuomi/koha-plugin-ssn-provider) | KPSSN |
|Tarratulostustyökalu | Tee ja tulosta tarroja. | Paikalliskannat| [koha-plugin-visual-label-tool](https://github.com/KohaSuomi/koha-plugin-visual-label-tool) | KPVLT |
|Tietuesiirtäjä | Tietueiden lähetys ja vastaanotto Kohassa | Paikalliskannat, Täti| [koha-plugin-broadcast-biblios](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios) | KPBB |
|Tulosta ilmoituksia | Tulosta ilmoituksia |  Paikalliskannat (vain Siili, Helle ja Kyyti)| [koha-plugin-print-pdf-notices](https://github.com/KohaSuomi/koha-plugin-print-pdf-notices) | KPPDF |
|Vahva tunnistautuminen | Vahva tunnistautuminen |  Paikalliskannat | [koha-plugin-strong-identification](https://github.com/KohaSuomi/koha-plugin-strong-identification) | KPSID |