# Guía de estudio: final de Ingeniería del Software 3 (UCC 2026)

> **Para Claude Code:** este archivo es tu contexto. Lucas rinde el final el **jueves 10/12/2026 a las 14:00 (hora de Córdoba)** y necesita un **10**: con esa nota su promedio general llega a 9. Tu trabajo es entrenarlo como lo haría el profesor, no explicarle todo de nuevo. Leé la sección «Cómo tenés que entrenarlo» antes de empezar.

---

> ⚠️ **PRIMERA ACCIÓN OBLIGATORIA (jueves 10/12, sesión de la mañana):** abrí `PLAN_JUEVES_10-12.md` y explicale a Lucas todo su contenido, en el orden de su sección 1, antes de hacer cualquier otra cosa. Ahí están: pipeline con líneas de `ci.yml`, Terraform en vivo, Sentry, flujo de PR hasta *Waiting*, dobles de test y las tres respuestas perfectas (conexión front/back/base, Dockerfile vs compose, preprod con Terraform).

## 1. Fuentes (leelas antes de la primera sesión)

| Qué | Dónde |
|---|---|
| Consigna del final (fuente de verdad) | https://github.com/ingsoft3ucc/TPs_2026/blob/main/trabajos/10-integrador.md |
| Reglamento de la materia | https://github.com/ingsoft3ucc/TPs_2026/blob/main/README.md |
| Enunciados de cada TP (con «Defensa Oral Obligatoria» al final) | https://github.com/ingsoft3ucc/TPs_2026/tree/main/trabajos |
| Qué hay que saber de cada TP, con preguntas de ejemplo | `defensas/defensa-P1.pdf` y `defensas/defensa-P2.pdf` del mismo repo |
| Filminas de las clases | `clases/Clase01` … `clases/Clase09` del mismo repo |
| **El repo de Lucas** (lo que se defiende) | https://github.com/lucasrodrich/ingsoft3-tp01 |

Clonalos al empezar: `git clone https://github.com/ingsoft3ucc/TPs_2026` y `git clone https://github.com/lucasrodrich/ingsoft3-tp01`. Para leer los PDF: `pdftotext -layout archivo.pdf -`.

**Archivos del repo de Lucas que más se preguntan:** `.github/workflows/ci.yml` · `decisiones.md` · `postmortem.md` · `backend/Dockerfile` · `frontend/Dockerfile` · `frontend/default.conf.template` · `backend/app/config.py` · `backend/.coveragerc` · `frontend/vite.config.js` · `docker-compose.yml` · `docker-compose.registry.yml` · `.env.example` · `infra/main.tf`.

---

## 2. Cómo es el final

**Es la defensa del Integrador:** los TPs 1 a 9 juntos, en el mismo repo del semestre, **con la cadena funcionando en vivo**. No tiene parte teórica (lo confirmó Lucas). No se entrega nada antes: va con su notebook. **Durante la mesa no se usa IA.**

**La regla de la cátedra:** «Si no lo podés explicar, no lo aprobás, aunque funcione.» Y al revés: «Un problema bien contado no resta.»

**El formato, según quienes rindieron en la primera mesa:**

1. **Pizarrón:** explicar cómo se despliega el proyecto y qué partes tiene (qué hay en Render, dónde está la base, etc.).
2. **En la compu:** mostrar el CI, es decir, la corrida de GitHub Actions desde los builds hasta el deploy a PROD.

**Además, según `10-integrador.md`, le pueden pedir:**

- **Validación en vivo:** (1) un cambio chico por el flujo completo (rama → PR → pipeline → QA); (2) romper un test a propósito y mostrar el gate bloqueando el merge, y las e2e frenando la promoción; (3) aprobar el gate y que PROD reciba **la misma imagen**; (4) correr `terraform plan` y leerlo, y abrir los controles del TP9 con evidencia reciente.
- **Preguntas con formato de recuperatorio:** «mostrame X» → «¿para qué está?» → repregunta. Pueden salir de cualquier TP y de **lo que escribió en `decisiones.md`**.

**Qué tiene que estar vivo ese día:** QA y PROD despiertos (el free tier de Render se duerme); `infra/` lista para un `plan` sin errores, con el state en la notebook; Dependabot, CodeQL y push protection activos; Sentry y el monitor con historial de menos de 30 días (si no, repetir el error y la caída, y volver a pausar el monitor).

**Plan B:** si un free tier murió, vale el **fallback local** (self-hosted runner + docker-compose como QA y PROD, TP6 §3.6 y TP7 §3.6) mostrado en vivo, **avisándole al profe antes de la mesa**.

---

## 3. El proyecto de Lucas (RestoFlow), en una página

- **App:** front en React + Vite servido por **Nginx**; API en **FastAPI** (Python); **PostgreSQL**. Gestión de mesas, menú, pedidos y reservas.
- **Local:** `docker compose up` levanta `db` (Postgres), `backend` y `frontend`. `docker-compose.registry.yml` baja las imágenes publicadas en vez de construirlas.
- **Entornos:** **QA** y **PROD**. Cada uno tiene dos servicios en **Render** (front y api) más una base en **Neon**. URLs: `restoflow-front-qa`, `restoflow-api-qa`, `restoflow-frontend-prod` y `restoflow-api-prod` (`.onrender.com`). `/health` devuelve el SHA que corre y hace `SELECT 1`.
- **Registry:** GHCR. Las imágenes son `ghcr.io/lucasrodrich/ingsoft3-tp01-backend` y `-frontend`, etiquetadas `sha-<commit de 40 caracteres>`, **sin `latest`**.
- **Pipeline (`ci.yml`)**, que se dispara en `pull_request` y `push` a `main`:
  - `build-backend` ∥ `build-frontend`: construyen la etapa `test` del Dockerfile y la corren (pytest o vitest, con coverage). Si es `main` (push), se loguean a GHCR y publican la imagen `sha-<commit>`.
  - `deploy-qa`: tiene `needs` de los dos builds y solo corre en `main`. Llama a los **deploy hooks** de Render con `imgURL` = la imagen de este commit. El smoke reintenta hasta que `/health` devuelve **este SHA**, y después se registra, se loguea y lee `/api/categorias`.
  - `integracion`: Playwright **sin navegador** contra la API de QA (`e2e/api.spec.js`).
  - `e2e`: Playwright con **Chromium** contra el front de QA (`e2e/mesas.spec.js`).
  - `deploy-prod`: tiene `needs: e2e` y `environment: production` con **required reviewer** (queda en *Waiting* hasta que se aprueba). Despliega **la misma imagen** que QA y corre su smoke.
- **Cómo se conecta todo:** navegador → Nginx del front → `proxy_pass` a **`BACKEND_URL`** → API → **`DATABASE_URL`** → Neon. `DATABASE_URL` es una **variable de entorno del servicio api** en Render (en local sale del `.env`). Ver `default.conf.template` y `config.py`.
- **IaC (`infra/`):** Terraform con los providers `kislerdm/neon 0.18.0`, `render-oss/render 1.9.1` y `hashicorp/random 3.9.1`. Crea un **preprod descartable** con su propio proyecto Neon, rol y base, y con api y front en Render. `DATABASE_URL` se arma con los atributos de Neon, el front recibe `BACKEND_URL = render_web_service.api.url` y `random_password` genera el JWT. Las credenciales van por variables de entorno (`NEON_API_KEY`, `RENDER_API_KEY`, `RENDER_OWNER_ID`).
- **TP9:** Dependabot, CodeQL y push protection. **UptimeRobot** hace HEAD cada 5 min al `/health` de PROD (tardó ~1 min en avisar) y queda pausado para no gastar horas de Render. **Sentry** en back y front: el back solo envía en PROD si hay `SENTRY_DSN`; el DSN del front es público y solo sirve para enviar. Postmortem del 19/10: pantalla en blanco al salir de Mesas, en PROD en ~15 min.

**Datos de `decisiones.md` que tiene que poder justificar sin dudar:**

| Tema | Su decisión |
|---|---|
| Sprint / WIP (TP3) | 2 semanas · WIP 2 (personas + 1) |
| Coverage back (TP5) | `fail_under = 70` en `.coveragerc`, línea + rama combinadas; medido 82,7 %; rama pura 55,2 % |
| Coverage front (TP5) | `thresholds` del 75 % en `vite.config.js` (lo subió desde 55 % en el PR #26) |
| Camino sin cubrir (TP5) | `routers/mesas.py:69`, DELETE de mesa con pedido activo o historial → test que lo cubre (PR #25) |
| PR frenado (TP5) | PR #24, abierto y en rojo |
| CD (TP6) | Continuous **Delivery** (QA automático, PROD con aprobación), no Deployment |
| Patrón (TP6) | Blue-green; rollback medido en 35 s |
| Etiquetas (TP7) | `sha-<40>` para promover; `vX.0.0` en git como nombre humano; nunca `latest` |
| DORA (TP9) | 8 deploys; lead time de ~5-6 min (peor caso 45 min, esperando la aprobación); CFR 1/8; recuperación ~15 min |

⚠️ **Inconsistencia que le pueden señalar:** el rollback del TP6 usa *Manual Deploy* en Render, pero desde el TP7 en `decisiones.md` dice que *Manual Deploy* **retrocede en silencio** a la imagen de *Settings*. Respuesta correcta hoy: el rollback es volver a desplegar la imagen anterior por el hook (`imgURL=…:sha-<commit anterior>`), o re-correr el `deploy-prod` de la corrida anterior. Practicalo.

---

## 4. Los dos momentos de la mesa

### Momento 1: el pizarrón (2-3 minutos)

Lucas tiene que poder dibujar esto de memoria, siempre en el mismo orden:

```
 CAMINO DEL CÓDIGO
  Dev ──PR──▶ GitHub (main protegida: PR + checks verdes)
                │
          GitHub Actions (runners ubuntu-latest, VMs en Azure)
   build-backend ─┐  tests + coverage (etapa test del Dockerfile)
   build-frontend ┘  si es main: push de la imagen
                │
          GHCR  ...-backend / ...-frontend : sha-<commit>
                │  deploy hook de Render + imgURL
   deploy-qa ▶ smoke ▶ integracion ▶ e2e ▶ [aprobación] ▶ deploy-prod ▶ smoke

 CAMINO DEL PEDIDO (QA y PROD son iguales)
  Navegador ─https─▶ Render: front (Nginx; /api/* → BACKEND_URL)
                        ▶ Render: api (FastAPI; DATABASE_URL, JWT_SECRET, SENTRY_DSN)
                            ▶ Neon: Postgres (una base por entorno)

 AL COSTADO
  infra/ Terraform → preprod descartable (Neon + api + front)
  Dependabot · CodeQL · push protection   |   UptimeRobot → /health · Sentry
```

**El guion:**

1. «RestoFlow: front React servido por Nginx, API FastAPI, Postgres.»
2. «Dos entornos iguales, QA y PROD: cada uno con dos servicios en Render y una base en Neon.»
3. «El navegador solo habla con el front; Nginx reenvía `/api` con `BACKEND_URL`; la API llega a la base con `DATABASE_URL`, que es una variable del servicio api en Render.»
4. «Nada se despliega a mano: todo entra por PR. CI testea y construye una sola imagen por commit, `sha-<commit>`, en GHCR.»
5. «El pipeline le dice a Render qué imagen correr. QA la recibe sola; PROD recibe la misma, después de integración y e2e verdes y de mi aprobación.»
6. «Al costado: Terraform para preprod, y la seguridad y la observabilidad del TP9.»

### Momento 2: la demo del CI (en su notebook)

Abrir la **última corrida completa en verde hasta PROD**, que tiene que hacer el miércoles a la noche:

1. **El disparador:** el push a `main` del merge del PR #N. Abrir el PR: los checks que exigió la protección.
2. **El grafo:** los builds corren en paralelo (no dependen entre sí); el resto va encadenado por `needs:`.
3. **Build:** la etapa `test` del Dockerfile → pytest + coverage contra el umbral → login a GHCR → push de `sha-<commit>`. Mostrar el resumen de coverage.
4. **deploy-qa:** el hook con `imgURL`; el smoke espera **este SHA** en `/health` y prueba API, base y front.
5. **integracion y e2e:** la API sin navegador; después Chromium contra el front. Si falla cualquiera, PROD ni pide aprobación. Mostrar los artefactos `playwright-report-*`.
6. **deploy-prod:** el required reviewer (*Waiting* → aprobado), la **misma imagen** sin reconstruir y el smoke.
7. **Cierre:** el `/health` de PROD devuelve el mismo SHA que el run. «Eso prueba que PROD corre lo que se verificó.»

---

## 5. Las cinco preguntas donde perdió puntos en P2 (sacó 8)

Prioridad máxima: entrenalas hasta que salgan sin pausa.

1. **«¿Cómo se conecta el front con el back, y el back con la base?»** En P2 abrió `database.py` como si fuera la conexión front→back, y después el servicio de Render equivocado. **Respuesta:** los tres saltos de la sección 3. Mostrar `default.conf.template` (`BACKEND_URL`), `config.py` (`DATABASE_URL`) y Render → **api-qa** → *Environment*, al primer intento.
2. **«Querés probar una funcionalidad nueva contra una base: ¿cuál usás y cómo te conectás?»** Se trabó. **Respuesta:** nunca la de QA ni la de PROD. Una descartable: el Postgres de `docker compose` (servicio `db`) o un preprod con `terraform apply`, que crea un proyecto Neon aparte, y `destroy` al terminar. Se conecta **cambiando la cadena de conexión por variable de entorno**: `DATABASE_URL` = usuario + password + host + puerto + base. No se toca el código.
3. **«¿Dónde corren los unit tests?»** Lo corrigieron. **Respuesta:** en `build-backend` y `build-frontend` (etapa `target: test`), en cada PR y cada push a `main`. **No** en `deploy-qa`, que tiene `needs` de los builds. La etapa de test no viaja a la imagen final.
4. **«E2E: ¿contra qué, en qué máquina y con qué SO?»** **Respuesta:** contra QA desplegado, con Playwright y Chromium, en un **runner hospedado por GitHub** (una VM efímera por job, que corre en **Azure**), definido por `runs-on: ubuntu-latest`. Windows: `runs-on: windows-latest`. Otra opción: un self-hosted runner.
5. **«Terraform: ¿qué es y cómo se conecta con el resto?»** **Respuesta:** IaC declarativa. `plan` compara el código con el state y la realidad; `apply` aplica las diferencias, y aplicar dos veces da «No changes». Neon → `DATABASE_URL` de la api → `BACKEND_URL` del front con `api.url`; la imagen por `image_url` + `tag`. Las referencias definen el orden (el destroy va al revés). El state no va en el repo porque tiene secretos.

---

## 6. Banco de preguntas por TP (las de la cátedra, para practicar)

Para cada una, Lucas tiene que **mostrar en su repo** y explicar el **concepto**, el **porqué** y el **cómo**. Las preguntas completas están en `trabajos/0X-*.md` (sección «Defensa Oral Obligatoria») y en los PDF de defensa.

- **TP1 Git:** por qué proteger `main`; qué es una rama para Git; por qué el merge no aparecía local hasta el `pull`; el conflicto; qué buscarías en un code review; semver del tag.
- **TP2 Docker:** imagen vs contenedor; `CMD` vs `ENTRYPOINT`; por qué multi-stage; qué pasa con los datos con `down` y con `down -v`; qué es `db` en la connection string; por qué no alcanza `depends_on` sin healthcheck; por qué `.env` no está en el repo y dónde viven los secretos en el pipeline. En vivo: clonar en una carpeta limpia y levantar con `cp .env.example .env` + `docker compose up -d`.
- **TP3 Planificación:** épica, historia y tarea (mostrar las tres); un criterio de aceptación verificable; historia vs tarea disfrazada; trazabilidad tarea → PR → commit → historia → épica; sprint de 2 semanas y WIP 2 (qué pasa si sube a 10); bug vs trabajo faltante.
- **TP4 CI:** qué es CI; CI sin pipeline y pipeline sin CI; triggers `push` vs `pull_request`; por qué jobs en paralelo y qué no comparten; qué produce el pipeline y dónde queda; el cache y qué pasa si desaparece; por qué construir con el Dockerfile; el PR bloqueado; `strict: true`; qué sobrevive si migra a Azure.
- **TP5 Testing:** pirámide; AAA en un test suyo; mock vs stub (mostrar su mock); line vs branch coverage; un test que sube el coverage sin verificar nada; por qué umbral 70/75; qué es un quality gate; PR #24 («compilaba y los tests pasaban: ¿por qué no se podía mergear?»); análisis estático vs tests; qué no detecta ningún guardián automático y qué sí podría revisar un agente de IA.
- **TP6 CD:** de qué commit salió la imagen publicada; los **tres** controles que garantizan que lo publicado pasó la verificación; CI vs Delivery vs Deployment; qué da un environment de GitHub (tres cosas); por qué QA es automático y PROD no; secrets por environment; smoke con reintento; el rechazo documentado; blue-green vs canary; deploy ≠ release (feature flags); PROD roto tras un deploy aprobado, paso a paso, y su métrica DORA; qué sobrevive si Render desaparece.
- **TP7 Contenedores + e2e:** build once, deploy many; `sha-<commit>` vs `v7.0.0`; por qué no `latest`; cómo sabe qué imagen corre QA sin entrar al panel (`/health`); quién escribe en el registry (`GITHUB_TOKEN`, `packages: write`); qué contestaría el hook con el commit corto; qué ve la integración que no ven el unit ni la e2e; la corrida con integración verde y e2e roja (commit `141c8be`); e2e contra QA y no contra localhost; flaky; base compartida entre suites; sobre qué commit puso el tag.
- **TP8 IaC:** entornos clickeados vs escritos; leer el plan y qué es `(known after apply)`; aplicar dos veces; de dónde salen `DATABASE_URL` y `BACKEND_URL`; dónde vive el state y por qué no va al repo; quién decide el orden del destroy; drift; cuántos servicios gratuitos hay y qué tiene que ver con el `destroy`. **En vivo:** `apply` de preprod → verificar → `destroy`, llegando con preprod destruido.
- **TP9 DevSecOps:** shift-left; por qué las dependencias son la mayor parte del código; qué hace Dependabot y qué no; por qué pudo mergear ese PR con confianza; push protection y qué secreto no detecta; CodeQL vs tests; por qué el monitor es externo y cuánto tardó; qué hace útil a una alerta y por qué se pausa; qué dice Sentry que el monitor no; la operación más lenta; por qué el DSN público no es problema; postmortem sin culpables.

---

## 7. Cómo aprende Lucas (de su análisis del final de Economía, donde sacó 9)

- **Aprende cuando le preguntan y lo corrigen, no leyendo.** Después de una corrección, la repregunta salió mejor en 22 de 30 casos, y reparar una mesa le sumó 1,3 puntos en promedio. **Cada sesión arranca con preguntas, no con lectura.** Si necesita leer algo, que sea un archivo de su repo para contestar una pregunta concreta.
- **Sus errores casi nunca son "no sabía".** Son tres tipos: (1) **omisiones**, partes de la consigna que no dijo (61 % de los errores de pizarrón); (2) **confusiones** entre dos conceptos parecidos; (3) **definiciones vagas** que quedaron "corridas una palabra". Una definición casi correcta **cuenta como error**: después se fija mal y se repite.
- **Su fuerte:** razonar con casos concretos y corregirse rápido. El porqué se le destraba con un ejemplo concreto. En esta materia, el ejemplo es **su propio repo**.
- **Su riesgo:** armar material en vez de practicar, y llegar tarde al formato real. **No se arman resúmenes nuevos.** Esta guía, el registro de errores y la tabla de pares son todo el material.
- **Cuando discute una corrección,** a veces tiene razón y a veces está justificando lo que no dijo («lo digo si me preguntan»). En la mesa, lo que no se dijo no cuenta.

### Orden para responder cualquier pregunta (usarlo siempre)

1. **Contar las partes** de la pregunta en voz alta («son dos cosas: dónde y por qué»).
2. **Definir** el concepto con precisión.
3. **El porqué:** qué problema resuelve o qué pasaría sin eso.
4. **El ejemplo en su repo:** abrir el archivo, la línea, el run o el PR.
5. **Relacionarlo** con otro TP si suma (por ejemplo, el TP5 frena el merge, y por eso el TP6 puede publicar solo en verde).
6. **Verificar** que contestó todas las partes que contó en el paso 1.

### Reglas de tiempo y energía

- **Bloques de 60 minutos con pausas de 15.** Un simulacro completo con reparación es una tarea de 60 a 90 minutos.
- **Calcular cada bloque con 1,5 veces lo que parece** que lleva. Después de una pausa larga, sumar 15 minutos para volver a arrancar.
- **Pausas largas con movimiento** (ejercicio o el perro), dos veces por día.
- **Nada de simulacros después de las 0:00.** De noche, solo el repaso de errores. **Después de la 1, a dormir.**
- **Reparación inmediata:** cada simulacro termina repasando lo que falló, apenas termina, y cargándolo en el registro.
- **Tildar cada bloque al terminarlo** en `ERRORES_FINAL.md` (sección «Bloques hechos»), con inicio y fin reales.

---

## 8. Pares que se confunden (tabla viva)

Sus errores repetidos fueron casi todos de este tipo. Cada vez que mezcle dos conceptos, **agregá una fila**. Repasala en frío: tapá la columna derecha y que diga la diferencia.

| Uno | El otro | La diferencia, en una línea |
|---|---|---|
| Front → back (`BACKEND_URL`, Nginx) | Back → base (`DATABASE_URL`, api en Render) | El front nunca conoce la base; solo la API tiene sus credenciales. **(Error de P2)** |
| Servicio **front** en Render | Servicio **api** en Render | `DATABASE_URL` vive en la **api**. **(Error de P2)** |
| Unit tests en los jobs de build | Tests en `deploy-qa` | Los unit tests corren en `build-*` (etapa `test`); `deploy-qa` no testea, solo depende de los builds y hace el smoke. **(Error de P2)** |
| "Me conecto por el puerto" | La cadena de conexión | Se cambia `DATABASE_URL` completa (usuario, password, host, puerto, base) por variable de entorno. **(Error de P2)** |
| Runner de GitHub | Tu máquina | `ubuntu-latest` = VM efímera de GitHub, en Azure; `self-hosted` = tu máquina. **(Error de P2)** |
| Continuous Delivery | Continuous Deployment | Delivery: PROD con aprobación humana (lo suyo). Deployment: sin aprobación. |
| `sha-<commit>` | Tag `vX.0.0` | `sha` identifica la imagen exacta y se promueve; el tag de git es el nombre humano de un commit. |
| Smoke test | e2e | Smoke: ¿está vivo y corre este SHA? e2e: ¿funciona un flujo de usuario con navegador? |
| Integración | e2e | Integración: la API de QA sin navegador. e2e: el front con Chromium. |
| Imagen | Contenedor | Imagen: plantilla inmutable. Contenedor: una instancia corriendo. |
| `CMD` | `ENTRYPOINT` | `ENTRYPOINT` fija el ejecutable; `CMD` da argumentos por defecto que se pisan con `docker run`. |
| `depends_on` | healthcheck | `depends_on` solo ordena el arranque; con `condition: service_healthy` espera a que la base acepte conexiones. |
| Trigger `push` | Trigger `pull_request` | PR: verifica antes del merge. Push a `main`: publica y despliega. |
| Mock | Stub | Stub: devuelve datos fijos. Mock: además verifica cómo lo llamaron. **(Error del 07/12, repetido: definió mock como «usa una base de datos o datos preestablecidos»)** |
| Mock / stub | Fake | Fake: implementación real pero simplificada (SQLite en `conftest.py` L3 en vez de Postgres). Mock y stub no implementan nada: el stub responde fijo, el mock verifica la llamada. **(Error del 07/12)** |
| `vi.fn()` / `Mock()` (la herramienta) | Mock (el rol) | La herramienta no decide el rol: `vi.fn().mockResolvedValue(...)` sin verificar la llamada se usa de **stub**; con `toHaveBeenCalledOnce()` es **mock**. |
| Line coverage | Branch coverage | Branch mide si se recorrieron los dos caminos de cada `if`; line puede dar 100 % con una rama sin probar. |
| Blue-green | Canary | Blue-green: dos entornos y se cambia todo de golpe. Canary: un % del tráfico a la versión nueva, midiendo errores. |
| Deploy | Release | Deploy: el código está en PROD. Release: el usuario lo ve (feature flags). |
| Historia | Tarea | Historia: valor para el usuario que la recibe. Tarea: trabajo técnico para cumplirla. |
| Código Terraform | State | El código es lo deseado; el state es lo que Terraform cree que existe (tiene secretos, no va al repo). |
| *Manual Deploy* en Render | Deploy por hook con `imgURL` | *Manual Deploy* vuelve a la imagen de *Settings* (retrocede en silencio); el rollback es el hook con la imagen anterior. |
| Monitor (UptimeRobot) | Sentry | El monitor ve si responde `/health`; Sentry ve errores y lentitud dentro de la app. |
| `if: github.ref == 'refs/heads/main'` (dónde corre) | `needs` + protección de `main` (resultado verde) | El `if` mira el contexto (PR o push a main), no si los tests pasaron. Un PR verde igual no despliega. **(Error del 06/12, repetido)** |
| Render (descarga y arranca la imagen del tag) | El pipeline (compara el `sha` de `/health` con `github.sha`) | Render obedece, el pipeline manda y verifica. El smoke es un step del job `deploy-qa`/`deploy-prod`, no algo de Render. **(Error del 07/12, repetido)** |
| Código en `main` | Imagen `sha-<commit>` publicada | El merge pone el código en main; la imagen solo existe si el build del push terminó bien. Si ese build falla, hay código en main sin imagen y QA sigue con la anterior. **(Error del 07/12)** |
| Build del PR (verifica, no publica) | Build del push a `main` (publica y despliega) | El mismo build corre dos veces con el merge en el medio; el verde del PR solo habilita el botón de merge. **(Error del 07/12, repetido)** |
| Dependabot (detecta lo ya reportado) | Detectar una librería maliciosa nueva | Dependabot compara contra una base de vulnerabilidades **ya reportadas**; una versión maliciosa que nadie reportó no figura y hasta puede llegar como PR de actualización normal. Ninguna de las tres herramientas la detecta. **(Error del 07/12, repetido)** |
| Smoke test (pipeline, `ci.yml` L186-218) | UptimeRobot (monitor externo) | El smoke es un step que corre solo en cada deploy y compara el `sha`. UptimeRobot hace `HEAD` a `/health` todo el tiempo y solo ve 200 o 503. El `SELECT 1` lo hace el **backend** (`health.py` L14), ninguno de los dos. **(Error del 07/12, repetido dos veces)** |
| Token JWT | `JWT_SECRET` | El token (`eyJ...`) es lo que recibe el usuario, con formato fijo. El `JWT_SECRET` es la clave con la que el backend lo firma: una cadena arbitraria sin patrón, que push protection no detecta de forma confiable. **(Error del 07/12)** |
| Push protection | CodeQL / Dependabot | Push protection: bloquea secretos con patrón conocido en el `git push`. CodeQL: analiza mi código. Dependabot: mira mis dependencias. Solo la primera sirve para un secreto filtrado. **(Error del 07/12)** |
| `push:` condicional del build (L77, publica) | Smoke test (L203, verifica el SHA) | L77 decide **si se publica** (solo push a main); el smoke, ya en `deploy-qa`, compara el `sha` de `/health` contra `GITHUB_SHA`. Ninguna línea del build «verifica que sea el commit correcto». **(Error del 08/12)** |
| Datos que sobreviven a `down` (volumen `db_data`) | Variables `POSTGRES_*` | El volumen guarda los datos; las variables solo crean la base la primera vez. `down` conserva el volumen; `down -v` lo borra. **(Error del 08/12)** |
| Host `db` (nombre del servicio en compose) | `localhost` / servicio externo | `db` lo resuelve el DNS interno de Docker al contenedor de Postgres; `localhost` dentro del back es el propio back. **(Error del 08/12)** |
| Runner (`ubuntu-latest`, la máquina) | Chromium (el navegador) | El runner es la VM efímera de GitHub donde corre el job; Chromium se instala adentro (L275) para que Playwright maneje el front de QA. **(Error del 08/12)** |
| Job `deploy-prod` en *Waiting* | «El entorno» o «las imágenes» en espera | Espera **el job**, por el required reviewer del environment `production` (L296). Aprobado, hace el hook con la misma imagen y después el smoke. **(Error del 08/12)** |
| Lo que protege `needs: e2e` (PROD) | Lo que queda corriendo en QA | Si el e2e falla, PROD sigue con la versión anterior, pero QA ya tiene el commit nuevo (`deploy-qa` terminó antes). El gate protege PROD, no QA. **(Error del 06/12)** |

---

## 9. Registro de errores (`ERRORES_FINAL.md`)

Va al lado de esta guía. **Claude Code lo crea en la primera sesión y lo actualiza después de cada respuesta**, sin que Lucas lo pida.

```markdown
# Errores — final Ingeniería del Software 3

| Fecha | TP | Pregunta | Qué dije | Versión correcta | Tipo | REPETIDO |
|---|---|---|---|---|---|---|

## Bloques hechos
| Fecha | Bloque | Inicio real | Fin real | Nota | Energía (1-5) | Hecho |
|---|---|---|---|---|---|---|
```

- **Tipo:** omisión · confusión · vaga · no sabía · no lo encontró en el repo.
- **REPETIDO:** marcar «SÍ» si el mismo error (o el mismo par confundido) ya estaba en el registro. **Los REPETIDO se preguntan primero en cada sesión.**
- **Cargar de entrada las 5 preguntas de P2** (sección 5) como errores ya cometidos, con fecha de P2.
- Si el error es una confusión entre dos conceptos, **sumar la fila a la tabla de pares** (sección 8).

---

## 10. Plan para lo que queda (hoy es domingo 6/12)

Bloques de 60 min con pausas de 15. Calculado con el ×1,5. Mañana desde las 10:30, corte del día a las 23:00.

| Día | Qué |
|---|---|
| **Dom 6 (noche)** | Verificar que esté todo vivo: `curl` a los 4 `/health` y fronts, `terraform plan` en `infra/`, PRs de Dependabot abiertos y un PR trivial para ver el pipeline. Si algo no levanta, decidir esa misma noche entre arreglarlo o pasar al fallback. Crear `ERRORES_FINAL.md` con las 5 preguntas de P2 cargadas. |
| **Lun 7** | Arreglos. **Primer simulacro corto ya a la mañana** (pizarrón + demo del CI), con reparación. Después, preguntas de los TPs 1-4 y las 5 de P2. Noche: solo repaso de errores. |
| **Mar 8** | Preguntas de los TPs 5-7. Repetir el error en Sentry y la caída en el monitor (y pausarlo). `terraform apply` → verificar → `destroy` cronometrado. **Segundo simulacro** a la tarde, con reparación. |
| **Mié 9** | **Simulacro completo de mesa a la mañana** (pizarrón + demo + una validación en vivo + 10 preguntas al azar), con reparación. TPs 8-9. A la tarde, **pasada en frío de todas las filas REPETIDO** y de la tabla de pares. A la noche: **una corrida completa en verde hasta PROD** y el `plan` probado. Nada nuevo. Dormir antes de la 1. |
| **Jue 10** | Mañana liviana: pizarrón y guion de la demo una vez, y los REPETIDO en frío. **13:20:** `curl` a QA y PROD para despertarlos, y abrir todo: Actions, PRs, Deployments, Releases, Security, `decisiones.md`, QA, PROD, Render, Sentry, monitor, el Project y una terminal en `infra/` con las credenciales cargadas. Cargador. **14:00, mesa.** |

---

## 11. Cómo tenés que entrenarlo (instrucciones para Claude Code)

- **Hablale en español rioplatense (voseo), corto y directo.**
- **Modo por defecto: profesor de la mesa.** Hacé **una pregunta por vez** con el formato «mostrame X → ¿para qué está? → repregunta». Esperá su respuesta antes de seguir. No le des la respuesta antes de que lo intente.
- **Exigí que muestre:** que abra el archivo o la línea concreta del repo (por ejemplo, «abrí `ci.yml` y decime en qué línea»). Si contesta solo el concepto, repreguntá «¿y dónde está eso en tu código?».
- **Corregí con la escala de la cátedra:** 0 = ni lo muestra ni lo explica; 1 = lo muestra pero no contesta; 2 = lo muestra y contesta. Después de cada respuesta, dale la nota (0/1/2), lo que faltó y la respuesta modelo en 2-4 líneas, verificada contra su repo.
- **Siempre la versión de nota 10.** Después de cada respuesta de Lucas, sin importar la nota, dale **la respuesta modelo completa como la diría para sacar 10**: siguiendo el orden de la sección 7 (partes → definición → porqué → ejemplo en el repo con archivo y línea → relación con otro TP → verificación), en primera persona y en voz alta, lista para que la repita. Verificada contra su repo.
- **Verificá contra el repo, no de memoria.** Antes de afirmar algo sobre su proyecto, leé el archivo. Si su `decisiones.md` y su código se contradicen, señalalo: es justo lo que pregunta el profe.
- **Priorizá:** primero las 5 preguntas de P2, después TP6 y TP7 (lo más pesado de P2), TP2 y TP4 (lo más pesado de P1) y por último el resto.
- **Drill primero, siempre.** Cada sesión arranca con las filas REPETIDO de `ERRORES_FINAL.md`, después con preguntas nuevas. No le des material para leer antes de preguntarle.
- **Exigí el orden de respuesta** de la sección 7 (partes → definición → porqué → ejemplo en el repo → relación → verificación). Si se saltea un paso, marcalo. Si dejó partes sin decir, la nota máxima es 1.
- **Sé estricto con las definiciones:** una definición casi correcta es error. Señalá la palabra corrida y pedí que la repita bien.
- **Actualizá `ERRORES_FINAL.md` después de cada respuesta con nota 0 o 1**, con tipo y REPETIDO, sin esperar a que te lo pida. Si fue una confusión, sumá la fila a la tabla de pares (sección 8) de esta guía. Tildá cada bloque terminado en «Bloques hechos».
- **Si discute una corrección,** escuchalo: si tiene razón, corregí la nota. Si está justificando algo que no dijo, decíselo: en la mesa lo que no se dice no cuenta.
- **Simulacro:** si Lucas dice «simulacro», hacé una mesa completa: pizarrón (que te lo narre), demo del CI paso a paso, una validación en vivo y 5 preguntas al azar, sin ayudas. Al final, nota estimada y **reparación inmediata**: repasá cada falla y cargala en el registro. **Después de las 0:00 no hagas simulacros:** ofrecé repasar errores y recordale que corte antes de la 1.
- **Cuidá el tiempo:** bloques de 60 min con pausa de 15. Si un bloque se estira más de 1,5 veces, avisale y proponé cortar o reacomodar el plan del día.
- **No armes resúmenes nuevos** aunque te los pida: ofrecé un simulacro en su lugar.
- **Lo que le pueden pedir que haga en vivo, practicalo en serio** con él en la terminal: el cambio chico por PR, romper un test, aprobar PROD y `terraform plan`. Cronometralo.
- **No hagas commits ni pushes en su repo** si no te lo pide. Cualquier cambio que haga ahora tiene que poder defenderlo y tiene que quedar contado en `decisiones.md`.
- **Recordale el uso de IA:** todo lo que declaró como asistido por IA tiene que poder explicarlo sin ayuda, porque en la mesa no hay IA.
