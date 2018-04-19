# Obsah:
* [Digitální archiv AMČR](#Digitální archiv AMČR)
* [Zdrojové kódy aplikací](#Zdrojové kódy aplikací)
* [Indexace](#indexace)
* [Generovani nahledu](#generovani-nahledu)
* [Lokalizace](#lokalizace)

# Digitální archiv AMČR
Digitální archiv Archeologické mapy ČR, je webová aplikace určená k prohlížení digitálních dokumentů uložených v Archeologických ústavech AVČR v Praze a Brně. Archivy těchto institucí obsahují dokumentaci terénních archeologických výzkumů na území ČR od roku 1919 do současnosti a vzhledem k zákonné roli ústavů na poli památkové péče se dále rychle rozrůstají. Jde o největší soubory dokumentů k archeologickým výzkumům a nálezům na území ČR a o významnou součást našeho kulturního dědictví. Portál je dostupný na adrese: http://digiarchiv.amapa.cz/home.

Digitální archiv AMČR obsahuje textové dokumenty (nálezové zprávy, expertní posudky a hlášení), fotografie z terénních výzkumů, letecké snímky, mapy a plány a digitální data (tabulky, databáze, vektorovou grafiku apod.), vždy včetně popisných údajů. Dokumenty a další informace jsou průběžně přebírány z AMČR, s níž je Digitální archiv propojen i uživatelskými účty. Dokumenty jsou v Digitálním archivu zveřejňovány v souladu s politikou otevřeného přístupu k informacím a se souhlasem jejich majitelů – příslušných odborných institucí. Většina dat a dokumentů je přístupná každému uživateli, menší část z nich až po zřízení uživatelského účtu, příp. pouze uživatelům z oprávněných archeologických organizací. Ke zveřejnění se připravují stovky tisíc dokumentů, o postupu jejich zahrnutí do aplikace informují údaje v základním menu a rubrika Novinky.

Digitální archiv AMČR je součástí Archeologického informačního systému ČR zapsaného do Cestovní mapy ČR velkých infrastruktur pro výzkum, experimentální vývoj a inovace pro léta 2016-2022 Ministerstva školství, mládeže a tělovýchovy, které budování infrastruktury v rámci stejnojmenného výzkumného projektu podporuje. Doplňkovou podporu získává infrastruktura i v rámci programu Strategie AV21 Akademie věd ČR.

Digitální archiv AMČR je skupina aplikací využívající technologie Java, Angular 2, bootstrap 3, leafletjs s OpenStreetMaps. Skupina aplikací se skládá z klientské a serverové části a ostatních samostatných podpůrných aplikací - Thumbs Generator a Apache Solr. 

# Zdrojové kódy aplikací
Zdojový kódy aplikací jsou veřejně dostupné na adrese https://github.com/ARUP-CAS/arup-da-amcr. Součástí GIT repozitáře je i WiKi s popisem aplikací a jejich částí a popis konfiguračních parametrů. Aplikace jsou buildovány v nástroji Maven. Potřebné komponenty jsou Node.js 4 a vyšší, npm 3 a vyšší a angular-cli 1.0.0-beta.21. Apache Solr server je volně ke stažení ze stránek vlastního projektu http://lucene.apache.org/solr/.

## Instalace
Aplikace využívá technologie Java, Angular 2, bootstrap 3, leafletjs s OpenStreetMaps.
Pro kompilaci kódu je nezbytné mít nainstalováno nodejs 4 nebo vyšší, nmp 3 nebo vyšší a angular-cli 1.0.0-beta.21

# Solr:  
  Je použita standardní instalace SOLR (viz [Solr Tutorial](http://lucene.apache.org/solr/guide/)).
  Do %solrhome%/server/solr kopírovat konfigurační soubory nalezené v adresáři: [https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr](https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr)  

  Solr běží jako samostatný proces, defaultně na portu 8983. Pro spravné fungování by měl mít RAM stejné velikosti, jako je velikost indexu. V současné době 1GB. S růstem počtu dokumentů by se paměť měla navyšovat. Pamět SOLRu přidělíme  pomoci startovacího skriptu parametrem -m (viz [Solr Control Script Reference](http://lucene.apache.org/solr/guide/7_1/solr-control-script-reference.html)). Velikost paměti lze nastavit také v souboru s konfigurací, např. v bin/solr.in.sh, proměnná SOLR_HEAP. 

# Thumbs Generator:
Thumbs Generator je samostatná aplikace pro vytváření náhledů. Důvodem vyčlenění této funkcionality do samostatného procesu byly problémy při zpracování některých dokumentů (PDF s obrobvským množstvím vrstev, ...). Popis parametrů programu a příklady použití jsou v souboru ThumbnailsGenerator/readme.txt.

Soubory jsou uloženy na disku dle názvu tak, aby rovnoměrně vytvářely adresářovou strukturu. 
Ta se skláda ze dvou písmen názvu od zadu, a má tři úrovně.
Například soubor "MTX200900065.pdf" bude uložen do adresáře:
 - malý nahled: 
      .../thumbs/65/00/90/MTX200900065.pdf.jpg 
 - střední náhledy stránek: 
      .../thumbs/65/00/90/MTX200900065.pdf/0.jpg 
      .../thumbs/65/00/90/MTX200900065.pdf/1.jpg 

## Konfigurace
Aplikace načítá serverovou část konfigurace, která je společná s aplikací pod Tomcatem.
Při generování náhledu může dojít k OutOfMemory chybě. To lze omezit konfiguračním parametrem

"maxPixels": 5000000.

Jako důsledek tohoto nastavení, obrázky s celkovým počtem pixelů (šiřka x výška) větším než 500000 budou preskočeny, a na výstupu aplikace se objevi se WARNING:

  "skipping page 3 in file xxx"

Po dokončení aplikace vypíše: "Generate thumbs finished. Files processed ..." a další doplňující informace



# Tomcat:
Aplikace běží pod Apache Tomcat containerem ([Apache Tomcat](https://tomcat.apache.org/download-80.cgi)).

Potřebuje zadání následujících startup parametrů:  
  -Damcr_app_dir : nastavuje konfigurační adresář  
  -Dsun.java2d.cmm=sun.java2d.cmm.kcms.KcmsServiceProvider : tento parametr je nutno nastavit pro generování náhledu z pdf. Zároveň musí být nainstalována správna verze javy: jdk od Oracle  
   -Xmx: pamět přidan8 procesu tomcatu. 

Tomcat provádí veškerou komunikaci se SOLRem pro získání dokumentu z indexu. Prohlížeč nepřistupuje přimo k SOLRu. 
Náhledy obrázku jsou uložené na disku, v adresáři. Prohlížeč k nim nemá přímý přístup. Aplikace je podává na základě práv uživatelů.    

## Konfigurace
Konfigurace aplikace se řídí dvěma soubory, zvášť pro serverovou a klientskou část:
    * Klientská část: https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/ngClient/src/assets/config.json
    * Serverová část: https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/resources/cz/incad/arup/searchapp/server_config.json

Detailní popis je na : https://github.com/ARUP-CAS/arup-da-amcr/wiki/Konfigurace 

## Indexace
Aplikace indexuje existující databázi AMČR. Datovy model:  
![](https://github.com/ARUP-CAS/arup-da-amcr/wiki/Domain_Model.png)


Indexace ziskává data z exportu do csv formatu.  
Indexace probíhá dvoufázově:   
  - v prvni fazi se indexují všechny pomocné tabulky do dvou core, relations a export.  
  - následně se indexuje core dokument, kde jsou dokumenty uložené s celou vazebnou strukturou.  

Pro spuštění indexace slouží servlet "indexer". 
Kompletní reindexace dat
url_aplikace/indexer?action=FULL
Parametrem clean můžeme předem smazat index vyhledávacího systému:
url_aplikace/indexer?action=FULL&clean=true

Další pomocná cores:   
  - heslář pro zobrazení seznamu hodnot z ruzných heslářů.  
  - translations: pro překlad heslářů.  
  - favorites: uložené oblíbené stránky uživatelů.  

### Dotazování:  
  Aplikace odesílá doatzy na index uložený v core "dokument". Při fulltextovém hledáni jsou nalezené dokumenty obsahující hledaný výraz ve všech polích tabulek. Některé tabulky mají omezený seznam polí:  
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

## Servlety a jejich popis
* '''InitServlet''' - interní servlet, nastavuje cesty
* '''IndexerServlet''' - indexer se stará o získávání dat z AMČR API a o indexaci do SOLR
* '''ImageServlet''' a '''PdfServlet''' - poskytují náhledy souborů. Soubory nejsou přímo přístupné pro prohlížeč. Servlety testují zda uživatel má práva získat soubor, pokud ano tak ho poskytnou
* '''StaticServlet''' - interní servlert mapuje adresy URL. Zachytává adresy URL
* '''SearchServlet''' - dává výsledky hledání ze SOLR, SOLR není dostupný zvenčí
* '''ConfigServlet''' - mergovanání konfigurací viz kapitola konfigurace, klient nemá přístup do konfigurace. Konfigurace pro serverovou i klientskou část.
* '''I18nServlet''' - servlet starající se o lokalizace
* '''LoginServlet''' - provádí přihlášení proti API AMČR a ukládá tato do session
* '''FavoritesServlet''' - ukládá a vrací obsah oblíbených. Dostupné pro registrované
* '''TextsServlet''' - servlet slouží k ukládání a vracení editovatelných součástí homepage

## Lokalizace
Lokalizační soubory mají JSON format. Tyto soubory jsou umístěné v adresáři i18n. Pro každý jazyk musí být samostatný soubor s názvem xx.json, kde xx je jazykový kód. Například cs.json.

Výchozí soubory se nacházejí ve složce /assets/i18n webapplikace. 
Aplikace dohledá ostatní soubory nacházející se v adresáři %APP_DIR%/i18n/ a sloučí se soubory ve waru. A to následujícím způsobem: 
 - Pokud danný klíč existuje ve výchozím souboru, bude přepsán
 - Pokud klíč neexistuje, bude přidán

Pro překlad heslářů je používán jiný přístup.
V konfiguračním adresáři máme složku "thesauri", která obsahuje seznam přeložených heslářů jako .csv soubory.
Tyto soubory se indexují do Solr core translations. Každý záznam má následující pole: 
 - id 
 - heslar 
 - pole 
 - heslo 
 - cs 
 - en 

Při volání /assets/i18n/cs.json, servlet I18n vrátí json, jde jsou zmergovane výchozí json soubory a záznamy v Solr core translations. Například uvidíme: 

  - "zeme_Česká republika": "Česká republika", 
  - "areal_druha_polní opevnění": "polní opevnění", 

které odpovídají obsah heslářů: 
 - heslar: zeme, heslo: Česká republika, a obsah pole cs: Česká republika 
 - heslar: areal_druha, heslo: polní opevnění, a obsah pole cs: polní opevnění 


Pokud nějaký klíč v lokalizačním souboru chybí, aplikace zobrazí hodnotu klíče.