# Obsah
[Serverová část](#serverov%C3%A1-%C4%8D%C3%A1st)
* [Používané servlety a jejich popis](#ou%C5%BE%C3%ADvan%C3%A9-servlety-a-jejich-popis)
* [Struktura aplikace](#struktura-aplikace)
* [Indexace](#indexace)
* [Dotazování](#dotazov%C3%A1n%C3%AD)
* [Lokalizace](#lokalizace)
* [Používané služby API AMČR](#pou%C5%BE%C3%ADvan%C3%A9-slu%C5%BEby-api-am%C4%8Cr)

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

## Indexace
Aplikace indexuje existující databázi AMČR. Indexace získává data z exportu do csv formátu. Indexace probíhá dvoufázově:
* v první fázi se indexují všechny pomocné tabulky do dvou core, relations a export
* následně se indexuje core dokument, kde jsou dokumenty uložené s celou vazebnou strukturou
* Pro spuštění indexace slouží servlet IndexerServlet. Kompletní reindexaci dat vyvoláme zavoláním URL **url_aplikace/indexer?action=FULL**.
* Parametrem clean můžeme předem smazat index vyhledávacího systému, URL: **url_aplikace/indexer?action=FULL&clean=true**.
* Lze též indexovat pouze konkrétní dokument: **url_aplikace/indexer?action=INDEX_DOKUMENT&id=ident_cely_dokumentu**

Další pomocná cores:
* heslář pro zobrazení seznamu hodnot z různých heslářů.
* translations - pro překlad heslářů.
* favorites - uložené oblíbené stránky uživatelů.

Datový model je na schématu níže:
![](https://github.com/ARUP-CAS/arup-da-amcr/wiki/Domain_Model.png)

## Dotazování
Aplikace odesílá dotazy na index uložený v core "dokument". Při fulltextovém hledáni jsou nalezeny dokumenty obsahující hledaný výraz ve všech polích tabulek. Některé tabulky mají omezený seznam polí:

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

## Lokalizace
Lokalizační soubory mají JSON formát. Tyto soubory jsou umístěné v adresáři i18n. Pro každý jazyk musí být samostatný soubor s názvem xx.json, kde xx je jazykový kód. Například cs.json.
Výchozí soubory se nacházejí ve složce /assets/i18n applikace. Aplikace dohledá ostatní soubory nacházející se v adresáři %APP_DIR%/i18n/ a sloučí nalezené soubory s těmito výchozími v aplikaci následujícím způsobem:
* Pokud daný klíč existuje ve výchozím souboru, bude přepsán.
* Pokud klíč neexistuje, bude přidán.
Pro překlad heslářů je používán jiný přístup. V adresáři s uživatelskou konfigurací je složka "thesauri", která obsahuje seznam přeložených heslářů jako .csv soubory. Tyto soubory se indexují do Solr core translations. Každý záznam má následující pole:
* id
* heslar
* pole
* heslo
* cs
* en
Při volání /assets/i18n/cs.json, servlet I18n vrátí json, jde jsou sloučené výchozí json soubory a záznamy v Solr core translations. Například uvidíme:
* "zeme_Česká republika": "Česká republika",
* "areal_druha_polní opevnění": "polní opevnění",
které odpovídají obsahu heslářů:
* heslar: zeme, heslo: Česká republika, a obsah pole cs: Česká republika
* heslar: areal_druha, heslo: polní opevnění, a obsah pole cs: polní opevnění
Pokud nějaký klíč v lokalizačním souboru chybí, aplikace zobrazí hodnotu klíče.

## Používané služby API AMČR
Aplikace používá nasledující funckce pro komunikace s AMCR API:

* get_sid
* login
* get_current_user
* Pro indexace: get_list.

Současně používá export api ve formě:
http://api.archeologickamapa.cz/export_api/0/?do=TABLENAME&key=XXX
pro tabulky:

* dokument
* akce
* pian
* neident_akce
* lokalita
* dokumentacni_jednotka
* jednotka_dokumentu
* komponenta_dokumentu
* komponenta
* externi_zdroj
* vazba_projekt_akce
* soubor
* odkaz
* nalez
* nalez_dokumentu
* extra_data
* externi_odkaz

