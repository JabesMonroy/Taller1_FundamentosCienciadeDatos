# Documentación de uso de LLM y decisiones de diseño

**Actividad:** Modelar una base de datos con POO en Python — DataCo
**Curso:** Fundamentos de Ciencia de Datos · UNAL — Especialización en Estadística
**Autor:** Jabes Monroy (jmonroyb@unal.edu.co)
**Asistente:** Claude (Anthropic) vía Claude navegador

> (https://claude.ai/share/beacd220-9a39-40b7-9f45-3982b6ac45b5)

---

## Contexto entregado al agente

Se le pidió actuar como experto en fundamentos de ciencia de datos y resolver la
actividad en **Python puro** (sin SQL, archivos ni pandas), modelando con POO las
entidades `Cliente`, `Dataset`, `Analista` y `Proyecto`, más búsqueda/filtrado y
reportes, junto con **pruebas unitarias**. Se solicitó código corto, sin comentarios
innecesarios ni exceso de texto plano.

---

## Decisiones tomadas y su justificación

| Decisión | Justificación |
|---|---|
| **IDs únicos con `itertools.count`** por clase | Genera identificadores auto-incrementales sin estado global frágil; cada tipo lleva su propio contador. |
| **Atributos protegidos** (`_historial`, `_proyectos`) expuestos como `tuple` vía `@property` | Encapsulamiento: se evita mutación externa del historial, cumpliendo el requisito de "protegido". |
| **Validación de email mínima** (`@` + dominio con `.` no terminal) | El enunciado pide validación *mínima*; se evita sobre-ingeniería con regex complejas. |
| **`filas`/`columnas` con `@property` + setter** | Validan entero ≥ 0 (excluyendo `bool`) en construcción y reasignación, garantizando el invariante. |
| **`Dataset.calidad()` según estado** (crudo 60%, limpio 85%, procesado 100%; 0% si está vacío) | Estimación simple y explicable de completitud; refleja que el dato mejora al procesarse. |
| **`Analista.max_proyectos` configurable (default 3)** | El enunciado pide "máximo configurable"; `disponible()` compara carga vs. máximo. |
| **`Proyecto` recibe objetos, no strings** | Requisito explícito: `cliente` es objeto `Cliente`; se valida con `isinstance` y se levanta `TypeError`. |
| **`asignar_analista` verifica disponibilidad** y actualiza `proyectos_activos` | Respeta el cupo del analista y mantiene la coherencia de carga entre proyectos. |
| **`cambiar_estado` registra `(timestamp, anterior, nuevo)`** | Historial auditable de transiciones, validando estados permitidos. |
| **Fachada `DataCo`** para registro, búsqueda y reporte global | Separa la lógica de consulta/reporte de las entidades (responsabilidad única), facilitando extensión. |
| **Pruebas con `unittest`** | Biblioteca estándar (sin dependencias); cubre validaciones, unicidad, cupos, estados e historial. |

---

## Verificación

El notebook se ejecutó de principio a fin: **10 pruebas unitarias en estado OK** y los
reportes (`Proyecto.reporte()` y `DataCo.reporte_global()`) se generan correctamente.
