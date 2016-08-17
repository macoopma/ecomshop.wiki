## Factuurnummers probleem

Twee dingen die ik moet doen:  
* Ervoor zorgen dat klanten niet meer automatisch een factuur krijgen (gebeurd dat ?) of dat ze er een zelf kunnen maken.  
* Iets maken zodat Luigi zelf een factuurnummer kan ingeven.

Als ik ervoor zorg dat er geen automatisch factuurnummer meer wordt toegekend, en het menu (**/admin/menu_links.php**) een nieuwe pagina maakt waar hij voor een bepaalde bestelling het factuurnummer met de hand kan ingeven (**user_orders.users_fact_num**) – pas op want er staan een paar speciale tekens in (||100000).

Menu_links.php is ook geencrypteerd => de highlight_string truc gebruiken

In **admin/lang/lang3/menu_links.php** een nieuwe lijn gemaakt 

    DEFINE("FACTNUM","Factuur nummer"); 
In de gewone **/admin/menu_links.php** ongeveer lijn 344 een item toegevoegd 

    <td align="left"><a href="../mac/factuur_nummer.php" target="main"><?php print FACTNUM;?></a>

Dan een eigen **mac/factuurnummer.php** beginnen maken.

Wat inspiratie gehaald uit **admin/menu.php** om een query die een tabel maakt
En om te updaten uit **admin/detail.php** , dat is een pagina met een hoop update velden, die elk een eigen <form> zijn en die zichzelf oproepen maar met een andere “action” zodat hij weet welk veld geupdate is. Ik ga dat ook zo maken ! => Gebakken, dit is ook de enige methode die ik op de echte lederwinkel ga zetten, de andere is volgens mij wat gevaarlijk omdat ge walle factuurnummers bij mekaar ziet, en voor ge het weet van alles aan het veranderen zijt !

Om dat nu op de shop.coopmans te zetten moet ik 3 bestanden uploaden:

* /admin/lang/lang3/menu_links.php
* /admin/menu_links.php
* /mac/factuur_nummer.php

Nu moet ik er nog voor zorgen dat zolang het factuurnummer niet ingegeven is, het ook niet op de klant portaal komt. 
Misschien nog niet zo moeilijk, eerst er voor zorgen dat er geen nummer meer automatisch toegekend wordt, en dan eens kijken of men nog een faktuur kan opvragen dan. Anders zal ik daar nog iets moeten voorzien.


