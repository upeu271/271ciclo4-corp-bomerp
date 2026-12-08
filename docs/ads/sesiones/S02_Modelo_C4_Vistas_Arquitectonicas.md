# S2 - Modelo C4 y vistas arquitectónicas

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una arquitectura que solo vive en la cabeza de quien la pensó no se puede discutir, revisar ni construir en equipo. Para comunicarla hacen falta vistas: cada una muestra el sistema desde una distancia distinta, para un público distinto. En esta sesión representas el sistema desde su entorno hasta su código, y dónde se ejecuta cada pieza.

### 1.2 Índice

1. Modelo C4: niveles de abstracción.
2. C1 contexto.
3. C2 contenedores.
4. C3 componentes.
5. C4 código.
6. Vista de despliegue y relación con UML.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Elaborar y relacionar** las vistas de contexto, contenedores, componentes, código y despliegue de un sistema, de modo que cada una se pueda verificar contra lo que construyen BD2 y LP2.

### 1.4 Producto de sesión

Documento `vistas-c4.md` con las vistas C1, C2, C3 y C4 de BomERP, la vista de despliegue de desarrollo y producción, y la tabla que relaciona cada vista con su diagrama UML equivalente y con la evidencia en BD2 y LP2.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener a mano la ficha arquitectónica de S1. Leer el caso de 1.6. | Guía de S1 y esta guía. |
| Clase presencial | Las vistas se arman por incrementos: el docente construye en vivo cada vista del caso y cada estudiante la replica y la completa. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de las vistas C1 y C2. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el diagrama que servía para todo y para nadie

Un equipo presentó a su cliente un único diagrama con cuarenta cajas: servidores, tablas, clases y usuarios mezclados. El cliente no entendió qué hacía el sistema y el desarrollador nuevo no supo dónde empezar. Otro equipo mostró al cliente solo el sistema y sus usuarios, y al desarrollador, el interior del backend: dos dibujos distintos para dos preguntas distintas.

**Activación de conocimientos previos**

En el ciclo 3 dibujaste diagramas de casos de uso y de clases: ¿a quién le servía cada uno?

**Comprensión**

¿Por qué el segundo equipo usó dos diagramas en lugar de uno más completo?

### 1.7 Ubicación en el curso

- Unidad: U1 - Arquitectura y Diseño Estructural.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.
- Avance del producto en esta sesión: vistas C1 a C4 y vista de despliegue.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Fundamentos"] --> B["S2: Modelo C4"] --> C["S3: Diseño estructural y SOLID"] --> D["S4: Arquitecturas modernas"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Los cuatro niveles del modelo C4**

```mermaid
flowchart TB
    C1["C1 Contexto: el sistema, sus usuarios y sistemas externos"] --> C2["C2 Contenedores: aplicaciones y bases de datos"]
    C2 --> C3["C3 Componentes: módulos dentro de un contenedor"]
    C3 --> C4["C4 Código: clases de un componente"]
    C2 -.-> D["Despliegue: dónde se ejecuta cada contenedor"]
```

Lectura del diagrama: cada nivel acerca la cámara al anterior. C1 responde qué es el sistema; C2, con qué piezas ejecutables se construye; C3, cómo se organiza una de esas piezas por dentro; C4, cómo es el código de un componente. La vista de despliegue no es un nivel más: dice en qué máquina o contenedor corre cada pieza de C2.

### 2.2 Modelo C4: niveles de abstracción

El **modelo C4** es una forma de documentar arquitectura con cuatro niveles jerárquicos de diagramas, creada por Simon Brown. Su idea central es que cada diagrama tenga **un solo nivel de detalle** y un público claro. No impone notación: basta con cajas, flechas rotuladas y una leyenda.

**Tabla 2. Niveles del modelo C4**

| Nivel | Responde | Público | Se actualiza |
|---|---|---|---|
| C1 Contexto | ¿Qué es el sistema y con quién interactúa? | Todos, incluido el cliente | Rara vez |
| C2 Contenedores | ¿Qué aplicaciones y bases lo forman? | Equipo técnico y DBA | Cuando cambia la tecnología |
| C3 Componentes | ¿Cómo se organiza un contenedor? | Desarrolladores | Cuando cambian los módulos |
| C4 Código | ¿Cómo son las clases de un componente? | Desarrolladores | Se genera o se dibuja solo lo crítico |

*Nota.* Adaptado de *The C4 model for visualising software architecture*, por S. Brown, s. f. (https://c4model.com/).

### 2.3 C1 contexto

La **vista de contexto** muestra el sistema como una sola caja, las **personas** que lo usan y los **sistemas externos** con los que se comunica. No muestra tecnología: un cliente debe poder leerla.

### 2.4 C2 contenedores

Un **contenedor**, en C4, es algo que se ejecuta o guarda datos por separado: una aplicación web, un backend, una base de datos. No confundir con un contenedor Docker, aunque a menudo coinciden. La vista C2 nombra la tecnología de cada uno y el protocolo con que se comunican.

### 2.5 C3 componentes

Un **componente** es una agrupación de funcionalidad dentro de un contenedor, con una responsabilidad y una interfaz. En un monolito modular, los componentes naturales son los **módulos de negocio**; dentro de cada uno se ven sus capas.

### 2.6 C4 código

El nivel de **código** muestra las clases de un componente y sus relaciones. Se dibuja solo para lo crítico, porque cambia con cada commit; normalmente se usa un diagrama de clases UML.

### 2.7 Vista de despliegue y relación con UML

La **vista de despliegue** muestra la infraestructura: en qué nodo, máquina o contenedor Docker corre cada contenedor de C2, en cada **ambiente** (desarrollo y producción). C4 no reemplaza a UML (Unified Modeling Language): lo complementa. C1 y C2 no tienen un equivalente directo en UML; C3 se parece a un diagrama de componentes; C4 es un diagrama de clases, y la vista de despliegue, un diagrama de despliegue.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** elaboración guiada de las vistas C4 y de despliegue de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un conjunto de vistas que BD2 y LP2 puedan usar como referencia, y que tú puedas verificar contra lo que ellos construyen.

**Orientaciones metodológicas:** las vistas se arman por incrementos: primero una tabla con los elementos, después el diagrama. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Los diagramas se escriben en Mermaid, para que vivan en el repositorio junto al código.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Identificar personas y sistemas externos.
- **3.3** Dibujar la vista de contexto (C1).
- **3.4** Identificar los contenedores.
- **3.5** Dibujar la vista de contenedores (C2).
- **3.6** Dibujar la vista de componentes del backend (C3).
- **3.7** Dibujar la vista de código de un componente (C4).
- **3.8** Dibujar la vista de despliegue.
- **3.9** Relacionar las vistas con UML, BD2 y LP2.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Abre `docs/arquitectura-inicial.md` de S1. Las vistas de hoy se apoyan en tres datos de esa ficha: los stakeholders (Tabla 3 de S1), el estilo elegido (monolito modular) y el sistema externo previsto.

**Producto del paso:** la ficha de S1 abierta y un archivo nuevo `docs/vistas-c4.md`.

### 3.2 Identificar personas y sistemas externos

**Pregunta:** ¿quién usa el sistema y con qué otros sistemas se comunica?

**Tabla 3. Elementos de la vista de contexto**

| Elemento | Tipo | Qué hace con el sistema |
|---|---|---|
| Administrador de catálogo | Persona | Registra categorías y productos |
| Vendedor | Persona | Registra y consulta ventas |
| Auditor | Persona | Revisa quién anuló una venta y cuándo |
| Servicio de correo | Sistema externo | Envía la confirmación de una venta |

**Producto del paso:** la tabla con al menos tres personas o sistemas externos.

**Error frecuente:** poner "Oracle" o "Spring Boot" en esta tabla. Son piezas internas del sistema: aparecen en C2, no en C1.

### 3.3 Dibujar la vista de contexto (C1)

**Figura 3. Vista de contexto (C1) de BomERP**

```mermaid
flowchart TB
    ADM["Persona: Administrador de catálogo"] -->|"Gestiona categorías y productos"| SYS["Sistema: BomERP"]
    VEN["Persona: Vendedor"] -->|"Registra y consulta ventas"| SYS
    AUD["Persona: Auditor"] -->|"Revisa la trazabilidad de ventas"| SYS
    SYS -->|"Envía confirmaciones"| MAIL["Sistema externo: Servicio de correo"]
```

Cada flecha lleva un verbo: dice **qué** hace la persona con el sistema, no **cómo**.

**Producto del paso:** la vista C1 con una sola caja para el sistema y flechas rotuladas.

### 3.4 Identificar los contenedores

**Pregunta:** ¿qué piezas se ejecutan o guardan datos por separado?

**Tabla 4. Contenedores de BomERP**

| Contenedor | Tecnología | Responsabilidad | Desde |
|---|---|---|---|
| `bomerp-frontend` | SPA en el navegador | Pantallas para administrador, vendedor y auditor | U2 |
| `bomerp-backend` | Java 21 con Spring Boot | API REST, reglas de negocio y transacciones | S1 de LP2 |
| Base de datos | Oracle Database Free 23 | Datos, restricciones, PL/SQL y auditoría | S1 de BD2 |

**Producto del paso:** cada contenedor con su tecnología y responsabilidad.

### 3.5 Dibujar la vista de contenedores (C2)

**Figura 4. Vista de contenedores (C2) de BomERP**

```mermaid
flowchart TB
    U["Personas: administrador, vendedor, auditor"] -->|"HTTPS"| SPA["bomerp-frontend: SPA"]
    SPA -->|"HTTP + JSON, /api/v1"| API["bomerp-backend: Spring Boot"]
    API -->|"JDBC, usuario BOMERP_APP"| DB[("Oracle: BOM_CATALOGO, BOM_VENTAS")]
    API -->|"SMTP"| MAIL["Sistema externo: Servicio de correo"]
```

Las flechas de C2 sí nombran el protocolo. Fíjate en `usuario BOMERP_APP`: la vista documenta una decisión de seguridad que BD2 implementa.

**Producto del paso:** la vista C2 con tecnología y protocolo en cada flecha.

### 3.6 Dibujar la vista de componentes del backend (C3)

**Pregunta:** ¿cómo se organiza `bomerp-backend` por dentro?

**Figura 5. Vista de componentes (C3) de `bomerp-backend`**

```mermaid
flowchart TB
    SPA["bomerp-frontend"] --> CAT
    SPA --> VEN
    subgraph API["Contenedor: bomerp-backend"]
        CAT["Módulo catalogo: categorías y productos"]
        VEN["Módulo ventas: ventas y su detalle"]
        EXC["exception: errores uniformes (compartido)"]
        FIL["filter: traza por petición"]
        VEN -->|"consulta y descuenta stock"| CAT
        CAT -.-> EXC
        VEN -.-> EXC
    end
    DB[("Oracle FREEPDB1<br/>esquemas BOM_CATALOGO y BOM_VENTAS")]
    CAT -->|"JDBC, usuario BOMERP_APP"| DB
    VEN -->|"misma conexión"| DB
```

`ventas` depende de `catalogo`, pero no al revés: un producto existe sin ventas; una venta no existe sin productos. Esa dirección es la que verifica `ModularityTests` en LP2.

Los dos módulos comparten una sola base de datos y una sola conexión; cada uno es dueño de su propio esquema dentro de ella. No es una arquitectura de microservicios con una base por servicio: es un monolito modular, y el esquema por módulo solo separa la propiedad de las tablas.

**Producto del paso:** la vista C3 con los módulos, su responsabilidad y la dirección de sus dependencias.

**Error frecuente:** dibujar una flecha de `catalogo` hacia `ventas`. Crea un ciclo entre módulos: ninguno se podría cambiar sin tocar el otro.

### 3.7 Dibujar la vista de código de un componente (C4)

**Pregunta:** ¿cómo son las clases de `catalogo` para `Producto`?

**Figura 6. Vista de código (C4) del componente `catalogo` para `Producto`**

```mermaid
classDiagram
    class ProductoController {
        +listar() List~ProductoResponse~
        +crear(ProductoRequest) ProductoResponse
    }
    class ProductoService {
        <<interface>>
        +listar() List~ProductoResponse~
        +crear(ProductoRequest) ProductoResponse
    }
    class ProductoServiceImpl
    class ProductoMapper {
        <<interface>>
        +toResponse(Producto) ProductoResponse
        +toEntity(ProductoRequest) Producto
    }
    class ProductoRepository {
        <<interface>>
    }
    class Producto {
        -Long id
        -String nombre
        -BigDecimal precio
        -Integer stock
    }
    ProductoController --> ProductoService
    ProductoServiceImpl ..|> ProductoService
    ProductoServiceImpl --> ProductoMapper
    ProductoServiceImpl --> ProductoRepository
    ProductoRepository --> Producto
```

Compárala con el código de LP2 S2: los nombres deben coincidir. Si no coinciden, una de las dos cosas está desactualizada.

**Producto del paso:** el diagrama de clases de un componente, coherente con el código real.

### 3.8 Dibujar la vista de despliegue

**Pregunta:** ¿dónde corre cada contenedor en desarrollo y en producción?

**Figura 7. Vista de despliegue de BomERP**

```mermaid
flowchart TB
    subgraph DEV["Desarrollo: laptop del estudiante"]
        B1["bomerp-backend: puertos 8080 y 8081"]
        O1[("Docker: bomerp-oracle-dev, puerto 1521")]
        B1 --> O1
    end
    subgraph PROD["Producción: servidor con Docker Compose (compose.yml)"]
        B2["Docker: bomerp-backend-prod"]
        O2[("Docker: bomerp-oracle-prod")]
        B2 --> O2
    end
```

Los nombres de contenedor llevan el ambiente (`-dev`, `-prod`): en un mismo equipo pueden convivir los dos sin confundirse.

**Producto del paso:** la vista de despliegue con los dos ambientes.

### 3.9 Relacionar las vistas con UML, BD2 y LP2

**Tabla 5. Vistas, UML y evidencia en los otros cursos**

| Vista | Diagrama UML equivalente | Evidencia en BD2 | Evidencia en LP2 |
|---|---|---|---|
| C1 Contexto | Sin equivalente directo (cercano a casos de uso) | — | — |
| C2 Contenedores | Sin equivalente directo | Base Oracle con `BOMERP_APP` | Backend conectado con `BOMERP_APP` |
| C3 Componentes | Diagrama de componentes | Esquemas `BOM_CATALOGO` y `BOM_VENTAS` | Paquetes `catalogo` y `ventas`; `ModularityTests` |
| C4 Código | Diagrama de clases | Tablas con las mismas columnas | Clases de `catalogo` |
| Despliegue | Diagrama de despliegue | Contenedor `bomerp-oracle-dev` | Backend en 8080 y 8081 |

**Producto del paso:** una fila por vista, con su evidencia verificable.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a C2 un contenedor de caché y justifica en una línea qué atributo de calidad mejora.
2. Dibuja la vista C3 del módulo `ventas` con sus clases principales.
3. Agrega a la vista de despliegue la SPA en producción.

### 3.10 Documentar y subir el avance

Guarda en `docs/vistas-c4.md` las tablas y diagramas de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S2: vistas C4 y de despliegue"
git tag s02
git push origin main --tags
```

**Producto del paso:** vistas publicadas con la etiqueta `s02`.

**Evidencia de aprendizaje:** vistas C1, C2, C3 y C4 con un solo nivel de detalle cada una, vista de despliegue con dos ambientes y la tabla que las relaciona con UML, BD2 y LP2.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Elabora las vistas arquitectónicas de **tu proyecto**.

1. Identifica las personas y sistemas externos, y dibuja la vista de contexto.
2. Identifica los contenedores con su tecnología y dibuja la vista de contenedores.
3. Dibuja la vista de componentes del backend con la dirección de sus dependencias.
4. Dibuja la vista de código de un componente, coherente con el código de tu equipo.
5. Dibuja la vista de despliegue de desarrollo y producción.

### 4.2 Propósito

Demostrar que puedes representar tu propio sistema en distintos niveles de abstracción, cada uno para su público.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S02_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las vistas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una diferencia real que encontraste entre una vista y el código o la base, y cómo la resolviste.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué conviene separar el sistema en varias vistas en lugar de un solo diagrama completo?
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
- La vista de contexto no muestra tecnología y la de contenedores sí.
- Cada vista tiene un solo nivel de detalle.
- La vista de componentes muestra la dirección de las dependencias sin ciclos.
- La vista de código coincide con nombres reales del código del equipo.
- La vista de despliegue distingue desarrollo y producción.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un contenedor de C4 y un contenedor Docker?
2. ¿Por qué la vista de contexto no muestra Oracle?
3. ¿Qué dependencia entre módulos evitaste y por qué?
4. ¿Qué vista mostrarías a un cliente y cuál a un desarrollador nuevo?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Vistas de contexto y contenedores* | 25 | C1 sin tecnología y C2 con tecnología y protocolo, ambas coherentes con el dominio. | Ambas vistas con detalles menores. | Vistas mezclan niveles de detalle. | No presenta las vistas. | |
| 2. Vistas de componentes y código* | 25 | C3 con dependencias sin ciclos y C4 coherente con el código real. | Vistas correctas con una inconsistencia menor. | Vistas incompletas o desconectadas del código. | No presenta las vistas. | |
| 3. Vista de despliegue* | 25 | Distingue desarrollo y producción con nombres de contenedor por ambiente. | Ambos ambientes con detalles faltantes. | Un solo ambiente. | No presenta la vista. | |
| 4. Relación con UML y con los otros cursos* | 25 | Cada vista con su equivalente UML y su evidencia verificable en BD2 y LP2. | Relación presente con vacíos menores. | Relación parcial o genérica. | No relaciona las vistas. | |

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

**Resumen breve:** representaste BomERP en cuatro niveles de abstracción y en dos ambientes de ejecución, y relacionaste cada vista con lo que BD2 y LP2 construyen.

**Dinámica participativa:** cada equipo muestra su vista C1 y el resto adivina qué hace el sistema sin que nadie lo explique.

**Metacognición:** ¿qué vista te costó más mantener coherente con el código y por qué?

**Proyección:** en S3 evaluarás si los módulos de la vista C3 están bien divididos, con los principios SOLID, cohesión y acoplamiento.

## Bibliografía

- Brown, S. (s. f.). *The C4 model for visualising software architecture*. https://c4model.com/
- ISO/IEC/IEEE. (2022). *ISO/IEC/IEEE 42010:2022 Software, systems and enterprise — Architecture description*.
- Mermaid. (s. f.). *Mermaid documentation*. https://mermaid.js.org/
- Object Management Group. (2017). *Unified Modeling Language (UML) version 2.5.1*. https://www.omg.org/spec/UML/2.5.1/
