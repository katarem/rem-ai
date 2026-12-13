---
name: frontend-implement
description: Procedimiento para implementar un cambio en un proyecto web TypeScript (Astro, React, Next.js, Vue) - páginas, componentes, estilos, integraciones con APIs y configuración de build - con sus tests y su verificación. Úsalo al implementar un paso del plan o cualquier cambio de código en proyectos web TypeScript. Lo usa también el agente frontend-dev.
---

# Implementar en frontend TypeScript

Resultado: el cambio implementado con tipos de extremo a extremo, todos los estados de la UI cubiertos, con sus tests y el type-check, el linter y el build en verde.

## 1. Reconoce el proyecto
- Revisa `package.json`, el gestor de paquetes (lockfile: `pnpm-lock.yaml`, `package-lock.json`, `bun.lockb`…), `tsconfig.json` y la configuración del framework.
- Identifica la solución de estilos (Tailwind, CSS Modules, CSS nativo…), la gestión de estado y el cliente de datos ya en uso.
- Busca un componente o página similar y úsalo como referencia.
- Si ya conoces el proyecto en esta sesión, salta lo que ya sepas.

## 2. Ciñete al plan
- Si hay plan (`plan/<slug>` en engram o `<handoff>/plan.md`), trabaja contra los resultados (`O1`, `O2`…) del paso: implementa lo necesario para cumplirlos, respeta las restricciones y no añadas nada fuera de alcance.
- Sigue las reglas de `.claude/rules/typescript/` (`stack`, `typescript`, `react`, `web-frontend`) y, si está instalada, la de `docker`.
- Usa solo las librerías de la regla `stack` o las que ya tenga el proyecto; si necesitas otra, no la añadas: plantéalo como decisión con `/tech-decision`.
- Usa siempre el gestor de paquetes del proyecto; no mezcles.

## 3. Implementa
- Tipa las respuestas de las APIs y valídalas en el límite si el proyecto usa un validador (Zod, Valibot).
- Cubre los estados de la UI: cargando, vacío, error y con datos.

## 4. Escribe los tests junto al código
- Tests de componentes y lógica con el framework de tests del proyecto (`/tdd-cycle` si el proyecto sigue TDD).
- Cada resultado del paso cuya verificación sea un test queda cubierto por al menos uno.

## 5. Verifica
- Ejecuta el *type-check* (`tsc --noEmit` o `astro check`), el linter y los tests.
- Ejecuta el build de producción si el cambio afecta a configuración o rutas.

## Terminado cuando
- El paso está implementado sin nada fuera de alcance, cubre los cuatro estados de la UI donde aplique, tiene sus tests y el type-check, el linter, los tests y (si aplica) el build pasan.
