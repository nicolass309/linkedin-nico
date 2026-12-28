# 🧠 Manual Maestro de Operaciones, Reglas y Errores Resueltos (@nico.innova LinkedIn Engine)

Este documento es la **fuente única de verdad (Single Source of Truth)** para el funcionamiento del agente, el motor de publicaciones y el pipeline de LinkedIn de Nicolás Peña Díaz (`@nico.innova`). 

> [!IMPORTANT]
> **REGLA DE ORO:** Este archivo debe ser consultado **antes** de cualquier acción sobre el proyecto y debe **actualizarse obligatoriamente** cada vez que se aprenda un nuevo comportamiento, se resuelva un bug o Nicolás dé una corrección técnica o editorial. Jamás suponer ni halucinar: todo se valida contra este manual y la web en tiempo real.

---

## 🏛️ 1. Arquitectura Técnica y Entorno de Producción

| Componente | Detalle / Configuración |
| :--- | :--- |
| **Perfil LinkedIn** | Nicolás Peña Díaz (`urn:li:person:-4DFGTk-xF`). |
| **API de Publicación** | **Composio LinkedIn API Directo** (MCP / REST). |
| **Servidor Backend** | Node.js + Express en **Render** (`https://linkedin-nico.onrender.com`). |
| **Base de Datos** | `posts.json` local en el servidor, sincronizado automáticamente vía Git API a GitHub. |
| **Repositorio GitHub** | `nicolass309/linkedin-nico` (Rama `main`). |
| **Cron Job Externo** | GitHub Actions (`.github/workflows/keepalive-scheduler.yml`), ejecutándose cada 15 min y a las 9:00 AM Chile. |
| **Endpoint Despertador** | `GET https://linkedin-nico.onrender.com/api/cron/trigger-publish`. |
| **Zona Horaria Oficial** | Chile Continental (`America/Santiago` / CLT, UTC-4 en invierno / UTC-3 en verano). |
| **Horario Habitual** | **Lunes a Viernes a las 10:00 AM CLT** (13:00 / 14:00 UTC). Máximo 1 post diario (salvo re-agendamiento explícito con cooldown). |

---

## 🛡️ 2. Reglas Inmutables de Operación (Non-Negotiable Guardrails)

1. **Flujo de Publicación Obligatorio (Draft First):**
   - Toda nueva publicación generada por IA debe insertarse en `posts.json` con `"status": "draft"`.
   - **Queda estrictamente PROHIBIDO publicar directamente en LinkedIn** sin la previa revisión y clic de aprobación de Nicolás en el dashboard (`https://linkedin-nico.onrender.com`).
2. **Verificación Web Activa Obligatoria (`search_web`):**
   - ANTES de redactar cualquier post sobre IA, frameworks, startups o modelos (Claude, GPT, Gemini, DeepSeek, etc.), es **obligatorio** buscar en la web para verificar versiones exactas oficiales, benchmarks y anuncios recientes.
   - Prohibido apoyarse en memoria interna desactualizada.
3. **Imágenes / Assets Visuales Obligatorios:**
   - Toda publicación programada debe llevar un asset gráfico adjunto (`image`).
   - El backend sube la imagen al S3 de Composio mediante el tool MCP (`upload_local_file`) obteniendo el `s3key` que se enlaza al crear el post en LinkedIn. Ningún post debe salir en texto plano sin foto/diagrama.
4. **Regla Anti-Spam y Límite Diario:**
   - En régimen normal: **1 post por día calendario en Chile**.
   - Si por excepciones se escalonan publicaciones el mismo día, debe existir un **cooldown obligatorio de mínimo 2.5 horas** entre una publicación y la siguiente.
5. **Persistencia Inmediata en GitHub:**
   - Apenas un post se publica, el servidor commitea el cambio a GitHub mediante la API de Git Contents. Así, si Render se reinicia o se duerme, el estado `published` jamás se pierde.

---

## 📜 3. Historial Forense de Errores Documentados y Soluciones Aplicadas

### ❌ Error 1: Repetición Masiva de Posts (4-5 veces en un día - Caso 9 Octubre)
- **Causa Raíz:** Render utiliza contenedores con disco efímero (se borran al apagarse). Al publicarse el post #81, se marcó como `published` en el disco local de Render, pero como la variable de Git no estaba persistiendo a GitHub, cuando el contenedor se durmió y GitHub Actions lo despertó 15 min después, Render releyó el `posts.json` de Git donde el post todavía figuraba `"scheduled"`.
- **Solución Aplicada:**
  1. Conexión de persistencia cloud automática en `server.js` (`syncToGitHub`). Cada publicación exitosa hace un commit inmediato a `nicolass309/linkedin-nico`.
  2. Guard inmutable de día calendario: el sistema valida si hoy ya se publicó y frena el loop.

### ❌ Error 2: Publicador Caído / Cero Publicaciones (Caso 12-14 Octubre)
- **Causa Raíz:** En una edición rápida del guard anti-repeticiones, la variable `publishedCount` se evaluó en una condición antes de ser declarada (`let publishedCount = 0`). Esto generaba un `ReferenceError: publishedCount is not defined` silencioso en el runner que abortaba el ciclo en cada ejecución.
- **Solución Aplicada:**
  1. Se reordenó la inicialización limpia de variables al inicio de `runAutoPublishCycle()`:
     ```javascript
     let updated = false;
     let publishedCount = 0;
     ```
  2. Se validó la sintaxis estricta con `node -c server.js`.
  3. Se reprogramó la cola escalonada y se verificó en vivo que los posts #82, #83, #85, #86 y #87 salieran exitosamente y se sincronizaran en Git.

### ❌ Error 3: Contenedor Dormido y Publicaciones Perdidas por Expiración Rígida
- **Causa Raíz:** El plan gratuito de Render se duerme tras 15 minutos sin peticiones web. Antes, si nadie entraba al front a las 9:00 AM exactas, el servidor despertaba tarde y una regla rígida de "2 horas de margen" marcaba el post como expirado sin publicarlo.
- **Solución Aplicada:**
  1. Se amplió la ventana a **"Misma Jornada Laboral de Chile" (09:00 AM a 21:00 PM CLT)**. Si un post está agendado para hoy, se publicará apenas el servidor reciba un ping dentro de ese horario.
  2. Los posts de días anteriores (`postDateChileStr < nowChileStr`) se expiran de forma segura en la base de datos sin enviarse a LinkedIn.
  3. Se creó el workflow de GitHub Actions que hace ping al endpoint `/api/cron/trigger-publish` cada 15 minutos de forma perpetua.

### ❌ Error 4: Clics Múltiples de Aprobación en el Frontend
- **Causa Raíz:** Al aprobar un borrador, la UI tardaba unos segundos en responder. Si el usuario hacía clic varias veces seguidas, se enviaban múltiples peticiones al backend.
- **Solución Aplicada:**
  1. Se agregó debounce y set de IDs en tránsito (`approvingIds`) en `public/app.js`.
  2. En `server.js` (`/api/posts/:id/approve`), si el post ya está en estado `scheduled` o `published`, se retorna el post existente de forma idempotente sin duplicar slots en el calendario.

### ❌ Error 5: Huecos de Publicación sin Posts (Caso 30 Nov y 1 Dic 2026)
- **Causa Raíz:** No hubo falla en el motor ni en Composio (los posts `#109` a `#113` salieron con 100% de éxito). Los dos días sin publicación ocurrieron por dos huecos en el calendario: (1) el post `#114` (Lunes 30 Nov) fue eliminado desde el dashboard (`0c736b2`), dejando ese lunes vacío sin correr el resto de la cola, y (2) la tanda `#112`–`#126` había dejado los martes vacíos.
- **Solución Aplicada:**
  1. Se replanificó toda la cola restante (`#115` a `#126`) de forma continua **de Lunes a Viernes (incluyendo todos los martes)** sin ningún día hábil vacío, empezando hoy martes 1 de diciembre hasta el miércoles 16 de diciembre.
  2. Regla permanente: **Jamás dejar martes vacíos** al programar nuevas tandas y verificar que no queden huecos tras eliminar un post del dashboard.

---

## ✍️ 4. Guía Editorial y Calibración Anti-Slop (@nico.innova — v2.0 Auditoría 365 Días)

Basado en el análisis forense de los últimos 365 días (`24/11/2025 – 23/11/2026`: **640.814 impresiones**, **287.076 miembros alcanzados**, **9.608 seguidores**):
- **Fase Viral (Ene–May 2026):** 551.922 impresiones (86.1% del año).
- **Fase de Caída (Jun–Nov 2026):** 64.854 impresiones (-88.2%), promediando ~153 impr/día en noviembre.
- **5 Causas Raíz de la Caída:**
  1. **Hora Dorada muerta (0 presencia humana en los primeros 60 min):** Al publicar 100% en piloto automático sin responder/comentar en la primera hora, el algoritmo 360Brew restringe la distribución al 83%–90% dentro de la propia red y corta el alcance viral fuera de red.
  2. **Regla Visual "La Foto es el Hook" (Corrección de Nicolás 23/11/2026):** **PROHIBIDO** usar fotos genéricas de stock de Unsplash Y **PROHIBIDO** armar tarjetas artificiales de texto en HTML/CSS. La imagen de cada post DEBE ser una **fotografía real e impactante buscada en la web** del founder/CEO/famoso detrás del tema, de la empresa o de la noticia real (ej. Sam Altman, Dario Amodei, Jensen Huang, Garry Tan, Demis Hassabis, SpaceX Starbase, Sanhattan), optimizada y alojada en `public/media/`.
  3. **Exceso de Largo y Tono Técnico de Backend:** Posts de 2.000+ caracteres sobre jerga de programación pierden al 92% de la audiencia (44% son CEOs/Gerentes/Founders; solo 1%–5% son devs puros). **Sweet spot:** 800–1.400 caracteres (400–800 si lleva Carrusel/Video), 1–2 líneas por párrafo, 0–2 emojis funcionales máximo.
  4. **Parón de Junio–Julio 2026 + Bugs de Duplicación (Ago–Oct):** Enfriaron el *Creator Score* de la cuenta.
  5. **Falta de Enfoque Outlier (<30k) y Pipeline X-to-LinkedIn:** Debemos replicar formatos y temas que rompen 5x–20x en cuentas de <30k seguidores en San Francisco, IA y Startups.

### Lo que Funciona (Alto Alcance e Interacción — Validado con Excel de 365 y 90 días):
1. **Lenguaje Conversacional, Simple y Transversal (Cero Jerga Académica de Backend):**
   - El 44% de la audiencia son Directores, Gerentes, CEOs y Founders (y solo 8% desarrolladores puros).
   - Los posts que parecen "clases de ingeniería de software" (*"Acoplar la lógica central"*, *"Tests de regresión con Golden Datasets"*, *"Máquinas de estado finitas"*) se estancan en **90–350 impresiones** porque aburren al 90% del feed.
   - Los posts que superan **15.000 a 238.000 impresiones** están escritos en español natural, directo y sin tecnicismos pesados, usando los ganchos probados:
     - *"Estas son las startups chilenas que..."* (238.776 impr)
     - *"El CEO de Y Combinator, Garry Tan, compartió..."* (93.093 impr)
     - *"OpenAI / Anthropic acaba de lanzar algo enorme para founders..."* (30.373 impr)
     - *"Este simple archivo CLAUDE.md..."* (28.289 impr)
     - *"Todos creen que necesitas pagar miles de dólares para usar..."* (19.790 impr)
     - *"En 2026 equipos pequeños con las herramientas..."* (15.951 impr)
     - *"Veo a diario a empresas / desarrolladores..."* (14.596 impr)
     - *"Levantar capital en pre-seed es durísimo..."* (8.535 impr / 3.7% ER)
2. **Curaduría de Ecosistema Local (Chile / Latam) y Y Combinator:** Mencionar startups reales (`Fintual`, `Buk`, `Toku`, `Xepelin`, `Vambe`, `Sintropix`, `Runway`) y datos frescos de batches de YC o estudios de Ilya Strebulaev (Stanford).
3. **Herramientas Prácticas y Arbitraje ("Gratis / Barato vs. Caro"):** Mostrar cómo armar por pocos dólares lo que las agencias o softwares corporativos cobran en miles.
4. **Enfoque Save-First:** Listas limpias y accionables que inviten a guardar el post y preguntas finales fáciles de responder para cualquier founder o gerente.

### Lo que Está Prohibido (Anti-IA Slop y Penalizaciones Algorítmicas):
- ❌ **Comment Baiting:** Prohibido usar cierres tipo *"Comenta STACK"*, *"Comenta SCHEMA"* o *"Comenta X"*. El algoritmo actual (360Brew) detecta engagement artificial y recorta el alcance entre 40% y 50%.
- ❌ Frases cliché de IA: *"En el vertiginoso mundo de hoy"*, *"Un cambio de paradigma revolucionario"*, *"La IA llegó para quedarse"*, *"Sinfonía de innovación"*.
- ❌ Muros de texto sin respiración: Párrafos de más de 3 líneas. Usar siempre saltos de línea limpios y listas con guiones.
- ❌ Posts abstractos sin herramientas ni código: Todo post debe nombrar tecnologías tangibles (N8N, Docker, Zod, Composio, PostgreSQL, FastMCP, Claude Opus 5.5, Claude Sonnet 5.5, GPT-6.1 Sol, DeepSeek V4.1 Flash, Gemini 3.8 Flash, gstack, gbrain, MCP, etc.).

### Moneda de Frontera Verificada (Actualizado al 28 de Diciembre de 2026):
- **Anthropic**: `Claude Opus 5.6`, `Claude Sonnet 5.6`, `Claude Fable 5.2`, `Claude 3D Build`, `Claude Code`.
- **OpenAI**: `GPT-6.3 Astra` (1M tokens), `GPT-Ada` (Voyager), `GPT-6 Cyber`, `GPT-Live-1.1`, `Codex CLI`.
- **Google**: `Gemini 4`, `Gemini Helium`, `Gemini Omni Flash`, `Genie 4`, `Gemini Robotics`.
- **DeepSeek**: `DeepSeek V4 / V4.1 Flash` (modelos abiertos capturando >60% de tokens masivos).
- **Ecosistema Chile / CES 2027**: Primer Pabellón País de Chile en CES 2027 (`SimpliRoute`, `Innervycs`, `Politropia`, `Sequre Quantum`, `TrainFes`, `Robomatic Chile`, `Hera Materials`), `Vita` (ronda US$500k Platanus Ventures), `Fintual`, `Buk`, `Toku`, `Xepelin`, `Vambe`, `Sintropix`, `Enter` (primer unicornio AI-native de Latam).

---

## 🔄 5. Protocolo de Actualización Semanal y Mantenimiento Vivo (Activo)

- **Auditoría Semanal Automática (Todos los Lunes a las 10:00 AM CLT / `0 13 * * 1` UTC):**
  1. Revisa el estado de Render (`/api/health`) y `posts.json` (sincronizando con `git pull origin main`).
  2. Ejecuta `search_web` sobre los temas de las próximas 2 semanas en cola y tendencias virales de IA, Silicon Valley, X/Reddit/LinkedIn y Chile/Latam.
  3. **Actualiza en caliente** cualquier post programado si salió una noticia nueva relacionada (ej. anuncios de CES, nuevos modelos, hitos de startups) para que jamás salga un post desactualizado.
  4. Mantiene siempre **2 semanas de publicaciones ganadoras cubiertas** de lunes a viernes (sin huecos en días hábiles), con fotos reales de impacto y largo 900–1.350 caracteres.

Cada vez que:
1. Se modifique una ruta en `server.js` o la configuración del cron en GitHub Actions.
2. Ocurra cualquier incidente o error en producción.
3. Se añada una nueva regla editorial o preferencia por parte de Nicolás.

**El agente debe:**
- Editar este archivo `WORKFLOW_KNOWLEDGE_BASE.md`.
- Registrar la lección aprendida en la sección correspondiente.
- Hacer commit y push a `main`.
