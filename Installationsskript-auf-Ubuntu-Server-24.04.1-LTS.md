Das folgende Installationsskript wird direkt nach der Basisinstallation von Ubuntu Server 24.04.1 LTS ausgeführt und ermöglicht die automatische Ausführung folgender Installationsschritte:
1. Update des Linux-Systems
2. Installation aller erforderlichen Pakete (u.a. Apache, PHP, Mysql, Git)
3. MySQL sichern und konfigurieren
4. MySQL-Datenbanken und -Benutzer erstellen
5. Erstellung des SSH-Schlüsselpaars für GitHub und Upload des public-key in Ihren GitHub-Account
6. Einrichten des Webverzeichnisses (Download per Git, Setzen der Dateiberechtigungen)

<hr>

> [!IMPORTANT]
> <b>Das GitHub-Repository ist nicht öffentlich.</b> Deshalb sind vor der Installation zwingend folgende Schritte erforderlich:
> 1. Registrierung bei GitHub (falls noch kein persönlicher Account vorhanden)
> 2. Zuordnung dieses Accounts zu diesem GitHub-Projekt durch Dirk Fieser (Kontakt: dirk.fieser@bbs1-mainz.de)
> 3. Unter https://github.com/settings/tokens Generierung eines Token in Ihrem GitHub-Account (Mit ``admin:public_key`` als einzige erforderliche Berechtigung.)
> 4. Hinterlegung des Token im nachfolgenden Installationsskript 

<hr>

### Installationsscript
Kopieren Sie den Code auf der Linux-Konsole in eine Datei. 
Passen Sie die drei Passwörter _IhrStarkesPasswort_ in den ersten Zeilen des Skriptes an oder nach der Installation an. 
Machen Sie die Datei ausführbar mit `chmod +x <Dateiname>` und starten Sie sie.

```
#!/bin/bash

# System aktualisieren
sudo apt update && sudo apt upgrade -y

# Apache, MySQL und PHP installieren
sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql php-sqlite3 php-ldap unzip imagemagick php-imagick git python3 python3-venv python3-pip vim curl -y


######### BEGINN DER ZU SETZENDEN VARIABLEN #############################################################

# GitHub-Zugangstoken (wird einmalig zur Einrichtung der ssh-Verbindung benötigt und muss das 'admin:public_key' Recht haben.)
GH_TOKEN="DenVonIhnenAufGitHubGeneriertenToken"

# MySQL konfigurieren
MYSQL_ROOT_PASSWORD="IhrStarkesPasswort"
USER_TEMP="local_temp"
USER_TEMP_PASSWORD="IhrStarkesPasswort"
USER_WWW="user_www"
USER_WWW_PASSWORD="IhrStarkesPasswort"
USER_REMOTE_TEMP="remote_temp"
USER_REMOTE_TEMP_PASSWORD="IhrStarkesPasswort"

# IP des Formularservers:
IP_SERVER_REMOTE="192.168.50.13"

######### ENDE DER ZU SETZENDEN VARIABLEN ##############################################################

# Root-Authentifizierung auf Passwort umstellen
sudo mysql -u root <<EOF
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '$MYSQL_ROOT_PASSWORD';
FLUSH PRIVILEGES;
EOF

# MySQL-Datenbanken und -Benutzer erstellen
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD <<EOF
CREATE DATABASE anmeldung_temp;
CREATE DATABASE anmeldung_www_2526;
CREATE USER '$USER_TEMP'@'localhost' IDENTIFIED BY '$USER_TEMP_PASSWORD';
CREATE USER '$USER_WWW'@'localhost' IDENTIFIED BY '$USER_WWW_PASSWORD';
CREATE USER '$USER_REMOTE'@'$IP_SERVER_REMOTE' IDENTIFIED BY '$USER_REMOTE_TEMP_PASSWORD';

GRANT ALL PRIVILEGES ON anmeldung_temp.* TO '$USER_TEMP'@'localhost';
GRANT ALL PRIVILEGES ON anmeldung_temp.* TO '$USER_REMOTE'@'$IP_SERVER_REMOTE';
GRANT ALL PRIVILEGES ON anmeldung_www_2526.* TO '$USER_WWW'@'localhost';
FLUSH PRIVILEGES;
EOF

# SSH-Key für GitHub erstellen und hochladen:
# 1. SSH-Schlüsselpaar generieren (falls nicht vorhanden)
SSH_KEY="$HOME/.ssh/id_ed25519"
if [ ! -f "$SSH_KEY" ]; then
    echo "Erstelle neuen SSH-Schlüssel..."
    ssh-keygen -t ed25519 -C "github-ssh@$(hostname)" -f "$SSH_KEY" -N ""
else
    echo "SSH-Schlüssel existiert bereits."
fi

# 2. GitHub-Token für API-Zugriff abfragen
if [ -z "$GH_TOKEN" ]; then
    echo "Gib dein GitHub-Personal Access Token ein (muss 'admin:public_key' enthalten):"
    read -s GH_TOKEN
fi

# 3. Öffentlichen Schlüssel auslesen
PUB_KEY=$(cat "$SSH_KEY.pub")
KEY_TITLE="Auto-SSH-Key-$(date +%Y-%m-%d)"

# 4. Öffentlichen Schlüssel in das GitHub-Benutzerkonto hochladen
echo "Lade öffentlichen Schlüssel hoch..."

RESPONSE=$(curl -s -X POST \
     -H "Authorization: token $GH_TOKEN" \
     -H "Accept: application/vnd.github.v3+json" \
     -d "{\"title\":\"$KEY_TITLE\",\"key\":\"$PUB_KEY\"}" \
     "https://api.github.com/user/keys")

if echo "$RESPONSE" | grep -q "created_at"; then
    echo "Schlüssel erfolgreich hochgeladen!"
else
    echo "Fehler beim Hochladen des Schlüssels:"
    echo "$RESPONSE"
    exit 1
fi

# 5. GitHub-Host zu known_hosts hinzufügen (um SSH-Warnungen zu vermeiden)
echo "Füge github.com zu known_hosts hinzu..."
ssh-keyscan github.com >> ~/.ssh/known_hosts


# Website-Dateien bereitstellen
sudo rm -rf /var/www/html/verwaltung/*
sudo git clone git@github.com:dsa-bbs/dsa-verwaltung.git /var/www/html/verwaltung/ || { echo "Fehler: Repository konnte nicht geklont werden!"; exit 1; }

# Demodaten bereitstellen
sudo mkdir /var/www/csv-import
sudo cp /var/www/html/verwaltung/daten_demo/svp_* /var/www/csv-import/

sudo chown www-data:www-data /var/www/csv-import
sudo chown www-data:www-data /var/www/csv-import/*
sudo chmod 775 /var/www/csv-import
sudo chmod 775 /var/www/csv-import/*

sudo chown -R www-data:www-data /var/www/html/verwaltung/
sudo chmod -R 775 /var/www/html/verwaltung/
sudo chmod -R 777 /var/www/html/verwaltung/export/

sudo cp /var/www/html/verwaltung/systemumgebung/DB-Verbindungen_oberhalb_webroot/* /var/www/

# Platzhalter 'GEHEIM' ersetzen
sudo find /var/www/ -type f -exec sed -i "s/GEHEIM/$MYSQL_ROOT_PASSWORD/g" {} \;

# Benutzer in Verbindungsdateien ersetzen
sudo sed -i "s/root/$USER_WWW/g" /var/www/verbinden.php
sudo sed -i "s/root/$USER_WWW/g" /var/www/verbinden_www.php
sudo sed -i "s/root/$USER_TEMP/g" /var/www/verbinden_temp.php
sudo sed -i "s/\$ldap_aktiviert = 1/\$ldap_aktiviert = 0/g" /var/www/html/verwaltung/config.php

sudo sed -i "s/local_temp/$USER_TEMP/g" /var/www/db_pw.php
sudo sed -i "s/GEHEIM1/$USER_TEMP_PASSWORD/g" /var/www/db_pw.php
sudo sed -i "s/user_www/$USER_WWW/g" /var/www/db_pw.php
sudo sed -i "s/GEHEIM2/$USER_WWW_PASSWORD/g" /var/www/db_pw.php

# MySQL-Konfiguration anpassen:
sudo sed -i "s/bind-address\s*=\s*127\.0\.0\.1/bind-address = 0.0.0.0/g" /etc/mysql/mysql.conf.d/mysqld.cnf


# SQL-Dateien in die Datenbanken importieren
if [ -f "/var/www/html/verwaltung/db/migrations/db_structure_verwaltung_temp.sql" ]; then
    sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/db_structure_verwaltung_temp.sql
else
    echo "SQL-Datei für anmeldung_temp nicht gefunden. Überspringe Import."
fi

if [ -f "/var/www/html/verwaltung/db/migrations/db_structure_verwaltung_www.sql" ]; then
    sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_www_2526 < /var/www/html/verwaltung/db/migrations/db_structure_verwaltung_www.sql
else
    echo "SQL-Datei für anmeldung_www_2526 nicht gefunden. Überspringe Import."
fi

# Datenimport auf Zielserver
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/tb_inhalt_verwaltung_temp_senden_texte.sql
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/dauer.sql
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/klassenstufen.sql
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/schulformen.sql
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/geschlecht.sql
sudo mysql -u root -p$MYSQL_ROOT_PASSWORD anmeldung_temp < /var/www/html/verwaltung/db/migrations/religion.sql

# Zeilen aus config.php löschen
CONFIG_FILE="/var/www/html/verwaltung/config.php"
sed -i '/\/\/EXCLUDE INSTALL START/,/\/\/EXCLUDE INSTALL END/d' "$CONFIG_FILE"
sudo sed -i "s/\$ldap_aktiviert = 1/\$ldap_aktiviert = 0/g" /var/www/html/verwaltung/config.php


# Lokale IP ermitteln
LOCAL_IP=$(hostname -I | awk '{print $1}')

# Apache und MySQL neu starten
sudo systemctl restart apache2
sudo systemctl restart mysql

# Berechtigungen setzen
sudo chown -R www-data:www-data /var/www/html/verwaltung/
sudo chmod -R 775 /var/www/html/verwaltung/
sudo chmod -R 777 /var/www/html/verwaltung/export/

# phpmyadmin installieren
# Variablen definieren
DB_PASS="IhrStarkesPasswort"
PMA_PASS="IhrStarkesPasswort"
NETWORK="192.168."

# Voreinstellungen für phpMyAdmin setzen (automatische Antworten für debconf)
echo "phpmyadmin phpmyadmin/dbconfig-install boolean true" | sudo debconf-set-selections
echo "phpmyadmin phpmyadmin/app-password-confirm password $PMA_PASS" | sudo debconf-set-selections
echo "phpmyadmin phpmyadmin/mysql/admin-pass password $DB_PASS" | sudo debconf-set-selections
echo "phpmyadmin phpmyadmin/mysql/app-pass password $PMA_PASS" | sudo debconf-set-selections
echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" | sudo debconf-set-selections

# phpMyAdmin installieren
sudo apt install -y phpmyadmin

# Zugriff für 192.168.x.x erlauben (Apache-Konfiguration anpassen)
PMA_CONFIG="/etc/apache2/conf-available/phpmyadmin.conf"

sudo sed -i "s/Require local/Require ip $NETWORK/g" $PMA_CONFIG

# Apache2 neu starten
sudo systemctl restart apache2

# Installation abgeschlossen
echo "phpMyAdmin wurde erfolgreich installiert! Zugriff über: http://$(hostname -I | awk '{print $1}')/phh
pmyadmin"
echo "Zugriff von allen 192.168.x.x Clients wurde erlaubt!"

# Wertelisten einlesen:
echo "Grundlegende Wertelisten aus edoo.sys werden importiert..."
sudo /usr/bin/php /var/www/html/verwaltung/import_wl.php > /dev/null

# Abschlussmeldung
echo "Installation abgeschlossen. Besuchen Sie http://$LOCAL_IP/verwaltung, um Ihre Website zu sehen."

```


