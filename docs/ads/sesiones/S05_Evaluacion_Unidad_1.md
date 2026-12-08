# S5 - Evaluación de la Unidad I

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad I de **Análisis y Diseño de Sistemas de Información**. El sílabo (sesión 5) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad I (sesiones S1-S4).
2. Presentar y sustentar el producto de la unidad: **Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad I es:

> Defines la arquitectura del sistema aplicando principios de diseño estructural, la modelas con C4 y justificas las decisiones técnicas.

El producto completo vive en [`ads-producto.md`](../../proyecto-integrador/u1/ads-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1 | Dominio, stakeholders, atributos de calidad priorizados, restricciones, estilo inicial y ADR-001 a ADR-003. | Visión arquitectónica |
| S2 | Vistas C1, C2, C3 y C4, vista de despliegue y su relación con UML, BD2 y LP2. | Vistas arquitectónicas |
| S3 | Evaluación SOLID con clases reales, matriz de dependencias, interfaz pública de un módulo y ADR-004 a ADR-006. | Principios de diseño |
| S4 | Matriz ponderada de estilos, diseño hexagonal alternativo, evidencia stateless y ADR-007 y ADR-008. | Decisiones técnicas |

## 3. Evaluación teórico-práctica (S1-S4)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S1 | Fundamentos de arquitectura de software | Stakeholders, atributos de calidad con evidencia, restricciones y decisiones. |
| S2 | Modelo C4 y vistas arquitectónicas | Un nivel de detalle por vista, contenedor C4 frente a contenedor Docker, vista de despliegue. |
| S3 | Diseño estructural y principios SOLID | Los cinco principios sobre clases reales, cohesión, acoplamiento sin ciclos y abstracción. |
| S4 | Arquitecturas modernas | Trade-offs, matriz ponderada, hexagonal frente a capas, stateless y cuándo DDD orienta la elección. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S1 priorizaste la integridad como atributo 1. ¿Qué evidencia en BD2 y en LP2 demuestra que se cumple?
2. En S2, ¿por qué la vista de contexto no muestra Oracle y la de contenedores sí?
3. En S2, ¿qué dirección tiene la dependencia entre `ventas` y `catalogo` en la vista C3, y qué la verifica?
4. En S3, ¿por cuántas razones cambiaba el `VentaService` del caso 1.6 y cómo lo repartiste?
5. En S3, ¿por qué `ventas` usa `ProductoService` y no `ProductoRepository`?
6. En S4, ¿qué criterio hizo que los microservicios obtuvieran el puntaje más bajo en integridad?
7. En S4, ¿qué condición observable te haría separar `catalogo` como servicio?

## 4. Sustentación

**Tabla 3. Distribución de tiempo por integrante**

| Momento | Tiempo | Propósito |
|---|---:|---|
| Presentación técnica | 8 min | Explicar el producto, las decisiones y su evolución. |
| Demo técnica | 5 min | Ejecutar en vivo, con un caso de éxito y uno de error. |
| Preguntas individuales | 5 min | Verificar dominio y aporte propio (Tabla 2). |

**Tabla 4. Entregables obligatorios**

| Entregable | Evidencia mínima | Criterio de aceptación |
|---|---|---|
| Producto de unidad | `ads-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Repositorio y documentación | Topics académicos y documentación publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Criterios mínimos de aceptación:

- Las vistas C1 a C4 y la de despliegue corresponden al proyecto del equipo y tienen un solo nivel de detalle cada una.
- Cada principio SOLID evaluado cita una clase real del código del equipo.
- La matriz de dependencias no tiene ciclos y coincide con lo que verifica `ModularityTests`.
- El estilo elegido tiene una matriz ponderada y condiciones de reconsideración.
- Las ADR siguen una numeración continua y cada una tiene justificación y consecuencia.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`ads-producto.md`](../../proyecto-integrador/u1/ads-producto.md); no se duplica aquí.
