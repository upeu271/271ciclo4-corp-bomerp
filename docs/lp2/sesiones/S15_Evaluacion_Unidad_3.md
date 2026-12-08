# S15 - Evaluación de la Unidad III

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad III de **Lenguaje de Programación II**. El sílabo (sesión 15) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad III (sesiones S13-S14).
2. Presentar y sustentar el producto de la unidad: **Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad III es:

> Optimizas, integras y estabilizas la aplicación full-stack y sustentas el Proyecto Integrador.

El producto completo vive en [`lp2-producto.md`](../../proyecto-integrador/u3/lp2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1-S6 | Backend REST con ORM, CRUD, objetos relacionados, cabecera–detalle, consultas, reportes, CORS, logs y pruebas. | Backend REST (Unidad I) |
| S7-S12 | SPA con CRUD independiente y dependiente, formulario cabecera–detalle, reportes y seguridad con Keycloak. | Frontend SPA seguro (Unidad II) |
| S13 | Chunks medidos y presupuestos, `ETag`, Redis con invalidación, perfil `prod` sin secretos y stack de producción con contenedores `-prod`. | Optimización y preparación para producción |
| S14 | Búsqueda paginada, auditoría con el usuario del token, `FlujoVentaE2ETest` y bitácora de estabilización. | Integración y estabilización |

## 3. Evaluación teórico-práctica (S13-S14)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S13 | Optimización y preparación para producción | Lazy Loading y presupuestos, `Cache-Control` y `ETag`, `@Cacheable` y `@CacheEvict`, perfil `prod`, Actuator mínimo, imagen Docker y `compose.yml`. |
| S14 | Integración y estabilización | Paginación con `countQuery` y tamaño máximo, auditoría JPA, `saveAndFlush`, prueba end-to-end con `jwt()`, bitácora. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S13, ¿cómo demostraste que el chunk de `venta-form` no se descarga al abrir la aplicación y qué pasó al bajar su presupuesto a `4kB`?
2. En S13, ¿por qué la lista de categorías responde `304` y por qué no se usó `max-age`?
3. En S13, ¿qué hace `@CacheEvict` en `crear` y qué verías en `redis-cli` si faltara?
4. En S13, ¿por qué el backend en Docker usa `jwk-set-uri` con `keycloak:8080` y `issuer-uri` con `localhost:48080`?
5. En S13, ¿cuándo se ejecuta `01_esquema.sql` y qué haces si la base de producción ya existía?
6. En S14, ¿qué mediste en `GET /api/v1/ventas` antes de retirarlo y qué devuelve ahora `buscar` con `tamanio=500`?
7. En S14, ¿de dónde sale `creadoPor` y por qué `anular` necesitó `saveAndFlush`?
8. En S14, ¿qué recorre `FlujoVentaE2ETest` y qué parte se simula?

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

- El stack de producción se levanta desde cero con `docker compose up -d --build` a partir de `.env.example`, sin ningún secreto en el repositorio.
- La demo recorre el flujo principal en la SPA de producción con al menos dos roles, un caso de error y la consulta paginada.
- Se muestran las mediciones antes y después de S13 y S14 y la decisión sobre Redis.
- `.\mvnw.cmd test` (incluida la prueba end-to-end) y `ng build` terminan en verde.
- La bitácora de estabilización tiene sus hallazgos con prueba de no regresión.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`lp2-producto.md`](../../proyecto-integrador/u3/lp2-producto.md); no se duplica aquí.
