# S9 - Diagramas dinámicos UML

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un diagrama de clases dice qué existe, pero no qué ocurre: en qué orden se llaman las piezas, qué pasa cuando algo falla, por qué estados pasa una venta. Los errores más caros suelen estar justo ahí, en el comportamiento: una llamada en el orden equivocado, un camino de error que nadie pensó. En esta sesión modelas el comportamiento de los escenarios críticos del sistema.

### 1.2 Índice

1. Diagramas de secuencia.
2. Diagramas de actividades.
3. Ciclo de vida de objetos y diagramas de estados.
4. Interacción entre componentes y comunicación.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Modelar** escenarios críticos del sistema con diagramas de secuencia, actividades y estados, incluidos sus caminos de error, coherentes con el diseño estático y con el código.

### 1.4 Producto de sesión

Documento `diagramas-dinamicos.md` con el diagrama de secuencia de **registrar venta** (con el rollback por stock), el de **anular venta**, el diagrama de actividades del proceso de venta, el diagrama de estados de `Venta`, el de interacción entre componentes en el inicio de sesión y la tabla que traza cada mensaje con el código.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los casos de uso relevantes de S6 y el diagrama de clases de S7. Leer el caso de 1.6. | Guías de S6 y S7 y esta guía. |
| Clase presencial | Los diagramas se arman por incrementos: el docente modela en vivo un escenario y cada estudiante replica y completa los demás. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del diagrama de secuencia con su camino de error y del diagrama de estados. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el descuento de stock que ocurría antes de validar

En un sistema, el registro de una venta descontaba el stock de cada producto y luego validaba que la venta tuviera un cliente válido. Cuando el cliente no existía, la venta se rechazaba, pero el stock ya estaba descontado: al final del mes, el inventario tenía cientos de unidades "fantasma". Un diagrama de secuencia habría mostrado el orden de las llamadas antes de escribir una línea de código.

**Activación de conocimientos previos**

En LP2 S4 una venta con una línea sin stock no dejó cambios a medias: ¿qué mecanismo lo garantizó?

**Comprensión**

¿Qué habría mostrado un diagrama de secuencia sobre el orden de las validaciones en el caso?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: comportamiento de los escenarios críticos modelado.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Qué diagrama responde qué pregunta**

```mermaid
flowchart TB
    CU["Caso de uso crítico (S6)"] --> SEQ["Secuencia: ¿quién llama a quién y en qué orden?"]
    CU --> ACT["Actividades: ¿qué pasos y decisiones sigue el proceso?"]
    ENT["Entidad con ciclo de vida (S7)"] --> EST["Estados: ¿por qué estados pasa y con qué eventos?"]
    ARQ["Contenedores (S2)"] --> INT["Interacción entre componentes: ¿cómo colaboran los sistemas?"]
```

Lectura del diagrama: cada diagrama dinámico responde una pregunta distinta. Se eligen según el riesgo: la secuencia para el orden de las llamadas, las actividades para el flujo del proceso, los estados para el ciclo de vida de una entidad, y la interacción para la colaboración entre sistemas.

### 2.2 Diagramas de secuencia

Un **diagrama de secuencia** muestra los **participantes** (objetos o componentes) como columnas y los **mensajes** entre ellos en orden temporal, de arriba hacia abajo. Los fragmentos combinados expresan la lógica: `alt` (alternativas, como éxito o error), `loop` (repetición) y `opt` (opcional). Es el diagrama que detecta problemas de orden como el del caso de 1.6.

### 2.3 Diagramas de actividades

Un **diagrama de actividades** modela un proceso como un flujo de acciones, decisiones y caminos paralelos, desde un inicio hasta uno o más finales. Representa el proceso del **negocio**, no las clases: lo puede validar una persona usuaria.

### 2.4 Ciclo de vida de objetos y diagramas de estados

El **ciclo de vida** de un objeto es la secuencia de estados por los que pasa. Un **diagrama de estados** muestra cada estado, las **transiciones** entre ellos, el **evento** que dispara cada transición y su **condición de guarda** entre corchetes. Las transiciones que **no** están dibujadas son las prohibidas: anular una venta anulada no aparece, por lo tanto no se permite.

### 2.5 Interacción entre componentes y comunicación

Un **diagrama de interacción entre componentes** aplica la idea de la secuencia a sistemas completos (navegador, Keycloak, backend) en lugar de objetos. El **diagrama de comunicación** muestra la misma interacción que una secuencia, pero organizada por enlaces entre participantes y con los mensajes numerados; es útil cuando importan más las relaciones que el orden.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** modelado guiado del comportamiento de los escenarios críticos de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** documentar el comportamiento que el código ya implementa y descubrir caminos de error no previstos.

**Orientaciones metodológicas:** los diagramas se arman por incrementos: primero el camino exitoso, después los caminos de error. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Los diagramas se escriben en Mermaid.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Modelar la secuencia exitosa de registrar venta.
- **3.3** Agregar el camino de error con rollback.
- **3.4** Modelar la secuencia de anular venta.
- **3.5** Modelar el proceso de venta con actividades.
- **3.6** Modelar el ciclo de vida de `Venta`.
- **3.7** Modelar la interacción entre componentes en el inicio de sesión.
- **3.8** Trazar los mensajes con el código.
- **3.9** Buscar un camino no previsto.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano los casos de uso relevantes de S6 (Tabla 8), el diagrama de clases de S7 y, si llevas LP2, las clases `VentaController`, `VentaServiceImpl` y `ProductoServiceImpl`.

**Producto del paso:** un archivo nuevo `docs/diagramas-dinamicos.md`.

### 3.2 Modelar la secuencia exitosa de registrar venta

**Pregunta:** ¿quién llama a quién, y en qué orden, cuando una venta se registra sin problemas?

**Figura 3. Secuencia de CU-01 Registrar venta (camino exitoso)**

```mermaid
sequenceDiagram
    actor V as Vendedor
    participant C as VentaController
    participant S as VentaServiceImpl
    participant P as ProductoService
    participant R as VentaRepository
    V->>C: POST /api/v1/ventas (detalles)
    C->>C: validar VentaRequest (@Valid)
    C->>S: registrar(request)
    Note over S: inicia la transacción
    loop por cada línea
        S->>P: descontarStock(productoId, cantidad)
        P-->>S: ProductoResponse (nombre y precio)
        S->>S: calcular subtotal y agregarDetalle
    end
    S->>S: total = suma de subtotales
    S->>R: save(venta)
    R-->>S: venta con id
    Note over S: commit
    S-->>C: VentaResponse
    C-->>V: 201 Created
```

**Producto del paso:** la secuencia con el `loop` de líneas y el inicio y fin de la transacción.

### 3.3 Agregar el camino de error con rollback

**Pregunta:** ¿qué pasa si la segunda línea no tiene stock?

**Figura 4. Secuencia de CU-01 con stock insuficiente**

```mermaid
sequenceDiagram
    actor V as Vendedor
    participant C as VentaController
    participant S as VentaServiceImpl
    participant P as ProductoService
    participant H as GlobalExceptionHandler
    V->>C: POST /api/v1/ventas (2 líneas)
    C->>S: registrar(request)
    Note over S: inicia la transacción
    S->>P: descontarStock(línea 1)
    P-->>S: ProductoResponse
    S->>P: descontarStock(línea 2)
    alt stock suficiente
        P-->>S: ProductoResponse
    else stock insuficiente
        P--xS: ConflictoException
        Note over S: rollback: se revierte también la línea 1
        S--xC: ConflictoException
        C->>H: excepción no controlada
        H-->>V: 409 "Stock insuficiente para ..."
    end
```

La nota del `rollback` es la diferencia con el caso de 1.6: el descuento de la línea 1 ocurrió, pero dentro de la misma transacción, que se revierte completa.

**Producto del paso:** la secuencia con el fragmento `alt` y el camino de error hasta la respuesta `409`.

**Error frecuente:** dibujar el camino de error como un diagrama aparte sin relación con el exitoso. Con `alt`, ambos caminos comparten el inicio y se ve exactamente en qué punto divergen.

### 3.4 Modelar la secuencia de anular venta

**Figura 5. Secuencia de CU-02 Anular venta**

```mermaid
sequenceDiagram
    actor A as Supervisor
    participant C as VentaController
    participant S as VentaServiceImpl
    participant R as VentaRepository
    participant P as ProductoService
    A->>C: PATCH /api/v1/ventas/{id}/anular
    C->>S: anular(id)
    S->>R: findById(id)
    alt la venta no existe
        R-->>S: vacío
        S-->>A: 404 "Venta no encontrada"
    else la venta ya está ANULADA
        R-->>S: venta ANULADA
        S-->>A: 409 "La venta ya esta anulada"
    else la venta está REGISTRADA
        R-->>S: venta con detalles
        loop por cada detalle
            S->>P: reponerStock(productoId, cantidad)
        end
        S->>S: estado = ANULADA
        S-->>C: VentaResponse
        C-->>A: 200 OK
    end
```

**Producto del paso:** la secuencia con sus tres caminos.

### 3.5 Modelar el proceso de venta con actividades

**Pregunta:** ¿qué hace la persona y qué hace el sistema, desde que llega un cliente hasta que se entrega el comprobante?

**Figura 6. Actividades del proceso de venta**

```mermaid
flowchart TB
    I(("Inicio")) --> A1["Vendedor inicia sesión"]
    A1 --> A2["Agrega productos y cantidades"]
    A2 --> D1{"¿Hay stock en pantalla?"}
    D1 -->|No| A3["Ajusta la cantidad o quita la línea"]
    A3 --> A2
    D1 -->|Sí| A4["Confirma la venta"]
    A4 --> A5["Sistema descuenta stock y registra"]
    A5 --> D2{"¿El backend aceptó?"}
    D2 -->|"No: 409"| A6["Muestra el motivo"]
    A6 --> A2
    D2 -->|Sí| A7["Entrega comprobante"]
    A7 --> F(("Fin"))
```

**Producto del paso:** el flujo con sus dos decisiones: la que anticipa la pantalla y la que decide el backend.

### 3.6 Modelar el ciclo de vida de `Venta`

**Figura 7. Estados de `Venta`**

```mermaid
stateDiagram-v2
    [*] --> REGISTRADA: registrar [todas las líneas con stock]
    REGISTRADA --> ANULADA: anular [rol SUPERVISOR o ADMIN] / reponer stock
    ANULADA --> [*]
```

**Tabla 2. Transiciones de `Venta`**

| Desde | Evento | Guarda | Efecto | Hacia |
|---|---|---|---|---|
| (inicio) | registrar | Todas las líneas con stock | Descuenta stock | `REGISTRADA` |
| `REGISTRADA` | anular | Rol `SUPERVISOR` o `ADMIN` | Repone stock | `ANULADA` |
| `ANULADA` | anular | — | No permitido: `409` | — |

**Producto del paso:** el diagrama de estados y la tabla de transiciones, con la transición prohibida explícita.

### 3.7 Modelar la interacción entre componentes en el inicio de sesión

**Figura 8. Interacción entre componentes en el inicio de sesión (LP2 S11)**

```mermaid
sequenceDiagram
    actor U as Usuario
    participant SPA as bomerp-frontend
    participant KC as Keycloak
    participant API as bomerp-backend
    U->>SPA: Iniciar sesión
    SPA->>SPA: generar code_verifier y code_challenge
    SPA->>KC: redirigir a /auth con code_challenge
    U->>KC: usuario y contraseña
    KC-->>SPA: redirigir a /auth/callback con code
    SPA->>KC: POST /token con code y code_verifier
    KC-->>SPA: access token y refresh token
    SPA->>API: GET /api/v1/productos con Bearer
    API->>API: validar firma, emisor y rol
    API-->>SPA: 200 OK
```

**Producto del paso:** la interacción entre los tres componentes, que muestra que el backend nunca recibe la contraseña.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Dibuja el diagrama de comunicación equivalente a la Figura 3 con los mensajes numerados.
2. Agrega a la Figura 8 la renovación del token ante un `401`.
3. Modela los estados de un futuro `Comprobante` (emitido, enviado a SUNAT, aceptado, rechazado).

### 3.8 Trazar los mensajes con el código

**Tabla 3. Mensajes del diagrama y su implementación**

| Mensaje (Figuras 3 a 5) | Implementación en LP2 |
|---|---|
| `validar VentaRequest` | `@Valid` en `VentaController.registrar` y `@NotEmpty` en `VentaRequest` |
| `descontarStock` | `ProductoServiceImpl.descontarStock`, publicado como interfaz nombrada |
| inicio, commit y rollback | `@Transactional` en `VentaServiceImpl.registrar` |
| `ConflictoException` → `409` | `GlobalExceptionHandler.handleConflicto` |
| `reponerStock` | `ProductoServiceImpl.reponerStock` |
| guarda `[rol SUPERVISOR o ADMIN]` | Regla de `PATCH /api/v1/ventas/*/anular` en `SecurityConfig` |

**Producto del paso:** cada mensaje con la clase o anotación que lo implementa.

### 3.9 Buscar un camino no previsto

**Pregunta:** recorre la Figura 3 y pregúntate qué pasa si dos vendedores venden la última unidad del mismo producto al mismo tiempo.

**Tabla 4. Camino no previsto**

| Escenario | Qué muestra el diagrama | Riesgo | Mitigación posible |
|---|---|---|---|
| Dos ventas simultáneas del último producto | Ambas leen stock 1 antes de descontar | Stock final `-1`, si nada lo impide | El `CHECK (STOCK >= 0)` de BD2 rechaza la segunda escritura; bloqueo optimista con `@Version` como mejora |

Este escenario no aparece en ninguna prueba de LP2: lo descubrió el diagrama. Regístralo como riesgo con su mitigación.

**Producto del paso:** al menos un camino no previsto con su riesgo y su mitigación.

### 3.10 Documentar y subir el avance

Guarda en `docs/diagramas-dinamicos.md` los diagramas y tablas de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S9: diagramas de secuencia, actividades y estados"
git tag s09
git push origin main --tags
```

**Producto del paso:** diagramas publicados con la etiqueta `s09`.

**Evidencia de aprendizaje:** secuencias con caminos de error, actividades del proceso, estados con transiciones prohibidas, interacción entre componentes y la traza de cada mensaje con el código.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Modela el comportamiento de los escenarios críticos de **tu proyecto**.

1. Elabora el diagrama de secuencia de tu caso de uso principal, con su camino exitoso y sus caminos de error.
2. Elabora el diagrama de actividades del proceso de negocio asociado.
3. Elabora el diagrama de estados de tu entidad principal, con las transiciones prohibidas explícitas.
4. Elabora un diagrama de interacción entre los componentes de tu sistema.
5. Traza los mensajes con el código y registra al menos un camino no previsto.

### 4.2 Propósito

Demostrar que puedes modelar y verificar el comportamiento de tu sistema antes y después de implementarlo, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S09_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de los diagramas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** el camino no previsto que encontraste y su mitigación.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué problema detecta un diagrama de secuencia que no detecta un diagrama de clases? ¿Por qué conviene dibujar las transiciones prohibidas?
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
- La secuencia del caso de uso principal tiene su camino exitoso y al menos un camino de error con `alt`.
- El diagrama de actividades distingue las acciones de la persona y del sistema.
- El diagrama de estados tiene eventos, guardas y transiciones prohibidas explícitas.
- Cada mensaje se traza con su implementación.
- Hay al menos un camino no previsto con su mitigación.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿En qué punto de tu secuencia se decide entre éxito y error?
2. ¿Dónde empieza y dónde termina la transacción en tu diagrama?
3. ¿Qué transición prohibida tiene tu entidad y cómo la hace cumplir el código?
4. ¿Qué camino no previsto descubriste y cómo lo mitigarías?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Diagramas de secuencia* | 25 | Caminos exitoso y de error con fragmentos combinados y transacción visible. | Secuencia correcta sin caminos de error. | Secuencia incompleta o en desorden. | Sin secuencia. | |
| 2. Diagramas de actividades* | 25 | Proceso completo con decisiones de la persona y del sistema. | Proceso correcto con decisiones parciales. | Flujo lineal sin decisiones. | Sin diagrama. | |
| 3. Estados y ciclo de vida* | 25 | Estados, eventos, guardas y transiciones prohibidas explícitas. | Estados y eventos sin guardas. | Solo estados. | Sin diagrama. | |
| 4. Interacción y trazabilidad con el código* | 25 | Interacción entre componentes, mensajes trazados y un camino no previsto. | Trazabilidad sin camino no previsto. | Trazabilidad parcial. | Sin trazabilidad. | |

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

**Resumen breve:** modelaste el comportamiento de los escenarios críticos con sus caminos de error, el ciclo de vida de la venta y la colaboración entre sistemas, y descubriste un riesgo que ninguna prueba mostraba.

**Dinámica participativa:** cada equipo muestra su camino no previsto y el resto propone otra mitigación.

**Metacognición:** ¿qué diagrama te ayudó más a entender tu propio sistema y por qué?

**Proyección:** en S10 identificarás en el diseño los patrones que ya aparecieron (controlador, servicio, repositorio, DTO, mapper) y decidirás cuáles aplicar a propósito.

## Bibliografía

- Fowler, M. (2003). *UML distilled: A brief guide to the standard object modeling language* (3.ª ed.). Addison-Wesley.
- Mermaid. (s. f.). *Sequence diagrams and state diagrams*. https://mermaid.js.org/
- Object Management Group. (2017). *Unified Modeling Language (UML) version 2.5.1*. https://www.omg.org/spec/UML/2.5.1/
