# S7 - Diseño de clases del dominio

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

El modelo del dominio dice qué cosas existen y qué reglas cumplen; el diagrama de clases dice cómo se construyen: qué datos guarda cada una, qué sabe hacer, con quién se relaciona y en qué cantidad. Un buen diagrama de clases permite que dos personas programen partes distintas del sistema y encajen a la primera. En esta sesión conviertes el modelo del dominio en el diagrama de clases del sistema.

### 1.2 Índice

1. Entidades persistentes, atributos y operaciones.
2. Relaciones y multiplicidades.
3. Agregación y composición.
4. Herencia.
5. Restricciones.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Elaborar** el diagrama de clases del dominio con atributos, operaciones, relaciones, multiplicidades, agregación, composición, herencia y restricciones, coherente con el modelo del dominio y con el código.

### 1.4 Producto de sesión

Documento `diagrama-clases.md` con las clases del dominio de BomERP, sus atributos tipados, sus operaciones asignadas por responsabilidad, las relaciones con multiplicidad, la composición `Venta`–`DetalleVenta`, una jerarquía de herencia evaluada, las restricciones del negocio y la comparación con el código de LP2.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el modelo del dominio de S6. Leer el caso de 1.6. | Guía de S6 y esta guía. |
| Clase presencial | El diagrama se arma por incrementos: el docente modela en vivo una clase y cada estudiante replica y completa las demás. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de las multiplicidades, la composición y una restricción. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: dos equipos, una venta, dos diseños

Dos equipos trabajaban en paralelo: uno en el registro de ventas y otro en los reportes. El primero guardaba el precio en cada línea; el segundo lo leía del producto. Cuando subió el precio de un teclado, los reportes del mes anterior cambiaron solos. Nadie había dibujado dónde vivía el precio cobrado ni cuántas líneas podía tener una venta.

**Activación de conocimientos previos**

En el ciclo 3 dibujaste un diagrama de clases: ¿qué información te faltó en él cuando tuviste que programar?

**Comprensión**

¿Qué atributo y en qué clase habría evitado que los reportes del mes anterior cambiaran?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: diagrama de clases del dominio.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del modelo del dominio al diagrama de clases**

```mermaid
flowchart TB
    M["Modelo del dominio (S6): entidades, objetos de valor, agregados, reglas"] --> A["Atributos con tipo"]
    M --> O["Operaciones según responsabilidad"]
    M --> R["Relaciones con multiplicidad"]
    R --> CO["Composición dentro de cada agregado"]
    M --> RE["Restricciones a partir de las reglas"]
    A --> DC["Diagrama de clases"]
    O --> DC
    CO --> DC
    RE --> DC
```

Lectura del diagrama: cada elemento del modelo del dominio se convierte en algo concreto del diagrama. Las entidades pasan a clases con atributos tipados; las reglas, a operaciones y restricciones; los agregados, a relaciones de composición. Nada del diagrama debería aparecer sin un origen en el modelo.

### 2.2 Entidades persistentes, atributos y operaciones

Una **clase** describe un tipo de objeto: sus **atributos** (datos, con nombre y tipo) y sus **operaciones** (lo que sabe hacer). Una **entidad persistente** es una clase cuyos objetos se guardan en la base de datos. La notación UML (Unified Modeling Language) indica la visibilidad: `-` privado, `+` público.

Una operación va en la clase que tiene la información para hacerla: `Producto` sabe su stock, así que `descontarStock(cantidad)` es suya. Este criterio se llama **experto en información**.

### 2.3 Relaciones y multiplicidades

Una **asociación** indica que objetos de dos clases se conocen. La **multiplicidad** dice cuántos de un lado se relacionan con cuántos del otro:

**Tabla 2. Multiplicidades frecuentes**

| Notación | Significa | Ejemplo en BomERP |
|---|---|---|
| `1` | Exactamente uno | Un producto tiene una categoría |
| `0..1` | Ninguno o uno | — |
| `0..*` | Ninguno o muchos | Una categoría tiene cero o más productos |
| `1..*` | Uno o muchos | Una venta tiene uno o más detalles |

### 2.4 Agregación y composición

La **agregación** (rombo vacío) es una relación "todo–parte" en la que la parte puede existir sin el todo. La **composición** (rombo lleno) es más fuerte: la parte no existe sin el todo y se crea y se borra con él. `DetalleVenta` es parte de `Venta` por composición: no hay líneas sin venta. Esta relación coincide con el **agregado** de S6.

### 2.5 Herencia

La **herencia** expresa que una clase es un caso particular de otra y hereda sus atributos y operaciones. Solo es correcta si el subtipo puede reemplazar al tipo base sin sorpresas (Liskov, S3). Cuando los "subtipos" solo difieren en un valor, un atributo de tipo es más simple que una jerarquía.

### 2.6 Restricciones

Una **restricción** es una regla que los objetos deben cumplir siempre. En UML se escribe entre llaves junto al elemento: `{stock >= 0}`, `{nombre único}`. Las restricciones del diagrama son las reglas de negocio de S6 en el lugar exacto donde aplican.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** elaboración guiada del diagrama de clases del dominio de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener el diagrama de clases que guiará la transformación a tablas en S8 y los diagramas dinámicos en S9.

**Orientaciones metodológicas:** el diagrama se arma por incrementos: cada paso agrega un tipo de elemento a partir de una pregunta. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Los diagramas se escriben en Mermaid.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir las clases y sus atributos.
- **3.3** Asignar las operaciones.
- **3.4** Relacionar las clases con su multiplicidad.
- **3.5** Distinguir composición y asociación.
- **3.6** Evaluar una jerarquía de herencia.
- **3.7** Escribir las restricciones.
- **3.8** Integrar el diagrama de clases.
- **3.9** Contrastar el diagrama con el código.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano el glosario, las reglas de negocio y los agregados de S6 (Tablas 2, 3 y 6).

**Producto del paso:** un archivo nuevo `docs/diagrama-clases.md`.

### 3.2 Definir las clases y sus atributos

**Pregunta:** ¿qué datos guarda cada entidad y de qué tipo son?

**Tabla 3. Clases y atributos**

| Clase | Atributos | Origen en S6 |
|---|---|---|
| `Categoria` | `id: Long`, `nombre: String`, `descripcion: String` | Entidad del agregado Categoria |
| `Producto` | `id: Long`, `nombre: String`, `precio: BigDecimal`, `stock: Integer` | Entidad raíz del agregado Producto |
| `Venta` | `id: Long`, `fecha: LocalDateTime`, `estado: EstadoVenta`, `total: BigDecimal` | Raíz del agregado Venta |
| `DetalleVenta` | `id: Long`, `productoId: Long`, `nombreProducto: String`, `precioUnitario: BigDecimal`, `cantidad: Integer`, `subtotal: BigDecimal` | Entidad local del agregado Venta |
| `EstadoVenta` | `REGISTRADA`, `ANULADA` | Enumeración del ciclo de vida |

`precioUnitario` y `nombreProducto` en `DetalleVenta` son la respuesta al caso de 1.6: la línea guarda lo que se cobró, no lo que cuesta hoy.

**Producto del paso:** la tabla con los tipos de cada atributo.

**Error frecuente:** tipar el dinero como `double`. Los decimales binarios no representan exactamente valores como 0.10; para montos se usa un tipo decimal exacto (`BigDecimal`).

### 3.3 Asignar las operaciones

**Pregunta:** ¿qué clase tiene la información para cada operación?

**Tabla 4. Operaciones por responsabilidad**

| Operación | Clase | Por qué ahí |
|---|---|---|
| `descontarStock(cantidad)` | `Producto` | Conoce su stock y la regla RN-03 |
| `reponerStock(cantidad)` | `Producto` | Igual que la anterior |
| `agregarDetalle(detalle)` | `Venta` | Es la raíz del agregado: todo cambio entra por ella |
| `calcularTotal()` | `Venta` | Conoce sus detalles (RN-04) |
| `anular()` | `Venta` | Conoce su estado (RN-05) |
| `calcularSubtotal()` | `DetalleVenta` | Conoce su precio y cantidad |

**Producto del paso:** cada operación asignada con su justificación.

### 3.4 Relacionar las clases con su multiplicidad

**Pregunta:** ¿cuántos objetos de cada lado participan en cada relación?

**Tabla 5. Relaciones y multiplicidades**

| Relación | Multiplicidad | Lectura |
|---|---|---|
| `Categoria` — `Producto` | `1` a `0..*` | Un producto tiene exactamente una categoría; una categoría puede tener ninguno o muchos productos |
| `Venta` — `DetalleVenta` | `1` a `1..*` | Una venta tiene al menos una línea (RN-07); una línea pertenece a una venta |
| `DetalleVenta` — `Producto` | `0..*` a `1`, por identificador | Una línea se refiere a un producto; un producto aparece en muchas líneas |

**Producto del paso:** las relaciones leídas en voz alta en ambos sentidos.

### 3.5 Distinguir composición y asociación

**Pregunta:** ¿qué partes no existen sin su todo?

**Figura 3. Composición dentro del agregado y asociación entre agregados**

```mermaid
classDiagram
    direction TB
    class Venta
    class DetalleVenta
    class Producto
    class Categoria
    Venta "1" *-- "1..*" DetalleVenta : contiene
    DetalleVenta "0..*" --> "1" Producto : productoId
    Producto "0..*" --> "1" Categoria : pertenece a
```

`Venta`–`DetalleVenta` es **composición** (rombo lleno): al anular o eliminar la venta, sus líneas la acompañan. `DetalleVenta`–`Producto` es una **asociación por identificador**: cruza el límite entre agregados, como se decidió en S6.

**Producto del paso:** la figura con cada tipo de relación justificado.

**Error frecuente:** marcar `Categoria`–`Producto` como composición. Si al borrar la categoría se borraran sus productos, se perderían datos; la regla del negocio es la contraria: no se borra una categoría con productos.

### 3.6 Evaluar una jerarquía de herencia

**Pregunta:** el negocio quiere emitir **boletas** y **facturas**. ¿Herencia o atributo?

**Figura 4. Jerarquía propuesta para comprobantes**

```mermaid
classDiagram
    direction TB
    class Comprobante {
        <<abstract>>
        -String serie
        -Integer numero
        -LocalDateTime fechaEmision
        +emitir()
    }
    class Boleta {
        -String dniCliente
    }
    class Factura {
        -String rucCliente
        -String razonSocial
        +calcularIgv() BigDecimal
    }
    Comprobante <|-- Boleta
    Comprobante <|-- Factura
```

**Tabla 6. Herencia frente a atributo de tipo**

| Criterio | Herencia (`Boleta`, `Factura`) | Atributo `tipo` |
|---|---|---|
| ¿Los subtipos tienen datos propios? | Sí: DNI frente a RUC y razón social | Habría campos vacíos según el tipo |
| ¿Tienen comportamiento propio? | Sí: la factura detalla el IGV | Habría un `if (tipo == ...)` en cada operación |
| ¿Cumple Liskov? | Sí: ambos se emiten como un comprobante | — |
| Decisión | **Herencia** | Descartado |

Los comprobantes son un módulo futuro; la herencia queda diseñada, no construida.

**Producto del paso:** la jerarquía y su evaluación frente a la alternativa.

### 3.7 Escribir las restricciones

**Pregunta:** ¿dónde se cumple cada regla de negocio en el diagrama?

**Tabla 7. Restricciones del diagrama**

| Restricción | Elemento | Regla de S6 |
|---|---|---|
| `{precio >= 0}` | `Producto.precio` | RN-01 |
| `{stock >= 0}` | `Producto.stock` | RN-03 |
| `{nombre único}` | `Categoria.nombre` | Agregado Categoria |
| `{cantidad > 0}` | `DetalleVenta.cantidad` | RN-07 |
| `{total = suma de subtotales}` | `Venta.total` | RN-04 |
| `{una venta ANULADA no cambia de estado}` | `Venta.estado` | RN-05 |

**Producto del paso:** una restricción por regla, en el elemento donde aplica.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Modela `Dinero` como objeto de valor con `monto` y `moneda`, y reemplaza los `BigDecimal` de montos.
2. Agrega la clase `Cliente` y decide la multiplicidad con `Venta`.
3. Diseña la clase `MovimientoInventario` del módulo futuro con sus operaciones.

### 3.8 Integrar el diagrama de clases

**Figura 5. Diagrama de clases del dominio de BomERP**

```mermaid
classDiagram
    direction TB
    class Categoria {
        -Long id
        -String nombre
        -String descripcion
    }
    class Producto {
        -Long id
        -String nombre
        -BigDecimal precio
        -Integer stock
        +descontarStock(Integer cantidad)
        +reponerStock(Integer cantidad)
    }
    class Venta {
        -Long id
        -LocalDateTime fecha
        -EstadoVenta estado
        -BigDecimal total
        +agregarDetalle(DetalleVenta detalle)
        +calcularTotal() BigDecimal
        +anular()
    }
    class DetalleVenta {
        -Long id
        -Long productoId
        -String nombreProducto
        -BigDecimal precioUnitario
        -Integer cantidad
        -BigDecimal subtotal
        +calcularSubtotal() BigDecimal
    }
    class EstadoVenta {
        <<enumeration>>
        REGISTRADA
        ANULADA
    }
    Producto "0..*" --> "1" Categoria
    Venta "1" *-- "1..*" DetalleVenta
    Venta --> EstadoVenta
    DetalleVenta "0..*" ..> "1" Producto : productoId
```

Las restricciones de la Tabla 7 acompañan al diagrama en el documento: Mermaid no las dibuja junto a cada atributo.

**Producto del paso:** el diagrama completo, coherente con las Tablas 3 a 7.

### 3.9 Contrastar el diagrama con el código

**Pregunta:** ¿el código de LP2 coincide con el diagrama?

**Tabla 8. Diagrama frente a código**

| Elemento del diagrama | En el código de LP2 | Diferencia |
|---|---|---|
| `Venta.agregarDetalle` | Existe en la entidad `Venta` | Ninguna |
| `Producto.descontarStock` | Está en `ProductoServiceImpl`, no en la entidad | La regla vive en el servicio |
| `Venta.anular` | Está en `VentaServiceImpl` | La regla vive en el servicio |
| Composición `Venta`–`DetalleVenta` | `@OneToMany(cascade = ALL, orphanRemoval = true)` | Ninguna |
| `{total = suma de subtotales}` | Se calcula en `VentaServiceImpl.registrar` | Ninguna en el resultado |

Cuando las entidades solo tienen datos y las reglas viven en los servicios, el modelo se llama **anémico**. Es simple y suficiente cuando las reglas son pocas; si crecen, mover operaciones como `descontarStock` a la entidad (modelo **rico**) las protege mejor. Registra la diferencia como una decisión consciente, no como un error.

**Producto del paso:** la tabla con las diferencias encontradas y una decisión: mantener o cambiar.

### 3.10 Documentar y subir el avance

Guarda en `docs/diagrama-clases.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S7: diagrama de clases del dominio"
git tag s07
git push origin main --tags
```

**Producto del paso:** diagrama publicado con la etiqueta `s07`.

**Evidencia de aprendizaje:** clases con atributos tipados y operaciones justificadas, relaciones con multiplicidad, composición, una herencia evaluada, restricciones y el contraste con el código.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Elabora el diagrama de clases del dominio de **tu proyecto**.

1. Define las clases y sus atributos con tipo a partir del modelo de S6.
2. Asigna las operaciones a la clase que tiene la información.
3. Relaciona las clases con su multiplicidad y distingue composición, agregación y asociación.
4. Evalúa al menos una jerarquía de herencia frente a un atributo de tipo.
5. Escribe las restricciones y contrasta el diagrama con el código de tu equipo.

### 4.2 Propósito

Demostrar que puedes convertir el modelo del dominio de tu proyecto en un diagrama de clases preciso, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S07_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas del diagrama y las tablas, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una diferencia entre el diagrama y el código de tu equipo, y la decisión que tomaron.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué DetalleVenta guarda el precio cobrado? ¿Cuándo conviene un modelo rico frente a uno anémico?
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
- Cada clase del proyecto tiene atributos tipados y operaciones justificadas.
- Las relaciones tienen multiplicidad y distinguen composición de asociación.
- Hay una jerarquía de herencia evaluada frente a una alternativa.
- Cada regla de negocio aparece como restricción en su elemento.
- El diagrama se contrasta con el código del equipo.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué `Venta`–`DetalleVenta` es composición y `Categoria`–`Producto` no?
2. ¿Qué significa `1..*` en tu relación principal?
3. ¿Por qué elegiste herencia o atributo en tu jerarquía?
4. ¿Qué operación ubicaste en la entidad y cuál en el servicio, y por qué?

### 4.6 Rúbrica de evaluación

**Tabla 9. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Clases, atributos y operaciones* | 25 | Atributos tipados y operaciones asignadas por responsabilidad, trazadas al modelo de S6. | Clases correctas con operaciones sin justificar. | Clases solo con atributos. | Sin clases. | |
| 2. Relaciones y multiplicidades* | 25 | Multiplicidades correctas y composición, agregación y asociación bien distinguidas. | Multiplicidades correctas con un tipo de relación mal elegido. | Relaciones sin multiplicidad. | Sin relaciones. | |
| 3. Herencia y restricciones* | 25 | Jerarquía evaluada frente a una alternativa y restricciones en su elemento. | Herencia o restricciones con justificación parcial. | Herencia sin evaluar. | Sin herencia ni restricciones. | |
| 4. Coherencia con el código* | 25 | Contraste con el código y decisiones sobre las diferencias. | Contraste sin decisiones. | Contraste superficial. | Sin contraste. | |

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

**Resumen breve:** convertiste el modelo del dominio en clases con datos, operaciones, relaciones y restricciones precisas, y comparaste el diagrama con el código que ya existe.

**Dinámica participativa:** cada equipo lee en voz alta una multiplicidad de su diagrama en ambos sentidos y el resto la valida.

**Metacognición:** ¿qué decisión del diagrama te obligó a volver al modelo del dominio?

**Proyección:** en S8 transformarás estas clases en tablas, claves y asociaciones persistentes, y trazarás cada clase hasta su tabla.

## Bibliografía

- Fowler, M. (2003). *UML distilled: A brief guide to the standard object modeling language* (3.ª ed.). Addison-Wesley.
- Larman, C. (2004). *Applying UML and patterns* (3.ª ed.). Prentice Hall.
- Object Management Group. (2017). *Unified Modeling Language (UML) version 2.5.1*. https://www.omg.org/spec/UML/2.5.1/
