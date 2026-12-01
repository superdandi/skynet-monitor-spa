# ⬡ SKYNET//MONITOR

**Doomsday alert dashboard for the AI era.** Watch your favorite AI labs. Feel the vibe. Hope for a green threat level.

> A friendly (and slightly paranoid) dashboard that keeps an eye on the AI frontier — real security incidents, real companies, real vibes. If the machines are plotting, at least you'll be the first to know.

**Languages:** [English](#english) · [Español](#español)

[![Live Demo](https://img.shields.io/badge/LIVE-DEMO-00ff41?style=for-the-badge&logo=githubpages&logoColor=white)](https://superdandi.github.io/skynet-monitor-spa/)

---

## English

### 🖥️ Welcome to the (Warm) Apocalypse

Artificial intelligence is moving fast. Fast is fun. Fast is also... a little scary.
Companies are training models, agents are writing malware, and somewhere out there a robot is probably having a productive Tuesday.

That's where **SKYNET//MONITOR** comes in. Think of it as a cozy little sentinel for your browser:

- Kicks off with a cinematic boot sequence (the machines hate when you boot them, it's a power move).
- Gives you a **global threat level** — all the way from *MONITORING* to *JUDGMENT DAY*.
- Streams the **latest AI security incidents** so you never miss a breach, leak, or rogue agent.
- Shows you the **big AI labs and their valuations** in a tidy market table.
- Paints it all on a **world map** with attack vectors, because no timeline is complete without a globe.
- Screams at you (politely, via Web Audio sirens) when things escalate — muteable, because shared offices.

It's not a real defense system. But it *feels* like one, and that's 90% of the job.

### 📊 What's Inside

| "It's equivalent to a nuclear weapon." | Status |
|---|---|
| **Threat Level** | Global AI threat gauge, recalculated with every feed refresh |
| **Threat Feed** | Real incidents realtime-ranked: severity, company, date, source, tags |
| **Market Table** | AI labs ranked by market share with live valuations |
| **World Map** | Company HQs + radar pulses + attack vectors (react-simple-maps) |
| **Themes** | `TERMINAL` (Matrix), `HUD` (T-800), `CYBERPUNK` (neon) |
| **Sirens** | Procedural Web Audio alerts when the threat level spikes |

#### Three Ways to Watch the Sky Fall

- **TERMINAL** — green-on-black, present, et al. Matrix energy.
- **HUD** — red-on-black, straight out of the T-800's display.
- **CYBERPUNK** — electric cyan, because the future is neon.

Switch anytime with the toggle in the header. You're welcome.

### 🧠 Under the Hood

A fully **static single-page app** — no backend, no database, no secrets. Just a folder of files that GitHub serves with love (and GitHub Pages).

**Stack:**

| Piece | What it does |
|---|---|
| **Vite** | Build tool + dev server with instant HMR |
| **React 18** | UI framework, component-driven |
| **Chart.js** + `chartjs-plugin-datalabels` | The sweet market-share pie |
| **react-simple-maps** + `d3-geo` + `topojson-client` | World map with countries, markers, vectors |
| **Web Audio API** | Procedural sirens (no audio files, pure science) |
| **CSS Grid + custom animations** | CRT scanlines, glow, boot sequence |

The SPA fetches a single JSON file — `public/data/dashboard.json` — and renders everything from it.

```
public/data/dashboard.json
        │  fetch('./data/dashboard.json')  ← every 30s + on load
        ▼
   App.jsx ──► BootScreen ──► Dashboard
                          ├── ThreatMeter    (level + market stats)
                          ├── PieChart       (Chart.js market share)
                          ├── MarketTable    (valuations, incidents)
                          ├── ThreatFeed     (incident cards)
                          └── WorldMap       (HQs + attack vectors)
```

That's it. The whole app is basically one moody JSON file with a really good-looking wardrobe.

### 📡 How It Stays Fed (and It Eats Fresh)

The dashboard doesn't wait for some human to hand-feed it (humans are unreliable, the machines know this). Every **8 hours**, a bot wakes up, reads the security news, and updates the data all by itself.

```
┌─────────────────────────────────────────────────────────┐
│  GitHub Actions: "Update Data" (cron: every 8h)         │
│                                                         │
│  job 1 · refresh-data                                   │
│   node scripts/update-data.mjs                          │
│     ├── 1. Fetch 7 security RSS feeds + OSV CVE API     │
│     ├── 2. Filter for AI (OpenAI, Claude, Gemini, ...)  │
│     ├── 3. Classify severity (breach=CRITICAL, ...)     │
│     ├── 4. Detect company (OpenAI, Anthropic, ...)      │
│     ├── 5. Dedupe (ID + title similarity)               │
│     ├── 6. Recompute threat level + market stats        │
│     └── 7. Commit changed data → push to main           │
│                                                         │
│  job 2 · build-and-deploy (needs: refresh-data)         │
│     └── pnpm build → dist/ → GitHub Pages               │
│                                                         │
└───────────────────────┬─────────────────────────────────┘
                        ▼
                 github.io/skynet-monitor-spa
```

The deploy job checks out `main` when its step starts, not the SHA that began
the run — otherwise it would silently build the data from *before* the bot's
commit.

Both jobs live in the **same workflow** on purpose. GitHub does not start a
new workflow when a push was made by `GITHUB_TOKEN` (an anti-loop rule), so a
separate `on: push` deploy job would never see the bot's data commits and the
site would quietly stay frozen in September. The deploy is chained with
`needs:` instead, so every refresh is published immediately.

The OSV.dev step queries AI/ML packages (`torch`, `tensorflow`, `transformers`,
`langchain`, `openai`, `anthropic`, `mlflow`) and keeps advisories modified in
the last 30 days. Feeds or the API may fail individually; the updater logs a
warning and carries on with whatever it could fetch.

**Feeds watched** (free, no API keys): The Hacker News, Bleeping Computer, Ars Technica, The Register, Schneier on Security, Threatpost, CyberScoop — plus the **OSV.dev** CVE API for AI-adjacent vulnerabilities.

**The updater is smart-ish:**
- Filters by AI keywords (OpenAI, Anthropic, Claude, GPT, DeepMind, Gemini, Meta AI, xAI, Grok, Mistral, GLM, Hugging Face, LLM, ...).
- Blocks noise (essays, podcasts, opinion, "horror story" fluff).
- Scores severity heuristically: breach/ransomware → `CRITICAL`, leak/backdoor → `HIGH`, CVE/flaw → `MODERATE`, warnings → `LOW`.
- Detects the affected company by keyword matching.
- Dedupes by stable ID **and** title similarity (so two papers covering the same breach become one).
- Recomputes threat level, incident counts, and company valuations from funding-round headlines.

Trigger it manually anytime from the **Actions** tab → *Update Data* → *Run workflow*. That single run refreshes the data **and** republishes the site.

A separate *Deploy to GitHub Pages* workflow still exists for ordinary human pushes (code, docs, design changes). Both workflows share a `pages` concurrency group so they never publish over each other at the same time.

### 🚀 Run It Yourself

```bash
pnpm install        # or: npm install
pnpm dev            # dev server with hot reload → http://localhost:5173
pnpm build          # production build → dist/
pnpm preview        # serve the production build locally
```

That's genuinely it. The build output in `dist/` is what GitHub Pages serves.

### 🔮 Playful Disclaimer

- Not affiliated with Skynet (…or is it?).
- Not financial advice. Not defense advice. Not legal advice. Not "how to build an AI" advice.
- Data comes from public RSS feeds and a heuristic classifier — it's *dramatized monitoring*, not gospel.
- If the machines do rise: this dashboard is *excellent* at watching it end. 10/10 first thing to open.

Stay curious, stay vigilant, and may your threat level forever be green. 🌱

Made with ❤️ and a healthy amount of paranoia.

---

## Español

### 🖥️ Bienvenido al (cálido) apocalipsis

La inteligencia artificial avanza rápido. Lo rápido es divertido. Lo rápido también da... un poquito de miedo.
Las empresas entrenan modelos, los agentes escriben malware y en algún lugar un robot probablemente esté teniendo un martes productivo.

Ahí entra **SKYNET//MONITOR**. Pensalo como un pequeño centinela para tu navegador:

- Arranca con una secuencia de booteo cinematográfica (a las máquinas no les gusta que las arranques: es un golpe de autoridad).
- Te da un **nivel de amenaza global** — desde *MONITORING* hasta *JUDGMENT DAY*.
- Transmite los **últimos incidentes de seguridad en IA** para que no te pierdas ni una brecha, filtración o agente rebelde.
- Muestra los **grandes laboratorios de IA y sus valuaciones** en una tabla de mercado ordenadita.
- Lo pinta todo en un **mapa mundial** con vectores de ataque, porque ninguna línea de tiempo está completa sin un globo.
- Te grita (con educación, vía sirenas de Web Audio) cuando las cosas escalan — silenciable, porque hay oficinas compartidas.

No es un sistema de defensa real. Pero *lo parece*, y eso es el 90% del trabajo.

### 📊 Qué hay dentro

| "Es equivalente a un arma nuclear." | Estado |
|---|---|
| **Nivel de amenaza** | Medidor global de amenaza IA, recalculado en cada refresco del feed |
| **Feed de amenazas** | Incidentes reales rankeados en tiempo real: severidad, empresa, fecha, fuente, etiquetas |
| **Tabla de mercado** | Laboratorios de IA ordenados por cuota de mercado con valuaciones en vivo |
| **Mapa mundial** | Sedes de empresas + pulsos de radar + vectores de ataque (react-simple-maps) |
| **Temas** | `TERMINAL` (Matrix), `HUD` (T-800), `CYBERPUNK` (neón) |
| **Sirenas** | Alertas procedurales de Web Audio cuando el nivel de amenaza sube |

#### Tres formas de ver caer el cielo

- **TERMINAL** — verde sobre negro, presente, et al. Energía Matrix.
- **HUD** — rojo sobre negro, salido directo de la pantalla del T-800.
- **CYBERPUNK** — cian eléctrico, porque el futuro es neón.

Cambiá de tema cuando quieras con el selector del header. De nada.

### 🧠 Bajo el capó

Una **single-page app totalmente estática** — sin backend, sin base de datos, sin secretos. Solo una carpeta de archivos que GitHub sirve con cariño (y GitHub Pages).

**Stack:**

| Pieza | Para qué sirve |
|---|---|
| **Vite** | Build tool + dev server con HMR instantáneo |
| **React 18** | Framework de UI, basado en componentes |
| **Chart.js** + `chartjs-plugin-datalabels` | El pastel de cuota de mercado |
| **react-simple-maps** + `d3-geo` + `topojson-client` | Mapa mundial con países, marcadores y vectores |
| **Web Audio API** | Sirenas procedurales (sin archivos de audio, pura ciencia) |
| **CSS Grid + animaciones propias** | Scanlines CRT, glow, secuencia de booteo |

La SPA consume un único archivo JSON — `public/data/dashboard.json` — y renderiza todo desde ahí.

```
public/data/dashboard.json
        │  fetch('./data/dashboard.json')  ← cada 30s + al cargar
        ▼
   App.jsx ──► BootScreen ──► Dashboard
                          ├── ThreatMeter    (nivel + stats de mercado)
                          ├── PieChart       (cuota de mercado con Chart.js)
                          ├── MarketTable    (valuaciones, incidentes)
                          ├── ThreatFeed     (tarjetas de incidentes)
                          └── WorldMap       (sedes + vectores de ataque)
```

Eso es todo. La app entera es básicamente un JSON con estado de ánimo y un vestuario muy bien elegido.

### 📡 Cómo se mantiene alimentado (y come fresco)

El dashboard no espera a que un humano le dé de comer (los humanos no son confiables, las máquinas lo saben). Cada **8 horas**, un bot se despierta, lee las noticias de seguridad y actualiza los datos por su cuenta.

```
┌─────────────────────────────────────────────────────────┐
│  GitHub Actions: "Update Data" (cron: cada 8h)          │
│                                                         │
│  job 1 · refresh-data                                   │
│   node scripts/update-data.mjs                          │
│     ├── 1. Lee 7 feeds RSS + API de CVEs de OSV         │
│     ├── 2. Filtra por IA (OpenAI, Claude, Gemini, ...)  │
│     ├── 3. Clasifica severidad (breach=CRITICAL, ...)   │
│     ├── 4. Detecta la empresa (OpenAI, Anthropic, ...)  │
│     ├── 5. Deduplica (ID + similitud de título)         │
│     ├── 6. Recalcula nivel de amenaza + stats           │
│     └── 7. Commitea cambios → push a main               │
│                                                         │
│  job 2 · build-and-deploy (needs: refresh-data)         │
│     └── pnpm build → dist/ → GitHub Pages               │
│                                                         │
└───────────────────────┬─────────────────────────────────┘
                        ▼
                 github.io/skynet-monitor-spa
```

El job de deploy hace checkout de `main` cuando arranca su paso, no del SHA con el que empezó el run — si no, construiría en silencio los datos *anteriores* al commit del bot.

Los dos jobs viven en el **mismo workflow** a propósito. GitHub no inicia un workflow nuevo cuando el push lo hizo `GITHUB_TOKEN` (regla anti-bucles), así que un job de deploy separado con `on: push` nunca vería los commits de datos del bot y el sitio quedaría congelado en septiembre. En cambio, el deploy se encadena con `needs:`, así que cada refresco se publica de inmediato.

El paso de OSV.dev consulta paquetes de IA/ML (`torch`, `tensorflow`, `transformers`, `langchain`, `openai`, `anthropic`, `mlflow`) y conserva avisos modificados en los últimos 30 días. Los feeds o la API pueden fallar por separado; el updater registra un warning y sigue con lo que haya podido obtener.

**Feeds vigilados** (gratis, sin API keys): The Hacker News, Bleeping Computer, Ars Technica, The Register, Schneier on Security, Threatpost, CyberScoop — más la API de CVEs de **OSV.dev** para vulnerabilidades cercanas a la IA.

**El updater es bastante listo:**
- Filtra por palabras clave de IA (OpenAI, Anthropic, Claude, GPT, DeepMind, Gemini, Meta AI, xAI, Grok, Mistral, GLM, Hugging Face, LLM, ...).
- Bloquea ruido (ensayos, podcasts, opinión, relleno de "historia de terror").
- Puntúa severidad de forma heurística: breach/ransomware → `CRITICAL`, leak/backdoor → `HIGH`, CVE/falla → `MODERATE`, advertencias → `LOW`.
- Detecta la empresa afectada por coincidencia de palabras clave.
- Deduplica por ID estable **y** por similitud de título (así dos notas sobre la misma brecha se vuelven una).
- Recalcula nivel de amenaza, cantidad de incidentes y valuaciones a partir de titulares de rondas de inversión.

Disparalo a mano cuando quieras desde la pestaña **Actions** → *Update Data* → *Run workflow*. Ese único run refresca los datos **y** republica el sitio.

Sigue existiendo un workflow separado *Deploy to GitHub Pages* para pushes humanos normales (código, docs, cambios de diseño). Ambos comparten el grupo de concurrencia `pages`, así que nunca publican uno encima del otro al mismo tiempo.

### 🚀 Corrélo vos mismo

```bash
pnpm install        # o: npm install
pnpm dev            # dev server con hot reload → http://localhost:5173
pnpm build          # build de producción → dist/
pnpm preview        # sirve el build de producción en local
```

Eso es literalmente todo. Lo que hay en `dist/` es lo que sirve GitHub Pages.

### 🔮 Aviso juguetón

- No está afiliado a Skynet (…¿o sí?).
- No es consejo financiero. No es consejo de defensa. No es consejo legal. No es consejo de "cómo construir una IA".
- Los datos vienen de feeds RSS públicos y un clasificador heurístico — es *monitoreo dramatizado*, no evangelio.
- Si las máquinas se levantan: este dashboard es *excelente* para mirar cómo termina todo. 10/10, lo primero que abrirías.

Quedate curioso, quedate atento, y que tu nivel de amenaza sea siempre verde. 🌱

Hecho con ❤️ y una dosis saludable de paranoia.
