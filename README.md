# Laboratorio 10 — Implementación de Modelo de Calidad de Software (CMMI Nivel 3)

**Estudiante:** Marco Ramiro Quispe Flores  
**Curso:** Calidad de Software — UNSA  
**Repositorio:** `https://github.com/MarcoQF05/calidad-lab10-quispe.git`

## Evidencias y Ejecuciones
* **Línea base (v1 — commit `a010e1f`):** Ejecución inicial en GitHub Actions con hallazgo `I001` en `test_total.py` y defecto de umbral `monto > 100` en `total.py` (`[URL_V1]`).
* **Incidencia (`INC-01`):** Registrada con severidad alta por el fallo en `RQ-02` / `test_umbral` y el hallazgo estático `I001` (`[URL_INC01]`).
* **Versión corregida (v2 — commit `201565c`, `Calidad #2`):** `All checks passed!` en Ruff y `4/4` pruebas aprobadas en `unittest` (`[URL_V2]`).
* **Plantillas y reporte:** `P1` (Ficha de proceso), `P2` (Tablero Kanban), `P3` (Incidencia), `P4` (Matriz de trazabilidad), `P5` (Tablero de control) y `P6` (Acta de revisión y mejora) documentadas en el informe de laboratorio.

## Tablero Kanban (P2)
| ID | Tarea | Estado | Responsable | Criterio de cierre | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Definir proceso, brechas y requisitos | Hecho | Marco Quispe | Ficha `P1` y requisitos documentados | Informe / `README.md` |
| T-02 | Establecer línea base (v1) y ejecutar workflow | Hecho | Marco Quispe | Archivos base subidos y ejecutados en Actions | Commit `a010e1f` |
| T-03 | Registrar `INC-01`, corregir defecto y re-ejecutar (v2) | Hecho | Marco Quispe | `monto >= 100`, Ruff sin errores y 4/4 tests OK | Commit `201565c` (`Calidad #2`) |
| T-04 | Completar trazabilidad, indicadores y liberación | Hecho | Marco Quispe | Plantillas `P4`–`P6` y decisión de liberación | Informe Lab 10 |

## Decisión de Liberación
**Liberación autorizada** para la versión `v2` (commit `201565c`, workflow `Calidad #2`), al cumplirse las cuatro metas sobre la misma versión final:
* **Pruebas aprobadas:** `4/4` (`100%`)
* **Trazabilidad validada:** `3/3` (`100%`)
* **Defectos altos abiertos:** `0` (`INC-01` cerrada)
* **Análisis estático (Ruff):** `0` hallazgos

## Cuestionario
1. **¿Qué evidencia del piloto demuestra que se aplicó un proceso definido y qué evidencia faltaría para demostrar su adopción organizacional?**  
   El proceso definido queda respaldado por la ficha `P1`, el tablero Kanban `P2`, el registro `INC-01`, la matriz `P4`, el tablero de control `P5`, el acta `P6` y las ejecuciones trazables en GitHub Actions (`a010e1f` y `201565c`). Para demostrar la adopción organizacional bajo CMMI Nivel 3 faltarían registros de uso sostenido en múltiples proyectos reales, evidencias de capacitación, métricas organizacionales consolidadas y revisiones o evaluaciones independientes.

2. **¿Cómo se distingue la verificación del código de la validación de RQ-02 en el caso trabajado?**  
   La verificación comprueba que el código y su estilo cumplen las reglas técnicas y pruebas unitarias (`Ruff` sin hallazgos y `test_umbral` / `test_mayor` aprobados), mientras que la validación confirma que ese comportamiento cumple la regla de negocio de aplicar un descuento de S/ 10 a partir de S/ 100.

3. **¿Qué decisión corresponde si las cuatro pruebas aprueban, pero falta evidencia del análisis estático de la versión final? Justificar con la regla de liberación.**  
   Corresponde **no autorizar la liberación** (mantenerla como pendiente hasta contar con el resultado de Ruff de la versión final). La regla exige cumplir las cuatro metas simultáneamente sobre la misma versión final; si falta la evidencia de uno de los controles, el criterio no está demostrado.
