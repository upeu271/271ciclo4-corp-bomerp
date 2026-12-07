# Base de Datos II - Producto de Unidad 2

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Base de datos empresarial administrada, optimizada y asegurada.**

Administras la instancia, los usuarios, el almacenamiento, la seguridad, la auditoría y el rendimiento de la base.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Instancia y entorno Oracle | Arquitectura y administración desde Linux. | S7 |
| Usuarios, roles y privilegios | Mínimo privilegio y matriz de accesos. | S8 |
| Almacenamiento y auditoría | Tablespaces, redo, undo y auditoría. | S9 |
| Informe de rendimiento | Planes, estadísticas, AWR e índices. | S10 |
| Particionamiento | Estrategia para tablas de alto volumen. | S11 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Instancia"] --> B["Usuarios y roles"] --> C["Almacenamiento y auditoría"] --> D["Rendimiento"] --> E["Particionamiento"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Reconoce la arquitectura Oracle y administra la instancia desde Linux | 16% | CE022-N2 (parcial) | Componentes de instancia (SGA, PGA, procesos *background*) identificados y administración real como `SYSDBA` desde Oracle Linux, verificada en vivo. | Componentes identificados, con administración `SYSDBA` parcialmente verificada. | Componentes mencionados sin administración real verificable. | No presenta administración de instancia verificable. | |
| 2. Configura usuarios, roles y privilegios bajo mínimo privilegio | 16% | CE022-N2 (parcial) | Usuarios y roles creados con privilegios mínimos justificados, con matriz de accesos verificable contra el proyecto real. | Usuarios y roles creados, con la justificación de mínimo privilegio incompleta. | Usuarios creados con privilegios excesivos o sin matriz de accesos. | No presenta usuarios ni roles configurados. | |
| 3. Administra almacenamiento, seguridad y auditoría | 16% | CE022-N2 (parcial) | Estructura de almacenamiento documentada y auditoría de sentencias o acceso activa, verificada con evidencia real (Enterprise Manager Express o vistas `DBA_AUDIT_*`). | Estructura y auditoría presentes, con verificación parcial. | Estructura o auditoría incompleta. | No presenta administración de almacenamiento ni auditoría. | |
| 4. Optimiza rendimiento mediante estadísticas, planes, AWR e índices | 16% | CE022-N2 (parcial) | Comparación real de `EXPLAIN PLAN` antes/después de estadísticas e índices, con AWR consultado dentro del límite de licencia de Oracle Database Free. | Comparación presente, con AWR o interpretación parcial. | Un solo `EXPLAIN PLAN`, sin comparación ni AWR. | No presenta evidencia de optimización de rendimiento. | |
| 5. Aplica particionamiento para escalabilidad | 16% | CE022-N2 (parcial) | Tabla particionada (Range, Hash, List o Composite) con *partition pruning* verificado contra `EXPLAIN PLAN`, incluido el caso en que una consulta mal escrita lo desactiva. | Tabla particionada y verificada, sin reproducir el caso que desactiva el *pruning*. | Particionamiento mencionado sin verificación real del *pruning*. | No presenta particionamiento ni justificación técnica de por qué no aplica. | |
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

Los criterios 1 a 5 son cita literal de los criterios de evaluación del producto de la Unidad II del sílabo; el criterio 6 corresponde a la sustentación exigida por el mismo sílabo (sesión 12, actividad 2).
