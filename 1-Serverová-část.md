# Serverová část
O serverovou část se stará Tomcat server. Serverovou část reprezentují jednotlivé servlety pro komunikaci s API AMČR, SOLR, servlety pro komunikaci s klientskou aplikací a ostatní podpůrné servlety. 

Aplikace provádí prostřednictvím servletů veškerou komunikaci se Solr pro získání dokumentu z indexu. Prohlížeč nikdy nepřistupuje přímo k Solr procesu. Náhledy obrázků jsou uložené v adresáři specifikovaném konfigurací. Prohlížeč k nim nemá přímý přístup. Aplikace je poskytuje na základě práv uživatelů opět prostřednictvím servletu.

## Používané servlety a jejich popis
* '''InitServlet''' - interní servlet, nastavuje cesty
* '''IndexerServlet''' - indexer se stará o získávání dat z AMČR API a o indexaci do SOLR
* '''ImageServlet''' a '''PdfServlet''' - poskytují náhledy souborů. Soubory nejsou přímo přístupné pro prohlížeč. Servlety testují zda uživatel má práva získat soubor, pokud ano tak ho poskytnou
* '''StaticServlet''' - interní servlert mapuje adresy URL. Zachytává adresy URL
* '''SearchServlet''' - dává výsledky hledání ze SOLR, SOLR není dostupný zvenčí
* '''ConfigServlet''' - mergovanání konfigurací viz kapitola konfigurace, klient nemá přístup do konfigurace. Konfigurace pro serverovou i klientskou část
* '''I18nServlet''' - servlet starající se o lokalizace
* '''LoginServlet''' - provádí přihlášení proti API AMČR a ukládá tato do session
* '''FavoritesServlet''' - ukládá a vrací obsah oblíbených. Dostupné pro registrované
* '''TextsServlet''' - servlet slouží k ukládání a vracení editovatelných součástí homepage

## Struktura aplikace
Pro Tomcat se očekává vybuildovaná aplikace ve formátu balíku Web Archive. Tento balík se ukládá do adresáře webapps Tomcat serveru. Balík Web Archive obsahuje adresářové struktury:
* / - kromě podadresářů je v balíku statický soubor index.html a klientská JavaScript aplikace
* /assets - zde jsou vlastnosti, styly, fonty a výchozí konfigurace aplikace
* /META-INF - adresář metadat aplikace
* /WEB-INF/classes - obsahuje třídy pro komunikaci se SOLR, generování náhledů, poskytování souborů a ostatní třídy
* /WEB-INF/lib - obsahuje knihovny aplikace i knihovny používané tomcatem
* /WEB-INF/web.xml - obsahuje specifikaci servletů

## Konfigurace
O načítání konfigurace se stará ConfigServlet. Tento načte výchozí konfiguraci, jak je uchystána po buildu aplikace a následně do této výchozí konfigurace promítne uživatelskou konfiguraci, která leží mimo strukturu aplikace. Toto servlet dělá jak pro klientskou, tak pro serverovou část.

### Klientská část
Klientská část obsahující výchozí hodnoty je v souboru assets/config.json. Zde jsou zkonfigurovány parametry, který používá JavaScript pro zobrazení, např. překlady, facety, počty řádků. Aplikace se z prohlížeče dotáže na tento soubor. Tato konfigurace je výchozí a mění se s buildem aplikace. Konfigurační soubor v repozitáři:
https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/ngClient/src/assets/config.json

### Serverová část
V souboru WEB-INF/classes/cz/incad/arup/searchapp/server_config.json je serverová část konfigurace. Zde jsou zkonfigurovány parametry připojení do API AMČR, parametry spojení se Apache Solr, překlady, parametry pro zpracování zdrojových dokumentů, parametry uživatelů, indexace, cesty a ostatní. Konfigurační soubor v repozitáři:
https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/resources/cz/incad/arup/searchapp/server_config.json

### Společná uživatelská část
Veškeré uživatelské změny konfigurace je potřeba dělat mimo root aplikace v souboru  %HOME%/.amcr/config.json. Tento obsahuje uživatelskou konfiguraci pro klientskou (sekce "client":{ ... } ) i serverovou (sekce "server":{ ... }) část aplikace. Soubor obsahuje i přístupy a různá ostatní nastavení. Hodnoty zde uvedené přepíší výchozí hodnoty z výchozích konfiguračních souborů. Umístění této externí konfigurace lze změnit:
* pomocí systemové proměnné. Při startu tomcat přidáním JAVA proměnné -Damcr_app_dir=adresarkdebudeconfig.json nebo
* v nastavení context.xml aplikace

### Struktura konfiguračního souboru
Serverová a klientská část je v rámci svých oddílů vymezených složenými závorkami { "server": {}, "client":{} }. Minimální konfigurací serverové části je uživatel a heslo do API AMČR:


    "amcrapi": { "url": "http://jmeno.serveru-s-api.cz/~uzid/isamcr-p-5-8-21/xmlrpc/0/?t=600", "user": "", "pwd": "", ... }

Rozhraní má několik editovatelných částí, které si aplikace čte ze souborů nacházejících se v souborech konfiguračního adresáře. Takto lze editovat následující části:
* about.html - text na hlavní stránce
* news.html - text s novinkami v pravé části hlavní stránky

Texty je možné lokalizovat pomoci sufixu s kódem jazyka. Např. about_en.html bude aktivní při rozhraní přepnutém do anglického jazyka. 

Konfigurace aplikace se řídí dvěma soubory, zvášť pro serverovou a klientskou část:

* Klientská část:
https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/ngClient/src/assets/config.json

* Serverová část:
https://github.com/ARUP-CAS/arup-da-amcr/blob/master/searchapp/src/main/resources/cz/incad/arup/searchapp/server_config.json

Konfiguraci je možno upravovat externě. Výchozí umístění je %HOME%/.amcr/config.json.
Umístění externího souboru lze změnit.
 1. pomocí systemové proměnné. Při startu tomcat přidáním JAVA proměnné -Damcr_app_dir=adresarkdebudeconfig.json
nebo
 2. v nastavení context.xml aplikace.  <Parameter name="app_dir" value="/var/lib/archeo/amcr"
         override="false"/>
  
Externě definovaný soubor slouží pro obě části konfigurace, serverovou a klientskou. 

## Konfigurační soubor:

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

Rozhranní má několik editovaltelných částí, které si aplikace čte ze souborů nacházejícich se v texts konfiguračního  adresáře. Takto lze editovat následující části:
  
* about.html: Text na hlavní stránce
* news.html: Text s novinkami v pravé části hlavní stránky

Texty je možné lokalizovat pomoci sufixu s kódem jazyka. Např. about_en.html bude aktivní při rozhraní přepnutém do anglického jazyka.

//Umístění Solr z pohledu aplikačního serveru

	"solrhost": "http://localhost:8983/solr/",

//Název collection v solru

	"core": "amcr/",

//Název kolekce v solru
 
	"exportCore": "export/",
	"csvRelationsCore": "relations/",
	"dokumentsCore": "dokument/",
	"handlers" : ["select", "full"],

// Minimální uživatelská role pro spuštění indexace

	"indexSecLevel" : "E",

//Konfigurace překladu

	"translations": {
		"jazyk_dokumentu": {
			"heslar": "jazyk_dokumentu",
			"label": "caption"
		},
		"typ_dokumentu": {
			"heslar": "typ_dokumentu",
			"label": "caption"
		},
		"organizace_autora": {
			"heslar": "organizace",
			"label": "caption"
		},
		"pristupnost_dokument": {
			"heslar": "pristupnost_dokument",
			"label": "vyznam"
		},
		"rada": {
			"heslar": "rada",
			"label": "vysvetlivka"
		},
		"ulozeni_originalu": {
			"heslar": "ulozeni_originalu",
			"label": "caption"
		},
		"material_dokumentu": {
			"heslar": "material_dokumentu",
			"label": "caption"
		},
		"katastr": {
			"heslar": "katastr",
			"label": "caption"
		},
		"okres": {
			"heslar": "okresy",
			"label": "full_name"
		}
	},
	"typ_vazby": {
		"1": "akce",
		"5": "lokalita",
		"23": "neidentifikovaná akce"
	},
	"kategoriet": {
		"nálezová zpráva": "texty",
		"příloha NZ/ZAA": "texty",
		"expertní posudek": "texty",
		"restaurátorská zpráva": "texty",
		"investorská zpráva": "texty",
		"hlášení/ZAA": "texty",
		"text jiný": "texty",
		"data analytická": "ddata",
		"data geodetická": "ddata",
		"data geofyzikální": "ddata",
		"data GPS": "ddata",
		"data terénního výzkumu": "ddata",
		"data vektorového plánu": "ddata",
		"foto krajiny": "foto",
    "foto lokality": "foto",
    "foto výzkumu/sondy": "foto",
    "foto osobní": "foto",
		"foto osobní (mimo ter. výzkum)": "foto",
		"foto pracovní": "foto",
		"foto objektu": "foto",
    "foto předmětu": "foto",
    "foto mikro": "foto",
    "foto konzervace": "foto",
		"letfoto krajiny": "lfoto",
		"letfoto lokality": "lfoto",
		"letfoto výzkumu": "lfoto",
		"letfoto vegetačních příznaků": "lfoto",
		"letfoto půdních příznaků": "lfoto",
		"letfoto sněžných příznaků": "lfoto",
		"letfoto stínových příznaků": "lfoto",
		"plán regionu": "mplany",
		"plán lokality": "mplany",
		"plán výzkumu": "mplany",
		"plán sondy": "mplany",
		"plán objektu": "mplany",
		"mapa topografická": "mplany",
		"mapa speciální": "mplany",
		"mapa stará": "mplany",
		"mapa historická": "mplany",
		"mapa EN/katastru": "mplany",
		"mapa SMO5": "mplany",
		"-": "neuvedeno"
	},
	"kategorie": {
		"22": "foto",
		"23": "foto",
		"24": "lfoto",
		"25": "lfoto",
		"26": "lfoto",
		"27": "lfoto",
		"28": "lfoto",
		"29": "lfoto",
		"30": "lfoto",
		"31": "mplany",
		"10": "ddata",
		"32": "mplany",
		"11": "ddata",
		"33": "mplany",
		"12": "ddata",
		"34": "mplany",
		"13": "ddata",
		"35": "mplany",
		"14": "foto",
		"36": "mplany",
		"15": "foto",
		"37": "mplany",
		"16": "foto",
		"38": "mplany",
		"17": "foto",
		"39": "mplany",
		"18": "foto",
		"19": "foto",
		"1": "texty",
		"2": "texty",
		"3": "texty",
		"4": "texty",
		"5": "texty",
		"6": "texty",
		"7": "texty",
		"8": "ddata",
		"9": "ddata",
		"40": "mplany",
		"41": "mplany",
		"20": "foto",
		"42": "neuvedeno",
		"21": "foto"
	},
  
//Konfigurační parametry pro dotazování pro API. Používá se pro login

	"amcrapi": {
		"url": "http://jmeno.serveru-s-api.cz/~uzid/isamcr-p-5-8-21/xmlrpc/0/?t=600",
		"user": "",
		"pwd": "",
		"params": {
			...
	},

//Url pro indexace

	"csvApiPoint": "http://api.archeologickamapa.cz/export_api/0/?do=%s&key=77ESt969465wt7V2Xp9Mt13jG",

//Seznam tabulek pro indexace

	"csvTables": [
		"akce",
		"pian",
		"neident_akce",
		"lokalita",
		"dokumentacni_jednotka",
		"jednotka_dokumentu",
		"komponenta_dokumentu",
		"komponenta",
		"externi_zdroj"
	],

//Seznam vazebných tabulek

	"csvRelationTables": [
		"vazba_projekt_akce",
		"soubor",
		"odkaz",
		"nalez",
		"nalez_dokumentu",
		"extra_data",
		"externi_odkaz"
	],

//Seznam indexovaných poli v každé tabulce

      "indexFieldsByType":{
		"extra_data": [
      "datum_vzniku",
      "pas",
      "easting",
      "northing",
      "zachovalost",
      "nahrada",
      "pocet_variant_originalu",
      "index",
      "odkaz",
      "format",
      "meritko",
      "vyska",
      "sirka",
      "cislo_objektu",
      "zeme",
      "region",
      "udalost",
      "udalost_typ",
      "rok_od",
      "rok_do",
      "osoby"
      ],
		"akce": ["stav","pristupnost","ident_cely","okres","katastr","dalsi_katastry","vedouci_akce",
			"organizace","vedouci_akce_ostatni","organizace_ostatni","lokalizace","datum_zahajeni_v",
			"datum_ukonceni_v","hlavni_typ","vedlejsi_typ","poznamka","ulozeni_nalezu"],
		"lokalita":["stav","pristupnost","ident_cely","typ_lokality","okres","katastr",
			"dalsi_katastry","nazev","druh","popis","poznamka"],
		"soubor": ["nazev","rozsah","mimetype","size_bytes","filepath"],
		"komponenta":["ident_cely","obdobi","jistota","presna_datace","areal",
		 "aktivita_sidlistni","aktivita_pohrebni","aktivita_vyrobni","aktivita_tezebni","aktivita_kultovni",
	 "aktivita_komunikace","aktivita_deponovani","aktivita_boj","aktivita_jina","aktivita_intruze","poznamka"],
		"nalez":["typ_nalezu","kategorie","druh_nalezu","specifikace","pocet","poznamka"],
		"pian":["ident_cely","geom","presnost","typ","centroid_e","centroid_n"]
	},
	"csvRelations": {
		"akce":["odkaz", "jednotka_dokumentu"],
		"lokalita":["odkaz", "jednotka_dokumentu"],
		"pian":[],
		"neident_akce":["odkaz", "jednotka_dokumentu"],
		"dokumentacni_jednotka":[],
		"jednotka_dokumentu":[],
		"komponenta_dokumentu":[],
		"komponenta":[],
		"externi_zdroj":[]
	},

//Zvláštní typy relací pro prohledávání

	"csvExcludeRelations":[
	  "foto osobní",
	  "foto události",
	  "foto objektu",
	  "foto předmětu",
	  "foto mikro",
	  "foto konzervace",
	  "plán objektu"`
	],

//Zobrazované akce a lokality podle stavu

	"csvStavyAkce":["0", "4","5","8"],
	"csvStavyLokalita":["1","3"],

//Hesláře

    "heslare":[
    "organizace",
    "uzivatele",
    "kraje",
    "okresy",
    "katastr",
    "specifikace_data",
    "pristupnost",
    "typ_dj",
    "typ_sondy",
    "obdobi_prvni",
    "obdobi_druha",
    "areal_prvni",
    "areal_druha",
    "typ_nalezu",
    "objekt_kategorie",
    "predmet_kategorie",
    "objekt_druh",
    "predmet_druh",
    "tvar",
    "presnost",
    "typ_pian",
    "typ_organizace",
    "kulturni_pamatka",
    "podnet",
    "povrch",
    "typ_lokality",
    "aktivity",
    "autorska_role",
    "dohlednost",
    "format_dokumentu",
    "jazyk_dokumentu",
    "letiste",
    "material_dokumentu",
    "nahrada",
    "pocasi",
    "rada",
    "specifikace_objektu_prvni",
    "specifikace_objektu_druha",
    "typ_dokumentu",
    "typ_dokumentu_selectable",
    "typ_externiho_zdroje",
    "typ_projektu",
    "typ_udalosti",
    "zachovalost",
    "zeme",
    "specifikace_predmetu",
    "typ_akce_prvni",
    "typ_akce_druha",
    "posudek",
    "ulozeni_originalu",
    "zm10",
    "zm50",
    "typ_material_rada",
    "druh_lokality_prvni",
    "druh_lokality_druha"
	],

//Adresář zdrojových obrázků

	"imagesDir": "%HOME%/AMCR - soubory/",

//Adresář pro generované náhledy

	"thumbsDir": "%HOME%/.amcr/thumbs/",

//Adresář malých náhledu

	"thumbWidth": 100,
	"thumbHeight": 100,

//Rozměry velkých náhledů

	"mediumHeight": 1000,

//Zpracovatelná velikost obrázků 

	"maxPixels": 5000000,

//Průhlednost vodoznaku

	"watermark.alpha": 0.5

