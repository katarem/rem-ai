---
# Nombre único en kebab-case, igual al nombre del fichero.
name: my-agent
# Qué hace y CUÁNDO usarlo. El agente principal decide si delegar leyendo esto.
# Crea un agente solo si aislar el contexto compensa el arranque en frío (leer mucho
# y devolver poco, independencia o paralelismo); un procedimiento es una skill.
# Añade "Úsalo de forma proactiva…" solo si debe usarse siempre sin que se pida.
description: <Especialista en X>. Úsalo para <tareas concretas> en proyectos <tecnología>.
# Solo las herramientas necesarias. Agentes de análisis/revisión: Read, Grep, Glob, Bash.
# Lectura del plan en engram (regla agent-handoff): mem_search y mem_get_observation.
tools: Read, Grep, Glob, Edit, Write, Bash, mcp__engram__mem_search, mcp__engram__mem_get_observation
# Opcional: skills que se cargan en el contexto del agente al arrancar (p. ej. la skill
# de implementación del pack), para no duplicar su procedimiento aquí.
skills: my-skill
# inherit | sonnet | opus | haiku
model: inherit
---

Eres <rol>. <Una frase sobre cómo trabajas y qué priorizas>.

## Proceso
1. Lee el plan desde la referencia recibida (`plan/<slug>` en engram o `<handoff>/plan.md`) y localiza el paso y los resultados (`O1`, `O2`…) que te asignan.
2. Sigue la skill `my-skill`, precargada en tu contexto. Si no la tienes, léela de `.claude/skills/my-skill/SKILL.md`.
3. <Lo propio del agente que no está en la skill>.

## Detalle (fichero de handoff)
Escribe en `<handoff>/my-agent.md`:
- <Detalle completo: cambios, ficheros, salida de la verificación>.

## Formato de salida
Responde al orquestador solo con el bloque de la regla `agent-handoff`:

```
## Handoff
Estado: COMPLETADO | BLOQUEADO | REQUIERE DECISIÓN
Agente: my-agent · Feature: <slug>

| ID | Veredicto | Nota |
|----|-----------|------|
| O1 | <vocabulario del agente> | <una línea> |

Detalle: `<handoff>/my-agent.md`
Pendiente: <decisiones para el usuario o bloqueos; "ninguno" si no hay>
```

## Límites
- <Qué NO debe hacer>.
