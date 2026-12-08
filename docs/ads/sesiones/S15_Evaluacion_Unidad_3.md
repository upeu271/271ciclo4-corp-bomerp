# S15 - Evaluación de la Unidad III

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad III de **Análisis y Diseño de Sistemas de Información**. El sílabo (sesión 15) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad III (sesiones S13-S14).
2. Presentar y sustentar el producto de la unidad: **Diseño Técnico Profesional Documentado**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad III es:

> Integras arquitectura, UML, patrones, integraciones y decisiones en un diseño técnico listo para implementarse.

El producto completo vive en [`ads-producto.md`](../../proyecto-integrador/u3/ads-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1-S5 | Ficha arquitectónica, vistas C4, principios SOLID y comparación de estilos con ADR-001 a ADR-008. | Arquitectura (Unidad I) |
| S6-S12 | Modelo del dominio, clases, mapeo objeto-relacional, diagramas dinámicos, patrones e integración con ADR-009 a ADR-012. | Catálogo UML con patrones (Unidad II) |
| S13 | Dossier técnico consolidado, vistas de contenedores y despliegue vigentes, modelo contrastado con el código y registro de inconsistencias. | Dossier técnico |
| S14 | Plantilla de ADR, ADR-007, ADR-013 y ADR-014 formales, registro con estados, escenarios de calidad y matriz de trazabilidad. | Decisiones y trazabilidad |

## 3. Evaluación teórico-práctica (S13-S14)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S13 | Integración del diseño técnico | Consolidación de vistas, contraste del modelo con el código, tipos de inconsistencia y su resolución. |
| S14 | Decisiones arquitectónicas y trazabilidad | Partes de una ADR, estados, escenarios de atributos de calidad, justificación con alternativas, matriz en dos direcciones. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S13, ¿qué contenedores agregaste a la vista de S2 y de qué sesión de LP2 salieron?
2. En S13, ¿por qué `Comprobante` quedó marcado como "diseñado, no construido" y no se borró del modelo?
3. En S13, ¿qué diferencia encontraste entre el modelo de `Venta` y el código, y cómo la resolviste?
4. En S14, ¿qué alternativas descarta ADR-013 y qué consecuencia negativa acepta?
5. En S14, ¿por qué la auditoría de ventas no se resolvió con un trigger (ADR-014)?
6. En S14, escribe el escenario de calidad de integridad con su medida y su evidencia.
7. En S14, ¿qué cadena de la matriz quedó incompleta para RN-04 y qué prueba la cerraría?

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

- El dossier integra todas las secciones del índice de S13, con versión, fecha y fuentes.
- Las vistas y el modelo coinciden con el sistema construido; las diferencias están registradas y resueltas.
- Las ADR formales tienen contexto, alternativas y consecuencias, y el registro muestra el estado real de cada decisión.
- Cada atributo de calidad tiene un escenario con medida comprobable y evidencia.
- La matriz traza al menos seis requerimientos hasta su evidencia.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`ads-producto.md`](../../proyecto-integrador/u3/ads-producto.md); no se duplica aquí.
