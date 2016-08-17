##Betalingen  

De configuratie wordt gedaan op **/admin/site_config.php** , en opgeslagen op **/configuratie/configuratie.php.**  
Ik ga daar zelf een paar variabelen aan toevoegen om betaling met Mollie mogelijk te maken, en dan zorgen dat we via de site_config.php die variabelen kunnen wijzigen.   
Onder **/admin/lang/lang3/site_config.php** staan de nederlandse begrippen die op de pagina’s staan.  
Op het einde van het **site_config** script wordt de hele configuratie opnieuw weggeschreven, en ook de **myssql_connect.php**, als je een variable wil toevoegen aan de configuratie zul je er dus ook voor moeten zorgen dat die hier weggeschreven wordt. De waarden worden hier allemaal uit de _POST array gehaald.

Ik denk dat ik voor Mollie 3 variabelen ga nodig hebben:     

1. Betaling met Mollie ja/nee ($MolliePayment = yes/no)
1. API_key ($MollieKey)
1. Webhook URL ($MollieReturn)

Bij bestellingen is er een **/selecteer_betaling.php** , waar ik nu de keuze krijg uit Paypal en bankoverschrijving. Als ik bankoverschrijving kies kom ik direct op **/bevestigd.php** , kies ik voor paypal dan kom ik uit op **/betaling_met_paypal.php** (en als ik daar op het logo klik kom ik ergens uit dat niet werkt ?)
Dit is een script dat zichzelf aanroept , de eerste keer presenteert die de verschillende betalingsmogelijkheden, en als die zichzelf aanroept is er een methode gekozen en gaat die communiceren met de “betalingsserver”.  
Ik ga hier dus iets tussensteken als:
    `if($MolliePayment == "yes") { }`

Alhoewel dat het voor sommige betalings methoden anders werkt, bv voor paypal roept die niet zichzelf aan, maar een ander script (**/betaling_met_paypal.php**) , paynl zit in **/paynl/paynl_payment.php**, moneybookers : **/moneybookers/payment.php** 

Het is ook in het **/selecteer_betaling.php** dat er een insert in de users_orders tabel gebeurt, volgens mij is dit als het script voor de tweede maal voor een bepaalde keuze van betaling uitgevoerd wordt en niet eerder, want ik heb ongeveer dezelfde update ook zien staan in **/betaling_met_paypal.php.** In die tabel is er een users_date_added veld en een users_date_paid (wordt niet in dit script upgedate-waar dan wel ?) veld, en ook een users_payment (“pp” of “BO”, daar gaat nu “mo” bij komen) er is ook een users_paid en users_statut veld.   
De mollie api gewoon onder **/mollie-api** gezet, en de **initialize.php* onder de examples eens uitgeprobeerd met mijn API-key.  
Een folder **/mollie** gemaakt waar ik de code ga zetten om met mollie te kunnen betalen.

Ik heb eens getest, en als ik een bestelling doe, en als betaling bankoverschrijving kies, dan heeft de submit knop als action **/bevestigd.php**, en die gaat in de tabel users_orders een nieuw record wegschrijven.
Als ik de ogone betaling kies, de form van die knop is **ogone/ogone_betaling.php** , en zo gauw ik die klik is er een record in de users_orders tabel, maar de users_date_payed is 0000-00-00 00:00:00 en op die pagina is er een knop met een form op de site van ogone, en een heleboel hidden velden.  
Als ik een betaling met paypal doe, idem eerst **/betaling_met_paypal.php** , en die maakt een form naar de site van paypal met een hoop hidden variabelen.  
Ik denk dat ik die paypal pagina gewoon ga kopieren, en mijn spullen van Mollie daar gewoon ga inzetten.   
Er is een tabel “gc” die volgens mij een tabel is met cadeauchecks of zo ?  

## Ontwikkeling voor Mollie
De mollie api gewoon onder /mollie-api gezet, en de initialize.php onder de examples eens uitgeprobeerd met mijn API-key.  
Een folder /mollie gemaakt waar ik de code ga zetten om met mollie te kunnen betalen.

### Configuratie
De **/configuratie/configuratie.php** uitgebreid met 3 nieuwe variabelen, vanaf lijn 80:  
    $MolliePayment="yes";
    $MollieKey="Hier zet je de Mollie API-Key";
    $MollieReturn="Hier komt de webhook voor Mollie";

Dan de configuratie pagina aanpassen om deze velden te kunnen aanpassen: **/admin/site_config.php**
nieuw lijntje gemaakt op 709 net na PAYNL om een link bovenaan de pagina te hebben.  
En dan vanaf lijn 5420 staat de eigenlijke configuratie   
De update van de configuratie file gebeurt als hetzelfde script terug aangeroepen wordt met de action=write. Dat staat ongeveer vanaf lijn 5570  
De labels staan in **/admin/lang/lang3/site_config.php:**  niks aan verandert.

###Betaling kiezen
In **/selecteer_betaling.php** gaan kijken, zoals hierboven ergens beschreven roept die zichzelf voor bepaalde betalingen terug aan, ik ga dat niet doen, en een apart script voor de betaling maken, en hier in dit script enkel een stuk toevoegen om te kunnen voor Mollie kiezen.   

Ergens rond lijn 520 heb ik een link voorzien, er moet blijkbaar ook in een functie “displayTableTop” iets voorzien worden specifiek voor mollie, hoewel ik zie dat er enkel voor pay.nl iets instaat in die functie, alle andere krijgen dezelfde tableTop. Ook een logo toevoegen in **/im/betaal-logos/mollie.gif.** Maar als ik me niet vergis is er een trukje om alle logo’s te krijgen van Mollie waarvoor je een abbonement hebt …. Dat is gelukt, tis te zeggen ik krijg een mollie logo , en een lijstje van methodes in tekst, nog niet de logos zelf… **NOG VERANDEREN**
Er is ook een **/direct_betalen.php** die ik moet aanpassen, ongeveer hetzelfde als selecteer_betaling.php, al een eerste stukje gedaan en het werkt al maar NOG VERANDEREN want het ziet er niet uit.


###Mollie_payment.php
Die staat in / hier gaat de eigenlijke aanroep gebeuren. Het is me nog niet helemaal duidelijk hoe die “returnURL” eigenlijk werkt, eens iets proberen en dan zien we wel …   
Eerst had ik die in een subfolder **/mollie gezet,** maar dan loopt het mis omdat er een aantal includes gebeuren, en includes van includes die relatief werken en dus worden die niet gevonden … Niet zo proper gemaakt denk ik dan !

Verschillende stappen
- Gegevens bijeenzoeken 
    - Amount
    - Order_ID
    - Beschrijving
    - Metadata ?
- Mollie object aanmaken, en gegevens daarin stoppen
- Gegevens ook nog in de database stoppen
- Mollie betaling aanroepen met een returnURL
- Klaar

Ik baseer me een beetje op de **1-new-payment.php** die bij de mollie voorbeelden zit, en ook de de **/betaling_met_paypal.php**  
Eerst een paar includes doen zodat ik al de variablen van de config heb, en ook heel de sessie.
Dan een 160 lijnen code van betaling_met_paypal gekopieerd, en een paar dingen in aangepast, bv users_payment=”ml” ipv “pp”.

Hij geeft aan paypal ook een soort return URL door; **paypal/ipn.php** vanwaar uit hij ook terug naar paypal gaat om de status te checken … interessant !  
In die mollie_payment maakt hij nu een lijntje bij in de tabel users_orders, en hij maakt daarbij ook een unieke sleutel voor users_nic. Als ik de browser refresh komt er zelfs nog een lijn met weer een nieuwe users_nic. De users_nic wordt eigenlijk in de **selecteer_betaling** aangemaakt, door een functie (generate_nic) aan te roepen die in de **/includes/plug.php** staat.  
Er is in de mollie_payment zo heel een stuk over iets met een logo, wat zou daar de bedoeling van zijn ? moet ik eens nakijken in de paypal payment ? Denk dat het al klaar is ondertussen.  
Ik heb gezien dat als je aanlogt als klant, en er staat nog een onbetaalde bestelling open, dan krijg je die te zien, en kan je naar “direct betalen” , en als je daar naar paypal gaat, dan roept hij betaling_met_paypal.php aan met ?add=0 erachter , en dan zie ik dat er veel minder detail opstaat op die pagina   

Gewone bestelling en kiezen voor Paypal : 

Ook nog een update gedaan in **/admin/detail.php** omdat je daar de betaalmethode kan instellen, ergens rond lijn 1009. Op enkele verschillende lijnen in die buurt.  

![rrrrr](https://github.com/macoopma/ecomshop/blob/master/mac/betaling1.gif)   

[Betaling](https://github.com/macoopma/ecomshop/blob/master/mac/betaling1.gif)  

Met betalen vanuit een open mandje en kiezen voor paypal, de optie add=0 staat op de url  

[Betaling2](https://github.com/macoopma/ecomshop/blob/master/mac/betaling2.gif)   

als ik dat met Mollie doe krijg ik ook een eenvoudigere pagina (zonder de 1/2/3/4 bovenaan)   
**mollie_payment.php** zet een record bij in de tabel, en maakt een pagina met een Mollie logo aan, als je daar op klikt roept dit **/mollie_payment_exec.php**  aan en die gaat een paar variabelen zetten en de eigenlijke oproep naar de site van mollie doen.  
Er wordt een “return” pagina gegeven: **/mollie/mollie_return.php** . De paypal methode is dan om een check te doen op de status van de betaling door een URL van de paypal website aan te roepen vanuit PHP, en dan een include te doen van een PHP script dat een email gaat sturen naar de klant, een update doen in de database, en een kleine boodschap in HTML geeft.  
Ik zou voor Mollie bijna hetzelfde kunnen doen, maar ik ga toch eens kijken hoe de andere methoden dat doen ? Paynl is heel vergelijkbaar, ik denk dat ik gewoon die dingen van paypal ga kopieren, en hier en daar wat aanpassen ….  
Ik denk dat ik een stap te veel doe , ik zou beter alles direct in mollie_payment doen en die _exec op 1 of andere manier overslaan.  
In de **/mollie/mollie_verify.php** moet ik kijken of de betaling gelukt is, en daar ook de emailtjes sturen en zo. 
De **/mollie/mollie_return.php** die dient alleen maar om een pagina te maken om de klant te bedanken en hem te zeggen dat hij emailtjes gaat krijgen zo gauw de betaling ontvangen is.  
Ik moet iets doen om te zorgen dat de paden naar de “include” files goed lopen. Ik denk gewoon de “root” folder zoeken en daar gewoon altijd iets aan plakken.  

