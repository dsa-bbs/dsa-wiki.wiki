Das folgende Installationsskript wird direkt nach der Basisinstallation von Ubuntu Server 24.04.1 LTS ausgeführt und ermöglicht die automatische Ausführung folgender Installationsschritte:
1. Update des Linux-Systems
2. Installation aller erforderlichen Pakete (u.a. Apache, PHP, Mysql, Git)
3. Vorbereitung der Datenbankverbindung
4. Einrichten des Webverzeichnisses (Download per Git, Setzen der Dateiberechtigungen)

> [!NOTE]
> Nach der Installation per Skript muss noch die Datenbankverbindung zum internen Webserver (dsa-verwaltung) und SSL eingerichtet werden:
> - Auf dem internen Webserver (dsa-verwaltung) muss der Datenbanknutzer remote_temp das Recht erhalten vom Formularserver zuzugreifen.
> - Auf dem Formularserver (dsa-formular) muss in /var/www/verbinden_temp.php die IP-Adresse des internen Webserbers (dsa-verwaltung) angegeben werden.
> - Die Wertelisten im Formular werden erst gefüllt sein, wenn der interne Webserver die WL vom edoo.sys DSS geladen hat.
> - Stellen Sie den Formularserver auf SSL (Port 443) um.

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

# Installationsskript für dsa_formular (externer Webserver) auf Ubuntu 24.04.1 LTS

# System aktualisieren
sudo apt update && sudo apt upgrade -y

# Apache, MySQL und PHP installieren
sudo apt install apache2 mysql-server php php-mysql libapache2-mod-php composer unzip wget vim curl git -y


######### BEGINN DER ZU SETZENDEN VARIABLEN #############################################################

# GitHub-Zugangstoken (wird einmalig zur Einrichtung der ssh-Verbindung benötigt und muss das 'admin:public_key' Recht haben.)
GH_TOKEN="DenVonIhnenAufGitHubGeneriertenToken"

# MySQL konfigurieren
MYSQL_ROOT_PASSWORD="IhrStarkesPasswort"
USER_TEMP="remote_temp"
USER_TEMP_PASSWORD="IhrStarkesPasswort"
USER_WWW="user_www"
USER_WWW_PASSWORD="IhrStarkesPasswort"

# IP des Verwaltungsservers:
IP_VERWALTUNG="192.168.50.14"

######### ENDE DER ZU SETZENDEN VARIABLEN ##############################################################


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
sudo rm -rf /var/www/html//*
sudo git clone git@github.com:dsa-bbs/dsa-formular.git /var/www/html/anmeldung/ || { echo "Fehler: Repository konnte nicht geklont werden!"; exit 1; }

# Demodaten bereitstellen
sudo cp /var/www/html/anmeldung/daten_demo/svp_* /var/www/html/anmeldung/daten/

sudo chown -R www-data:www-data /var/www/html/anmeldung/
sudo chmod -R 755 /var/www/html/anmeldung/
sudo cp /var/www/html/anmeldung/systemumgebung/DB-Verbindungen_oberhalb_webroot/* /var/www/

# Platzhalter 'GEHEIM' ersetzen
sudo find /var/www/ -type f -exec sed -i "s/GEHEIM/$MYSQL_ROOT_PASSWORD/g" {} \;

# Benutzer in Verbindungsdateien ersetzen
sudo sed -i "s/root/$USER_TEMP/g" /var/www/verbinden_temp.php
sudo sed -i "s/192.168.50.14/$IP_VERWALTUNG/g" /var/www/verbinden_temp.php

# Einstellungen in config.php anpassen:
sudo sed -i "s/\$ldap_aktiviert = 1/\$ldap_aktiviert = 0/g" /var/www/html/anmeldung/config.php

# Zeilen aus config.php löschen
CONFIG_FILE="/var/www/html/anmeldung/config.php"
sudo sed -i '/\$schuljahre\["24-25"\]/,/;/d' "$CONFIG_FILE"
sudo sed -i "s/\$ldap_aktiviert = 1/\$ldap_aktiviert = 0/g" /var/www/html/anmeldung/config.php


# Lokale IP ermitteln
LOCAL_IP=$(hostname -I | awk '{print $1}')

# Apache neu starten
sudo systemctl restart apache2

# Abschlussmeldung
echo "Installation abgeschlossen. Besuchen Sie http://$LOCAL_IP/anmeldung, um Ihre Website zu sehen."

```


