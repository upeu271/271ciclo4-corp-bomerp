# S12 - Evaluación de la Unidad II

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad II de **Lenguaje de Programación II**. El sílabo (sesión 12) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad II (sesiones S7-S11).
2. Presentar y sustentar el producto de la unidad: **Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad II es:

> Construyes una SPA conectada al backend, con navegación, CRUD, formularios transaccionales y seguridad con JWT, guards e interceptores.

El producto completo vive en [`lp2-producto.md`](../../proyecto-integrador/u2/lp2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S7 | SPA con layout, rutas con carga diferida, interceptor de traza y CRUD de la tabla independiente. | Estructura y CRUD independiente |
| S8 | CRUD dependiente con lista desplegable, filtro resuelto por el backend y validación de la dependencia. | CRUD dependiente |
| S9 | Formulario cabecera–detalle con líneas dinámicas, total en vivo, confirmación, consulta y reporte. | Operación transaccional y reportes |
| S10 | Backend como servidor de recursos con Keycloak, permisos por rol y pruebas de seguridad. | Seguridad del backend |
| S11 | Login con Authorization Code y PKCE, guards, interceptor con renovación y menú por permisos. | Control de acceso en la SPA |

## 3. Evaluación teórico-práctica (S7-S11)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S7 | Creación y arquitectura de la SPA | Componentes independientes, rutas y carga diferida, servicios HTTP, interceptor y errores del backend. |
| S8 | CRUD de tablas dependientes | `[ngValue]` frente a `[value]`, validación de dependencias en tres lugares, filtro en el backend. |
| S9 | Formularios cabecera–detalle | `FormArray`, `toSignal` y `computed`, confirmación, `HttpParams` y fecha local. |
| S10 | Seguridad backend | Hash de contraseñas, JWT, emisor y firma, orden de reglas, `401` frente a `403`, CSRF. |
| S11 | Seguridad frontend | PKCE y `state`, almacenamiento del token, guards, interceptor y menú por permisos. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S7, ¿por qué la pantalla de categorías nunca llama a `HttpClient` directamente y qué hace `mensajeDeError` con un `409`?
2. En S8, al editar un producto la lista desplegable mostraba la categoría correcta solo con `[ngValue]`. ¿Por qué?
3. En S8, ¿qué pasó en la prueba de las dos pestañas y qué capa lo detectó?
4. En S9, ¿por qué el total es un `computed` y qué envía el formulario al backend?
5. En S10, un supervisor recibía `403` al anular. ¿Qué regla estaba mal ubicada?
6. En S10, ¿cómo sabe el backend que un token lo emitió el realm `bomerp`?
7. En S11, ¿qué es el `code_verifier` y por qué no viaja al iniciar el login?
8. En S11, ¿qué hace el interceptor ante un `401` y qué hace la pantalla ante un `403`?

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

- La SPA arranca desde cero siguiendo su `README.md` y consume el backend real, no datos simulados.
- El CRUD independiente, el dependiente y la operación cabecera–detalle funcionan en vivo, cada uno con un caso de error mostrado en pantalla.
- El inicio de sesión usa Authorization Code con PKCE y se demuestra la matriz de accesos de al menos dos roles.
- Un `401` se renueva sin intervención y un `403` se muestra con un mensaje claro.
- `ng build` y las pruebas del backend terminan en verde.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`lp2-producto.md`](../../proyecto-integrador/u2/lp2-producto.md); no se duplica aquí.
