# AGENTS.md — Contrato del proyecto Habit Tracker

Contrato obligatorio para agentes (arquitecto, diseñador, qa, reviewer, implementer) y contribuidores humanos. Lo cerrado aquí no se renegocia en una tarea sin actualizar este archivo.

## Stack (cerrado)

- **Frontend:** Next.js 15, App Router, TypeScript en modo estricto, Tailwind CSS.
- **Datos y auth:** Supabase (Postgres + Auth + Storage). Migraciones en `supabase/migrations/`. Dev y prod son dos proyectos Supabase distintos.
- **Deploy:** Vercel.
- **Patrón de datos en UI:** Client Components + cliente Supabase + SWR. No usar RSC + Server Actions como patrón principal.
- **Pago:** Stripe Checkout + webhooks.
- **Idioma de la app:** solo español.

## Reglas operativas innegociables

1. **Plan antes de código.** No se escribe código de producto sin un `plan.md` aprobado. Las tareas de implementación deben trazarse a ese plan.
2. **Commits atómicos.** Un commit = una unidad funcional verificable. Prohibidos commits del tipo "implement everything" o mezclas de features no relacionadas.
3. **Edición manual.** Cualquier cambio de código hecho a mano (fuera de un agente) se registra en `CONTEXT.md` con fecha, archivo, motivo y alternativa descartada.
4. **Todo versionado.** Ningún trabajo relevante queda sin commitear. Se sigue gitflow (ver más abajo).

## Decisiones libres vs cerradas

| Libre (dentro del contrato) | Cerrado (no cambiar sin ADR + actualizar spec/AGENTS) |
|---|---|
| Nombres de componentes, hooks y utilidades internas | Stack, proveedores (Supabase, Vercel, Stripe) |
| Organización dentro de `src/components/` y `src/lib/` | Rutas públicas definidas en `spec.md` |
| Estilos Tailwind y tokens de diseño | Modelo de datos, RLS, reglas de negocio de la spec |
| Textos de UI no fijados en criterios de aceptación | Límites de planes (Free 3 / Premium 30 hábitos) |
| Orden de tareas dentro de un plan aprobado | Alcance: lo listado en "No entra" de `spec.md` |

## Convenciones de TypeScript

- `strict` activo; no desactivar flags en `tsconfig`.
- Tipos explícitos en APIs públicas (props, retornos de hooks, handlers exportados).
- Prohibido `any` salvo justificación breve en el mismo PR/commit (caso excepcional documentado).
- Preferir `unknown` + narrowing antes que casts amplios.
- Validación en cliente y servidor (`spec.md`); imports `@/` → `src/` tras init de Next.

## Estructura de carpetas esperada

```
/
├── AGENTS.md          # este contrato
├── CONTEXT.md         # ediciones manuales y desvíos justificados
├── spec.md            # fuente de verdad funcional
├── plan.md            # plan de implementación aprobado (antes de código)
├── README.md
├── .claude/
│   ├── agents/        # definiciones de agentes custom
│   └── skills/        # skills reutilizables
├── docs/adr/          # Architecture Decision Records
├── insumos/           # brief, prompts de curso, borradores
├── src/               # código Next (tras init)
│   ├── app/           # rutas App Router
│   ├── components/
│   └── lib/           # cliente Supabase, helpers, tipos compartidos
└── supabase/
    └── migrations/    # SQL versionado
```

Rutas de la app (cerradas): `/`, `/login`, `/signup`, `/reset`, `/onboarding`, `/estadisticas`, `/habito/[id]`, `/archivados`, `/cuenta`.

## Política de commits

- Mensajes en español o inglés técnico consistente; formato recomendado: `tipo: descripción breve` (`feat`, `fix`, `docs`, `chore`, `refactor`).
- Un commit debe poder describirse en una frase y asociarse a una sola intención (una pantalla, un endpoint, una migración, un ADR).
- No incluir secretos (`.env`, claves, tokens).
- Antes de mergear a `develop`, el working tree debe estar limpio.

## Flujo Git (gitflow)

- **`main`:** rama estable; solo recibe merges desde `develop` en releases acordadas.
- **`develop`:** integración continua; base para ramas de trabajo.
- **Ramas de trabajo** (desde `develop`, una por unidad): `feat/`, `fix/`, `docs/`, `chore/`.
- **Merge:** cada rama tipada se mergea a `develop` al cerrar la unidad; no acumular trabajo sin merge.
- **Prohibido:** force-push a `main`; reescribir historial de `main`; commits directos largos en `develop` sin rama.

## CONTEXT.md

Actualizar `CONTEXT.md` cuando:

- Un humano edita código sin pasar por el implementer (o corrige algo del agente a mano).
- Se toma un atajo temporal (deuda, workaround) que el plan no contemplaba.
- Se desvía de una decisión del plan con motivo válido.

Formato mínimo por entrada: fecha (ISO), archivos tocados, qué se cambió, por qué, y si hay ticket/tarea asociada.

## Prohibiciones explícitas

- Escribir código de producto sin `plan.md` aprobado.
- Usar `any` sin justificación documentada en el cambio.
- Añadir librerías de UI pesadas (Material UI, Chakra UI, Ant Design, MUI, etc.). Solo Tailwind + componentes propios ligeros.
- Introducir tests automatizados (unit, integración, e2e) en este alcance; la verificación es QA manual + pruebas técnicas listadas en `spec.md`.
- OAuth, app nativa, push, i18n, hard-delete de hábitos, modo offline con escritura (ver `spec.md` — No entra).
- Dependencias nuevas sin necesidad trazada al plan o a un ADR.
- Dejar cambios locales sin commit al cerrar una unidad de trabajo.

## Agentes del proyecto
Todos leen este archivo antes de actuar. Roles: **arquitecto** (ADRs y decisiones estructurales), **diseñador** (UI/UX dentro de Tailwind), **qa** (criterios de aceptación), **reviewer** (cumplimiento de contrato), **implementer** (código según plan). Ante conflicto entre un agente y `AGENTS.md` o `spec.md`, gana el contrato; escalar actualizando spec/ADR, no ignorando reglas.
