# CLAUDE.md — Reglas del proyecto encuentrame.bo

## Contexto
Monorepo pnpm: `apps/web` (React+Vite PWA), `functions` (Cloud Functions 2ª gen + Hono),
`packages/shared` (esquemas Zod = contrato único), `infra` (reglas/índices/migraciones).
Proyecto GCP: `encuentramebo-1` (us-central1). Deploy SOLO vía GitHub Actions (WIF).

## Reglas de seguridad (obligatorias)
- PROHIBIDO crear llaves de service account (`gcloud iam service-accounts keys create`).
- PROHIBIDO modificar IAM, App Check o Security Rules sin confirmación explícita del usuario.
- PROHIBIDO desplegar a producción desde la máquina local: el camino es PR → main → CI.
- Los secretos viven en Secret Manager y en GitHub Actions Variables. Nunca en el repo.
- Todo cambio en `infra/firestore.rules` exige actualizar `tests/rules/` en el mismo PR.

## Arquitectura (no romper)
- La UI jamás importa el SDK de Firebase directamente: siempre `services/` o hooks de features.
- Lecturas de alto volumen van directo a Firestore bajo Security Rules; escrituras complejas y IA pasan por la API `/v1`.
- La búsqueda y el mapa leen SOLO meta-índices (`search_index`, `geo_tiles`) — nunca escanear `stalls`/`products`.
- `openings` es append-only (historial financiero verificable): nunca editar ni borrar.
- Esquemas de datos: modificar SIEMPRE en `packages/shared` (cliente y servidor los comparten).

## Presupuesto de rendimiento
- Bundle inicial de la web < 170 KB gzip (usuarios 2G/3G, gama baja).
- MapLibre y Firebase en chunks separados (ya configurado en vite.config.ts).

## Comandos útiles
pnpm emulators · pnpm dev · pnpm typecheck · pnpm test:rules · pnpm migrate

## Agentes especializados
El equipo trabaja con once agentes en `.claude/agents/` (ver su README para el mapa
de responsabilidades y las cadenas de trabajo). Reglas de uso:
- `seguridad` es de solo lectura por diseño: audita, no corrige. La corrección la
  aplica el agente de dominio y luego se re-verifica.
- Antes de fusionar a `main`: `seguridad` y `qa` deben haber revisado el cambio.
- Un solo agente escribiendo un mismo dominio a la vez, para evitar conflictos.

## Delegación entre agentes y costo

La sesión principal orquesta y no codifica tareas extensas por sí misma. El modelo de cada agente está fijado en el campo `model` de su archivo en `.claude/agents/` (esa es la fuente de verdad): **Opus** para planificar y revisar, donde el razonamiento decide el resultado; **Sonnet** para ejecutar lo ya planificado.

1. Cambio que toca más de un archivo, una regla de negocio, datos persistidos o una integración: `arquitecto` → el agente de dominio (`backend`, `web`, `api`, `datos`, `maps`, `ia`, `infra`) → `revisor-codigo` (y `seguridad` y `qa` antes de fusionar a `main`).
2. Búsquedas amplias en el código: delegar en el agente integrado `Explore` (modelo económico) en vez de leer muchos archivos en la sesión principal.
3. Al delegar, pasar rutas, el plan y el criterio de terminado; no pegar contenido extenso. Cada subagente vuelve a cargar este archivo y lee lo demás por ruta.
4. No usar el modo rápido (*fast mode*) salvo pedido explícito: cuesta el doble por token.
5. **Este archivo es estable.** No registrar aquí avances, estado, fechas de sesión ni pendientes (van en el historial de git, en los PR o en `docs/`). Un `CLAUDE.md` que no cambia entre sesiones permite reutilizar la caché de contexto en la sesión principal y en cada subagente; cada edición la invalida.
