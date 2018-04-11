Aplikace používá nasledující funckce pro komunikace s AMCR API: 

 - get_sid
 - login
 - get_current_user

 - Pro indexace: get_list. 

Současně používá export api ve formě: 

   http://api.archeologickamapa.cz/export_api/0/?do=TABLENAME&key=XXX 

pro tabulky:
 - dokument     
 - akce  
 - pian  
 - neident_akce  
 - lokalita  
 - dokumentacni_jednotka  
 - jednotka_dokumentu   
 - komponenta_dokumentu  
 - komponenta  
 - externi_zdroj  
 - vazba_projekt_akce  
 - soubor  
 - odkaz  
 - nalez  
 - nalez_dokumentu  
 - extra_data  
 - externi_odkaz  
