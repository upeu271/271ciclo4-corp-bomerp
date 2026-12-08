# S6 - Evaluación de la Unidad I

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad I de **Base de Datos II**. El sílabo (sesión 6) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad I (sesiones S1-S5).
2. Presentar y sustentar el producto de la unidad: **Motor transaccional Oracle optimizado**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad I es:

> Implementas lógica transaccional en el servidor y optimizas consultas con PL/SQL, triggers, excepciones, estadísticas e índices.

El producto completo vive en [`bd2-producto.md`](../../proyecto-integrador/u1/bd2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1 | Esquema `BOM_CATALOGO`, usuario `BOMERP_APP`, tablas con restricciones, función y procedimientos con `IN`, `OUT` e `IN OUT`. | Programación PL/SQL |
| S2 | Trigger de regla con `:OLD` y `:NEW`, trigger de auditoría y cambio del usuario técnico registrado. | Reglas y auditoría |
| S3 | `LOG_ERRORES` con transacción autónoma, excepciones predefinidas y personalizadas, lote tolerante a fallos. | Robustez |
| S4 | Esquema `BOM_VENTAS` con volumen de prueba, estadísticas, planes estimados y reales, consulta reescrita. | Optimización de consultas |
| S5 | Índices B-Tree, compuesto, basado en función y Bitmap justificados, con índices descartados. | Índices |

## 3. Evaluación teórico-práctica (S1-S5)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S1 | PL/SQL aplicado al negocio | Esquema y dueño, mínimo privilegio, funciones, procedimientos y parámetros. |
| S2 | Triggers DML y auditoría | `BEFORE` frente a `AFTER`, `:OLD` y `:NEW`, `RAISE_APPLICATION_ERROR` y auditoría sin clave foránea. |
| S3 | Excepciones y robustez | Predefinidas, `PRAGMA EXCEPTION_INIT`, transacción autónoma y `WHEN OTHERS`. |
| S4 | Optimización de consultas SQL | CBO, `EXPLAIN PLAN`, `E-Rows` frente a `A-Rows`, `DBMS_STATS` y buenas prácticas. |
| S5 | Índices | B-Tree, compuesto, Bitmap, basado en función, selectividad y estrategia. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S1, ¿por qué `BOMERP_APP` no es dueño de ninguna tabla?
2. En S2, ¿por qué el ajuste de precio rechazado no aparece en `PRODUCTO_AUDITORIA`?
3. En S3, ¿qué pasaría con `LOG_ERRORES` si `SP_REGISTRAR_ERROR` no tuviera `PRAGMA AUTONOMOUS_TRANSACTION`?
4. En S3, ¿por qué el lote `SP_AJUSTAR_PRECIOS_CATEGORIA` usa `WHEN OTHERS` sin `RAISE` y aun así no oculta errores?
5. En S4, ¿por qué la consulta con `TO_CHAR(FECHA, 'YYYY-MM')` tuvo una estimación de filas tan lejana a la real?
6. En S5, ¿por qué `ESTADO` va primero en `IX_VENTAS_ESTADO_FECHA`?
7. En S5, ¿por qué no se creó un índice Bitmap sobre `VENTAS`?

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
| Producto de unidad | `bd2-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Repositorio y documentación | Topics académicos y documentación publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Criterios mínimos de aceptación:

- Los scripts se ejecutan en orden sobre una base limpia, siguiendo el `README.md`.
- La regla del trigger y una excepción personalizada se demuestran en vivo con un caso rechazado.
- `LOG_ERRORES` muestra registros que sobrevivieron a una reversión.
- Al menos una consulta se muestra con su plan antes y después de un índice.
- Hay evidencia de un cambio hecho por el usuario técnico de la aplicación registrado en la auditoría.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`bd2-producto.md`](../../proyecto-integrador/u1/bd2-producto.md); no se duplica aquí.
