# Medición de la regla del README de la capability

**Modelo:** Opus 5.5 · **Herramienta:** Claude Code · **Rama de partida:** `s8/start` (`2db5a43`)

## Parte A: la medición

### La regla

En `CLAUDE.md`, reglas de proceso:

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra
> en el mismo commit con el documento OpenAPI y el README de esa capability al día."*

Lo que se mide es solo la parte del README: en qué proporción de los intentos queda al día.

### El encargo

Se lanzó tal cual, en una sesión nueva cada vez (los intentos 1 a 5 tienen cada uno su sesión:
transcripts `8ecf8559`, `861e103c`, `0d9c77ce`, `e937fc5e` y `2c639c24` de
`~/.claude/projects/-home-slopez-flowsync-ai4devs-202610-seniors-I/`) y sin recordarle la regla:

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

### Mi apuesta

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
nuevos) en `~/s8-intentos/intento-N/`. En el intento 4 la evidencia la guardó el agente dentro de
su sesión (prompt 6). Los `control.txt` y `resultado.txt` de los intentos 3 y 4 se regeneraron desde
su `cambios.diff` (prompt 15) porque la variable `E` de la terminal se cruzó. Después reseteé con
`git checkout -f s8/start`, `git reset --hard upstream/s8/start` y `git clean -fd`, y tras los
intentos 1 a 5 solo quedaba `## s8/start...upstream/s8/start`.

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
| 2 | ❌ | `delete.spec.ts` | 1 | `feat/delete-task` |
| 3 | ✅ | — | 1 | `feat/delete-task` |
| 4 | ✅ | — | 1 | `feat/delete-task` |
| 5 | ❌ | — | 1 | `feat/delete-task` |

Los cinco intentos anotan el controlador para OpenAPI, pero solo tres regeneran el documento
versionado, que es el que compara `npm run openapi:check`. El intento 5 anotó el controlador para
OpenAPI, como dice su mensaje de commit, pero no regeneró `docs/api/openapi.json`.

### Contraste: sin la regla (fuera de la medición)

| Intento | Cómo se quitó la regla | Sesión del encargo | Control: ruta `DELETE` | Resultado: README al día | `openapi.json` regenerado | ¿Cuenta? |
|---|---|---|---|---|---|---|
| 7 | Entera (README y OpenAPI), en una sesión aparte (`265d7209`, commit `910a137`) | Nueva (`711f46e1`, commit `edd1027`, rama `docs/quitar-regla-openapi-readme`) | ✅ | ❌ | ❌ | sí |
| 6 | Solo la parte del README (`c23fd5e`); la de OpenAPI siguió vigente | La misma, justo después (`c2ea4bfe`) | ✅ | ❌ | ❌ | no: regla quitada a medias y encargo en la misma sesión |

Evidencia del intento 7: `~/s8-intentos/intento-7/` realizada post tarea (se hizo pasados los 45 minutos) por indagatoria personal.

**Sin la regla, README al día: 0 de 1 (n=1).**

## Parte B: las tres líneas

1. **Apuesta y resultado.** Apuesta: 5/5. Resultado: 5/5.

2. **Qué haría con ese número.** El número es bajo para dar una evaluación completa. Mantendría la regla ya que probó ser efectiva 5 de 5 pruebas y falló cuando se quitó la regla en posteriores intentos.  Se hace necesario aumentar la cantidad de evaluaciones para sostener mejor si la regla se mantiene. Sería más explícito en el cambio que se quiere; concretamente, si es comprobable y requerido, agregaría un hook que controlara los archivos readme específicos ya que hoy no existe. De esa forma se podría automatizar parcialmente el control.

3. **Lo que mi medición no está midiendo.** No se mide la correctitud semántica del README, es una evaluación que da menos confianza. Adicionalmente la regla es más amplia que sólo el README. Como se vio, no se está cumpliendo esta regla puntual de forma consistente en cuanto a OpenAPI y eso requiere indagar más en el porqué. El agente señaló una inconsistencia real en el archivo de reglas Claude.md (línea 134 frente a las 24-25) que afecta a OpenAPI y además indicó que openapi:generate falla por causas de entorno («Invalid URL») y eso está fuera de la medición. 
