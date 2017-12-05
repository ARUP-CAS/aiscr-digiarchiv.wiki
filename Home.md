# Digitální archiv AMČR
Digitální archiv Archeologické mapy ČR (AMČR) je webová aplikace určená k prohlížení digitálních dokumentů uložených v Archeologických ústavech AVČR v Praze a Brně. Archivy těchto institucí obsahují dokumentaci terénních archeologických výzkumů na území ČR od r. 1919 do současnosti a vzhledem k zákonné roli ústavů na poli památkové péče se dále rychle rozrůstají. Jde o největší soubory dokumentů k archeologickým výzkumům a nálezům na území ČR a o významnou součást našeho kulturního dědictví.
Portál je dostupný na adrese : http://digiarchiv.amapa.cz/home

Digitální archiv AMČR obsahuje textové dokumenty (nálezové zprávy, expertní posudky a hlášení), fotografie z terénních výzkumů, letecké snímky, mapy a plány a digitální data (tabulky, databáze, vektorovou grafiku apod.), vždy včetně popisných údajů. Dokumenty a další informace jsou průběžně přebírány z AMČR, s níž je Digitální archiv propojen i uživatelskými účty.

Dokumenty jsou v Digitálním archivu zveřejňovány v souladu s politikou otevřeného přístupu k informacím a se souhlasem jejich majitelů – příslušných odborných institucí. Většina dat a dokumentů je přístupná každému uživateli, menší část z nich až po zřízení uživatelského účtu, příp. pouze uživatelům z oprávněných archeologických organizací. Ke zveřejnění se připravují stovky tisíc dokumentů, o postupu jejich zahrnutí do aplikace informují údaje v základním menu a rubrika Novinky.

Digitální archiv AMČR je součástí Archeologického informačního systému ČR zapsaného do Cestovní mapy ČR velkých infrastruktur pro výzkum, experimentální vývoj a inovace pro léta 2016-2022 Ministerstva školství, mládeže a tělovýchovy, které budování infrastruktury v rámci stejnojmenného výzkumného projektu podporuje. Doplňkovou podporu získává infrastruktura i v rámci programu Strategie AV21 Akademie věd ČR. 

## Dokumentace:
* [Instalace](#instalace)
* [Konfigurace](#konfigurace)
* [Indexace](#indexace)
* [Generovani nahledu](#generovani-nahledu)
* [Lokalizace](#lokalizace)

## Instalace
Aplikace využívá technologie Java, Angular 2, bootstrap 3, leafletjs s OpenStreetMaps.
Pro kompilaci kódu je nezbytné mít nainstalováno nodejs 4 nebo vyšší, nmp 3 nebo vyšší a angular-cli 1.0.0-beta.21

# Solr:  
  Je pouzita standartni instalace SOLR (viz [Solr Tutorial](http://lucene.apache.org/solr/guide/)).
  Do %solrhome%/server/solr kopirovat konfiguracni soubory nalezenych v adresari: [https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr](https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr)  

  Solr bezi jako samostatni proces, defaultne v portu 8983. Pro spravne fungovani SOLru, ten by mel dostat tolik RAM jako je velikost indexu. V soucasne dobe 1GB. S rustem poctu dokumentu by si tenhle parametr mel zvetsovat. Pamet SOLRu pridelime pomoci startovaci skriptu parametrem -m (viz [Solr Control Script Reference](http://lucene.apache.org/solr/guide/7_1/solr-control-script-reference.html))  
  

# Tomcat:
Aplikace bezi pod Apache Tomcat containerem ([Apache Tomcat](https://tomcat.apache.org/download-80.cgi)).

Protrebujeme nasledujici startup parametry:  
  -Damcr_app_dir : nastavuje konfguracni adresar  
  -Dsun.java2d.cmm=sun.java2d.cmm.kcms.KcmsServiceProvider : tento parametr je nutno nastavit pro generovani nahledu z pdf. Zaroven musi byt nainstalovana spravna verze javy: jdk od Oracle  
   -Xmx: pameti pridana procesu tomcatu. Nejvic vyzaduje generovani nahledu. Nektere obrazky jsou moc velke. Cim vic, tim lip.  
Tomcat provadi veskerou komunikaci se SOLRem pro ziskani dokumentu z indexu. Prohlizec nepristupuje primo k SOLRu. 
Nahledy obrazku jsou ulozene na disku, v konfiguracnim adresari. Prohlizec nema primy pristup k nim. Aplikace je podava na zaklade prav uzivatelu.    

## Konfigurace
Konfigurace aplikace se řídí dvěma soubory, zvášť pro serverovou a klientskou část:
    * Klientská část: https://github.com/incad/arup-da-amcr/blob/master/searchapp/src/main/ngClient/src/assets/config.json
    * Serverová část: https://github.com/incad/arup-da-amcr/blob/master/searchapp/src/main/resources/cz/incad/arup/searchapp/server_config.json

Detailní popis: https://github.com/ARUP-CAS/arup-da-amcr/wiki/Konfigurace 

## Indexace
Aplikace indexuje existujici databazi AMCR. Datovy model:  
![](https://github.com/ARUP-CAS/arup-da-amcr/wiki/Domain_Model.png)

Indexace ziska data z exportu do csv formatu.  
Indexace probiha dvoufazove:   
  - v prvni fazi indexujeme vsechny pomocne tabulky do dvou core, relations a export.  
  - nasledne indexujeme core dokument, kde jsou dokumenty ulozene s celou vazebnou strukturu.  

Pro spuštění indexace slouží servlet "indexer". 
Kompletní reindexace dat
url_aplikace/indexer?action=FULL
Parametrem clean můžeme předem smazat index vyhledávacího systému:
url_aplikace/indexer?action=FULL&clean=true

Dalsi pomocne cores:   
  - heslar pro zobrazeni seznamu hodnot z ruznych heslaru.  
  - translations: pro preklad heslaru.  
  - favorites: ulozene oblibene stranky uzivatelu.  

### Dotazovani:  
  Aplikake dotazuje index ulozen v core "dokument". Pri fulltextovem hledani jsou nalezene dokumenty obsahujici hledani vyraz ve vsech polich tabulek. Nektere tabulky maji omezene seznam poli:  
   `

    "akce": [
      "ident_cely",
      "stav",
      "pristupnost",
      "poznamka",
      "okres",
      "katastr",
      "dalsi_katastry",
      "vedouci_akce",
      "organizace",
      "organizace_ostatni",
      "vedouci_akce_ostatni",
      "hlavni_typ",
      "vedlejsi_typ",
      "datum_zahajeni_v",
      "datum_ukonceni_v",
      "lokalizace",
      "ulozeni_nalezu"
    ],

    "dokumentacni_jednotka":[
      "ident_cely",
      "parent",
      "nazev",
      "typ",
      "pian"
    ],
    
    "externi_zdroj": [
      "nazev",
      "podnazev",
      "typ_dokumentu",
      "oznaceni",
      "organizace",
      "sbornik_editor",
      "sbornik_nazev",
      "edice_rada",
      "casopis_denik_nazev",
      "casopis_rocnik",
      "datum_rd",
      "misto",
      "vydavatel",
      "isbn",
      "issn",
      "ident_cely",
      "sysno",
      "paginace_titulu"
    ],
    
    "extra_data": [
      "cislo_objektu",
      "pas",
      "easting",
      "northing",
      "zachovalost",
      "nahrada",
      "pocet_variant_originalu",
      "odkaz",
      "format",
      "vyska",
      "sirka",
      "meritko",
      "zeme",
      "region",
      "udalost",
      "udalost_typ",
      "rok_od",
      "rok_do",
      "osoby"
    ],

    "komponenta": [
      "ident_cely",
      "obdobi",
      "obdobi_poradi",
      "jistota",
      "presna_datace",
      "areal",
      "aktivita_sidlistni",
      "aktivita_pohrebni",
      "aktivita_vyrobni",
      "aktivita_tezebni",
      "aktivita_kultovni",
      "aktivita_komunikace",
      "aktivita_deponovani",
      "aktivita_boj",
      "aktivita_jina",
      "aktivita_intruze",
      "poznamka"
    ],

    "komponenta_dokumentu":[
      "ident_cely",
      "parent",
      "poradi",
      "obdobi",
      "obdobi_poradi",
      "jistota",
      "presna_datace",
      "areal",
      "aktivita_sidlistni",
      "aktivita_pohrebni",
      "aktivita_vyrobni",
      "aktivita_tezebni",
      "aktivita_kultovni",
      "aktivita_komunikace",
      "aktivita_deponovani",
      "aktivita_boj",
      "aktivita_jina",
      "aktivita_intruze",
      "poznamka"
    ],

    "lokalita": [
      "ident_cely",
      "stav",
      "pristupnost",
      "okres",
      "katastr",
      "dalsi_katastry",
      "typ_lokality",
      "vedouci_akce",
      "vedlejsi_typ",
      "vedouci_akce_ostatni",
      "organizace_ostatni",
      "nazev",
      "druh",
      "popis",
      "poznamka"
    ],

    "nalez": [
      "druh_nalezu",
      "specifikace",
      "pocet",
      "poznamka"
    ],

    "neident_akce":[
      "ident_cely",
      "stav",
      "pristupnost",
      "okres",
      "katastr",
      "vedouci",
      "rok_zahajeni",
      "rok_ukonceni",
      "lokalizace",
      "popis", 
      "pian",
      "poznamka"
    ],

    "soubor": [
      "nazev",
      "rozsah",
      "mimetype",
      "size_bytes",
      "filepath"
    ],

    "pian": [
      "ident_cely",
      "geom",
      "presnost",
      "typ",
      "centroid_e",
      "centroid_n"
    ]

## Generovani nahledu

Spusteni procesu:
url_aplikace/indexer?action=CREATE_THUMBS 

Parametrem "overwrite=false" nebude generovat jiz existujici nahledy.

Soubory jsou uložny na disku dle názvu tak, aby rovnoměrně vytvářely adresářovou strukturu. 
Ta se skláda z Názvu, dvě písmena od zadu, a má tři úrovně.
Například soubor "MTX200900065.pdf" bude uložen do adresáře:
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