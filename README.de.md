# ns8-postgresql18

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

PostgreSQL v18 ist ein leistungsfähiges, quelloffenes objektrelationales Datenbanksystem. In mehr als 35 Jahren aktiver Entwicklung hat es sich einen ausgezeichneten Ruf für Zuverlässigkeit, robuste Funktionen und Leistung erworben.

pgAdmin ist die beliebteste und funktionsreichste Open-Source-Plattform für Verwaltung und Entwicklung mit PostgreSQL, der fortschrittlichsten Open-Source-Datenbank der Welt.

# Dokumentation von pgadmin
- https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

## Von einem älteren PostgreSQL-Modul umsteigen

Backup und Wiederherstellung beruhen auf `pg_dumpall`. Der Dump ist daher eine einfache
SQL-Datei und nicht an eine Hauptversion gebunden. Um von `ns8-postgresql` (v14) oder
`ns8-postgresql16` auf dieses Modul umzusteigen, sichern Sie die alte Instanz, installieren Sie
dieses Modul und stellen Sie das Backup darin wieder her.

Hinweis für Maintainer: Ab PostgreSQL 18 hat das ursprüngliche Image
`PGDATA` nach `/var/lib/postgresql/18/docker` und sein Volume nach
`/var/lib/postgresql` verschoben. Das Volume `pgdata` ist entsprechend eingebunden und darf nicht
wie in den Modulen v14 und v16 unter `/var/lib/postgresql/data` eingebunden werden.

## Installation

https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

Erstellen Sie eine Instanz des Moduls mit:

    add-module ghcr.io/stephdl/v18postgresql:latest 1

Der Befehl gibt den Namen der Instanz zurück.
Beispielausgabe:

    {"module_id": "v18postgresql1", "image_name": "v18postgresql", "image_url": "ghcr.io/stephdl/v18postgresql:latest"}

## Konfiguration

Angenommen, die postgresql-Instanz heißt `v18postgresql1`.

Rufen Sie `configure-module` mit den folgenden Parametern auf:
- `host`: ein vollständiger Domänenname für die Anwendung pgadmin
- `http2https`: schaltet die Umleitung von HTTP auf HTTPS ein oder aus (true/false)
- `lets_encrypt`: schaltet das Let's-Encrypt-Zertifikat ein oder aus (true/false). Nach dem Klonen, Verschieben oder Wiederherstellen ist es immer ausgeschaltet, weil das DNS noch auf den anderen Knoten zeigen kann.


Beispiel:

```
api-cli run configure-module --agent module/v18postgresql1 --data - <<EOF
{
  "host": "postgresql.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

Der obige Befehl:
- startet und konfiguriert die postgresql-Instanz
- konfiguriert einen virtuellen Host in Traefik für den Zugriff auf die Instanz


## Standard-Zugangsdaten

Melden Sie sich mit den Standard-Zugangsdaten bei pgAdmin an:
```
Username: admin@nethserver.org
Password: Nethesis,1234
```
Die Anmelde-URL finden Sie in der Eigenschaft host.

Es wird dringend empfohlen, das Standardpasswort bei der ersten Anmeldung zu ändern.

## Mit der Datenbank verbinden

1 - lokal, mit der Wartungsdatenbank

    runagent -m v18postgresql1 podman exec -ti postgresql-app psql -U postgres


2 - innerhalb des Clusters, über das Netzwerk

Um sich über das Netzwerk mit dem Container zu verbinden, muss zuerst psql auf Ihrem lokalen Rechner installiert sein. Dieses Werkzeug wird benötigt, um eine Verbindung zur PostgreSQL-Datenbank im Container herzustellen.

Mit dem folgenden Befehl stellen Sie die Verbindung her:


`psql -h IP_of_Node -U postgres -d postgres -p ${TCP_PORT_PGSQL}`

Die Teile des Befehls bedeuten:

`IP_of_Node`: die interne WireGuard-IP-Adresse des Knotens, auf dem der Container läuft, zum Beispiel 10.5.4.1. Diese IP-Adresse ist nur innerhalb des NS8-Clusters erreichbar, nicht von außerhalb. Der zugehörige Port ist in der Firewall nicht geöffnet, daher ist die Kommunikation auf das interne Netzwerk beschränkt.

`${TCP_PORT_PGSQL}`: Diese Umgebungsvariable steht für den TCP-Port von PostgreSQL. Sie wird im Modul konfiguriert und ist auf der Seite Einstellungen im Menü Erweitert zu sehen.

Postgres-Passwort: Das Passwort des Benutzers postgres liegt in einer geheimen Datei, /home/v18postgresql1/.config/state/secrets/passwords.env.

Damit die Verbindung gelingt, muss psql auf Ihrem lokalen Rechner installiert und richtig konfiguriert sein.

## Konfiguration abrufen
Sie können die Konfiguration abrufen mit

```
api-cli run get-configuration --agent module/v18postgresql1
```

## Deinstallation

So deinstallieren Sie die Instanz:

    remove-module --no-preserve v18postgresql1


## Fehlersuche

Einige Befehle sind für die Fehlersuche nützlich

- Das Modul läuft unter einem Agenten, der viele Umgebungsvariablen setzt (in /home/v18postgresql1/.config/state). Es kann hilfreich sein, sie zu prüfen,
und zwar im root-Terminal

    `runagent -m v18postgresql1 env`

- Sie können in die Umgebung von runagent wechseln, um Skripte zu testen. Alle Umgebungsvariablen sind dann gesetzt
  
    `runagent -m v18postgresql1`

 der Pfad lautet dann:

```
    echo $PATH
    /home/v18postgresql1/.config/bin:/usr/local/agent/pyenv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/
```

- wenn Sie einen Container untersuchen oder seine Umgebung sehen möchten
 `runagent -m v18postgresql1`
 ```
podman ps
```

Sie können sehen, welche Umgebungsvariablen im Container gesetzt sind
```
podman exec  postgresql-app env
```

Sie können eine Shell im Container öffnen

```
podman exec -ti   postgresql-app sh
/ # 
```
## Tests

Das Programm zum Ausführen der Tests liegt in `ns8-github-actions` und wird von allen Modulen gemeinsam genutzt. Installieren Sie es einmalig:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Danach in diesem Verzeichnis:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/v18postgresql:latest

Mit `RUN_UI_TESTS=true` laufen auch die Tests mit dem Tag `ui`. Sie nehmen die Seiten des Moduls
in cluster-admin auf und legen sie in `tests/outputs/browser/screenshot/` ab.

Die Tests sind mit [Robot Framework](https://robotframework.org/) geschrieben

## Übersetzungen

Die Oberfläche ist ins Englische, Französische, Italienische, Deutsche, Spanische, Portugiesische,
Baskische und Arabische übersetzt, in `ui/public/i18n/<lang>/translation.json`. Dieses README ist
ins Französische, Spanische, Italienische und Deutsche übersetzt, in `README.<lang>.md`.
