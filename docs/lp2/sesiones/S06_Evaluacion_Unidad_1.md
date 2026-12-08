# S6 - Evaluación de la Unidad I

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad I de **Lenguaje de Programación II**. El sílabo (sesión 6) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad I (sesiones S1-S5).
2. Presentar y sustentar el producto de la unidad: **Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad I es:

> Desarrollas un backend REST ejecutable, conectado a la base de datos y organizado por capas, con CRUD, objetos relacionados y una operación cabecera–detalle.

El producto completo vive en [`lp2-producto.md`](../../proyecto-integrador/u1/lp2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1 | Backend modular conectado a Oracle con `BOMERP_APP`, recurso de solo lectura, `404` uniforme, Swagger y `ModularityTests`. | Arquitectura y contrato |
| S2 | CRUD completo de la entidad principal con DTO validado, mapper, `400` y `404`, `X-Trace-ID` y pruebas del controlador. | Contrato REST y pruebas |
| S3 | Entidad de clasificación con CRUD, asociación `@ManyToOne`, resumen sin ciclos, referencias validadas y `409`. | Contrato REST y modelo |
| S4 | Operación cabecera–detalle en un módulo propio, con cálculos, estados, stock y rollback demostrado. | Operación del dominio |
| S5 | Búsqueda con filtros y orden, reportes agregados, errores de parámetros y CORS. | Consultas, reportes y CORS |

## 3. Evaluación teórico-práctica (S1-S5)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S1 | Arquitectura backend REST profesional | Módulos y capas, configuración por ambiente, `ddl-auto: validate`, usuario de mínimo privilegio, DTO y OpenAPI. |
| S2 | CRUD REST completo de una entidad principal | DTO de entrada y salida, MapStruct, Bean Validation, manejador global, `X-Trace-ID` y `@WebMvcTest`. |
| S3 | Objetos relacionados mediante REST y ORM | `@ManyToOne` y `LAZY`, problema N+1 y `@EntityGraph`, `400` frente a `404` frente a `409`. |
| S4 | Operación cabecera–detalle | DTO compuesto, cálculos en el servidor, estados, `@Transactional`, rollback e interfaz nombrada. |
| S5 | Consultas, reportes y CORS | Filtros opcionales, rango semiabierto, lista blanca de orden, proyecciones, agregaciones y CORS. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S1 el backend se conecta con `BOMERP_APP` y no con `SYSTEM`. ¿Qué podría hacer el backend si se conectara como dueño de las tablas?
2. En S2, `crearConNombreVacioResponde400SinLlegarAlServicio` verifica que el servicio nunca se llamó. ¿Qué anotación del controlador hace que eso se cumpla?
3. En S3, ¿por qué `categoriaId` inexistente responde `400` y `/categorias/99/productos` responde `404`?
4. En S3, ¿qué pasaba al listar productos antes de `@EntityGraph` y cómo lo comprobaste?
5. En S4, una venta con una línea sin stock dejó el stock del producto 1 en 23. ¿Qué anotación lo garantiza y qué pasaría sin ella?
6. En S4, ¿por qué `toDetalle` declara `@Mapping(target = "id", ignore = true)`?
7. En S5, ¿por qué el filtro de fechas usa `fecha < hasta + 1 día` y no `fecha <= hasta`?
8. En S5, ¿por qué `curl` no se ve afectado por CORS y el navegador sí?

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
| Producto de unidad | `lp2-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Repositorio y documentación | Topics académicos y documentación publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Criterios mínimos de aceptación:

- El backend arranca desde cero siguiendo su `README.md` y se conecta con un usuario de mínimo privilegio.
- El CRUD, la relación y la operación cabecera–detalle muestran en vivo un caso de éxito y uno de error cada uno.
- Se demuestra en vivo un rollback de la operación cabecera–detalle.
- Una búsqueda con filtros combinados y un reporte agregado responden con datos reales.
- `ModularityTests` y las pruebas del controlador se ejecutan en vivo y terminan en verde.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`lp2-producto.md`](../../proyecto-integrador/u1/lp2-producto.md); no se duplica aquí.
