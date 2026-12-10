# VANTS Studio · Servicios (`servicios.vants.cc`)

> Este repo se llamaba `feispla/VANTS-servicios`. El Worker sigue llamándose `vants-servicios`.

Web de servicios de **VANTS GAMES**: creación de páginas web, precios y planes, estilo y proceso de creación, soporte del servicio y asistente con voz 24/7 sincronizado con Discord y WhatsApp.

> Este sitio es **independiente** de `vants.cc` (comunidad y torneos, repo `VANTSGAMES/VANTSGames-web`). No comparte código ni despliegue con él.

<!-- ecosistema-vants:inicio -->
## Ecosistema VANTS

Estás en **`feispla/VANTSstudio`** (en rojo en el diagrama). Todos los productos se llaman **VANTS** o **VANTS GAMES**.

```mermaid
flowchart LR
  jug(["Jugadores"])
  subgraph PC["En el PC o el móvil"]
    desktop["VANTS PC · Windows<br/>VANTS-desktop"]
    clipper["VANTS Clipper<br/>VANTS-Clipper"]
    mobile["VANTS Android<br/>VANTSmobile"]
  end
  subgraph NUBE["Cloudflare"]
    web["vants.cc + int.vants.cc<br/>VANTSGames-web"]
    core["ai.vants.cc · gateway<br/>vantscore"]
    bot["Bot Discord · bot.vants.cc<br/>VANTS-Bus"]
    cloud["clips.vants.cc<br/>VANTScloud"]
    faceit["Webhook FACEIT<br/>VANTS-faceit-webhook"]
    bus[("vants-bus<br/>bus de eventos")]
    d1[("D1 vants-db")]
  end
  subgraph APARTE["Proyectos aparte"]
    studio["servicios.vants.cc<br/>VANTSstudio"]
    track["VANTS Track<br/>VANTStrack"]
  end
  releases["Descargas<br/>Vants-Releases"]
  store["Microsoft Store"]
  discord["Discord"]
  fit["FACEIT"]

  jug --> desktop & web & mobile & discord
  clipper -.->|va dentro del instalador| desktop
  desktop -->|tag vX.Y.Z| releases
  clipper -->|tag clipper-vX.Y.Z| releases
  releases -->|descarga y auto-actualización| desktop
  desktop -.->|paquete MSIX| store
  desktop -->|login, Shield, perfiles| web
  desktop & clipper -->|subir clips| cloud
  cloud --> web
  mobile --> web
  web --> d1
  web -->|consola IA| core
  core <--> bus
  bot <--> bus
  bot <--> discord
  fit --> faceit --> bus
  faceit --> d1

  classDef actual fill:#dc2626,stroke:#fff,color:#fff,stroke-width:2px
  class studio actual
```

| Repositorio | Qué es | Dónde corre | Cómo se publica |
| --- | --- | --- | --- |
| [`VANTSGAMES/VANTSGames-web`](https://github.com/VANTSGAMES/VANTSGames-web) | Web oficial y API: torneos, perfiles, clips, VANTS Control | vants.cc · int.vants.cc (Workers `vants` y `vants-integraciones`) | Push a `main` → despliega vants.cc |
| [`VANTSGAMES/VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) | VANTS PC: app de escritorio para Windows (Electron), incluye VANTS Clipper y VANTS Shield | PC del jugador (`VANTS.exe`) | Tag `vX.Y.Z` → instalador en Vants-Releases · MSIX a mano en Partner Center |
| [`VANTSGAMES/VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) | VANTS Clipper: Instant Replay F8, clips y Shorts (Python) | PC del jugador, dentro de VANTS PC | Tag `vX.Y.Z` → `clipper-vX.Y.Z` en Vants-Releases |
| [`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases) | Descargas públicas: instaladores, `latest.yml` y checksums | GitHub Releases | Lo rellenan los workflows de VANTS-desktop y VANTS-Clipper |
| [`feispla/vantscore`](https://github.com/feispla/vantscore) | VANTS AI: consola multiagente y AI Gateway | ai.vants.cc · gateway.vants.cc | Push a `main` → despliega ai.vants.cc |
| [`VANTSGAMES/VANTS-Bus`](https://github.com/VANTSGAMES/VANTS-Bus) | Bot de Discord `vantsbot` conectado al bus de eventos | bot.vants.cc | Push a `main` → Cloudflare Workers Builds |
| [`feispla/VANTScloud`](https://github.com/feispla/VANTScloud) | Almacén de clips de VANTS PC y Clipper | clips.vants.cc (`vants-clipper-cloud`) | Push a `main` que toque `src/` → despliega |
| [`VANTSGAMES/VANTS-faceit-webhook`](https://github.com/VANTSGAMES/VANTS-faceit-webhook) | Recibe los webhooks de FACEIT y los pasa al bus | vants.cc/api/webhooks/faceit | Push a `main` → despliega |
| [`feispla/VANTSmobile`](https://github.com/feispla/VANTSmobile) | VANTS Android nativa (Kotlin + Compose) | Móvil Android (`com.vants.app`) | CI de GitHub genera el APK |
| **[`feispla/VANTSstudio`](https://github.com/feispla/VANTSstudio)** | Web de servicios (creación web, soporte, asistente 24/7) | servicios.vants.cc (`vants-servicios`) | `npm run deploy` a mano |
| [`feispla/VANTStrack`](https://github.com/feispla/VANTStrack) | VANTS Track: prototipo de tracker y perfil del jugador | Local (`node server.js`) | Sin despliegue automático |

**Nombres antiguos.** GitHub redirige los nombres viejos, pero usa siempre el actual:

| Antes | Ahora |
| --- | --- |
| `VANTSGAMES/banter`, «Banter» | `VANTSGAMES/VANTS-desktop` · **VANTS PC** |
| `VANTSGAMES/VANTSbot-cf`, `VANTSGAMES/vants-bus` | `VANTSGAMES/VANTS-Bus` (Worker `vantsbot`) |
| `feispla/App-Android` | `feispla/VANTSmobile` |
| `feispla/Clipper-Releases` | `feispla/VANTScloud` (los instaladores de Clipper están en `feispla/Vants-Releases`) |
| `feispla/VANTS-servicios` | `feispla/VANTSstudio` |
| WinGet `VANTSGAMES.Banter` | WinGet `VANTSGAMES.VANTS` |
<!-- ecosistema-vants:fin -->

## Estado

Destino: **servicios.vants.cc**, servido por el Worker de Cloudflare `vants-servicios` (`wrangler.toml` de la raíz: recursos estáticos de `dist/` con fallback de SPA y dominio propio). Publicar: `npm run deploy` (requiere `wrangler login` o `CLOUDFLARE_API_TOKEN`) y autorización expresa del propietario.

## Estructura

Stack: **React + TypeScript + Vite + Tailwind CSS (v4) + wouter + TanStack Query**.

| Ruta / archivo | Qué es |
| --- | --- |
| `/` → `src/pages/Home.tsx` | Portada: inicio, servicios, precios, proceso, asistente, resumen de soporte, contacto |
| `/soporte` → `src/pages/Soporte.tsx` | Centro de soporte: temas, preguntas frecuentes, contacto |
| `src/data/catalogo.ts` | Todo el contenido: servicios, planes y precios, pasos, FAQ |
| `src/components/AsistenteWidget.tsx` | Widget del asistente: chat de texto (mutación de TanStack Query), dictado por voz y lectura en voz alta |
| `src/index.css` | Tema de Tailwind (colores y fuentes de la marca) |
| `asistente/` | Worker de Cloudflare del asistente 24/7 (`/chat`), con pruebas (`npm run test:asistente`) |

```bash
npm install
npm run dev     # http://localhost:8000 (el origen que el Worker permite hoy)
npm run lint    # tsc
npm run build   # dist/
```

Los valores públicos de producción (URL del asistente, WhatsApp, invitación de Discord) están en `src/config.ts`; un `.env` (ver `.env.example`) puede sobrescribirlos. Un enlace vacío hace que el botón muestre «Próximamente». **Nunca** poner un webhook de Discord en la web: es un secreto del Worker del asistente.

## Servicios y precios (propuesta)

Precios en USD, ajustables en `src/data/catalogo.ts`. Dominio y alojamiento los paga el cliente.

| Servicio | Plan | Precio |
| --- | --- | --- |
| Creación de páginas web (pago único) | Inicio / Negocio / Pro | $150 / $350 / $700 |
| Soporte del servicio (mensual) | Básico / Estándar / Premium | $15 / $35 / $70 por mes |
| Optimización de la web (pago único) | Diagnóstico / Completa | $60 / $180 |
| Asistente 24/7 adicional | — | $30 por mes |

Estos precios son una propuesta basada en rangos de mercado para freelancers en Latinoamérica; el propietario decide los definitivos.

## Condiciones definidas

| Tema | Definición |
| --- | --- |
| Entrega | Inicio 5 días hábiles · Negocio 10 · Pro 20 · Diagnóstico 3 · Optimización completa 7 · Asistente adicional 3. Cuentan desde el anticipo y el material del cliente. |
| Pagos | Pago móvil y transferencia en Venezuela (bolívares, tasa oficial del día), USDT (Binance Pay), Zinli, Wally, PayPal. |
| Esquema de pago | Pago único: 50% al empezar y 50% al aprobar, antes de publicar. Diagnóstico: 100% por adelantado. Soporte y asistente: mensual por adelantado, sin permanencia (5 días de aviso). |
| Cambios | Rondas incluidas según plan; ronda adicional $20. Errores de lo entregado: gratis por 15 días. |
| Reembolsos | Antes del primer avance: 100% del anticipo. Después: no se devuelve, se entrega lo avanzado. Diagnóstico entregado y mes de soporte en curso: sin reembolso. |

Estas condiciones las definió el asistente por orden del propietario; se editan en `src/data/catalogo.ts` (precios y preguntas frecuentes) y en `asistente/src/catalogo.js`, que deben mantenerse iguales.

## Pendiente de completar

- Invitación de Discord (`discordUrl` en `src/config.ts`). WhatsApp ya está: `wa.me/584244248387`
- Confirmar que las cuentas de cobro (Binance Pay, Zinli, PayPal, Pago móvil) existen a nombre del propietario
- Confirmar el costo real del asistente 24/7 (uso de IA y mensajería) antes de fijar su precio

No se usan datos ficticios: los enlaces que no existen quedan como marcador.

## Asistente 24/7

- **Web:** botón «Habla con el asistente». Escribe o habla (micrófono del navegador) y puede leer las respuestas en voz alta. La voz usa el navegador: sin costo extra, pero depende de Chrome, Edge o Safari.
- **Worker (`asistente/`):** recibe el mensaje, responde con Claude usando solo el catálogo de servicios y precios (`src/catalogo.js`), guarda el historial 24 h y **espeja cada conversación en un canal de Discord** por webhook. Si el visitante pide una persona o contratar, avisa al staff con «Pide asesor». Sin menciones: el texto del visitante nunca puede notificar a nadie.
- **Protecciones:** solo el origen permitido, tope de mensajes por sesión, por IP y por día global (tope de gasto), mensajes de máximo 600 caracteres, el visitante no puede cambiar las reglas del asistente.
- **Estado:** programado y probado (10 pruebas), **no desplegado**. En la web se activa con `VITE_ASISTENTE_API`.

### Para activarlo (requiere autorización del propietario)

1. Crear el KV: `wrangler kv namespace create CHAT_KV` y pegar su id en `asistente/wrangler.toml`.
2. Secretos: `wrangler secret put ANTHROPIC_API_KEY` y `wrangler secret put DISCORD_WEBHOOK_URL` (webhook de un canal **privado** del staff).
3. Poner el dominio real de la web en `ALLOWED_ORIGINS`.
4. `wrangler deploy` dentro de `asistente/` y poner la URL `/chat` en `VITE_ASISTENTE_API` (`.env`).

## Siguiente fase

- Sincronización con **WhatsApp** (WhatsApp Business Cloud API de Meta: requiere cuenta de empresa verificada, un número y plantillas aprobadas)
- Dominio o subdominio de publicación (por ejemplo `servicios.vants.cc`)
- Costo real por conversación (uso de IA) para fijar el precio del asistente adicional
