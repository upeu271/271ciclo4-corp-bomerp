# Lenguaje de Programación II - Producto de Unidad 1

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.**

Desarrollas un backend REST ejecutable, conectado a la base de datos y organizado por capas, con CRUD, objetos relacionados y una operación cabecera–detalle.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Proyecto backend y configuración | Conexión a la base, perfiles y verificación. | S1 |
| CRUD de la entidad principal | Entidad, repositorio, servicio y controlador. | S2 |
| Objetos relacionados | Asociación entre dos entidades con DTO. | S3 |
| Operación cabecera–detalle | Registro atómico con cálculos y estados. | S4 |
| Consultas, reportes y CORS | Filtros, orden y agregaciones. | S5 |
| Logs y pruebas de API | Evidencia transversal. | S1-S5 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Proyecto y conexión"] --> B["CRUD"] --> C["Relacionados"] --> D["Cabecera–detalle"] --> E["Consultas y CORS"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Crea y configura el proyecto backend con ORM, conexión a la base de datos, recurso REST inicial, DTO y documentación de API | 16% | CE023-N2 (parcial) | Proyecto ejecutable, conectado a Oracle, con contrato y versionado de API documentados y verificables en vivo. | Proyecto ejecutable y conectado, con documentación parcial. | Proyecto ejecutable con conexión o documentación incompleta. | No presenta un proyecto backend ejecutable. | |
| 2. Implementa un CRUD REST completo, con validaciones, excepciones, logs y pruebas transversales | 16% | CE023-N2 (parcial) | CRUD completo con validación, manejo de errores y trazabilidad probados con casos reales. | CRUD completo con validación parcial o trazabilidad incompleta. | CRUD incompleto o sin manejo de errores. | No presenta CRUD funcional. | |
| 3. Gestiona objetos relacionados mediante ORM, DTO y reglas de asociación | 16% | CE023-N2 (parcial) | Asociación entre entidades con DTO relacionado y navegación controlada, verificada en vivo. | Asociación funcional, con detalles menores en la navegación o el DTO. | Asociación incompleta o sin control de referencias. | No implementa objetos relacionados. | |
| 4. Implementa una operación cabecera-detalle con registro atómico, cálculos, estados, consistencia, commit y rollback | 16% | CE023-N2 (parcial) | Operación completa, con caso de éxito y caso de rollback probados y explicados. | Operación completa, con un caso probado. | Operación presente, sin evidencia clara de atomicidad. | No implementa la operación cabecera-detalle. | |
| 5. Implementa consultas, filtros, ordenamiento, agregaciones, reportes y configuración CORS | 16% | CE023-N2 (parcial) | Filtros combinados, reporte agregado y CORS configurado por propiedad, probados en vivo. | La mayoría de estos elementos funciona, con detalles menores. | Consultas o CORS incompletos. | No implementa consultas ni CORS. | |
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

Los criterios 1 a 5 son cita literal de los criterios de evaluación del producto de la Unidad I del sílabo; el criterio 6 corresponde a la sustentación exigida por el mismo sílabo (sesión 6, actividad 2). Cada criterio se sustenta con un endpoint del backend del equipo y su prueba de API.
