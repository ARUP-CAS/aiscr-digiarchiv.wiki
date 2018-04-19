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

