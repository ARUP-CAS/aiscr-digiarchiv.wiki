# Apache Solr
Je použita standardní instalace Solr (viz Solr Tutorial). Do %solrhome%/server/solr umístíme konfigurační soubory, které jsou v repozitáři https://github.com/ARUP-CAS/arup-da-amcr/ v adresáři solr/.

Apache Solr běží jako samostatný lokální proces na výchozím portu TCP/8983. Na tento port se obrací vybrané servlety. Pro správné fungování by měl mít proces k dispozici paměť o stejné velikosti, jako je velikost indexu. V současné době to je 1GB. S růstem počtu dokumentů by se paměť měla navyšovat. Pamět Solru přidělíme pomoci startovacího skriptu parametrem -m (viz Solr Control Script Reference). Velikost paměti lze nastavit také v souboru s konfigurací, např. v bin/solr.in.sh, proměnná SOLR_HEAP.
