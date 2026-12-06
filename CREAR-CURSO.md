# Manual: Cómo Crear un Curso o Nivel

> Manual operativo de la **Línea Desarrollo Institucional** (Asociación Scouts de Colombia).
> Documenta el proceso completo desde el diseño de un curso hasta su despliegue en producción.

---

## Trigger

Cuando el usuario diga frases como:

- *"vamos a crear el curso N de DI"*
- *"creemos el curso 2 de la línea Desarrollo Institucional"*
- *"arranquemos el nivel 2 de DI"*
- *"construyamos el módulo X"*

…seguir el proceso aquí documentado.

> 🟦 **Patrón de referencia:** el **Curso 1 (Bienvenida al Desarrollo Institucional)** ya implementado y desplegado es el ejemplo canónico. Replicarlo con las adaptaciones que pida cada curso.

---

## Tabla de contenidos

1. [Estructura de la carpeta `05-Generador-Cursos/`](#1-estructura-de-la-carpeta-05-generador-cursos)
2. [Caso A — Crear UN curso nuevo](#2-caso-a--crear-un-curso-nuevo)
3. [Caso B — Crear un NIVEL completo](#3-caso-b--crear-un-nivel-completo)
4. [Casos especiales](#4-casos-especiales)
5. [Checklist final antes de publicar](#5-checklist-final-antes-de-publicar)
6. [Filosofía de diseño](#6-filosofía-de-diseño)
7. [Tabla de referencia rápida](#7-tabla-de-referencia-rápida)

---

## 1. Estructura de la carpeta `05-Generador-Cursos/`

```
05-Generador-Cursos/
├── build-course.js                       ← Constructor JSON → HTML
├── preview-course.js                     ← Generador de preview (mockup HTML)
├── verificar-backend.js                  ← Validador pre-deploy (ver BACKEND.md)
├── course-schema.json                    ← Esquema de validación
├── course-schema.example.json            ← Ejemplo completo de curso
│
├── templates/
│   ├── styles.css                        ← CSS compartido por todos los cursos
│   └── engine.js                         ← Motor JS (registro, quizzes, photo, etc.)
│
├── borradores/                           ← JSONs fuente de cada curso
│   └── <courseId>.json
│
├── input/         (gitignored)           ← PDFs/MDs fuente para cursos nuevos
└── previews/      (gitignored)           ← HTMLs/PDFs de preview
    ├── preview-<courseId>.html/pdf       ← Iteraciones, work-in-progress
    └── publicadas/                       ← Versión canónica de cursos en producción
        └── preview-<courseId>.html/pdf
```

### Convención de la carpeta `previews/publicadas/`

`previews/` aloja todos los archivos de revisión (HTML interactivo + PDF visual). Dentro hay una **subcarpeta `publicadas/`** que es la **fuente de verdad visual del catálogo activo**: solo deben estar allí los previews de cursos cuya entrada en `02-Plataforma-Web/cursos.json` tenga `status: "active"`.

Flujo:

1. **Curso nuevo en desarrollo** → preview se genera en `previews/` (raíz). El courseId todavía no está en producción.
2. **Iteraciones / ajustes / revisión Cowork** → el preview vive en `previews/` (raíz) y se regenera en cada iteración.
3. **Curso aprobado y publicado** (build + commit + push) → el preview canónico se mueve a `previews/publicadas/`. Si había una versión previa, se reemplaza.
4. **Curso descartado o reemplazado** → su preview se quita de `publicadas/` (puede archivarse en `previews/` raíz como histórico o eliminarse).

Resultado: cualquier persona que abra `previews/publicadas/` ve exactamente lo que el cursante encuentra en GitHub Pages — no se mezcla con versiones en revisión.

### Documentos de diseño paralelos

```
INDUCCION-DESARROLLO-INSTITUCIONAL/
├── 01-Diseno-Cursos/                     ← Diseños pedagógicos (markdown) de cada curso
│   └── Curso-NN-<nombre>.md
├── Plan-de-Formacion-Linea-Desarrollo-Institucional.md  ← Plan completo de la línea (21 cursos)
├── Recomendaciones-Cowork-Diseno-Cursos.md              ← Guía para Cowork
├── BACKEND.md                                            ← Documenta el backend (Apps Script)
└── CREAR-CURSO.md                                        ← Este archivo
```

---

## 2. Caso A — Crear UN curso nuevo

### Pasos (13)

#### Fase pedagógica (Cowork)

1. **Definir el curso** en `01-Diseno-Cursos/Curso-NN-<nombre>.md` (lo trae Cowork). Debe contener:
   - Ficha (courseId, título, audiencia, duración, posición en el nivel)
   - Objetivos pedagógicos
   - Hook (frase ancla)
   - Estructura de lecciones (5-7, de 3-7 min cada una)
   - Idea central + reflexión + quiz (2 preguntas) por lección
   - Logros (5 + 1 final)
   - Conexiones cross-course (con el curso anterior y el siguiente)
2. **Revisión y aprobación** del diseño antes de codificarlo.

#### Fase técnica (Claude Code)

3. **Crear el JSON fuente** en `05-Generador-Cursos/borradores/<courseId>.json` siguiendo `course-schema.json`. Replicar el patrón de `bienvenida-desarrollo-institucional.json`.
4. **Validar JSON:**
   ```bash
   python -c "import json; json.load(open('05-Generador-Cursos/borradores/<courseId>.json', encoding='utf-8')); print('OK')"
   ```
5. **Build HTML:**
   ```bash
   node 05-Generador-Cursos/build-course.js <courseId>
   ```
6. **Preview imprimible:**
   ```bash
   node 05-Generador-Cursos/preview-course.js <courseId>
   ```
7. **Generar PDF visual** con Chrome headless:
   ```bash
   "/c/Program Files/Google/Chrome/Application/chrome.exe" --headless --disable-gpu --no-sandbox \
     --print-to-pdf="<ruta>/preview-<courseId>.pdf" --no-pdf-header-footer \
     "file:///<ruta>/preview-<courseId>.html"
   ```
8. **Revisión visual** del PDF con el dueño del proyecto.
9. **Iterar** sobre los ajustes que pida.

#### Fase de publicación

10. **Actualizar `02-Plataforma-Web/cursos.json`** agregando la entrada del curso nuevo con `status: "active"`.
11. **Verificar backend:**
    ```bash
    node 05-Generador-Cursos/verificar-backend.js
    ```
12. **Auditoría funcional (`PRUEBAS-E2E`)** — antes de publicar, sumar el `courseId` nuevo a la lista de cursos que recompila `.github/workflows/pruebas-e2e.yml`, y correr la suite en local para confirmarla en verde:
    ```bash
    cd PRUEBAS-E2E && ASC_BASE_URL="http://localhost:8098/02-Plataforma-Web/" npx playwright test --reporter=list
    ```
    (requiere servir la carpeta de la línea en ese puerto; ver `PRUEBAS-E2E/README.md`). Al hacer push, el mismo workflow corre solo en GitHub Actions — no republicar si queda en rojo.
13. **Commit + push** del repo de la línea:
    ```bash
    git add . && git commit -m "Agregar Curso N: <título>" && git push
    ```

GitHub Pages redespliega automáticamente. ~1 min después el curso está vivo.

> ⚠️ **Construir el curso ≠ publicar la línea.** GitHub Pages sirve desde la **raíz** del repo: si la raíz no tiene `index.html`, la URL pública de la línea da 404. Ver §2-bis.

#### Fase de publicación de la LÍNEA (§2-bis) — al estrenar la línea o cambiar el nº de cursos activos

Procedimiento universal en `../MANUAL-CREACION-CURSOS.md` §A.3-bis y `../CLAUDE.md` §7-bis. Datos propios de **Desarrollo Institucional**:

14. **Raíz del repo:** verificar que `index.html` (con botón `.back-portal`) + `404.html` siguen presentes.
15. **Portal** `../PORTAL-ADULTOS-ASC/lineas.json` → entrada `"id": "desarrollo-institucional"`: mantener `status: "active"`, `url: "https://maximoaluna-blip.github.io/INDUCCION-DESARROLLO-INSTITUCIONAL/"`, `color: "#1565C0"`, y **actualizar `coursesActive`** al nº de cursos con `status: "active"` (`coursesPlanned: 21`; el Nivel 1 son 6 cursos). Sincronizar la tabla del `README.md` del portal.
16. Push del repo del portal + **verificar en producción** (landing 200, curso 200, tarjeta clickeable).

---

## 3. Caso B — Crear un NIVEL completo

Cuando se quieren publicar varios cursos del mismo nivel a la vez.

1. Confirmar que el **Plan de Formación de la Línea Desarrollo Institucional** define los cursos del nivel.
2. Para cada curso del nivel, ejecutar los pasos 1-9 del **Caso A**.
3. **Cuando todos los cursos del nivel estén listos**, actualizar `cursos.json` en un solo commit:
   - Marcar todos los del nivel como `status: "active"`.
   - Asegurar que el orden de `cursos.json` refleja el orden pedagógico del nivel.
4. **Verificar conexiones cross-course:** que cada curso del nivel referencie al siguiente correctamente y que los componentes que dependen de otros (ej. `plan-builder` que lee perfil del Curso 5) funcionen.
5. **Pilotear el nivel completo (opcional, recomendado)** con 5-10 adultos — ya no es un paso bloqueante para cerrar la fase (ADR-019, `DECISIONES.md` raíz): las 3 auditorías automatizadas (doctrinal, pedagógica, funcional) son la compuerta de calidad. Quien quiera validar recepción real puede seguir pilotando, con `INFORME-PILOTO.md` como plantilla.

---

## 4. Casos especiales

### A. Curso que reusa un componente especializado

> ⚠️ **Corregido el 19-sep-2026 (ADR-067).** Este apartado decía que cualquier curso puede usar `self-assessment`,
> *«ya soportado por el motor»*. **Es falso desde el 14-sep-2026**: ese `case` se eliminó de esta línea porque no lo
> usaba ninguno de sus 6 cursos, y el tipo ya no está en el `course-schema.json`. Si se declara, **el build falla**.

- **Los 20 tipos que esta línea dibuja** son exactamente los del `course-schema.json`. Además de los comunes, son
  suyos `plan-builder`, `practices-builder`, `catalog-display`, `brujula-display`, `brujula-action`,
  `courses-suggestion`, `goal-planner` y `pdf-generator` — **los siete últimos sostienen el Curso 5 y el Curso 6**,
  y hay que tratarlos con cuidado: **se borraron por accidente el 14-sep-2026** en un corte de código muerto y los
  dos cursos estuvieron **cinco días publicados con ocho secciones en blanco** (ver el `CLAUDE.md` de la línea).
- **Antes de declarar un tipo, comprobar que `build-course.js` tiene su `case`.** Desde el 19-sep-2026 el `default`
  del `switch` **falla nombrando el tipo** en vez de imprimir un `<p>` vacío; `python verificar-motor.py` compara el
  esquema contra el build; y `codigo.spec.js` exige que ninguna sección compilada salga vacía.
- Si el componente lee datos de otro curso, usar una clave de localStorage **con apellido de línea** (`desarrollo-institucional:<id>`, como `desarrollo-institucional:catalogo-buenas-practicas-grupo`), declarada en `PRUEBAS-E2E/claves-localstorage.json`. Las líneas comparten dominio y por tanto `localStorage` (ADR-034): `competencyProfile` es de Política de Adultos y esta línea no debe leerla.

### B. Curso con video

- Subir los videos a `02-Plataforma-Web/<courseId>/videos/`.
- En el JSON, usar el tipo `video` con `data-src` para lazy loading.
- Solo el módulo activo del curso carga sus videos (lazy).

### C. Curso que reemplaza a otro

- No borrar el curso viejo del repo. Mover su entrada en `cursos.json` a `status: "archived"` o `"coming-soon"`.
- Mantener el HTML por compatibilidad con enlaces externos.

---

## 5. Checklist final antes de publicar

- [ ] JSON valida contra `course-schema.json`.
- [ ] Build de HTML sin errores ni warnings.
- [ ] Preview PDF revisado y aprobado visualmente.
- [ ] `cursos.json` actualizado con la entrada del curso.
- [ ] ⚠️ **El `status` de `02-Plataforma-Web/cursos.json` está en `"active"`**: el build **conserva** el que ya tiene el catálogo, así que cambiar el JSON del curso no basta. Comprobar que la suite local **suba de número** de pruebas al incluirlo (ADR-093).
- [ ] **El foco del Plan tiene fuente en el corpus**, y el §0 del diseño dice qué entró y qué quedó fuera (en el Nivel 2, 6 de 8 focos no la tenían).
- [ ] **Re-auditoría hecha** después de corregir, y verificación acotada de lo cambiado: las correcciones suelen meter **distractores defendibles con otra norma**.
- [ ] **Fugas de quiz que el build no ve**, medidas: polaridad («la más prudente» no acierta más de ~6 de 12), **prefijos** compartidos por los dos distractores, palabras solo en correctas o solo en distractores, personaje que opina y siempre se equivoca (ADR-102).
- [ ] `commitmentBox` declarado (prompt y placeholder del compromiso) y reflexiones que piden **roles, no nombres**.
- [ ] Otros cursos que anunciaban este como «(próximamente)» ya no lo dicen.
- [ ] `verificar-backend.js` retorna 4/4 OK.
- [ ] `courseId` nuevo sumado a `.github/workflows/pruebas-e2e.yml` y suite `PRUEBAS-E2E` en verde (local o CI) — auditoría funcional, la tercera pata junto a la doctrinal (`/auditar-curso`) y la pedagógica (`/auditar-pedagogia`).
- [ ] Mini-quiz tiene mínimo 2 preguntas por lección (excepto intro).
- [ ] **Las dos reglas de paridad del quiz, leídas en los avisos del build** (`MANUAL` §A.6.5, reglas 6 y 7): la correcta **no es el extremo de longitud** de su pregunta por 12 caracteres o más, y **dos opciones comparten su primera palabra** (y su polaridad en las de sí/no). ⚠️ **El build avisa, no rompe**: si nadie lee el `⚠️`, el curso se publica con el sesgo. Se empareja moviendo **distractores**, nunca la correcta (ADR-073).
- [ ] `policy-quote` apuntan a documentos vigentes (revisar PNDI, Estatuto Nacional 2025, Plan Estratégico 2023-2026).
- [ ] Conexiones cross-course con el curso anterior y siguiente verificadas.
- [ ] Logros: 4-6 + 1 final con `unlockOnModule: -1`.
- [ ] Certificado final tiene `courseName` y `description` específicos del curso.
- [ ] Commit con mensaje descriptivo.
- [ ] Push.
- [ ] HTTP 200 al URL público del curso (`curl -I https://maximoaluna-blip.github.io/INDUCCION-DESARROLLO-INSTITUCIONAL/02-Plataforma-Web/<courseId>.html`).

---

## 6. Filosofía de diseño

- **Lecciones cortas** (3-7 min) terminables independientemente.
- **Una idea central por lección**, enunciada al inicio en un `info-box`.
- **Lenguaje conversacional**, tutea, ejemplos del día a día del grupo scout.
- **Citas oficiales** dentro de `policy-quote` plegable (la cita rigurosa no debe asustar; el flujo principal usa lenguaje accesible).
- **Reflexión personal** escrita por lección (excepto intro).
- **Mini-quiz** de 2 preguntas por lección, distractores con la idea vieja que el curso desarma.
- **Cross-course visible:** cada curso anuncia el siguiente al final.
- **Compromiso aterrizado** en cada curso (no abstracto).
- **Citas doctrinales** verificadas contra documentos vigentes — para esta línea: **PNDI 2017, Estatuto Nacional 2025, Plan Estratégico 2023-2026, Estrategia para el Movimiento Scout 2024–2033, Plan Trienal Mundial 2024–2027, Plan Trienal Regional Interamericano 2025–2028**.

---

## 7. Tabla de referencia rápida

| Acción | Comando |
|---|---|
| Validar JSON | `python -c "import json; json.load(open('05-Generador-Cursos/borradores/<id>.json', encoding='utf-8'))"` |
| Build HTML | `node 05-Generador-Cursos/build-course.js <courseId>` |
| Preview imprimible | `node 05-Generador-Cursos/preview-course.js <courseId>` |
| PDF visual | Chrome headless con `--print-to-pdf` (ver paso 7 del Caso A) |
| Validar backend | `node 05-Generador-Cursos/verificar-backend.js` |
| Auditoría funcional (E2E) | `cd PRUEBAS-E2E && npx playwright test --reporter=list` (ver `PRUEBAS-E2E/README.md`; sumar el `courseId` nuevo a `.github/workflows/pruebas-e2e.yml`) |
| Push del backend | Ver `BACKEND.md` (clasp push -f + crear deployment nuevo desde UI) |

---

## Referencias cruzadas

- [`BACKEND.md`](BACKEND.md) — Detalles del Apps Script, sheet, deployment.
- [`Plan-de-Formacion-Linea-Desarrollo-Institucional.md`](Plan-de-Formacion-Linea-Desarrollo-Institucional.md) — Los 21 cursos planeados (4 niveles).
- [`Recomendaciones-Cowork-Diseno-Cursos.md`](Recomendaciones-Cowork-Diseno-Cursos.md) — Patrones pedagógicos a seguir.
- `01-Diseno-Cursos/Curso-01-Bienvenida-al-Desarrollo-Institucional.md` — Ejemplo canónico de diseño pedagógico.

---

_Documento operativo de la Línea Desarrollo Institucional — Asociación Scouts de Colombia._
