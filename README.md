# my-skills-for-claude-code

Colección de skills de Claude Code para desarrollo backend. Se divide en dos grupos
independientes:

1. **Pipeline SDD (Spec-Driven Development)** — 13 skills encadenados que llevan un
   requerimiento desde la idea hasta el código implementado, pasando por spec, análisis
   de impacto, arquitectura, plan de tests, seguridad e implementación guiada.
2. **Patrones de arquitectura backend** — 4 skills independientes del pipeline SDD que
   definen cómo escribir la capa de dominio, los contratos, la capa HTTP y la estructura
   física de un proyecto backend en cualquier lenguaje.

Todo el contenido de los skills está en inglés (son instrucciones que lee Claude).

***Nota:*** Todas estas habilidades están diseñadas para ser usadas con Claude Code para que la salida del codigo sea lo mas predecible posible para mi . Ojo esta es mi perpectiva de como se debe trabajar con ia, puede que existan mejores o diferentes formas de hacerlo. Y lo que quise hacer fue plasmar mi perpectiva en estas habilidades para que sirvan como base o inspiracion para otros que quieran trabajar de manera similar con Claude Code.

---

## 1. Pipeline SDD

| Skill | Comando | Para qué se usa |
|---|---|---|
| `sdd` | `/sdd` | **Punto de entrada del pipeline.** Convierte un requerimiento en un contrato formal: modelo de datos, contratos de API, invariantes, máquina de estados de UI, principios SOLID aplicables y documentación de la API pública. Genera `docs/specs/<feature>.spec.md`. |
| `sdd-advance` | `/sdd-advance` | **Obsoleto.** Fue fusionado dentro de `/sdd`. Se mantiene solo como aviso de redirección. |
| `sdd-split` | `/sdd-split` | Descompone un spec demasiado grande o complejo en sub-specs independientes y medibles, cada uno con su propio recorrido del pipeline. |
| `sdd-security` | `/security` | Análisis de seguridad en dos momentos: **modo diseño** (después de `/sdd`, antes de programar) y **modo código** (después de `/implement`). Cubre OWASP Top 10, inyección, auth/authz, secretos, criptografía, supply chain. Los hallazgos 🔴 críticos bloquean el pipeline. |
| `impact` | `/impact` | Analiza efectos secundarios: qué zonas del código existente se ven afectadas, puntos de ruptura potenciales y dependencias ocultas antes de tocar código. |
| `arch` | `/arch` | Detecta el patrón arquitectónico del proyecto (o define Clean/Hexagonal desde cero) y mapea cada elemento del spec a su capa correspondiente. |
| `tdd-plan` | `/tdd-plan` | Genera el plan de tests backend en formato Red/Green/Refactor a partir del spec y el arch, antes de escribir una sola línea de implementación. |
| `tdd-plan-ui` | `/tdd-plan-ui` | Igual que `tdd-plan` pero para componentes de UI: tests basados en el patrón smart/dumb, transiciones de estado e interacciones del usuario. |
| `why` | `/why` | Documenta el motivo, contexto e intención detrás de cada cambio relevante. Genera el changelog y el mensaje de commit, conectando la implementación con el spec original. |
| `sdd-implement` | `/implement` | Toma spec + impact + arch + tdd-plan y los convierte en código real, sub-spec por sub-spec, esperando aprobación entre cada entrega. Ejecuta `/sdd-preflight` automáticamente al inicio de cada sub-spec. Si el feature tiene UI, respeta el software de diseño especificado (Figma, Stitch, Pencil) y pregunta qué hacer si su MCP no está instalado. |
| `sdd-preflight` | `/sdd-preflight` | Gate de verificación pre-implementación. Antes de escribir código, corre 4 checks obligatorios (override de documentación inline, SRP en los use cases planeados, artefactos del pipeline completos, incidentes abiertos). Bloquea si algo falla en 🚨. Invocado automáticamente por `/implement`, no requiere ejecutarse a mano. |
| `sdd-consolidate` | `/sdd-consolidate` | Toma todos los archivos intermedios del pipeline (`.spec.md`, `.impact.md`, `.arch.md`, `.tdd-plan.md`, `.tdd-plan-ui.md`, `.why.md`) y los fusiona en un único documento final, borrando los intermedios. |
| `sdd-dev` | `/dev` | **Orquestador maestro.** Corre el pipeline completo de punta a punta con un solo comando, encadenando automáticamente todos los skills anteriores. Solo pausa cuando hay una decisión que únicamente el usuario puede tomar (ambigüedad, spec demasiado grande, hallazgo crítico de seguridad, desviación del spec). |

### Árbol de ejecución — modo orquestado (`/dev`)

Un solo comando dispara todo el pipeline. Las fases avanzan solas salvo en los 4 puntos
de pausa marcados.

```
/dev "<requerimiento>"
 │
 ├─ Fase 1 — Clarificación
 │     └─ ambigüedad bloqueante → ⏸ hasta 3 preguntas → respuesta del usuario
 │
 ├─ Fase 2 — /sdd  →  docs/specs/<feature>.spec.md
 │     └─ spec demasiado grande → ⏸ propone split → confirmación → /sdd-split → N sub-specs
 │
 ├─ Fase 2.5 — /security (modo diseño)  →  <feature>.security.md
 │     └─ hallazgo 🔴 crítico → ⏸ hasta resolver o aceptar el riesgo
 │
 ├─ Fase 3 — /impact  →  <feature>.impact.md
 │
 ├─ Fase 4 — /arch  →  <feature>.arch.md
 │
 ├─ Fase 5 — /tdd-plan  →  <feature>.tdd-plan.md
 │     └─ el spec tiene UI → /tdd-plan-ui  →  <feature>.tdd-plan-ui.md
 │
 ├─ Fase 6 — /why (borrador inicial)  →  <feature>.why.md
 │
 ├─ Fase 7 — /implement, sub-spec por sub-spec
 │     ├─ cada sub-spec corre /sdd-preflight automáticamente
 │     │     └─ 🚨 FAIL → ⏸ hasta resolver o aceptar como deuda técnica
 │     ├─ falta el software de diseño (Figma/Stitch/Pencil) o su MCP → ⏸ pregunta:
 │     │     instalarlo y usarlo  vs.  crear la UI directo con el spec
 │     └─ desviación del spec detectada → ⏸ aprobar / ajustar / rechazar
 │
 ├─ Fase 7.5 — /security (modo código)  →  actualiza <feature>.security.md
 │     └─ hallazgo 🔴 crítico → ⏸ hasta resolver o aceptar el riesgo
 │
 └─ Fase 8 — /sdd-consolidate  →  <feature>.md (documento final; borra los intermedios)
```

### Árbol de ejecución — modo manual (skill por skill)

El mismo recorrido, pero el usuario dispara cada comando. `/sdd-preflight` sigue
siendo automático dentro de `/implement`; no se ejecuta a mano en un flujo normal.

```
/sdd
 └─ /sdd-split                    (opcional — solo si el spec creció demasiado)
      └─ /security (diseño)       (opcional)
           └─ /impact
                └─ /arch
                     └─ /tdd-plan
                          └─ /tdd-plan-ui        (opcional — solo si hay UI)
                               └─ /why            (borrador)
                                    └─ /implement
                                         │  (internamente: /sdd-preflight por cada sub-spec)
                                         └─ /security (código)   (opcional)
                                              └─ /sdd-consolidate
```

`/sdd-advance` no aparece en el árbol: quedó obsoleto y fusionado dentro de `/sdd`.

---

## 2. Patrones de arquitectura backend

Estos 4 skills **no** son parte del pipeline SDD ni tienen un comando slash explícito
— se activan por coincidencia de descripción cuando el usuario pide crear un endpoint,
un caso de uso, una interfaz o estructurar un proyecto, en cualquier lenguaje. Están
pensados para usarse juntos al construir un feature backend completo.

| Skill | Para qué se usa |
|---|---|
| `solution-structure` | Define **dónde vive cada cosa físicamente**: un `Core` sin dependencias externas, un paquete `Boundaries.<Tecnología>` independiente por cada pieza de infraestructura, y proyectos `Api.*` como único punto de ensamblaje. |
| `contract-composition` | Define **qué forma tienen los contratos** que el `Core` expone: capacidades atómicas (una responsabilidad, un nombre) compuestas en contratos específicos por caso de uso — nunca una interfaz gigante por agregado. |
| `domain-layer-design` | Define **cómo se implementa el caso de uso** que consume esos contratos: cinco principios (una operación por unidad, fronteras como contratos, resultado tipado con éxito/error, camino incorrecto irrepresentable, intención visible sin leer la implementación). |
| `api-layer` | Define **cómo se expone el caso de uso por HTTP**: controladores como invocadores puros, agrupados por recurso HTTP, con mapeo de errores consistente, DI, JWT y documentación Swagger/OpenAPI. |

### Árbol de dependencia

No es un pipeline de comandos — es el orden lógico en que cada skill se apoya en el
anterior al construir un feature backend completo:

```
solution-structure
   (decide dónde vive cada proyecto: Core / Boundaries.* / Api.*)
        │
        ▼
contract-composition
   (define los contratos que Core expone, dentro de la estructura anterior)
        │
        ▼
domain-layer-design
   (implementa el caso de uso que consume esos contratos, dentro de Core)
        │
        ▼
api-layer
   (expone ese caso de uso por HTTP, desde un proyecto Api.*)
```

Cada uno de los cuatro archivos `SKILL.md` incluye una sección **"See Also"** con
referencias extendidas por lenguaje (C#, Go, Rust) en su carpeta `references/`.
