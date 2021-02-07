6-7.2.2021 muokatut vaiheet

Operaatio käynnistyy, kun yksikölle on osoitettu maali ja haluttu vaikutus.

* Valmistautuminen (viikkoja) 
* * Tiedustelu OSINT, mahdollisuuksien tunnistaminen ja luettelointi
* * passiivinen kyber + **"ei-kyber" tuki tarvittaessa**
* * Joukon kokoaminen: osaaminen ja teknologiat, rekryäminen ja hankinnat
* Siirtyminen kohdealueelle (viikkoja, kuukausia)
* * Tarvittavan infrastruktuurin rakentaminen
* * Tiedustelu kohde, palveluiden tunnistaminen
* Tunkeuma (viikkoja - kriittinen vaihe)
* * Tiedustelu
* * Haavoittuvuuksien hyväksikäyttö, exploit ohjelmointi ja/tai konfigurointi
* * "ei-kyber" tuki tarvittaessa**
* Jalansija (päiviä)
* * Persistenssi
* * Piiloutuminen
* Eteneminen (maaliin) (päiviä, viikkoja)
* * Privesc, oikeuksien laajentaminen
* * lateraali verkossa eteneminen
* Vaikuttaminen (alle sekunti)
* * kohteena maalijärjestelmän komponentin tiedostot, prosessit tai tietoliikenne
* * Vaikutuksen toteaminen, **"ei-kyber" tuki tarvittaessa**
* * Rintamavastuun vaihto, mikäli kyseessä on tukeva operaatio
* Vetäytyminen (tunteja)
* * Jälkien peittäminen
* "Uinuminen"
* * Persistenssin säilyttäminen
* * Jatkotiedustelu

3.2.2021
Kyberjoukkkoja ei voida käyttää tavanomaisten joukkojen tapaan. Keskustelu ohjaajan kanssa.

20.12.2020
Kyberhyökkäyksen iteroivat vaiheet:
1. Tunkeuma kohteeseen
* Tiedustelu
* Jalansija, RCE
* Persistenssi
* Privesc
2. Lateraali liikkuminen kohteeseen (toistuu tarvittaessa)
* Tiedustelu
* Jalansija, RCE
* Persistenssi
3. Vaikuttaminen
4. Vetäytyminen
* Jälkien poistaminen
* Väärien jälkien jättäminen
* Mahdollinen persistenssi tulevaisuuden operaatioita varten

18.1.2020
Hyökkäysmallin tavoite on kuvata riittävän tarkasti kyberhyökkäystä. Mallin rakentamisessa tulee laatio pohjalle operaatiomalli.

Hyökkäyksen vaiheiden mallintamiseen soveltuu hyvin prosessimalli ja vaiheiden sanalliset kuvaukset sisältäen tavoitteet.

Mallin rakentaminen on syytä tehdä siten, että ensin manuaaleista ja erikoisjoukko-operaatiosta rakennetaan esimerkkimalli tavanomaisten erikoisjoukkojen hyökkäyksestä. Kill Chain ja Mitre Att&ck mallien avulla laaditaan kyberhyökkäysmalli. Nykyisten APT hyökkäysten mallintamisen heikkous on siinä, että ne on tehty liiaksi hyökkyksen jälkiä analysoimalla, jolloin niistä puuttuu sellainen toiminnallisuus, jota tehdään ennen hyökkäystä, kuten esimerkiksi hankinnat ja maalittaminen. 

Operaation lisäksi mallin tulee kattaa:
- tilannekuva
- maalittaminen
- kyberasejärjestelmä 


joulukuu 2019
Hyökkäysmalli yhdistettynä tunkeumatestauksen malliin puolestaan paljastui soveltumattomaksi käytännön hakkeroinnin yhteydessä. Tavanomaisen hyökkäyksen, tunkeumatestauksen ja teknisen hyökkäysten mallit paljastuivat ristiriitaisiksi ja vaativat enemmän jatkokehitystä. Oma havainto on, että olemassa olevat tekniset mallit (kill chain ja sen muunnokset) ovat lähteneet liikaa suojaamisen ja tehtyjen hyökkäysten analysoinnin näkökulmasta, eikä niihin näin ollen sisälly kaikkia hyökkääjän tarvitsemia vaiheita. 