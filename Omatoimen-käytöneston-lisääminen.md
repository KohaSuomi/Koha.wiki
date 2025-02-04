Jos käyttäjälle pitää lisätä omatoimen käytön esto, toimi seuraavasti:

1. Tee tukipyyntö-tiketti, jossa kerrotaan käyttäjän borrowernumber ja mille ajalle omatoimen käytönesto asetetaan.
2. Kehittäjät ajastavat käytöneston asettumaan estotauluun halutun päivän yöllä, jolloin se on aamulla jo voimassa omatoimen alkaessa.
3. Tarkista käytöneston alkamisaamuna raportilla ```SELECT * FROM borrower_ss_blocks WHERE borrowernumber = <<borrowernumber>>```, että käytönesto on olemassa.
4. Jos käytönestoa ei ole syntynyt, kommentoi tieto tikettiin, jolloin käytönesto ajetaan uudelleen käsin heti kun ehditään.