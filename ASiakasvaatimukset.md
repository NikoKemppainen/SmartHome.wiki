| Linkki | sisältö |
|---|---|

#Asiakasvaatimukset
Asiakas haluaa, että sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erilaisilla laitteilla. Sää- ja sähkön hintatietoja tutkitaan useimiten älypuhelimen näytöltä. Myöhemmin on tarkoitus lanseerata tabletilta käytettävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokoneelta. Varsinaisesta kotiautomaatiosta huolehditaan Raspberry Pi -mikro-ohjaimen avulla.
2. Sovelluksen pitää näyttää sähkön hinta seuraavalle 24h jaksolle. Tiedot julkaistaan päivittäin klo. 12.00
3. Sovelluksen pitää näyttää paikkakunnan sääennuste seuraavalle 5:lle vuorokaudelle.
4. Käyttäjän on voitava määritellä itse sähkönhinnan "kipuraja", jonka ylimenevien tuntien pitää erottua selkeästi.
5. Sovelluksen pitää kerätä historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata.
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät. Sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan , että käyttäjät eivät esim. tunne älylaitteissa käytettäviä eleitä. Niille voidaan rakentaa tuki, mutta sovelluta on voitava käyttää myös pelkkien painikkeiden avulla.
