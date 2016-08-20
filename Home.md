# Ecomshop #

Een kopij gemaakt van Luigi zijn web shop bestanden, een dump van de databank en alles op een lokale VM geinstalleerd. Lokaal in de hosts file lederwinkel naar die vm laten wijzen.  
De http://lederwinkel/admin/index.php doet blijkbaar een check op de domein naam, en als die niet lederwinkel.be is stuurt die mij direct naar ecomshop.be/niet_toegelaten of zoiets ;-)    
De pagina zelf is encrypted, en hier: <http://textfiles.com/uploads/sourcecop.txt> en hier : 

<http://www.blackhatworld.com/blackhat-seo/general-scripting-chat/702459-how-decode-sourcecop-encrypted-php-file.html> geven ze tips hoe je die kan decrypteren.

gewoon EVAL veranderen in highlight_string.  
In ieder geval, ik heb het eens geprobeerd, en het schijnt te werken. Je krijgt gewoon de PHP source te zien in de browser, en copy/paste die in de plaats van de originele index.php  
Er zijn nog een paar geencrypteerd source files, bv admin_inc.php en adminstart.php maar die kunnen voor het moment nog geen kwaad precies …

[[factuurnummers]]  
[[markdown]]
