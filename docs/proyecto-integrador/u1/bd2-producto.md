# Base de Datos II - Producto de Unidad 1

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Motor transaccional Oracle optimizado.**

Implementas lógica transaccional en el servidor y optimizas consultas con PL/SQL, triggers, excepciones, estadísticas e índices.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Esquema y tablas del catálogo | Base transaccional del caso de negocio. | S1 |
| Función y procedimientos PL/SQL | Reglas y operaciones en el servidor. | S1 |
| Triggers DML | Reglas automáticas y auditoría básica. | S2 |
| Excepciones | Errores controlados y registrados. | S3 |
| Consultas optimizadas | Plan de ejecución y estadísticas, antes y después. | S4 |
| Índices | Estrategia según selectividad. | S5 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Esquema y tablas"] --> B["PL/SQL"] --> C["Triggers"] --> D["Excepciones"] --> E["Consultas e índices"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Implementa procedimientos y funciones PL/SQL alineados al negocio | 16% | CE023-N1 | Procedimientos y funciones correctos, probados con casos válidos e inválidos, alineados a una regla real del proyecto. | Procedimientos y funciones correctos, con pruebas parciales. | Procedimientos incompletos o sin alineación clara al negocio. | No presenta procedimientos ni funciones PL/SQL. | |
| 2. Automatiza reglas mediante triggers DML | 16% | CE023-N1 | Al menos un trigger de regla de negocio y uno de auditoría, disparados y verificados en vivo. | Triggers presentes, con verificación parcial. | Un solo trigger funcional, o sin verificación clara. | No presenta triggers. | |
| 3. Controla errores mediante manejo de excepciones | 16% | CE023-N1 | Excepciones predefinidas y personalizadas, con registro de errores probado con casos reales. | Manejo de excepciones presente, con registro parcial. | Manejo de excepciones incompleto o sin registro. | No maneja excepciones. | |
| 4. Analiza y mejora consultas mediante Explain Plan, CBO y DBMS_STATS | 16% | CE023-N1 | Comparación completa (antes/después de estadísticas y de una reescritura), con `COST`/`ROWS` interpretados correctamente. | Comparación presente, con interpretación parcial. | Un solo `EXPLAIN PLAN` capturado, sin comparación real. | No presenta `EXPLAIN PLAN`. | |
| 5. Aplica estrategias de indexación según selectividad y necesidades de consulta | 16% | CE023-N1 | Selectividad medida antes de crear cada índice, con al menos un caso de índice correctamente descartado. | Índices creados con selectividad medida, sin caso de descarte. | Índices creados sin medir selectividad. | No presenta índices ni selectividad medida. | |
| 6. Sustentación | 20% | CG | Sustenta con claridad y profesionalismo su aporte individual, respondiendo con precisión las preguntas del jurado. | Sustenta con solvencia, con detalles menores en claridad, orden o precisión. | Sustenta con dificultad; claridad, orden o precisión insuficientes. | No sustenta adecuadamente ni demuestra su aporte individual. | |

Nota final = suma de (`Peso` / 100 × `Puntos de la calificación obtenida`) = ____ / 20.

`CG` = Competencia General "Carácter y Aprendizaje Autónomo" del sílabo.

**Tabla 3. Subaspectos de la sustentación**

| Subaspecto | Qué observa |
|---|---|
| 1. Aporte individual | Cada integrante demuestra lo que construyó. |
| 2. Comunicación y orden | Claridad, estructura, tiempo y lenguaje técnico. |
| 3. Presentación personal y actitud | Puntualidad, vestimenta adecuada, actitud profesional, honestidad y coherencia con los valores institucionales. |
| 4. Repositorio y estándares | Topics académicos, organización y commits ([guía](../index.md)). |
| 5. MkDocs o equivalente | Documentación publicada, navegable y alineada. |
| 6. Pitch o demo ejecutiva | Introducción breve del producto y su avance. |

## 3. Trazabilidad

Los criterios 1 a 5 son cita literal de los criterios de evaluación del producto de la Unidad I del sílabo; el criterio 6 corresponde a la sustentación exigida por el mismo sílabo (sesión 6, actividad 2). Cada criterio se sustenta con un objeto Oracle del esquema del equipo y su script reproducible.
