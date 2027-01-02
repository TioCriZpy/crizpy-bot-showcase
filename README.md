<div align="center">

![CriZpy-Bot Banner](./assets/banner.svg)

<p>
  <a href="https://discord.com/oauth2/authorize?client_id=1521995464029769808&permissions=1461655694582&scope=bot%20applications.commands">
    <img src="https://img.shields.io/badge/Invitar%20Bot-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Invitar Bot" />
  </a>
  <a href="https://discord.com/application-directory/1521995464029769808">
    <img src="https://img.shields.io/badge/App%20Directory-Discord-404EED?style=for-the-badge&logo=discord&logoColor=white" alt="Discord App Directory" />
  </a>
  <a href="https://top.gg/bot/1521995464029769808">
    <img src="https://img.shields.io/badge/Top.gg-Votar%20%26%20Ficha-FF3366?style=for-the-badge" alt="Top.gg" />
  </a>
  <a href="https://discord.gg/qZMkwc89af">
    <img src="https://img.shields.io/badge/Soporte-Comunidad-2EA043?style=for-the-badge&logo=discord&logoColor=white" alt="Servidor de Soporte" />
  </a>
  <a href="https://ko-fi.com/crizpybot/tiers">
    <img src="https://img.shields.io/badge/Ko--fi-VIP%20%26%20Premium-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Ko-fi VIP y Premium" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Node.js-22+-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/discord.js-v14.26-5865F2?style=flat-square&logo=discord&logoColor=white" alt="discord.js v14" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose%20v9-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Canvas-@napi--rs%2Fcanvas-FF9800?style=flat-square" alt="Canvas" />
  <img src="https://img.shields.io/badge/Deploy-Oracle%20Cloud%20%2B%20PM2-F80000?style=flat-square&logo=linux&logoColor=white" alt="Oracle VPS" />
</p>

</div>

> [!NOTE]
> Este repositorio es un **showcase público de arquitectura y producto**. El código fuente de **CriZpy-Bot** se mantiene en repositorio privado.

---

## Resumen

**CriZpy-Bot** es un bot multipropósito para comunidades de Discord en español, desarrollado en **Node.js** con **discord.js v14**, **MongoDB (Mongoose)** y **@napi-rs/canvas**. Centraliza moderación automatizada, sistema de tickets en hilos privados, economía atómica con duelos PvP, niveles por texto/voz y generación dinámica de tarjetas gráficas 2D, operando 24/7 en **Oracle Cloud (Ubuntu VPS + PM2)**.

| Métrica del Proyecto | Alcance |
| --- | --- |
| **Comandos Slash & Context** | **59** Slash Commands consolidados (`71` módulos internos) + **4** Context Menus (**63/100** slots globales, `37` libres) |
| **Eventos de Discord** | **30** listeners reactivos (`messageCreate`, `guildAuditLogEntryCreate`, `autoModerationActionExecution`, `guildBanAdd`, `guildDelete`, etc.) |
| **Handlers & Jobs** | **8** handlers modulares + **10** cron jobs (`streamAlertsCron`, `freeGamesCron`, `ticketsCron`, `growthAndStatsCron` con rompehielos, etc.) |
| **Interacciones Globales** | **15** manejadores persistentes (tickets, confesiones, apelaciones, drama, sugerencias, recordatorios, botones, menús, modales, DM) |
| **Modelos de Datos** | **57** esquemas Mongoose con índices compuestos y colecciones TTL |
| **Utilidades Core** | **45** módulos especializados (Canvas 2.0, `wordleData`, `avatarEffects`, `subcommandProxy`, `roleSafety`, `auditLogHelper`, `permissionNotifier` con DM, `runtimeCache`, AutoMod 3.0, Ko-fi) |
| **Suite de Tests** | **115** pruebas unitarias nativas con `node:test` (18 archivos, 28 suites) |

---

## Enlaces del Bot

- **Invitar a tu servidor:** [Agregar CriZpy-Bot a Discord](https://discord.com/oauth2/authorize?client_id=1521995464029769808&permissions=1461655694582&scope=bot%20applications.commands)
- **Directorio oficial:** [Discord Application Directory](https://discord.com/application-directory/1521995464029769808)
- **Top.gg:** [Ficha del Bot](https://top.gg/bot/1521995464029769808) · [Votar cada 12h](https://top.gg/bot/1521995464029769808/vote)
- **Comunidad y soporte:** [Servidor oficial de Discord](https://discord.gg/qZMkwc89af)
- **Pase VIP & CriZpy Premium:** [Tienda en Ko-fi (`tiers`)](https://ko-fi.com/crizpybot/tiers) · [Packs 3M/1A (`shop`)](https://ko-fi.com/crizpybot/shop)

---

## Arquitectura del Sistema

![Arquitectura del Sistema CriZpy-Bot](./assets/architecture.svg)

### Diagrama de Componentes (Mermaid)

```mermaid
flowchart TB
    subgraph EXT["1. Entrada y Eventos Externos"]
        GW["Discord Gateway (discord.js v14)"]
        EXP["Express Webhooks (Ko-fi + Cloudflare Tunnel) + Top.gg"]
        CRON["Cron Scheduler (node-cron)"]
    end

    subgraph CORE["2. Enrutamiento, Guardias y Cachés en RAM"]
        RTR["interactionCreate + interactionMap"]
        GUARD["Bloqueo DM + Candados Set() + safe-regex"]
        CACHE["runtimeCache + premiumCache + avatar/bgCache LRU"]
        BATCH["Fast-path Misiones + voiceTracker"]
        SWEEP["Memory Sweepers (1h Discord.js + 5m TTL)"]
    end

    subgraph DOM["3. Módulos de Dominio"]
        MOD["Moderación 2.0 & AutoMod Next-Gen (Sync Nativo)"]
        TKT["Tickets Pro 2.0 (Private Threads + HTML)"]
        ECO["Economía, Lotería, Inventario, Duelos & Casino (Minas)"]
        LVL["Niveles, Contadores, Voz, TempVoice & Wrapped"]
        CNV["Motor Canvas 2.0 (@napi-rs/canvas) + Components v2"]
    end

    subgraph INFRA["4. Persistencia y Producción"]
        MDB[("MongoDB Atlas\nmaxPoolSize: 20 + Índices")]
        VPS["Oracle Cloud Ubuntu VPS\nPM2 + systemd + cloudflared"]
    end

    GW --> RTR --> GUARD
    EXP --> ECO
    CRON --> MOD & LVL
    GUARD --> CACHE --> DOM
    GW --> BATCH --> MDB
    SWEEP --> CACHE
    DOM --> MDB
    CORE -.-> VPS
```

### Organización Modular

```text
crizpy-bot/
├── index.js                 # Arranque, Express/Top.gg, Mongoose, Sweepers y graceful shutdown
├── deploy-commands.js       # Registro global de Slash Commands y Context Menus
├── deploy-guild.js          # Registro rápido en servidor de pruebas
├── scripts/                 # Healthcheck y respaldo automatizado de MongoDB
├── src/
│   ├── commands/            # 59 Slash Commands consolidados (63/100 slots globales)
│   │   └── _modules/        # 71 módulos internos enrutados vía subcommandProxy.js
│   ├── contextMenus/        # 4 Context Menus nativos de Discord
│   ├── events/              # 30 listeners del Gateway (incl. AuditLog en tiempo real y guildDelete)
│   ├── handlers/            # 8 handlers modulares (messageCreate + roleTriggers)
│   ├── interactions/        # 15 manejadores globales (tickets, confesiones, apelaciones, drama, sugerencias, ayuda, embeds, roles, DM)
│   ├── jobs/                # 10 cron jobs (alertas Twitch/TikTok 1m, juegos gratis, VIP/Premium, rompehielos, tickets 24h, contadores, Wrapped)
│   ├── models/              # 57 esquemas e índices compuestos en Mongoose
│   └── utils/               # 45 utilidades (Canvas 2.0, wordleData, avatarEffects, roleSafety, commandControl, auditLogHelper, permissionNotifier, runtimeCache, AutoMod 3.0, Ko-fi)
└── test/                    # 115 pruebas unitarias (18 archivos, 28 suites) con node:test
```

---

## Flujos Críticos de Consistencia y Rendimiento

![Flujos de Concurrencia y Batching](./assets/atomic-flow.svg)

### Secuencia Anti-Race Condition (Economía, Duelos y Casino)

```mermaid
sequenceDiagram
    actor U as Usuario Discord
    participant L as Candado RAM (Set)
    participant DB as MongoDB Atlas ($inc)
    participant C as Motor Canvas 2D

    U->>L: Ejecuta /duelo, /casino o /economia pagar
    alt Acción ya en curso
        L-->>U: Rechaza doble-click simultáneo (efímero)
    else Libre
        L->>DB: findOneAndUpdate({ balance: { $gte: apuesta } }, { $inc: { balance: -apuesta } })
        alt Saldo insuficiente
            DB-->>L: null
            L-->>U: Aviso de fondos insuficientes (libera candado)
        else Reserva atómica confirmada
            DB-->>L: Documento actualizado
            L->>C: Renderiza tarjeta/resultado PNG
            C-->>U: Respuesta con Canvas + actualización de premio ($inc)
        end
    end
```

---

## Capturas del Motor Gráfico (`@napi-rs/canvas`)

Las siguientes imágenes fueron renderizadas con los generadores reales de `CriZpy-Bot` (`canvasWelcomeCard.js`, `canvasFarewellCard.js`, `canvasVoteCrate.js` y `canvasCardsExtra.js`), usando la **configuración por defecto** del bot y un avatar de muestra (en producción se usa el avatar real del usuario):

| Tarjeta de Bienvenida (`/bienvenida canvas`) | Tarjeta de Despedida (`/despedida canvas`) |
| :---: | :---: |
| ![Preview Bienvenida Canvas](./assets/preview-welcome.png) | ![Preview Despedida Canvas](./assets/preview-farewell.png) |
| **Avatar circular, textos y aro configurables** | **Fondo degradado, avatar en escala de grises y glow** |

| Recompensa por Voto (`/votar` + `/caja abrir`) | Bola 8 Mística (`/bola8`) |
| :---: | :---: |
| ![Preview Caja Legendaria Canvas](./assets/preview-crate.png) | ![Preview Bola 8 Canvas](./assets/preview-8ball.png) |
| **Gradiente radial, rareza dinámica y auto-escalado tipográfico** | **Esfera 3D, ventana neón y respuesta con wrapping automático** |

Además de estos generadores, el bot produce en vivo tarjetas Canvas 2.0 para `/info` (3 pestañas interactivas), `/stats` (Canvas + Components v2), `/resumen-semanal` (CriZpy Wrapped), `/perfil` (insignias dinámicas incl. **VIP** / **PREMIUM**), `/rank`, `/economia` (`balance`, `trabajar`, `pagar`, `tienda`), `/crimen`, `/robar`, `/duelo`, `/casarse`, `/matrimonio`, `/ship`, `/confesar`, `/recordatorio`, `/misiones`, `/reputacion`, `/sorteo` (ganador VIP), `/cumpleaños`, `/top` y `/casino` (Blackjack, Minas 4x5, Ruleta, Tragamonedas, Moneda).

---

## Módulos y Capacidades

| Dominio | Funcionalidades Destacadas |
| --- | --- |
| **Moderación 2.0 & AutoMod 3.0** | Audit Log en tiempo real (`guildAuditLogEntryCreate` + voz + Anti-Nuke), `Message Forwarding / Snapshots`, `/ban` (forceban + apelación), `/bans masivo`, `/tempmute` **HardMute** ⭐, `/apelaciones` ⭐, `/raidmode`, `/caso` (notas + exportar `.txt` ⭐ + `stats-staff`), `/logs server-aio` ⭐, Honeypot (1/3 ⭐), Drama Channel ⭐ (`defer` con botones), `sin-rol`, Archivos Seguros, Anti-Crosspost/Scam/Alt, Guardia de Perfiles, Strikes y `sync-nativo` ⭐. |
| **Roles & Reaction Roles 2.0** | Candado global `roleSafety.js` anti-escalada, `/reactionroles` (`panel` botones/menú con emojis opcionales, `normal/unique/verify/binding/limit`, whitelist/blacklist, `cupo` ⭐, `duracion_temporal` ⭐, 25/1,000 ⭐; y `vincular` ⭐), `/roles` (`personalizado +A -B`, `diagnosticar`, `autorole delay` ⭐, `masivo` ⭐, `sticky`, `voz`). |
| **Tickets Pro 2.0** | Paneles en **Private Threads** con categorías por menú, modal previo, soporte por **DM directo** (`Ticket-MD`), reclamo (`claim`), encuesta de satisfacción 1–5⭐ integrada a `/caso stats-staff`, transcripción HTML automática (`discord-html-transcripts`) tanto en cierre manual como en auto-cierre 24h (archivando hilos en vez de borrarlos), y botón **`⏸️ Quitar Auto-Cierre`** para staff. |
| **Economía, Casino & Duelos** | Cartera, racha diaria `48h` + Cajas Sorpresa, bono **`semanal`**, **Trabajo 2.0** (6 profesiones, 6 rangos y ranking semanal), **cosméticos Canvas** para `/perfil`, `/loteria`, `/inventario` (Escudo y Amuleto), tienda de roles, `/duelo` PvP 1v1, **misiones diarias y semanales RPG** y `/casino` (Blackjack, **Minas 4x5**, Ruleta, Tragamonedas, Moneda). |
| **Niveles, Voz & Crecimiento** | XP con multiplicadores y doble XP fin de semana ⭐, backup/restaurar, roles por nivel (`stack`/`replace`), tracking de voz (`/top voz`, **`/top global`**), `/contadores-servidor` en vivo ⭐, `/resumen-semanal` (CriZpy Wrapped dominical en Canvas) ⭐, `/tempvoice` y `/voicerole`. |
| **Alertas, Juegos & Comunidad** | **`/alertas`** (**Twitch Helix API** + **TikTok LIVE** cada **1 min**, 1+1 gratis · 5+5 ⭐), `/anuncio` (unificado + `juegos-gratis` Epic/Steam ⭐), `/saludos` (Canvas + **`baneo`**), `/autorespuesta` (Triggers 2.0 + **`rol-*`**), `/starboard` (`ignorar`, `top`, `aleatorio`, `autostar` ⭐), `/tag` Pro (`alias`, `compartir`/`importar` ⭐), `/canal` (`temporal-*` ⭐, **`nuke`** ⭐, **`rompehielos-config`** ⭐), `/confesar` (embed elegante + cola de revisión + `anonimo`), `/sorteo` (`lista`, `bonus_boosters`, `imagen`), `/cumpleaños` (`ver`, `proximos`, hora UTC), `/recordatorio` (`crear`/`lista`/`cancelar`), `/perfil logros`, **`/juegos`** (`palabra` Wordle Canvas, `connect4`, `quiz` 6 cat. incl. Pokémon silueta, `poblacion`, `porra-*`, `ppt`, `tictactoe`, `ruletarusa`, `puntaje`), **`/diversion`** (`accion`, `bola8`, `ship`, `rompehielos`, `retos`, `elegir`, `progreso`, `horoscopo`, `animal`), **`/meme`** (`random`, `chiste`, `caption`, `edit`), **`/stats avatar`** (banderas/filtros/mosaico), `/diagnostico setup` (wizard 1m), `/bot invitar` (referidos `BotAdd`), `/emoji robar`, `/highlight`, `/sugerencia` 2.0 y `/encuesta` nativa. |
| **Planes VIP & Premium + Ko-fi** | Modelo dual: **Pase VIP (usuario, `$1.99/mes`)** válido en todos los servidores + **CriZpy Premium (servidor, `$2.99/mes` fundador)** + pruebas gratis de **72h** (`/vip prueba` global y `/premium prueba` sin mínimo de miembros, auto-expiración exacta + DMs). Cobro automático vía **Ko-fi** (mensuales + packs 3M/1A), `/reclamar <txId>` para pagos pendientes, y webhook verificado (`timingSafeEqual`, idempotencia en MongoDB) expuesto por **Cloudflare Tunnel**. |

---

## Decisiones de Ingeniería y Resiliencia

- **Atomicidad en MongoDB:** Todas las mutaciones de saldo, XP, tickets y TempVoice usan operadores atómicos (`$inc`, `$set`, `$push`, `$pull`, `findOneAndUpdate`) y candados en memoria (`Set`) para erradicar *double-spending* y *VersionError*.
- **Motor Canvas Resiliente y Asíncrono:** `canvasHelper.js` precarga un fallback vectorial `256x256` en RAM al iniciar, mantiene caché LRU de instancias `Image` ya decodificadas (`10m` para avatares, `30m` para fondos personalizados con retención `stale-on-error` de `6h`), deduplica peticiones *in-flight*, aplica recorte `object-fit: cover` sin deformar proporciones y ejecuta `canvas.encode('png')` de forma asíncrona para no bloquear el event loop.
- **Caché Unificada en RAM (`runtimeCache.js` + Fast-Path de Misiones):** Cachea en memoria (incluyendo resultados vacíos `null`) las consultas frecuentes de `StickyMessage`, `ReactionRole`, `TempVoice`, `VoiceRole`, `ServerLog` y `Guild` con invalidación inmediata al modificar ajustes desde comandos, reduciendo drásticamente las lecturas a MongoDB Atlas en eventos de chat, voz y reacciones.
- **Control estricto de memoria (VPS 1 GB RAM):** Sweepers de Discord.js cada 1 hora, limpieza de cachés TTL cada 5 minutos, remoción del intent innecesario `GuildPresences`, Swap de `1 GB` y reinicio programado con `pm2`.
- **Temporizadores sin overflow:** Migración de `setTimeout` largos (vulnerables al límite de 32 bits / >24 días) a `node-cron` persistente en MongoDB para `TempBan` y recordatorios.
- **Observabilidad y Resiliencia de Permisos:** Captura global de `unhandledRejection` / `uncaughtException` con reporte directo al canal de error-logs, guardia `safeFetchAuditLog()` para evitar spam `50013` sin `ViewAuditLog`, respuestas claras ante `50001`/`50013` y avisos automáticos con **fallback por DM al dueño** (botón de re-autorización), además de métricas en vivo (`!rendimiento`).

---

## Stack Tecnológico

| Capa | Tecnología |
| --- | --- |
| **Runtime** | Node.js |
| **Discord API** | `discord.js` ^14.26.4 |
| **Base de Datos** | MongoDB Atlas + `mongoose` ^9.7.3 |
| **Gráficos 2D** | `@napi-rs/canvas` ^1.0.2 |
| **Webhooks / HTTP** | `express` ^5.2.1, Ko-fi Webhooks (Cloudflare Tunnel), `@top-gg/sdk`, `topgg-autoposter` |
| **Programación & Seguridad** | `node-cron`, `safe-regex`, `ms`, `dotenv` |
| **Transcripciones** | `discord-html-transcripts` |
| **Testing** | `node:test` (suite unitaria nativa) |
| **Producción** | Ubuntu VPS (Oracle Cloud), PM2 + `systemd` |

---

<div align="center">
  Desarrollado por <a href="https://github.com/TioCriZpy"><strong>TioCriZpy</strong></a>
</div>
