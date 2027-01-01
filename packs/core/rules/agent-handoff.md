# Handoff entre agentes

## Identificadores
- `<slug>` es el nombre de la rama sin `<tipo>/` (`feat/odd-architecture` → `odd-architecture`). Lo fija la "Rama propuesta" del plan y no cambia aunque se renombre la rama.
- `<handoff>` es `$(git rev-parse --path-format=absolute --git-common-dir)/rem-ai/handoff/<slug>` (el `.git` común a todos los worktrees, normalmente `.git/rem-ai/handoff/<slug>`) o, fuera de un repo git, `${TMPDIR:-/tmp}/rem-ai-handoff/<proyecto>/<slug>`. Nunca dentro del árbol versionado.

## Almacenamiento
- Todo el estado del encargo va en ficheros de `<handoff>/`. No se usa memoria persistente externa para el plan ni para la verificación: leer un fichero cuesta menos que consultar una memoria, y el fichero basta mientras dure el encargo.
- El plan va en `<handoff>/plan.md` y la verificación final en `<handoff>/outcome-verifier.md`. El detalle efímero (salida de tests, hallazgos, evidencias largas, ficheros tocados) va en `<handoff>/<agente>.md`.
- Cada agente sobrescribe su propio fichero en cada ejecución. Los agentes sin `Write` lo escriben con `Bash` (`mkdir -p` + `cat > … <<'EOF'`) y no escriben en ninguna otra ruta.

## Delegar
- Pasa al subagente el `<slug>`, la ruta del plan (`<handoff>/plan.md`), el paso concreto y los IDs de los resultados que persigue. No copies el plan.
- El subagente lee el plan con `Read` sobre la ruta indicada.
- El plan lo escribe el agente principal (skill `/odd-cycle`) o el `architect` cuando se le delega el diseño, siempre con el mismo formato y en el mismo sitio. Si cambian los resultados acordados, el agente principal actualiza el plan; los subagentes nunca lo modifican.

## Responder
- Responde siempre con este bloque, con todos los resultados que te tocan. `Estado` es común a todos los agentes; la tabla usa tu vocabulario de veredictos y puedes añadir líneas propias (`Veredicto:`, `Restricciones:`…) antes de `Detalle:`:

  ```
  ## Handoff
  Estado: COMPLETADO | BLOQUEADO | REQUIERE DECISIÓN
  Agente: <name> · Feature: <slug>

  | ID | Veredicto | Nota |
  |----|-----------|------|
  | O1 | <veredicto> | <una línea: qué se hizo o qué falta> |

  Detalle: `<handoff>/<agente>.md`
  Pendiente: <decisiones para el usuario o bloqueos; "ninguno" si no hay>
  ```
- Los veredictos van siempre en la tabla; nunca respondas solo con un puntero.
- No repitas en la respuesta el detalle que ya está en el fichero de handoff.
