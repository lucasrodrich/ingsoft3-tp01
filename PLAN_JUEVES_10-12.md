# Plan del jueves 10/12 (final 14:00): sesión de la mañana

> **Instrucción para Claude Code (obligatoria):** lo PRIMERO que hacés al abrir la sesión del jueves es explicarle a Lucas (en masculino, paso a paso, una parte por vez) todo lo de este archivo, en el orden de la sección 1. No empieces por otra cosa ni esperes que él lo pida. Después seguí con el simulacro corto. Si algo del código cambió, verificá contra el archivo antes de afirmarlo.

Lucas pidió (miércoles 9/12 por la noche) que la mañana del final arranque así:

## 1. Orden de la sesión

1. **Pipeline completo de principio a fin**, con cada pieza ubicada en `ci.yml` (sección 2).
2. **Terraform en vivo:** `init` → `plan` → `apply` → `destroy` (sección 5).
3. **Sentry:** recordar cómo se usa (sección 6).
4. **Flujo de PR hasta *Waiting*:** los comandos, jobs en verde, y el punto donde `deploy-prod` espera el botón (sección 7).
5. **Dobles de test:** stub vs mock vs fake (sección 8).
6. **Las tres respuestas perfectas** que le fallaron en defensas (secciones 3, 4 y 5):
   - Conexión front ↔ back ↔ base, en Render y en el código (sección 3).
   - Dockerfile vs docker-compose (sección 4).
   - «Quiero probar una funcionalidad chica»: preprod con Terraform y de dónde sale la base (sección 5).

Recordatorio: el repo está congelado hasta la defensa. Terraform `apply` crea recursos reales en Neon y Render (free tier) y se destruyen con `destroy`; no se toca el código del repo. No pushear nada ni correr el pipeline sin que Lucas lo decida.

---

## 2. El pipeline completo, con ubicación en `.github/workflows/ci.yml`

**Disparador (L3-7):** `pull_request` y `push`, ambos sobre `main`. En un PR se **verifica**; en el push a `main` (el merge) se **verifica, publica y despliega**.

| Job | Líneas | Qué hace | Detalle que se pregunta |
|---|---|---|---|
| `build-backend` | L10-89 | Construye la etapa `test` del Dockerfile (L27-36), corre pytest con coverage (L38-43), resume en el run (L45-53), sube el artifact `coverage-report-backend` (L55-63). Si es push: login a GHCR (L65-71) y construye/publica `ghcr.io/<repo>-backend:sha-<commit>` (L73-89). | `target: test` (L31): la etapa de test **no viaja** a la imagen final. `push:` de L77 es true solo en push a main. `build-args: GIT_SHA` (L83) mete el commit dentro de la imagen para que `/health` lo devuelva. |
| `build-frontend` | L91-160 | Igual con vitest/coverage y la imagen `-frontend:sha-<commit>`. | Corre **en paralelo** con el backend: no tienen `needs` entre sí. |
| `deploy-qa` | L162-218 | `needs: [build-backend, build-frontend]` (L165), `if` main (L166), `environment: qa` (L167). Paso 1 (L173-181): `curl` al **deploy hook** de Render con `imgURL` = la imagen de este commit. Paso 2 (L186-218): smoke con 30 reintentos cada 20 s. | Los hooks son **secrets** (`RENDER_HOOK_API_QA`, L175-176); las URLs son **variables** del environment (`vars.QA_API_URL`, L189-190). El smoke espera que `/health` devuelva **este SHA** (L201-203), después registra, loguea y lee `/api/categorias` (L206-213): prueba API + base + front. |
| `integracion` | L222-253 | `needs: deploy-qa` (L226). Playwright **sin navegador** contra la API de QA: `e2e/api.spec.js` (L244). Sube `playwright-report-integracion`. | No instala Chromium (L238). Es el escalón del medio de la pirámide. |
| `e2e` | L256-289 | `needs: integracion` (L260). Instala **Chromium** (L275) y corre `e2e/mesas.spec.js` contra el **front de QA** (L281). Sube `playwright-report-e2e`. | Corre en el runner `ubuntu-latest` (L257): una VM efímera de GitHub, en Azure. Para Windows: `runs-on: windows-latest`. `timeout-minutes: 20` (L263). |
| `deploy-prod` | L291-341 | `needs: e2e` (L294) = **el gate**. `environment: production` (L296) con **required reviewer** → el job queda en *Waiting* hasta que aprobás. `concurrency` (L299-301): nunca dos deploys a PROD a la vez. Paso 1 (L305-313): mismo hook, **misma imagen** `sha-<commit>`. Paso 2 (L317-341): smoke contra PROD con su propio usuario de prueba. | **Build once, deploy many:** no reconstruye nada. `cancel-in-progress: false` (L301): un deploy en curso no se corta. |

**Qué pasa entre un job y otro:** el único canal es el **registry (GHCR)** y las llamadas HTTP. Los jobs no comparten disco ni procesos (cada uno es una VM nueva). `needs` solo ordena: si el anterior falla, el siguiente no corre. El tag `sha-<commit>` es lo que une todo.

**Dónde corre qué:**
- Unit tests: `build-backend` y `build-frontend` (etapa `test` del Dockerfile), en cada PR y en cada push. **No** en `deploy-qa`.
- Integración y e2e: contra **QA desplegado** (no contra una base local).
- Smoke: dentro de `deploy-qa` y de `deploy-prod`, con `curl`.

**El cierre que prueba todo:** el `/health` de PROD devuelve el mismo SHA que el run → PROD corre exactamente lo que se verificó.

---

## 3. RESPUESTA PERFECTA 1: cómo se conectan front, back y base (en Render y en el código)

**Frase de apertura:** «El navegador solo habla con el front. El front (Nginx) reenvía lo que empieza con `/api` a la API usando `BACKEND_URL`. La API llega a la base usando `DATABASE_URL`. Las dos son variables de entorno del servicio, así que el mismo código y la misma imagen sirven para QA y PROD: lo único que cambia es el valor de la variable.»

```
Navegador ─https─▶ Render: restoflow-front-<env>  (Nginx)
                       │  location /api/ → proxy_pass $backend_api   ← BACKEND_URL
                       ▼
                   Render: restoflow-api-<env>    (FastAPI/uvicorn :8080)
                       │  create_engine(settings.database_url)       ← DATABASE_URL
                       ▼
                   Neon: Postgres (una base por entorno: app_qa / app_prod)
```

### Salto 1: navegador → front → API (`BACKEND_URL`)
- **Código:** [frontend/default.conf.template](frontend/default.conf.template)
  - L11 `set $backend_api ${BACKEND_URL};` toma la variable.
  - L13-14 `location /api/ { proxy_pass $backend_api; ... }` reenvía todo lo que empiece con `/api/`.
  - L10 `resolver ${DNS_RESOLVER}`: quién resuelve el nombre. En compose es el DNS interno de Docker (`127.0.0.11`); en Render es un DNS público (`8.8.8.8`).
  - L22-25 `location = /health` también pasa a la API.
  - L27-29 `location /` sirve el React compilado (`try_files ... /index.html`).
- **Dockerfile del front** ([frontend/Dockerfile:15-18](frontend/Dockerfile#L15-L18)): copia el template a `/etc/nginx/templates/`. La imagen de Nginx reemplaza `${...}` con las variables de entorno **al arrancar el contenedor**, no al construir. Los valores por defecto (`BACKEND_URL=http://backend:8080`, `DNS_RESOLVER=127.0.0.11`) son los del compose.
- **Por qué importa:** la imagen se construye una sola vez y no sabe a qué API apunta. Eso lo decide la variable en cada servicio.

### Salto 2: API → base (`DATABASE_URL`)
- **Código:** [backend/app/config.py:20-27](backend/app/config.py#L20-L27): si existe `DATABASE_URL`, la usa tal cual. Si no, arma `postgresql+psycopg://user:pass@host:port/name` con `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` y `DB_NAME` (esto es lo que usa docker compose).
- [backend/app/database.py:11](backend/app/database.py#L11): `create_engine(settings.database_url, ...)`. Ahí se abre la conexión. **`database.py` es solo la segunda conexión (API → base), nunca la de front → back.** (Ese fue el error de P2.)
- **Tests:** [backend/tests/conftest.py:3](backend/tests/conftest.py#L3) fuerza `sqlite:///./restaurant_test.db`, por eso los unit/integración locales no tocan Postgres.

### En Render (lo que hay que mostrar, en este orden)
1. Dashboard → servicio **`restoflow-front-<qa|prod>`** → *Environment*: `BACKEND_URL` = URL pública de la **api del mismo entorno** (`https://restoflow-api-<env>.onrender.com`) y `DNS_RESOLVER = 8.8.8.8`.
2. Dashboard → servicio **`restoflow-api-<qa|prod>`** → *Environment*: `DATABASE_URL` (cadena de **Neon** de ese entorno), `JWT_SECRET`, y en PROD `SENTRY_DSN`.
3. Neon → proyecto → la base del entorno (`app_qa` / `app_prod`).
4. Error clásico a evitar: abrir `restoflow-front` cuando se pide la `DATABASE_URL`, o `database.py` cuando se pide la conexión del front. La regla: **front = `BACKEND_URL`; api = `DATABASE_URL`**.

### En local (docker compose)
- [docker-compose.yml](docker-compose.yml): el backend recibe `DB_HOST: db` (L21): `db` es el **nombre del servicio** y Docker lo resuelve por su DNS interno. El front usa el default `BACKEND_URL=http://backend:8080`. Por eso en compose no hace falta `DATABASE_URL`.

**Cierre:** «Misma imagen, distinta configuración: así QA y PROD son idénticos salvo por dos variables, y por eso lo que probé en QA es lo que va a PROD.»

---

## 4. RESPUESTA PERFECTA 2: Dockerfile vs docker-compose (error de la defensa N°1)

**Frase de apertura:** «El Dockerfile es la receta para construir **una imagen** (un servicio). El docker-compose es la orquesta que levanta **varios contenedores juntos**, los conecta y les pasa configuración. El Dockerfile responde "¿cómo se fabrica esto?" y el compose responde "¿cómo corre todo junto?".»

| | **Dockerfile** | **docker-compose.yml** |
|---|---|---|
| Qué describe | Cómo construir **una** imagen | Cómo correr **varios** servicios juntos |
| Produce | Una imagen | Contenedores, red y volúmenes |
| Cuándo actúa | **Build** | **Run** |
| Dónde está en tu repo | `backend/Dockerfile`, `frontend/Dockerfile` | `docker-compose.yml` (y `docker-compose.registry.yml`) |
| Comando | `docker build` | `docker compose up` |

### Partes del `backend/Dockerfile` ([backend/Dockerfile](backend/Dockerfile))
- **Multi-stage con 3 etapas.** Mostrar:
  - L1-5 `build`: instala dependencias en `/install`.
  - L7-17 `test`: agrega pytest, tu código, los tests y `.coveragerc`. Su `ENTRYPOINT` (L15) corre pytest con coverage. **No viaja a producción**: el pipeline la construye con `target: test`.
  - L19-30 final (runtime): copia solo lo instalado y el código (L23-24). Sin pytest ni tests → imagen más chica y con menos superficie de ataque.
- `FROM` (imagen base), `WORKDIR`, `COPY` (se copia primero `requirements.txt` para aprovechar el cache de capas), `RUN` (se ejecuta al **construir**), `ENV`, `ARG GIT_SHA` (L27-28, lo pasa el pipeline), `EXPOSE 8080` (documenta el puerto; no lo publica), `CMD` (L30, qué corre al **iniciar**).
- **`CMD` vs `ENTRYPOINT`:** el ENTRYPOINT es el ejecutable fijo (en `test`, pytest); el CMD es el comando por defecto y se puede reemplazar al hacer `docker run`.
- **Frontend** ([frontend/Dockerfile](frontend/Dockerfile)): etapa `build` (node, `npm ci`, `npm run build`), etapa `test` (L11, `FROM build AS test`), y runtime con **Nginx** (L14) que copia el `dist` compilado y el template. Incluye `HEALTHCHECK` (L20).

### Partes del `docker-compose.yml` ([docker-compose.yml](docker-compose.yml))
- **`services`:** `db`, `backend`, `frontend`.
- `db` (L2-16): imagen `postgres:17-alpine` ya hecha (no la construimos), `environment` con credenciales desde `.env`, `ports 5433:5432`, `volumes: db_data` (los datos persisten), `healthcheck` con `pg_isready`.
- `backend` (L18-42): `build: ./backend` (**acá el compose usa el Dockerfile**), `environment` (`DB_HOST: db`), `ports 8080:8080`, `depends_on: db: condition: service_healthy` (espera a que la base esté **sana**, no solo arrancada), `restart`, `healthcheck`.
- `frontend` (L44-51): `build: ./frontend`, `ports 3000:80`, `depends_on` el backend sano.
- `volumes: db_data` (L53-54).
- **`docker-compose.registry.yml`:** igual, pero con `image: ghcr.io/...:v0.1.0` en vez de `build:` → baja las imágenes publicadas en vez de construirlas.

### Preguntas típicas y respuesta corta
- **¿Por qué no alcanza `depends_on` solo?** Solo ordena el arranque, no espera a que la base acepte conexiones; hace falta `healthcheck` + `condition: service_healthy`.
- **`down` vs `down -v`:** `down` borra contenedores y red, **los datos sobreviven** en el volumen `db_data`; `down -v` borra también el volumen (se pierden los datos).
- **¿Qué es `db` en la conexión?** El nombre del servicio; la red de compose lo resuelve a la IP del contenedor.
- **Imagen vs contenedor:** la imagen es la plantilla inmutable; el contenedor es una instancia en ejecución.
- **`.env` no está en el repo** (`.gitignore`): tiene credenciales. Se versiona `.env.example`. En el pipeline los secretos viven en *GitHub Secrets* y las URLs en *Variables* del environment.
- **Variables de entorno QA vs PROD:** misma imagen, distintos valores de `BACKEND_URL`, `DATABASE_URL`, `JWT_SECRET`, `SENTRY_DSN` en cada servicio de Render.
- **Cuántas imágenes:** dos (backend y frontend), cada una con tag `sha-<commit>`; QA y PROD usan **la misma**.

---

## 5. RESPUESTA PERFECTA 3: «quiero implementar una funcionalidad chica» → preprod con Terraform

**Frase de apertura:** «No pruebo contra QA ni PROD. Levanto un **preprod descartable** con Terraform: crea un proyecto Neon propio (con su base chica), arma la `DATABASE_URL` con lo que devuelve Neon, y despliega el front y la api en Render con las imágenes que ya existen. Pruebo ahí, y cuando termino hago `terraform destroy` y desaparece todo, sin tocar QA ni PROD.»

### De dónde sale la base chica y con qué datos se compone ([infra/main.tf](infra/main.tf))
| Recurso | Líneas | Qué crea |
|---|---|---|
| `neon_project.preprod` | L27-37 | Un **proyecto** Neon entero llamado `restoflow-preprod`: propio, para poder destruirlo sin rozar QA/PROD. Lleva `org_id = var.neon_org_id` (organización) y `history_retention_seconds = 21600` (6 h: el tope del plan gratuito; con el default de 86400 el primer `apply` falla). |
| `neon_role.preprod` | L39-43 | El **rol** (usuario) `app_preprod_owner`. Neon genera su password. |
| `neon_database.preprod` | L45-50 | La **base** `app_preprod`, con ese rol como dueño. |
| `random_password.jwt` | L55-58 | El secreto JWT (48 caracteres): existe solo en el state y en el servicio, no escrito en ningún archivo. |
| `locals.database_url` | L60-64 | La **cadena de conexión armada**: `postgresql+psycopg://<rol>:<password>@<host de Neon>/<base>?sslmode=require`. Nadie la copia y pega (ese era el error del TP6: un entorno apuntando a la base de otro). |
| `render_web_service.api` | L66-86 | El servicio api `restoflow-api-preprod`: corre la **imagen** `image_url` + `tag` (L73-74). Variables: `DATABASE_URL`, `JWT_SECRET`, `SERVER_HOST`, `SERVER_PORT`, `APP_TIMEZONE`. |
| `render_web_service.front` | L88-104 | El servicio front `restoflow-front-preprod`: `BACKEND_URL = render_web_service.api.url` (L101) y `DNS_RESOLVER = 8.8.8.8`. |

### Qué se conecta con qué (por referencias, no por copy-paste)
`neon_project` → `neon_role` / `neon_database` → `local.database_url` → `DATABASE_URL` de la api → `api.url` → `BACKEND_URL` del front. Terraform deduce el **orden** por estas referencias (el `destroy` va al revés).

### Qué imagen corre
[infra/variables.tf](infra/variables.tf): `image_repo_api`, `image_repo_front` y `image_tag` (`sha-<40 caracteres>` de un commit ya publicado por el pipeline). Las imágenes solo se publican en push a `main` (L77 de `ci.yml`), así que para probar un cambio nuevo en preprod primero tiene que existir su `sha-<commit>` en GHCR; después se pasa ese tag con `terraform apply -var image_tag=sha-...`.

### Credenciales
Por **variables de entorno** (no en el código): `NEON_API_KEY`, `RENDER_API_KEY`, `RENDER_OWNER_ID` y `TF_VAR_neon_org_id`. El **state** (`terraform.tfstate`) guarda secretos (passwords) → está en `.gitignore` (`*.tfstate`, `.terraform/`, `*.tfvars`).

### Comandos (práctica de la mañana, en `infra/`)
```powershell
cd infra
# credenciales en el entorno de esta terminal
$env:NEON_API_KEY="..."; $env:RENDER_API_KEY="..."; $env:RENDER_OWNER_ID="..."; $env:TF_VAR_neon_org_id="..."

terraform init      # descarga los providers (neon, render, random) en .terraform/
terraform plan      # compara código vs state vs realidad; NO cambia nada
terraform apply     # crea lo que falta (pide "yes"); un segundo apply dice "No changes"
terraform output    # db_host, database, api_url, front_url
terraform destroy   # borra TODO lo de preprod (pide "yes")
```
**Cómo leer el `plan`:** `+` crear, `~` modificar, `-` destruir, `-/+` reemplazar; la última línea: `Plan: X to add, Y to change, Z to destroy`.
**IaC declarativa:** describo el estado deseado, no los pasos; Terraform calcula la diferencia. Es idempotente.

**Cierre:** «Así pruebo con una base chica, aislada y descartable, creada por código y reproducible, sin riesgo para los entornos reales.»

*(La alternativa local más barata: el Postgres del `docker compose` (servicio `db`), cambiando la cadena por variable de entorno; pero la respuesta esperada por el profe fue la de Terraform/preprod.)*

---

## 6. Sentry: cómo se usa

- **Qué es:** monitoreo de **errores** en tiempo de ejecución (excepciones con stack trace). Distinto de UptimeRobot, que mide **disponibilidad**. Un servicio puede responder 200 y tener errores internos, o estar caído sin que Sentry registre nada.
- **Backend:** [backend/app/main.py:15-19](backend/app/main.py#L15-L19): `sentry_sdk.init(dsn=os.environ.get("SENTRY_DSN",""), ...)`. Sin `SENTRY_DSN` (local, tests, QA) el SDK queda **apagado**. El DSN se carga como variable en Render → `restoflow-api-prod` → *Environment*.
- **Frontend:** [frontend/src/main.jsx:7-13](frontend/src/main.jsx#L7): `Sentry.init({...})`. El DSN del front es **público** y solo sirve para enviar eventos.
- **Para mostrarlo en vivo:** provocar un error (el endpoint de falla temporal del TP9, o un error en el front) → abrir Sentry → *Issues* → ver el evento con stack trace, entorno, release y hora.
- **Frase:** «Sentry me dice **qué falló en el código**; UptimeRobot me dice **si el servicio está vivo**.»
- La guía exige que Sentry y el monitor tengan historial de menos de 30 días; si no, repetir el error y la caída, y volver a pausar el monitor.

---

## 7. Flujo de PR hasta *Waiting* (comandos)

```powershell
git switch main; git pull
git switch -c feature/cambio-demo
# editar algo chico y visible
git add -A
git commit -m "Cambio demo"
git push -u origin feature/cambio-demo
gh pr create --fill          # abre el PR
gh pr checks --watch         # mira los checks hasta que terminan
```
1. **En el PR** corren `build-backend` y `build-frontend` (los dos checks que exige la protección de `main`). Con los dos en verde se habilita el merge (la rama debe estar al día: `strict: true`).
2. **Merge:** `gh pr merge --squash` o el botón en GitHub. Eso hace un **push a `main`** y dispara el pipeline completo.
3. **Seguir la corrida:** pestaña *Actions* → run de `CI`. Orden: builds (paralelo) → `deploy-qa` (hook + smoke) → `integracion` → `e2e` → **`deploy-prod` en *Waiting***.
4. **En *Waiting*:** el job muestra «Review deployments». Click → tildar `production` → **Approve and deploy**. Corre el hook con la misma imagen y el smoke de PROD.
5. **Verificar:** `/health` de QA y de PROD devuelven el mismo SHA que el run.
6. **Romper un test (gate):** cambiar un assert en una rama, abrir PR → `build-backend` rojo → merge bloqueado. Para el e2e: romper un assert de `frontend/e2e/mesas.spec.js` → `e2e` falla → `deploy-prod` ni pide aprobación.

---

## 8. Dobles de test: stub vs mock vs fake

| | Qué es | Qué verifica | Ejemplo |
|---|---|---|---|
| **Dummy** | Relleno para completar un parámetro; nunca se usa | Nada | pasar `None` donde no importa |
| **Stub** | Devuelve respuestas **fijas** preparadas | El **resultado** del código bajo prueba (estado) | `db.get.return_value = usuario` |
| **Mock** | Registra **cómo lo usaron** | La **interacción**: llamadas, argumentos, cuántas veces | `db_doble.get.assert_called_once_with(Usuario, 42)` |
| **Fake** | Implementación **real pero simplificada** que funciona | Comportamiento completo, más liviano | SQLite en memoria en vez de Postgres |
| **Spy** | Envuelve el objeto real y registra las llamadas | Igual que el mock, pero ejecuta lo real | — |

**En tu repo:**
- **Mock:** [backend/tests/test_unit_autenticacion_con_mock.py](backend/tests/test_unit_autenticacion_con_mock.py). L19-20 crea `db_doble = Mock()` con `.get.return_value` (esa parte actúa como stub); L30 `assert_called_once_with(Usuario, 42)` y L41 `assert_not_called()` lo convierten en **mock**: no solo miro el resultado, miro **cómo** se usó la dependencia.
- **Fake:** SQLite en `backend/tests/conftest.py:3` (`sqlite:///./restaurant_test.db`): una base real pero liviana que reemplaza a Postgres.
- **Qué se describe/usa y para qué:** se define dentro del test (Arrange), se inyecta como argumento (`db=db_doble`) y sirve para **aislar** el código de la dependencia externa (más rápido, determinista, sin red).
- **Frase de oro:** «Stub = le doy respuestas; mock = verifico cómo me llamaron; fake = una versión chica pero real.»
- **Tipos de test (pirámide):** unitario (una función, con dobles; `backend/tests/test_unit_*.py`, vitest) → integración (la API contra QA con su base real, `e2e/api.spec.js`) → e2e (navegador real, `e2e/mesas.spec.js`).

---

## 9. Lo que no hay que olvidar de la mesa

- QA y PROD **despiertos** (el free tier se duerme: abrir las URLs antes) y la última corrida verde hasta PROD.
- `infra/` lista para `plan` sin errores, con el state en la notebook.
- Pizarrón en 2-3 minutos, siempre en el mismo orden (ver sección 4 de `GUIA_FINAL_INGSOFT3.md`).
- «Si no lo podés explicar, no lo aprobás, aunque funcione». Un problema bien contado no resta.
