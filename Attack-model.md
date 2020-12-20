20.12.2020
Kyberhyökkäyksen iteroivat vaiheet:
* Tunkeuma kohteeseen
** Tiedustelu
** Jalansija, RCE
** Persistenssi
** Privesc
* Lateraali liikkuminen kohteeseen (toistuu tarvittaessa)
** Tiedustelu
** Jalansija, RCE
** Persistenssi
* Vaikuttaminen
* Vetäytyminen
** Jälkien poistaminen
** Väärien jälkien jättäminen
** Mahdollinen persistenssi tulevaisuuden operaatioita varten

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