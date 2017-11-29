

## Solr:  
  Je pouzita standartni instalace SOLR (viz [Solr Tutorial](http://lucene.apache.org/solr/guide/)).
  Do %solrhome%/server/solr kopirovat konfiguracni soubory nalezenych v adresari: [https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr](https://github.com/ARUP-CAS/arup-da-amcr/tree/master/solr)  

  Solr bezi jako samostatni proces, defaultne v portu 8983. Pro spravne fungovani SOLru, ten by mel dostat tolik RAM jako je velikost indexu. V soucasne dobe 1GB. S rustem poctu dokumentu by si tenhle parametr mel zvetsovat. Pamet SOLRu pridelime pomoci startovaci skriptu parametrem -m (viz [Solr Control Script Reference](http://lucene.apache.org/solr/guide/7_1/solr-control-script-reference.html))  
  

## Tomcat:
Aplikace bezi pod Apache Tomcat containerem ([Apache Tomcat](https://tomcat.apache.org/download-80.cgi)).

Protrebujeme nasledujici startup parametry:  
  -Damcr_app_dir : nastavuje konfguracni adresar  
  -Dsun.java2d.cmm=sun.java2d.cmm.kcms.KcmsServiceProvider : tento parametr je nutno nastavit pro generovani nahledu z pdf. Zaroven musi byt nainstalovana spravna verze javy: jdk od Oracle  
   -Xmx: pameti pridana procesu tomcatu. Nejvic vyzaduje generovani nahledu. Nektere obrazky jsou moc velke. Cim vic, tim lip.  
Tomcat provadi veskerou komunikaci se SOLRem pro ziskani dokumentu z indexu. Prohlizec nepristupuje primo k SOLRu. 
Nahledy obrazku jsou ulozene na disku, v konfiguracnim adresari. Prohlizec nema primy pristup k nim. Aplikace je podava na zaklade prav uzivatelu.    

Indexace:  
Aplikace indexuje existujici databazi AMCR. Datovy model:  
![](https://github.com/ARUP-CAS/arup-da-amcr/wiki/Domain_Model.png)

Indexace ziska data z exportu do csv formatu.  
Indexace probiha dvoufazove:   
  - v prvni fazi indexujeme vsechny pomocne tabulky do dvou core, relations a export.  
  - nasledne indexujeme core dokument, kde jsou dokumenty ulozene s celou vazebnou strukturu.  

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
  `

   
## Popis aplikace:   
Přihlášení do aplikace probíhá prostřednictvím AMCR API. Existuji následující typy uživatelů:  
* A anonym  
* B badatel  
* C archeolog  
* D archivář  
* E administrátor  

Popis vyhledávání v Digitálním archivu AMČR:  
  - Hledani: provádí fulltextové vyhledávání v datech na základě dotazu zadaného uživatelem
  - ROzšířené hledíni: omezuje hledaní výrazu na konkrétni zvolené pole. V dotazu lze kombinovat více polí opakováním pomocí "přidat další kriterium"  
  - Mapa: zobrazuje PIANy nalezených dokumentů na mapě. Při vvětším počtu nálezu se mapa zobrazuje jako grafy hustoty vyskytu bodů.    
  - Filtry: umožňuje počet vyhledaných dokumentů zůžit prostřednictvím hodnot filtrů v pravém sloupci.    
  - Detaily:  
  - Zobrazeni záznamu: umožňuje uživateli prohlížet zvětšené náhledy dokumentů, a take stažení připojených souborů, máli uživatel oprávnění.    
 
   

