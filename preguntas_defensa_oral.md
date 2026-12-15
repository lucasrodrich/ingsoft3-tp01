# Preparación de la defensa oral – Proyecto Final Ingeniería de Software III

## 0. Instrucciones para Claude Code (leer antes de empezar)

### 0.1 Contexto

Este documento contiene las preguntas que tomaron en la defensa oral del proyecto final de Ingeniería de Software III (UCC). El proyecto es **este repositorio**: una app fullstack que se fue construyendo a lo largo de 9 trabajos prácticos (TP1 a TP9), todos sobre el mismo repo. Cada TP quedó cerrado con un tag y una release: **TP1 → `v1.0.0`, TP2 → `v2.0.0`, … TP9 → `v9.0.0`**. El archivo `decisiones.md` tiene una sección por TP con las decisiones tomadas y su justificación.

Temas por TP que aparecen en las preguntas:

- **TP2**: Dockerfile (multi-stage) y `docker-compose`.
- **TP4**: pipeline de CI en GitHub Actions.
- **TP5**: tests unitarios, mocks/stubs/fakes, cobertura y umbral que frena el merge.
- **TP6**: CD con ambientes QA y PROD, smoke test, aprobación manual, base de datos en Neon, deploy en Render.
- **TP7**: la imagen inmutable que viaja por el pipeline (registry), tests de integración y tests e2e.
- **TP9**: seguridad (CodeQL, Dependabot, push protection) y monitoreo externo (UptimeRobot o Better Stack) + Sentry.

### 0.2 Objetivo

Quiero poder responder **cada pregunta en voz alta y mostrar la evidencia en vivo**. Para eso necesito, por cada pregunta, una explicación clara del concepto **aplicada a mi repositorio**, y la ubicación exacta de dónde se ve: archivo, líneas, workflow, job, step, o la pantalla de un servicio externo.

### 0.3 Cómo investigar el repo

- Recorré el repo completo antes de responder: `git ls-files`, la carpeta `.github/workflows/`, los Dockerfiles, el `docker-compose`, la configuración de nginx (si existe), los proyectos/carpetas de tests, `decisiones.md` y el `README`.
- Usá `grep`/`rg` para encontrar lo que pida cada pregunta (por ejemplo: `Mock`, `Moq`, `NSubstitute`, `vi.fn`, `vi.mock`, `Threshold`, `thresholds`, `smoke`, `playwright`, `cypress`, `DATABASE_URL`, `ConnectionStrings`, `BACKEND_URL`, `imgURL`, `ghcr.io`, `dependabot`, `codeql`, `health`).
- Usá `git tag` y `git show v7.0.0` / `git show v9.0.0` si necesitás ver el estado del repo al cierre de un TP.
- Si tenés `gh` disponible, usalo para lo que vive en GitHub y no en los archivos: `gh pr list --author app/dependabot --state all`, `gh pr view <n>`, `gh run list`, `gh run view <id>`, `gh api repos/{owner}/{repo}/environments`, `gh release list`.

### 0.4 Formato obligatorio de cada respuesta

Para **cada** pregunta respondé con esta estructura:

1. **Concepto (teoría)**: explicación clara y completa, sin dar nada por sabido, en mis palabras de estudiante. Si la pregunta compara cosas (por ejemplo unitario vs. integración vs. e2e), hacé una tabla comparativa.
2. **En mi repositorio**: dónde se ve concretamente.
   - Ruta del archivo y número de líneas (por ejemplo `backend.Tests/ServicioTests.cs`, líneas 24–41).
   - El fragmento de código relevante copiado tal cual, en un bloque de código.
   - Explicación línea por línea de qué hace ese fragmento y por qué responde la pregunta.
   - Si interviene un workflow, indicá archivo, job y step por nombre.
3. **Cómo mostrarlo en la defensa (paso a paso)**: los clics o comandos exactos para llegar a la evidencia en vivo:
   - En el editor: qué archivo abrir y a qué línea ir.
   - En GitHub web: la ruta de navegación completa (por ejemplo *Repositorio → Actions → workflow "CD" → última corrida → job "deploy-qa" → step "Smoke test"*).
   - En servicios externos (Render, Neon, UptimeRobot/Better Stack, Sentry, registry de imágenes): la ruta de navegación completa en el panel y qué dato mirar ahí. Vos no podés ver esos paneles, así que deducí lo que corresponda a partir de lo que el repo referencia (nombres de servicios, variables, URLs) y aclaralo.
4. **Respuesta corta para decir en voz alta**: 3 a 5 oraciones que resuman la respuesta.

### 0.5 Reglas

- **No inventes.** Si algo que la pregunta da por hecho no existe en el repo (por ejemplo, no hay test de integración, no hay mock, el umbral no mira ramas), decilo explícitamente y explicá qué faltaría y dónde iría.
- Si algo **no está en el repo** porque se configura en un panel externo (variables de entorno en Render, datos en Neon, el monitor externo), decilo y dame los pasos para encontrarlo en ese panel.
- Si hay más de un lugar donde se ve algo (backend y frontend, QA y PROD), mostrá todos.
- Respetá la estructura de secciones de este documento.

### 0.6 Entregable

Escribí todas las respuestas en un archivo nuevo en la raíz del repo llamado **`defensa-respuestas.md`**, con la misma numeración de este documento. No modifiques ningún otro archivo del repo.

---

## 1. Testing

### Preguntadas a todos

**1.1** Mostrar un test unitario con mock.
- Ubicá un test unitario que use un mock (o stub/fake).
- Señalá: la línea donde se crea el doble, la línea donde se configura su comportamiento, la línea donde se ejecuta el código bajo prueba y la línea del assert o la verificación de la interacción.
- Explicá por qué ese doble hace que el test sea unitario (aislamiento de la dependencia).

**1.2** Saber dónde está tu archivo de tests.
- Listá todos los archivos y carpetas de tests del backend y del frontend, con su ruta.
- Explicá cómo se ejecutan localmente (comando exacto) y en qué job/step del pipeline corren.

### Preguntadas a casi todos

**1.3** Test unitario vs. integración vs. e2e: diferencias, cuándo se usa cada uno y de dónde consulta cada uno.
- Tabla comparativa: qué prueba, contra qué corre (código aislado, api desplegada con base real, la app desde el navegador), velocidad, fragilidad, en qué etapa del pipeline se ejecuta.
- Para cada tipo, mostrá dónde está en mi repo y contra qué URL o entorno consulta (por ejemplo, la URL de QA que usan integración y e2e, y de dónde sale esa URL en el workflow).

**1.4** ¿Qué es un smoke test y cómo se usa?
- Concepto y diferencia con los e2e.
- Ubicá el smoke test en el workflow de CD: archivo, job, step, el comando exacto (curl a `/health` u otro endpoint), los reintentos con espera y qué pasa si falla.
- Pasos para ver una corrida real del smoke test en *Actions*.

### Otras

**1.5** ¿Qué es un mock y dónde lo ves en tu código?
- Concepto y la línea exacta del código donde aparece.

**1.6** Stub vs. mock vs. fake (dobles de prueba): qué es cada uno.
- Definición de cada uno con un ejemplo.
- Indicá cuáles de los tres uso en mi repo y dónde. Si alguno no lo uso, decilo y explicá cómo se vería en mi código.

**1.7** ¿Qué son los tests e2e y los de integración, y dónde se pueden ver en el código?
- Ruta de cada suite, framework usado (Playwright/Cypress u otro), configuración y en qué job/step del pipeline corren.

**1.8** Teoría de cada tipo de test (unitario, stub/mock/fake, integración, e2e) y dónde está el código de cada uno.
- Resumen integrador con la ubicación de cada uno.

**1.9** ¿Por qué existen los tests de integración si en los e2e ya probás la base de datos?
- Explicá qué ve la integración que no ven ni el unitario ni el e2e.
- Dá un ejemplo concreto de un cambio de una línea en mi código que solo atraparía la integración.
- Explicá qué diagnóstico da tener las dos capas (por ejemplo, integración verde y e2e roja).

**1.10** Mostrar y explicar un test de integración propio.
- Elegí uno, mostralo completo y explicá qué endpoint llama, contra qué entorno y qué verifica.

**1.11** ¿Qué framework (de testing) usaste?
- Frameworks de backend y frontend (unitarios, mocks, cobertura, integración, e2e), con la evidencia en los archivos de dependencias (`.csproj`, `package.json` u otros) y sus versiones.

**1.12** Tests y umbral de cobertura: cómo funciona.
- Dónde está configurado el umbral en backend y frontend (archivo y línea), qué número es, sobre qué métrica (líneas, ramas o las dos) y qué pasa en el pipeline si no se cumple.
- Qué justificación dejé en `decisiones.md`.
- Pasos para ver el reporte de cobertura de una corrida en *Actions* (summary y artefacto).

**1.13** ¿Por qué en el backend el análisis/umbral de cobertura era solo por líneas y no por ramas (branch)?
- Diferencia entre line coverage y branch coverage, con un ejemplo de un `if`.
- Mostrá la configuración exacta del umbral del backend y por qué mira solo líneas.
- Explicá qué habría que cambiar para que también mire ramas.


## 2. Imágenes y contenedores (TP7)

**2.1** ¿Cuántas imágenes construís en el TP7? ¿Son las mismas o no? ¿Cómo funciona eso?
- Contá las imágenes que construye el pipeline (Dockerfiles y steps de build), con qué nombre y tag se publican y en qué registry.
- Explicá si la misma imagen es la que corre en QA y en PROD.
- Pasos para ver las imágenes publicadas en el registry (por ejemplo, en GitHub: perfil → *Packages*).

**2.2** ¿Cómo se construye la imagen?
- Recorré el Dockerfile línea por línea (etapas del multi-stage) y el step del workflow que la construye y la publica.

**2.3** ¿Dónde está la conexión de las imágenes?
- Explicá cómo se conecta la imagen del frontend con la del backend (proxy de nginx, variable de entorno, URL relativa, etc.) y mostrá el archivo exacto.

**2.4** ¿Cómo hacen para levantar el back y el front al mismo tiempo y que en Render coincidan (se conecten)?
- Explicá cómo el frontend desplegado en Render sabe dónde está el backend de su mismo ambiente.
- Mostrá qué parte está en el repo y qué parte se configura en el panel de Render, con los pasos para verlo.

**2.5** ¿Cómo se conecta el backend con el frontend? (docker compose y Dockerfile)
- Mostrá el `docker-compose` (servicios, redes, puertos, variables, `depends_on`) y la configuración que hace que el front le hable al back localmente.

**2.6** ¿Cómo el único build que hacés se replica en todas las fases hasta producción, en vez de crear uno para cada fase?
- Explicá el concepto de imagen inmutable ("build once, deploy many").
- Mostrá en el workflow cómo se le indica a QA y después a PROD qué imagen ejecutar (por ejemplo, el `imgURL` con el tag o digest) y cómo se garantiza que es la misma.


## 3. Ambientes QA y PROD

**3.1** ¿Cómo la misma imagen se usa en distintos ambientes (QA y PROD)? ¿Dónde está la variable de la URL del backend que cambia?
- Ubicá la variable exacta (nombre, archivo donde se lee) y explicá cómo toma un valor distinto en cada ambiente sin reconstruir la imagen.
- Pasos para ver su valor en cada servicio de Render.

**3.2** ¿Cómo hace Render para diferenciar entre PROD y QA con la misma imagen?
- Servicios separados en Render, variables de entorno por servicio, environments y secrets de GitHub. Mostrá lo que esté en el repo y dame los pasos en el panel para lo que no.

**3.3** ¿Qué cambia entre el entorno de QA y el de PROD?
- Lista completa de diferencias: URLs, base de datos, variables, secrets, aprobación manual, tests que corren en cada uno.
- Pasos para ver los environments en GitHub (*Settings → Environments*) y sus reglas de protección.

**3.4** Ubicar en el código cómo se conectan las variables de entorno a Neon / a la imagen.
- Mostrá dónde el backend lee la connection string (archivo y línea), cómo se llama la variable y de dónde recibe el valor en cada ambiente.
- Pasos para encontrar la connection string de cada base en el panel de Neon y dónde se carga en Render o en los secrets de GitHub.

**3.5** Mostrar que hay un usuario diferente o datos distintos en PROD y en QA.
- Explicá cómo demostrarlo en vivo: desde la app desplegada de cada ambiente y desde Neon (pasos en el *SQL Editor*, con la consulta SQL exacta según mis tablas).


## 4. Seguridad (TP9: CodeQL, Dependabot, push protection)

**4.1** Preguntas sobre alguna de las tres herramientas del TP9.
- Para cada herramienta: qué es, qué protege, cuándo actúa y dónde está configurada o activada en mi repo.
- Pasos en GitHub para ver cada una: *Security → Code scanning*, *Security → Dependabot*, *Security → Secret scanning*, y *Settings → Advanced Security*.

**4.2** Diferencia entre CodeQL, Dependabot y push protection: qué evalúa cada una (algunas son de análisis estático, otra busca código maligno/vulnerable, etc.).
- Tabla comparativa: qué analiza (mi código, mis dependencias, secretos en el push), tipo de análisis, cuándo corre, qué produce (alerta, PR, bloqueo).

**4.3** Abrir un PR de Dependabot: ¿qué pasa si mergeás uno que sea major o minor? ¿Y uno que te afecte de verdad o que corrija una vulnerabilidad importante que hay que atender?
- Listá los PRs de Dependabot del repo (abiertos y cerrados) con `gh`.
- Explicá SemVer (patch, minor, major) y el riesgo de cada uno.
- Explicá qué hacer con un PR de seguridad que corrige una vulnerabilidad importante.
- Pasos en GitHub para encontrar los PRs de Dependabot (*Pull requests* → filtro `author:app/dependabot`).

**4.4** Abrir Dependabot, encontrar un PR y explicar cómo confiás en que está bien hecho y no te está actualizando cualquier cosa.
- Tomá un PR real de Dependabot y analizalo: qué dependencia actualiza, de qué versión a cuál, si el changelog menciona breaking changes, y qué checks del pipeline corrieron sobre él.
- Explicá qué piezas del semestre dan la confianza para mergearlo (tests, cobertura, umbral, integración, e2e, required checks).
- Qué dejé anotado en `decisiones.md` sobre el PR que mergeé.


## 5. Monitoreo (TP9)

**5.1** ¿Por qué el monitor es externo?
- Concepto: qué pasa si el monitoreo vive en la misma infraestructura que se cae.
- Qué endpoint monitorea (por ejemplo `/health`), dónde está implementado en el código (archivo y línea) y de qué ambiente es la URL.
- Pasos para mostrar el monitor y su historial de caídas y alertas en el panel de UptimeRobot o Better Stack.


## 6. Pregunta para el repo (pendiente de aclarar)

**6.1** En la defensa se habló de que, entre CodeQL, Dependabot y push protection, "algunas son estáticas y otra se fija en código maligno". ¿Cómo se mapea eso a las tres herramientas de mi repo? ¿Cuál hace análisis estático, cuál revisa vulnerabilidades en dependencias, cuál bloquea secretos, y alguna busca "código maligno" como tal?
