# 3 muligheder for at implementere MetaMan

Umiddelbart kan vi forestille os tre muligheder for at implementere MetaMan. De er forskellige i user experience, i teknisk implementering og i fremtidig vedligehold når nye versioner af QGis frigives. 

## 1 - Dialog

![](https://raw.githubusercontent.com/Septima/qgis-metadatafunctionality/master/src/MetadataFunctionality/doc/Screen%20Shot%202016-04-11%20at%2009.40.33.png?token=AAR63mMqB1xekBn5fAzogE3AUI0uyix8ks5XFJ1xwA%3D%3D)

En dialog åbnes ved at trykke på MetaMan knappen fra en toolbar. 
Dialogen består af et træ til at navigere filsystemet og databaser.
Træet er lånt af DB manager men fuldstændig frakoblet så MetaMan stadigvæk fungerer selvom DB Manager opdateres. 
Denne approach er den som er mest uafhængig af fremtidige opdatering af QGis og dermed tæt på at være vedligeholdesfri. 
Udover det vurderes det at denne option er den som kræver færrest udviklingstimer. 

## 2 - Panel

Der laves et MetaMan Panel som lytter på Browser Panel så metadata vises når man vælger en tabel i Browser Panel. Der laver en opret/tilføj knap så metadata kan oprettes/tilføjes. 

Denne mulighed er ligeledes forholdsvist vedligeholdelsesfri, da den bygger på standardkomponenter.
Den kræver dog lidt flere timer, da der skal skrives kode som kan lytte på events fra Browser Panel hvilket ikke er dokumenteret.

## 3 - Integration i DB Manager

![](https://raw.githubusercontent.com/Septima/qgis-metadatafunctionality/master/src/MetadataFunctionality/doc/Screen%20Shot%202016-04-11%20at%2010.11.13.png?token=AAR63s8XCoty146hSnXA6Izj2ILuvkfCks5XFJ0QwA%3D%3D)

Der tilføjes metadata information samt indtastningsmulighed til info vinduet i DB Manager. 
Denne løsning er tæt koblet til DB Manager og kræver højst sandsynligt større vedligeholdelse end de to andre løsningsforslag. Der kunne senere tilføjes information på skema- eller databaseniveau hvor metadata kunne sammenfattes og man kunne hav hurtig overblik over alle tabeller indenfor et skema eller en database. 


