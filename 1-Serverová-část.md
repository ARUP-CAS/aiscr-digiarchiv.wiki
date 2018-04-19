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

   `

  "amcrapi": { "url": "http://jmeno.serveru-s-api.cz/~uzid/isamcr-p-5-8-21/xmlrpc/0/?t=600", "user": "", "pwd": "", ... }

Rozhraní má několik editovatelných částí, které si aplikace čte ze souborů nacházejících se v souborech konfiguračního adresáře. Takto lze editovat následující části:
* about.html - text na hlavní stránce
* news.html - text s novinkami v pravé části hlavní stránky

Texty je možné lokalizovat pomoci sufixu s kódem jazyka. Např. about_en.html bude aktivní při rozhraní přepnutém do anglického jazyka. 

