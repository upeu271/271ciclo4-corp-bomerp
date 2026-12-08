# S8 - Diseño de clases avanzado y transformación objeto-relacional

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un diagrama de clases y una base de datos relacional hablan idiomas distintos: uno tiene objetos con referencias, herencia y colecciones; el otro, tablas con columnas, claves y restricciones. Si la traducción entre ambos no se diseña, cada desarrollador la improvisa y aparecen tablas que no coinciden con el código. En esta sesión refinas el diagrama de clases y diseñas su transformación al modelo relacional, con trazabilidad completa.

### 1.2 Índice

1. Refinamiento del modelo de clases.
2. Transformación UML a modelo relacional: clases, tablas y claves.
3. Asociaciones y claves foráneas.
4. Trazabilidad dominio–clases–base de datos.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Relacionar** las clases del dominio con tablas, claves y asociaciones persistentes, aplicando reglas de transformación objeto-relacional y manteniendo la trazabilidad entre dominio, clases y base de datos.

### 1.4 Producto de sesión

Documento `transformacion-or.md` con el diagrama de clases refinado, las reglas de transformación de tipos, clases, asociaciones, composición, referencias entre agregados, herencia y relaciones muchos a muchos, el modelo entidad-relación de BomERP y la matriz de trazabilidad dominio–clase–tabla–anotación JPA.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el diagrama de clases de S7 y acceso a las tablas de BD2. Leer el caso de 1.6. | Guía de S7 y esta guía. |
| Clase presencial | La transformación se arma por incrementos: el docente transforma en vivo un tipo de elemento y cada estudiante replica el resto. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de las reglas de transformación y de la matriz de trazabilidad. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la clase que generó su propia tabla

Un equipo dejó que el framework creara las tablas automáticamente a partir de las clases. Funcionó mientras todo era nuevo, pero un día alguien renombró un atributo y el framework creó una columna nueva vacía en lugar de cambiar la existente. Las ventas de seis meses quedaron en la columna vieja, y los reportes, en blanco.

**Activación de conocimientos previos**

En BD1 transformaste un modelo entidad-relación en tablas: ¿qué regla usaste para una relación uno a muchos?

**Comprensión**

¿Qué tendría que haber estado documentado para que el renombre no rompiera los datos?

### 1.7 Ubicación en el curso

- Unidad: U2 - Diseño Dinámico, Modelado UML y Patrones.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Catálogo UML con patrones de diseño e integración aplicados.
- Avance del producto en esta sesión: transformación objeto-relacional trazada.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S6: Modelado del dominio"] --> B["S7: Clases del dominio"] --> C["S8: Transformación objeto-relacional"] --> D["S9: Diagramas dinámicos"] --> E["S10: Patrones"] --> F["S11: Integración"] --> G["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del dominio a la tabla, en las dos direcciones**

```mermaid
flowchart TB
    D["Dominio (S6): agregado, entidad, regla"] --> C["Clase (S7): atributo, relación, restricción"]
    C --> T["Tabla (BD2): columna, clave, constraint"]
    T --> J["Anotación JPA (LP2): @Table, @Column, @ManyToOne"]
    J -. "ddl-auto: validate comprueba que coincidan" .-> T
```

Lectura del diagrama: cada elemento del dominio tiene su clase, su tabla y su anotación. La transformación se diseña, no se deja al azar: la base la crea BD2 con scripts versionados, y el backend solo **valida** que sus clases coincidan (`ddl-auto: validate`), sin crear ni modificar tablas. Así el caso de 1.6 no puede repetirse.

### 2.2 Refinamiento del modelo de clases

**Refinar** es completar el diagrama con lo que exige la implementación: identificadores, tipos exactos, longitudes, nulabilidad, y decidir qué atributos son derivados (calculados) y cuáles se guardan. Un atributo derivado como `subtotal` se puede calcular siempre; se guarda cuando hace falta conservar el valor histórico o consultarlo rápido.

### 2.3 Transformación UML a modelo relacional: clases, tablas y claves

La **transformación objeto-relacional** aplica reglas: cada clase persistente es una tabla; cada atributo simple, una columna con un tipo SQL equivalente; la identidad del objeto, una **clave primaria**. Las claves pueden ser **naturales** (datos del negocio, como un RUC) o **sustitutas** (un número sin significado, generado por la base); las sustitutas no cambian aunque cambie el negocio.

### 2.4 Asociaciones y claves foráneas

**Tabla 2. Reglas de transformación de relaciones**

| Relación UML | Transformación relacional |
|---|---|
| Uno a muchos | Clave foránea en la tabla del lado "muchos" |
| Composición | Clave foránea `NOT NULL` en la parte; la parte se crea y elimina con el todo |
| Referencia entre agregados | Columna con el identificador; clave foránea solo si ambos están en el mismo esquema |
| Muchos a muchos | Tabla intermedia con dos claves foráneas y clave primaria compuesta |
| Herencia | Una tabla única, una tabla por subclase o una tabla por clase concreta |

La herencia es lo que más difiere entre ambos mundos: el modelo relacional no la tiene, y cada estrategia cambia el rendimiento y las restricciones.

### 2.5 Trazabilidad dominio–clases–base de datos

La **trazabilidad** es poder seguir un concepto desde el negocio hasta la columna y de vuelta. Una matriz de trazabilidad registra, por cada concepto, su clase, su tabla, su clave y su anotación en el código. Ante un cambio, dice qué más hay que cambiar.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** diseño guiado de la transformación objeto-relacional de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener las reglas y la matriz que mantienen coherentes el diagrama, la base y el código.

**Orientaciones metodológicas:** la transformación se arma por incrementos: cada paso transforma un tipo de elemento y se contrasta con la base real. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Refinar las clases para la persistencia.
- **3.3** Transformar los tipos de datos.
- **3.4** Transformar clases en tablas con su clave.
- **3.5** Transformar asociaciones y composición.
- **3.6** Transformar la referencia entre agregados.
- **3.7** Elegir la estrategia de herencia.
- **3.8** Transformar una relación muchos a muchos.
- **3.9** Construir la matriz de trazabilidad.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano el diagrama de clases de S7 y, si tienes acceso, las tablas reales:

```sql
SELECT TABLE_NAME, COLUMN_NAME, DATA_TYPE, DATA_LENGTH, DATA_PRECISION, DATA_SCALE, NULLABLE
FROM ALL_TAB_COLUMNS
WHERE OWNER IN ('BOM_CATALOGO', 'BOM_VENTAS')
ORDER BY TABLE_NAME, COLUMN_ID;
```

**Producto del paso:** el diagrama de S7 y la lista de columnas reales, y un archivo nuevo `docs/transformacion-or.md`.

### 3.2 Refinar las clases para la persistencia

**Pregunta:** ¿qué le falta al diagrama de S7 para poder crear tablas?

**Tabla 3. Refinamiento de atributos**

| Atributo | Refinamiento | Razón |
|---|---|---|
| `id` en cada entidad | Identificador sustituto generado por la base | No cambia aunque cambie el negocio |
| `Categoria.nombre` | Longitud 80, obligatorio, único | Regla del agregado Categoria |
| `Producto.precio` | Decimal de 10 dígitos con 2 decimales | Montos exactos |
| `DetalleVenta.subtotal` | Derivado **y** guardado | Conserva el valor cobrado y acelera reportes |
| `Venta.total` | Derivado **y** guardado | Igual que el subtotal |

**Producto del paso:** cada atributo con longitud, precisión, nulabilidad y si es derivado.

### 3.3 Transformar los tipos de datos

**Tabla 4. Equivalencia de tipos Java y Oracle**

| Tipo en la clase | Tipo en Oracle | Ejemplo |
|---|---|---|
| `Long` (identificador) | `NUMBER GENERATED BY DEFAULT AS IDENTITY` | `ID` |
| `String` | `VARCHAR2(n)` | `NOMBRE VARCHAR2(120)` |
| `BigDecimal` | `NUMBER(p,s)` | `PRECIO NUMBER(10,2)` |
| `Integer` | `NUMBER(10)` | `STOCK NUMBER(10)` |
| `LocalDateTime` | `TIMESTAMP` | `FECHA` |
| Enumeración | `VARCHAR2(n)` con `CHECK` de valores | `ESTADO VARCHAR2(20)` con `CK_VENTA_ESTADO` |

La enumeración se guarda como **texto** (`@Enumerated(EnumType.STRING)` en LP2), no como número: si mañana se agrega un estado en medio, los datos viejos no cambian de significado.

**Producto del paso:** la tabla de equivalencias de tu proyecto.

**Error frecuente:** guardar una enumeración por su posición (`ORDINAL`). Al insertar un valor nuevo en medio de la lista, todas las filas antiguas pasan a significar otro estado.

### 3.4 Transformar clases en tablas con su clave

**Tabla 5. Clases y tablas**

| Clase | Tabla | Esquema | Clave primaria |
|---|---|---|---|
| `Categoria` | `CATEGORIAS` | `BOM_CATALOGO` | `ID` (identidad) |
| `Producto` | `PRODUCTOS` | `BOM_CATALOGO` | `ID` (identidad) |
| `Venta` | `VENTAS` | `BOM_VENTAS` | `ID` (identidad) |
| `DetalleVenta` | `DETALLE_VENTAS` | `BOM_VENTAS` | `ID` (identidad) |

Cada **agregado** de S6 vive en el **esquema** de su módulo: el límite de consistencia del dominio coincide con el límite de propiedad de la base.

**Producto del paso:** cada clase con su tabla, esquema y clave.

### 3.5 Transformar asociaciones y composición

**Figura 3. Modelo entidad-relación de BomERP**

```mermaid
erDiagram
    CATEGORIAS ||--o{ PRODUCTOS : "FK_PRODUCTO_CATEGORIA"
    VENTAS ||--|{ DETALLE_VENTAS : "FK_DETALLE_VENTA"
    CATEGORIAS {
        NUMBER ID PK
        VARCHAR2 NOMBRE UK
        VARCHAR2 DESCRIPCION
    }
    PRODUCTOS {
        NUMBER ID PK
        NUMBER ID_CATEGORIA FK
        VARCHAR2 NOMBRE
        NUMBER PRECIO
        NUMBER STOCK
    }
    VENTAS {
        NUMBER ID PK
        TIMESTAMP FECHA
        VARCHAR2 ESTADO
        NUMBER TOTAL
    }
    DETALLE_VENTAS {
        NUMBER ID PK
        NUMBER ID_VENTA FK
        NUMBER ID_PRODUCTO
        VARCHAR2 NOMBRE_PRODUCTO
        NUMBER PRECIO_UNITARIO
        NUMBER CANTIDAD
        NUMBER SUBTOTAL
    }
```

**Tabla 6. Relaciones transformadas**

| Relación UML (S7) | Columna | Restricción | Anotación JPA |
|---|---|---|---|
| `Producto` → `Categoria` (`0..*` a `1`) | `PRODUCTOS.ID_CATEGORIA` | `FK_PRODUCTO_CATEGORIA`, `NOT NULL` | `@ManyToOne(optional = false)` |
| `Venta` ◆ `DetalleVenta` (composición `1` a `1..*`) | `DETALLE_VENTAS.ID_VENTA` | `FK_DETALLE_VENTA`, `NOT NULL` | `@OneToMany(cascade = ALL, orphanRemoval = true)` |

La multiplicidad mínima `1..*` (una venta tiene al menos una línea) **no** se puede expresar con una clave foránea: la hace cumplir el DTO (`@NotEmpty`, LP2 S4). Anótalo como restricción que vive fuera de la base.

**Producto del paso:** el modelo entidad-relación y la tabla, con las restricciones que la base no puede expresar.

### 3.6 Transformar la referencia entre agregados

**Pregunta:** `DetalleVenta` se refiere a `Producto`, que está en otro agregado y otro esquema. ¿Clave foránea o no?

**Tabla 7. Referencia `DETALLE_VENTAS.ID_PRODUCTO`**

| Opción | Ventaja | Costo |
|---|---|---|
| Clave foránea entre esquemas | La base impide referencias a productos inexistentes | Acopla los esquemas: no se puede eliminar un producto que alguna vez se vendió; exige permiso `REFERENCES` entre esquemas |
| Solo la columna, con foto del producto | Los módulos quedan independientes; el detalle conserva nombre y precio cobrados | La validación de existencia la hace el servicio al vender |

**Decisión:** solo la columna con foto, como se construyó en LP2 S4 y BD2 S4. Es la transformación de una referencia por identificador entre agregados (S6).

**Producto del paso:** la decisión justificada frente a la alternativa.

### 3.7 Elegir la estrategia de herencia

**Pregunta:** ¿cómo se guarda la jerarquía `Comprobante` → `Boleta` y `Factura` de S7?

**Tabla 8. Estrategias de herencia**

| Estrategia | Tablas | Ventaja | Costo |
|---|---|---|---|
| Tabla única (`SINGLE_TABLE`) | `COMPROBANTES` con columna `TIPO` | Consultas simples y rápidas | Columnas de un subtipo quedan nulas en el otro; no se pueden exigir con `NOT NULL` |
| Tabla por subclase (`JOINED`) | `COMPROBANTES`, `BOLETAS`, `FACTURAS` | Restricciones exactas por subtipo | Cada consulta une dos tablas |
| Tabla por clase concreta (`TABLE_PER_CLASS`) | `BOLETAS`, `FACTURAS` | Sin uniones | Consultar "todos los comprobantes" exige `UNION` |

**Decisión:** `JOINED`. La factura exige `RUC` y razón social `NOT NULL`, y la base debe hacerlo cumplir; el costo de una unión es aceptable para un volumen de comprobantes moderado.

**Producto del paso:** la estrategia elegida con su justificación.

### 3.8 Transformar una relación muchos a muchos

**Pregunta:** un producto puede tener varios proveedores y un proveedor, varios productos (módulo futuro de compras). ¿Cómo se guarda?

**Figura 4. Relación muchos a muchos con tabla intermedia**

```mermaid
erDiagram
    PRODUCTOS ||--o{ PRODUCTO_PROVEEDOR : ""
    PROVEEDORES ||--o{ PRODUCTO_PROVEEDOR : ""
    PRODUCTO_PROVEEDOR {
        NUMBER ID_PRODUCTO PK, FK
        NUMBER ID_PROVEEDOR PK, FK
        NUMBER PRECIO_COMPRA
        NUMBER DIAS_ENTREGA
    }
```

La tabla intermedia no es solo un puente: guarda datos de la **relación** (precio de compra, días de entrega). En el código conviene modelarla como una clase propia, no como un `@ManyToMany` oculto.

**Producto del paso:** la transformación y la decisión sobre cómo modelarla en clases.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Escribe el DDL de `COMPROBANTES`, `BOLETAS` y `FACTURAS` con la estrategia `JOINED`.
2. Diseña la transformación de `Dinero` (monto y moneda) como dos columnas embebidas.
3. Compara las columnas de tu matriz con `ALL_TAB_COLUMNS` y encuentra una diferencia de longitud o nulabilidad.

### 3.9 Construir la matriz de trazabilidad

**Tabla 9. Matriz de trazabilidad dominio–clase–tabla–código**

| Concepto del dominio | Clase | Tabla y columna | Restricción | Anotación JPA |
|---|---|---|---|---|
| Producto | `Producto` | `BOM_CATALOGO.PRODUCTOS` | `PK` en `ID` | `@Entity @Table(schema = "BOM_CATALOGO")` |
| Precio no negativo (RN-01) | `Producto.precio` | `PRECIO NUMBER(10,2)` | `CK_PRODUCTO_PRECIO` | `@Column(precision = 10, scale = 2)` |
| Producto pertenece a categoría (RN-02) | `Producto.categoria` | `ID_CATEGORIA` | `FK_PRODUCTO_CATEGORIA`, `NOT NULL` | `@ManyToOne(optional = false)` |
| Venta y sus líneas | `Venta.detalles` | `DETALLE_VENTAS.ID_VENTA` | `FK_DETALLE_VENTA` | `@OneToMany(mappedBy = "venta")` |
| Estado de la venta | `Venta.estado` | `ESTADO VARCHAR2(20)` | `CK_VENTA_ESTADO` | `@Enumerated(EnumType.STRING)` |
| Precio cobrado | `DetalleVenta.precioUnitario` | `PRECIO_UNITARIO` | `NOT NULL` | `@Column(nullable = false)` |
| Referencia al producto | `DetalleVenta.productoId` | `ID_PRODUCTO` | Sin clave foránea (3.6) | `@Column` simple |

Con esta matriz, el caso de 1.6 se resuelve antes de que ocurra: renombrar `precio` exige cambiar la columna en un script de BD2 y la anotación en LP2, y `ddl-auto: validate` avisa si falta alguno.

**Producto del paso:** la matriz con al menos siete conceptos trazados de punta a punta.

### 3.10 Documentar y subir el avance

Guarda en `docs/transformacion-or.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S8: transformacion objeto-relacional y trazabilidad"
git tag s08
git push origin main --tags
```

**Producto del paso:** transformación publicada con la etiqueta `s08`.

**Evidencia de aprendizaje:** reglas de transformación de tipos, clases, asociaciones, composición, referencias, herencia y muchos a muchos, el modelo entidad-relación y la matriz de trazabilidad.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diseña la transformación objeto-relacional de **tu proyecto**.

1. Refina tu diagrama de clases con identificadores, tipos exactos, longitudes y atributos derivados.
2. Transforma tipos, clases, asociaciones y composición, y dibuja el modelo entidad-relación.
3. Decide cómo se guardan las referencias entre agregados y justifica la decisión.
4. Elige una estrategia de herencia y transforma una relación muchos a muchos de tu dominio.
5. Construye la matriz de trazabilidad y contrástala con las tablas reales.

### 4.2 Propósito

Demostrar que puedes mantener coherentes el diseño, la base y el código de tu proyecto, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S08_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las tablas, los diagramas y el contraste con la base, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una diferencia real entre tu matriz y las tablas de la base, y cómo la resolvieron.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué la base la crean scripts y el backend solo la valida? ¿Qué restricción de tu dominio no puede expresar una clave foránea?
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
- Cada clase persistente del proyecto tiene su tabla, su clave y sus tipos transformados.
- Las asociaciones y la composición tienen su clave foránea y sus restricciones.
- La referencia entre agregados y la estrategia de herencia tienen una decisión justificada.
- Hay una relación muchos a muchos transformada.
- La matriz de trazabilidad se contrasta con las tablas reales.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué el estado se guarda como texto y no como número?
2. ¿Por qué `DETALLE_VENTAS.ID_PRODUCTO` no tiene clave foránea?
3. ¿Qué estrategia de herencia elegiste y qué pierdes con ella?
4. ¿Qué restricción de tu diagrama no puede hacer cumplir la base?

### 4.6 Rúbrica de evaluación

**Tabla 10. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Refinamiento y transformación de clases* | 25 | Tipos, claves, longitudes y derivados transformados con reglas explícitas. | Transformación correcta con reglas implícitas. | Tablas sin relación clara con las clases. | Sin transformación. | |
| 2. Asociaciones y claves foráneas* | 25 | Asociaciones, composición y muchos a muchos con sus claves y restricciones. | Asociaciones correctas sin muchos a muchos. | Claves foráneas incompletas. | Sin asociaciones. | |
| 3. Decisiones de transformación* | 25 | Referencia entre agregados y herencia decididas frente a alternativas. | Decisiones sin comparar alternativas. | Decisiones implícitas. | Sin decisiones. | |
| 4. Trazabilidad dominio–clases–base de datos* | 25 | Matriz completa contrastada con la base real y con el código. | Matriz sin contraste con la base. | Matriz parcial. | Sin trazabilidad. | |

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

**Resumen breve:** tradujiste las clases a tablas con reglas explícitas, decidiste qué relaciones se protegen con claves foráneas y cuáles no, y trazaste cada concepto desde el negocio hasta la anotación del código.

**Dinámica participativa:** cada equipo elige un concepto de su matriz y lo sigue en voz alta desde el glosario hasta la columna.

**Metacognición:** ¿qué decisión de transformación te sorprendió por tener un costo que no esperabas?

**Proyección:** en S9 modelarás el comportamiento del sistema con diagramas de secuencia, actividad y estados para los casos de uso críticos.

## Bibliografía

- Ambler, S. W. (2003). *Agile database techniques: Effective strategies for the agile software developer*. Wiley.
- Fowler, M. (2002). *Patterns of enterprise application architecture*. Addison-Wesley.
- Jakarta EE. (s. f.). *Jakarta Persistence specification*. https://jakarta.ee/specifications/persistence/
