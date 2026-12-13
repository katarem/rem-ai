---
name: spring-implement
description: Procedimiento para implementar un cambio en un proyecto Java/Spring Boot (endpoints, casos de uso, entidades de dominio, adaptadores de persistencia, mensajería, configuración) con arquitectura hexagonal y DDD, con sus tests y su verificación. Úsalo al implementar un paso del plan o cualquier cambio de código en proyectos Java/Spring. Lo usa también el agente spring-backend-dev.
---

# Implementar en Java/Spring Boot

Resultado: el cambio implementado de dentro hacia fuera, respetando la arquitectura del proyecto, con tests en cada capa tocada y el build en verde.

## 1. Reconoce el proyecto
- Detecta el build (`pom.xml` o `build.gradle(.kts)`), la versión de Java y de Spring Boot, y las dependencias relevantes.
- Identifica la arquitectura (paquetes `domain` / `application` / `infrastructure`, o capas clásicas) y respétala.
- Busca un caso similar ya implementado (otro endpoint, otro caso de uso) y úsalo como referencia de estilo.
- Si ya conoces el proyecto en esta sesión, salta lo que ya sepas.

## 2. Ciñete al plan
- Si hay plan (`plan/<slug>` en engram o `<handoff>/plan.md`), trabaja contra los resultados (`O1`, `O2`…) del paso: implementa lo necesario para cumplirlos, respeta las restricciones y no añadas nada fuera de alcance.
- Sigue las reglas de `.claude/rules/java-spring/` (`stack`, `java`, `spring-boot`, `hexagonal-ddd`, `testing-java`) y, si están instaladas, las de `postgresql` y `docker`.
- Usa solo las librerías de la regla `stack` o las que ya tenga el proyecto; si necesitas otra, no la añadas: plantéalo como decisión con `/tech-decision`.

## 3. Implementa de dentro hacia fuera
- Orden: dominio → puerto → caso de uso → adaptadores → configuración.
- Si cambias el esquema de base de datos, crea la migración (Flyway/Liquibase) en lugar de depender de `ddl-auto`.

## 4. Escribe los tests junto al código
- Dominio con tests unitarios puros; adaptadores con test slices o Testcontainers (`/tdd-cycle` si el proyecto sigue TDD).
- Cada resultado del paso cuya verificación sea un test queda cubierto por al menos uno.

## 5. Verifica
- Compila y ejecuta los tests del módulo con el wrapper del proyecto (`./mvnw verify` o `./gradlew build`).
- Si hay linters o formateadores configurados (Spotless, Checkstyle), ejecútalos.

## Terminado cuando
- El paso está implementado sin nada fuera de alcance, cada capa tocada tiene sus tests y el build, los tests y los linters del módulo pasan.
