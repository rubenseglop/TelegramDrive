# TelegramDrive

Convierte un canal privado de Telegram en almacenamiento accesible mediante WebDAV. Está pensado para acceder a archivos grandes y reproducir vídeos en streaming con clientes como Jellyfin, Kodi o rclone.

> **Origen del proyecto:** este repositorio parte del código de [TGFS, creado por TheodoreKrypton](https://github.com/TheodoreKrypton/tgfs), un proyecto que convierte Telegram en un servidor WebDAV. Este repositorio es una adaptación mantenida por separado: incorpora cambios propios, ajustes para despliegue con Docker y correcciones, entre ellas la descarga por rangos de Pyrogram. Todo el mérito del proyecto original corresponde a su autor; consulta el repositorio original para conocer su evolución y licencia.

> **Importante:** TelegramDrive no convierte Telegram en un disco local real. Los archivos siguen almacenados en Telegram y se descargan bajo demanda. Para Jellyfin funciona como origen remoto; no es recomendable usarlo como destino de descarga de qBittorrent.

## Qué necesitas

- Un equipo Linux (servidor, mini PC, NAS o máquina virtual).
- Docker Engine y el complemento Docker Compose.
- Una cuenta de Telegram.
- Un bot de Telegram creado con [@BotFather](https://t.me/BotFather).
- Las credenciales de la API de Telegram: `api_id` y `api_hash`, que se obtienen en [my.telegram.org](https://my.telegram.org).
- Un canal privado de Telegram donde guardarás los archivos.

No publiques ni compartas tu `api_hash`, el token del bot, las contraseñas ni el secreto JWT.

## 1. Crear el bot y el canal de Telegram

1. Abre [@BotFather](https://t.me/BotFather) en Telegram.
2. Envía `/newbot` y sigue las instrucciones.
3. Guarda el token que te entrega BotFather. Lo necesitarás en el archivo de configuración.
4. Crea un canal privado para almacenar tus archivos.
5. Añade el bot como administrador del canal y dale permisos para publicar y gestionar mensajes.
6. Obtén el identificador numérico del canal. En la configuración se introduce el número del canal, **sin el prefijo `-100`**.

Para obtener `api_id` y `api_hash`, entra en [my.telegram.org](https://my.telegram.org), inicia sesión, abre **API development tools** y crea una aplicación si todavía no tienes una.

## 2. Descargar el proyecto

En el servidor, abre una terminal y ejecuta:

```bash
git clone https://github.com/rubenseglop/TelegramDrive.git
cd TelegramDrive
```

El repositorio incluye el `Dockerfile` y el archivo `compose.yaml`. Docker Compose construirá la imagen localmente a partir del código del repositorio; no necesitas descargar una imagen de terceros.

## 3. Crear las carpetas de datos

El `compose.yaml` incluido está preparado para este directorio del servidor:

```text
/mnt/zfs/config/TelegramDrive/data
```

Créalo:

```bash
sudo mkdir -p /mnt/zfs/config/TelegramDrive/data
```

Si quieres instalarlo en otra ruta, edita el apartado `volumes` de `compose.yaml` y cambia la ruta de la izquierda. La ruta de la derecha debe mantenerse como `/home/tgfs/.tgfs`.

## 4. Crear el archivo de configuración

Crea este archivo en el servidor:

```text
/mnt/zfs/config/TelegramDrive/data/config.yaml
```

Copia el ejemplo y sustituye **todos** los valores de ejemplo por tus propios datos:

```yaml
telegram:
  api_id: "TU_API_ID"
  api_hash: "TU_API_HASH"
  lib: pyrogram
  bot:
    session_file: bot.session
    tokens:
      - "TOKEN_COMPLETO_DE_BOTFATHER"
  private_file_channel:
    - "ID_NUMERICO_DEL_CANAL"

tgfs:
  users:
    miusuario:
      password: "PON_AQUI_UNA_CONTRASENA_LARGA"
      readonly: false

  download:
    chunk_size_kb: 512

  jwt:
    secret: "SUSTITUYE_POR_UN_SECRETO_ALEATORIO_LARGO"
    algorithm: HS256
    life: 3600

  metadata:
    "ID_NUMERICO_DEL_CANAL":
      name: TelegramDrive
      type: pinned_message

  server:
    host: 0.0.0.0
    port: 1900
```

**Detalles importantes:**

- `api_id`: el identificador numérico de my.telegram.org.
- `api_hash`: el hash de my.telegram.org.
- `tokens`: el token del bot. Si usas varios bots, añade más elementos a esta lista.
- `private_file_channel`: el ID numérico del canal, sin `-100`.
- La clave de `metadata` debe coincidir con el ID del canal indicado en `private_file_channel`.
- `name`: nombre que tendrá el almacenamiento en TelegramDrive.
- `type: pinned_message`: guarda los metadatos en un mensaje fijado del canal.
- `readonly: false`: permite escribir y borrar mediante WebDAV. Para acceso exclusivamente de lectura, cambia a `true`.
- Cambia la contraseña y el secreto JWT. No reutilices los valores de este ejemplo.

Protege el archivo porque contiene credenciales:

```bash
sudo chmod 600 /mnt/zfs/config/TelegramDrive/data/config.yaml
```

## 5. Construir e iniciar TelegramDrive

Desde la carpeta del repositorio (donde está `compose.yaml`):

```bash
docker compose up -d --build
```

La primera construcción puede tardar unos minutos porque descarga la imagen base e instala las dependencias.

Comprueba que el contenedor está en marcha:

```bash
docker compose ps
docker compose logs -f telegramdrive
```

La primera vez, revisa los registros para confirmar que el bot inicia sesión y que el servidor arranca sin errores. Para salir de los registros, pulsa `Ctrl+C`; el contenedor seguirá funcionando.

## 6. Conectarse por WebDAV

Con la configuración de ejemplo, el servidor escucha en el puerto `1900`.

Desde otro equipo de la misma red, utiliza:

- **Servidor:** IP del equipo donde está Docker.
- **Puerto:** `1900`.
- **Usuario:** el valor definido bajo `tgfs.users` (en el ejemplo, `miusuario`).
- **Contraseña:** la que has configurado.
- **Ruta WebDAV:** `/webdav/TelegramDrive`.

Ejemplo de dirección (sustituye la IP):

```text
http://IP_DEL_SERVIDOR:1900/webdav/TelegramDrive
```

No expongas el puerto directamente a Internet. Para acceder desde fuera de casa, utiliza una VPN como Tailscale o configura un acceso HTTPS seguro mediante un proxy inverso.

## 7. Usarlo con Jellyfin

1. Comprueba primero que la dirección WebDAV funciona desde la red local.
2. Monta el recurso WebDAV en el sistema donde Jellyfin pueda leerlo.
3. Añade la carpeta montada a una biblioteca de Jellyfin.
4. Configura la biblioteca para que Jellyfin pueda leer los archivos y carpetas.

Si utilizas rclone, puedes configurar un remoto WebDAV con la URL, el usuario y la contraseña anteriores y montarlo como una carpeta local. Después, añade esa carpeta a Jellyfin.

**Consejo:** úsalo principalmente para lectura y streaming. Evita usar un montaje WebDAV remoto de Telegram como carpeta de trabajo de qBittorrent o como destino de escrituras intensivas.

## 8. Actualizar TelegramDrive

Desde la carpeta del repositorio:

```bash
git pull
docker compose up -d --build
```

Esto descarga los últimos cambios de GitHub y reconstruye la imagen local. Los datos persistentes y la configuración permanecen en la carpeta montada en `/mnt/zfs/config/TelegramDrive/data`.

Antes de actualizar, es buena práctica guardar una copia de esa carpeta, especialmente de `config.yaml` y de los archivos de sesión.

## 9. Comandos útiles

Ejecuta estos comandos desde la carpeta del repositorio:

| Acción | Comando |
|---|---|
| Ver estado | `docker compose ps` |
| Ver registros | `docker compose logs -f telegramdrive` |
| Reiniciar | `docker compose restart telegramdrive` |
| Parar | `docker compose down` |
| Iniciar | `docker compose up -d` |
| Actualizar y reconstruir | `git pull && docker compose up -d --build` |

## 10. Problemas frecuentes

- **El contenedor se reinicia:** consulta `docker compose logs --tail=100 telegramdrive`. Comprueba que `config.yaml` existe y que no quedan valores de ejemplo.
- **Error de autenticación de Telegram:** revisa `api_id`, `api_hash` y el token del bot.
- **No aparecen archivos o no puede acceder al canal:** comprueba que el ID del canal es correcto y que el bot es administrador.
- **WebDAV no conecta:** verifica que el contenedor está activo, que el puerto 1900 está publicado y que el firewall permite el acceso desde tu red.
- **No puedes escribir:** revisa que el usuario tenga `readonly: false` y que el bot tenga permisos suficientes en el canal.
- **La reproducción se corta:** revisa los registros de TelegramDrive y del cliente. La reproducción depende de la conexión a Telegram y de que el cliente gestione correctamente las lecturas por rangos.

## Seguridad y copias de seguridad

- No subas nunca `config.yaml`, tokens, contraseñas, sesiones ni secretos al repositorio.
- No publiques el puerto 1900 directamente en Internet.
- Guarda una copia de seguridad de `/mnt/zfs/config/TelegramDrive/data`. Contiene la configuración y las sesiones necesarias para recuperar el servicio.
- Recuerda que borrar un archivo desde un cliente WebDAV con permisos de escritura puede borrar el mensaje correspondiente del canal de Telegram.

## Desarrollo

Para ejecutar el proyecto sin Docker, instala Python 3.13 o superior y Poetry. Después:

```bash
poetry install
poetry run python main.py
```

Para más información técnica sobre el proyecto original TGFS, consulta la [documentación upstream](https://github.com/TheodoreKrypton/tgfs).
