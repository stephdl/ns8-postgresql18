# ns8-postgresql18

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

PostgreSQL v18 è un potente sistema di database relazionale a oggetti open source. Oltre 35 anni di sviluppo attivo gli hanno dato una solida reputazione di affidabilità, robustezza delle funzionalità e prestazioni.

pgAdmin è la piattaforma open source di amministrazione e sviluppo più diffusa e più ricca di funzionalità per PostgreSQL, il database open source più avanzato al mondo.

# Documentazione di pgadmin
- https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

## Migrare da un modulo PostgreSQL precedente

Il backup e il ripristino si basano su `pg_dumpall`, quindi il dump è un semplice file SQL e
non è legato a una versione principale. Per passare da `ns8-postgresql` (v14) o da
`ns8-postgresql16` a questo modulo, eseguire il backup della vecchia istanza, installare questo
modulo e ripristinarvi il backup.

Nota per i manutentori: a partire da PostgreSQL 18, l'immagine originale ha spostato
`PGDATA` in `/var/lib/postgresql/18/docker` e il suo volume in
`/var/lib/postgresql`. Il volume `pgdata` è montato di conseguenza e non deve
essere montato su `/var/lib/postgresql/data`, a differenza dei moduli v14 e v16.

## Installazione

https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

Creare un'istanza del modulo con:

    add-module ghcr.io/stephdl/v18postgresql:latest 1

Il comando restituisce il nome dell'istanza.
Esempio di output:

    {"module_id": "v18postgresql1", "image_name": "v18postgresql", "image_url": "ghcr.io/stephdl/v18postgresql:latest"}

## Configurazione

Supponiamo che l'istanza postgresql si chiami `v18postgresql1`.

Eseguire `configure-module` con i seguenti parametri:
- `host`: un nome di dominio completo per l'applicazione pgadmin
- `http2https`: attiva o disattiva il reindirizzamento da HTTP a HTTPS (true/false)
- `lets_encrypt`: attiva o disattiva il certificato Let's Encrypt (true/false). È sempre disattivato dopo una clonazione, uno spostamento o un ripristino, perché il DNS può puntare ancora all'altro nodo.


Esempio:

```
api-cli run configure-module --agent module/v18postgresql1 --data - <<EOF
{
  "host": "postgresql.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

Il comando precedente:
- avvia e configura l'istanza postgresql
- configura un host virtuale in Traefik per accedere all'istanza


## Credenziali predefinite

Per accedere a pgAdmin, usare le credenziali predefinite:
```
Username: admin@nethserver.org
Password: Nethesis,1234
```
L'URL di accesso si trova nella proprietà host.

Si consiglia vivamente di cambiare la password predefinita al primo accesso.

## Connettersi al database

1 - in locale, al database di manutenzione

    runagent -m v18postgresql1 podman exec -ti postgresql-app psql -U postgres


2 - dall'interno del cluster, tramite la rete

Per connettersi da remoto al container tramite la rete, è necessario prima installare psql sul computer locale. Questo strumento serve per stabilire una connessione al database PostgreSQL in esecuzione nel container.

Per connettersi si può usare il comando seguente:


`psql -h IP_of_Node -U postgres -d postgres -p ${TCP_PORT_PGSQL}`

Ecco il significato di ogni parte del comando:

`IP_of_Node`: è l'indirizzo IP WireGuard interno del nodo che esegue il container, ad esempio 10.5.4.1. Questo IP è accessibile solo all'interno del cluster NS8 e non è raggiungibile dall'esterno. La porta associata non è aperta nel firewall, quindi la comunicazione è limitata alla rete interna.

`${TCP_PORT_PGSQL}`: questa variabile d'ambiente rappresenta la porta TCP di PostgreSQL. È configurata nel modulo ed è visibile nella pagina Impostazioni, nel menu Avanzato.

Password di postgres: la password dell'utente postgres è salvata in un file segreto, /home/v18postgresql1/.config/state/secrets/passwords.env.

Perché la connessione riesca, verificare che psql sia installato e configurato correttamente sul computer locale.

## Leggere la configurazione
È possibile recuperare la configurazione con

```
api-cli run get-configuration --agent module/v18postgresql1
```

## Disinstallazione

Per disinstallare l'istanza:

    remove-module --no-preserve v18postgresql1


## Debug

Alcuni comandi sono utili per il debug

- Il modulo viene eseguito da un agente che inizializza molte variabili d'ambiente (in /home/v18postgresql1/.config/state). Può essere utile verificarle
nel terminale di root

    `runagent -m v18postgresql1 env`

- si può entrare nell'ambiente di runagent per provare gli script, con tutte le variabili d'ambiente inizializzate
  
    `runagent -m v18postgresql1`

 il percorso diventa:

```
    echo $PATH
    /home/v18postgresql1/.config/bin:/usr/local/agent/pyenv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/
```

- per eseguire il debug di un container o vederne l'ambiente
 `runagent -m v18postgresql1`
 ```
podman ps
```

si possono vedere le variabili d'ambiente presenti nel container
```
podman exec  postgresql-app env
```

si può aprire una shell nel container

```
podman exec -ti   postgresql-app sh
/ # 
```
## Test

Lo strumento che esegue i test si trova in `ns8-github-actions`, condiviso da tutti i moduli. Installarlo una sola volta:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Poi, da questa directory:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/v18postgresql:latest

Aggiungere `RUN_UI_TESTS=true` per eseguire anche i casi con il tag `ui`, che catturano le
pagine del modulo in cluster-admin, in `tests/outputs/browser/screenshot/`.

I test sono realizzati con [Robot Framework](https://robotframework.org/)

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese, basco e
arabo, in `ui/public/i18n/<lang>/translation.json`. Questo README è tradotto in francese,
spagnolo, italiano e tedesco, in `README.<lang>.md`.
