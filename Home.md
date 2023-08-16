# Sovelluksen perusarkkitehtuuri

Sovellus koostuu Web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00. Lisäksi se hakee ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviontiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantanpalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesta **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaittetia voidaan ohjata **Raspberry pi** -mikrokontrollerin avulla. 



![Arkkitehtuuri](https://github.com/NikoKemppainen/SmartHome/assets/122267879/436d1bcd-e663-4dae-b1f1-d1bc69b1e304)
