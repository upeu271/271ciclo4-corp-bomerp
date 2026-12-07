# Base de Datos II - Producto de Unidad 3

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.**

Garantizas la continuidad del negocio con respaldo, recuperación, monitoreo y diagnóstico, y sustentas el producto final.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Estrategia de respaldo | RMAN completo e incremental. | S13 |
| Exportación y recuperación | Data Pump y recuperación a un punto en el tiempo. | S13 |
| Monitoreo y diagnóstico | Sesiones, bloqueos y rendimiento. | S14 |
| Evidencias integradas | Programación, seguridad, auditoría, optimización y recuperación. | S15 |
| Documentación de operación | Procedimientos reproducibles. | S14-S16 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Base administrada U2"] --> B["Respaldo"] --> C["Recuperación"] --> D["Monitoreo"] --> E["Sustentación"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Implementa estrategias de backup y recovery con RMAN | 16% | CE022-N2 (completa) | Backup completo e incremental reales, con evidencia de al menos un datafile omitido por no haber cambiado, y `ARCHIVELOG` verificado. | Backup completo e incremental presentes, sin evidencia de omisión real. | Solo backup completo, sin incremental. | No presenta backup con RMAN. | |
| 2. Usa Data Pump y escenarios de recuperación como PITR | 16% | CE022-N2 (completa) | PITR verificado con un incidente real (el cambio correcto sobrevive, el incidente no) y Data Pump ejecutado con directorio persistente. | Uno de los dos completo, el otro parcial o solo documentado. | Ambos mencionados sin ejecución real. | No presenta PITR ni Data Pump. | |
| 3. Monitorea sesiones, bloqueos y rendimiento con vistas administrativas y herramientas Oracle | 16% | CE022-N2 (completa) | Bloqueo real diagnosticado y resuelto con `DBA_BLOCKERS`/`DBA_WAITERS`, objetos inválidos revisados, rendimiento medido con `V$SYSSTAT`, todo confirmado también en Enterprise Manager Express. | Monitoreo presente, sin confirmar en Enterprise Manager Express o con alguna evidencia incompleta. | Vistas consultadas sin interpretación ni verificación real. | No presenta evidencia de monitoreo. | |
| 4. Sustenta evidencias técnicas de programación, administración, seguridad, auditoría, optimización y recuperación | 16% | CE022-N2 (completa) + CE023-N1 (cierre acumulado) | Sustentación coherente que conecta U1 (PL/SQL), U2 (administración) y U3 (backup/monitoreo) sobre el mismo proyecto real. | Sustentación completa, con la conexión entre unidades parcialmente explicada. | Sustentación centrada solo en U3, sin conectar con el trabajo acumulado. | No sustenta evidencia técnica acumulada. | |
| 5. Presenta el producto final operativo, auditado y resiliente | 16% | CE022-N2 (completa) | `bd2-producto.md` completo y coherente con los objetos Oracle reales, con las evidencias mínimas de la sección 2 verificables en vivo. | Producto completo, con alguna evidencia mínima incompleta. | Producto incompleto o con evidencias no verificables en vivo. | No presenta producto final. | |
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

Los cinco criterios técnicos son cita literal de los criterios de evaluación del producto de la Unidad III del sílabo; el criterio 6 corresponde a la sustentación exigida por el mismo sílabo (sesión 15, actividad 2).
