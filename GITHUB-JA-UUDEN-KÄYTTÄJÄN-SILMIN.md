Olen uusi käyttäjä, ja laitan oman edistymiseni myötä uusia merkintöjä tänne Wiki sivulleni, niin kauan kuin tämä projekti kiinnostaa.

## Commits historian siivous
Uudella käyttäjälle tulee opetellessa tapahtumahistoriaan paljon paljastavia merkintöjä, jotaka haluaisi poistaa näkyvistä kokonaan. Seuraavassa kerron kuinka se tapahtuu.

Klooanaa ropositio omalle koneellesi. Voit tehdä sen noista "Clone or download" painikkeista tai sitten omalta koneeltasi käsin komennolla:
```bash
git clone https://github.com/tunnuksesi/repositiosi.git
```
Seuraavaksi siirryt kiintolevylle ropositiosi nimiseen kansioon, ja suoritat komennon:
```bash
git reset --hard HEAD~1
```
Komento poistaa aina viimmeisimän merkinnän "Commits# historiastasi. Lopuksi saatat paikallisen tilanteen voimaan myös palvelimella:
```bash
git push origin HEAD --force
```
***

* Uuden preposition luominen.
* Prepositin muokkaaminen,
* Preposition poisto.
