# Análisis y Diseño de Sistemas de Información - Producto de Unidad 2

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Catálogo UML con patrones de diseño e integración aplicados.**

Modelas la estructura y el comportamiento del sistema con UML, patrones de software y mecanismos de integración empresarial.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Modelo de dominio | Entidades, reglas y módulos. | S6 |
| Diagrama de clases | Relaciones, multiplicidades y restricciones. | S7 |
| Trazabilidad objeto-relacional | Clases, tablas y claves. | S8 |
| Diagramas de secuencia y actividad | Escenarios críticos. | S9 |
| Patrones aplicados y API conceptual | Controller, Service, Repository, DTO y contratos. | S10 |
| Diseño de integración | Servicios externos, eventos o IA. | S11 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Dominio"] --> B["Clases"] --> C["Clases a tablas"]
    B --> D["Escenarios dinámicos"] --> E["Patrones e integración"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Modela el dominio y delimita módulos funcionales | 16% | CE021-N2 (parcial) | Subdominios, entidades y reglas identificados, con lenguaje ubicuo y al menos un agregado como límite de consistencia, verificado contra el código real. | Dominio modelado con lenguaje ubicuo y agregado identificado, sin verificación completa contra el código. | Dominio modelado de forma parcial o genérica, sin lenguaje ubicuo claro ni agregado identificado. | No presenta modelo de dominio verificable. | |
| 2. Diseña clases, relaciones, multiplicidades y restricciones | 16% | CE021-N2 (parcial) | Diagrama de clases completo, con atributos, operaciones, multiplicidades, al menos una agregación, una composición y una jerarquía de herencia, coherente con el dominio de S6. | Diagrama completo con las relaciones exigidas, con alguna inconsistencia menor frente al dominio. | Diagrama incompleto o falta alguna de las relaciones exigidas (agregación, composición o herencia). | No presenta diagrama de clases verificable. | |
| 3. Relaciona diseño de clases con modelo relacional y persistencia | 16% | CE021-N2 (parcial) | Diseño de clases por capas completo (Controller, Service, Repository, Mapper, DTO), contrato REST conceptual y matriz de trazabilidad dominio-clase-tabla-DTO coherente con BD2. | Diseño por capas completo, con la matriz de trazabilidad con alguna inconsistencia frente a BD2. | Diseño por capas incompleto, o matriz de trazabilidad ausente o incoherente. | No presenta diseño de clases por capas ni transformación objeto-relacional. | |
| 4. Modela escenarios dinámicos mediante UML | 16% | CE021-N2 (parcial) | Diagramas de secuencia y actividad del escenario crítico, con interacción entre componentes, comunicación, y matriz de consistencia frente a las clases de S8, sin inconsistencias. | Diagramas de secuencia y actividad presentes, con la interacción/comunicación o la matriz de consistencia incompleta. | Solo diagrama de secuencia o solo de actividad, sin matriz de consistencia. | No presenta diagramas dinámicos verificables. | |
| 5. Aplica patrones de diseño, arquitectura empresarial e integración | 16% | CE021-N2 (parcial) | Al menos tres patrones GoF/GRASP aplicados y justificados sobre código real, más integración empresarial completa (capa anticorrupción, *Circuit Breaker*, evento con *Outbox*, Saga coreografiada con compensación). | Patrones aplicados y justificados, con la integración empresarial incompleta (falta la Saga o algún patrón de protección). | Patrones mencionados sin aplicación real sobre código propio, o integración limitada a una llamada sin ningún patrón de protección. | No presenta patrones aplicados ni diseño de integración. | |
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
