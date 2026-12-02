# RomM con Docker Compose

Guía para desplegar RomM (gestor de ROMs con emulador web) con el `docker-compose.yml` de este proyecto. El stack tiene dos servicios:

- `romm` (`romm-app`): RomM, publicado en el puerto `ROMM_PORT` (8095 por defecto) y servido internamente por nginx en el 8080.
- `db` (`romm-mariadb`): MariaDB 11, sin puerto publicado, con los datos en el volumen `mysql_data`.

Toda la configuración sensible vive en un fichero `.env` que **no se debe subir al repositorio** (ya está en `.gitignore`).

---

## Requisitos

- Docker Desktop (Windows/macOS) o Docker Engine con **Compose v2**.
- **Git** (incluye Git Bash en Windows).
- **openssl** para generar contraseñas y la clave de sesión.
- El puerto **8095 libre** en el equipo (o el que pongas en `ROMM_PORT`).

Comprobación rápida:

```bash
docker compose version
git --version
openssl version
```

En **Windows**, ejecuta los comandos de esta guía en **Git Bash** (no en PowerShell ni CMD), porque se usan `sed`, `grep`, `curl` y rutas tipo Unix.

Si quieres comprobar que el 8095 está libre antes de empezar:

```bash
netstat -ano | grep ":8095"
```

Si no devuelve nada, el puerto está libre.

---

## Variables del `.env`

Copia de referencia (`.env.example`):

| Variable | Para qué sirve | Cómo generarla |
|----------|----------------|----------------|
| `ROMM_PORT` | Puerto del host donde se publica la web de RomM. Se mapea al 8080 interno del contenedor. | No se genera: elige un puerto libre (por defecto `8095`). |
| `DB_PASSWORD` | Contraseña del usuario `romm` de MariaDB. La usan tanto MariaDB como RomM. | `openssl rand -hex 16` |
| `DB_ROOT_PASSWORD` | Contraseña del usuario `root` de MariaDB. Debe ser **distinta** de `DB_PASSWORD`. | `openssl rand -hex 16` |
| `ROMM_AUTH_SECRET_KEY` | Clave con la que RomM firma las sesiones de usuario. | `openssl rand -hex 32` |

Se usa `-hex` a propósito: genera solo caracteres `0-9a-f`, sin símbolos que Compose o `.env` puedan interpretar mal.

> **IMPORTANTE sobre `DB_PASSWORD` y `DB_ROOT_PASSWORD`:** solo se aplican la **primera vez** que se crea el volumen `mysql_data` (base de datos vacía). Si después las cambias en `.env`, MariaDB seguirá usando las antiguas y RomM fallará con `Access denied for user 'romm'`. Para cambiarlas más adelante hay que hacerlo dentro de MariaDB (`ALTER USER ...`) o recrear el volumen (perdiendo la base de datos). No regeneres estas contraseñas en un despliegue que ya tenga datos.

---

## Puesta en marcha

Crea el `.env` a partir de la plantilla y genera los secretos **directamente en el fichero**, sin que se muestren por pantalla:

```bash
cp .env.example .env

sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=$(openssl rand -hex 16)|" .env
sed -i "s|^DB_ROOT_PASSWORD=.*|DB_ROOT_PASSWORD=$(openssl rand -hex 16)|" .env
sed -i "s|^ROMM_AUTH_SECRET_KEY=.*|ROMM_AUTH_SECRET_KEY=$(openssl rand -hex 32)|" .env
```

El resultado de `openssl` se escribe en `.env` (no se imprime en la terminal). Si quieres comprobar que se rellenaron sin revelar los valores:

```bash
sed 's/=.*/=***/' .env
```

Valida la configuración y levanta el stack en segundo plano:

```bash
docker compose config -q
docker compose up -d
```

`docker compose config -q` no muestra nada si todo es correcto (lee el `.env` automáticamente). Si quieres cambiar el puerto, edita `ROMM_PORT` en `.env` antes de levantar.

**Haz esta generación solo la primera vez.** Si `.env` ya existe con secretos válidos, no vuelvas a lanzar los `sed`, porque cambiarías las contraseñas y romperías la conexión con la base de datos ya creada.

---

## Comprobaciones

Estado de los contenedores (deben aparecer `Up`; MariaDB con `(healthy)`):

```bash
docker compose ps
```

Comprobar que RomM responde (heartbeat):

```bash
curl -fsS http://localhost:8095/api/heartbeat
```

Si responde sin error de conexión (HTTP 200 y estado OK), la aplicación está viva.

Revisar en los logs que las migraciones de la base de datos se ejecutaron bien:

```bash
docker compose logs romm | grep -i "migration"
```

Busca mensajes de migraciones correctas; si aparece `Failed to run database migrations` o `Access denied`, revisa las contraseñas del `.env` y el estado de MariaDB.

Listar los juegos dentro del contenedor:

```bash
MSYS_NO_PATHCONV=1 docker exec romm-app ls -l /romm/library/roms/nes
```

> **Nota para Git Bash:** cuando uses `docker exec` con rutas que empiezan por `/`, pon `MSYS_NO_PATHCONV=1` delante (como arriba) para que Git Bash no convierta `/romm/...` en una ruta de Windows.

---

## Primer uso

1. Abre [http://localhost:8095](http://localhost:8095).
2. Crea el **usuario administrador** (el primer usuario registrado queda como administrador).
3. Lanza un **escaneo de la biblioteca** desde la interfaz para que RomM detecte los juegos de `library/roms/nes`.
4. Entra en un juego y pulsa jugar. La emulación se ejecuta en el navegador (EmulatorJS), no en el servidor.

---

## Dónde quedan los datos

| Qué | Ubicación |
|-----|-----------|
| Juegos | `./library/roms/<plataforma>/` en el host (montado en `/romm/library`). En este proyecto: `./library/roms/nes/`. |
| Partidas y estados guardados | `./assets/users/<id>/…` en el host (montado en `/romm/assets`). Los estados quedan bajo `./assets/users/<id>/states/...`. |
| Base de datos (usuarios, metadatos) | Volumen Docker `mysql_data` (montado en `/var/lib/mysql`). |
| Recursos y caché de RomM | Volumen Docker `romm_resources` (montado en `/romm/resources`). |
| Datos de Redis/Valkey | Volumen Docker `romm_redis_data` (montado en `/redis-data`). |

`library/` y `assets/` son carpetas del host (bind mounts): sobreviven a los contenedores. `mysql_data`, `romm_resources` y `romm_redis_data` son volúmenes gestionados por Docker. Puedes verlos con:

```bash
docker volume ls
```

La carpeta `assets/` está en `.gitignore` porque contiene partidas y datos de usuario.

---

## Registros (logs)

Ver los logs de un servicio:

```bash
docker compose logs romm
docker compose logs db
```

Ver los logs de todos los servicios:

```bash
docker compose logs
```

Seguir los logs en directo (salir con `Ctrl+C`):

```bash
docker compose logs -f romm
```

Ver solo las últimas líneas:

```bash
docker compose logs --tail 50 romm
docker compose logs --tail 50 db
```

---

## Parar y limpiar

| Comando | Qué hace | ¿Qué pasa con los datos? |
|---------|----------|--------------------------|
| `docker compose stop` | Detiene los contenedores sin eliminarlos. | Se conserva todo (contenedores, red, volúmenes y carpetas). Se reanuda con `docker compose up -d`. |
| `docker compose down` | Detiene y elimina los contenedores y la red. | Se conservan los volúmenes (`mysql_data`, `romm_resources`, `romm_redis_data`) y las carpetas `library/` y `assets/`. **No se pierde información.** |
| `docker compose down -v` | Como `down`, pero además elimina los volúmenes con nombre. | **BORRA la base de datos** (`mysql_data`) y los volúmenes `romm_resources` y `romm_redis_data`. **Es irreversible.** |

```bash
docker compose stop
```

```bash
docker compose down
```

```bash
docker compose down -v
```

> **AVISO:** `docker compose down -v` es **irreversible**. Elimina la base de datos (usuarios, biblioteca indexada, metadatos) y las cachés de RomM. Los juegos de `./library/` y las partidas de `./assets/` están en carpetas del host y no se borran con ese comando, pero perderás toda la información de la base de datos. Úsalo solo si quieres empezar de cero.
