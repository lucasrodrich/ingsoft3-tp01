# Respuestas para la defensa oral – RestoFlow (TP5 a TP9)

> Fuente: el repo, `gh` (consultado el 2026-11-01) y `decisiones.md`. Lo de paneles externos (Render, Neon, UptimeRobot, Sentry) **no lo pude ver**: va marcado *(deducido)*. Entra en la defensa sólo TP5–TP9.

## 0. Lo esencial del repo

- **Stack**: backend Python 3.13 + FastAPI + SQLAlchemy + Postgres; frontend React + Vite servido por nginx. (Donde se habla de `.csproj`/`ConnectionStrings`, acá son `requirements*.txt`/`DATABASE_URL`.)
- **Un solo workflow**, `.github/workflows/ci.yml`; CI y CD son jobs del mismo archivo:

```
build-backend ─┐
               ├─► deploy-qa (env qa) ─► integracion ─► e2e ─► deploy-prod (env production + aprobación)
build-frontend ┘
```
  Todo lo que viene después de los `build-*` lleva `if: github.ref == 'refs/heads/main'` (L166, 227, 261, 295): **en un PR sólo corren los dos builds** (con sus tests unitarios y umbral) **y CodeQL**. Integración y e2e no corren en el PR porque se ejecutan contra QA ya desplegado: probar un PR obligaría a pisar el único QA con código sin aprobar.
- **CodeQL no tiene archivo**: está en *default setup* (Settings → Advanced Security). **El environment se llama `Production`** en GitHub y `production` en el YAML (no distingue mayúsculas).
- **Ver una corrida**: *Actions → CI → click en la corrida → click en el job → click en el step*. Corrida verde completa: `37878408979`. Integración verde / e2e roja: `37876705321` (ambas en `github.com/lucasrodrich/ingsoft3-tp01/actions/runs/<id>`).
- ⚠️ **Antes de la defensa**: las corridas `40400310895` y `40398256616` tienen `deploy-prod` esperando tu aprobación (aprobá o rechazá con motivo). Reanudá el monitor de UptimeRobot (está pausado). `decisiones.md` no anota los PRs de Dependabot #75 y #80.

## 0.1 Decisiones clave de `decisiones.md` (TP5–TP9) — para contestar "¿por qué?"

**TP5 – Calidad (L357)**
- Testeé lo que más duele si falla: total del pedido (`recalculate_order`), máquina de estados (`ORDER_TRANSITIONS`), solapamiento de reservas (borde de 120 min), hash de password y `get_current_user` (elegida para el mock).
- Umbrales: backend **70 %** (medido ~82 %, ~12 puntos de colchón), frontend **75 %** (rama medida 85 %). Descarté 75–80 % en el back: pegado a la medición, cualquier refactor lo rompe y el equipo aprende a ignorar el gate.
- Dato clave: **línea pura 85 % vs rama pura 55 %**; la combinada esconde decisiones ejercitadas por un solo camino.
- Excluí del cálculo `main.py`, `database.py`, `config.py`, `models/*`; **no** excluí `schemas/*` (tienen lógica). Excluir *bajó* el número: no era para inflarlo.
- Cobertura alta no garantiza calidad: un test sin `assert` suma cobertura y no verifica nada.
- Probé el freno: PR #23 (rama 50,81 % < 55 % → rojo con tests verdes) y PR #24 abierto y rojo a propósito.

**TP6 – CD (L430)**
- **Continuous Delivery, no Deployment**: cada merge llega solo a QA; a PROD con aprobación humana (no tenía métricas ni alertas para automatizarlo).
- Publico imagen **sólo en verde**: publicar es el último step del job que corre los tests, y sólo `main` publica.
- Hooks de Render = **secrets del environment**: los de PROD no los lee ningún job hasta que el revisor aprueba. URLs = variables (no sensibles). `concurrency: deploy-prod` sin cancelar.
- Smoke con 30 reintentos × 20 s por el *sleep* del free tier (30–60 s). Primera versión daba verde con la versión vieja → agregué el `sha` a `/health`.
- Blue-green elegido (sin estado + una base; canary exigiría balanceador y métricas). Rollback medido: 35 s (por Render). El aprobador es "más un trámite informado que una verificación independiente".

**TP7 – Imagen inmutable (L503)**
- **Build once, deploy many**: en el TP6 Render reconstruía por ambiente y no podía probar que fueran iguales. Ahora `sha-<40 caracteres>`, **sin `latest`** (es móvil y "qué corre en PROD" no tendría respuesta).
- El SHA va **dentro** de la imagen (`ARG/ENV GIT_SHA`), no en una variable de Render (que lo pisaría).
- Pirámide: integración contra la API de QA (incluye "un usuario no ve la mesa de otro") y e2e con Chromium (incluye login). No repetí en e2e lo que cubren los unitarios.
- Par **verde/roja**: smoke y integración verdes + e2e roja = API y base sanas, lo roto es cómo el front usa la API (commit `141c8be`, el form mandaba `numeroMesa`). El smoke estuvo verde con el front roto: no prueba el front.
- Límites que reconozco: un solo QA (dos merges seguidos se pisan → regla "un merge por vez"); *Manual Deploy* de Render desplegaría la imagen vieja de Settings (no lo uso); rollback por imagen no medido.

**TP8 – Terraform (L577)**
- Preprod (Neon + Render) con providers fijados y lockfile. Sin credenciales en el HCL. La `DATABASE_URL` y la `BACKEND_URL` **se derivan** de los recursos (no copy-paste: era el error más caro del TP6).
- Comprobé idempotencia, `destroy → apply`, drift (ve lo declarado, no lo creado a mano) y `prevent_destroy`. QA y PROD siguen artesanales; el estado es local.

**TP9 – DevSecOps (L617)**
- Tres capas y qué no cubre cada una: secretos (push protection; no ve `JWT_SECRET`), dependencias (Dependabot; no ve fallas sin CVE ni mi código), código (CodeQL; no ve lógica de negocio).
- CodeQL halló 4 `missing-workflow-permissions` → PR #66 (`permissions: {}` / `contents: read`). 0 abiertas.
- Dependabot: mergeé #58 (patch, `react-router-dom`) porque toda la cadena lo verificó; las alertas de seguridad (PyJWT crítica, pytest major, etc.) las junté en #73 para correr una sola cadena.
- Monitor UptimeRobot (HEAD/5 min): caída provocada → DOWN 19:23:15, UP 19:28:19. Primer intento sin alerta (3 min cayeron entre dos chequeos). Sentry ve lo que el monitor no (la pantalla en blanco de Mesas tenía `/health` verde).
- Postmortem sin culpables: `useEffect(load, [])` devolvía una Promise y React la toma como limpieza → app en blanco al salir de Mesas; estaba desde el primer commit. Arreglo + test de regresión (#69), en PROD en ~15 min. Aprendizaje: "nadie se quejó" no es "anda".
- DORA: 8 deploys a PROD, lead time ~5–6 min (peor 45 min por el gate humano), change failure rate 1/8.

---

## 1. Testing

### 1.1 Test unitario con mock
**Concepto.** Unitario = una unidad aislada de sus dependencias reales mediante dobles. **Mock** = doble que además verifica *cómo* lo usaron.
**En el repo.** `backend/tests/test_unit_autenticacion_con_mock.py`:
```python
db_doble = Mock()                                                   # L19 se crea el doble
db_doble.get.return_value = usuario_autenticado                     # L20 se configura (parte stub)
resultado = get_current_user(credentials=credenciales, db=db_doble) # L23 código bajo prueba
assert resultado is usuario_autenticado                             # L26 assert del resultado
db_doble.get.assert_called_once_with(Usuario, 42)                   # L30 verifica la interacción
```
`get_current_user` (`backend/app/auth/jwt.py` L25–40) hace `db.get(Usuario, user_id)` en L37. Es unitario porque la sesión real nunca participa. El 2º test (L33–41) usa `assert_not_called()`. En el front: `frontend/tests/utils.test.js` L46 (`vi.fn()`), L50 (ejecuta), L54 (`toHaveBeenCalledOnce`).
**Mostrarlo.** Abrir el archivo en L19; `cd backend && python -m pytest tests/test_unit_autenticacion_con_mock.py -v`; cambiar `42` por `43` en L30 → rojo (después `git checkout`).
**Decir.** "Creo un `Mock` en la 19 que hace de sesión, configuro en la 20 qué devuelve, ejecuto en la 23 y en la 30 verifico que buscó `Usuario` con el id 42 del token. Eso lo hace mock y no stub. Es unitario porque la base real no participa."

### 1.2 Dónde están los tests
**En el repo.**
- Backend `backend/tests/`: `conftest.py`; unitarios `test_unit_{autenticacion_con_mock,calculo_pedido,password,solapamiento_reservas,transiciones_pedido}.py`; de API con `TestClient`+SQLite `test_{auth,mesas_productos,pedidos,reservas_ownership_dashboard}.py`.
- Frontend `frontend/tests/`: `utils.test.js`, `validarCapacidadMesa.test.js`, `Mesas.test.jsx`. Integración `frontend/e2e/api.spec.js`, e2e `frontend/e2e/mesas.spec.js`, helper `frontend/e2e/usuarios.js`.
- **Local**: `cd backend && python -m pytest tests/ -v --cov` · `cd frontend && npx vitest run --coverage` (`npm test` queda en watch) · `API_BASE_URL=… npx playwright test e2e/api.spec.js` · `E2E_BASE_URL=… API_BASE_URL=… npx playwright test e2e/mesas.spec.js`.
- **Pipeline** (`ci.yml`): unitarios en `build-backend` step "Correr los tests con coverage (backend)" (L38) y `build-frontend` (L119), dentro de la etapa `test` del Dockerfile; integración job `integracion` (L241); e2e job `e2e` (L277).
**Mostrarlo.** Árbol en el editor + Actions → job `build-backend` → step de tests (lista de `PASSED`).
**Decir.** "Back en `backend/tests`, front en `frontend/tests`, integración y e2e en `frontend/e2e` con Playwright. Los unitarios corren en los jobs `build-*`; integración y e2e en sus jobs contra QA."

### 1.3 Unitario vs integración vs e2e
| | Unitario | Integración | e2e |
|---|---|---|---|
| Prueba | una función aislada | API + auth + base reales | flujo de usuario desde el navegador |
| Corre contra | código local con dobles | API **desplegada** (QA) | front **desplegado** (QA) + Chromium |
| Velocidad / fragilidad | ms / muy baja | segundos / media | decenas de s / alta |
| Pipeline | `build-*` (PR y main) | job `integracion` | job `e2e` |
| Dónde | `backend/tests`, `frontend/tests` | `e2e/api.spec.js` | `e2e/mesas.spec.js` |

URLs: integración usa `API_BASE_URL = vars.QA_API_URL` (`ci.yml` L243); e2e usa `E2E_BASE_URL = vars.QA_FRONT_URL` (L279) y `API_BASE_URL` (L280). Las variables salen del **environment `qa`** (por eso el job declara `environment: qa`). Matiz: los 4 `test_*.py` de API usan `TestClient` + SQLite (`conftest.py` L3): son de integración **en proceso**, no contra QA.
**Mostrarlo.** `ci.yml` L241–245 y L277–282; Settings → Environments → qa (variables).
**Decir.** "Unitario: pieza aislada con dobles, ms. Integración: API de QA con base real, sin navegador. E2e: Chromium contra el front de QA. Las URLs salen de las variables del environment `qa`."

### 1.4 Smoke test
**Concepto.** Chequeo mínimo de "¿lo desplegado enciende?". Poco profundo y rápido (decide si seguir); el e2e es profundo y lento.
**En el repo.** `ci.yml`, job `deploy-qa`, step "Smoke test (espera a que QA conteste)" (L186–218); igual en `deploy-prod` (L317–341).
```bash
for i in $(seq 1 30); do                                              # L197
  SHA_RUNNING=$(curl -fsS --max-time 10 "$URL_API/health" | jq -r .sha)  # L201
  if [ "$SHA_RUNNING" = "$GITHUB_SHA" ] && curl -fsS "$URL_FRONT/" ...   # L203-204
     # registra, loguea y lee /api/categorias con token (L206-212)
     echo "✅ QA responde"; exit 0
  sleep 20                                                            # L216
done; echo "❌ no respondió"; exit 1                                  # L218
```
Paso a paso:
| Líneas | Qué hace | Por qué |
|---|---|---|
| L189–192 | toma `URL_API`/`URL_FRONT` de las variables del environment y define el usuario `smoke-qa@…` | el smoke de PROD usa `smoke-prod@…` porque la base es otra |
| L195–196 | arma con `jq` los JSON de login y de registro | `jq -nc --arg` escapa bien comillas y símbolos |
| L201 | `curl /health` y extrae `.sha`; si falla, `SHA_RUNNING=""` | mientras Render construye contesta el SHA viejo o nada |
| L203–204 | sólo sigue si el SHA es el del commit **y** el front responde | evita dar verde con la versión anterior (problema real del TP6) |
| L206–207 | registra al usuario; `|| true` | 201 la primera vez, 409 si ya existe: ambos sirven |
| L208–212 | login → `TOKEN` → `GET /api/categorias` con `Authorization: Bearer` | prueba JWT + lectura de la base de punta a punta |
| L216 | `sleep 20` y reintenta | cold start de 30–60 s del free tier |
Prueba: `/health` (`health.py`, hace `SELECT 1`) corre **este** commit, el front responde y la base anda de punta a punta. Reintentos: 30×20 s por el cold start. Si falla: `exit 1` → `integracion` (`needs: deploy-qa`), `e2e` y `deploy-prod` no corren. **No** prueba el SHA del front ni flujos (verde con el front roto en `37876705321`).
**Mostrarlo.** Actions → corrida de main → job `deploy-qa` → step "Smoke test": se ven `Intento N/30` con SHA viejo y luego el nuevo.
**Decir.** "Es una comprobación rápida de que lo desplegado vive: `curl` a `/health`, comparo el SHA con el commit, el front responde y hago login con lectura de la base. Reintenta 30 veces cada 20 s; si falla, no corre integración, e2e ni producción."

### 1.5 Mock: dónde
Concepto en 1.1. Línea exacta: `test_unit_autenticacion_con_mock.py` **L19** (`Mock()`) y **L30** (verificación); front `utils.test.js` L46/L54.
**Decir.** "Un mock es un doble que además verifica cómo lo usaron: `Mock()` en la línea 19 y `assert_called_once_with` en la 30."

### 1.6 Stub vs mock vs fake
| Doble | Qué es | Test verifica |
|---|---|---|
| Stub | respuestas fijas | el **resultado** |
| Mock | stub + expectativas de llamadas | la **interacción** |
| Fake | implementación real simplificada | resultado con dependencia liviana |

**En el repo.** *Stub*: `db_doble.get.return_value` (L20); `global.fetch = vi.fn().mockResolvedValue(...)` en `utils.test.js` L33 (test mira sólo el resultado, L39); `monkeypatch.setenv` en `test_reservas_ownership_dashboard.py` L48. *Mock*: L19+L30 y `vi.fn()` L46+L54. *Fake*: **SQLite en lugar de Postgres** (`conftest.py` L3; `database.py` L8–9) y los `SimpleNamespace` como pedido/usuario (`test_unit_calculo_pedido.py` L9–12; más bien datos dummy). **No tengo** un fake escrito a mano (ej. repositorio en memoria con un `dict`): bastaba un `Mock` por la inyección de la sesión. Así se vería en mi código (ejemplo, no existe en el repo):
```python
class SesionEnMemoria:                      # fake: funciona de verdad, pero sin base
    def __init__(self): self.filas = {}     # un dict hace de tabla
    def add(self, obj): self.filas[obj.id] = obj
    def get(self, modelo, id): return self.filas.get(id)

get_current_user(credentials=credenciales, db=SesionEnMemoria())   # se pasa donde iba el Mock
```
Diferencia con el mock: el fake tiene lógica propia (guarda y devuelve lo guardado), así que el test mira el resultado, no cuántas veces lo llamaron. Se justifica cuando varios tests necesitan una dependencia con estado.
**Decir.** "Stub devuelve fijo, mock además verifica la interacción, fake es una versión simple que funciona de verdad. Tengo stub en la línea 20, mock en la 30 y SQLite como fake de Postgres."

### 1.7 Integración y e2e: dónde
**En el repo.** Framework **Playwright** (`@playwright/test ^1.64.0`, `package.json` L20). `playwright.config.js`: `testDir ./e2e` (L4), `timeout 60 s` (L5, cold start), `expect 15 s` (L6), `workers: 1` (L7, base de QA compartida), `retries: 1` (L13), traza/captura sólo en fallo (L10–11). Integración `api.spec.js` (3 tests: L11, L30, L38), e2e `mesas.spec.js` (3 tests: L25, L35, L50). Jobs: `integracion` (L222–253, sin Chromium) y `e2e` (L256–289, `playwright install chromium`). Cadena: `integracion needs deploy-qa`, `e2e needs integracion`, `deploy-prod needs e2e`: **son el gate a producción**.
**Mostrarlo.** Corrida `37876705321`: `integracion` verde, `e2e` roja → artefacto `playwright-report-e2e` (traza con el 422).
**Decir.** "Los dos con Playwright: integración por HTTP contra la API de QA, e2e con Chromium contra el front de QA. Sin ellos en verde ni se pide aprobar producción."

### 1.8 Resumen integrador
| Tipo | Dónde | Cuándo |
|---|---|---|
| Unitarios | `backend/tests/test_unit_*`, `frontend/tests/*` | `build-*` |
| Mock / stub / fake | `…con_mock.py` L19/L20/L30; `utils.test.js`; `conftest.py` L3 | `build-*` |
| API en proceso (SQLite) | `backend/tests/test_auth.py` y otros 3 | `build-backend` |
| Integración | `frontend/e2e/api.spec.js` | job `integracion` |
| e2e | `frontend/e2e/mesas.spec.js` | job `e2e` |
| Smoke | steps de `deploy-qa`/`deploy-prod` | tras cada deploy |

**Decir.** "Cada capa prueba lo que sólo ella ve: reglas con dobles, API con base real, usuario real en navegador."

### 1.9 ¿Por qué integración si el e2e ya pasa por la base?
**Concepto.** El e2e, cuando falla, no dice dónde; y la UI no puede generar casos como `capacidad: 0` o el token de otro usuario. La integración habla directo con la API: valida contrato (422, 404), permisos y persistencia real en Postgres.
**Ejemplo de una línea.** `backend/app/routers/mesas.py` L16–17, `owned()`: `where(Mesa.id == mesa_id, Mesa.user_id == user_id)`. Sacar `Mesa.user_id == user_id` deja leer/editar/borrar mesas ajenas. Los unitarios no pasan por ahí y el e2e tampoco (la UI sólo lista las propias). Lo atrapa `api.spec.js` L38–55 (espera 404 en L49).
**Diagnóstico con las dos capas.** smoke verde + integración **verde** + e2e **roja** = API y base sanas; lo roto es cómo el front usa la API. Pasó de verdad (commit `141c8be`, corrida `37876705321`). Si la integración está roja, el e2e ni corre.
**Decir.** "El e2e pasa por todo y no localiza el error; la integración ataca la API y valida contrato y permisos. En el TP7 integración verde y e2e roja me dijo, sin abrir código, que lo roto era el front."

### 1.10 Un test de integración completo
`frontend/e2e/api.spec.js` L11–28:
```js
test('alta, lectura y borrado de una mesa pasan por la base de verdad', async ({ request }) => {
  const token = await tokenDe(request, USUARIO_A)          // registra/loguea (usuarios.js L9-15)
  const numero = numeroUnico()                              // número que no se repite (usuarios.js L18)
  let id
  try {
    const alta = await request.post(`${API}/api/mesas`, { headers: auth(token), data: { numero, capacidad: 4 } })
    expect(alta.status()).toBe(201); id = (await alta.json()).id
    expect((await listar(request, token)).some((m) => m.numero === numero)).toBe(true)   // L20 aparece
    const baja = await request.delete(`${API}/api/mesas/${id}`, { headers: auth(token) })
    expect(baja.status()).toBe(204)                                                      // L23
    expect((await listar(request, token)).some((m) => m.numero === numero)).toBe(false)  // L24 desapareció
  } finally { if (id) await request.delete(...) }          // L26 limpieza
})
```
Endpoints: `POST/GET/DELETE /api/mesas` (+ register/login). Entorno: `API_BASE_URL` = `vars.QA_API_URL` → API de QA, base `app_qa`. Verifica persistencia real: 201 → aparece → 204 → desaparece. Robusto por número único y `finally`.
**Mostrarlo.** Editor L11; job `integracion` muestra `3 passed`.
**Decir.** "Llama POST, GET y DELETE de `/api/mesas` contra QA y verifica 201, que aparece, 204 y que desaparece, con número único y limpieza."

### 1.11 Frameworks
| | Backend | Frontend |
|---|---|---|
| Runner | pytest 9.0.3 (`requirements.txt` L9) | vitest `latest` (`package.json` L23) |
| Dobles | `unittest.mock`, `monkeypatch` | `vi.fn()` |
| Cobertura | pytest-cov 7.0.0 (`requirements-dev.txt` L2) | @vitest/coverage-v8 ^5.0.5 (L21) |
| Integración/e2e | — | @playwright/test ^1.64.0 (L20) |
Honestidad: en el front hay varias dependencias en `"latest"`; la reproducibilidad la da `package-lock.json` (`npm ci`, Dockerfile L4).
**Decir.** "pytest y pytest-cov en el back, vitest con coverage-v8 en el front, Playwright para integración y e2e."

### 1.12 Umbral de cobertura
- **Backend**: `backend/.coveragerc` L13 `fail_under = 70`, con `branch = True` (L2) → métrica combinada línea+rama. **Frontend**: `frontend/vite.config.js` L19 `thresholds` 75 en statements/branches/functions/lines. Hoy medí el front: branches **85,24 %** (la más baja).
- **Si no se cumple**: el comando sale ≠ 0 → `docker run` falla (el step usa `set -o pipefail`, L40) → job rojo → `build-backend`/`build-frontend` son required checks (`strict: true`) → no se mergea, y la imagen no se publica (viene después, L73).
- **Justificación** (`decisiones.md` TP5 §4, L390): colchón de ~10–12 puntos; 75–80 % pegado a la medición rompe con cualquier refactor.
- **Ver el reporte**: Actions → corrida → pestaña *Summary* (bloques "Coverage — backend/frontend", L45–53 y L126–134) y sección *Artifacts*: `coverage-report-backend` (`htmlcov/index.html`) y `coverage-report-frontend`.
**Decir.** "Back 70 en `.coveragerc`, front 75 en `vite.config.js`. Si baja, el job queda rojo, es check obligatorio y no se mergea ni se publica. Dejé ~10 puntos de colchón para que el gate frene sin molestar."

### 1.13 ¿Por qué el umbral del back era "sólo líneas"?
**Corrección de la premisa**: no es sólo líneas. `.coveragerc` L2 `branch = True` → un único porcentaje **combinado**; lo que no hay es un umbral **separado** para ramas (el front sí).
**Teoría.** Línea: ¿se ejecutó? Rama: ¿se tomó cada salida? En `if active or future:` (`mesas.py` L69), un test que entra al `if` cubre 100 % de líneas pero 50 % de ramas (nunca probó el "falso").
**Evidencia.** `decisiones.md` L392: línea pura 85 %, rama pura 55 %; la combinada (70 mínimo) lo esconde.
**Para exigir ramas**: coverage.py no permite piso sólo-ramas; hay que leer `branch-rate` de `coverage.xml` (ya se genera, `Dockerfile` L16) en un step nuevo de `build-backend` y antes subir la cobertura de ramas (hoy ~55 %) o nace en rojo.
**Mostrarlo.** `.coveragerc` L2 y L13; artefacto `htmlcov` → `mesas.py` con líneas "partial".
**Decir.** "Mide líneas y ramas combinadas con un solo umbral de 70. Documenté que por ramas solas está en 55 %. Para exigirlo habría que leer el `branch-rate` del XML en un step nuevo."

---

## 2. Imágenes y contenedores (TP7)

### 2.1 ¿Cuántas imágenes? ¿Son las mismas?
**Concepto.** Imagen = artefacto inmutable en un registry, referenciada por etiqueta. Si cada ambiente construyera la suya, lo que corre podría diferir de lo testeado.
**En el repo.** 2 Dockerfiles → **2 imágenes publicadas**: `ghcr.io/lucasrodrich/ingsoft3-tp01-backend:sha-<commit>` y `…-frontend:sha-<commit>` (`ci.yml` L80, L156), sólo con push a main (L77, L155). Además cada job construye la etapa `test` (`push: false`) que no se publica. **QA y PROD ejecutan las mismas**: `deploy-qa` (L178–179) y `deploy-prod` (L310–311) arman la misma etiqueta con `github.sha`. 4 servicios en Render las ejecutan.
**Mostrarlo.** GitHub: tu perfil → *Packages* → `ingsoft3-tp01-backend`/`-frontend` → versiones `sha-…` (sin `latest`). Cruzar con el `sha` de `curl https://restoflow-api-prod.onrender.com/health`.
**Decir.** "Dos imágenes en ghcr.io etiquetadas con el SHA del commit; QA y PROD ejecutan exactamente las mismas y cambia sólo la configuración."

### 2.2 ¿Cómo se construye?
**`backend/Dockerfile`** (multi-stage, 3 etapas):
| Líneas | Qué hace |
|---|---|
| L2 `FROM python:3.13-slim AS build` | etapa 1, base liviana |
| L3–5 | copia sólo `requirements.txt` (cachea la capa) e instala con `pip --prefix=/install --no-cache-dir` en un directorio aparte |
| L8–14 `AS test` | instala `requirements-dev.txt` (pytest-cov), copia `app`, `tests`, `.coveragerc` |
| L15–17 `ENTRYPOINT` | `python -m pytest tests/ -v --cov` y reportes XML/HTML/JUnit en `/out`; **no viaja a producción** |
| L20–22 | etapa final; `PYTHONDONTWRITEBYTECODE`/`PYTHONUNBUFFERED` |
| L23–24 | `COPY --from=build /install /usr/local` (dependencias) y `COPY app` (sin tests) |
| L27–28 | `ARG GIT_SHA` → `ENV GIT_SHA`; al final para no invalidar el cache de las capas de arriba |
| L29–30 | `EXPOSE 8080` y `CMD uvicorn app.main:app --host 0.0.0.0 --port 8080` |

**`frontend/Dockerfile`**:
| Líneas | Qué hace |
|---|---|
| L1–6 `node:22-alpine AS build` | copia `package*.json`, `npm ci` (versiones del lockfile), copia el código, `npm run build` (Vite genera `/app/dist`) |
| L11–12 `FROM build AS test` | reutiliza dependencias y código; `ENTRYPOINT npx vitest run --coverage` |
| L14–16 `nginx:1.27-alpine` | imagen final: plantilla de nginx en `/etc/nginx/templates/` y `dist` en `/usr/share/nginx/html` |
| L17–18 | `ENV BACKEND_URL` y `DNS_RESOLVER` por defecto (valores de compose) |
| L20 | `HEALTHCHECK` con `wget` al propio nginx |
La imagen final no tiene Node ni `node_modules`: por eso es chica. Workflow: `ci.yml` L73–89, `build-push-action` con `build-args: GIT_SHA`, cache `type=gha`, `provenance/sbom: false`; antes login a ghcr con `GITHUB_TOKEN` (`packages: write`, L14).
**Mostrarlo.** Dockerfile + job `build-backend` step "Construir y publicar la imagen del backend" (líneas `CACHED`).
**Decir.** "Multi-stage: la imagen final lleva sólo lo necesario y los tests no viajan. El workflow la construye con el SHA de build-arg y la publica en ghcr.io desde main."

### 2.3 ¿Dónde está la conexión front ↔ back?
Front llama con ruta relativa (`frontend/src/api/client.js` L29: `` fetch(`/api${path}`) ``). **nginx** reenvía: `frontend/default.conf.template` L10–11 (`resolver ${DNS_RESOLVER}`, `set $backend_api ${BACKEND_URL}`), L13–14 `location /api/ { proxy_pass $backend_api; }`, L22 `/health`. Las variables se sustituyen al **arrancar** el contenedor. Valores: compose `http://backend:8080` + DNS `127.0.0.11` (`Dockerfile` L17–18); Render: URL de la API del ambiente + `8.8.8.8`. `proxy_set_header Host $proxy_host` (L16) evitó un 508 Loop Detected.
**Mostrarlo.** Template L10–14; DevTools → Network en el front de QA: `/api/auth/login` sale del mismo dominio del front; `curl <front>/health` devuelve el JSON del back.
**Decir.** "El front llama a `/api` relativo y nginx lo reenvía a `BACKEND_URL`, que se lee al arrancar. La imagen no trae ninguna dirección grabada."

### 2.4 ¿Cómo coinciden front y back en Render?
Repo: plantilla de nginx (L7–11), orden de deploy API→front con el mismo commit (`ci.yml` L180–181), espejo en Terraform (`infra/main.tf` L101: `BACKEND_URL = render_web_service.api.url`). **Panel de Render *(deducido)***: cada servicio → **Environment**: front-qa `BACKEND_URL=https://restoflow-api-qa.onrender.com`, front-prod `…api-prod…`, `DNS_RESOLVER=8.8.8.8`; las APIs tienen `DATABASE_URL`, `JWT_SECRET`, y `SENTRY_DSN` sólo PROD. **Mostrarlo**: Render → servicio → Environment → `BACKEND_URL`, QA vs PROD; pestaña *Events* ("Triggered via Deploy Hook … sha-…"); `<front>/health` devuelve el `sha` de su API.
**Límite a reconocer.** `/health` devuelve sólo `status` y `sha` (`health.py` L17): no trae nombre de ambiente, y QA y PROD corren el mismo `sha`. Un front de PROD con el `BACKEND_URL` de QA **no lo delata el smoke**; se ve entrando al front (datos/usuarios de QA) o en Render → Environment → `BACKEND_URL`.
**Decir.** "La imagen del front no sabe a qué API apunta: lo dice `BACKEND_URL` en cada servicio de Render. QA apunta a la API de QA y PROD a la de PROD."

### 2.5 Compose
`docker-compose.yml`: `db` (L2–16: `postgres:17-alpine`, puerto 5433→5432, volumen `db_data`, healthcheck `pg_isready`); `backend` (L18–42: `DB_HOST: db`, healthcheck a `/health`, `depends_on: db: service_healthy`); `frontend` (L44–51: `3000:80`, `depends_on: backend: service_healthy`). Sin red explícita: Compose crea una por defecto y se resuelven por nombre de servicio (`db`, `backend`). Navegador → `localhost:3000` (nginx) → `/api` → `http://backend:8080`. `docker-compose.registry.yml` usa `image:` fijo en `:v0.1.0` (no `sha-…`).
**Mostrarlo.** `cp .env.example .env && docker compose up --build`, `docker compose ps` (healthy), `http://localhost:3000`.
**Decir.** "Red por defecto y DNS por nombre; `depends_on` con healthcheck ordena db → backend → front."

### 2.6 Build once, deploy many
**Concepto.** Se construye una vez (tras pasar tests), se etiqueta con el SHA y esa misma imagen se promueve; sólo cambia la configuración. En el TP6 Render reconstruía por ambiente.
**En el repo.** Los jobs `build-*` publican (L73, L151); `deploy-qa` (L173–181) y `deploy-prod` (L305–313) hacen:
```bash
IMG_API="ghcr.io/${{ github.repository }}-backend:sha-${{ github.sha }}"
curl -fsS --get --data-urlencode "imgURL=$IMG_API" "$HOOK_API"
```
Garantías: etiqueta = SHA completo publicada una vez; sin `latest`; `/health` devuelve el `sha` grabado dentro de la imagen (Dockerfile L27–28) y el smoke de ambos lo compara (L203, L332); el digest en Render coincide con ghcr. Límite: la "fuente" configurada en Render es una imagen fija; lo que corre lo decide cada deploy con `imgURL` (*Manual Deploy* retrocedería: no se usa). Matiz: la **etiqueta** `sha-…` en `imgURL` decide qué descarga Render (lo decide el pipeline, Render no busca "la última"); el **SHA grabado en la imagen** sirve para *verificar* qué corre. Esa verificación ocurre sólo en el smoke, justo después de cada deploy: no es monitoreo continuo, y un *Manual Deploy* hecho a mano no se bloquea (se evita por proceso) y se vería recién en el próximo smoke o consultando `/health`.
**Mostrarlo.** Corrida `37878408979`: steps de `deploy-qa` y `deploy-prod` con las mismas etiquetas; Render → *Events*.
**Decir.** "Construyo una vez, publico `sha-<commit>` y QA y PROD reciben el mismo `imgURL`. Lo compruebo porque `/health` devuelve el SHA grabado en la imagen y el smoke lo compara."

---

## 3. Ambientes QA y PROD

### 3.1 Misma imagen, ¿dónde está la variable de la URL?
Es **`BACKEND_URL`** (+ `DNS_RESOLVER`); se lee en `frontend/default.conf.template` L11 y L10 (la imagen oficial de nginx hace `envsubst` de `/etc/nginx/templates/*.template` al iniciar). Por eso el mismo `sha-…` sirve en los dos ambientes. En el backend cambian por servicio `DATABASE_URL` (`config.py` L20), `JWT_SECRET` (L17), `CORS_ORIGINS` (L28), `SENTRY_DSN` (`main.py` L16, sólo PROD). **Ver el valor**: Render → `restoflow-front-qa` → Environment → `BACKEND_URL`; repetir en el de PROD *(deducido)*.
**Por qué distintos por ambiente.** Si `JWT_SECRET` fuera igual en QA y PROD, quien lo obtuviera de QA (más expuesto) podría **fabricar tokens válidos** (incluso con rol admin) y un token de QA serviría en PROD. Un secreto por ambiente limita el daño.
**Decir.** "La variable es `BACKEND_URL`, leída por nginx al arrancar; cada servicio de Render tiene la suya, sin reconstruir la imagen."

### 3.2 ¿Cómo distingue Render PROD y QA?
Servicios separados con variables propias; hooks de deploy distintos guardados como **secrets de environment** (confirmado): `qa` → `RENDER_HOOK_API_QA`, `RENDER_HOOK_FRONT_QA`; `Production` → `RENDER_HOOK_API_PROD`, `RENDER_HOOK_FRONT_PROD`. Un job sólo lee los secrets de su environment (`ci.yml` L167, L296); los de PROD no se leen hasta que el revisor aprueba. URLs = variables del environment. Auto-Deploy en *Off*. **Mostrarlo**: Settings → Environments (nombres de secrets; valores no visibles); Render → Environment y Settings → Deploy Hook (no mostrar la URL).
**Decir.** "Son servicios distintos con la misma imagen: cada uno con sus variables, su base y su deploy hook, guardado como secret del environment correspondiente."

### 3.3 ¿Qué cambia entre QA y PROD?
| | QA | PROD |
|---|---|---|
| Imagen | `sha-<commit>` | **la misma** |
| URLs | `restoflow-api-qa` / `restoflow-front-qa` | `restoflow-api-prod` / `restoflow-frontend-prod` |
| Base (Neon) | `app_qa` | `app_prod` |
| Secrets | hooks `*_QA` | hooks `*_PROD` |
| Aprobación | no | **Required reviewers** (1 revisor, confirmado) |
| Tests | smoke + integración + e2e | sólo smoke |
| Usuarios de prueba | `smoke-qa@…`, `e2e-a/b@restoflow-e2e.dev` | `smoke-prod@…` |
| Sentry | apagado | activo |
| Monitor | no | UptimeRobot sobre `/health` |
| Concurrencia | — | `deploy-prod`, sin cancelar (L299–301) |
**Por qué en PROD sólo smoke.** Integración y e2e **crean y modifican datos** (mesas, usuarios): contra PROD ensuciarían datos reales. Se prueba a fondo en QA y a PROD llega la misma imagen; el smoke verifica lo que sí difiere (commit correcto, `DATABASE_URL` y `JWT_SECRET` de PROD: registra/loguea `smoke-prod` y lee un endpoint). **Queda sin cubrir**: datos reales/anómalos, `CORS_ORIGINS`, que cada front apunte a su API. Los hooks de PROD están en el environment `production` para que ningún otro job (QA, PRs) pueda leerlos hasta que el revisor apruebe.
**Mostrarlo.** Settings → Environments → `qa` (sin reglas) vs `Production` (Required reviewers); en una corrida, botón "Review deployments".
**Decir.** "Misma imagen; cambian URLs, base, hooks, aprobación manual en PROD, los tests (integración y e2e sólo contra QA) y que Sentry y el monitor están en PROD."

### 3.4 Conexión a Neon
El backend lee **`DATABASE_URL`** en `backend/app/config.py` L20 (si falta, arma una con `DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME`, L22–27, que es lo que usa compose) y la pasa a `create_engine` (`database.py` L11). Formato: `postgresql+psycopg://user:clave@host/base?sslmode=require` (`infra/main.tf` L63). En cada ambiente el valor lo da la variable **`DATABASE_URL` del servicio de API en Render**; **no está en el repo ni en secrets de GitHub** (allí sólo hooks). **Neon** *(deducido)*: console.neon.tech → proyecto → **Connect** → elegir database `app_qa`/`app_prod` y role → copiar (cambiar prefijo a `postgresql+psycopg://`). **Render**: servicio API → Environment → `DATABASE_URL` (ojo con mostrar la clave).
**Por qué fuera del repo.** La cadena trae usuario + clave + host de la base: quien la vea (el repo y su historial son visibles, y hay bots que rastrean GitHub) podría conectarse **directo a Neon**, salteando login y validaciones de la API, y leer/modificar/borrar datos. Borrar el archivo no alcanza (queda en el historial): hay que **rotar** la clave. En compose, `DB_HOST/DB_USER/…` del servicio `backend` son las piezas con que `config.py` L22–27 arma la URL; coinciden con `POSTGRES_*` del servicio `db`, que es quien crea la base.
**Decir.** "El back lee `DATABASE_URL` en `config.py` línea 20. El valor lo cargo en cada servicio de API de Render: la cadena de `app_qa` en QA y la de `app_prod` en PROD."

### 3.5 Datos o usuarios distintos
Tablas `usuarios` (`id, nombre, email, password_hash, created_at`) y `mesas` (`models/mesa.py`). Por diseño QA tiene `e2e-a@restoflow-e2e.dev` (contraseña `e2e-password-123`, `usuarios.js` L5–7) y `smoke-qa@restoflow-smoke.dev`; PROD tiene `smoke-prod@restoflow-smoke.dev` (`ci.yml` L322). **En vivo**: loguearse con `e2e-a` en el front de QA (entra) y en el de PROD (falla); despertar con `/health` antes. **Neon → SQL Editor**, elegir base `app_qa`, luego `app_prod`:
```sql
SELECT current_database();
SELECT id, nombre, email, created_at FROM usuarios ORDER BY id;
SELECT m.numero, m.capacidad, u.email FROM mesas m JOIN usuarios u ON u.id = m.user_id;
```
Prueba extra: crear una mesa 9999 en QA y `SELECT * FROM mesas WHERE numero = 9999` en `app_prod` → 0 filas. *(No pude ver el contenido real de las bases.)*
**Decir.** "Las bases `app_qa` y `app_prod` están separadas: el usuario `e2e-a` sólo existe en QA y el mismo `SELECT` en el SQL Editor da listas distintas."

---

## 4. Seguridad (TP9)

### 4.1 y 4.2 Las tres herramientas y sus diferencias
| | **CodeQL** | **Dependabot** | **Push protection** |
|---|---|---|---|
| Qué analiza | **mi código** y mis workflows | **mis dependencias** (pip, npm, actions, docker, terraform) | **secretos** en un `git push` |
| Tipo | estático (SAST) | composición (SCA) contra base de advisories | patrones de credenciales |
| Cuándo | PR, push a main, semanal | semanal + al publicarse un advisory | al hacer push (antes de entrar) |
| Produce | alerta + check `CodeQL` en el PR | **PR** de actualización + alerta | **bloqueo** del push |
| Dónde en mi repo | default setup (sin archivo): lenguajes actions, JS/TS, python | `.github/dependabot.yml` (6 entradas, weekly) + security updates `enabled` | `secret_scanning` y `push_protection` `enabled` |
Hallazgo real de CodeQL: 4 `missing-workflow-permissions` en `ci.yml`, corregidas en #66 (`permissions: {}` L164/L293, `contents: read` L224/L258): hoy 4 *fixed*, 0 abiertas. Límites: push protection no ve `JWT_SECRET`/clave de Postgres (los cubre `.gitignore`, secrets por environment); Dependabot no ve fallas sin CVE ni mi código; CodeQL no ve lógica de negocio.
**Mostrarlo.** Security → Code scanning (filtro closed) · Security → Dependabot · Security → Secret scanning · Settings → Advanced Security (los tres interruptores). En un PR de Dependabot (#80) se ven juntos `CodeQL` y los `build-*`.
**Decir.** "CodeQL analiza estáticamente mi código; Dependabot vigila el código ajeno que importo; push protection bloquea secretos antes de que entren. Alerta, PR y bloqueo respectivamente."

### 4.3 PRs de Dependabot: major, minor y de seguridad
**SemVer.** patch (7.18.2→7.18.4): bugs, riesgo bajo · minor (8.2.1→8.3.5): funcionalidad compatible, riesgo medio-bajo · **major** (Node 22→26, `checkout` 6→7): puede romper, leer changelog y probar. En `0.x` (FastAPI 0.116→0.161) un minor puede romper.
**PRs del repo** (22 en total; `gh pr list --author "app/dependabot" --state all`): mergeados #58 (react-router-dom, patch), #75 (vite, minor), #80 (vitest, patch); cerrados #59, #60 (pyjwt, seguridad), #63, #64, #65; abiertos 14, entre ellos majors #51 (node 26), #50/#52/#54 (actions) y #49 (python 3.14), y #82 (fastapi 0.x).
**Qué pasa al mergear.** En el PR sólo corren `build-*` y `CodeQL`; tras el merge corre toda la cadena (QA, integración, e2e) y PROD espera mi aprobación: hay tres filtros antes de producción. Minor/patch con cadena verde: mergeable tras leer el changelog. Major: no de memoria; changelog, breaking changes, probar. **De seguridad**: sube de prioridad: leer el advisory (severidad, si el código vulnerable se usa), pasar la cadena y mergear rápido; si hay varios, juntarlos (hice #73 con PyJWT crítica, pytest major, undici, source-map-js; pytest 9 lo corrí local, 31/31).
**Mostrarlo.** Pull requests → filtro `author:app/dependabot` (sacar `is:open`).
**Decir.** "Patch arregla bugs, minor suma compatible, major puede romper. Los chicos con cadena verde los mergeo leyendo el changelog; los major los analizo; los de seguridad los priorizo y, si son varios, los junto en un solo PR como el #73."

### 4.4 Cómo confío en un PR de Dependabot
**Caso #58**: `react-router-dom` 7.18.2→7.18.4 (patch). Toca sólo `package.json` y `package-lock.json`; el cuerpo trae las release notes (sin cambios incompatibles). Checks en el PR: `build-backend` ✔, `build-frontend` ✔, `CodeQL`; los deploys quedan *skipped*. **Piezas que dan confianza**: (1) tests unitarios + umbral (TP5); (2) required checks + `strict: true` (TP4); (3) `npm ci` con lockfile: se prueba lo que se instala; (4) smoke + integración + **e2e en Chromium** que usa el router de verdad (TP6/7), el motivo por el que me animé; (5) aprobación manual a PROD, Sentry y monitor (TP6/9). Límite: no veo lo que queda fuera de los 6 flujos (reservas, pedidos). Momento: en el PR sólo corren `build-*` y CodeQL; el e2e corre **después del merge**, contra QA. Si falla, QA queda con la versión rota pero `deploy-prod` tiene `needs: e2e` (L294): PROD no recibe el cambio ni se pide aprobación. Orden de prioridad: patch/minor con cadena verde (leyendo el changelog) antes que major (breaking changes, ver dónde aparece en Dockerfile y `ci.yml`, probar); si es de seguridad, sube de prioridad pero igual pasa por la cadena.
**En `decisiones.md`**: TP9 §2 (L631–633): #58, patch, verificado por la cadena completa, llegó a PROD con `154171f`; y que prender Dependabot destapó alertas viejas que junté en #73. **No** anoté #75 ni #80: conviene agregar dos líneas.
**Mostrarlo.** PR #58 → Conversation (release notes), Files changed (sólo manifiestos), Checks.
**Decir.** "Confío porque sólo toca el manifiesto y el lockfile, y porque lo valida todo lo que armé: tests y umbral frenan el merge, el e2e navega la app real en QA y PROD requiere mi aprobación."

---

## 5. Monitoreo

### 5.1 ¿Por qué el monitor es externo?
**Concepto.** Si el monitoreo vive en la infraestructura que se cae, cae con ella y nadie avisa justo cuando hace falta. Uno externo consulta como un usuario y detecta caídas totales, DNS o del proveedor.
**En el repo.** Monitorea `/health` de **PROD** (`https://restoflow-api-prod.onrender.com/health`). `backend/app/routers/health.py` L11–19:
```python
@router.api_route("/health", methods=["GET", "HEAD"])      # HEAD porque UptimeRobot free lo usa (antes daba 405, PR #67)
def health():
    try: with SessionLocal() as db: db.execute(text("SELECT 1"))   # L14 prueba la base
         return {"status": "healthy", "sha": ...}                   # L17
    except Exception: return JSONResponse(status_code=503, ...)    # L19
```
Test: `test_reservas_ownership_dashboard.py` L52. **Evidencia** (`decisiones.md` L637–642): caída provocada 20/10, DOWN **19:23:15** (503), UP **19:28:19** (5 min 4 s). Primer intento sin alerta (3 min entre dos chequeos de 5). Detección ~1 min con suerte, hasta ~5. Hoy el monitor está **pausado** (para no consumir las 750 h de Render).
**Mostrarlo.** UptimeRobot → Monitors → el de PROD *(nombre deducido)* → Response times, Latest incidents/Logs (Down 19:23:15, Up 19:28:19), Alert contacts. Resumir unos minutos antes. `curl -I <api-prod>/health` → 200.
**Cómo se conecta.** UptimeRobot no tiene acceso a Neon, Render ni al código: sólo pide la URL pública `/health`. El `SELECT 1` (L14) lo hace **mi backend** con su `DATABASE_URL` y lo traduce a 200/503. En el repo no hay nada de UptimeRobot (se configura en su panel). **Límites**: ve disponibilidad, no corrección (un bug en reservas con `/health` verde no se detecta; eso lo atrapan los tests antes del deploy); granularidad de 5 min; hoy pausado. **No hay tests programados**: `ci.yml` sólo se dispara con `pull_request` y `push` a main (L3–7), sin `schedule`; los `schedule` del repo son los de `dependabot.yml`.
**Decir.** "Es externo porque si viviera en la misma infraestructura caería junto con ella. UptimeRobot hace HEAD cada 5 minutos al `/health` de producción, que hace un `SELECT 1` y da 503 si la base falla. En la caída provocada lo marcó DOWN a las 19:23:15."

---

## 6. Pregunta para el repo

### 6.1 "Algunas estáticas, otra busca código maligno"
- **CodeQL** = análisis **estático** (SAST): lee mi código y workflows sin ejecutarlos.
- **Dependabot** = revisa **vulnerabilidades en dependencias** (SCA); es lo más parecido a "código maligno", aunque sólo si el problema ya fue reportado.
- **Push protection** = **bloquea secretos** en el push; no analiza código.
- Push protection actúa **por patrones** de credenciales conocidas (tokens de proveedores): una clave de Postgres o un `JWT_SECRET` genéricos pueden no detectarse; ahí cubren `.gitignore` y guardar valores en variables/secrets fuera del repo.
- **Ninguna es un antivirus**: un paquete malicioso nuevo, aún no reportado, no lo detecta ninguna; lo mitigo con versiones fijadas (`==`, lockfile con `npm ci`) y con tests/QA/aprobación como red.
**Mostrarlo.** Security → Code scanning / Dependabot / Secret scanning y Settings → Advanced Security.
**Decir.** "CodeQL es la estática; Dependabot cubre lo de 'código vulnerable' en dependencias; push protection frena secretos. Ninguna detecta malware nuevo no reportado."

---

## Apéndice – Verificar antes de la defensa
1. Aprobar/rechazar las dos corridas con `deploy-prod` pendiente; reanudar UptimeRobot.
2. Agregar #75 y #80 a `decisiones.md` TP9 §2.
3. Cifra de cobertura backend: `.coveragerc` L11 dice 80,8 %, `decisiones.md` dice 82,7 %; mirar el summary de la última corrida.
4. Confirmar en los paneles los nombres de servicios, bases y monitor marcados *(deducido)*.
