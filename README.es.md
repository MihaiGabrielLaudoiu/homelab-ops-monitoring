# Homelab Ops & Monitoring

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Uptime Kuma](https://img.shields.io/badge/Uptime%20Kuma-monitoring-5CDD8B.svg)](https://github.com/louislam/uptime-kuma)
[![ntfy](https://img.shields.io/badge/ntfy-push%20alerts-3EA8A0.svg)](https://ntfy.sh)
[![Duplicati](https://img.shields.io/badge/Duplicati-backups-1D6FA5.svg)](https://www.duplicati.com)
[![Watchtower](https://img.shields.io/badge/Watchtower-updates-0DB7ED.svg)](https://containrrr.dev/watchtower/)

**Documentación de operaciones para un homelab Ubuntu autoalojado**: cómo están configurados la monitorización, los backups, las alertas push y las actualizaciones de imágenes, y por qué.

> Este repositorio es **solo documentación**. Describe configuración y decisiones. No contiene código fuente de terceros ni hostnames, direcciones, puertos, credenciales o rutas privadas reales. Las direcciones de los ejemplos son placeholders del rango `192.0.2.0/24` (TEST-NET).

---

## 🎯 ¿Qué es esto?

Un único servidor Ubuntu 24.04 ejecuta más de 50 contenedores Docker. Sin una capa de operaciones común, los fallos se detectan tarde y los backups no se revisan. Este proyecto documenta la capa que responde a tres preguntas:

1. **¿Está levantado?** Uptime Kuma monitoriza los servicios y ofrece una vista de estado.
2. **¿Algo se ha roto?** Los contenedores no saludables o parados se convierten en alertas push en ntfy, reenviadas a Telegram y Discord.
3. **¿Puedo recuperarme?** Duplicati ejecuta backups programados y versionados, un job por servicio.

Las actualizaciones las gestiona Watchtower en modo **solo monitorización**, así que nada cambia en el host sin una decisión deliberada.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    subgraph Host["Host Ubuntu (LAN, uplink filtrado)"]
        K["Uptime Kuma<br/>monitores HTTP / TCP"]
        H["Publicador de salud de contenedores<br/>cron, fichero de estado (dedupe)"]
        W["Watchtower<br/>solo monitor, semanal"]
        D["Duplicati<br/>jobs de backup programados"]
        N["ntfy<br/>autenticación activa"]
        B["Puente ntfy a Telegram<br/>servicio systemd"]
        R["Relay ntfy a Discord<br/>servicio systemd"]
    end

    K -. "notificaciones (cableado no documentado aquí)" .-> N
    H -->|"contenedores no saludables / parados"| N
    N --> B
    N --> R
    W -->|"nueva imagen disponible: solo informa"| OP["El operador decide"]
    D --> DEST[("Destino local de backup")]
```

### Cadena de alertas: monitor → alerta → acción

```mermaid
flowchart LR
    F["Fallo detectado<br/>salud del contenedor"] --> DEDUPE{"¿Ya avisado?<br/>fichero de estado"}
    DEDUPE -- sí --> QUIET["Silencio"]
    DEDUPE -- no --> PUB["Publicar en tópico ntfy<br/>por dominio: critical, info, security…"]
    PUB --> TG["Puente a Telegram<br/>se suscribe a los tópicos"]
    PUB --> DC["Relay a Discord"]
    TG --> ACT["El operador actúa:<br/>revisar logs, reiniciar, restaurar"]
    DC --> ACT
    ACT -. "la siguiente comprobación confirma la recuperación" .-> F
```

El paso de deduplicación importa. El publicador de salud registra lo que ya ha anunciado, así que un contenedor que sigue roto avisa una vez en lugar de en cada ejecución. La primera ejecución fija la línea base en silencio, lo que evita una avalancha de alertas al instalar.

---

## 🧩 Componentes

| Componente | Función | Notas de configuración |
|---|---|---|
| **Uptime Kuma** | Monitores HTTP/TCP, vista de estado | Resolvers DNS internos definidos en compose, para que los monitores resuelvan los nombres de la LAN igual que los servicios. Fijado a la versión mayor 1. |
| **Duplicati** | Backups programados y versionados | Un job por servicio. Fuentes montadas en solo lectura. Contraseña de la interfaz web desde el entorno. |
| **ntfy** | Notificaciones push autoalojadas | Fichero de autenticación activo, acceso concedido por tópico. Detrás de proxy inverso (`NTFY_BEHIND_PROXY`). Healthcheck en `/v1/health`. |
| **Puentes Telegram / Discord** | Reenvían tópicos de ntfy al chat | Servicios systemd. Los tokens se suministran fuera del repositorio. |
| **Publicador de salud de contenedores** | Publica en ntfy los contenedores nuevos no saludables o parados | Lanzado por cron e idempotente, con fichero de estado. |
| **Watchtower** | *Informe* de actualizaciones de imágenes | `MONITOR_ONLY=true`, activación por etiqueta, programación semanal. |
| **Scripts de salud del servidor** | Informe CLI bajo demanda: uptime, carga, memoria, disco, estado de Docker, puertos en escucha, procesos principales | Salida legible. No se empaquetan aquí, porque imprimen rutas y puertos propios del host. |

---

## 💾 Backups: estrategia 3-2-1

El objetivo es la regla clásica **3-2-1**: tres copias, en dos tipos de soporte, una fuera de sitio.

| Copia | Estado |
|---|---|
| Datos en vivo | Servicios en ejecución, datos en el host |
| Backup local | Los jobs de Duplicati escriben en un destino local. Cada job conserva varias versiones. |
| Copia fuera de sitio | **No verificada en esta documentación.** Pendiente. |

Prácticas aplicadas:

- **Un job por servicio**, para que una restauración toque solo el servicio que la necesita.
- **Fuentes montadas en solo lectura** dentro del contenedor de Duplicati.
- **Interfaz web en loopback en el ejemplo** (`127.0.0.1`), accesible por túnel SSH.
- **Contraseñas desde el entorno**, nunca en git.
- **Comprobaciones:** la última ejecución correcta y la próxima programada se ven en la interfaz de Duplicati. Las alertas por fallo de backup no se documentan aquí.
- **Pruebas de restauración:** una restauración de prueba periódica es el siguiente paso recomendado. No está documentada como hecha.

---

## 🔄 Actualizaciones: Watchtower en modo solo monitorización

- `WATCHTOWER_MONITOR_ONLY=true`: Watchtower informa de imágenes nuevas y **no** descarga ni reinicia nada.
- `WATCHTOWER_LABEL_ENABLE=true`: activación por contenedor, así los servicios nuevos no se incorporan automáticamente.
- Programación semanal, domingo a las 06:00, después de la ventana nocturna del host para que el ciclo pueda completarse.
- `WATCHTOWER_DISABLE_CONTAINERS`: exclusiones explícitas de servicios con estado (bases de datos, túneles, DNS, agente de backup). Esas actualizaciones son manuales y supervisadas.
- `WATCHTOWER_CLEANUP=true`: las imágenes antiguas se eliminan tras un ciclo de actualización.

---

## 🔒 Decisiones de seguridad (hardening)

- **Entrada Docker filtrada.** Los puertos de contenedor publicados están sujetos a una política iptables `DOCKER-USER`, regenerada al arrancar. Permite el tráfico de la LAN y las conexiones establecidas, y descarta el resto desde la interfaz de salida.
- **Loopback por defecto en el ejemplo.** Las interfaces de administración se enlazan a `127.0.0.1` en `docker-compose.example.yml`. El acceso remoto usa los servicios de túnel y VPN ya existentes.
- **`no-new-privileges`** en cada contenedor del ejemplo.
- **Autenticación de ntfy activa.** El acceso a cada tópico se concede por usuario. La política de acceso por defecto es una variable de entorno; se recomienda denegar por defecto.
- **Montajes con mínimo privilegio.** Las fuentes de backup son de solo lectura. Los directorios de configuración están acotados por servicio.
- **Secretos fuera de git.** `.env` está ignorado. `.env.example` lista las variables solo con placeholders.
- **DNS interno** para los monitores, así las comprobaciones usan los mismos nombres que los servicios.

### Compromisos conocidos

- **Watchtower necesita el socket de Docker.** El acceso al socket equivale a root en el host. El modo solo monitorización limita lo que hace, pero no lo que podría hacer. Un proxy del socket con una superficie de API más estrecha sería más estricto. Es un compromiso aceptado.
- **Duplicati usa `:latest`** en el ejemplo. Fijar una etiqueta de versión es la mejora prevista.

---

## 📸 Capturas

**Duplicati: lista de jobs de backup** (`docs/screenshots/duplicati-backups.png`)

![Lista de jobs de backup de Duplicati con nombres de job, última ejecución, versiones y tamaños](docs/screenshots/duplicati-backups.png)

No incluidas, por privacidad:

- **Uptime Kuma:** la interfaz está tras un login que no se pudo usar para capturas de documentación. Los nombres y destinos de los monitores también expondrían la topología interna.
- **Dashboard del servidor:** la vista lista nombres privados de proyectos y contenedores. Solo se podrían mostrar métricas agregadas, y no se obtuvo una captura limpia, así que no se publica ninguna.

---

## 🚀 Puesta en marcha (desde los ficheros de ejemplo)

```bash
cp .env.example .env                                   # rellena cada placeholder
docker compose -f docker-compose.example.yml config    # validar
docker compose -f docker-compose.example.yml up -d
```

Accede a las interfaces web por túnel SSH, por ejemplo `ssh -L 3001:127.0.0.1:3001 usuario@example.com`, y abre `http://localhost:3001`.

---

## 📁 Ficheros

| Fichero | Función |
|---|---|
| `docker-compose.example.yml` | Compose sanitizado para Uptime Kuma, Duplicati, ntfy y Watchtower |
| `.env.example` | Variables solo con placeholders |
| `docs/screenshots/` | Capturas revisadas por datos privados antes de commit |

El compose es un **ejemplo sanitizado**, no una copia byte a byte del fichero de producción.

---

## 📅 Origen / configuración en este servidor

- **Creado:** 2026-10-20. Es la fecha de creación del contenedor de Uptime Kuma según `docker inspect`, y el primer commit está fechado en ese día.
- **Cambios posteriores:** los contenedores de ntfy y Watchtower se recrearon el 2026-11-05. La ventana semanal de Watchtower pasó de las 05:00 a las 06:00 para no coincidir con la ventana de reinicio diario del host.
- **No incluido:** la lista de monitores, los destinos de backup y los nombres de jobs más allá de la captura, los nombres de tópicos de los puentes más allá de su función, y todos los tokens y credenciales.

---

## ⚖️ Licencia y upstream

- **Documentación de este repositorio:** AGPL-3.0 (ver [LICENSE](LICENSE)).
- **Software upstream**, no reproducido aquí: Uptime Kuma, Duplicati, ntfy, Watchtower. Cada uno está licenciado por sus autores; consulta los términos en cada proyecto upstream.
- No se incluye código fuente upstream. El compose es un ejemplo de configuración que referencia imágenes públicas.

---

## 👤 Autor

Mihai Gabriel Laudoiu · [GitHub](https://github.com/MihaiGabrielLaudoiu)
