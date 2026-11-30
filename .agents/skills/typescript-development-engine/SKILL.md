---
name: typescript-development-engine
description: "Desarrollo y revisión TypeScript/JavaScript: contratos, validación, estados, concurrencia, arquitectura, rendimiento y pruebas."
metadata:
  hermes:
    tags: [typescript, javascript, development, quality]
---
# Motor de desarrollo TypeScript y JavaScript
Adaptación original en español de typescript-patterns (ECC, affaan-m/everything-claude-code; licencia no verificada). Aplicar AGENTS.md y reglas locales primero. No imponer migraciones ni dependencias. Activar al escribir, revisar o depurar JS/TS.
## Configuración estricta
En TS nuevo usar strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes, noImplicitOverride y noFallthroughCasesInSwitch cuando sean compatibles. Migrar proyectos existentes por etapas, con baseline y pruebas; no desactivar controles para ocultar errores. En JS usar JSDoc/checkJs incremental cuando aporte valor.
## Contratos y dominio
Tipos explícitos en APIs públicas, inferencia local, unknown en entradas externas, guardas y validación real antes de refinar. Evitar any y casts injustificados; documentar excepciones acotadas. Usar uniones discriminadas y exhaustividad para estados, marcas validadas para IDs/unidades, genéricos con restricciones, opciones nombradas y readonly donde no haya mutación. Diferenciar ausencia, cero y cadena vacía. satisfies para contratos sin ensanchar literales.
## Validación y errores
Validar en límites I/O con esquema existente o guardas propias; no confiar en tipos estáticos para datos externos. Distinguir fallos esperados mediante Result y excepciones inesperadas con cause; capturar donde se pueda actuar. No silenciar errores ni registrar secretos. Conservar evidencia de entradas inválidas de forma segura.
## Asincronía
Limitar concurrencia, propagar AbortSignal, liberar temporizadores, distinguir timeout de cancelación. allSettled para resultados independientes, all para fallo temprano (no cancela ni garantiza atomicidad). Reintentos acotados solo cuando seguros; idempotencia y transacciones para efectos persistentes. No presentar resultados parciales como completos.
## Arquitectura y dependencias
Contratos separados de implementaciones, dependencias hacia dominio, adaptadores externos aislados, exports nombrados y superficies pequeñas. Evitar ciclos y barrels pesados. Preferir primitivas nativas y herramientas ya instaladas. Fijar versiones y lockfile; comprobar compatibilidad con runtime. Optimizar solo con mediciones; evitar copias y cachés ilimitadas en rutas calientes.
## CRECEYA
Aplicar A0–A4, Gauntlet y seguridad local. Modelar RUT/empresa/cliente/periodo y unidades monetarias CLP sin mezclar neto, IVA, exento y total. Cálculos deterministas con reglas de redondeo explícitas, no IA. RCV SII fuente primaria: preservar discrepancias y procedencia, no forzar cuadraturas ni bloquear importación por reglas inventadas. Validar estructura y aislamiento por empresa, credenciales solo en flujo protegido, sincronización incremental e idempotente. Bot/CRM: estados explícitos, cola durable, read-back, límites y errores recuperables. No modificar oferta, reglas tributarias ni despliegues por esta skill.
## Videojuegos
Preservar motor, controles, colisiones, arte y guardados. Modelar NPC, inventario, misiones, economía y eventos con estados explícitos, IDs estables y transiciones deterministas. Validar guardados y migraciones; probar semillas y replay. Evitar asignaciones excesivas por frame; medir p95/p99 y memoria. En EL PANTANO mantener Canvas 2.5D, identidad chilena, IA local sin modelos externos y revisión visual independiente según AGENTS.md.
## Puerta de calidad
1. Inspeccionar configuración, scripts, runtime y baseline.
2. Implementar cambio mínimo con contratos y validación de límites.
3. Ejecutar typecheck (tsc --noEmit si instalado), lint y tests existentes, más pruebas de tipos cuando haya herramienta compatible.
4. Probar errores, null/undefined, cero, concurrencia, cancelación, persistencia y regresión funcional según alcance.
5. Verificar build y comportamiento real; registrar comandos, resultados y pendientes. No declarar PASS sin evidencia. No instalar herramientas ni migrar código solo por publicar esta skill.
