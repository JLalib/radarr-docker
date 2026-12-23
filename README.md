🎬 Radarr Docker

![GitHub release](https://img.shields.io/github/v/release/genbyte/radarr-docker?style=flat-square)
![Docker Image Version](https://img.shields.io/docker/v/genbyte/radarr-docker?style=flat-square)
![License](https://img.shields.io/github/license/genbyte/radarr-docker?style=flat-square)

## 📋 Descripción general

Radarr es un gestor de colección de películas diseñado para usuarios de Usenet y BitTorrent. Monitoriza múltiples fuentes RSS en busca de nuevas películas y se integra con clientes de descarga e indexadores para obtener, ordenar y renombrar los archivos automáticamente. Además, puede actualizar la calidad de los archivos existentes cuando hay una versión superior disponible.

Este repositorio contiene la configuración y documentación para desplegar Radarr mediante contenedores Docker, facilitando la automatización de tu biblioteca cinematográfica en entornos de self-hosting.

## ✨ Características principales

- Gestión completa de películas: añade nuevas películas con trailers, calificaciones, pósters, metadatos y ediciones especiales (Director's Cut, versiones extendidas, etc.).
- Monitorización RSS y búsqueda automática: vigila múltiples feeds RSS y realiza búsquedas automáticas y manuales en indexadores configurados.
- Actualización automática de calidad: detecta versiones de mayor calidad (ej. de DVD a Blu-Ray o 1080p a 4K) y las descarga para reemplazar la anterior.
- Integración con clientes de descarga: compatible con SABnzbd, NZBGet, qBittorrent, Deluge, rTorrent, Transmission, uTorrent y otros clientes Usenet/BitTorrent.
- Integración con servidores multimedia: notificaciones y actualización de bibliotecas en Kodi y Plex tras la importación de nuevos archivos.
- Manejo inteligente de errores: si una descarga falla, Radarr intenta automáticamente con otro lanzamiento disponible.
- Perfiles de calidad personalizables: define reglas avanzadas según resolución, códec, fuente, idioma, etc.
- Importación y organización automática: renombra, mueve y organiza los archivos descargados según tu estructura de carpetas.
- Multiplataforma: funciona en Windows, Linux, macOS, Raspberry Pi y mediante contenedores Docker.
- Interfaz web moderna: UI reactiva construida con React, TypeScript y Redux, accesible desde navegador.

## 📋 Requisitos del sistema

- Sistema operativo: Windows, Linux, macOS o Raspberry Pi.
- Entorno de ejecución .NET (incluido en la imagen Docker oficial).
- Cliente de descarga compatible (SABnzbd, NZBGet, qBittorrent, Deluge, rTorrent, Transmission, uTorrent, etc.).
- Indexadores configurados (públicos o privados) para búsqueda de lanzamientos.
- Espacio en disco suficiente para la biblioteca de películas.

## 🐳 Instalación

### Opción 1: Docker Compose (recomendada)

Crea un archivo `docker-compose.yml`:

```yaml
version: "3.8"
services:
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - /ruta/a/config:/config
      - /ruta/a/peliculas:/movies
      - /ruta/a/descargas:/downloads
    ports:
      - 7878:7878
    restart: unless-stopped
```

Inicia el servicio:

```bash
docker compose up -d
```

### Opción 2: Docker CLI

```bash
docker run -d \
  --name=radarr \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Etc/UTC \
  -p 7878:7878 \
  -v /ruta/a/config:/config \
  -v /ruta/a/peliculas:/movies \
  -v /ruta/a/descargas:/downloads \
  --restart unless-stopped \
  lscr.io/linuxserver/radarr:latest
```

> ⚠️ Reemplaza `/ruta/a/config`, `/ruta/a/peliculas` y `/ruta/a/descargas` por las rutas reales en tu host.

## ⚙️ Configuración

1. Accede a la interfaz web en `http://IP_DEL_HOST:7878`.
2. Configura los perfiles de calidad en **Settings → Profiles → Quality Profiles**.
3. Añade indexadores (Jackett, Prowlarr, NZBHydra2, etc.) en **Settings → Indexers**.
4. Configura clientes de descarga en **Settings → Download Clients**.
5. Genera una API Key en **Settings → General → Security** para automatización externa.
6. (Opcional) Integra con Plex o Kodi para actualizar las bibliotecas multimedia tras la importación.

## 🚀 Primeros pasos

1. Despliega Radarr usando Docker Compose o el comando `docker run`.
2. Abre tu navegador y accede a `http://IP_DEL_HOST:7878`.
3. Completa el asistente de configuración inicial y define tu carpeta raíz de películas (`/movies`).
4. Añade indexadores y vincula al menos un cliente de descarga.
5. Añade tus primeras películas y configura el monitoreo y los perfiles de calidad deseados.
6. Verifica que las descargas se importen correctamente a tu biblioteca.

## 💡 Casos de uso

- Automatizar la adquisición de películas nuevas tras su estreno en cines o lanzamiento en formato físico.
- Mantener la biblioteca siempre en la máxima calidad disponible sin intervención manual.
- Centralizar la gestión de descargas Usenet y BitTorrent en una sola interfaz.
- Integrar la biblioteca con Plex o Kodi para reproducción en múltiples dispositivos.
- Gestionar múltiples perfiles de calidad para diferentes tipos de películas (ej. 4K para estrenos, 1080p para catálogo).

## 🔒 Acceso remoto seguro (opcional)

Para acceder a Radarr desde fuera de tu red local de forma segura, se recomienda:

- Utilizar un proxy inverso (Nginx Proxy Manager, Traefik, Caddy) con SSL/TLS (Let's Encrypt).
- Publicar el servicio únicamente a través de una VPN privada (WireGuard, Tailscale, ZeroTier).
- Nunca exponer el puerto 7878 directamente a Internet sin autenticación y cifrado adecuados.

## 🛠️ Gestión y mantenimiento

### Actualizaciones

En Docker, actualiza tirando de la imagen más reciente y recreando el contenedor:

```bash
docker pull lscr.io/linuxserver/radarr:latest
docker stop radarr
docker rm radarr
# Vuelve a ejecutar el comando docker run o docker compose up -d con los mismos parámetros
```

### Copia de seguridad

La base de datos (SQLite por defecto) y la configuración residen en el volumen `/config`. Realiza copias periódicas de ese directorio:

```bash
tar -czf radarr-backup-$(date +%F).tar.gz /ruta/a/config
```

### Logs y solución de problemas

Los logs están en `/config/logs` dentro del contenedor. Útiles para diagnosticar fallos de descarga, importación o comunicación con indexadores/clientes:

```bash
docker logs -f radarr
```

### Stack técnico

- C# / .NET (backend)
- React 18 / TypeScript (frontend)
- Redux (gestión de estado)
- Webpack (empaquetado frontend)
- SQLite / PostgreSQL (base de datos, configurable)
- Docker (despliegue oficial)
- GNU GPL v3 (licencia)

## 📝 Licencia

Este proyecto está bajo la licencia **GNU GPL v3**. Consulta el archivo `LICENSE` para más detalles.

---

📖 Más detalles en el post: [Radarr: Gestor de colección de películas para Usenet y BitTorrent](https://genbyte.blogspot.com/2026/12/radarr-gestor-de-coleccion-de-peliculas.html)