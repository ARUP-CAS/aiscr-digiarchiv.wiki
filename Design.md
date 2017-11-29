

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

Dotazovani  
  Aplikake dotazuje index ulozen v core "dokument"   

funkce pro admina - admin v solr proc a co, admin v aplikaci, co nastavuje:  
Solr:
  

   
Aplikace:   
  Konfigurace  

funkce pro uzivatele - popis aplikace pro uzivatele, druhy uzivatelu  

Popis:  
  - Hledani  
  - Rozsirene hledani  
  - Mapa  
  - Filtry  
  - Detaily  
  - Zobrazeni zaznamu  
  - Prihlaseni  
    . Druhy uzivatelu   

