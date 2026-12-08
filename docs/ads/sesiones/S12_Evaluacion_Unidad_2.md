# S12 - Evaluación de la Unidad II

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad II de **Análisis y Diseño de Sistemas de Información**. El sílabo (sesión 12) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad II (sesiones S6-S11).
2. Presentar y sustentar el producto de la unidad: **Catálogo UML con patrones de diseño e integración aplicados**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad II es:

> Modelas la estructura y el comportamiento del sistema con UML, patrones de software y mecanismos de integración empresarial.

El producto completo vive en [`ads-producto.md`](../../proyecto-integrador/u2/ads-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S6 | Glosario, reglas de negocio RN-01..RN-07, eventos, objetos de valor, agregados, módulos y casos de uso. | Modelo del dominio |
| S7 | Diagrama de clases del dominio con relaciones, multiplicidades, herencia de comprobantes y modelo anémico frente a rico. | Diagrama de clases |
| S8 | Transformación objeto-relacional: herencia JOINED, relación N:M y matriz de trazabilidad clase-tabla-API. | Mapeo objeto-relacional |
| S9 | Diagramas de secuencia (registrar y anular), actividades, estados e interacción del login. | Diagramas dinámicos |
| S10 | Catálogo de patrones con evidencia, contrato request-response, madurez REST y agregado `Venta` (ADR-009). | Patrones de diseño |
| S11 | Mapa de integraciones, catálogo de eventos, *Outbox*, capa anticorrupción, diseño de IA y ADR-010 a ADR-012. | Patrones de integración |

## 3. Evaluación teórico-práctica (S6-S11)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S6 | Descubrimiento y modelado del dominio | Lenguaje ubicuo, reglas de negocio, eventos en pasado, entidad frente a objeto de valor, agregado e invariante. |
| S7 | Diseño de clases del dominio | Asociación, agregación y composición, multiplicidades, herencia frente a atributo, modelo anémico. |
| S8 | Diseño de clases avanzado y transformación objeto-relacional | Estrategias de herencia, tabla intermedia N:M, trazabilidad clase-tabla-endpoint. |
| S9 | Diagramas dinámicos UML | Mensajes síncronos, fragmentos `alt` y `loop`, estados con guardas, transiciones prohibidas. |
| S10 | Patrones de diseño y arquitectura empresarial | Controller, Service Layer, Repository por agregado, DTO y Mapper, madurez REST, agregado rico. |
| S11 | Integración y sistemas empresariales | Síncrono frente a asíncrono, publicación/suscripción, *Outbox*, idempotencia, ACL, IA con decisión humana. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S6, ¿por qué `Dinero` es un objeto de valor y `Producto` es una entidad?
2. En S6, ¿qué invariante protege el agregado `Venta` y por qué `DetalleVenta` no se guarda por separado?
3. En S7, ¿por qué los comprobantes se modelaron con herencia y no con un atributo `tipo`?
4. En S8, ¿qué tablas genera la estrategia JOINED para `Comprobante` y qué cuesta consultarlas?
5. En S9, en la secuencia de registrar venta, ¿qué muestra el fragmento `alt` cuando no hay stock?
6. En S9, ¿cómo se expresa en el diagrama de estados que una venta anulada no puede anularse otra vez?
7. En S10, ¿por qué no existe `DetalleVentaRepository` y qué regla pasó a la entidad en el rediseño de `Venta`?
8. En S11, ¿por qué el comprobante se envía de forma asíncrona y qué evita el *Outbox*?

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

- El documento integra los artefactos de S6 a S11 en `ads-producto.md`, con numeración continua de figuras y tablas.
- Cada diagrama UML corresponde al dominio del equipo y es coherente con el código y la base de datos.
- Las reglas de negocio están trazadas a clases, tablas y endpoints.
- El catálogo de patrones cita clases reales y las integraciones tienen su modo y sus garantías justificados.
- Las decisiones de la unidad están registradas como ADR numeradas.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`ads-producto.md`](../../proyecto-integrador/u2/ads-producto.md); no se duplica aquí.
