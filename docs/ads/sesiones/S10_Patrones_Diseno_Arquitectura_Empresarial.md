# S10 - Patrones de diseño y arquitectura empresarial

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Muchos problemas de diseño ya fueron resueltos antes, y sus soluciones tienen nombre. Conocerlas permite reconocerlas en un código ajeno, discutirlas con una palabra en lugar de un párrafo y, sobre todo, aplicarlas a propósito y no por accidente. En esta sesión identificas en el sistema los patrones de la arquitectura empresarial, evalúas si están bien aplicados y decides cuándo un patrón táctico de DDD conviene más que el enfoque clásico.

### 1.2 Índice

1. Controller, Service Layer y Repository.
2. DTO, contratos request-response y Mapper.
3. APIs REST.
4. Dependency Injection.
5. Repository y agregado como patrones tácticos de DDD frente al Service Layer clásico.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Aplicar y evaluar** patrones empresariales en el diseño del sistema, con evidencia del código, y **decidir** entre un modelo de servicios clásico y uno con agregados que encapsulan sus reglas.

### 1.4 Producto de sesión

Documento `patrones.md` con el catálogo de patrones presentes en BomERP y su evidencia en el código, el contrato request-response de la API con su nivel de madurez REST, la revisión de los repositorios por agregado, el rediseño de `Venta` como agregado con comportamiento y la ADR que decide entre ambos enfoques.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el diagrama de clases de S7 y acceso al código de LP2. Leer el caso de 1.6. | Guías de S3 y S7, y esta guía. |
| Clase presencial | El catálogo se arma por incrementos: el docente identifica en vivo un patrón en el código y cada estudiante identifica los demás. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del catálogo de patrones con evidencia y de la decisión sobre el agregado. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: las reglas de la venta repartidas en todas partes

En un sistema, la regla "una venta anulada no se puede volver a anular" estaba en el servicio de ventas. Un desarrollador nuevo agregó un proceso de devoluciones que cambiaba el estado de la venta directamente desde otro servicio, sin pasar por esa regla. Las ventas empezaron a anularse dos veces y el stock se repuso doble. La entidad `Venta` tenía todos los datos, pero no protegía ninguna de sus reglas.

**Activación de conocimientos previos**

En S7 observaste que en LP2 las reglas de `Venta` viven en `VentaServiceImpl` y no en la entidad: ¿qué nombre recibe ese tipo de modelo?

**Comprensión**

¿Dónde debió vivir la regla de anulación para que ningún proceso nuevo pudiera saltársela?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: catálogo de patrones empresariales con evidencia y decisión sobre el agregado.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Patrones empresariales en una petición**

```mermaid
flowchart TB
    CLI["Cliente"] -->|"Request DTO"| CTRL["Controller: traduce HTTP"]
    CTRL --> SVC["Service Layer: caso de uso y transacción"]
    SVC --> MAP["Mapper: DTO y entidad"]
    SVC --> AGG["Agregado: reglas del dominio"]
    SVC --> REPO["Repository: colección de agregados"]
    REPO --> DB[("Base de datos")]
    CTRL -->|"Response DTO"| CLI
    DI["Dependency Injection: conecta todas las piezas"] -.-> CTRL
    DI -.-> SVC
```

Lectura del diagrama: cada patrón tiene un trabajo. El controlador traduce HTTP; el servicio coordina el caso de uso y la transacción; el agregado protege las reglas; el repositorio guarda y recupera agregados; el mapper traduce entre contratos y entidades. La inyección de dependencias conecta todo sin que ninguna pieza cree a las otras.

### 2.2 Controller, Service Layer y Repository

**Tabla 2. Patrones de la arquitectura empresarial**

| Patrón | Problema que resuelve | Responsabilidad |
|---|---|---|
| **Controller** | Mezclar HTTP con reglas del negocio | Recibir la petición, validar la forma, delegar y responder |
| **Service Layer** | Repetir la coordinación de un caso de uso en cada cliente | Exponer los casos de uso y delimitar la transacción |
| **Repository** | Mezclar consultas SQL con la lógica | Ofrecer una colección de objetos del dominio, ocultando la persistencia |

*Nota.* Adaptado de *Patterns of enterprise application architecture*, por M. Fowler, 2002, Addison-Wesley.

### 2.3 DTO, contratos request-response y Mapper

Un **DTO** (Data Transfer Object) transporta datos entre procesos sin comportamiento. Un **contrato request-response** separa lo que el cliente envía de lo que recibe. Un **Mapper** traduce entre el DTO y la entidad, para que ninguno de los dos conozca al otro.

### 2.4 APIs REST

Una **API REST** expone **recursos** identificados por URL y los manipula con los métodos de HTTP. El modelo de madurez de Richardson la clasifica en niveles: 0 (todo por un único endpoint), 1 (recursos), 2 (recursos y métodos HTTP con sus códigos de estado) y 3 (respuestas con enlaces a las acciones posibles). La mayoría de las APIs empresariales están en el nivel 2.

### 2.5 Dependency Injection

La **inyección de dependencias** hace que un objeto reciba sus colaboradores en lugar de crearlos. Con inyección **por constructor**, las dependencias son obligatorias y visibles, y en las pruebas se reemplazan por simulados. Es la aplicación práctica de la inversión de dependencias (D de SOLID, S3).

### 2.6 Repository y agregado como patrones tácticos de DDD frente al Service Layer clásico

En DDD, el **repositorio** existe **solo para la raíz de cada agregado**: no hay repositorio de `DetalleVenta`, porque las líneas se guardan con su venta. El **agregado** encapsula sus invariantes en sus propios métodos (modelo **rico**). En el enfoque **clásico**, el Service Layer contiene las reglas y las entidades solo guardan datos (modelo **anémico**).

**Tabla 3. Service Layer clásico frente a agregado con comportamiento**

| | Service Layer clásico | Agregado con comportamiento |
|---|---|---|
| Dónde viven las reglas | En los servicios | En la raíz del agregado |
| Quién puede saltarse una regla | Cualquier código que modifique la entidad | Nadie: el estado solo cambia por métodos que validan |
| Pruebas de las reglas | Con el servicio y sus simulados | Directas sobre la entidad, sin Spring |
| Conviene cuando | Las reglas son pocas y simples | Las reglas crecen y las usan varios casos de uso |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** catalogación guiada de los patrones de BomERP y rediseño de `Venta` como agregado (Producto de la sesión en 1.4).

**Propósito de la actividad:** reconocer los patrones en el código real y decidir con evidencia dónde deben vivir las reglas del dominio.

**Orientaciones metodológicas:** el catálogo se arma por incrementos: cada paso toma un patrón, lo busca en el código y registra la evidencia. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Inventariar los patrones presentes.
- **3.3** Revisar los controladores y el contrato request-response.
- **3.4** Medir la madurez REST de la API.
- **3.5** Revisar el Service Layer y sus transacciones.
- **3.6** Revisar los repositorios por agregado.
- **3.7** Revisar los DTO, los mappers y la inyección de dependencias.
- **3.8** Rediseñar `Venta` como agregado con comportamiento.
- **3.9** Decidir entre ambos enfoques.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano el diagrama de clases de S7 (Figura 5 y Tabla 8) y el código de LP2.

**Producto del paso:** un archivo nuevo `docs/patrones.md`.

### 3.2 Inventariar los patrones presentes

**Pregunta:** ¿qué patrones ya están en el código y qué problema resuelve cada uno?

**Tabla 4. Catálogo de patrones de BomERP**

| Patrón | Evidencia en LP2 | Problema que resuelve |
|---|---|---|
| Controller | `ProductoController`, `VentaController` | Separa HTTP de la lógica |
| Service Layer | `VentaServiceImpl.registrar` con `@Transactional` | Un caso de uso, una transacción |
| Repository | `VentaRepository extends JpaRepository` | Oculta SQL y JPA |
| DTO | `VentaRequest`, `VentaResponse`, `VentaResumen` | Contratos estables, sin exponer entidades |
| Mapper | `VentaMapper` (MapStruct) | Traduce sin código repetido |
| Dependency Injection | `@RequiredArgsConstructor` con campos `final` | Piezas intercambiables y probables |
| Front Controller | `DispatcherServlet` de Spring | Un punto de entrada para todas las peticiones |
| Intercepting Filter | `CorrelationIdFilter`, la cadena de Spring Security | Comportamiento común antes de cada petición |
| Adapter | `JwtAuthenticationConverter` en `SecurityConfig` | Adapta los roles de Keycloak al formato de Spring |
| Facade | `ProductoService` como interfaz nombrada para `ventas` | Un punto de acceso simple a otro módulo |

**Producto del paso:** el catálogo con al menos ocho patrones y su evidencia.

### 3.3 Revisar los controladores y el contrato request-response

**Pregunta:** ¿cada controlador solo traduce y delega?

**Tabla 5. Contrato request-response del módulo `ventas`**

| Endpoint | Request | Response | Errores |
|---|---|---|---|
| `POST /api/v1/ventas` | `VentaRequest` (producto y cantidad por línea) | `VentaResponse` con detalles y total | `400`, `409` |
| `PATCH /api/v1/ventas/{id}/anular` | — | `VentaResponse` | `404`, `409` |
| `GET /api/v1/ventas/buscar` | Parámetros opcionales | Lista de `VentaResumen` | `400` |

`VentaRequest` no tiene precios ni total, y `VentaResponse` no expone la entidad: el contrato protege al sistema de clientes que envíen precios falsos y de cambios internos.

**Producto del paso:** la tabla del contrato y una frase por controlador que confirme que no tiene reglas del negocio.

### 3.4 Medir la madurez REST de la API

**Tabla 6. Madurez REST de BomERP**

| Nivel | Exige | ¿BomERP lo cumple? | Evidencia |
|---|---|---|---|
| 1 | Recursos con URL propia | Sí | `/categorias`, `/productos`, `/ventas` |
| 2 | Métodos HTTP y códigos de estado | Sí | `POST` con `201`, `DELETE` con `204`, `409` por conflicto |
| 3 | Enlaces a las acciones posibles | No | Las respuestas no incluyen enlaces |

**Producto del paso:** el nivel de madurez con su evidencia, y una frase sobre si el nivel 3 aportaría valor a la SPA.

### 3.5 Revisar el Service Layer y sus transacciones

**Pregunta:** ¿cada caso de uso es un método del servicio con una transacción?

| Caso de uso (S6) | Método | Transacción |
|---|---|---|
| CU-01 Registrar venta | `VentaServiceImpl.registrar` | `@Transactional`: venta, detalles y stock juntos |
| CU-02 Anular venta | `VentaServiceImpl.anular` | `@Transactional`: estado y reposición juntos |
| CU-04 Reporte de ventas | `ReporteVentaServiceImpl.resumirPorEstado` | `@Transactional(readOnly = true)` |

**Producto del paso:** cada caso de uso crítico con su método y el alcance de su transacción.

### 3.6 Revisar los repositorios por agregado

**Pregunta:** ¿existe un repositorio por cada raíz de agregado, y solo para ellas?

**Tabla 7. Repositorios y agregados**

| Agregado (S6) | Raíz | Repositorio | ¿Cumple DDD? |
|---|---|---|---|
| Venta | `Venta` | `VentaRepository` | Sí: no existe `DetalleVentaRepository` |
| Producto | `Producto` | `ProductoRepository` | Sí |
| Categoria | `Categoria` | `CategoriaRepository` | Sí |

Un hallazgo: `CategoriaServiceImpl` usa `ProductoRepository` para saber si una categoría tiene productos (LP2 S3). Es aceptable porque ambos agregados están en el mismo módulo `catalogo`; entre módulos distintos, se haría a través del servicio, como hace `ventas` (S3).

**Producto del paso:** la tabla con un hallazgo y su evaluación.

### 3.7 Revisar los DTO, los mappers y la inyección de dependencias

**Pregunta:** ¿el mapeo y la inyección están bien aplicados?

**Tabla 8. Revisión de DTO, Mapper e inyección**

| Aspecto | Evidencia | Evaluación |
|---|---|---|
| Ninguna entidad sale por la API | Los controladores devuelven DTO | Correcto |
| Mapeo con dos fuentes | `VentaMapper.toDetalle(request, producto)` ignora `id` explícitamente | Correcto; sin el `ignore`, MapStruct habría copiado el `id` del producto al detalle sin avisar |
| Inyección por constructor | Campos `final` y `@RequiredArgsConstructor` | Correcto: dependencias obligatorias y visibles |
| Dependencias de interfaces | Controladores dependen de `VentaService`, no de `VentaServiceImpl` | Correcto: las pruebas usan `@MockitoBean` |

El caso del mapeo con dos fuentes muestra que un patrón aplicado sin entender su mecánica puede introducir errores silenciosos.

**Producto del paso:** la tabla con la evaluación de cada aspecto.

### 3.8 Rediseñar `Venta` como agregado con comportamiento

**Pregunta:** ¿cómo quedaría `Venta` si protegiera sus propias reglas, como pide el caso de 1.6?

**Figura 3. `Venta` antes y después**

```mermaid
classDiagram
    direction TB
    class VentaAnemica {
        +getEstado()
        +setEstado(EstadoVenta)
        +setTotal(BigDecimal)
        +getDetalles()
    }
    class VentaRica {
        -EstadoVenta estado
        -BigDecimal total
        +registrarLinea(Long productoId, String nombre, BigDecimal precio, int cantidad)
        +anular()
        +total() BigDecimal
    }
    note for VentaAnemica "Cualquiera puede cambiar el estado o el total"
    note for VentaRica "El estado solo cambia con anular(); el total se recalcula al agregar líneas"
```

**Tabla 9. Reglas que pasarían a la entidad**

| Regla (S6) | Hoy (servicio) | Rediseño (entidad) |
|---|---|---|
| RN-04 Total = suma de subtotales | `VentaServiceImpl.registrar` calcula y asigna | `registrarLinea` recalcula el total; no hay `setTotal` público |
| RN-05 No anular dos veces | `if` en `VentaServiceImpl.anular` | `Venta.anular()` lanza la excepción |
| RN-07 Al menos un detalle | `@NotEmpty` en el DTO | Además, la venta no se guarda sin líneas |

El servicio seguiría coordinando: buscar la venta, llamar a `venta.anular()`, reponer el stock en `catalogo` y guardar. Lo que cambia es que la **regla** ya no se puede saltar.

**Producto del paso:** el diagrama antes y después y la tabla de reglas trasladadas.

**Error frecuente:** mover a la entidad también el acceso a otros módulos (por ejemplo, reponer el stock desde `Venta`). La entidad protege **sus** invariantes; coordinar con otros agregados sigue siendo trabajo del servicio.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Escribe en pseudocódigo `Venta.anular()` con su validación.
2. Identifica en el código un caso de "magic string" (un texto repetido que debería ser una constante o un enum) y propón el cambio.
3. Diseña un patrón Strategy para el cálculo de descuentos de S3 con dos estrategias.

### 3.9 Decidir entre ambos enfoques

**Tabla 10. Decisión sobre el modelo del dominio**

| Código | Decisión | Justificación | Consecuencia |
|---|---|---|---|
| ADR-009 | `Venta` pasa a agregado con comportamiento para las reglas de estado y total; `Producto` y `Categoria` siguen con Service Layer clásico | Las reglas de la venta las usarán varios casos de uso (anular, devoluciones, comprobantes); las del catálogo son simples | LP2 puede refactorizar `Venta` sin cambiar el contrato de la API; las pruebas de las reglas se escriben sobre la entidad |

**Producto del paso:** la ADR continuando la numeración de S4.

### 3.10 Documentar y subir el avance

Guarda en `docs/patrones.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S10: catalogo de patrones y agregado Venta"
git tag s10
git push origin main --tags
```

**Producto del paso:** catálogo publicado con la etiqueta `s10`.

**Evidencia de aprendizaje:** patrones identificados con evidencia en el código, contrato y madurez de la API, repositorios por agregado evaluados, rediseño de `Venta` y la decisión registrada.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Cataloga y evalúa los patrones de **tu proyecto**.

1. Inventaría al menos ocho patrones presentes en tu código con su evidencia y el problema que resuelven.
2. Documenta el contrato request-response de tu operación principal y mide la madurez REST de tu API.
3. Revisa que exista un repositorio por raíz de agregado y evalúa cualquier excepción.
4. Revisa tus mappers y la inyección de dependencias, buscando errores silenciosos.
5. Rediseña tu entidad principal como agregado con comportamiento y decide con una ADR.

### 4.2 Propósito

Demostrar que puedes reconocer, evaluar y decidir patrones de diseño en tu propio sistema, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S10_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas del catálogo, el código y los diagramas, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un patrón mal aplicado que encontraste en tu código y cómo lo corregirías.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué un repositorio por cada entidad no es lo mismo que un repositorio por agregado? ¿Cuándo un modelo anémico es suficiente?
```

**Anexo: Feedback de la sesión** (última hoja del PDF)

1. ¿Cuál es el aprendizaje más importante que te llevas de la clase de hoy?
2. ¿Qué punto de la clase te resultó más confuso o te dejó con dudas?
3. ¿Tienes alguna pregunta que te gustaría que sea respondida la siguiente clase?
4. Sobre tu nivel de comprensión: ¡Entendido! / Más o menos / Necesito ayuda.
5. ¿Cómo puedo ayudarte a comprender mejor el tema?
6. ¿Cómo te autoevaluarías? Muy comprometido/a / Comprometido/a / Poco comprometido/a.
7. Mi satisfacción con la clase fue... (del 1 al 10).

### 4.4 Criterios mínimos de aceptación

- El archivo respeta el nombre solicitado.
- Cada patrón del catálogo cita una clase real del código del equipo.
- El contrato request-response y el nivel de madurez REST están documentados.
- Los repositorios se evalúan frente a los agregados del modelo.
- El rediseño del agregado muestra qué reglas pasan a la entidad y qué queda en el servicio.
- La decisión está registrada como ADR.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un Controller y un Service Layer?
2. ¿Por qué no existe `DetalleVentaRepository`?
3. ¿En qué nivel de madurez REST está tu API y qué le falta para el siguiente?
4. ¿Qué regla de tu proyecto movería a la entidad y por qué?

### 4.6 Rúbrica de evaluación

**Tabla 11. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Catálogo de patrones con evidencia* | 25 | Ocho o más patrones con clase real y problema que resuelven. | Catálogo con evidencia parcial. | Patrones descritos sin evidencia. | Sin catálogo. | |
| 2. Contratos y API REST* | 25 | Contrato request-response completo y madurez REST justificada. | Contrato completo sin madurez. | Contrato parcial. | Sin contrato. | |
| 3. Repository, Mapper e inyección* | 25 | Repositorios evaluados por agregado y mappers e inyección revisados con hallazgos. | Revisión correcta sin hallazgos. | Revisión superficial. | Sin revisión. | |
| 4. Agregado frente a Service Layer* | 25 | Rediseño con reglas trasladadas y ADR coherente. | Rediseño sin ADR. | Comparación teórica sin rediseño. | Sin comparación. | |

\* Agregado manual (el criterio no es cita literal del sílabo).

Nota final = suma de (`Peso` / 100 × `Puntos del nivel obtenido`) = ____ / 20.

Para usar la rúbrica con IA, solicita:

```text
Evalúa el PDF usando la rúbrica de la sesión (A=20, B=15, C=10, D=5).
Justifica cada nivel, verifica reloj y usuario visibles y coherencia con los commits.
Calcula la nota: suma de (Peso/100 × Puntos). Indica 2 fortalezas y 2 recomendaciones.
```

## 5. Cierre

Tiempo: 5 min.

**Resumen breve:** reconociste en el código los patrones de la arquitectura empresarial, evaluaste si estaban bien aplicados y decidiste que las reglas de la venta deben protegerse dentro de su agregado.

**Dinámica participativa:** cada equipo nombra un patrón que usaba sin saber su nombre y el problema que le resolvió.

**Metacognición:** ¿qué patrón te costó más distinguir de otro parecido?

**Proyección:** en S11 diseñarás cómo BomERP se integra con sistemas externos y cómo sus módulos se comunican mediante eventos.

## Bibliografía

- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
- Fowler, M. (2002). *Patterns of enterprise application architecture*. Addison-Wesley.
- Fowler, M. (2003). *AnemicDomainModel*. https://martinfowler.com/bliki/AnemicDomainModel.html
- Fowler, M. (2010). *Richardson maturity model*. https://martinfowler.com/articles/richardsonMaturityModel.html
