# ns8-postgresql18

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

PostgreSQL v18 es un potente sistema de base de datos objeto-relacional de código abierto. Sus más de 35 años de desarrollo activo le han dado una sólida reputación de fiabilidad, robustez de funciones y rendimiento.

pgAdmin es la plataforma de administración y desarrollo de código abierto más popular y con más funciones para PostgreSQL, la base de datos de código abierto más avanzada del mundo.

# Documentación de pgadmin
- https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

## Migrar desde un módulo PostgreSQL anterior

La copia de seguridad y la restauración se basan en `pg_dumpall`, por lo que el volcado es un
simple archivo SQL y no está ligado a una versión principal. Para pasar de `ns8-postgresql` (v14)
o de `ns8-postgresql16` a este módulo, haga una copia de seguridad de la instancia antigua,
instale este módulo y restaure la copia en él.

Nota para los mantenedores: a partir de PostgreSQL 18, la imagen original trasladó
`PGDATA` a `/var/lib/postgresql/18/docker` y su volumen a
`/var/lib/postgresql`. El volumen `pgdata` se monta en consecuencia y no debe
montarse en `/var/lib/postgresql/data`, a diferencia de los módulos v14 y v16.

## Instalación

https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html

Cree una instancia del módulo con:

    add-module ghcr.io/stephdl/v18postgresql:latest 1

El comando devuelve el nombre de la instancia.
Ejemplo de salida:

    {"module_id": "v18postgresql1", "image_name": "v18postgresql", "image_url": "ghcr.io/stephdl/v18postgresql:latest"}

## Configuración

Supongamos que la instancia de postgresql se llama `v18postgresql1`.

Ejecute `configure-module` con los siguientes parámetros:
- `host`: un nombre de dominio completo para la aplicación pgadmin
- `http2https`: activa o desactiva la redirección de HTTP a HTTPS (true/false)
- `lets_encrypt`: activa o desactiva el certificado de Let's Encrypt (true/false). Siempre queda desactivado después de una clonación, un traslado o una restauración, porque el DNS puede seguir apuntando al otro nodo.


Ejemplo:

```
api-cli run configure-module --agent module/v18postgresql1 --data - <<EOF
{
  "host": "postgresql.domain.com",
  "http2https": true,
  "lets_encrypt": false
}
EOF
```

El comando anterior:
- inicia y configura la instancia de postgresql
- configura un host virtual en Traefik para acceder a la instancia


## Credenciales predeterminadas

Para iniciar sesión en pgAdmin, use las credenciales predeterminadas:
```
Username: admin@nethserver.org
Password: Nethesis,1234
```
La URL de inicio de sesión se encuentra en la propiedad host.

Se recomienda encarecidamente cambiar la contraseña predeterminada en el primer inicio de sesión.

## Conectarse a la base de datos

1 - en local, a la base de datos de mantenimiento

    runagent -m v18postgresql1 podman exec -ti postgresql-app psql -U postgres


2 - desde dentro del clúster, a través de la red

Para conectarse de forma remota al contenedor a través de la red, primero debe tener psql instalado en su equipo local. Esta herramienta es necesaria para establecer una conexión con la base de datos PostgreSQL que se ejecuta en el contenedor.

Puede usar el siguiente comando para conectarse:


`psql -h IP_of_Node -U postgres -d postgres -p ${TCP_PORT_PGSQL}`

Esto es lo que significa cada parte del comando:

`IP_of_Node`: es la dirección IP interna de WireGuard del nodo que ejecuta el contenedor, por ejemplo 10.5.4.1. Esta IP solo es accesible dentro del clúster NS8 y no se puede alcanzar desde fuera. El puerto asociado no está abierto en el cortafuegos, por lo que la comunicación se limita a la red interna.

`${TCP_PORT_PGSQL}`: esta variable de entorno representa el puerto TCP de PostgreSQL. Se configura en el módulo y se puede ver en la página Configuraciones, en el menú Avanzado.

Contraseña de postgres: la contraseña del usuario postgres se guarda en un archivo secreto, /home/v18postgresql1/.config/state/secrets/passwords.env.

Para que la conexión funcione, compruebe que psql está instalado y bien configurado en su equipo local.

## Obtener la configuración
Puede obtener la configuración con

```
api-cli run get-configuration --agent module/v18postgresql1
```

## Desinstalación

Para desinstalar la instancia:

    remove-module --no-preserve v18postgresql1


## Depuración

Algunos comandos son útiles para depurar

- El módulo se ejecuta bajo un agente que inicializa muchas variables de entorno (en /home/v18postgresql1/.config/state). Puede ser útil comprobarlas
en la terminal de root

    `runagent -m v18postgresql1 env`

- puede entrar en el entorno de runagent para probar scripts, con todas las variables de entorno inicializadas
  
    `runagent -m v18postgresql1`

 la ruta pasa a ser:

```
    echo $PATH
    /home/v18postgresql1/.config/bin:/usr/local/agent/pyenv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/
```

- si quiere depurar un contenedor o ver su entorno
 `runagent -m v18postgresql1`
 ```
podman ps
```

puede ver qué variables de entorno hay dentro del contenedor
```
podman exec  postgresql-app env
```

puede abrir un shell dentro del contenedor

```
podman exec -ti   postgresql-app sh
/ # 
```
## Pruebas

El ejecutor de pruebas está en `ns8-github-actions`, compartido por todos los módulos. Instálelo una sola vez:

    curl -o /tmp/run-ns8-tests https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh
    install -m 0755 -Z /tmp/run-ns8-tests ~/.local/bin

Después, desde este directorio:

    run-ns8-tests <NODE_ADDR> ghcr.io/stephdl/v18postgresql:latest

Añada `RUN_UI_TESTS=true` para ejecutar también los casos con la etiqueta `ui`, que capturan las
páginas del módulo en cluster-admin, en `tests/outputs/browser/screenshot/`.

Las pruebas están hechas con [Robot Framework](https://robotframework.org/)

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués, euskera y
árabe, en `ui/public/i18n/<lang>/translation.json`. Este README está traducido al francés,
español, italiano y alemán, en `README.<lang>.md`.
