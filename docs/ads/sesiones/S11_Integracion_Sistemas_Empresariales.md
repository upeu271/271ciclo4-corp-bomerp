# S11 - Integración y sistemas empresariales

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Ningún sistema empresarial vive solo. Una venta tiene que llegar a la autoridad tributaria, avisar al cliente, alimentar la reposición de inventario y, cada vez más, apoyarse en servicios inteligentes de terceros. Cada conexión es una dependencia que puede fallar, cambiar de contrato o volverse lenta. Diseñar la integración consiste en decidir qué se comunica, cómo, con qué garantías y qué pasa cuando el otro lado no responde. En esta sesión diseñas los mecanismos de integración del proyecto.

### 1.2 Índice

1. APIs externas y servicios de terceros.
2. Eventos de dominio y publicación/suscripción.
3. Integración entre servicios y mensajería asíncrona.
4. IA como servicio integrado.
5. Patrones de integración.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Diseñar** los mecanismos de integración empresarial del proyecto, eligiendo entre comunicación síncrona y asíncrona, y **aplicar** patrones de integración que protejan al sistema de las fallas de terceros.

### 1.4 Producto de sesión

Documento `integracion.md` con el mapa de integraciones de BomERP, el catálogo de eventos de dominio con sus publicadores y suscriptores, la secuencia asíncrona de `VentaRegistrada` con patrón *Outbox*, la integración con la facturación electrónica protegida por una capa anticorrupción, el diseño del asistente de IA y las ADR que registran las decisiones.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los eventos del dominio de S6, la vista de contexto de S2 y los patrones de S10. Leer el caso de 1.6. | Guías de S2, S6 y S10, y esta guía. |
| Clase presencial | El diseño de integración se arma por incrementos: el docente diseña en vivo una integración y cada estudiante diseña las demás. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del mapa de integraciones y de la secuencia asíncrona. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la venta que esperaba al proveedor de facturación

Una tienda enviaba cada comprobante al proveedor de facturación electrónica dentro de la misma petición que registraba la venta. Una tarde, el proveedor tardó 40 segundos en responder. Las cajas quedaron congeladas, los vendedores reintentaron y algunas ventas se registraron dos veces. El sistema estaba bien construido, pero su disponibilidad dependía de un tercero que no controlaba.

**Activación de conocimientos previos**

En S9 diseñaste la secuencia de registrar una venta: ¿qué pasaría en ese diagrama si una llamada externa tardara 40 segundos?

**Comprensión**

¿Qué tendría que cambiar para que la venta se registre al instante y el comprobante se envíe después, sin perderse ni duplicarse?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: mecanismos de integración empresarial diseñados y justificados.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D,E done;
    class F today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Integraciones de BomERP**

```mermaid
flowchart TB
    SPA["SPA Angular"] -->|"REST síncrono"| API["Backend BomERP (monolito modular)"]
    API -->|"OIDC"| KC["Keycloak"]
    subgraph Interno["Dentro del monolito"]
        VEN["Módulo ventas"] -->|"publica VentaRegistrada"| BUS["Eventos de aplicación"]
        BUS --> CAT["Módulo catalogo"]
        BUS --> NOT["Módulo notificaciones"]
        BUS --> FAC["Módulo facturacion"]
    end
    API --- Interno
    FAC -->|"ACL + reintentos"| OSE["Proveedor de facturación electrónica"]
    NOT -->|"asíncrono"| MAIL["Servicio de correo"]
    API -->|"ACL"| IA["Servicio de IA"]
```

Lectura del diagrama: la SPA y Keycloak se comunican de forma síncrona, porque el usuario espera la respuesta. Dentro del monolito, la venta publica un evento y los módulos interesados reaccionan sin que `ventas` los conozca. Los servicios externos (facturación, correo, IA) quedan detrás de una capa que traduce sus contratos y absorbe sus fallas.

### 2.2 APIs externas y servicios de terceros

Una **API externa** es un contrato que no controlas: puede cambiar de versión, limitar la cantidad de peticiones, cobrar por uso o dejar de responder. Integrarla exige decidir el **modo** (síncrono o asíncrono), el **contrato** (qué datos salen y qué datos se aceptan), las **garantías** (tiempo de espera, reintentos, idempotencia) y la **seguridad** (credenciales, datos personales que salen del sistema).

**Tabla 2. Síncrono frente a asíncrono**

| | Síncrono (petición-respuesta) | Asíncrono (mensaje o evento) |
|---|---|---|
| Quién espera | El que llama, hasta recibir la respuesta | Nadie: el mensaje se procesa después |
| Si el otro lado falla | Falla la operación completa | El mensaje espera y se reintenta |
| Conviene cuando | Se necesita la respuesta para continuar | El efecto puede ocurrir después |
| Ejemplo en BomERP | Validar el token, consultar el stock | Enviar el comprobante, notificar al cliente |

### 2.3 Eventos de dominio y publicación/suscripción

Un **evento de dominio** es un hecho del negocio que ya ocurrió, nombrado en pasado (`VentaRegistrada`, S6). En el estilo **publicación/suscripción** (*publish/subscribe*), quien publica no conoce a los suscriptores: agregar un suscriptor nuevo no cambia el código del publicador. Así se reduce el acoplamiento entre módulos.

### 2.4 Integración entre servicios y mensajería asíncrona

Los módulos o servicios se integran por **llamada directa** (una interfaz o una API) o por **mensajes** a través de un intermediario (*message broker*, como Kafka o RabbitMQ). La **mensajería asíncrona** garantiza normalmente **al menos una entrega** (*at-least-once*): un mensaje puede llegar dos veces, por lo que el receptor debe ser **idempotente**, es decir, procesar dos veces el mismo mensaje sin duplicar su efecto.

### 2.5 IA como servicio integrado

Un servicio de **IA** (inteligencia artificial), como un modelo de lenguaje expuesto por API, se integra como cualquier tercero, con tres cuidados propios: sus respuestas **no son deterministas** (la misma pregunta puede dar respuestas distintas), pueden ser **incorrectas** con apariencia de certeza y cada llamada **envía datos** fuera del sistema. Por eso, la IA **sugiere** y una persona o una regla **decide**; y solo recibe los datos mínimos necesarios.

### 2.6 Patrones de integración

**Tabla 3. Patrones de integración**

| Patrón | Problema que resuelve |
|---|---|
| **Gateway** | Encapsular el acceso a un sistema externo en una sola clase |
| **Anti-Corruption Layer (ACL)** | Evitar que el modelo del tercero contamine el modelo propio |
| **Publish-Subscribe Channel** | Avisar a varios interesados sin que el emisor los conozca |
| **Transactional Outbox** | Guardar el cambio y el mensaje en la misma transacción, para no perder ni inventar mensajes |
| **Idempotent Receiver** | Procesar un mensaje repetido sin duplicar el efecto |
| **Retry y Circuit Breaker** | Reintentar fallas pasajeras y dejar de llamar a un servicio caído |
| **Dead Letter Channel** | Apartar los mensajes que fallan siempre, para revisarlos |

*Nota.* Adaptado de *Enterprise integration patterns*, por G. Hohpe y B. Woolf, 2003, Addison-Wesley; y de *Domain-driven design*, por E. Evans, 2003, Addison-Wesley.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** diseño guiado de los mecanismos de integración de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** decidir cómo se comunica el sistema con sus módulos y con terceros, de modo que una falla externa no detenga la operación del negocio.

**Orientaciones metodológicas:** el diseño se arma por incrementos: cada paso toma una integración, decide su modo y sus garantías y lo registra. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Construir el mapa de integraciones.
- **3.3** Clasificar cada integración como síncrona o asíncrona.
- **3.4** Catalogar los eventos de dominio y sus suscriptores.
- **3.5** Diseñar la publicación de `VentaRegistrada` con *Outbox*.
- **3.6** Diseñar la integración con la facturación electrónica.
- **3.7** Diseñar la integración de un servicio de IA.
- **3.8** Definir las garantías ante fallas.
- **3.9** Registrar las decisiones.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano la vista de contexto de S2, los eventos de S6 (Tabla 4) y el catálogo de patrones de S10.

**Producto del paso:** un archivo nuevo `docs/integracion.md`.

### 3.2 Construir el mapa de integraciones

**Pregunta:** ¿con qué sistemas se comunica BomERP, hoy y en el siguiente año?

**Tabla 4. Mapa de integraciones**

| Integración | Tipo | Dirección | Estado |
|---|---|---|---|
| SPA Angular | Cliente propio | Entrante | Construida (LP2) |
| Keycloak | Servicio de terceros (IAM, gestión de identidades y accesos) | Saliente | Construida (LP2 S10) |
| `ventas` → `catalogo` | Entre módulos | Interna | Construida (llamada directa, LP2 S4) |
| Proveedor de facturación electrónica (OSE, Operador de Servicios Electrónicos) | API externa | Saliente | Diseñada hoy |
| Servicio de correo | API externa | Saliente | Diseñada hoy |
| Servicio de IA | API externa | Saliente | Diseñada hoy |

**Producto del paso:** el mapa con al menos cinco integraciones y su estado.

### 3.3 Clasificar cada integración como síncrona o asíncrona

**Pregunta:** ¿el que llama necesita la respuesta para continuar?

**Tabla 5. Modo de cada integración**

| Integración | ¿Necesita la respuesta? | Modo | Justificación |
|---|---|---|---|
| Validar el token con Keycloak | Sí | Síncrono (con caché de las claves públicas) | Sin token válido no hay operación |
| Descontar stock desde `ventas` | Sí | Síncrono, en la misma transacción | RN-03: sin stock no hay venta |
| Enviar el comprobante | No | Asíncrono | La venta no debe esperar al proveedor (caso 1.6) |
| Notificar al cliente | No | Asíncrono | Un correo tardío no invalida la venta |
| Sugerir productos con IA | No para la venta | Síncrono con tiempo de espera corto y respuesta por defecto | Si la IA no responde, la pantalla funciona sin sugerencias |

**Producto del paso:** cada integración con su modo justificado.

**Error frecuente:** hacer asíncrono el descuento de stock "para ganar velocidad". Si el stock se descuenta después, se pueden vender productos que ya no existen: la regla RN-03 exige consistencia inmediata.

### 3.4 Catalogar los eventos de dominio y sus suscriptores

**Tabla 6. Catálogo de eventos**

| Evento | Publicador | Contenido mínimo | Suscriptores |
|---|---|---|---|
| `VentaRegistrada` | `ventas` | `ventaId`, `fecha`, `total`, líneas (`productoId`, `cantidad`) | `facturacion`, `notificaciones`, `reportes` |
| `VentaAnulada` | `ventas` | `ventaId`, `fecha`, `motivo` | `facturacion` (nota de crédito), auditoría |
| `StockBajoMinimo` | `catalogo` | `productoId`, `stockActual` | Compras |
| `PrecioAjustado` | `catalogo` | `productoId`, `precioAnterior`, `precioNuevo` | Auditoría |

El evento lleva identificadores y datos del hecho, no la entidad completa: el suscriptor que necesita más datos los consulta.

**Producto del paso:** al menos cuatro eventos con publicador, contenido y suscriptores.

### 3.5 Diseñar la publicación de `VentaRegistrada` con *Outbox*

**Pregunta:** si la venta se guarda y el sistema se cae antes de publicar el evento, ¿se pierde el comprobante?

**Figura 3. Secuencia asíncrona con Transactional Outbox**

```mermaid
sequenceDiagram
    autonumber
    actor V as Vendedor
    participant VS as VentaService
    participant DB as Base de datos
    participant PUB as Publicador del outbox
    participant FAC as facturacion
    participant OSE as Proveedor de facturación
    V->>VS: registrar(venta)
    VS->>DB: INSERT VENTAS, DETALLE_VENTAS, OUTBOX (misma transacción)
    VS-->>V: 201 Created (no espera al proveedor)
    loop Cada pocos segundos
        PUB->>DB: leer eventos pendientes de OUTBOX
        PUB->>FAC: VentaRegistrada
        FAC->>OSE: enviar comprobante
        alt Aceptado
            FAC->>DB: marcar evento como procesado
        else Falla o tiempo agotado
            FAC->>DB: incrementar intentos (se reintenta)
        end
    end
```

La venta y el registro del evento se guardan en la **misma transacción**: o existen ambos, o ninguno. Un proceso aparte lee los eventos pendientes y los entrega. En un monolito modular como BomERP, Spring Modulith ofrece este mecanismo con su registro de publicaciones de eventos (*Event Publication Registry*), sin necesidad de un intermediario externo.

**Producto del paso:** la secuencia con el *Outbox* y una frase que responda la pregunta del paso.

### 3.6 Diseñar la integración con la facturación electrónica

**Pregunta:** ¿cómo evitar que el formato del proveedor se filtre al dominio de BomERP?

**Figura 4. Capa anticorrupción para la facturación**

```mermaid
classDiagram
    direction TB
    class ComprobanteService {
        +emitir(VentaRegistrada)
    }
    class ProveedorFacturacion {
        <<interface>>
        +enviar(Comprobante) ResultadoEnvio
    }
    class OseGateway {
        +enviar(Comprobante) ResultadoEnvio
    }
    class OseTraductor {
        +aDocumentoOse(Comprobante) DocumentoOse
        +aResultado(RespuestaOse) ResultadoEnvio
    }
    ComprobanteService --> ProveedorFacturacion
    ProveedorFacturacion <|.. OseGateway
    OseGateway --> OseTraductor
```

`ComprobanteService` solo conoce `Comprobante` (S7) y la interfaz `ProveedorFacturacion`. El formato, los códigos y los errores del proveedor viven únicamente en `OseGateway` y `OseTraductor`. Cambiar de proveedor significa escribir otra implementación, sin tocar el dominio.

**Producto del paso:** el diagrama de la capa anticorrupción con la responsabilidad de cada clase.

### 3.7 Diseñar la integración de un servicio de IA

**Pregunta:** ¿qué datos puede recibir la IA y quién decide con su respuesta?

**Tabla 7. Diseño del asistente de reposición con IA**

| Aspecto | Decisión |
|---|---|
| Caso de uso | Sugerir cantidades de reposición a partir de las ventas de los últimos 90 días |
| Datos que salen | Código de producto, categoría y cantidades vendidas por semana; nunca datos de clientes ni de usuarios |
| Quién decide | El supervisor aprueba o corrige la sugerencia; la IA no modifica el stock |
| Si la IA falla o tarda | Se muestra el promedio simple como sugerencia por defecto |
| Contrato | Interfaz propia `AsistenteReposicion` detrás de una ACL, para poder cambiar de proveedor de IA |
| Registro | Se guarda la sugerencia, la decisión del supervisor y la versión del modelo, para auditar |

**Producto del paso:** la tabla de diseño del asistente.

**Error frecuente:** enviar a la IA la tabla completa de ventas "para que tenga contexto". Se exponen datos que no necesita y se paga por cada dato enviado; el principio es el mínimo necesario.

### 3.8 Definir las garantías ante fallas

**Tabla 8. Garantías por integración**

| Integración | Tiempo de espera | Reintentos | Idempotencia | Si falla siempre |
|---|---|---|---|---|
| Proveedor de facturación | 10 s | 5, con espera creciente | Clave: número de comprobante | *Dead letter* y alerta al supervisor |
| Servicio de correo | 5 s | 3 | Clave: `ventaId` + tipo de aviso | Se descarta y se registra |
| Servicio de IA | 3 s | 0 | No aplica (solo lectura) | Sugerencia por defecto |
| Keycloak | 2 s | 0 | No aplica | La petición responde `401` |

Un **Circuit Breaker** en el proveedor de facturación deja de llamarlo después de varias fallas seguidas y vuelve a probar al cabo de un tiempo, para no saturar a un servicio que ya está caído.

**Producto del paso:** la tabla de garantías con al menos cuatro integraciones.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Diseña la secuencia de `VentaAnulada` hasta la emisión de la nota de crédito.
2. Indica en qué condición conviene reemplazar los eventos internos por un intermediario como Kafka.
3. Modela los estados de un mensaje del *Outbox* (pendiente, procesado, fallido) con un diagrama de estados.

### 3.9 Registrar las decisiones

**Tabla 9. Decisiones de integración**

| Código | Decisión | Justificación | Consecuencia |
|---|---|---|---|
| ADR-010 | Los módulos se comunican por eventos de aplicación con registro de publicaciones (*Outbox*), sin intermediario externo | El monolito modular (ADR-007) comparte base de datos; un intermediario agregaría operación sin beneficio hoy | Si un módulo se separa como servicio, sus eventos pasan a un intermediario sin cambiar los publicadores |
| ADR-011 | La facturación electrónica es asíncrona y está detrás de una capa anticorrupción | Disponibilidad de la venta independiente del proveedor (caso 1.6) | El comprobante puede emitirse segundos después de la venta; hay que monitorear los pendientes |
| ADR-012 | La IA solo sugiere, con datos mínimos y respuesta por defecto | Respuestas no deterministas y datos que salen del sistema | Ninguna regla del negocio depende de la IA |

**Producto del paso:** las ADR continuando la numeración de S10.

### 3.10 Documentar y subir el avance

Guarda en `docs/integracion.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S11: mecanismos de integracion, eventos y ADR-010 a ADR-012"
git tag s11
git push origin main --tags
```

**Producto del paso:** diseño de integración publicado con la etiqueta `s11`.

**Evidencia de aprendizaje:** mapa de integraciones con su modo, catálogo de eventos, secuencia con *Outbox*, capa anticorrupción, diseño de IA, garantías ante fallas y decisiones registradas.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diseña los mecanismos de integración de **tu proyecto**.

1. Construye el mapa de integraciones (al menos cinco) y clasifica cada una como síncrona o asíncrona con su justificación.
2. Cataloga al menos cuatro eventos de dominio con publicador, contenido y suscriptores.
3. Diseña la secuencia de tu evento principal con *Outbox*.
4. Diseña una integración externa detrás de una capa anticorrupción y una integración con un servicio de IA.
5. Define las garantías ante fallas y registra tus decisiones como ADR.

### 4.2 Propósito

Demostrar que puedes diseñar cómo tu sistema se integra con otros sin depender de su disponibilidad, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S11_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas del mapa, los diagramas y las tablas, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una integración que inicialmente diseñaste mal y cómo la corregiste.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué pierde y qué gana tu sistema al hacer asíncrona una integración? ¿Por qué la IA no debe decidir sola en tu proyecto?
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
- El mapa tiene al menos cinco integraciones con su modo justificado.
- Los eventos están en pasado, con publicador, contenido mínimo y suscriptores.
- La secuencia asíncrona muestra el *Outbox* y la transacción compartida.
- Hay una capa anticorrupción para un tercero y un diseño de IA con datos mínimos y decisión humana.
- Las garantías ante fallas y las ADR están documentadas.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué el descuento de stock es síncrono y el comprobante asíncrono?
2. ¿Qué problema resuelve el *Outbox* que no resuelve publicar el evento después del `commit`?
3. ¿Qué significa que un receptor sea idempotente?
4. ¿Qué datos de tu proyecto nunca enviarías a un servicio de IA?

### 4.6 Rúbrica de evaluación

**Tabla 10. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Mapa de integraciones y modo* | 25 | Cinco o más integraciones con modo justificado por la necesidad de respuesta. | Mapa completo con justificación parcial. | Mapa sin modos. | Sin mapa. | |
| 2. Eventos y mensajería asíncrona* | 25 | Catálogo de eventos y secuencia con *Outbox* coherentes. | Eventos completos sin *Outbox*. | Eventos sin suscriptores. | Sin eventos. | |
| 3. APIs externas e IA* | 25 | Capa anticorrupción y diseño de IA con datos mínimos, decisión humana y respuesta por defecto. | Ambos diseños con un aspecto faltante. | Solo uno de los diseños. | Sin diseño. | |
| 4. Patrones de integración y decisiones* | 25 | Garantías ante fallas por integración y ADR coherentes con la arquitectura. | Garantías sin ADR. | Patrones nombrados sin aplicar. | Sin patrones. | |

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

**Resumen breve:** decidiste qué integraciones esperan respuesta y cuáles no, publicaste eventos sin acoplar módulos, protegiste el dominio del formato de terceros y pusiste a la IA a sugerir, no a decidir.

**Dinámica participativa:** cada equipo cuenta qué tercero de su proyecto podría detener su operación y cómo lo evitó en el diseño.

**Metacognición:** ¿qué integración de tu proyecto creías síncrona y resultó asíncrona?

**Proyección:** en S12 presentarás y sustentarás el catálogo UML con patrones de diseño e integración de la Unidad II.

## Bibliografía

- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
- Hohpe, G., & Woolf, B. (2003). *Enterprise integration patterns: Designing, building, and deploying messaging solutions*. Addison-Wesley.
- Richardson, C. (s. f.). *Pattern: Transactional outbox*. https://microservices.io/patterns/data/transactional-outbox.html
- Spring. (s. f.). *Spring Modulith reference: Events*. https://docs.spring.io/spring-modulith/reference/events.html
