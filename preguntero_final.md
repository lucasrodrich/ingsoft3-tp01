# Preguntero final — RestoFlow (mocks, integración, pipeline, despliegue)

> **Origen.** Las preguntas salen del repaso de un compañero (PhotoMatch: mocks, integración, pipeline, despliegue) y las respuestas están **reescritas para RestoFlow**: FastAPI + SQLAlchemy + Postgres (Neon), React + nginx, Render, GHCR, GitHub Actions.
> **Verificado** contra el repo el 09/12/2026 (`ci.yml`, tests, Dockerfiles, `decisiones.md`). Los números de línea son de esa fecha: si tocás el archivo, se corren.
> **Qué NO sé ver:** los paneles de Render, Neon, UptimeRobot y Sentry. Lo que depende de ellos va marcado *(panel, deducido)*.

---

## 0. Diferencias clave con el proyecto del compañero (leer primero)

Es la trampa más grande: las preguntas son las mismas, **las respuestas no**. Si contestás con su vocabulario, te caés.

| Tema | PhotoMatch (compañero) | **RestoFlow (el tuyo)** |
|---|---|---|
| Backend | Node + Express + EJS | **Python 3.13 + FastAPI + SQLAlchemy** |
| Test runner | `node:test`, `c8` | **pytest + pytest-cov** (back), **vitest + coverage-v8** (front) |
| Mock | objeto escrito a mano, inyectado como 3er parámetro (`userRepo = users`) | **`unittest.mock.Mock()`** pasado como parámetro `db` de `get_current_user` (inyección de FastAPI con `Depends(get_db)`) |
| Capa de repositorio | sí (`userRepository`) | **no hay**: los routers y `jwt.py` usan la sesión de SQLAlchemy directo (`db.get(Usuario, id)`) |
| Pruebas de integración | `frontend/e2e/api.spec.js` contra `/api/clients` | **`frontend/e2e/api.spec.js`** contra `/api/mesas` (+ register/login) |
| Pipeline | 7 jobs, `publish` separado | **6 jobs**: `build-backend`, `build-frontend`, `deploy-qa`, `integracion`, `e2e`, `deploy-prod`; la publicación es **el último step de cada build**, no un job aparte |
| Dónde corren los jobs | Mac propia (`self-hosted`) + Ubuntu | **Todos en `ubuntu-latest`** (VM efímera de GitHub). **No hay runner propio** |
| Dónde se despliega | Docker Compose en su Mac, `-p photomatch-qa/prod` | **Render** (4 servicios) + **Neon** (2 bases), disparado por *deploy hook* con `imgURL` |
| Acceso externo | túneles Cloudflare | URLs públicas `https://*.onrender.com` |
| Aprobación humana | Environment `production` con reviewer | **Igual**: `environment: production` (L296) + *Required reviewers* |
| Qué se despliega | imagen por `docker-compose up` | misma imagen `sha-<commit>` de **GHCR**, que **Render descarga y ejecuta** |

**Cuatro ideas que ordenan todo** (versión RestoFlow):

1. Los mocks viven en los **unitarios**, que corren dentro de `build-backend` / `build-frontend` (en PR y en push), sin Postgres real.
2. La integración está en `frontend/e2e/api.spec.js`, **sin mocks**, contra la **API de QA ya desplegada y su base `app_qa`**.
3. El pipeline es **un solo archivo**, `.github/workflows/ci.yml`: en un PR sólo verifica; en un push a `main` publica, despliega y prueba.
4. QA y PROD son **servicios separados en Render con bases separadas en Neon**, y ejecutan **la misma imagen** `sha-<commit>`.

---

## TEMA 1 — Qué es un mock y cómo lo usan mis pruebas unitarias

### 1.1 ¿Qué es un mock?
Un objeto que **reemplaza a una dependencia real** durante un test y que, además de responder, **permite verificar cómo lo usó el código** (cuántas veces, con qué argumentos, o que no se lo usó).
En RestoFlow: `db_doble = Mock()` hace de sesión de base de datos de `get_current_user`.

### 1.2 ¿En qué se diferencia de un stub, un fake y un dato de prueba?
| Doble | Qué es | Qué verifica el test | En RestoFlow |
|---|---|---|---|
| **Dato de prueba (dummy)** | sólo datos, sin comportamiento | — | `SimpleNamespace(id=42, email=...)` (`test_unit_autenticacion_con_mock.py` L16) y los `SimpleNamespace` de `test_unit_calculo_pedido.py` |
| **Stub** | devuelve respuestas fijas | el **resultado** | `db_doble.get.return_value = ...` (L20); `global.fetch = vi.fn().mockResolvedValue(...)` en `utils.test.js` L33 y `Mesas.test.jsx` L14 |
| **Mock** | stub + expectativas sobre las llamadas | la **interacción** | `db_doble.get.assert_called_once_with(Usuario, 42)` (L30); `assert_not_called()` (L41); `toHaveBeenCalledOnce()` en `utils.test.js` L54 |
| **Fake** | implementación real pero simplificada | el resultado, con una dependencia liviana | **SQLite en lugar de Postgres** (`backend/tests/conftest.py` L2: `DATABASE_URL=sqlite:///./restaurant_test.db`) |

> ⚠️ Error ya cometido (ERRORES_FINAL): decir que "mock usa una base de datos" o que "fake es una porción de datos". **Mock = verifica interacción. Fake = implementación real simplificada.** Sólo el fake se parece a una base.

### 1.3 ¿Dónde está el mock en tu código?
`backend/tests/test_unit_autenticacion_con_mock.py`, primer test:

```python
# L16  usuario_autenticado = SimpleNamespace(id=42, email="a@example.com")   # dato de prueba
# L17  token = create_access_token(usuario_autenticado)                     # token real
# L19  db_doble = Mock()                                                    # SE CREA el doble
# L20  db_doble.get.return_value = usuario_autenticado                      # SE CONFIGURA (parte stub)
# L23  resultado = get_current_user(credentials=credenciales, db=db_doble)  # código bajo prueba
# L26  assert resultado is usuario_autenticado                              # assert del resultado
# L30  db_doble.get.assert_called_once_with(Usuario, 42)                    # verifica la INTERACCIÓN (mock)
```

### 1.4 ¿Cómo se lo pasás a la función que probás?
Por **parámetro con nombre**: `get_current_user(credentials=credenciales, db=db_doble)` (L23).

### 1.5 ¿Por qué la función acepta ese parámetro? (inyección de dependencias)
Porque `get_current_user` **recibe la sesión como parámetro** en vez de crearla ella:

```python
# backend/app/auth/jwt.py L25-40
def get_current_user(
    credentials: HTTPAuthorizationCredentials | None = Depends(bearer),
    db: Session = Depends(get_db),          # L27  ← la dependencia se inyecta
) -> Usuario:
    ...
    user = db.get(Usuario, user_id)         # L37  ← única interacción con la base
```

`Depends(get_db)` es el valor por defecto que FastAPI resuelve en producción. El test llama a la función **directamente** y pasa un `Mock` en su lugar. **No hizo falta refactorizar** (decisiones.md TP5 §3: "ya recibía la sesión por `Depends(get_db)`, era testeable de fábrica").

### 1.6 ¿Qué usa cuando la app funciona de verdad?
La sesión **real**: FastAPI evalúa `Depends(get_db)` (`backend/app/database.py` L19-24), que abre `SessionLocal()` conectada a `DATABASE_URL` (Postgres de Neon en QA/PROD). Ahí `db.get(Usuario, user_id)` ejecuta un `SELECT` de verdad.

### 1.7 ¿Usás mocks sólo para ahorrar recursos y no tocar la base?
No: son dos motivos, pero **no los principales**. Los mocks permiten:
1. **Aislar la causa del fallo**: si el test falla, el error está en `get_current_user`, no en la base ni en la red.
2. **Resultados repetibles**: el mock siempre devuelve lo mismo.
3. **Provocar casos difíciles**: usuario inexistente, sin credenciales (el 2º test prueba que **responde 401 sin consultar** la base, L33-41).
4. **Verificar la interacción**, no sólo el resultado: se buscó `Usuario` con el `id` **que venía dentro del token** (L30).
5. **Correr en CI sin infraestructura**: el job `build-backend` corre en una VM de GitHub **sin Neon ni secretos**.
6. **Velocidad**: milisegundos.

### 1.8 ¿Qué comprueba el test con el mock, además del resultado?
- 1er test: que devuelve el usuario correcto (L26) **y** que lo buscó con `Usuario` y el id 42 del token, **una sola vez** (L30).
- 2º test: con `credentials=None` lanza 401 (L40) y `db_doble.get.assert_not_called()` (L41): corta **antes** de consultar.

### 1.9 ¿Dónde están Arrange, Act y Assert?
En el 1er test, marcados por comentarios: **Arrange** L13-20 (usuario, token, credenciales, mock), **Act** L22-23, **Assert** L25-30.

### 1.10 ¿Usan alguna librería de mocks?
Sí, pero **de la librería estándar**: `unittest.mock.Mock` (Python) y `vi.fn()` de **Vitest** (JS). Además `monkeypatch` de pytest (`test_reservas_ownership_dashboard.py` L42-43, para variables de entorno). **No** usamos `pytest-mock`, Jest, Sinon, Moq ni Mockito.

### 1.11 ¿Hay otros dobles de prueba?
Sí, en el front: `utils.test.js` L46-54 usa `vi.fn()` como **mock** (`avisoDeSesionVencida` + `toHaveBeenCalledOnce()`), y L33 `global.fetch = vi.fn().mockResolvedValue(...)` como **stub**. `Mesas.test.jsx` L14 igual. En el back, SQLite como **fake** (`conftest.py`).

### 1.12 ¿Cuál es el límite de un mock?
Que puede **no parecerse a la dependencia real**. Si mañana `db.get` se comportara distinto con Postgres, el unitario seguiría verde. Por eso existen integración y e2e: el unitario prueba la **regla**; la integración prueba que **las piezas reales encajan**.

### Cómo se usa en RestoFlow (resumen)
- **Motivo:** las reglas del backend (total del pedido, transiciones de estado, solapamiento de reservas, hash de password, autenticación) se prueban en cada PR, rápido y sin base.
- **Cuándo interviene:** en cada PR **y** en cada push a `main`, dentro del job `build-backend`.
- **Umbral:** backend **70 %** (`.coveragerc` L13, `branch = True` → línea+rama combinada); frontend **75 %** (`vite.config.js` L19). Si no se alcanza, el job falla y **no se puede mergear**.
- **Límite:** no prueba SQL real, rutas HTTP desplegadas ni pantallas.

### Mostralo en el proyecto (recorrido)
1. `.github/workflows/ci.yml` L38-43, step **"Correr los tests con coverage (backend)"** (`docker run` de la etapa `test`).
2. `backend/Dockerfile` L8-17: etapa `test`, `ENTRYPOINT python -m pytest tests/ -v --cov ...`.
3. `backend/.coveragerc`: qué se mide (`source = app`, `omit` de `main/database/config/models`) y `fail_under = 70`.
4. `backend/tests/test_unit_autenticacion_con_mock.py`: L19, L20, L23, L30.
5. Código probado: `backend/app/auth/jwt.py` L25-40.
6. Contraste con la app real: `Depends(get_db)` L27 → `database.py` L19-24.

### Mostralo en vivo / en GitHub
```bash
cd backend
python -m pytest tests/test_unit_autenticacion_con_mock.py -v    # sólo los 2 tests del mock
python -m pytest tests/ -v --cov                                   # toda la suite + cobertura
```
- Prueba de que verifica interacción: en L30 cambiar `42` por `43` → **rojo**; después `git checkout`. (⚠️ el repo está congelado hasta la defensa: hacelo sólo si el profesor lo pide y revertí.)
- **Actions** → corrida de `main` → job `build-backend` → step "Correr los tests con coverage (backend)": lista de `PASSED`. Pestaña *Summary*: bloque "Coverage — backend" y artefacto `coverage-report-backend`.

### Cómo lo diría en la defensa
> "Un mock es un objeto que reemplaza a una dependencia real durante un test y permite verificar cómo se la usó. En RestoFlow, `get_current_user` recibe la sesión de base de datos como parámetro, con `Depends(get_db)` en producción. En `test_unit_autenticacion_con_mock.py` creo un `Mock()` en la línea 19, configuro qué devuelve en la 20, llamo a la función en la 23 y en la 30 verifico que buscó `Usuario` con el id 42 del token, una sola vez. Eso lo hace mock y no stub. No es sólo ahorrar recursos: aíslo la falla, tengo resultados repetibles y el test corre en GitHub sin base. Su límite es que puede no parecerse a la base real, y para eso están las pruebas de integración."

---

## TEMA 2 — Dónde están mis pruebas de integración

### 2.1 ¿Qué es una prueba de integración y en qué se diferencia?
Comprueba que **varias piezas reales** funcionan juntas: en RestoFlow, la **API FastAPI desplegada en QA**, la autenticación JWT, las validaciones y **Postgres de Neon (`app_qa`)**, sin navegador y **sin mocks**.
- vs unitario: el unitario aísla una función con un doble; la integración usa las dependencias reales.
- vs e2e: el e2e agrega un **navegador** (Chromium) que usa la interfaz como una persona.

| | Unitario | Integración | e2e |
|---|---|---|---|
| Prueba | una función aislada | API + auth + base reales | flujo de usuario en el navegador |
| Corre contra | código local con dobles | **API desplegada de QA** | **front desplegado de QA** + Chromium |
| Velocidad / fragilidad | ms / muy baja | segundos / media | decenas de s / alta |
| Job | `build-*` (PR y main) | `integracion` | `e2e` |
| Dónde | `backend/tests`, `frontend/tests` | `frontend/e2e/api.spec.js` | `frontend/e2e/mesas.spec.js` |

### 2.2 ¿Dónde están tus pruebas de integración?
`frontend/e2e/api.spec.js`, **3 tests**:

| Test | Líneas | Qué comprueba |
|---|---|---|
| alta, lectura y borrado de una mesa pasan por la base de verdad | L11-28 | POST → **201**, GET la encuentra, DELETE → **204**, GET ya no la encuentra |
| una mesa con capacidad 0 se rechaza y no se crea nada | L30-36 | **422** y el listado no cambia |
| un usuario no puede ver ni encontrar la mesa de otro | L38-55 | usuario B pide la mesa de A → **404**; A sigue viéndola (200) |

### 2.3 ¿Por qué están en la carpeta `frontend` y en una carpeta llamada `e2e`?
Porque ahí está **instalado Playwright** (`frontend/package.json` L20, `@playwright/test`) y su configuración (`frontend/playwright.config.js`, `testDir: './e2e'`). `e2e/` agrupa las **dos** suites: `api.spec.js` (integración) y `mesas.spec.js` (e2e). Que estén en `frontend/` **no** significa que prueben sólo el frontend: `api.spec.js` le habla directo a la API.

### 2.4 ¿Cómo se ejecutan?
- **Pipeline:** `npx playwright test e2e/api.spec.js` (`ci.yml` L244, step "Integración contra la API de QA").
- **Local:** `cd frontend && API_BASE_URL=<url de la API> npx playwright test e2e/api.spec.js`. Sin `API_BASE_URL`, el default es `http://localhost:8080` (`usuarios.js` L4).

### 2.5 ¿Contra qué se ejecutan y en qué máquina?
Contra **QA**: `API_BASE_URL: ${{ vars.QA_API_URL }}` (`ci.yml` L243), variable del **Environment `qa`** (por eso el job declara `environment: qa`, L228). Corren en **`ubuntu-latest`** (L223): una VM efímera de GitHub, que sale por internet a `https://restoflow-api-qa.onrender.com`. **No hay máquina propia.**

### 2.6 ¿Cuándo se ejecutan?
**Sólo en un push a `main`**, después de `deploy-qa` (`needs: deploy-qa`, L226) y antes del e2e (`e2e` tiene `needs: integracion`, L260). Tienen `if: github.ref == 'refs/heads/main'` (L227). **En un PR no corren**: prueban la versión **ya desplegada en QA**, y probar un PR obligaría a pisar el único QA con código sin aprobar.

### 2.7 ¿Cómo actúa un test, paso a paso? (el de L11-28)
1. `tokenDe(request, USUARIO_A)` (`usuarios.js` L9-15): **registra** al usuario (201, o 409 si ya existe) y **loguea** → obtiene el token JWT.
2. `numeroUnico()` (L18): número de mesa que no se repite entre corridas.
3. `POST /api/mesas` con `Authorization: Bearer` → espera **201**.
4. `GET /api/mesas` → la mesa aparece (L20).
5. `DELETE /api/mesas/{id}` → **204** (L23).
6. `GET` otra vez → **ya no está** (L24): prueba que el borrado quedó **en Postgres**.
7. El `finally` (L25-27) borra igual si algo falló: **limpieza garantizada**.

### 2.8 ¿Por qué no usan mocks?
Porque su objetivo es lo que el mock **no** prueba: que el SQL, la conexión, el JWT, las validaciones y la base real funcionen **juntos, con la imagen desplegada**.

### 2.9 Si el e2e también llega a la base, ¿para qué existe la integración?
Para **localizar el fallo** y para casos que la UI no puede generar:
- Si la integración pasa y el e2e falla, **el problema está en cómo el front usa la API**. Pasó de verdad: commit `141c8be` (el formulario mandaba `numeroMesa`), corrida **`37876705321`**: smoke e integración verdes, **e2e roja**, `deploy-prod` sin arrancar.
- La UI no puede mandar `capacidad: 0` ni usar el token de **otro** usuario; la integración sí (tests 2 y 3).
- **Ejemplo de una línea:** `backend/app/routers/mesas.py` L16-17 (`owned()`): `where(Mesa.id == mesa_id, Mesa.user_id == user_id)`. Sacar `Mesa.user_id == user_id` deja leer/editar/borrar mesas ajenas. Los unitarios no pasan por ahí y el e2e tampoco (la UI sólo lista las propias): **lo atrapa `api.spec.js` L48-49 (espera 404)**.

### 2.10 ¿Qué pasa si una prueba de integración falla?
El job `integracion` queda rojo; **`e2e` y `deploy-prod` se omiten** (por sus `needs`). **QA ya tiene la versión nueva** (se desplegó antes); **PROD queda intacta**. El reporte se sube siempre (`playwright-report-integracion`, L247-253, `if: ${{ !cancelled() }}`).

> ⚠️ Error ya cometido (ERRORES_FINAL 06/12): decir "en QA queda corriendo el run anterior". **Falso:** QA queda con el commit **nuevo**; el gate protege **PROD**, no QA.

### 2.11 ¿Dónde está el e2e, para no confundirlas?
`frontend/e2e/mesas.spec.js`, 3 tests con `page` y **Chromium**: crear/borrar mesa (L25), número repetido muestra error (L35), login por pantalla (L50). Job `e2e` (`ci.yml` L256-289): `E2E_BASE_URL: ${{ vars.QA_FRONT_URL }}` (L279), `playwright install chromium` (L275).

### Cómo se usa en RestoFlow (resumen)
- **Motivo (TP7):** probar que la versión desplegada funciona con la base real y que **un error de comportamiento bloquea PROD**.
- **Resultado:** 3/3 en `main`, y el fallo controlado (corrida 37876705321) que frenó PROD.
- **Límite:** sólo cubren mesas y autenticación; **no** reservas ni pedidos. Y no corren en el PR. Un solo QA: dos merges seguidos pueden pisarse ("un merge por vez", decisiones TP7 §10).
- `playwright.config.js`: `timeout 60 s` (cold start de Render), `workers: 1` (base de QA compartida), `retries: 1`.

### Mostralo en el proyecto
1. `frontend/e2e/api.spec.js`: nombres de tests (L11, L30, L38), `finally` (L25), 404 (L49).
2. `frontend/e2e/usuarios.js`: `tokenDe` y `numeroUnico`.
3. `.github/workflows/ci.yml` L222-253: job `integracion` (`needs` L226, `environment: qa` L228, `API_BASE_URL` L243).
4. `backend/app/routers/mesas.py` L16-17: lo que el test ejecuta de verdad.

### Mostralo en GitHub
- Corrida **`37876705321`**: `integracion` verde, `e2e` roja, `deploy-prod` gris → artefacto `playwright-report-e2e` (traza con el 422).
- Corrida **`37878408979`**: todo verde hasta PROD. En `integracion`, el step "Integración contra la API de QA" muestra `3 passed`.
- Settings → Environments → `qa` → variables `QA_API_URL`, `QA_FRONT_URL`.

### Cómo lo diría en la defensa
> "Las pruebas de integración están en `frontend/e2e/api.spec.js`. Usan Playwright con `request`, sin navegador y sin mocks: se registran y loguean, crean una mesa con número único contra la API de QA, la leen, la borran y comprueban que ya no está, o sea, que el borrado quedó en Postgres. Corren en el job `integracion`, en `ubuntu-latest`, contra la URL de la variable `QA_API_URL`, sólo después de desplegar QA y antes del e2e. Están separadas del e2e para saber dónde está el problema: una vez la API pasó y el formulario falló, y PROD quedó bloqueada."

---

## TEMA 3 — Cómo está armado el pipeline de punta a punta

### 3.1 Conceptos
- **Pipeline:** cadena de pasos automáticos desde un cambio hasta producción. **Workflow:** el archivo que lo implementa: **un solo archivo**, `.github/workflows/ci.yml` (CI y CD son jobs del mismo archivo).
- **Job:** grupo de steps en una máquina. Tenemos **6**. **Step:** cada paso.
- **PR:** propuesta de cambio hacia `main`, todavía no aceptada. **Merge:** aceptarlo; para GitHub es un `push` a `main`.
- **Runner:** quien ejecuta el job. **Acá todos son `ubuntu-latest`** (VM efímera hospedada por GitHub).
- **Deploy:** poner una versión a ejecutarse en un entorno (QA o PROD).

### 3.2 ¿Qué dispara el pipeline?
```yaml
# ci.yml L3-7
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
```
Dos eventos: abrir/actualizar un PR hacia `main`, y un push a `main` (en la práctica, el merge).

### 3.3 ¿Qué jobs hay y en qué orden corren?
```
build-backend ─┐
               ├─► deploy-qa (env qa) ─► integracion ─► e2e ─► deploy-prod (env production + aprobación)
build-frontend ┘
```
| Job | `needs` | línea |
|---|---|---|
| `build-backend` ∥ `build-frontend` | — (paralelo) | L10 / L91 |
| `deploy-qa` | `[build-backend, build-frontend]` | L165 |
| `integracion` | `deploy-qa` | L226 |
| `e2e` | `integracion` | L260 |
| `deploy-prod` | `e2e` | L294 |

El orden lo dan los **`needs`**, no la posición en el archivo.

### 3.4 ¿Qué corre en un PR y qué en un push a main? ¿Por qué?
| Job | En un PR | En un push a `main` |
|---|---|---|
| `build-backend` / `build-frontend` (tests + umbral + build de imagen) | corren **completos** | corren **completos** |
| **publicar la imagen** (último step de cada build) | construye con `push: false`; **login y publicación saltados** | **publica** `sha-<commit>` en GHCR |
| `deploy-qa`, `integracion`, `e2e`, `deploy-prod` | **omitidos** | corren en cadena |

- **En el PR:** "¿este código se puede aceptar?". Sólo lo que contesta eso sin cambiar nada afuera. `build-backend` y `build-frontend` son los **required checks** de la protección de `main` (`strict: true`).
- **En el push:** "ya se aceptó: ¿cómo lo llevo a producción de forma segura?".

### 3.5 ¿Por qué no se despliega ni se publica en un PR?
Porque dejaría en GHCR imágenes de código **no aprobado**, **pisaría el único QA** con código sin aceptar, y la integración y el e2e probarían algo que todavía no se aceptó.

### 3.6 ¿Qué lo impide en el código?
Dos condiciones distintas (**el dónde** vs **el resultado**):
- **Dónde (no mira resultados):**
  - `if: github.ref == 'refs/heads/main'` a nivel de job en `deploy-qa` (**L166**), `integracion` (**L227**), `e2e` (**L261**) y `deploy-prod` (**L295**): en un PR `github.ref` es `refs/pull/N/merge` → el job se **omite**.
  - `if: github.event_name == 'push'` en el login a GHCR (**L66** y **L144**) y `push: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}` en el build de la imagen (**L77** y **L155**): en un PR se **construye pero no se publica**.
- **Resultado:** `needs` (L165) + la protección de `main` que exige los checks verdes. **`needs` sólo ordena; no decide si corre.**

> ⚠️ Errores ya cometidos: "la línea 165 (`needs`) decide el deploy" → **no**, lo decide la **L166**. "En un PR se publica una imagen" → **no**: L66/L77. "No se despliega porque no está en main/no se testeó" → son **dos** condiciones (dónde + resultado).

### 3.7 Si los builds ya corrieron en el PR, ¿por qué se repiten en el push?
Porque el merge crea un **commit nuevo, con otro SHA**, y hay que verificar **ese commit exacto**. Además la imagen del backend tiene que llevar ese SHA grabado (`build-args: GIT_SHA=${{ github.sha }}`, `ci.yml` L83) para que `/health` lo devuelva y el smoke lo compare. Los tests corren **dos veces**: en el PR (habilitan el botón de merge) y tras el merge (publican y siguen a QA).

### 3.8 ¿El push a main significa que ya está en PROD?
**No.** El push **arranca el camino**: build → publicación → QA + smoke → integración → e2e → **aprobación humana** → PROD. Si algo falla o se rechaza la aprobación, **ese commit nunca llega a PROD**. Es **Continuous Delivery, no Deployment** (decisiones TP6 §1).

### 3.9 ¿Dónde le decís a GitHub dónde corre cada job? ¿Hay un runner propio?
En `runs-on:` de cada job: **`ubuntu-latest`** (L11, L92, L163, L223, L257, L292). **No hay runner propio ni configuración de runner** (a diferencia del compañero, que usa `[self-hosted, photomatch]`). Los despliegues no necesitan una máquina mía porque **desplegar = un `curl` al hook de Render** (ver Tema 4).

### 3.10 ¿Dónde está la aprobación humana?
**No en el YAML.** `environment: production` (**L296**) asocia el job al Environment `production`, y la regla **Required reviewers** de *Settings → Environments → production* es la que lo deja en *Waiting* hasta que alguien apruebe. `qa` **no** tiene esa regla y se despliega solo. Evidencia: corrida **`37859121585`** (intento 1 **rechazado** con motivo, intento 2 **aprobado**).
Además `concurrency: deploy-prod` con `cancel-in-progress: false` (L299-301): nunca dos deploys a PROD a la vez.

### 3.11 ¿Qué pasa si falla cada etapa?
| Falla | Qué se detiene | Qué queda igual |
|---|---|---|
| Unitario o cobertura **en el PR** | el **merge** (check obligatorio en rojo) | nada se publicó ni desplegó |
| Build/tests **en el push a main** | no se publica la imagen (publicar es el **último** step) ni se despliega | QA y PROD con la versión anterior |
| **Smoke** de `deploy-qa` (30 × 20 s ≈ 10 min, L197-218) | `exit 1` → el job queda rojo; integración, e2e y deploy-prod se omiten | QA puede quedar con el commit nuevo roto; PROD intacta |
| **Integración** | `e2e` y `deploy-prod` se omiten | QA con la versión nueva; **PROD intacta** |
| **e2e** | `deploy-prod` se omite | QA con la versión nueva; **PROD intacta** |
| **Rechazo humano** | `deploy-prod` no ejecuta pasos | PROD intacta |

### Cómo se usa en RestoFlow (decisiones y evidencia)
- **TP6:** CD con ambientes; hooks de Render como **secrets del environment** (los de PROD no los lee ningún job hasta que el revisor aprueba); URLs como **variables**.
- **TP7:** integración y e2e **entre QA y PROD**; imagen inmutable.
- **Evidencia:** `37878408979` (verde hasta PROD), `37859121585` (rechazo y aprobación), `37876705321` (e2e roja bloquea PROD). PR con "Entrar al registry" salteado: `36493411995`.
- **Límite:** un solo QA; el aprobador ve "que QA corre el mismo SHA", no si la app anda para un usuario.

### Mostralo en el proyecto: `ci.yml` de arriba abajo
| Bloque | Líneas | Qué señalar |
|---|---|---|
| Disparadores | 3-7 | `pull_request` y `push` a main |
| `build-backend` | 10-89 | `ubuntu-latest` (11), tests (38-43), login (66), publicar con `push:` condicional (77), `GIT_SHA` (83) |
| `build-frontend` | 91-160 | igual; login (144), `push:` (155) |
| `deploy-qa` | 162-218 | `needs` (165), `if` (166), `environment: qa` (167), hooks (173-181), smoke (186-218) |
| `integracion` | 222-253 | `needs` (226), `if` (227), `QA_API_URL` (243) |
| `e2e` | 256-289 | `needs` (260), Chromium (275), `QA_FRONT_URL` (279) |
| `deploy-prod` | 291-341 | `needs: e2e` (294), `environment: production` (296), `concurrency` (299), hooks (305-313), smoke (317-341) |

### Mostralo en GitHub
1. Actions → corrida `37878408979`: el grafo de jobs con sus flechas (`needs`).
2. Actions → corrida de un PR: builds verdes, el resto en gris.
3. Settings → Environments → `qa` (sin reglas) vs `production` (*Required reviewers*).
4. Settings → Branches → regla de `main` (required checks `build-backend`, `build-frontend`, `strict`).

### Cómo lo diría en la defensa
> "El pipeline es un solo archivo, `ci.yml`, que se dispara en un PR y en un push a main. En el PR corren en paralelo `build-backend` y `build-frontend` en Ubuntu de GitHub: tests unitarios, umbral de cobertura y construcción de la imagen sin publicarla; son los checks que habilitan el merge. Los jobs de despliegue y pruebas tienen un `if` que exige estar en main, así que en el PR se saltean. Al fusionar, el push dispara la cadena: los builds publican la imagen con el SHA del commit, `deploy-qa` la despliega en Render y hace smoke, después integración y e2e contra QA, y por último `deploy-prod`, que espera una aprobación humana configurada en el Environment `production` y despliega la misma imagen."

---

## TEMA 4 — Dónde se despliega mi app en QA y en PROD

### 4.1 Conceptos
- **Entorno:** copia completa y aislada de la app (front, back, base). QA para probar; PROD para uso real.
- **Imagen:** artefacto inmutable en un registry (**GHCR**) etiquetado `sha-<commit de 40 caracteres>`; **sin `latest`**.
- **Deploy hook:** URL secreta de Render; al llamarla con `imgURL`, Render descarga y ejecuta esa imagen.
- **Desplegar ≠ encender:** desplegar es poner **una versión nueva** (lo hace el pipeline).

### 4.2 ¿Dónde se despliega tu app en QA y en PROD?
En **Render** (4 servicios, todos ejecutando imágenes de GHCR) con la base en **Neon** (2 bases). **No** en mi máquina.

| | QA | PROD |
|---|---|---|
| API | `restoflow-api-qa.onrender.com` | `restoflow-api-prod.onrender.com` |
| Front | `restoflow-front-qa.onrender.com` | `restoflow-frontend-prod.onrender.com` |
| Base (Neon) | `app_qa` | `app_prod` |
| Job | `deploy-qa` (`ci.yml` L162) | `deploy-prod` (`ci.yml` L291) |
| Cuándo | automático tras los builds | tras `e2e` **y aprobación humana** |
| Secrets (hooks) | `RENDER_HOOK_API_QA`, `RENDER_HOOK_FRONT_QA` | `RENDER_HOOK_API_PROD`, `RENDER_HOOK_FRONT_PROD` |
| Variables (URLs) | `QA_API_URL`, `QA_FRONT_URL` | `PROD_API_URL`, `PROD_FRONT_URL` |
| Tests | smoke + integración + e2e | **sólo smoke** |
| Usuario de prueba | `smoke-qa@…`, `e2e-a/b@restoflow-e2e.dev` | `smoke-prod@…` |
| Monitoreo | — | UptimeRobot + Sentry |

### 4.3 ¿Qué ejecuta exactamente el deploy?
Un `curl` al hook de Render, con la imagen como parámetro:
```bash
# ci.yml L178-181 (QA) y L310-313 (PROD)
IMG_API="ghcr.io/${{ github.repository }}-backend:sha-${{ github.sha }}"
IMG_FRONT="ghcr.io/${{ github.repository }}-frontend:sha-${{ github.sha }}"
curl -fsS --max-time 30 --get --data-urlencode "imgURL=$IMG_API" "$HOOK_API"
curl -fsS --max-time 30 --get --data-urlencode "imgURL=$IMG_FRONT" "$HOOK_FRONT"
```
`--get --data-urlencode` agrega `imgURL` como parámetro (el hook ya trae `?key=...`). **El hook no dice "qué commit construir" sino "qué imagen ejecutar"**. **No se reconstruye nada**: QA y PROD reciben **la misma** imagen.

### 4.4 ¿Qué pasa exactamente cuando se levanta la app?
1. **Render** descarga la imagen `sha-<commit>` de GHCR y la arranca *(Events: "Triggered via Deploy Hook" con el `sha-…`, panel)*.
2. **Backend:** `uvicorn app.main:app` en el puerto **8080** (`backend/Dockerfile` L30). Lee `DATABASE_URL` (`config.py` L20) y `JWT_SECRET` (L17) del entorno del servicio. En el `lifespan` ejecuta `Base.metadata.create_all(bind=engine)` (`main.py` L24): **crea las tablas que falten**.
3. **Frontend:** nginx; la plantilla `default.conf.template` sustituye `BACKEND_URL` y `DNS_RESOLVER` **al arrancar** (L10-11) y reenvía `/api/` al backend de su entorno (L13-14).
4. **Smoke** (L186-218): `curl /health` hasta que devuelve el `sha` del commit; el front responde; registra/loguea `smoke-qa` y lee `/api/categorias` con token.

### 4.5 ¿Cómo sé que QA y PROD tienen bases distintas, si usan la misma imagen?
Porque la **misma imagen recibe configuración distinta por variables de entorno**: cada servicio de API en Render tiene **su** `DATABASE_URL` (la de `app_qa` o la de `app_prod`) *(panel: Render → servicio → Environment)*. **No está en el repo ni en secrets de GitHub.** Demostración en vivo:
- Login con `e2e-a@restoflow-e2e.dev` en el front de QA **entra**; en el de PROD **falla**.
- Neon → SQL Editor, elegir `app_qa` y luego `app_prod`:
```sql
SELECT current_database();
SELECT id, nombre, email, created_at FROM usuarios ORDER BY id;
```
(Listas distintas.) *(No pude ver el contenido real de las bases.)*

### 4.6 ¿Cómo sé qué versión corre en cada entorno?
Con `/health`: devuelve `{"status":"healthy","sha":"<40 caracteres>"}`. El `sha` sale de `GIT_SHA`, **grabado dentro de la imagen** al construirla (`backend/Dockerfile` L27-28 ← `build-args: GIT_SHA` en `ci.yml` L83) y `health.py` L17 lo devuelve. El smoke compara ese valor con `$GITHUB_SHA` (L203). Además, *Events* de Render (hook con `sha-…`) y *Packages* de GitHub.
```bash
curl -s https://restoflow-api-qa.onrender.com/health
curl -s https://restoflow-api-prod.onrender.com/health
```
> Límite: `/health` **no trae el nombre del ambiente** y devuelve sólo el `sha` del **backend** (el front no tiene SHA). Un front de PROD apuntando a la API de QA daría el mismo `sha`: se ve en Render → Environment → `BACKEND_URL`.

### 4.7 ¿Cómo accede alguien desde fuera?
Directamente por las **URLs públicas HTTPS de Render**. No hay túneles ni IP propia.

### 4.8 ¿Por qué Render + Neon y no otra cosa?
Son free tier con deploy por imagen y hooks. Costo conocido: el servicio **se duerme** y el primer pedido tarda **30-60 s** (por eso el smoke reintenta 30 × 20 s). Antes de una demo, abrir `/health` de QA y PROD para despertarlos. Límite: la "fuente" configurada en Render es una imagen fija; **Manual Deploy** desplegaría esa imagen vieja y retrocedería en silencio (decisiones TP7 §2): no se usa.

### 4.9 ¿Qué tiene que estar encendido?
**Nada de mi máquina.** El pipeline corre en GitHub y los servicios en Render. Para la demo: despertar QA y PROD (`/health`) y confirmar que el monitor de UptimeRobot esté **reanudado** *(panel; estaba pausado para no gastar las 750 h de Render)*.

### Cómo se usa en RestoFlow (resumen)
- **Decisión TP6:** CD con QA automático y PROD con aprobación; **TP7:** misma imagen `sha-<commit>` en ambos.
- **Rollback:** hoy sería el hook con `imgURL=…:sha-<commit anterior>` (no medido). El del TP6 (*Manual Deploy*, 35,1 s) **ya no vale**.
- **Límite:** un solo QA; el aprobador no ve si la app anda para un usuario.

### Mostralo en el proyecto
1. `ci.yml` L173-181 (deploy QA) y L305-313 (deploy PROD): misma llamada, distintos secrets.
2. `backend/Dockerfile` L27-28 y `health.py` L17: de dónde sale el `sha`.
3. `frontend/default.conf.template` L10-14 y `Dockerfile` L17-18: `BACKEND_URL`.
4. `backend/app/config.py` L20: `DATABASE_URL`.

### Mostralo en GitHub / paneles
1. Settings → Environments → `qa` y `production`: secrets, variables, *Required reviewers*.
2. Perfil → Packages → `ingsoft3-tp01-backend` / `-frontend`: versiones `sha-…` (sin `latest`).
3. *(Render)* servicio → Environment (`BACKEND_URL`, `DATABASE_URL`), Events (hook con `sha-…`).
4. *(Neon)* SQL Editor, `app_qa` vs `app_prod`.

### Cómo lo diría en la defensa
> "QA y PROD se despliegan en Render, cada uno con su API, su front y su base en Neon: `app_qa` y `app_prod`. El pipeline no construye en Render: publica una imagen en GHCR etiquetada con el SHA del commit y los jobs `deploy-qa` y `deploy-prod` llaman al deploy hook de cada servicio con `imgURL`, así QA y PROD ejecutan exactamente la misma imagen. Cambia sólo la configuración por variables de entorno: `DATABASE_URL`, `JWT_SECRET`, `BACKEND_URL`. QA se despliega solo; PROD, después de integración, e2e y una aprobación humana. Para saber qué versión corre, consulto `/health`, que devuelve el SHA grabado dentro de la imagen."

---

## PREPARACIÓN DEL DÍA (jueves 10/12, 14:00)

1. Abrir `/health` de **QA y PROD** unos minutos antes (cold start 30-60 s) y confirmar que ambos devuelven `healthy` y el `sha` esperado.
2. Verificar en Actions si hay corridas con `deploy-prod` en *Waiting* (`40400310895`, `40398256616`, al 01/11) y aprobar/rechazar con motivo si sigue pendiente.
3. Confirmar que UptimeRobot esté reanudado *(panel)*.
4. Abrir en el editor: `ci.yml`, `test_unit_autenticacion_con_mock.py`, `jwt.py`, `api.spec.js`, `usuarios.js`, `Dockerfile` (back), `default.conf.template`, `config.py`, `health.py`.
5. Abrir en el navegador: corridas `37878408979`, `37876705321`, `37859121585`; Settings → Environments; Packages.
6. **No tocar el repo ni correr nada que despliegue** hasta después de la defensa.

---

## SI ME PIDEN MOSTRAR X

| Pedido | Archivo y líneas | Pantalla / comando | Qué demuestra |
|---|---|---|---|
| El mock | `test_unit_autenticacion_con_mock.py` L19-20 | `pytest tests/test_unit_autenticacion_con_mock.py -v` | doble de la sesión |
| Que verifica interacción | mismo, L30 y L41 | — | mock, no stub |
| Cómo se inyecta | `jwt.py` L27 y L37; test L23 | — | inyección de dependencias |
| Sesión real | `database.py` L19-24 | — | la app no usa el mock |
| Fake | `conftest.py` L2-3 | — | SQLite en vez de Postgres |
| Stub front | `utils.test.js` L33; `Mesas.test.jsx` L14 | — | respuesta fija |
| Umbral | `.coveragerc` L13; `vite.config.js` L19 | job `build-*` → Summary | 70 % / 75 % |
| Integración | `api.spec.js` L11-55 | job `integracion` | API + Postgres reales |
| Contra qué URL | `ci.yml` L243 | Environment `qa` | `QA_API_URL` |
| e2e | `mesas.spec.js` L25-50; `ci.yml` L279 | job `e2e` | Chromium vs front de QA |
| Disparadores | `ci.yml` L3-7 | — | PR y push a main |
| Qué evita desplegar en un PR | `ci.yml` L166, 227, 261, 295 | corrida de un PR | jobs omitidos |
| Qué evita publicar en un PR | `ci.yml` L66, 77, 144, 155 | corrida de un PR | login/push saltados |
| Orden de los jobs | `ci.yml` L165, 226, 260, 294 | grafo de la corrida | `needs` |
| Dónde corre | `ci.yml` L11, 163, 223, 257, 292 | "Set up job" | `ubuntu-latest` |
| Aprobación de PROD | `ci.yml` L296 | Settings → Environments → production | Required reviewers |
| Deploy | `ci.yml` L178-181 / L310-313 | Events de Render | `imgURL` con `sha-…` |
| Smoke | `ci.yml` L186-218 | step "Smoke test" | `Intento N/30` con SHA viejo y luego nuevo |
| Misma imagen QA/PROD | los dos bloques anteriores | corrida `37878408979` | build once, deploy many |
| Base por entorno | `config.py` L20 | Render → Environment; Neon | `DATABASE_URL` distinta |
| Versión que corre | `health.py` L17; `Dockerfile` L27-28 | `curl .../health` | `sha` grabado |
| Conexión front→back | `default.conf.template` L10-14 | DevTools → Network | `BACKEND_URL` |

---

## ERRORES QUE NO TENGO QUE COMETER

- ❌ "Mi runner es una Mac / uso runner propio." → **No**: todo en `ubuntu-latest`.
- ❌ "Despliego con Docker Compose / túneles." → **No**: Render por deploy hook; Compose es sólo para desarrollo local.
- ❌ "Mock = base de datos / datos preestablecidos." → Mock **verifica la interacción**.
- ❌ "Fake = porción de datos." → Fake = implementación real simplificada (SQLite).
- ❌ "La app usa el mock." → La app usa la sesión real vía `Depends(get_db)`.
- ❌ "Uso mocks sólo para ahorrar recursos." → aíslo fallas, repetibilidad, verifico interacciones, corro en CI sin infraestructura.
- ❌ "La integración usa mocks / corre en el PR." → No: API real de QA, sólo tras `deploy-qa` en push a main.
- ❌ "Integración y e2e son lo mismo." → la integración no usa navegador.
- ❌ "Integración y e2e usan imágenes." → No: pegan a la **URL de QA** ya desplegada (`QA_*_URL`).
- ❌ "La L165 (`needs`) decide si despliega." → La decide la **L166** (`if`); `needs` sólo ordena.
- ❌ "En un PR se publica una imagen." → No: L66/L77.
- ❌ "El push a main es el deploy a PROD." → arranca el camino; PROD es el final y con aprobación.
- ❌ "Si falla el e2e, en QA queda el run anterior." → QA queda con el commit **nuevo**; PROD intacta.
- ❌ "Las unit tests corren en `deploy-qa`." → corren dentro de `build-*` (etapa `test` del Dockerfile).
- ❌ "Render compara el SHA." → lo compara el **pipeline** (curl a `/health` vs `GITHUB_SHA`); Render sólo ejecuta la imagen del tag que le pidieron.
- ❌ "El `SELECT 1` lo hace UptimeRobot/el smoke." → lo hace el **backend** (`health.py` L14); UptimeRobot sólo ve 200/503.
- ❌ "QA y PROD se separan por el puerto." → se separan por **servicios distintos en Render y bases distintas en Neon**.

---

## SIMULACRO: 8 preguntas encadenadas

Respondelas abriendo los archivos, sin mirar las respuestas.

1. Abrí `test_unit_autenticacion_con_mock.py`. ¿Dónde está el mock, qué devuelve y qué verifica?
2. ¿Cómo recibe `get_current_user` ese mock y qué usa cuando nadie se lo pasa (en producción)?
3. ¿Qué verifica el primer test y qué verifica el segundo con el mismo mock?
4. ¿Dónde están las pruebas de integración, qué herramienta usan y por qué no usan mocks?
5. ¿En qué job, en qué máquina, contra qué URL y en qué momento del pipeline corren?
6. Si abro un PR, ¿qué jobs corren, cuáles no y qué línea lo decide? ¿Y qué impide publicar la imagen?
7. Después del merge, ¿cómo se despliega a QA y cómo sabe Render qué imagen ejecutar?
8. ¿Qué separa QA de PROD y cómo compruebo qué versión corre en cada uno?

### Respuestas del simulacro

1. `backend/tests/test_unit_autenticacion_con_mock.py` **L19** (`db_doble = Mock()`). Hace de la sesión de base de datos; `get` devuelve `usuario_autenticado` (L20, parte stub) y el mock **registra** cómo lo llamaron (verificado en L30).
2. Como parámetro con nombre: `get_current_user(credentials=credenciales, db=db_doble)` (L23). La firma tiene `db: Session = Depends(get_db)` (`jwt.py` L27). En producción FastAPI inyecta `get_db` (`database.py` L19-24): una `SessionLocal` conectada a `DATABASE_URL` (Neon).
3. 1er test: devuelve el usuario (L26) y **buscó `Usuario` con el id 42 del token, una vez** (`assert_called_once_with`, L30). 2º test: sin credenciales lanza **401** y `assert_not_called()` (L41): corta **antes** de consultar la base.
4. En `frontend/e2e/api.spec.js`. Usan Playwright con `request` (sin navegador). No usan mocks porque su objetivo es probar API, auth, SQL y base reales **juntos** en lo desplegado.
5. Job `integracion` (`ci.yml` L222), en `ubuntu-latest` (L223), contra `vars.QA_API_URL` (L243). Sólo en push a `main` (L227), después de `deploy-qa` (`needs`, L226) y antes de `e2e` (L260).
6. Corren `build-backend` y `build-frontend` completos (tests + umbral + build de imagen sin publicar); `deploy-qa`, `integracion`, `e2e` y `deploy-prod` se **omiten**. Lo decide `if: github.ref == 'refs/heads/main'` en **L166, 227, 261 y 295**. Para no publicar: login `if: github.event_name == 'push'` (L66, L144) y `push:` condicional (L77, L155).
7. `deploy-qa` hace `curl --get --data-urlencode "imgURL=ghcr.io/.../backend:sha-<commit>" "$HOOK_API"` (y lo mismo para el front) (`ci.yml` L178-181). Render **no construye ni compara**: descarga y ejecuta la imagen del tag que se le pidió. Después el **smoke** (L186-218) compara el `sha` de `/health` con `$GITHUB_SHA`.
8. Los separan **servicios distintos en Render y bases distintas en Neon** (`app_qa`/`app_prod`), con configuración por variables de entorno (`DATABASE_URL`, `JWT_SECRET`, `BACKEND_URL`) y hooks distintos como secrets de cada Environment; **la imagen es la misma**. La versión se comprueba con `curl .../health`, campo `sha` (grabado en la imagen: `Dockerfile` L27-28).
