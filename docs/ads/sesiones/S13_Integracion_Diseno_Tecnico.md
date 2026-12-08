# S13 - Integración del diseño técnico

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Durante doce semanas, el diseño del sistema se escribió en piezas: una ficha, unas vistas, un modelo del dominio, diagramas, patrones e integraciones. Cada pieza se hizo en su momento y con lo que se sabía entonces; el sistema, mientras tanto, siguió cambiando. Un equipo nuevo que reciba esas piezas sueltas no sabrá cuál está vigente ni encontrará dónde se contradicen. En esta sesión consolidas la arquitectura, el modelo del dominio, los diagramas, los patrones y las integraciones en un solo documento coherente con lo construido.

### 1.2 Índice

1. Consolidación de arquitectura.
2. Modelo de dominio.
3. UML.
4. Patrones e integraciones.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Integrar** los artefactos técnicos del proyecto en un solo dossier, **verificando** su coherencia entre sí y con el sistema construido.

### 1.4 Producto de sesión

Documento `dossier-tecnico.md` de BomERP con su índice, la vista de contenedores y de despliegue actualizadas al stack de producción, el modelo del dominio y el diagrama de clases actualizados con la auditoría, los diagramas dinámicos vigentes, el catálogo de patrones e integraciones, y el registro de inconsistencias encontradas y resueltas.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener todos los documentos de `docs/` de S1 a S11 y acceso al código de LP2 (S13). Leer el caso de 1.6. | Guías de S1 a S11 y esta guía. |
| Clase presencial | El dossier se arma por incrementos: el docente consolida en vivo una sección y cada estudiante consolida las demás. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión del registro de inconsistencias y de la coherencia del dossier con el código. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la documentación que describía otro sistema

Un equipo recibió un sistema con una carpeta de documentación impecable. Los diagramas mostraban un servidor de aplicaciones que ya no existía, el modelo de clases no tenía las entidades agregadas el último año y dos documentos daban reglas distintas para la misma anulación. El equipo dejó de leer la documentación a la semana: era más confiable leer el código, aunque tardara mucho más.

**Activación de conocimientos previos**

En S2 dibujaste la vista de contenedores de BomERP: ¿qué contenedores de los que hoy corren en producción no aparecen en ese diagrama?

**Comprensión**

¿Cómo detectarías, sin leer todo el código, qué partes de tu documentación ya no describen el sistema real?

### 1.7 Ubicación en el curso

- Unidad: U3 - Proyecto de Diseño Técnico Profesional.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Diseño Técnico Profesional Documentado.
- Avance del producto en esta sesión: dossier técnico consolidado y coherente con el sistema.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Integración del diseño técnico"] --> B["S14: Decisiones arquitectónicas y trazabilidad"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del conjunto de documentos al dossier**

```mermaid
flowchart TB
    D1["arquitectura-inicial.md (S1)"] --> DOS["dossier-tecnico.md"]
    D2["vistas-c4.md (S2)"] --> DOS
    D3["estilos-arquitectonicos.md y evaluacion-diseno.md (S3, S4)"] --> DOS
    D4["modelo-dominio.md, diagrama-clases.md, transformacion-or.md (S6-S8)"] --> DOS
    D5["diagramas-dinamicos.md (S9)"] --> DOS
    D6["patrones.md e integracion.md (S10, S11)"] --> DOS
    COD["Código y base reales (LP2, BD2)"] -->|"se contrasta"| DOS
    DOS --> INC["Registro de inconsistencias"]
```

Lectura del diagrama: el dossier no se escribe desde cero: se arma con los documentos de las doce sesiones, se contrasta cada uno con el sistema real y las diferencias se registran y resuelven. El resultado es un solo documento vigente.

### 2.2 Consolidación de arquitectura

**Consolidar** la arquitectura es reunir en un documento las vistas, el estilo y las decisiones, actualizadas al estado real del sistema. Un **dossier técnico** es ese documento: tiene un índice estable, cada sección dice de qué fuente sale y qué evidencia la respalda, y lleva fecha y versión.

### 2.3 Modelo de dominio

El modelo del dominio del dossier es el **vigente**: el lenguaje, las reglas, los agregados y las clases que el sistema implementa hoy. Si el código agregó algo que el modelo no tiene (por ejemplo, los campos de auditoría), el modelo se actualiza; si el modelo tiene algo que el código no implementa, se marca como **diseñado, no construido**.

### 2.4 UML

Los diagramas UML del dossier se revisan con una pregunta por diagrama: ¿sigue siendo cierto? Un diagrama de secuencia que muestra una llamada que ya no existe confunde más que ayudar. Los diagramas que describen comportamiento futuro se conservan solo si están marcados como tales.

### 2.5 Patrones e integraciones

El catálogo de patrones y el de integraciones se integran en una sola sección, porque responden la misma pregunta: ¿con qué soluciones conocidas se construyó el sistema y cómo se conecta con otros? Cada patrón conserva su evidencia en el código; cada integración, su estado (construida o diseñada).

**Tabla 2. Tipos de inconsistencia**

| Tipo | Ejemplo | Resolución |
|---|---|---|
| Documento desactualizado | La vista de contenedores no muestra Redis | Actualizar el diagrama |
| Documentos contradictorios | Dos reglas distintas para anular | Decidir la vigente y corregir la otra |
| Diseño no construido | `Comprobante` aparece en clases, no en el código | Marcar como "diseñado, no construido" |
| Construido sin diseño | Auditoría en `Venta` sin estar en el modelo | Incorporar al modelo |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** consolidación guiada del diseño técnico de BomERP en un dossier (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un único documento que cualquier persona pueda leer para entender el sistema real.

**Orientaciones metodológicas:** el dossier se arma por incrementos: cada paso toma una sección, la contrasta con el sistema y registra lo que no coincide. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir el índice del dossier.
- **3.3** Actualizar la vista de contenedores.
- **3.4** Actualizar la vista de despliegue.
- **3.5** Actualizar el modelo del dominio y las clases.
- **3.6** Revisar los diagramas dinámicos.
- **3.7** Integrar patrones e integraciones.
- **3.8** Cerrar el registro de inconsistencias.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Reúne los documentos de `docs/` de S1 a S11 y abre el código de LP2 en su estado de S13 (o el repositorio del docente si no llevas LP2).

**Producto del paso:** un archivo nuevo `docs/dossier-tecnico.md`.

### 3.2 Definir el índice del dossier

**Tabla 3. Índice del dossier técnico**

| Sección | Contenido | Fuente |
|---|---|---|
| 1. Visión | Dominio, stakeholders, atributos de calidad y restricciones | S1 |
| 2. Arquitectura | Estilo, vistas C4 y vista de despliegue | S2, S4 y esta sesión |
| 3. Principios de diseño | SOLID aplicado y evaluación del diseño | S3 |
| 4. Modelo del dominio | Glosario, reglas, agregados, clases y mapeo objeto-relacional | S6 a S8 |
| 5. Comportamiento | Diagramas de secuencia, actividades y estados | S9 |
| 6. Patrones e integraciones | Catálogo de patrones, mapa de integraciones y eventos | S10 y S11 |
| 7. Decisiones | Registro de ADR | S1 a S11 (formalizado en S14) |
| 8. Trazabilidad | Matriz requerimiento-diseño-código | S14 |
| Anexo | Registro de inconsistencias | Esta sesión |

**Producto del paso:** el índice en el dossier, con la versión y la fecha en el encabezado.

### 3.3 Actualizar la vista de contenedores

**Pregunta:** ¿qué contenedores tiene hoy BomERP que la vista de S2 no muestra?

**Figura 3. Vista de contenedores vigente**

```mermaid
flowchart TB
    U["Vendedor, supervisor, administrador"] --> SPA["SPA Angular"]
    SPA -->|"HTTPS, JSON con token"| API["Backend Spring Boot (monolito modular: catalogo, ventas)"]
    SPA -->|"Login con PKCE"| KC["Keycloak"]
    API -->|"Valida tokens"| KC
    API -->|"JDBC como BOMERP_APP"| ORA[("Oracle: BOM_CATALOGO, BOM_VENTAS")]
    API -->|"Caché de categorías"| RD[("Redis")]
    KC --> KDB[("PostgreSQL de Keycloak")]
```

**Producto del paso:** la vista actualizada y dos filas en el registro de inconsistencias (Redis y la base de Keycloak, si no estaban).

### 3.4 Actualizar la vista de despliegue

**Tabla 4. Vista de despliegue de producción**

| Contenedor | Imagen | Puerto público | Depende de |
|---|---|---|---|
| `bomerp-frontend-prod` | Nginx con la SPA compilada | `4300` | — |
| `bomerp-backend-prod` | Imagen propia (JRE 21) | `48088` | Oracle, Redis, Keycloak |
| `bomerp-keycloak-prod` | Keycloak 26 | `48080` | Base de Keycloak |
| `bomerp-keycloak-db-prod` | PostgreSQL 17 | `45432` | — |
| `bomerp-oracle-prod` | Oracle Free 23 | `41521` | — |
| `bomerp-redis-prod` | Redis 7.4 | `46379` | — |

**Producto del paso:** la tabla y una frase sobre qué cambia entre DEV y producción (sufijos, puertos y secretos en `.env`).

### 3.5 Actualizar el modelo del dominio y las clases

**Pregunta:** ¿qué tiene hoy el código que el modelo no tiene, y al revés?

**Figura 4. `Venta` en el modelo vigente**

```mermaid
classDiagram
    direction TB
    class Venta {
        -Long id
        -LocalDateTime fecha
        -EstadoVenta estado
        -BigDecimal total
        -String creadoPor
        -String modificadoPor
        -LocalDateTime modificadoEn
        +agregarDetalle(DetalleVenta)
    }
    class DetalleVenta {
        -Long productoId
        -String nombreProducto
        -BigDecimal precioUnitario
        -int cantidad
        -BigDecimal subtotal
    }
    class EstadoVenta {
        <<enumeration>>
        REGISTRADA
        ANULADA
    }
    Venta "1" *-- "1..*" DetalleVenta
    Venta --> EstadoVenta
```

**Tabla 5. Diferencias entre modelo y código**

| Elemento | Modelo (S7) | Código (LP2) | Resolución |
|---|---|---|---|
| Auditoría en `Venta` | No estaba | `creadoPor`, `modificadoPor`, `modificadoEn` | Incorporar al modelo |
| Reglas de estado en `Venta` | Agregado rico (ADR-009) | Las reglas siguen en `VentaServiceImpl` | Marcar ADR-009 como aceptada, pendiente de implementar |
| `Comprobante`, `Boleta`, `Factura` | Diseñadas | No existen | Marcar como diseñado, no construido |

**Producto del paso:** la Figura 4 y la Tabla 5 con al menos tres diferencias resueltas.

**Error frecuente:** "corregir" el modelo copiando el código tal cual, incluidos los detalles técnicos (anotaciones, `id` de base de datos en todas partes). El modelo del dominio muestra lo que el negocio necesita; los detalles de persistencia viven en el mapeo objeto-relacional.

### 3.6 Revisar los diagramas dinámicos

**Tabla 6. Vigencia de los diagramas dinámicos**

| Diagrama (S9) | ¿Sigue siendo cierto? | Acción |
|---|---|---|
| Secuencia de registrar venta | Sí, más la auditoría al guardar | Agregar la nota de auditoría |
| Secuencia de anular venta | Sí; ahora `saveAndFlush` antes de responder | Actualizar el último mensaje |
| Estados de `Venta` | Sí | Ninguna |
| Interacción del login | Sí (PKCE) | Ninguna |

**Producto del paso:** la tabla y los diagramas actualizados en el dossier.

### 3.7 Integrar patrones e integraciones

**Tabla 7. Patrones e integraciones consolidados**

| Solución | Tipo | Estado | Evidencia |
|---|---|---|---|
| Controller, Service Layer, Repository, DTO, Mapper | Patrón de diseño | Construido | Clases de `catalogo` y `ventas` |
| Paginación con contrato `Pagina` | Patrón de API | Construido | `GET /api/v1/ventas/buscar` |
| Cache-Aside con invalidación | Patrón de rendimiento | Construido | `@Cacheable` y `@CacheEvict` en categorías |
| Keycloak con OIDC y PKCE | Integración síncrona | Construida | `SecurityConfig`, `AuthService` |
| Eventos con *Outbox* | Integración asíncrona | Diseñada | ADR-010 |
| Facturación detrás de ACL | API externa | Diseñada | ADR-011 |

**Producto del paso:** una sola tabla que reemplaza los catálogos separados de S10 y S11.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega al dossier una vista C3 del módulo `ventas` con sus componentes vigentes.
2. Escribe un glosario de siglas del dossier (OIDC, PKCE, ACL, ETag, DTO).
3. Propón un criterio para decidir cuándo un diagrama se elimina del dossier en lugar de actualizarse.

### 3.8 Cerrar el registro de inconsistencias

**Tabla 8. Registro de inconsistencias**

| N.º | Documento | Inconsistencia | Tipo | Resolución |
|---|---|---|---|---|
| 1 | `vistas-c4.md` | Sin Redis ni base de Keycloak | Desactualizado | Figura 3 |
| 2 | `diagrama-clases.md` | `Venta` sin auditoría | Construido sin diseño | Figura 4 |
| 3 | `patrones.md` | `Venta` como agregado rico | Diseño no construido | Marcado como pendiente |
| 4 | `arquitectura-inicial.md` | Auditabilidad esperada con un trigger | Contradicción con LP2 S14 | Se decide en S14 con una ADR |

**Producto del paso:** el registro con al menos cuatro filas, todas con resolución.

### 3.9 Documentar y subir el avance

Arma `docs/dossier-tecnico.md` con las secciones de la Tabla 3; en cada una, incorpora el contenido vigente de su documento de origen y las actualizaciones de esta sesión.

```powershell
git add .
git commit -m "S13: dossier tecnico consolidado y registro de inconsistencias"
git tag s13
git push origin main --tags
```

**Producto del paso:** dossier publicado con la etiqueta `s13`.

**Evidencia de aprendizaje:** índice del dossier, vistas de contenedores y despliegue vigentes, modelo y diagramas contrastados con el código, patrones e integraciones consolidados y el registro de inconsistencias resuelto.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Consolida el diseño técnico de **tu proyecto** en un dossier.

1. Define el índice con la fuente de cada sección.
2. Actualiza las vistas de contenedores y de despliegue al sistema real.
3. Contrasta el modelo del dominio y las clases con el código y resuelve las diferencias.
4. Revisa la vigencia de cada diagrama dinámico.
5. Consolida patrones e integraciones y cierra el registro de inconsistencias.

### 4.2 Propósito

Demostrar que puedes entregar un diseño técnico único y vigente de tu sistema, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S13_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas del dossier, de los diagramas actualizados y del código que los respalda, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** la inconsistencia más importante que encontraste y cómo la resolviste.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué parte de tu documentación había dejado de describir tu sistema y desde cuándo? ¿Cómo evitarías que vuelva a pasar?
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
- El dossier tiene un índice con la fuente de cada sección, versión y fecha.
- Las vistas de contenedores y de despliegue coinciden con el sistema que corre.
- El modelo del dominio está contrastado con el código, con las diferencias resueltas.
- Cada diagrama dinámico tiene su vigencia revisada.
- El registro de inconsistencias tiene al menos cuatro filas resueltas.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un documento desactualizado y un diseño no construido?
2. ¿Qué contenedores agregó el sistema desde S2 y por qué?
3. ¿Por qué el modelo del dominio no copia las anotaciones del código?
4. ¿Qué inconsistencia de tu dossier quedó para decidirse con una ADR?

### 4.6 Rúbrica de evaluación

**Tabla 9. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Consolidación de arquitectura* | 25 | Índice con fuentes y vistas de contenedores y despliegue vigentes. | Vistas vigentes sin índice completo. | Documentos reunidos sin actualizar. | Sin dossier. | |
| 2. Modelo de dominio* | 25 | Modelo contrastado con el código y diferencias resueltas. | Diferencias identificadas sin resolver. | Modelo copiado sin contrastar. | Sin modelo. | |
| 3. UML* | 25 | Vigencia de cada diagrama revisada y diagramas actualizados. | Revisión sin actualizar. | Diagramas sin revisar. | Sin diagramas. | |
| 4. Patrones, integraciones e inconsistencias* | 25 | Catálogo consolidado con estado y registro de inconsistencias resuelto. | Catálogo sin registro completo. | Catálogos separados. | Sin catálogo. | |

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

**Resumen breve:** reuniste doce semanas de diseño en un solo documento, lo contrastaste con el sistema real y dejaste registrado qué corregiste y por qué.

**Dinámica participativa:** cada equipo muestra la inconsistencia más sorprendente de su registro.

**Metacognición:** ¿qué documento tuyo creías vigente y no lo era?

**Proyección:** en S14 formalizarás las decisiones con ADR, escenarios de atributos de calidad y la matriz de trazabilidad.

## Bibliografía

- Brown, S. (s. f.). *The C4 model for visualising software architecture*. https://c4model.com
- Clements, P., Bachmann, F., Bass, L., Garlan, D., Ivers, J., Little, R., Merson, P., Nord, R., & Stafford, J. (2010). *Documenting software architectures: Views and beyond* (2.ª ed.). Addison-Wesley.
- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
