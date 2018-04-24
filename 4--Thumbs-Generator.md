# Obsah:
[Thumbs Generator](#thumbs-generator)
* [Popis](#popis)
* [Konfigurace](#konfigurace)

# Thumbs Generator
## Popis
Samostatnou aplikací je Thumbs Generator pro vytváření náhledů. Thumbs Generator je java aplikace, která běží jako systémová služba pod neprivilegovaným uživatelem a má přístup k digitálním dokumentům systému AMČR a k tabulce v databázi s odkazy na tyto dokumenty. Aplikace generuje náhledy, které ukládá do struktury, ke které mají přístup vybrané servlety pod Tomcatem.
 
Soubory - náhledy jsou uloženy na disku dle názvu tak, aby rovnoměrně vytvářely adresářovou strukturu. Ta se skláda ze dvou písmen názvu odzadu, a má tři úrovně. Například soubor "MTX200900065.pdf" bude uložen do adresáře:
* malý náhled: .../thumbs/65/00/90/MTX200900065.pdf.jpg
* střední náhledy stránek: .../thumbs/65/00/90/MTX200900065.pdf/0.jpg .../thumbs/65/00/90/MTX200900065.pdf/1.jpg

Jakmile Thumbs Generator začne zpracovávat PDF soubor, tak jeho jméno uloží do souboru **processing.txt**. Pokud dojde k pádu procesu, tak při příštím spuštění procesu dojde ke kontrole obsahu processing.txt a případně je jeho obsah zapsán do souboru **unprocessables.txt**. Proces přeskakuje generování náhledů uvedených v tomto seznamu. Je na lidské obsluze zjistit, co je za problém s konkrétním PDF souborem a vyřešit jeho vnitřní formátování.

## Konfigurace

Thumbs Generator sdílí serverovou část konfigurace s ostatními servlety. Významným parametrem je položka maxpixels. Při generování náhledu může dojít k OutOfMemory chybě. To lze omezit právě tímto konfiguračním parametrem. Jeho hodnota znamená maximální počet pixelů (šiřka x výška) obrázku, který bude zpracován. Obrázky s větším počtem pixelů budou přeskočeny a toto přeskočení bude zalogováno jako "skipping page 3 in file xxx"
Po dokončení aplikace vypíše: "Generate thumbs finished. Files processed ..." a další doplňující informace.
