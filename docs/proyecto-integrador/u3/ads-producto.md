# Análisis y Diseño de Sistemas de Información - Producto de Unidad 3

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Diseño Técnico Profesional Documentado.**

Integras arquitectura, UML, patrones, integraciones y decisiones en un diseño técnico listo para implementarse.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Dossier técnico consolidado | Arquitectura, dominio, UML, patrones e integraciones en un solo documento. | S13 |
| ADRs formales | Decisiones con contexto, alternativas y consecuencias. | S14 |
| Atributos de calidad justificados | Cada decisión conectada a un atributo. | S14 |
| Matriz de trazabilidad | Requerimiento, arquitectura, base de datos y diseño. | S14 |
| Demostración y sustentación | Explicación del diseño y aporte individual. | S15-S16 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["Catálogo U1 y U2"] --> B["Dossier"] --> C["ADRs y trazabilidad"] --> D["Sustentación"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Consolida arquitectura, dominio, UML, patrones e integraciones | 16% | CE021-N2 (cierre) | Auditoría de consistencia real entre U1 y U2 (S13), con hallazgos registrados y resueltos o diferidos explícitamente. | Consolidación presente, con algún hallazgo real sin resolución explícita. | Consolidación superficial, sin auditoría real entre unidades. | No presenta consolidación verificable. | |
| 2. Registra decisiones arquitectónicas mediante ADRs | 16% | CE021-N2 (cierre) | Al menos un ADR nuevo (4 partes completas) a partir de un hallazgo real, verificable contra el código. | ADR completo, con la decisión poco verificable. | ADR incompleto o sin hallazgo real que lo motive. | No presenta ADR nuevo en esta unidad. | |
| 3. Justifica atributos de calidad y decisiones técnicas | 16% | CE024-N1 (cierre) | Al menos 4 atributos de la Tabla de S1 justificados con evidencia real, correctamente asignada. | Al menos 4 atributos, con alguna evidencia mal asignada. | Menos de 4 atributos, o evidencia genérica. | No presenta justificación de atributos de calidad. | |
| 4. Mantiene trazabilidad entre requerimientos, arquitectura, base de datos y diseño | 16% | CE021-N2 (cierre) | Al menos 2 requerimientos reales trazados de punta a punta, con los 5 eslabones completos o pendientes registrados. | Al menos 2 requerimientos, con algún eslabón faltante sin registrar. | Solo 1 requerimiento trazado completo. | No presenta trazabilidad de ningún requerimiento. | |
| 5. Presenta un dossier técnico profesional listo para BD2 y LP2 | 16% | CE021-N2 (cierre) | Dossier completo y coherente (arquitectura, dominio, UML, patrones, ADR, trazabilidad), verificable en vivo. | Dossier completo, con alguna sección incompleta. | Dossier incompleto o con secciones no verificables. | No presenta dossier técnico. | |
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
