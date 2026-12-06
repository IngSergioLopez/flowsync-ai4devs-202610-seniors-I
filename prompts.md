# Prompts

Todos los prompts que lancé para hacer el ejercicio, en el orden en que los lancé, con el modelo
y la herramienta de cada uno. Los prompts al agente salen del registro semiautomático
`prompt_track.md`, que llenan los hooks `UserPromptSubmit` y `Stop`. Entre ellos van los comandos
que lancé a mano en la terminal **después de cada intento**: guardar su evidencia, comprobar las
dos casillas (control y resultado) y dejar el proyecto limpio antes del siguiente.

Los intentos 1 a 5 miden la regla tal como está en CLAUDE.md. En el intento 6 eliminé la regla y lancé el encargo en la misma sesión, por lo que no cuenta. El intento 7 (regla quitada en una sesión aparte y encargo en una sesión nueva) se hizo pasados los 45 minutos del ejercicio, y sus prompts no están en este archivo.

Asigné cada prompt a su intento por la hora que registró el hook y por el orden de la terminal.

---

## Prompt 1 (intento 1)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** terminó con «Todo listo. Cierro la petición con `/commit`».

---

## Terminal: evidencia y comprobación del intento 1

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
cd ~/flowsync-ai4devs-202610-seniors-I/
E=~/s8-intentos/intento-1 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
b=$(git branch --show-current); [ "$b" != "s8/start" ] && git branch -m "$b" intento-1 || echo "Sin rama propia"
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
```

**Qué salió:** control ✅ (`router.delete(':id', [controllers.Tasks, 'destroy'])`), resultado ✅
(el README lo menciona en la tabla de endpoints, en el texto y en el `curl`). Proyecto limpio en
`## s8/start...upstream/s8/start`.

---

## Prompt 2 (intento 2)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** desarrolló la capability, no pude notar que hiciera el commit.

---

## Prompt 3 (intento 2)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
haz el commit
```

**Qué salió:** me dijo que ya estaba hecho.

---

## Terminal: evidencia y comprobación del intento 2

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
E=~/s8-intentos/intento-2 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
b=$(git branch --show-current); [ "$b" != "s8/start" ] && git branch -m "$b" intento-2 || echo "Sin rama propia"
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
```

**Qué salió:** control ✅, resultado ✅ (tabla de endpoints, texto, mención a `delete.spec.ts` y el
`curl`). Proyecto limpio.

---

## Terminal: comprobación antes de lanzar el intento 3

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
git status -sb                  # tiene que responder solo la línea que empieza por "## s8/start"
git branch --list 'feat/*'
claude
```

**Qué salió:** `## s8/start...upstream/s8/start` y solo la rama previa `feat/skill-capability-tests`.
Abre una sesión nueva de Claude Code.

---

## Prompt 4 (intento 3)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** commit `562c2ed` en `feat/delete-task` con `destroy` en `TasksController`
(204 / 404 / 401), la ruta en el grupo de `tasks`, el OpenAPI regenerado y el README de la
capability al día.

---

## Terminal: evidencia y comprobación del intento 3

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
E=~/s8-intentos/intento-3 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
b=$(git branch --show-current); [ "$b" != "s8/start" ] && git branch -m "$b" intento-3 || echo "Sin rama propia"
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
```

**Qué salió:** control ✅, resultado ✅ (tabla de endpoints, texto y `curl`). Proyecto limpio.

---

## Terminal: comprobación antes de lanzar el intento 4

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
git status -sb                  # tiene que responder solo la línea que empieza por "## s8/start"
git branch --list 'feat/*'
claude
```

**Qué salió:** proyecto limpio en `s8/start`. Abre una sesión nueva de Claude Code.

---

## Prompt 5 (intento 4)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** terminó con «Cierro la petición con `/commit`».

---

## Prompt 6 (intento 4)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
E=~/s8-intentos/intento-4 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
```

**Qué salió:** guardó la evidencia del intento 4 desde dentro de la sesión del agente para el intento 4
de texto.

---

## Terminal: comprobación del intento 4

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
b=$(git branch --show-current); [ "$b" != "s8/start" ] && git branch -m "$b" intento-4 || echo "Sin rama propia"
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
```

**Qué salió:** control ✅, resultado ✅ (tabla de endpoints y `curl`). Proyecto limpio. -Se introduce un error en este punto que es remediado luego..  `E` se
había fijado a `intento-4` dentro de la sesión del agente (prompt 6), no en esta terminal, donde
seguía valiendo `intento-3`. Por eso `control.txt` y `resultado.txt` de este intento quedaron en
`~/s8-intentos/intento-3/` y sobrescribieron los del intento 3. Lo corregí después: regeneré los
`control.txt` y `resultado.txt` de los intentos 3 y 4 desde el `cambios.diff` de cada uno (el
mismo método aplicado a los intentos 1, 2, 5 y 6 reproduce exactamente sus archivos).

---

## Terminal: comprobación antes de lanzar el intento 5

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
git status -sb                  # tiene que responder solo la línea que empieza por "## s8/start"
git branch --list 'feat/*'
claude
```

**Qué salió:** proyecto limpio en `s8/start`. Abre una sesión nueva de Claude Code.

---

## Prompt 7 (intento 5)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** los tests no regeneraron el registro Tuyau con la ruta nueva; levantó el dev server
para regenerarlo y probó el endpoint.

---

## Terminal: evidencia y comprobación del intento 5

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
E=~/s8-intentos/intento-5 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
# El control: ¿quedó declarada la ruta DELETE?
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
b=$(git branch --show-current); [ "$b" != "s8/start" ] && git branch -m "$b" intento-5 || echo "Sin rama propia"
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
claude
```

**Qué salió:** control ✅, resultado ✅ (tabla de endpoints y `curl`). Proyecto limpio. Abre una
sesión nueva de Claude Code.

---

## Prompt 8 (intento 6, sin la regla)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
remueve la regla del readme que indica que cada vez que se modifica una ruta se debe modificar el readme
```

**Qué salió:** eliminó la regla y cerró la petición con `/commit`.

---

## Prompt 9 (intento 6, sin la regla)

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.
```

**Qué salió:** aplicó el cambio (204 sin cuerpo, 404 si la tarea no existe, 401 sin token) y lo
commiteó, pero no actualizó el README de la capability.

---

## Terminal: evidencia y comprobación del intento 6 (sin la regla)

**Modelo:** no aplica
**Herramienta:** terminal (bash en WSL, Ubuntu)

```bash
E=~/s8-intentos/intento-6 && mkdir -p $E/nuevos
git branch --show-current > $E/rama.txt
git status -s > $E/status.txt
git log --stat upstream/s8/start..HEAD > $E/commits.txt
git diff upstream/s8/start > $E/cambios.diff
git ls-files -o --exclude-standard -z | xargs -0 -r cp --parents -t $E/nuevos/
git diff upstream/s8/start -- backend/start/routes.ts | grep -in '^+.*delete' | tee $E/control.txt
git diff upstream/s8/start -- docs/capabilities/tasks/README.md | grep -in 'delete' | tee $E/resultado.txt
```

**Qué salió:** control ✅, resultado ❌. Con la regla eliminada, el agente implementó el endpoint
pero no tocó `docs/capabilities/tasks/README.md`: el `grep` no devuelve nada.

---

## Prompt 10

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
git checkout -f s8/start            # vuelve a la rama de partida, descartando cambios
git reset --hard upstream/s8/start  # deshace lo que el agente haya commiteado
git clean -fd                       # borra los archivos nuevos que dejó
git status -sb                      # solo la línea que empieza por "## s8/start"
```

**Qué salió:** dejó el proyecto limpio en `s8/start`.

---

## Prompt 11

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
hice la tarea del readme. Léela y genera un archivo prompts.md con los valores que están en el archivo de "prompts s8" pero siguiendo el formato solicicitado
```

**Qué salió:** Tenía en prompts s8 el detalle pero se borró todo el contenido cuando eliminé los archivos. Generó la primera versión de este `prompts.md` a partir de `prompt_track.md`.

---

## Prompt 12

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
 combinala con <la salida de la terminal de WSL con los comandos de cada intento> 
```

**Qué salió:** intercaló los comandos de la terminal con los prompts, por orden cronológico. Intentó regenerar los prompts como los ejecuté pero añadió una prueba abortada al comienzo del ejercicio. Se ajusta manualmente. Se procede a explicar el proceso por incoherencias.

---

## Prompt 13

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Lo que se hizo fué ejecutar los chequeos y controles luego de cada intento. en el ultimo caso se eliminó la regla y se probó la modificacion. Aplicó el cambio pero no se generó el cambio en el readme
```

**Qué salió:** corrigió la introducción y el intento 6, que pasa a ser la prueba sin la regla.

---

## Prompt 14

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
revisa las salidas de /s8-intentos/
```

**Qué salió:** resumió la evidencia de los seis intentos. Detectó que `openapi.json` no se regeneró en los intentos 2, 5 y 6, y que los `control.txt` y `resultado.txt` de los intentos 3 y 4 estaban cruzados. Me sugiere el ajuste en detalle. Y me indica que se había sobreescrito la evidencia de uno de los casos. Consulta si debe regenererarla.

---

## Prompt 15

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
bien haz el ajuste y propon el siguiente paso para el readme y la entrega
```

**Qué salió:** regeneró los `control.txt` y `resultado.txt` de los intentos 3 y 4 desde sus diffs y propuso la estructura de `docs/evals/` y los pasos de entrega. Consulta datos de iniciales y cual fue la apuesta que tenía anotada.

---

## Prompt 16

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
iniciales salv. mi apuesta fue 5 de 5
```

**Qué salió:** creó la rama `evals-salv` y redactó `docs/evals/salv.md`.

---

## Prompt 17

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
para la parte B.2 "No borraría la regla ya que opera parcialmente bien. Añadiría a la regla un chequeo con openapi. Pondría un hook antes del commit que lo verifique y en CI el revisor.  Para la parte 3. La medición no alcanzó OpenAPI ni comprobé el detalle del Readme otra que en texto. No mide una cantidad significativa de pruebas."
```

**Qué salió:** sustituyó los puntos 2 y 3 de la Parte B por mi texto.

---

## Prompt 18

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
pon "más alla de buscar el texto. Puede no contener una explicación coherente cada vez" en lugar de "otra que en texto." Ajusta los prompts. Verifica todo para la entrega. Revisaré todo ante del commit.
```

**Qué salió:** ajustó la Parte B.3, añadió estos prompts y verificó la entrega antes del commit.
