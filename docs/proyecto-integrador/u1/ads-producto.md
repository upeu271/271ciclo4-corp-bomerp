# Análisis y Diseño de Sistemas de Información - Producto de Unidad 1

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.**

Defines la arquitectura del sistema aplicando principios de diseño estructural, la modelas con C4 y justificas las decisiones técnicas.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Contexto y stakeholders | Quién usa el sistema y qué espera. | S1 |
| Atributos de calidad | Las cualidades críticas y cómo se verifican. | S1 |
| Vistas C1, C2 y C3 | Contexto, contenedores y componentes. | S2 |
| Límites y responsabilidades por módulo | Qué hace cada módulo y qué no. | S3 |
| Estilo arquitectónico y trade-offs | Elección justificada frente a alternativas. | S4 |
| ADRs iniciales | Decisiones registradas. | S1-S4 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Contexto y atributos"] --> B["Vistas C4"] --> C["Límites y SOLID"] --> D["Estilo y ADRs"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Representa vistas arquitectónicas mediante C4 o equivalente | 16% | CE021-N2 (parcial) | C1, C2 y C3 completas, coherentes entre sí y con el código real. | Las tres vistas están presentes, con alguna inconsistencia menor frente al código. | Falta una vista o hay inconsistencias relevantes. | No presenta vistas arquitectónicas verificables. | |
| 2. Define límites, responsabilidades y componentes del sistema | 16% | CE021-N2 (parcial) | Límites de módulo claros y verificados automáticamente (no solo por convención documentada); responsabilidades sin solapamiento. | Límites claros, verificación parcial. | Límites confusos o con solapamiento de responsabilidades. | No define límites ni responsabilidades. | |
| 3. Aplica principios SOLID, cohesión, acoplamiento, modularidad y abstracción | 16% | CE021-N2 (parcial) | Cada principio de la sección 6 se sustenta con un ejemplo real del código. | La mayoría de principios se sustenta con ejemplos reales. | Aplicación superficial o solo teórica. | No aplica los principios. | |
| 4. Justifica estilos arquitectónicos y trade-offs | 16% | CE021-N2 (parcial) | Justifica el estilo elegido frente a al menos una alternativa, citando trade-offs reales. | Justifica el estilo elegido con trade-offs generales. | Menciona el estilo sin justificar trade-offs. | No justifica el estilo elegido. | |
| 5. Mantiene coherencia con los requerimientos del negocio | 16% | CE021-N2 (parcial) | La arquitectura resuelve el dominio (sección 1) y la trazabilidad (sección 8) es verificable en vivo. | La arquitectura resuelve el dominio; la trazabilidad es mayormente verificable. | Coherencia parcial con el dominio o trazabilidad débil. | No hay coherencia demostrable con el dominio. | |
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

Los criterios 1 a 5 son cita literal de los criterios de evaluación del producto de la Unidad I del sílabo; el criterio 6 corresponde a la sustentación exigida por el mismo sílabo (sesión 5, actividad 2). Cada criterio de la rúbrica se sustenta con evidencia del dominio del equipo: la vista C4 correspondiente, el módulo que lo realiza y la decisión registrada.
