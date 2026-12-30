# ns8-postgresql18

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

PostgreSQL v18 est un puissant système de base de données relationnel-objet open source. Plus de 35 ans de développement actif lui ont valu une solide réputation de fiabilité, de robustesse fonctionnelle et de performance.

pgAdmin est la plateforme d'administration et de développement open source la plus populaire et la plus riche en fonctionnalités pour PostgreSQL, la base de données open source la plus avancée au monde.

# Documentation de pgadmin
- https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

## Migrer depuis un ancien module PostgreSQL

La sauvegarde et la restauration s'appuient sur `pg_dumpall`. L'export est donc un simple
fichier SQL, qui n'est pas lié à une version majeure. Pour passer de `ns8-postgresql` (v14) ou
de `ns8-postgresql16` à ce module, sauvegardez l'ancienne instance, installez celui-ci, puis
restaurez la sauvegarde dessus.

Note pour les mainteneurs : à partir de PostgreSQL 18, l'image d'origine a déplacé
`PGDATA` vers `/var/lib/postgresql/18/docker` et son volume vers
`/var/lib/postgresql`. Le volume `pgdata` est monté en conséquence et ne doit pas
être monté sur `/var/lib/postgresql/data`, contrairement aux modules v14 et v16.

## Installation

https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

Instanciez le module avec :

    add-module ghcr.io/stephdl/v18postgresql:latest 1

La commande renvoie le nom de l'instance.
Exemple de sortie :

    {"module_id": "v18postgresql1", "image_name": "v18postgresql", "image_url": "ghcr.io/stephdl/v18postgresql:latest"}

## Configuration

Supposons que l'instance postgresql s'appelle `v18postgresql1`.

Lancez `configure-module` avec les paramètres suivants :
- `host` : un nom de domaine complet pour l'application pgadmin
- `http2https` : active ou désactive la redirection de HTTP vers HTTPS (true/false)
- `lets_encrypt` : active ou désactive le certificat Let's Encrypt (true/false). Il est toujours désactivé après un clonage, un déplacement ou une restauration, car le DNS peut encore pointer vers l'autre nœud.


Exemple :

```
api-cli run configure-module --agent module/v18postgresql1 --data - <<EOF
{
  "host": "postgresql.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

La commande ci-dessus :
- démarre et configure l'instance postgresql
- configure un hôte virtuel dans Traefik pour accéder à l'instance


## Identifiants par défaut

Pour vous connecter à pgAdmin, utilisez les identifiants par défaut :
```
Username: admin@nethserver.org
Password: Nethesis,1234
```
L'URL de connexion se trouve dans la propriété host.

Il est fortement recommandé de changer le mot de passe par défaut dès la première connexion.

## Se connecter à la base de données

1 - en local, à la base de données de maintenance

    runagent -m v18postgresql1 podman exec -ti postgresql-app psql -U postgres


2 - depuis l'intérieur du cluster, par le réseau

Pour vous connecter à distance au conteneur par le réseau, psql doit d'abord être installé sur votre machine locale. Cet outil est nécessaire pour établir une connexion à la base de données PostgreSQL qui tourne dans le conteneur.

Vous pouvez utiliser la commande suivante pour vous connecter :


`psql -h IP_of_Node -U postgres -d postgres -p ${TCP_PORT_PGSQL}`

Voici ce que signifie chaque partie de la commande :

`IP_of_Node` : l'adresse IP WireGuard interne du nœud qui exécute le conteneur, par exemple 10.5.4.1. Cette adresse n'est accessible que dans le cluster NS8, et pas depuis l'extérieur. Le port associé n'est pas ouvert dans le pare-feu, la communication est donc limitée au réseau interne.

`${TCP_PORT_PGSQL}` : cette variable d'environnement représente le port TCP de PostgreSQL. Elle est configurée dans le module et visible sur la page Paramètres, dans le menu Avancé.

Mot de passe postgres : le mot de passe de l'utilisateur postgres est stocké dans un fichier secret, /home/v18postgresql1/.config/state/secrets/passwords.env.

Pour que la connexion réussisse, vérifiez que psql est installé et correctement configuré sur votre machine locale.

## Lire la configuration
Vous pouvez récupérer la configuration avec

```
api-cli run get-configuration --agent module/v18postgresql1
```

## Désinstallation

Pour désinstaller l'instance :

    remove-module --no-preserve v18postgresql1


## Débogage

Quelques commandes sont utiles pour le débogage

- Le module s'exécute sous un agent qui initialise de nombreuses variables d'environnement (dans /home/v18postgresql1/.config/state). Il peut être utile de les vérifier
dans le terminal root

    `runagent -m v18postgresql1 env`

- vous pouvez passer dans l'environnement de runagent pour tester des scripts, avec toutes les variables d'environnement initialisées
  
    `runagent -m v18postgresql1`

 le chemin devient :

```
    echo $PATH
    /home/v18postgresql1/.config/bin:/usr/local/agent/pyenv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/
```

- si vous voulez déboguer un conteneur ou voir son environnement
 `runagent -m v18postgresql1`
 ```
podman ps
```

vous pouvez voir les variables d'environnement définies dans le conteneur
```
podman exec  postgresql-app env
```

vous pouvez ouvrir un shell dans le conteneur

```
podman exec -ti   postgresql-app sh
/ # 
```
## Tests

Le lanceur de tests se trouve dans `ns8-github-actions`, partagé par tous les modules. Installez-le une seule fois :

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Puis, depuis ce répertoire :

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/v18postgresql:latest

Ajoutez `RUN_UI_TESTS=true` pour exécuter aussi les tests marqués `ui`, qui capturent les
pages du module dans cluster-admin, dans `tests/outputs/browser/screenshot/`.

Les tests sont écrits avec [Robot Framework](https://robotframework.org/)

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais, basque et
arabe, dans `ui/public/i18n/<lang>/translation.json`. Ce README est traduit en français,
espagnol, italien et allemand, dans `README.<lang>.md`.
