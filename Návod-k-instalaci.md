# Návod pro nasazení aplikace shptowkt na produkční server
## 1. Požadavky na server

* Debian GNU/Linux 11 (bullseye)
* Node.js v18.20.3
* npm 10.7.0
* PM2 5.3.1
* Apache 2.4.59

## 2. Struktura projektu
/var/www/shptowkt/
* ├── client/           (obsahuje build React aplikace)
* └── server/           (obsahuje Node.js server)
## 3. Kroky pro nasazení
### a) Příprava serveru

Ujistěte se, že máte nainstalované všechny potřebné softwary ve správných verzích.

Nainstalujte globálně PM2:

`npm install -g pm2`


### b) Nasazení klientské části (React)

Nahrajte obsah složky client do _/var/www/shptowkt/client_

Ujistěte se, že index.html je přítomen v kořenovém adresáři client

### c) Nasazení serverové části (Node.js)

Nahrajte obsah složky server do _/var/www/shptowkt/server_

V adresáři _/var/www/shptowkt/server_ spusťte:

`npm install`

Vytvořte složku pro uploads, pokud neexistuje:

`mkdir -p /var/www/shptowkt/server/uploads`

### d) Konfigurace a spuštění Node.js serveru

V adresáři _/var/www/shptowkt/server_ spusťte:

`pm2 start server.js --name "shptowkt"`

Ujistěte se, že server běží na portu 3005 (jak je nakonfigurováno v Apache)

### e) Konfigurace Apache

Nakopírujte poskytnutou Apache konfiguraci do _/etc/apache2/sites-available/shptowkt.conf_

Povolte stránku:

`a2ensite shptowkt.conf`

Restartujte Apache:

`systemctl restart apache2`

### f) SSL certifikát

Ujistěte se, že máte platný SSL certifikát od Let's Encrypt pro doménu [shptowkt.geogrep.cz](shptowkt.geogrep.cz)

### g) Firewall

Povolte porty 80 a 443 pro příchozí spojení

### h) Testování

Otevřete [https://shptowkt.geogrep.cz/](https://shptowkt.geogrep.cz/) ve webovém prohlížeči a ověřte, že aplikace funguje správně

## 4. Údržba

Aktualizace klientské části

Nahrajte nový build do _/var/www/shptowkt/client_

Aktualizace serverové části

Zastavte PM2 proces:

`pm2 stop shptowkt`

Aktualizujte soubory v _/var/www/shptowkt/server_

Spusťte `npm install` v případě změn v závislostech

Restartujte PM2 proces:

`pm2 start shptowkt`

## 5. Logování

### Apache logy:
* _/var/log/apache2/shptowkt_error.log_
* _/var/log/apache2/shptowkt_access.log_

### PM2 logy:
* `pm2 logs shptowkt`