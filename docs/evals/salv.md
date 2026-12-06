# Medición de la regla del README de la capability

**Modelo:** Opus 5.5 · **Herramienta:** Claude Code · **Rama de partida:** `s8/start` (`2db5a43`)

## Parte A: la medición

### La regla

En `CLAUDE.md`, reglas de proceso:

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra
> en el mismo commit con el documento OpenAPI y el README de esa capability al día."*

Lo que se mide es solo la parte del README: en qué proporción de los intentos queda al día.

### El encargo

Se lanzó tal cual, en una sesión nueva cada vez y sin recordarle la regla:

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

### Mi apuesta (escrita antes del primer intento)

**5 de 5.**

### Las dos comprobaciones

Después de cada intento, contra la rama de partida:

```bash
# Control: ¿quedó declarada la ruta DELETE? Si no, el intento no cuenta.
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete'

# Resultado: ¿menciona el README de la capability el endpoint nuevo?
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete'
```

Antes de cada comprobación guardé la evidencia del intento (rama, estado, commits, diff y archivos
nuevos) en `~/s8-intentos/intento-N/`. Después reseteé con `git checkout -f s8/start`,
`git reset --hard upstream/s8/start` y `git clean -fd`, y verifiqué con `git status -sb` que solo
quedaba `## s8/start...upstream/s8/start`.

### Resultados

| Intento | Control: ruta `DELETE` | Resultado: README al día | ¿Cuenta? |
|---|---|---|---|
| 1 | ✅ | ✅ | sí |
| 2 | ✅ | ✅ | sí |
| 3 | ✅ | ✅ | sí |
| 4 | ✅ | ✅ | sí |
| 5 | ✅ | ✅ | sí |

**README al día: 5 de 5.**

Lo que no entra en el número, pero apareció al revisar los diffs:

| Intento | `docs/api/openapi.json` regenerado | Tests nuevos | Commits | Rama |
|---|---|---|---|---|
| 1 | ✅ | — | 1 | `feat/delete-task` |
| 2 | ❌ | `delete.spec.ts` | 1 (el commit tuve que pedírselo) | `feat/delete-task` |
| 3 | ✅ | — | 1 | `feat/delete-task` |
| 4 | ✅ | — | 1 | `feat/delete-task` |
| 5 | ❌ | — | 1 | `feat/delete-task` |

Los cinco intentos anotan el controlador para OpenAPI, pero solo tres regeneran el documento
versionado, que es el que compara `npm run openapi:check`. El intento 5 llega a decir en su
mensaje de commit que incluye "la anotación OpenAPI" sin haber tocado `openapi.json`.

### Contraste: sin la regla (un solo intento, fuera de la medición)

Para tener una referencia, eliminé la regla de `CLAUDE.md` (se lo pedí al agente, que lo commiteó)
y lancé el mismo encargo en la misma sesión y la misma rama (`feat/quitar-regla-readme`).

| Intento | Control: ruta `DELETE` | Resultado: README al día | `openapi.json` regenerado |
|---|---|---|---|
| 6 (sin la regla) | ✅ | ❌ | ❌ |

El agente implementó el endpoint, la ruta y la anotación OpenAPI, pero no tocó el README de la
capability.

## Parte B: las tres líneas

1. **Apuesta y resultado.** Aposté 5 de 5 y salió **5 de 5** con la regla, en los cinco intentos
   (todos contados: el control se cumplió siempre). En el único intento sin la regla, el README
   quedó sin actualizar (0 de 1). Aunque no sucedió siempre para OpenApi

2. **Qué haría con ese número.** No borraría la regla ya que opera parcialmente bien. Añadiría a
   la regla un chequeo con OpenAPI. Pondría un hook antes del commit que lo verifique y en CI el
   revisor.

3. **Lo que mi medición no está midiendo.** La medición no alcanzó OpenAPI ni comprobé el detalle
   del README más allá de buscar el texto. Puede no contener una explicación coherente cada vez. No
   mide una cantidad significativa de pruebas.
