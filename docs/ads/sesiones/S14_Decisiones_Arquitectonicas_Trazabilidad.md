# S14 - Decisiones arquitectónicas y trazabilidad

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un sistema es el resultado de cientos de decisiones, y casi todas se toman con prisa y se olvidan. Meses después, alguien quiere cambiar una pieza y no sabe si fue una elección pensada o un accidente; o un auditor pregunta qué parte del sistema cumple un requerimiento y nadie puede señalarla. Registrar las decisiones con su contexto y sus alternativas, medir las cualidades que se prometieron y conectar cada requerimiento con el diseño y el código que lo cumplen convierte la documentación en una herramienta. En esta sesión elaboras las ADR formales y la matriz de trazabilidad técnica del proyecto.

### 1.2 Índice

1. ADRs.
2. Atributos de calidad.
3. Justificación técnica de decisiones.
4. Trazabilidad entre requerimientos, arquitectura y diseño.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Elaborar** ADR formales y escenarios de atributos de calidad, y **construir** la matriz de trazabilidad técnica que conecta requerimientos, arquitectura, diseño, código y evidencia.

### 1.4 Producto de sesión

Sección "Decisiones y trazabilidad" del `dossier-tecnico.md` con la plantilla de ADR, tres ADR formales (monolito modular, caché con Redis y auditoría de ventas en la aplicación), el registro consolidado de ADR-001 a ADR-014 con su estado, cinco escenarios de atributos de calidad con su medida y evidencia, y la matriz de trazabilidad de requerimiento a prueba.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el dossier de S13 y los atributos de calidad de S1. Leer el caso de 1.6. | Guías de S1, S4 y S13, y esta guía. |
| Clase presencial | Las decisiones y la matriz se construyen por incrementos: el docente formaliza en vivo una ADR y una fila de la matriz, y cada estudiante completa las demás. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de las ADR formales y de la matriz de trazabilidad. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la decisión que nadie recordaba haber tomado

Un equipo heredó un sistema que guardaba en caché la lista de productos. Un nuevo desarrollador, molesto porque los precios tardaban en actualizarse, quitó la caché. La base colapsó en la primera campaña de ventas: la caché existía porque, dos años antes, alguien midió que esa consulta era la más frecuente del sistema. Nadie lo había escrito.

**Activación de conocimientos previos**

En S4 registraste ADR-007 en una fila de tabla: ¿qué alternativas descartaste y dónde quedó escrito por qué?

**Comprensión**

¿Qué tendría que haber quedado escrito sobre la caché del caso para que el nuevo desarrollador tomara una mejor decisión?

### 1.7 Ubicación en el curso

- Unidad: U3 - Proyecto de Diseño Técnico Profesional.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Diseño Técnico Profesional Documentado.
- Avance del producto en esta sesión: decisiones formalizadas y matriz de trazabilidad técnica.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Integración del diseño técnico"] --> B["S14: Decisiones arquitectónicas y trazabilidad"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Cadena de trazabilidad de BomERP**

```mermaid
flowchart TB
    REQ["Requerimiento o regla (RN-03: no vender sin stock)"] --> QA["Atributo de calidad (integridad)"]
    QA --> ADR["Decisión (ADR-007: monolito modular, una transacción)"]
    ADR --> DIS["Diseño (secuencia de registrar venta, S9)"]
    DIS --> COD["Código y base (VentaServiceImpl.registrar, CK_PRODUCTO_STOCK)"]
    COD --> EVI["Evidencia (FlujoVentaE2ETest: rechazo sin stock)"]
```

Lectura del diagrama: cada requerimiento debe poder seguirse hasta la prueba que demuestra que se cumple, pasando por la cualidad que protege, la decisión que la hizo posible, el diseño que la describe y el código que la implementa. Si una cadena se corta, falta algo: una decisión sin justificar, un diseño sin construir o un requerimiento sin prueba.

### 2.2 ADRs

Una **ADR** (Architecture Decision Record) registra una decisión arquitectónica importante en un documento corto y permanente. Su forma más usada tiene **título**, **estado** (propuesta, aceptada, reemplazada), **contexto**, **decisión**, **alternativas consideradas** y **consecuencias**. Una ADR no se borra: si la decisión cambia, se escribe otra que la **reemplaza**.

*Nota.* Adaptado de *Documenting architecture decisions*, por M. Nygard, 2011, Cognitect.

### 2.3 Atributos de calidad

Un atributo de calidad se vuelve verificable cuando se escribe como **escenario**: una **fuente** produce un **estímulo** sobre un **artefacto**, en un **entorno**, y el sistema da una **respuesta** con una **medida** comprobable.

**Tabla 2. Partes de un escenario de calidad**

| Parte | Ejemplo |
|---|---|
| Fuente | Un vendedor |
| Estímulo | Registra una venta con más unidades que el stock |
| Artefacto | Módulos `ventas` y `catalogo` |
| Entorno | Operación normal, con otras ventas en curso |
| Respuesta | Rechaza la venta sin modificar ningún stock |
| Medida | 0 ventas con stock negativo; respuesta `409` |

*Nota.* Adaptado de *Software architecture in practice* (4.ª ed.), por L. Bass, P. Clements y R. Kazman, 2021, Addison-Wesley.

### 2.4 Justificación técnica de decisiones

Una decisión está **justificada** cuando nombra el atributo de calidad que protege, compara al menos una alternativa y acepta sus consecuencias, incluidas las negativas. "Porque es la mejor práctica" no es una justificación: no dice frente a qué alternativa ni a qué costo.

### 2.5 Trazabilidad entre requerimientos, arquitectura y diseño

La **trazabilidad** es la capacidad de seguir un requerimiento a través de los artefactos que lo cumplen. Una **matriz de trazabilidad** lo hace explícito: cada fila es un requerimiento y cada columna un eslabón de la cadena. Sirve en dos direcciones: hacia adelante (¿dónde se cumple este requerimiento?) y hacia atrás (¿por qué existe esta clase?).

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** elaboración guiada de las ADR formales y de la matriz de trazabilidad de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar escrito por qué el sistema es como es y demostrar dónde se cumple cada requerimiento.

**Orientaciones metodológicas:** las decisiones y la matriz se arman por incrementos: cada paso formaliza una decisión o completa una columna. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Adoptar la plantilla de ADR.
- **3.3** Formalizar la decisión del estilo arquitectónico.
- **3.4** Registrar la decisión sobre la caché.
- **3.5** Resolver la decisión sobre la auditoría.
- **3.6** Consolidar el registro de ADR.
- **3.7** Escribir los escenarios de atributos de calidad.
- **3.8** Construir la matriz de trazabilidad.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Abre el dossier de S13, en especial su registro de inconsistencias (la fila 4 queda para hoy), y la Tabla 4 de S1 con los atributos priorizados.

**Producto del paso:** la sección 7 del dossier lista para recibir las ADR.

### 3.2 Adoptar la plantilla de ADR

**Figura 3. Plantilla de ADR**

```text
# ADR-NNN: Título corto en forma de decisión

Estado: Propuesta | Aceptada | Reemplazada por ADR-MMM
Fecha: AAAA-MM-DD

## Contexto
Qué problema o fuerza obliga a decidir. Qué atributo de calidad está en juego.

## Decisión
Qué se decide, en una o dos frases.

## Alternativas consideradas
- Alternativa A: por qué no.
- Alternativa B: por qué no.

## Consecuencias
Positivas, negativas y qué habría que vigilar.
```

**Producto del paso:** la plantilla en el dossier y la carpeta `docs/adr/`, con un archivo por ADR formal.

### 3.3 Formalizar la decisión del estilo arquitectónico

**`docs/adr/ADR-007-monolito-modular.md`**

```text
# ADR-007: Monolito modular stateless con módulos verificados

Estado: Aceptada
Fecha: (la de S4)

## Contexto
La venta y el stock deben cambiar juntos (integridad, atributo 1 de S1).
El equipo es pequeño y el ciclo dura 16 semanas (restricciones de S1).

## Decisión
Un solo backend desplegable, dividido en los módulos catalogo y ventas,
con límites verificados por Spring Modulith y sin estado en memoria.

## Alternativas consideradas
- Microservicios: la venta y el stock quedarían en bases distintas y
  exigirían consistencia eventual; puntaje ponderado menor (S4).
- Hexagonal en todo el sistema: buen aislamiento, costo de estructura
  mayor que su beneficio hoy (ADR-008).

## Consecuencias
+ Una transacción local protege RN-03 y RN-04.
+ Un solo artefacto que construir y desplegar (S13 de LP2).
- Todo escala junto; un módulo muy cargado obliga a escalar el sistema.
Vigilar: si un módulo necesita escalar o desplegarse aparte, revisar
las condiciones de separación de S4.
```

**Producto del paso:** ADR-007 completa, con al menos dos alternativas y una consecuencia negativa.

### 3.4 Registrar la decisión sobre la caché

**Pregunta:** LP2 S13 agregó Redis para las categorías. ¿Dónde quedó escrito por qué, para que nadie lo quite como en el caso de 1.6?

**`docs/adr/ADR-013-cache-categorias.md`**

```text
# ADR-013: Caché de categorías en Redis con invalidación al escribir

Estado: Aceptada
Fecha: (la de S13 de LP2)

## Contexto
La lista de categorías se pide en cada pantalla de catálogo y de venta
y cambia muy pocas veces (rendimiento, atributo 3 de S1).

## Decisión
Guardar la lista en Redis con vigencia de 10 minutos, invalidarla en
cada alta, cambio o baja, y validar la copia del navegador con ETag.

## Alternativas consideradas
- Sin caché: cada pantalla consulta Oracle; aceptable con poco tráfico.
- Caché en memoria del backend: se desincroniza si hay varias copias
  del backend (ADR-007: stateless).
- Caché de productos: descartada; el stock cambia con cada venta.

## Consecuencias
+ Menos consultas repetidas a Oracle.
- Un servicio más que operar; si Redis cae, la salud del backend
  aparece como DOWN.
Vigilar: no cachear datos que cambien con cada transacción.
```

**Producto del paso:** ADR-013 completa.

### 3.5 Resolver la decisión sobre la auditoría

**Pregunta:** en S1 se esperaba la auditabilidad con un trigger en la base; en LP2 S14 se resolvió con auditoría JPA. ¿Cuál es la vigente?

**`docs/adr/ADR-014-auditoria-ventas.md`**

```text
# ADR-014: La auditoría de ventas registra el usuario del token en la aplicación

Estado: Aceptada
Fecha: (la de S14 de LP2)

## Contexto
Debe saberse quién registró y quién anuló cada venta (auditabilidad,
atributo 2 de S1). El backend se conecta a Oracle siempre como
BOMERP_APP: la base no conoce al usuario real.

## Decisión
La aplicación llena CREADO_POR y MODIFICADO_POR con el usuario del
token (Spring Data JPA Auditing). La auditoría unificada de Oracle
(BD2 S9) sigue registrando las operaciones de cada cuenta de base.

## Alternativas consideradas
- Solo un trigger en la base: registraría BOMERP_APP en todas las
  ventas, no a la persona.
- Pasar el usuario a la sesión de Oracle en cada petición: posible,
  pero acopla cada consulta a un detalle de la base.

## Consecuencias
+ Se sabe qué persona hizo cada cambio, visible en la SPA.
- Un cambio hecho directamente en la base no queda firmado por una
  persona; lo cubre la auditoría de Oracle.
```

**Producto del paso:** ADR-014 completa y la fila 4 del registro de inconsistencias de S13 marcada como resuelta.

**Error frecuente:** escribir una ADR nueva que contradice una anterior sin cambiar el estado de la anterior. Si una decisión reemplaza a otra, la anterior pasa a "Reemplazada por ADR-NNN".

### 3.6 Consolidar el registro de ADR

**Tabla 3. Registro de decisiones de BomERP**

| ADR | Decisión | Atributo de calidad | Estado |
|---|---|---|---|
| ADR-001 | Un solo proyecto de backend | Mantenibilidad | Aceptada |
| ADR-002 | Módulos verificados con una herramienta | Mantenibilidad | Aceptada |
| ADR-003 | Autenticación en la Unidad II | Seguridad | Aceptada (cumplida en LP2 S10 y S11) |
| ADR-004 | `ventas` usa `catalogo` solo por `ProductoService` | Integridad | Aceptada |
| ADR-005 | Notificación detrás de `Notificador` | Mantenibilidad | Aceptada, no construida |
| ADR-006 | Descuentos con `ReglaDescuento` al segundo caso | Mantenibilidad | Propuesta |
| ADR-007 | Monolito modular stateless | Integridad | Aceptada (formal) |
| ADR-008 | Hexagonal como alternativa para `ventas` | Mantenibilidad | Propuesta |
| ADR-009 | `Venta` como agregado con comportamiento | Integridad | Aceptada, pendiente de implementar |
| ADR-010 | Eventos con *Outbox* sin intermediario | Disponibilidad | Aceptada, no construida |
| ADR-011 | Facturación asíncrona detrás de ACL | Disponibilidad | Aceptada, no construida |
| ADR-012 | La IA solo sugiere | Seguridad | Aceptada, no construida |
| ADR-013 | Caché de categorías en Redis | Rendimiento | Aceptada (formal) |
| ADR-014 | Auditoría de ventas en la aplicación | Auditabilidad | Aceptada (formal) |

**Producto del paso:** el registro completo con el estado real de cada decisión.

### 3.7 Escribir los escenarios de atributos de calidad

**Tabla 4. Escenarios de calidad de BomERP**

| Atributo | Estímulo y entorno | Respuesta | Medida | Evidencia |
|---|---|---|---|---|
| Integridad | Venta con más unidades que el stock, operación normal | Rechazo sin cambios | `409`; stock igual antes y después | `FlujoVentaE2ETest` (LP2 S14) |
| Auditabilidad | Un supervisor anula una venta | Queda quién y cuándo | `MODIFICADO_POR` = usuario del token | `FlujoVentaE2ETest`; detalle en la SPA |
| Rendimiento | Consulta de ventas con 100 000 registros | Solo una página | Respuesta de 20 filas; tamaño máximo 100 | Medición de LP2 S14, Tabla 4 |
| Seguridad | Un vendedor intenta anular | Acceso denegado | `403` | `SeguridadTest` (LP2 S10) |
| Mantenibilidad | Un módulo usa una clase interna de otro | La construcción falla | `ModularityTests` en rojo | `ModularityTests` (LP2 S1) |

**Producto del paso:** cinco escenarios, uno por atributo priorizado en S1, cada uno con su medida y su evidencia.

**Error frecuente:** escribir medidas que no se pueden comprobar, como "el sistema debe ser rápido". Una medida tiene un número o una condición verificable y una evidencia que alguien puede volver a ejecutar.

### 3.8 Construir la matriz de trazabilidad

**Tabla 5. Matriz de trazabilidad técnica**

| Requerimiento | Atributo | Decisión | Diseño | Código y base | Evidencia |
|---|---|---|---|---|---|
| RN-03 No vender sin stock | Integridad | ADR-004, ADR-007 | Secuencia de registrar venta (S9) | `ProductoService.descontarStock`; `CK_PRODUCTO_STOCK` | `FlujoVentaE2ETest` |
| RN-04 Total = suma de subtotales | Integridad | ADR-009 | Clase `Venta` (S7) | `VentaServiceImpl.registrar`; `CK_VENTA_TOTAL` | Ninguna: `VentaControllerTest` simula el servicio |
| RN-05 No anular dos veces | Integridad | ADR-009 | Estados de `Venta` (S9) | `VentaServiceImpl.anular` | `FlujoVentaE2ETest` (segundo `409`) |
| Saber quién anuló | Auditabilidad | ADR-014 | `Venta` con auditoría (S13) | `AuditoriaConfig`; `MODIFICADO_POR` | `FlujoVentaE2ETest` |
| Solo supervisores anulan | Seguridad | ADR-003 | Interacción del login (S9) | `SecurityConfig` | `SeguridadTest` |
| Consultar ventas con volumen | Rendimiento | ADR-013 y paginación | Contrato `Pagina` (S13) | `VentaRepository.buscar`; `IX_VENTAS_ESTADO_FECHA` | `laBusquedaDeVentasEstaPaginada` |

Lee la matriz en las dos direcciones: hacia adelante, cada regla debería llegar a una prueba; hacia atrás, `AuditoriaConfig` existe por la necesidad de saber quién anuló. La fila de RN-04 muestra una cadena incompleta: el cálculo del total no tiene una prueba que lo verifique, porque `VentaControllerTest` reemplaza el servicio por un simulado.

**Producto del paso:** la matriz con al menos seis filas completas y una frase sobre la cadena que encontraste incompleta.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Formaliza ADR-010 con la plantilla e indica qué condición la haría pasar a "Reemplazada".
2. Agrega a la matriz una regla sin prueba y propón la prueba que falta.
3. Escribe el escenario de disponibilidad de la facturación electrónica de S11.

### 3.9 Documentar y subir el avance

Incorpora al dossier las secciones 7 (Tablas 3 y 4, con enlaces a `docs/adr/`) y 8 (Tabla 5).

```powershell
git add .
git commit -m "S14: ADR formales, escenarios de calidad y matriz de trazabilidad"
git tag s14
git push origin main --tags
```

**Producto del paso:** dossier completo con la etiqueta `s14`.

**Evidencia de aprendizaje:** plantilla de ADR, tres ADR formales, registro consolidado con estados reales, escenarios de calidad medibles y la matriz de trazabilidad de requerimiento a prueba.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Formaliza las decisiones y la trazabilidad de **tu proyecto**.

1. Adopta la plantilla y formaliza tres ADR, al menos una que resuelva una inconsistencia de tu dossier.
2. Consolida el registro de todas tus ADR con su estado real.
3. Escribe un escenario medible por cada atributo de calidad priorizado.
4. Construye la matriz de trazabilidad con al menos seis requerimientos.
5. Identifica una cadena incompleta y propón cómo cerrarla.

### 4.2 Propósito

Demostrar que puedes justificar las decisiones de tu sistema y probar dónde se cumple cada requerimiento, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S14_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las ADR, los escenarios y la matriz, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una cadena de trazabilidad incompleta que encontraste y cómo la cerrarías.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué decisión de tu proyecto habría sido revertida por error si no estuviera escrita? ¿Qué requerimiento no tenía ninguna prueba?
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
- Hay tres ADR formales con contexto, alternativas y consecuencias negativas.
- El registro de ADR muestra el estado real de cada decisión.
- Cada atributo priorizado tiene un escenario con medida comprobable y evidencia.
- La matriz tiene al menos seis requerimientos trazados hasta una evidencia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia una ADR de una fila en una tabla de decisiones?
2. ¿Por qué la auditoría de ventas no podía resolverse solo con un trigger?
3. ¿Qué medida comprobable tiene tu escenario de rendimiento?
4. Elige una clase de tu código: ¿qué requerimiento la justifica, según tu matriz?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. ADRs* | 25 | Tres ADR formales completas y registro con estados reales. | ADR formales sin registro actualizado. | ADR sin alternativas o sin consecuencias. | Sin ADR. | |
| 2. Atributos de calidad* | 25 | Escenarios completos con medida comprobable y evidencia ejecutable. | Escenarios sin evidencia. | Atributos sin escenario. | Sin atributos. | |
| 3. Justificación técnica de decisiones* | 25 | Cada decisión nombra su atributo, compara alternativas y acepta costos. | Justificación sin costos. | Justificación genérica. | Sin justificación. | |
| 4. Trazabilidad* | 25 | Seis o más requerimientos trazados hasta la evidencia, leídos en ambos sentidos. | Matriz incompleta en algún eslabón. | Matriz sin evidencia. | Sin matriz. | |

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

**Resumen breve:** escribiste las decisiones con sus alternativas y costos, convertiste los atributos de calidad en escenarios medibles y conectaste cada requerimiento con la prueba que demuestra que se cumple.

**Dinámica participativa:** cada equipo lee una ADR y el grupo identifica la consecuencia negativa que aceptó.

**Metacognición:** ¿qué decisión de tu proyecto descubriste que nunca había sido una decisión, sino un accidente?

**Proyección:** en S15 presentarás y sustentarás el Diseño Técnico Profesional Documentado.

## Bibliografía

- Bass, L., Clements, P., & Kazman, R. (2021). *Software architecture in practice* (4.ª ed.). Addison-Wesley.
- Nygard, M. (2011). *Documenting architecture decisions*. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- ISO/IEC/IEEE. (2022). *ISO/IEC/IEEE 42010:2022 Software, systems and enterprise — Architecture description*.
