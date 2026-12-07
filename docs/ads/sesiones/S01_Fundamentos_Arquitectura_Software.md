# S1 - Fundamentos de arquitectura de software

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

La arquitectura de un sistema decide qué tan bien resiste el crecimiento y el paso del tiempo. A diferencia de BD2, que se ocupa de la base de datos, y de LP2, que construye una porción del backend, ADS mira el sistema completo. En esta sesión identificas los stakeholders y las cualidades que el sistema debe cumplir, y defines una primera visión arquitectónica.

### 1.2 Índice

1. Rol de la arquitectura de software.
2. Stakeholders técnicos y de negocio.
3. Atributos de calidad.
4. Relación entre arquitectura y requerimientos.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Identificar y definir** los stakeholders, los atributos de calidad y las decisiones iniciales de un sistema, explicando cómo la arquitectura orienta la base Oracle, el backend y la futura SPA.

### 1.4 Producto de sesión

Ficha arquitectónica inicial del sistema: dominio, stakeholders, atributos de calidad priorizados, restricciones, estilo elegido, esquema inicial, ADRs y matriz de integración.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Leer el sílabo de la Unidad I y el caso de 1.6. Pensar en el dominio de tu proyecto. | Sílabo del curso y esta guía. |
| Clase presencial | La ficha se arma por incrementos: el docente construye en vivo las tablas del caso y cada estudiante las replica y las completa. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de la ficha inicial. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el sistema que se eligió por moda

Un equipo decidió construir su sistema con microservicios porque estaban de moda. A las seis semanas gastaba más tiempo coordinando servicios que construyendo funciones, y nadie podía explicar qué problema resolvía esa decisión. Otro equipo anotó primero quién usaba el sistema y qué cualidades importaban, y recién después eligió.

**Preguntas de análisis**

**Activación de conocimientos previos**

1. ¿Qué partes tendrá un sistema empresarial?
2. ¿Qué decisiones debe tomar ADS antes de que LP2 implemente la API?

**Comprensión**

1. ¿Qué usuarios o áreas se ven afectados por el sistema?
2. ¿Qué atributos de calidad serían críticos y por qué?

### 1.7 Ubicación en el curso

- Unidad: U1 - Arquitectura y Diseño Estructural.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.
- Avance del producto en esta sesión: visión inicial, stakeholders, atributos de calidad y decisiones base.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Fundamentos"] --> B["S2: Modelo C4"] --> C["S3: Diseño estructural y SOLID"] --> D["S4: Arquitecturas modernas"] --> E["S5: Evaluación U1"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. De los problemas a las decisiones**

```mermaid
flowchart TB
    A["Problema del negocio"] --> B["Stakeholders"]
    B --> C["Atributos de calidad"]
    C --> D["Restricciones"]
    D --> E["Decisiones arquitectónicas"]
```

Lectura del diagrama: la arquitectura no empieza dibujando cajas, sino entendiendo el problema, quién lo vive y qué cualidades importan. De ahí salen las restricciones y, al final, las decisiones. Sin ese orden, una "decisión" es solo una preferencia sin respaldo.

### 2.2 Rol de la arquitectura de software

La **arquitectura de software** reúne las decisiones importantes de un sistema: componentes, responsabilidades, relaciones, restricciones y atributos de calidad. No es un dibujo: es lo que permite construir una solución coherente sea cual sea el número de piezas. Una arquitectura sin justificación acumula **deuda técnica**: decisiones tomadas por comodidad hoy que cuestan más mañana.

En esta sesión no se construye el catálogo C4 completo. Se define la visión inicial: stakeholders, atributos de calidad y primeras decisiones.

### 2.3 Stakeholders técnicos y de negocio

Un **stakeholder** es quien tiene interés en el sistema o se ve afectado por él. El de **negocio** vive el proceso (administrador, vendedor, auditor); el **técnico** lo construye o lo mantiene (DBA, desarrolladores). Condicionan decisiones distintas: el primero prioriza qué debe hacer el sistema; el segundo, cómo se sostiene en el tiempo.

### 2.4 Atributos de calidad y restricciones

Un **atributo de calidad** (seguridad, rendimiento, auditabilidad, mantenibilidad, disponibilidad) es una propiedad que debe **verificarse con evidencia**, no darse por supuesta. Una **restricción** es una condición que la arquitectura no puede violar: la tecnología ya elegida, el tiempo del ciclo, el tamaño del equipo. **Error frecuente:** declarar todos los atributos "importantes": se eligen de tres a cinco por unidad.

### 2.5 Relación entre arquitectura y requerimientos

Una **decisión arquitectónica** conecta un requerimiento con una elección técnica y su justificación. Una **vista** documenta esa decisión desde un ángulo: contexto, contenedores, componentes o código. El estándar ISO/IEC/IEEE 42010 (referencia opcional) formaliza cómo describir vistas y sus interesados.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** elaboración guiada de la primera visión arquitectónica de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener una ficha arquitectónica que justifique las decisiones de ADS, BD2 y LP2 en las sesiones siguientes.

**Orientaciones metodológicas:** la ficha se arma por incrementos: cada paso agrega una tabla, a partir de una pregunta. Cada paso indica su modo: **en vivo** (el docente construye la tabla y tú la construyes a la par) o **replica** (la completas tú con la guía). Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Definir el dominio y el proceso principal.
- **3.2** Identificar los stakeholders.
- **3.3** Priorizar los atributos de calidad.
- **3.4** Registrar las restricciones.
- **3.5** Elegir el estilo arquitectónico inicial.
- **3.6** Bosquejar la arquitectura.
- **3.7** Registrar las decisiones iniciales.
- **3.8** Trazar ADS con BD2 y LP2.
- **3.9** Documentar y subir el avance.

### 3.1 Definir el dominio y el proceso principal

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Pregunta:** ¿qué problema resuelve el sistema y para quién? Define también el nombre de tu proyecto (corto, en minúsculas): lo usarán los tres cursos.

**Tabla 2. Dominio técnico del proyecto BomERP**

| Elemento | Respuesta (BomERP) |
|---|---|
| Nombre del proyecto | `bomerp` |
| Dominio | Catálogo y ventas de un ERP comercial |
| Proceso principal | Venta de productos con control de stock |
| Entidad transaccional | `Venta` y `DetalleVenta` |
| Usuarios principales | Administrador de catálogo, vendedor, auditor |
| Sistema externo posible | Servicio de notificación por correo al confirmar una venta |

**Producto del paso:** la tabla completada para el dominio.

### 3.2 Identificar los stakeholders

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Pregunta:** ¿quiénes se ven afectados y qué esperan?

**Tabla 3. Mapa de stakeholders**

| Stakeholder | Tipo | Interés | Atributo asociado |
|---|---|---|---|
| Usuario administrativo | Negocio | Gestionar catálogo y ventas sin fricción | Usabilidad |
| Vendedor | Negocio | Que la venta y el stock queden consistentes | Integridad |
| Auditor | Negocio | Saber quién cambió el estado de una venta | Auditabilidad |
| DBA | Técnico | Esquema estable, auditable y con permisos mínimos | Seguridad |
| Desarrollador | Técnico | Contrato de API claro y mantenible | Mantenibilidad |

**Producto del paso:** al menos cinco stakeholders, con su atributo asociado.

### 3.3 Priorizar los atributos de calidad

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Pregunta:** ¿qué cualidades, si fallan, hacen fracasar el sistema, y cómo se comprobarían?

**Tabla 4. Atributos de calidad priorizados**

| Prioridad | Atributo | Por qué importa | Evidencia esperada |
|---|---|---|---|
| 1 | Integridad | El total de una venta y el stock no pueden quedar inconsistentes | Transacción en `Venta` y `DetalleVenta`; restricciones en Oracle |
| 2 | Auditabilidad | Debe quedar quién anuló una venta y cuándo | Trigger de auditoría en la base |
| 3 | Rendimiento | Las consultas de ventas por estado y fecha son frecuentes | Índice sobre estado y fecha |
| 4 | Mantenibilidad | El backend crecerá durante 16 semanas | Módulos con límites verificados |
| 5 | Seguridad | El acceso debe protegerse antes de producción | Autenticación y roles, previstos para U2 |

**Producto del paso:** tres a cinco atributos ordenados, cada uno con su evidencia.

### 3.4 Registrar las restricciones

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

**Pregunta:** ¿qué condiciones no puede violar la arquitectura?

**Tabla 5. Restricciones**

| Restricción | Origen |
|---|---|
| Base de datos Oracle | Definida por BD2 y compartida con LP2 |
| Un solo ejecutable de backend | Alcance de LP2 |
| Ciclo de 16 semanas, equipo pequeño | Calendario académico |
| El dominio continúa el del ciclo anterior | Continuidad del proyecto |

**Producto del paso:** al menos tres restricciones con su origen.

### 3.5 Elegir el estilo arquitectónico inicial

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Pregunta:** ¿qué estilo resuelve estos atributos con estas restricciones?

**Tabla 6. Evaluación de estilos arquitectónicos**

| Opción | ¿Aplica? | Justificación |
|---|---|---|
| Monolito modular | Sí | Un ejecutable, equipo pequeño y módulos por dominio con límites verificables |
| Arquitectura en capas | Sí, dentro de cada módulo | Separa controlador, servicio y repositorio |
| Arquitectura hexagonal | No por ahora | Agrega indirección que el alcance aún no necesita |
| Microservicios | No | Complejidad operativa que el equipo y el calendario no justifican; se estudian en otro curso |

**Producto del paso:** un estilo elegido frente a al menos una alternativa descartada, con su razón.

### 3.6 Bosquejar la arquitectura

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

**Figura 3. Primer esquema arquitectónico de BomERP**

```mermaid
flowchart TB
    U["Usuario"] --> SPA["Frontend SPA (desde U2)"]
    SPA --> API["Backend REST"]
    API --> DB[("Oracle")]
    API --> EXT["Servicio externo: notificación"]
```

El esquema es intencionalmente simple: el modelo C4 completo se construye en S2. Aquí solo se fija que hay un cliente, un backend único y una base Oracle.

**Producto del paso:** un diagrama coherente con el estilo elegido.

### 3.7 Registrar las decisiones iniciales

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

Una **ADR** (Architecture Decision Record) registra una decisión con su contexto y sus consecuencias.

**Tabla 7. Decisiones arquitectónicas iniciales**

| Código | Decisión | Justificación | Consecuencia |
|---|---|---|---|
| ADR-001 | Un solo proyecto de backend, sin proyectos separados por módulo | Menos fricción de construcción para un equipo pequeño | Un único artefacto desplegable |
| ADR-002 | Los módulos se verifican con una herramienta, no solo con un documento | Evita que los límites se erosionen | Una prueba falla si un módulo viola el límite de otro |
| ADR-003 | La autenticación se incorpora en la Unidad II | No hay recursos que proteger todavía | En U1 la API es abierta; no es el estado final |

**Producto del paso:** al menos tres decisiones con justificación y consecuencia.

### 3.8 Trazar ADS con BD2 y LP2

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

**Tabla 8. Matriz de integración ADS, BD2 y LP2**

| Decisión ADS | Evidencia esperada en BD2 | Evidencia esperada en LP2 |
|---|---|---|
| Integridad | Restricciones `CHECK` y validación de stock | Transacción en `Venta` y `DetalleVenta` (S4) |
| Auditabilidad | Trigger de auditoría (S2) | Acción "anular venta" que dispara el cambio (S4) |
| Rendimiento | Índice por estado y fecha (S5) | Filtros de venta (S5) |
| Mantenibilidad | Esquemas con dueño funcional | `ModularityTests` en verde |
| Seguridad | Usuario técnico sin ser dueño de objetos | Endpoints protegidos en U2 |

**Producto del paso:** una fila por decisión, con su evidencia en cada curso.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Identifica un riesgo que el atributo con prioridad 1 introduce y propón cómo mitigarlo.
2. Escribe una cuarta ADR sobre dónde vive la regla de stock: ¿backend o base?
3. Agrega un stakeholder externo al cliente (por ejemplo, la SUNAT) y su atributo asociado.

### 3.9 Documentar y subir el avance

Guarda la ficha en `docs/` del repositorio como `arquitectura-inicial.md`, con las tablas y el diagrama de los pasos 3.1 a 3.8.

```powershell
git add .
git commit -m "S1: vision arquitectonica inicial"
git tag s01
git push origin main --tags
```

**Producto del paso:** ficha publicada con la etiqueta `s01`.

**Evidencia de aprendizaje:** dominio, stakeholders y atributos priorizados, restricciones, estilo elegido con su justificación, esquema inicial, decisiones registradas y matriz de integración.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Elabora la visión arquitectónica inicial de **tu proyecto**.

1. Define el nombre del proyecto y describe su dominio y proceso principal.
2. Identifica al menos cinco stakeholders.
3. Prioriza al menos cuatro atributos de calidad con su evidencia.
4. Registra las restricciones y elige un estilo frente a una alternativa descartada.
5. Elabora un diagrama inicial y registra tres decisiones.

### 4.2 Propósito

Demostrar que puedes reproducir el análisis hecho en clase sin acompañamiento, sobre tu propio proyecto.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S01_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas o fragmentos de la ficha con una breve explicación, organizados en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué una arquitectura debe justificar sus decisiones y no solo mostrar componentes?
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
- El nombre del proyecto aparece en la ficha y en el repositorio.
- Identifica dominio, proceso y al menos cinco stakeholders.
- Prioriza atributos de calidad con su evidencia.
- Presenta un diagrama inicial comprensible.
- Incluye decisiones justificadas con su consecuencia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué problema técnico atiende la arquitectura propuesta?
2. ¿Qué stakeholder condiciona más las decisiones?
3. ¿Qué atributo es más crítico y cómo se verificaría?
4. ¿Por qué elegiste ese estilo y qué alternativa descartaste?

### 4.6 Rúbrica de evaluación

**Tabla 9. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Dominio y stakeholders* | 25 | Define dominio, proceso y stakeholders con claridad y conexión con el proyecto real. | Define dominio y stakeholders principales, con detalles menores. | Dominio o stakeholders incompletos. | No define contexto. | |
| 2. Atributos de calidad y restricciones* | 25 | Prioriza atributos con evidencia verificable y declara restricciones con su origen. | Atributos relevantes con justificación parcial. | Lista atributos sin justificar. | No identifica atributos. | |
| 3. Decisiones arquitectónicas* | 25 | Registra decisiones con consecuencias y alternativas descartadas. | Decisiones comprensibles y justificadas. | Decisiones débiles o genéricas. | No presenta decisiones. | |
| 4. Diagrama arquitectónico inicial* | 25 | Diagrama claro, coherente con el dominio y con las decisiones. | Comprensible, con inconsistencias menores. | Incompleto o poco conectado. | No presenta diagrama. | |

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

**Resumen breve:** pasaste de no tener arquitectura declarada a tener dominio, stakeholders, atributos priorizados, un estilo justificado y decisiones registradas.

**Dinámica participativa:** en una ronda, cada estudiante comparte el atributo que priorizó y por qué.

**Metacognición:** ¿qué parte te costó más entender y cómo la resolviste?

**Proyección:** en S2 convertirás este mapa en vistas del modelo C4.

## Bibliografía

- Brown, S. (s. f.). *The C4 model for visualising software architecture*. https://c4model.com/
- International Organization for Standardization. (2022). *ISO/IEC/IEEE 42010:2022 Software, systems and enterprise: Architecture description*. https://www.iso.org/standard/74393.html
