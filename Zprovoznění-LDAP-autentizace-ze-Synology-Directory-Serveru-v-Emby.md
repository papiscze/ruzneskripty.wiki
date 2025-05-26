Cílem bylo nastavit Emby tak, aby pro přihlašování používalo uživatele z vašeho Synology Directory Serveru (který funguje jako Active Directory).

# 1. Základní ověření LDAP serveru a sítě
## 1.1. Ověřte dostupnost LDAP serveru (port 636):

Na serveru, kde běží Emby, otevřete terminál a zadejte:
`nc -vz 192.168.17.2 636`
- Očekávaný výsledek: Měli byste vidět zprávu o úspěšném připojení (např. Connection to 192.168.17.2 636 port [tcp/*] succeeded!). To potvrdí, že firewall na NAS neblokuje port 636 a síťová cesta je průchozí.
## 1.2. Ověřte LDAP dotaz a autentizaci:

Na serveru Emby spusťte v terminálu (důležité je spustit export LDAPTLS_REQCERT=never před každým ldapsearch, pokud nechcete spravovat certifikáty přes systém):
`export LDAPTLS_REQCERT=never`
`ldapsearch -x -H ldaps://192.168.17.2 -D "CN=Administrator,CN=Users,DC=doma,DC=local" -w "password" -b "DC=doma,DC=local" "(&(objectClass=user)(sAMAccountName=LDAP_USERNAME))"`
- Očekávaný výsledek: Měl by se vrátit záznam pro uživatele LDAP_USERNAME s jeho atributy (např. dn, sAMAccountName atd.).
### Co tím ověříte:
Správnost IP adresy a portu LDAP serveru.
Funkčnost šifrovaného spojení ldaps:// (i když dočasně bez ověření certifikátu).
Správnost Bind DN (CN=Administrator,CN=Users,DC=doma,DC=local) a Bind credentials (password).
Funkčnost User search base (DC=doma,DC=local) a User search filter ((&(objectClass=user)(sAMAccountName=LDAP_USERNAME))) pro nalezení uživatele.

## 2. Řešení problémů s SSL/TLS certifikátem v Emby
Původně Emby hlásilo chyby typu RemoteCertificateNameMismatch (neshoda jména v certifikátu a adresy, na kterou se připojujete) a RemoteCertificateChainErrors (problém s důvěryhodností certifikátu).

### 2.1. Získejte a uložte certifikát Synology NAS:
Získejte veřejnou část SSL/TLS certifikátu z vašeho Synology NAS (obvykle v Ovládacím panelu > Zabezpečení > Certifikát). Certifikát by měl začínat -----BEGIN CERTIFICATE----- a končit -----END CERTIFICATE-----.
Uložte ho na Ubuntu serveru do souboru s příponou .crt (např. synology_ldap.crt) do adresáře pro důvěryhodné CA certifikáty:
`sudo nano /usr/local/share/ca-certificates/synology_ldap.crt`
- Vložte obsah certifikátu a uložte (Ctrl+O, Enter, Ctrl+X)
## 2.2. Importujte certifikát do systémového úložiště CA certifikátů:

V terminálu spusťte:
`sudo update-ca-certificates`
- Očekávaný výsledek: Měli byste vidět zprávu 1 added, 0 removed. Tím se certifikát přidá do systémového seznamu důvěryhodných certifikátů a Emby mu bude důvěřovat.
## 3. Oprava DNS rozlišení jména pro Emby
I po vyřešení certifikátů Emby hlásilo chyby Resource temporarily unavailable a System.Net.NameResolution, což naznačovalo problém s DNS překladem jména rs422nas.doma.local na IP adresu 192.168.17.2.

### 3.1. Upravte soubor /etc/hosts na Ubuntu serveru:

Soubor /etc/hosts má prioritu před DNS dotazy a zajistí, že se název hostitele přeloží lokálně a spolehlivě.
Otevřete soubor s oprávněními root:
`sudo nano /etc/hosts`
- Na konec souboru přidejte řádek (pokud tam již není, nebo ho upravte):
192.168.17.2 nas.local
- Uložte a zavřete soubor (Ctrl+O, Enter, Ctrl+X).
## 3.2. Restartujte službu Emby:

Aby Emby načetlo změny v /etc/hosts a nové DNS nastavení, je potřeba restartovat jeho službu:
`sudo systemctl restart emby-server`
- Nebo podle toho, jakou službu Emby používá na vašem systému (např. sudo service emby-server restart)
## 4. Konečné nastavení Emby LDAP pluginu
- Po provedení všech předchozích kroků (ověření LDAP serveru, import certifikátu, oprava DNS) je čas na správné nastavení v administraci Emby:

LDAP server address: nas.local
Důvod: Musí se shodovat s Common Name (CN) v SSL/TLS certifikátu.
* LDAP server Port number: 636
* Důvod: Port pro zabezpečené LDAPS spojení.
* Povolit SSL: Zaškrtnuto
* Důvod: Povoluje šifrované spojení.
* SSL certificate thumbprint (SHA1): Ponechejte prázdné
* Důvod: Po importu certifikátu do systému Emby již nepotřebuje explicitní otisk.
* Bind DN: CN=Administrator,CN=Users,DC=doma,DC=local
* Důvod: Účet s oprávněním pro vyhledávání v LDAP adresáři.
* Bind credentials: password
* Důvod: Heslo pro Bind DN účet.
* User search base: CN=Users,DC=doma,DC=local
* Důvod: Oblast, ve které bude Emby hledat uživatele.
* User search filter: (&(objectClass=user)(sAMAccountName={0}))
- Důvod: Filtr pro nalezení uživatele podle jeho sAMAccountName (přihlašovací jméno v AD/Synology DS). {0} je zástupný symbol pro jméno zadané uživatelem v Emby.
Po dokončení všech těchto kroků a uložení nastavení v Emby by měla být LDAP autentizace funkční a uživatelé z vašeho Synology Directory Serveru by se měli být schopni přihlásit do Emby.