
konfigurace - konfigurace solr a webapp - lokace konfiguracnich souboru a popis vyznamnych parametru a jejich moznosti -   

Jak to funguje, co se kam dotazuje - aplikace kam saha, kam co posila:

Indexace: 
Aplikace indexuje existujici databazi AMCR. Datovy model: 
![](https://github.com/ARUP-CAS/arup-da-amcr/wiki/Domain_Model.png)

Indexace ziska data z exportu do csv formatu.
Indexace probehne dvoufazove: 
  - v prvni fazi indexujeme vsechny pomocne tabulky do dvou core, relations a export. 
  - nasledne indexujeme core dokument, kde jsou dokumenty ulozene s celou vazebnou strukturu. 

Dalsi pomocne cores: 
  - heslar pro zobrazeni seznamu hodnot z ruznych heslaru. 
  - translations: pro preklad heslaru. 
  - favorites: ulozene oblibene stranky uzivatelu. 

Dotazovani 
  Aplikake dotazuje index ulozen v core "dokument"

funkce pro admina - admin v solr proc a co, admin v aplikaci, co nastavuje - AH
Solr 
App 


funkce pro uzivatele - popis aplikace pro uzivatele, druhy uzivatelu

Popis 
Druhy uzivatelu

