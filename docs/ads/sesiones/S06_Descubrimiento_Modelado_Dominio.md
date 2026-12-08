# S6 - Descubrimiento y modelado del dominio

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un sistema puede estar bien construido y aun así resolver mal el negocio, porque los desarrolladores y los usuarios llaman de forma distinta a las mismas cosas. Antes de diseñar clases o tablas hay que entender el dominio: qué cosas existen, qué reglas las gobiernan, qué cambia junto y qué cambia por separado. En esta sesión descubres y modelas el dominio del sistema con las herramientas del diseño guiado por el dominio.

### 1.2 Índice

1. Identificación de entidades y reglas de negocio.
2. Agrupación funcional y delimitación de módulos.
3. Casos de uso relevantes.
4. Objetos de valor.
5. Diseño estratégico de DDD: lenguaje ubicuo y agregado como límite de consistencia.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Modelar** el dominio inicial de un sistema a partir de sus requerimientos y reglas de negocio, identificando entidades, objetos de valor, agregados, módulos y casos de uso con un lenguaje compartido.

### 1.4 Producto de sesión

Documento `modelo-dominio.md` con el glosario del lenguaje ubicuo, el catálogo de reglas de negocio, los eventos del dominio, las entidades y objetos de valor, los agregados con sus invariantes, el mapa de módulos y los casos de uso relevantes de BomERP.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Repasar el SRS (Software Requirements Specification) del ciclo 3 y la ficha de S1. Leer el caso de 1.6. | SRS del proyecto y esta guía. |
| Clase presencial | El modelo se arma por incrementos: el docente modela en vivo una parte del dominio y cada estudiante la replica y completa. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del glosario, de un agregado con sus invariantes y del mapa de módulos. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: tres nombres para la misma venta

En una empresa, los vendedores hablaban de "pedidos", contabilidad de "comprobantes" y los desarrolladores de "órdenes". Cuando el gerente pidió que "no se pueda anular un pedido entregado", cada área entendió algo distinto, el sistema implementó la regla sobre la tabla equivocada y durante un mes se anularon ventas ya facturadas.

**Activación de conocimientos previos**

En el ciclo 3 elaboraste el SRS del proyecto: ¿qué requerimiento te costó más entender porque el usuario lo explicaba con palabras distintas a las tuyas?

**Comprensión**

¿Qué tendría que haber existido para que las tres áreas y el sistema hablaran de lo mismo?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: modelo del dominio con lenguaje ubicuo, agregados y módulos.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del requerimiento al modelo del dominio**

```mermaid
flowchart TB
    REQ["Requerimientos y reglas del negocio"] --> LU["Lenguaje ubicuo: un nombre por concepto"]
    LU --> EV["Eventos: qué ocurre en el negocio"]
    EV --> ENT["Entidades y objetos de valor"]
    ENT --> AG["Agregados: qué debe ser consistente a la vez"]
    AG --> MOD["Módulos: qué cambia junto"]
    MOD --> CU["Casos de uso relevantes"]
```

Lectura del diagrama: el modelo no empieza en las tablas. Empieza acordando nombres, sigue con lo que ocurre en el negocio y de ahí salen las cosas, los grupos que deben mantenerse coherentes y los módulos. Las clases y las tablas se derivan de ese modelo en S7 y S8.

### 2.2 Identificación de entidades y reglas de negocio

Una **entidad** es un concepto del negocio con **identidad** propia que perdura en el tiempo: un producto sigue siendo el mismo aunque cambie su precio. Una **regla de negocio** es una condición que el negocio exige siempre, independiente de la tecnología: "no se vende más de lo que hay en stock".

### 2.3 Agrupación funcional y delimitación de módulos

Una **agrupación funcional** reúne entidades y reglas que cambian por las mismas razones y las usan las mismas personas. Cada grupo se convierte en un **módulo**: catálogo (qué se vende), ventas (qué se vendió). Los límites entre módulos se trazan donde las reglas dejan de compartirse.

### 2.4 Casos de uso relevantes

Un **caso de uso** describe una interacción completa de un actor con el sistema que le entrega un resultado de valor: "registrar una venta". Se modelan los **relevantes**: los que contienen las reglas críticas o los mayores riesgos, no todos los formularios.

### 2.5 Objetos de valor

Un **objeto de valor** (value object) es un concepto que se define por sus atributos, no por una identidad: dos montos de S/ 45.00 son el mismo valor. Son inmutables y concentran reglas pequeñas: un `Dinero` no puede ser negativo; una `Cantidad` debe ser mayor que cero.

### 2.6 Diseño estratégico de DDD: lenguaje ubicuo y agregado como límite de consistencia

El **lenguaje ubicuo** es el vocabulario que comparten expertos del negocio y desarrolladores, y que aparece igual en las conversaciones, los diagramas y el código. Un **agregado** es un grupo de entidades y objetos de valor que se modifica como una unidad: tiene una **raíz** por la que entra todo cambio y unas **invariantes** que deben cumplirse al terminar cada operación. El agregado define el **límite de consistencia**: dentro, todo se guarda en una sola transacción; entre agregados, se coordinan por identificador.

*Nota.* Adaptado de *Domain-driven design: Tackling complexity in the heart of software*, por E. Evans, 2003, Addison-Wesley.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** modelado guiado del dominio de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un modelo del dominio que guíe el diagrama de clases de S7 y la transformación a tablas de S8.

**Orientaciones metodológicas:** el modelo se arma por incrementos: cada paso agrega una tabla o un diagrama a partir de una pregunta. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Construir el glosario del lenguaje ubicuo.
- **3.3** Catalogar las reglas de negocio.
- **3.4** Descubrir los eventos del dominio.
- **3.5** Distinguir entidades y objetos de valor.
- **3.6** Definir los agregados y sus invariantes.
- **3.7** Delimitar los módulos.
- **3.8** Seleccionar los casos de uso relevantes.
- **3.9** Trazar el modelo con el código y la base.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano el SRS del ciclo 3, la Tabla 2 de S1 (dominio y proceso principal) y la vista C3 de S2.

**Producto del paso:** un archivo nuevo `docs/modelo-dominio.md`.

### 3.2 Construir el glosario del lenguaje ubicuo

**Pregunta:** ¿qué nombre único tiene cada concepto, y qué significa exactamente?

**Tabla 2. Glosario de BomERP**

| Término | Definición | No confundir con |
|---|---|---|
| Producto | Bien que la tienda vende, con precio y stock | Detalle de venta |
| Categoría | Clasificación de productos para buscarlos y reportarlos | — |
| Stock | Unidades de un producto disponibles para vender | Unidades vendidas |
| Venta | Operación por la que un cliente adquiere uno o más productos | Pedido, orden, comprobante |
| Detalle de venta | Línea de una venta: un producto, su cantidad y el precio cobrado | Producto |
| Anular | Dejar sin efecto una venta registrada, conservando su registro | Eliminar |

La columna **No confundir con** es la más útil: registra las palabras que el caso de 1.6 mezclaba. "Anular" y "eliminar" son acciones distintas en este negocio.

**Producto del paso:** al menos seis términos con definición y confusiones frecuentes.

**Error frecuente:** usar en el glosario nombres técnicos (`tabla_venta`, `VentaDTO`). El glosario habla el idioma del negocio; el código adopta ese idioma, no al revés.

### 3.3 Catalogar las reglas de negocio

**Pregunta:** ¿qué condiciones exige el negocio siempre, sin importar la pantalla o la tecnología?

**Tabla 3. Reglas de negocio**

| Código | Regla | Dónde se cumple hoy |
|---|---|---|
| RN-01 | El precio de un producto no es negativo | DTO (LP2 S2) y `CHECK` (BD2 S1) |
| RN-02 | Todo producto pertenece a una categoría | `@ManyToOne` y `NOT NULL` (LP2 S3) |
| RN-03 | No se vende más de lo que hay en stock | `descontarStock` (LP2 S4) |
| RN-04 | El total de la venta es la suma de sus subtotales | Servicio de ventas (LP2 S4) |
| RN-05 | Una venta anulada repone el stock y no se puede anular dos veces | `anular` (LP2 S4) |
| RN-06 | El precio no baja más del 50% en un solo ajuste | Trigger (BD2 S2) |
| RN-07 | Una venta tiene al menos un detalle | `@NotEmpty` (LP2 S4) |

**Producto del paso:** las reglas codificadas, cada una con el lugar donde se cumple.

### 3.4 Descubrir los eventos del dominio

**Pregunta:** ¿qué hechos ocurren en el negocio que a alguien le importa saber? Se escriben en pasado.

**Figura 3. Eventos del dominio en la línea de tiempo de una venta**

```mermaid
flowchart TB
    E1["ProductoRegistrado"] --> E2["PrecioAjustado"]
    E2 --> E3["VentaRegistrada"]
    E3 --> E4["StockDescontado"]
    E4 --> E5["VentaAnulada"]
    E5 --> E6["StockRepuesto"]
```

**Tabla 4. Eventos y a quién le importan**

| Evento | Lo provoca | Le importa a |
|---|---|---|
| `VentaRegistrada` | Vendedor | Inventario, notificación al cliente |
| `VentaAnulada` | Administrador | Auditor, inventario |
| `StockDescontado` | Registro de venta | Compras, para reponer |
| `PrecioAjustado` | Administrador de catálogo | Auditor |

**Producto del paso:** al menos cinco eventos en pasado, con quién los provoca y a quién le importan. En S11 se usarán para la integración.

### 3.5 Distinguir entidades y objetos de valor

**Pregunta:** ¿qué conceptos tienen identidad propia y cuáles se definen solo por sus valores?

**Tabla 5. Entidades y objetos de valor**

| Concepto | Tipo | Por qué |
|---|---|---|
| `Producto` | Entidad | Sigue siendo el mismo aunque cambie su precio |
| `Categoria` | Entidad | Se edita y se referencia por identidad |
| `Venta` | Entidad | Se consulta y se anula por su identidad |
| `DetalleVenta` | Entidad local de `Venta` | Solo existe dentro de su venta |
| `Dinero` (monto y moneda) | Objeto de valor | Dos montos iguales son intercambiables; no es negativo |
| `Cantidad` | Objeto de valor | Se define por su número; siempre mayor que cero |
| `RangoFechas` | Objeto de valor | Desde y hasta, con `hasta` no anterior a `desde` |

`RangoFechas` ya existe en el backend aunque no como clase: la validación "hasta no puede ser anterior a desde" de LP2 S5 es su invariante.

**Producto del paso:** la tabla con al menos tres objetos de valor y su regla.

### 3.6 Definir los agregados y sus invariantes

**Pregunta:** ¿qué debe ser consistente al mismo tiempo, en una sola transacción?

**Figura 4. Agregados de BomERP**

```mermaid
flowchart TB
    subgraph AGV["Agregado Venta (raíz: Venta)"]
        V["Venta: fecha, estado, total"]
        D["DetalleVenta: cantidad, precio cobrado, subtotal"]
        V --> D
    end
    subgraph AGP["Agregado Producto (raíz: Producto)"]
        P["Producto: nombre, precio, stock"]
    end
    subgraph AGC["Agregado Categoria (raíz: Categoria)"]
        C["Categoria: nombre"]
    end
    D -. "productoId (por identificador)" .-> P
    P -. "categoriaId" .-> C
```

**Tabla 6. Agregados e invariantes**

| Agregado | Raíz | Invariantes | Se referencia desde fuera por |
|---|---|---|---|
| Venta | `Venta` | RN-04, RN-05, RN-07: el total coincide con los detalles; tiene al menos uno | `idVenta` |
| Producto | `Producto` | RN-01, RN-03: precio no negativo; stock no negativo | `idProducto` |
| Categoria | `Categoria` | Nombre único | `idCategoria` |

`DetalleVenta` guarda `productoId` y no el objeto `Producto`: la venta y el producto son **agregados distintos** y se relacionan por identificador. Por eso, en LP2 S4, el detalle guardó una foto del nombre y el precio.

**Producto del paso:** los agregados con su raíz, sus invariantes y la forma en que se referencian.

**Error frecuente:** meter `Producto` dentro del agregado `Venta` "porque se venden juntos". Una venta no puede modificar el precio de un producto; si estuvieran en el mismo agregado, cada venta bloquearía el producto completo.

### 3.7 Delimitar los módulos

**Pregunta:** ¿qué agregados cambian por las mismas razones y para las mismas personas?

**Tabla 7. Mapa de módulos**

| Módulo | Agregados | Responsabilidad | Estado |
|---|---|---|---|
| `catalogo` | Producto, Categoria | Qué se vende, a qué precio y en qué categoría | Construido (LP2 U1) |
| `ventas` | Venta | Registrar, anular y consultar ventas | Construido (LP2 U1) |
| `seguridad` | Usuario, Rol | Quién accede y qué puede hacer | U2 (LP2 S10) |
| `inventario` | Movimiento de stock | Entradas y salidas con su motivo | Futuro, fuera de alcance |
| `compras` | Orden de compra | Reposición a proveedores | Futuro, fuera de alcance |

**Producto del paso:** el mapa de módulos con los que están dentro y fuera del alcance del ciclo.

### 3.8 Seleccionar los casos de uso relevantes

**Pregunta:** ¿qué interacciones concentran las reglas críticas?

**Tabla 8. Casos de uso relevantes**

| Caso de uso | Actor | Reglas | Por qué es relevante |
|---|---|---|---|
| CU-01 Registrar venta | Vendedor | RN-03, RN-04, RN-07 | Toca dos agregados y debe ser atómico |
| CU-02 Anular venta | Administrador | RN-05 | Revierte stock y queda auditado |
| CU-03 Ajustar precio | Administrador de catálogo | RN-01, RN-06 | Regla que la base hace cumplir |
| CU-04 Consultar reporte de ventas | Auditor | — | Consulta frecuente con impacto en rendimiento |

**Producto del paso:** tres a cinco casos de uso con su actor, sus reglas y su relevancia. En S9 se modelará su comportamiento.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega al glosario el término "cliente" y decide si es una entidad del alcance actual o futura.
2. Escribe la invariante del objeto de valor `Dinero` como una regla verificable.
3. Diseña el agregado `MovimientoInventario` del módulo futuro y sus invariantes.

### 3.9 Trazar el modelo con el código y la base

**Tabla 9. Del modelo del dominio al código y a la base**

| Elemento del modelo | Código LP2 | Base BD2 |
|---|---|---|
| Agregado Venta | Paquete `ventas.venta`, `Venta` con `agregarDetalle` | Esquema `BOM_VENTAS` |
| Agregado Producto | Paquete `catalogo.producto` | `BOM_CATALOGO.PRODUCTOS` |
| Referencia por identificador | `DetalleVenta.productoId` | Sin clave foránea entre esquemas |
| RN-03 | `ProductoService.descontarStock` | `CK_PRODUCTO_STOCK` |
| Término "anular" | `PATCH /ventas/{id}/anular` | Sin permiso `DELETE` para `BOMERP_APP` |

**Producto del paso:** la tabla con al menos cinco elementos trazados.

### 3.10 Documentar y subir el avance

Guarda en `docs/modelo-dominio.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S6: modelo del dominio con lenguaje ubicuo y agregados"
git tag s06
git push origin main --tags
```

**Producto del paso:** modelo publicado con la etiqueta `s06`.

**Evidencia de aprendizaje:** glosario, reglas, eventos, entidades y objetos de valor, agregados con invariantes, mapa de módulos, casos de uso y su trazabilidad con el código y la base.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Modela el dominio de **tu proyecto**.

1. Construye el glosario con al menos ocho términos y sus confusiones frecuentes.
2. Cataloga las reglas de negocio e indica dónde se cumple cada una.
3. Descubre los eventos del dominio y distingue entidades de objetos de valor.
4. Define los agregados con su raíz y sus invariantes.
5. Delimita los módulos y selecciona los casos de uso relevantes.

### 4.2 Propósito

Demostrar que puedes construir un modelo del dominio compartido con el negocio, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S06_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas del modelo con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un término que significaba cosas distintas para dos personas del equipo y cómo lo resolvieron.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué la venta y el producto son agregados distintos aunque se usen juntos? ¿Qué problema evita el lenguaje ubicuo?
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
- El glosario usa el idioma del negocio y registra confusiones frecuentes.
- Cada regla de negocio indica dónde se cumple o se cumplirá.
- Hay al menos un objeto de valor con su regla.
- Cada agregado tiene raíz e invariantes, y los agregados se referencian por identificador.
- Los módulos distinguen lo que está dentro y fuera del alcance.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre una entidad y un objeto de valor? Da un ejemplo de tu proyecto.
2. ¿Cuál es la raíz de tu agregado principal y qué invariante protege?
3. ¿Por qué los agregados se referencian por identificador?
4. ¿Qué término de tu glosario evitó una confusión real?

### 4.6 Rúbrica de evaluación

**Tabla 10. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Lenguaje ubicuo y reglas de negocio* | 25 | Glosario del negocio con confusiones y reglas trazadas a su cumplimiento. | Glosario y reglas con trazabilidad parcial. | Glosario técnico o reglas sin ubicación. | Sin glosario ni reglas. | |
| 2. Entidades, objetos de valor y eventos* | 25 | Distinción justificada y eventos en pasado con su interesado. | Distinción correcta sin eventos completos. | Todo modelado como entidad. | Sin modelo. | |
| 3. Agregados y límites de consistencia* | 25 | Agregados con raíz, invariantes y referencias por identificador. | Agregados correctos con invariantes parciales. | Agregados demasiado grandes o sin invariantes. | Sin agregados. | |
| 4. Módulos y casos de uso* | 25 | Módulos con alcance claro y casos de uso relevantes con sus reglas. | Módulos y casos de uso con justificación parcial. | Casos de uso sin relación con las reglas. | Sin módulos ni casos de uso. | |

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

**Resumen breve:** acordaste un lenguaje con el negocio, catalogaste sus reglas y eventos, y dividiste el dominio en agregados que protegen sus invariantes y en módulos que cambian por separado.

**Dinámica participativa:** cada equipo dice un término de su glosario que antes significaba dos cosas distintas.

**Metacognición:** ¿qué concepto de tu proyecto modelaste como entidad y resultó ser un objeto de valor?

**Proyección:** en S7 convertirás este modelo en el diagrama de clases del dominio, con atributos, operaciones, relaciones y multiplicidades.

## Bibliografía

- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
- Vernon, V. (2016). *Domain-driven design distilled*. Addison-Wesley.
