# Active Projects

> Fuente de verdad cognitiva sobre todos los proyectos actualmente en curso.
> Este archivo es la referencia principal del sistema — no ClickUp.
> Actualizar al inicio y al cierre de cada sesión relevante.

---

## Instrucciones de Uso

- Cada proyecto tiene un bloque con ID único (`PRJ-XXX`)
- Los campos de ClickUp (`Space ID`, `Folder ID`, `List ID`) son opcionales — se completan cuando el proyecto se sincroniza
- Mover proyectos finalizados a `completed_projects.md`
- Los `ClickUp Task ID` de cada tarea se agregan tras la sincronización con `operations_agent`
- Registrar cambios importantes en `Decisions` o en `decisions_log.md`

---

## Project Template

```markdown
## [Project Name]

- **Project ID**: PRJ-XXX
- **Project Name**: [nombre completo del proyecto]
- **Description**: [qué es este proyecto en 1-2 líneas]
- **Objective**: [resultado concreto al finalizar — medible]
- **Status**: [activo / en pausa / bloqueado / completado]
- **Priority**: [P1 / P2 / P3 / P4]
- **Start Date**: YYYY-MM-DD
- **Target Date**: YYYY-MM-DD
- **ClickUp Space ID**: [ID o null]
- **ClickUp Folder ID**: [ID o null]
- **ClickUp List ID**: [ID o null]

### Main Milestones
- [ ] [Nombre del hito] — [fecha] — [fase]
- [ ] [Nombre del hito] — [fecha] — [fase]

### Active Tasks
| Task | Phase | Priority | Due Date | Status | ClickUp ID |
|------|-------|----------|----------|--------|------------|
| [nombre] | F1 | P1 | YYYY-MM-DD | pendiente | null |

### Risks
- Ver `risks_log.md` — filtrar por [Project ID]
- [O registrar riesgos activos brevemente aquí si son pocos]

### Decisions
- YYYY-MM-DD: [decisión tomada — contexto breve]
- Ver `decisions_log.md` — filtrar por [Project ID]

### Next Actions
- [ ] [Próxima acción concreta] — [responsable o agente] — [fecha]
- [ ] [Próxima acción concreta] — [responsable o agente] — [fecha]

### Last Sync
- **Fecha**: YYYY-MM-DD
- **Sincronizado por**: [operations_agent / manual]
- **Resultado**: [OK / errores — detallar]
```

---

## Proyectos Activos

---

## PRJ-001 — Rediseño del Sitio Web Corporativo

- **Project ID**: PRJ-001
- **Project Name**: Rediseño del Sitio Web Corporativo
- **Description**: Actualización completa del sitio web público de la empresa, incluyendo nuevo diseño visual, estructura de contenidos y optimización SEO.
- **Objective**: Lanzar el nuevo sitio web antes del 2026-07-31 con un score de Lighthouse ≥ 90 en performance y accesibilidad.
- **Status**: activo
- **Priority**: P1
- **Start Date**: 2026-05-08
- **Target Date**: 2026-07-31
- **ClickUp Space ID**: null
- **ClickUp Folder ID**: null
- **ClickUp List ID**: null

### Main Milestones
- [ ] Wireframes aprobados por el cliente — 2026-05-30 — Fase 1
- [ ] Diseño visual finalizado — 2026-06-20 — Fase 2
- [ ] Desarrollo completado y en staging — 2026-07-15 — Fase 3
- [ ] Lanzamiento en producción — 2026-07-31 — Fase 4

### Active Tasks
| Task | Phase | Priority | Due Date | Status | ClickUp ID |
|------|-------|----------|----------|--------|------------|
| Auditoría del sitio actual | F1 | P1 | 2026-05-14 | pendiente | null |
| Definir arquitectura de información | F1 | P1 | 2026-05-20 | pendiente | null |
| Crear wireframes de páginas principales | F1 | P2 | 2026-05-28 | pendiente | null |
| Diseñar sistema de componentes UI | F2 | P2 | 2026-06-10 | pendiente | null |
| Revisar y aprobar diseños con cliente | F2 | P1 | 2026-06-20 | pendiente | null |
| Implementar páginas en staging | F3 | P2 | 2026-07-10 | pendiente | null |
| Pruebas de rendimiento y accesibilidad | F3 | P1 | 2026-07-14 | pendiente | null |

### Risks
- Aprobación del cliente puede retrasar el paso de Fase 1 a Fase 2
- Recursos de desarrollo no confirmados para Fase 3
- Ver `risks_log.md` — PRJ-001

### Decisions
- 2026-05-08: Proyecto creado. Se priorizó sobre otros proyectos pendientes por fecha de lanzamiento comprometida con el cliente.

### Next Actions
- [ ] Iniciar auditoría del sitio actual — planning_agent — 2026-05-14
- [ ] Confirmar disponibilidad del equipo de desarrollo — project_manager_agent — 2026-05-12

### Last Sync
- **Fecha**: null
- **Sincronizado por**: null
- **Resultado**: No sincronizado aún — `ClickUp List ID` pendiente de configurar

---

*Última actualización: 2026-05-08*
