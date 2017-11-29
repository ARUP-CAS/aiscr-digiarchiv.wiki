# Digitální archiv AMČR
Aplikace je určena pro zpřístupnění objektů AMČR formou vyhledávacího portálu koncovým uživatelům.
Portál je dostupný na adrese
http://digiarchiv.amapa.cz/home

Digitální archiv Archeologické mapy ČR (AMČR) je webová aplikace určená k prohlížení digitálních dokumentů uložených v Archeologických ústavech AVČR v Praze a Brně. Archivy těchto institucí obsahují dokumentaci terénních archeologických výzkumů na území ČR od r. 1919 do současnosti a vzhledem k zákonné roli ústavů na poli památkové péče se dále rychle rozrůstají. Jde o největší soubory dokumentů k archeologickým výzkumům a nálezům na území ČR a o významnou součást našeho kulturního dědictví.

Digitální archiv AMČR obsahuje textové dokumenty (nálezové zprávy, expertní posudky a hlášení), fotografie z terénních výzkumů, letecké snímky, mapy a plány a digitální data (tabulky, databáze, vektorovou grafiku apod.), vždy včetně popisných údajů. Dokumenty a další informace jsou průběžně přebírány z AMČR, s níž je Digitální archiv propojen i uživatelskými účty.

Dokumenty jsou v Digitálním archivu zveřejňovány v souladu s politikou otevřeného přístupu k informacím a se souhlasem jejich majitelů – příslušných odborných institucí. Většina dat a dokumentů je přístupná každému uživateli, menší část z nich až po zřízení uživatelského účtu, příp. pouze uživatelům z oprávněných archeologických organizací. Ke zveřejnění se připravují stovky tisíc dokumentů, o postupu jejich zahrnutí do aplikace informují údaje v základním menu a rubrika Novinky.

Digitální archiv AMČR je součástí Archeologického informačního systému ČR zapsaného do Cestovní mapy ČR velkých infrastruktur pro výzkum, experimentální vývoj a inovace pro léta 2016-2022 Ministerstva školství, mládeže a tělovýchovy, které budování infrastruktury v rámci stejnojmenného výzkumného projektu podporuje. Doplňkovou podporu získává infrastruktura i v rámci programu Strategie AV21 Akademie věd ČR. 

## Dokumentace:
* [Instalace](#instalace)
* [Konfigurace](#konfigurace)
* [Indexace](#indexace)
* [Generovani nahledu](#generovani-nahledu)
* [Lokalizace](#lokalizace)

> DN: obecně doplnit - datová struktura, podmínky pro instalaci, základní informace o skladbě aplikace (jak je konstrouvaná) - představa je, že se v tom zorientuje i odborník mimo současný tým; z původní analýzy se jistě dá mnohé použít; množství informací odhadujte tak, jako byste měli vám neznámou aplikaci přebírat do správy - jaké byste v tu chvíli potřebovali informace; sám nedokážu ve všech bodech odhadnout, co je a není třeba (spoléhám na)

## Instalace
Aplikace využívá technologie Java, Angular 2, bootstrap 3, leafletjs s OpenStreetMaps.

> DN: nevím, zda to takto stačí, nejsou potřeba konkrétní verze? dobré by i krátké popisy, co se z daných technologií používá konkrétněji

Pro kompilace je nutné mít nainstalováno nodejs 4 nebo vyšší, nmp 3 nebo vyšší a angular-cli 1.0.0-beta.21

## Konfigurace
Konfigurace aplikace se řídí dvěma soubory:

Klientská část:
https://github.com/incad/arup-da-amcr/blob/master/searchapp/src/main/ngClient/src/assets/config.json

Serverová část:
https://github.com/incad/arup-da-amcr/blob/master/searchapp/src/main/resources/cz/incad/arup/searchapp/server_config.json

> DN: konfigurační soubory jsou popsány neúplně, každý dostupný parametr by měl obsahovat popis v dokumentaci

Konfiguraci je možno upravit externě. Výchozí umístění je %HOME%/.amcr/config.json.
 Umístění externího souboru lze změnit.
 1. pomocí systemové proměnné. Při startu tomcat přidáním JAVA proměnné -Damcr_app_dir=adresarkdebudeconfig.json
nebo
 2. v nastavení context.xml aplikace.  <Parameter name="app_dir" value="/var/lib/archeo/amcr"
         override="false"/>
  
Externě definovaný soubor slouží pro obě části konfigurace, serverovou a klientovou. 

{
 "server": {},
 "client":{}
}

Minimalní konfigurací serverové části je uživatel a heslo do API AMCR:

  "amcrapi": 
  {
		"url": "http://kryton.smartgis.cz/~smetak/isamcr-p-5-8-21/xmlrpc/0/?t=600",
		"user": "",
		"pwd": "",
                ...
  }

Rozhranní má několik editovaltelných částí, které bude aplikace číst ze souborů nachazejicich se v texts konfiguracniho adresare. Jsou editovaltene takovym zpusobem nasledujuci casti:
  
1. about.html: Text na hlavni strance
2. news.html: Text s novinkami v prave casti hlavni stranky

Lze lokalizovat pomoci sufixu s kodem jazyka. Napr. about_en.html bude aktivni pri rozhrani v anglickem jazyce.


## Indexace
Pro spusteni indexace slouzi servlet "indexer". 
Plna reindexace
url_aplikace/indexer?action=FULL
Parametrem clean muzeme pred tim zmazat index:
url_aplikace/indexer?action=FULL&clean=true

Pro update
Jeste neni podporovano. Bude: url_aplikace/indexer?action=UPDATE

> DN: pokud něco zatím není, v dokumentaci neuvádět

## Generovani nahledu

Spusteni procesu:
url_aplikace/indexer?action=CREATE_THUMBS 

Parametrem "overwrite=false" nebude generovat jiz existujici nahledy.

Souboryy jsou ulozene na disku podle nazvu tak, aby rovnomerne vytvarily adresarovou strukturu. 
Struktura se sklada z nazvu po dvou pismen ze zadu, az do tri urovni.
Napriklad soubor "MTX200900065.pdf" bude ulozen do adresare:
 - maly nahled: 
      .../thumbs/65/00/90/MTX200900065.pdf.jpg 
 - stredni nahledy stranek: 
      .../thumbs/65/00/90/MTX200900065.pdf/0.jpg 
      .../thumbs/65/00/90/MTX200900065.pdf/1.jpg 
      ...


Pri generovani nahledu muze dojit k OutOfMemory. To lze omezit konfiguracnim parametrem

"maxPixels": 5000000.

Jako dusledek tohoto nastaveni, obrazky s celkem poctem pixelu (sirka x vyska) vetsi ne 500000 budou preskocene, a v logu tomcatu objevi se WARNING:

  "skipping page 3 in file xxx"

Zaroven vytvari se soubor skipped.txt s info o vynechanych obrazkach (V adresari /var/lib/archeo/amcr/thumbs)

Po dokončení by v logu mělo být: "Generate thumbs finished. Thumbs : xxx"

> DN: popis není aktuální

## Lokalizace
Lokalizacni soubory maji JSON format. Tyto soubory jsou umistene v adresare i18n. Pro kazdy jazyk musi byt jeden soubor s nazvem xx.json, kde xx je jazykovy kod. Napriklad cs.json.

> DN: popis není (resp. brzy nebude) aktuální

Vychozi soubory se nachazeji ve slozce /assets/i18n webapplikace. 
Aplikace bude hledat dalsi soubory nachazejici v adresare %APP_DIR%/i18n/ a slucovat se soubory ve waru. A to takovym zpusobem: 
 - Jestli danni klic existuje ve vychozim souboru, bude prepsan
 - Pokud klic neexistuje, bude pridan

Pro preklad heslaru je nutne pridat ke klice prefix "heslar". Napriklad:
 "heslar.výzkum povrchové vrstvy":"surface layer exploration"

Pokud nejaky klic v lokalizacnim souboru chybi, aplikace zobrazi hodnotu klice.

> DN: dále mi chybí alespoň bazální popis fungování - co k čemu v rozhraní slouží, kde bere data a jak pracuje; jaká jsou případná omezení