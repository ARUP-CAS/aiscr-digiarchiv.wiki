# Obsah:
[Klientská část](#klientsk%C3%A1-%C4%8D%C3%A1st)
* [Konfigurace](#konfigurace)
* [Popis aplikace](#popis-aplikace)
* [Uživatelské účty](#u%C5%BEivatelsk%C3%A9-%C3%BA%C4%8Dty)

# Klientská část
Klientská část je JavaScript aplikace Tomcatem předávána prohlížeči klienta, kde se spouští. Klientská část byla uchystána v Angular 2 frameworku s podporou bootstrap a leafletjs s OpenStreetMaps. Klientská část komunikuje s vybranými servlety pod Tomcatem. 

## Konfigurace

Konfiguraci aplikace získává prostřednictvím ConfigServletu, ten se postará o vydání platné konfigurace, jak je popsáno v předchozí kapitole.

## Popis aplikace

Popis vyhledávání v Digitálním archivu AMČR:
* Hledání - provádí se fulltextové vyhledávání v datech na základě dotazu zadaného uživatelem. Dotaz je zadáván do pole "Zadejte dotaz pro vyhledávání v dokumentech".
* Rozšířené hledání - Tlačítko otevírá formulář s opakovaným polem. Dotaz omezuje hledaní výrazu na konkrétní zvolené pole. V dotazu lze kombinovat více polí opakováním pomocí "přidat další kritérium". Výčet polí vychází ze struktury databáze.
* Mapa - zobrazuje PIANy nalezených dokumentů na mapě. Při větším počtu nálezů se mapa zobrazuje jako grafy hustoty výskytu bodů formou heatmapy.

Výsledky vyhledávání je možné zobrazit formou seznamu nebo formou mapy. V obou případech poskytuje aplikace možnost přepnout zobrazení

* Filtry - umožňují počet vyhledaných dokumentů zúžit prostřednictvím hodnot filtrů v levém sloupci. Hodnoty jednotlivých filtrů se rozbalují. Výsledky lze také filtrovat posuvným prvkem časového období nad seznamem výsledků.
* Řazení výsledků - uspořádá nalezený seznam.
* Možnosti - řádky s náhledy, řádky bez náhledů, sloupce.
* Zobrazení záznamu - umožňuje uživateli prohlížet zvětšené náhledy dokumentů, a také stáhnout připojené soubory, má-li uživatel oprávnění. Detailní zobrazení také vypisuje další dostupná metadata, umožňuje tisk a kopírování persitentního identifikátoru.

## Uživatelské účty

Přihlášení do aplikace probíhá prostřednictvím AMČR API. Existuji následující typy uživatelů:
* A anonym
* B badatel
* C archeolog
* D archivář
* E administrátor


