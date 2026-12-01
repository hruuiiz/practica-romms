# AGENTS.md

## Proyecto
- Práctica de clase: desplegar RomM (gestor de ROMs con emulador web) con Docker Compose. Fuentes de verdad: `LEEME.txt`, `opencode.json`, `sin-revisar/LEEME.txt`.
- No hay CI, tests ni scripts de build: la verificación se hace con Docker Compose, `curl` y los logs.
- Todavía faltan `docker-compose.yml` y `.env` en la raíz (`LEEME.txt`). El `.env` está en `.gitignore` y no se lee nunca.
- Juegos: `library/roms/nes/` (dos homebrew de NES con licencia GPL, ver `LICENCIAS-ROMS.txt`). `assets/` (partidas guardadas) está en `.gitignore`.
- Puerto publicado: 8095. Contenedores: `romm-app` (RomM) y `romm-mariadb` (MariaDB).
- `sin-revisar/` es un despliegue defectuoso que se audita en el ejercicio 6. No es una plantilla: no copies su compose a la raíz.

## Permisos (`opencode.json`)
- Leer `.env` / `.env.*` está prohibido, salvo `.env.example`.
- Solo se pueden editar `docker-compose.yml`, `.env.example`, `AGENTS.md`, `README.md` y `docs/`.
- `docker compose ps` y `docker compose logs` están permitidos; el resto de órdenes piden confirmación. Están prohibidos `docker compose down -v`, `docker volume rm`, cualquier `prune`, `rm`, `sudo` y los comandos sobre `.env`.

## Normas obligatorias
- Responde siempre en español.
- No ejecutes nunca `docker compose down -v` ni borres volúmenes (`docker volume rm`, `prune`). Si hace falta, lo hace el alumno.
- No leas ni muestres el contenido de `.env`. Usa `.env.example` como referencia.
- No modifiques nada dentro de `library/` ni de `sin-revisar/`.
- Tras cualquier cambio en `docker-compose.yml`, valida con `docker compose config -q`.
- Verifica cada cambio con un comando y muestra su salida; no des nada por hecho.