# S3 - Diseño estructural y principios SOLID

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un sistema puede funcionar hoy y volverse imposible de cambiar mañana. La diferencia rara vez está en el lenguaje o en el framework: está en cómo se reparten las responsabilidades y en cuánto depende cada parte de las demás. En esta sesión evalúas el diseño real del backend con principios conocidos y decides qué mantener, qué cambiar y por qué.

### 1.2 Índice

1. Principios SOLID.
2. Cohesión y acoplamiento.
3. Modularidad.
4. Abstracción.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Evaluar y justificar** los módulos y responsabilidades de un sistema según SOLID, cohesión, acoplamiento, modularidad y abstracción, con evidencia tomada del código real.

### 1.4 Producto de sesión

Documento `evaluacion-diseno.md` con la evaluación SOLID de clases reales del backend, la matriz de dependencias entre módulos, la interfaz pública que `catalogo` ofrece a `ventas` y las decisiones de diseño registradas como ADR.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener las vistas C3 y C4 de S2 y acceso al código del backend de LP2. Leer el caso de 1.6. | Guía de S2 y esta guía. |
| Clase presencial | La evaluación se arma por incrementos: el docente analiza en vivo una clase real y cada estudiante replica el análisis sobre otra. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la matriz de dependencias y de un hallazgo con su decisión. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el servicio que hacía de todo

En un proyecto, la clase `VentaService` empezó registrando ventas. Luego calculó descuentos, después envió correos, más tarde generó reportes y al final también actualizaba el stock. Cada cambio de cualquier tipo tocaba esa clase, cada error rompía cosas que no tenían relación, y nadie se animaba a modificarla.

**Activación de conocimientos previos**

En LP1 y LP2 separaste controlador, servicio y repositorio: ¿qué ganabas con esa separación?

**Comprensión**

¿Cuántas razones distintas tenía `VentaService` para cambiar, y cómo las repartirías?

### 1.7 Ubicación en el curso

- Unidad: U1 - Arquitectura y Diseño Estructural.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.
- Avance del producto en esta sesión: evaluación del diseño estructural con evidencia del código.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Fundamentos"] --> B["S2: Modelo C4"] --> C["S3: Diseño estructural y SOLID"] --> D["S4: Arquitecturas modernas"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del código a la decisión de diseño**

```mermaid
flowchart TB
    COD["Código real del backend"] --> P["Aplicar un principio"]
    P --> H["Hallazgo: cumple o no cumple, con evidencia"]
    H --> DEC["Decisión: mantener o cambiar"]
    DEC --> ADR["ADR registrada"]
```

Lectura del diagrama: un principio de diseño no se aplica en abstracto. Se toma una clase real, se le pregunta lo que el principio exige, se anota la evidencia y se decide. Si la decisión importa a futuro, queda registrada como ADR.

### 2.2 Principios SOLID

**SOLID** agrupa cinco principios de diseño orientado a objetos, difundidos por Robert C. Martin:

**Tabla 2. Principios SOLID**

| Principio | Exige | Señal de que se viola |
|---|---|---|
| S: Responsabilidad única | Una clase tiene una sola razón para cambiar | La clase cambia por motivos de negocio, de formato y de infraestructura |
| O: Abierto/cerrado | Agregar comportamiento sin modificar lo que ya funciona | Cada caso nuevo agrega otro `if` en el mismo método |
| L: Sustitución de Liskov | Un subtipo puede reemplazar a su tipo base sin sorpresas | Un subtipo lanza excepciones en métodos que el tipo base sí cumple |
| I: Segregación de interfaces | Ningún cliente depende de métodos que no usa | Una interfaz con métodos que la mayoría de sus clientes ignora |
| D: Inversión de dependencias | Depender de abstracciones, no de implementaciones | Una clase de negocio crea con `new` a su repositorio o a su cliente de correo |

*Nota.* Adaptado de *Clean architecture: A craftsman's guide to software structure and design*, por R. C. Martin, 2017, Prentice Hall.

### 2.3 Cohesión y acoplamiento

La **cohesión** mide qué tan relacionadas están las responsabilidades dentro de una pieza: se busca **alta**. El **acoplamiento** mide cuánto depende una pieza de otras: se busca **bajo** y, sobre todo, **en una sola dirección**. Dos módulos que se usan mutuamente forman un ciclo: ninguno puede cambiar ni probarse por separado.

### 2.4 Modularidad

La **modularidad** divide un sistema en partes que se pueden entender, cambiar y verificar por separado. Un módulo tiene una **responsabilidad de negocio** (`catalogo`, `ventas`) y un **límite**: lo que los demás pueden usar de él y lo que queda oculto.

### 2.5 Abstracción

Una **abstracción** expone **qué** hace una pieza y oculta **cómo** lo hace. En el backend, `ProductoService` es una abstracción: quien lo usa no sabe si detrás hay JPA, una consulta nativa o un procedimiento de Oracle. Por eso un módulo debe ofrecer a otros sus **servicios**, nunca sus repositorios ni sus entidades.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** evaluación guiada del diseño del backend de BomERP con evidencia del código (Producto de la sesión en 1.4).

**Propósito de la actividad:** decidir con argumentos qué partes del diseño se mantienen y cuáles cambian antes de que el módulo `ventas` crezca en S4.

**Orientaciones metodológicas:** la evaluación se arma por incrementos: cada paso toma una pieza real del código, le aplica una pregunta y registra la evidencia en una tabla. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Evaluar la responsabilidad única.
- **3.3** Evaluar la inversión de dependencias.
- **3.4** Evaluar abierto/cerrado con una regla que crecerá.
- **3.5** Evaluar Liskov y segregación de interfaces.
- **3.6** Medir la cohesión de los módulos.
- **3.7** Medir el acoplamiento entre módulos.
- **3.8** Definir la interfaz pública de `catalogo`.
- **3.9** Registrar las decisiones de diseño.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Abre `docs/vistas-c4.md` de S2 y el código del backend de LP2 (etiqueta `s03` de LP2, o el repositorio del docente si no llevas LP2). Ubica el paquete `catalogo` y sus clases.

**Producto del paso:** la vista C3 a un lado y el árbol de paquetes del backend al otro, y un archivo nuevo `docs/evaluacion-diseno.md`.

### 3.2 Evaluar la responsabilidad única

**Pregunta:** ¿por cuántas razones distintas podría tener que cambiar cada clase?

**Tabla 3. Responsabilidad única en clases reales**

| Clase | Razón para cambiar | ¿Una sola? | Evidencia |
|---|---|---|---|
| `ProductoController` | Cambia el contrato HTTP | Sí | Solo recibe, valida con `@Valid` y delega |
| `ProductoServiceImpl` | Cambian las reglas del producto | Sí | Valida la categoría y escribe dentro de una transacción |
| `ProductoMapper` | Cambia la forma del DTO o de la entidad | Sí | Solo convierte |
| `GlobalExceptionHandler` | Cambia el formato de los errores | Sí | Solo traduce excepciones a respuestas |
| `VentaService` del caso 1.6 | Reglas, descuentos, correos, reportes y stock | No | Cinco razones distintas |

**Figura 3. Reparto de responsabilidades de `VentaService` del caso**

```mermaid
flowchart TB
    VS["VentaService: registra la venta"] --> PS["ProductoService (catalogo): valida y descuenta stock"]
    VS --> CD["CalculadoraDescuento: calcula descuentos"]
    VS -.->|"evento de venta confirmada"| N["Notificador: envía el correo"]
    R["ReporteVentaService: consulta y agrega"] --> REPO["VentaRepository"]
```

**Producto del paso:** la tabla con al menos cuatro clases reales y el reparto de la clase del caso.

### 3.3 Evaluar la inversión de dependencias

**Pregunta:** ¿las clases de negocio dependen de abstracciones o de implementaciones concretas?

En el backend, el servicio recibe sus dependencias por constructor y todas son interfaces:

```java
@Service
@RequiredArgsConstructor
public class ProductoServiceImpl implements ProductoService {

    private final ProductoRepository productoRepository;
    private final ProductoMapper productoMapper;
    private final CategoriaRepository categoriaRepository;

    // ... métodos del servicio
}
```

`@RequiredArgsConstructor` genera el constructor y Spring inyecta las implementaciones. El servicio nunca escribe `new` sobre ellas: por eso las pruebas de LP2 pueden reemplazar el servicio con un simulado.

**Tabla 4. Inversión de dependencias**

| Clase | Depende de | ¿Abstracción? | Consecuencia |
|---|---|---|---|
| `ProductoController` | `ProductoService` | Sí, interfaz | Se prueba con un servicio simulado |
| `ProductoServiceImpl` | `ProductoRepository`, `ProductoMapper` | Sí, interfaces | Se puede cambiar la persistencia sin tocar la regla |
| Notificación de venta (futura) | Debería depender de una interfaz `Notificador` | Pendiente | Cambiar correo por WhatsApp no tocaría las ventas |

**Producto del paso:** la tabla con al menos tres dependencias evaluadas.

### 3.4 Evaluar abierto/cerrado con una regla que crecerá

**Pregunta:** cuando aparezca una regla nueva, ¿habrá que modificar código que ya funciona?

Una regla que suele crecer es el descuento: hoy no hay; mañana puede haber por categoría, por volumen y por campaña. Si cada caso es otro `if` dentro de `VentaServiceImpl`, la clase se modifica con cada campaña. Con una abstracción, cada regla es una clase nueva:

**Figura 4. Descuentos abiertos a extensión**

```mermaid
classDiagram
    class ReglaDescuento {
        <<interface>>
        +aplica(Venta) boolean
        +calcular(Venta) BigDecimal
    }
    class DescuentoPorVolumen
    class DescuentoPorCampania
    class CalculadoraDescuento {
        -List~ReglaDescuento~ reglas
        +calcular(Venta) BigDecimal
    }
    DescuentoPorVolumen ..|> ReglaDescuento
    DescuentoPorCampania ..|> ReglaDescuento
    CalculadoraDescuento --> ReglaDescuento
```

**Producto del paso:** una regla del dominio que crecerá y su diseño abierto a extensión. No se implementa todavía: se decide si vale la pena (3.9).

### 3.5 Evaluar Liskov y segregación de interfaces

**Pregunta Liskov:** si existiera `ProductoServicio` (un servicio, sin stock) como subtipo de `Producto`, ¿qué método fallaría?

`descontarStock` no tendría sentido y lanzaría una excepción: el subtipo **no** puede reemplazar al tipo base. La alternativa es no heredar y distinguir con un atributo `tipo`, o separar el comportamiento de stock en otra abstracción.

**Pregunta de segregación:** ¿algún cliente usa una interfaz de la que solo necesita una parte?

**Tabla 5. Liskov y segregación de interfaces**

| Caso | Principio | Hallazgo | Decisión |
|---|---|---|---|
| `ProductoServicio extends Producto` sin stock | Liskov | Rompería `descontarStock` | No heredar; usar un atributo `tipo` si llega a ser necesario |
| `ventas` usando `ProductoService` completo | Segregación | `ventas` solo necesita obtener y descontar stock | Evaluar una interfaz más pequeña en 3.8 |

**Producto del paso:** la tabla con un caso de cada principio.

### 3.6 Medir la cohesión de los módulos

**Pregunta:** ¿todo lo que vive dentro de un módulo responde a su misma responsabilidad?

**Tabla 6. Cohesión de los módulos**

| Módulo | Responsabilidad | Contenido | Cohesión |
|---|---|---|---|
| `catalogo` | Qué se vende, a qué precio y en qué categoría | `categoria` y `producto` | Alta |
| `ventas` (S4) | Registrar y consultar ventas | `venta` con su detalle | Alta |
| `exception` | Errores uniformes | Excepciones y manejador | Alta, compartido |
| Un hipotético `utilidades` | Todo lo que "no tiene lugar" | Fechas, correos, cálculos | Baja: señal de diseño pendiente |

**Producto del paso:** la tabla de tus módulos, con un ejemplo de cohesión baja que evitarás.

### 3.7 Medir el acoplamiento entre módulos

**Pregunta:** ¿quién depende de quién, y en qué dirección?

**Tabla 7. Matriz de dependencias entre módulos**

| Depende de → | `catalogo` | `ventas` | `exception` |
|---|---|---|---|
| `catalogo` | — | No | Sí |
| `ventas` | Sí | — | Sí |
| `exception` | No | No | — |

Las dependencias van en una sola dirección: `ventas` → `catalogo` → `exception`. No hay ciclos. Esta dirección es la que LP2 verifica con `ModularityTests`: si alguien agrega en `catalogo` un uso de `ventas`, la prueba falla.

**Producto del paso:** la matriz sin ciclos y la explicación de su dirección.

**Error frecuente:** marcar que `catalogo` depende de `ventas` "porque un producto se vende". Que un producto aparezca en una venta es una dependencia de `ventas` hacia `catalogo`, no al revés.

### 3.8 Definir la interfaz pública de `catalogo`

**Pregunta:** ¿qué puede usar `ventas` de `catalogo` y qué debe quedar oculto?

**Tabla 8. Interfaz pública del módulo `catalogo`**

| Elemento de `catalogo` | ¿Lo usa `ventas`? | Motivo |
|---|---|---|
| `ProductoService` (obtener, descontar stock) | Sí | Es la abstracción que ofrece el módulo |
| `ProductoResponse` | Sí | Es el contrato de datos del servicio |
| `ProductoRepository` | No | Acceder a él saltaría las reglas del servicio |
| Entidad `Producto` | No | Ataría `ventas` a la tabla de otro módulo |

En Spring Modulith, los paquetes que un módulo abre a los demás se declaran como **interfaz nombrada** (`@NamedInterface`); todo lo demás queda interno. LP2 lo aplica en S4.

**Producto del paso:** la tabla con lo que se expone y lo que se oculta, con su motivo.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Diseña la interfaz `Notificador` y dos implementaciones, y explica qué principio aplica.
2. Busca en el código de tu equipo una clase con más de una razón para cambiar y propón su reparto.
3. Compara la matriz de dependencias de tu proyecto con la de BomERP y explica una diferencia.

### 3.9 Registrar las decisiones de diseño

**Tabla 9. Decisiones de diseño**

| Código | Decisión | Justificación | Consecuencia |
|---|---|---|---|
| ADR-004 | `ventas` usa `catalogo` solo a través de `ProductoService` | Mantiene la regla de stock en un solo lugar | `ProductoService` se publica como interfaz nombrada |
| ADR-005 | La notificación de venta depende de una interfaz `Notificador` | Inversión de dependencias: cambiar de canal no toca las ventas | Se diseña en U2 con los mecanismos de integración |
| ADR-006 | Los descuentos se diseñan con `ReglaDescuento` cuando exista el segundo caso | Abierto/cerrado sin sobrediseñar hoy | Mientras haya una sola regla, basta un método |

ADR-006 muestra que un principio también se aplica para decidir **no** construir algo todavía.

**Producto del paso:** al menos tres decisiones con justificación y consecuencia, continuando la numeración de S1.

### 3.10 Documentar y subir el avance

Guarda en `docs/evaluacion-diseno.md` las tablas y figuras de los pasos 3.2 a 3.9.

```powershell
git add .
git commit -m "S3: evaluacion de diseno con SOLID, cohesion y acoplamiento"
git tag s03
git push origin main --tags
```

**Producto del paso:** evaluación publicada con la etiqueta `s03`.

**Evidencia de aprendizaje:** clases reales evaluadas con SOLID, matriz de dependencias sin ciclos, interfaz pública de un módulo y decisiones registradas.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Evalúa el diseño estructural de **tu proyecto** con evidencia de su código.

1. Evalúa al menos cuatro clases reales con responsabilidad única e inversión de dependencias.
2. Identifica una regla de tu dominio que crecerá y diseña cómo extenderla sin modificar lo existente.
3. Mide la cohesión de tus módulos y arma la matriz de dependencias entre ellos.
4. Define la interfaz pública de un módulo que otro usa.
5. Registra al menos tres decisiones, una de ellas de no construir algo todavía.

### 4.2 Propósito

Demostrar que puedes justificar el diseño de tu propio sistema con principios y evidencia, no con preferencias.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S03_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las tablas y del código evaluado, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una violación real de un principio encontrada en tu código y la decisión que tomaste.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué una dependencia en una sola dirección entre módulos facilita el cambio? ¿Cuándo aplicar un principio sería sobrediseñar?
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
- Cada principio evaluado cita una clase real del código del equipo.
- La matriz de dependencias no tiene ciclos o explica cómo se eliminará.
- La interfaz pública de un módulo distingue lo que se expone de lo que se oculta.
- Hay al menos tres decisiones con justificación y consecuencia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué clase de tu proyecto tiene más de una razón para cambiar?
2. ¿Por qué `ventas` no debe usar `ProductoRepository`?
3. ¿Qué principio aplica una interfaz `Notificador`?
4. ¿Qué decisión tomaste de no construir algo todavía y por qué?

### 4.6 Rúbrica de evaluación

**Tabla 10. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Evaluación SOLID con evidencia* | 25 | Los cinco principios aplicados a clases reales, con hallazgo y decisión. | Tres o cuatro principios con evidencia. | Principios descritos sin evidencia del código. | No evalúa principios. | |
| 2. Cohesión y acoplamiento* | 25 | Cohesión por módulo y matriz de dependencias sin ciclos, explicada. | Matriz correcta con explicación parcial. | Matriz con ciclos no detectados. | No mide acoplamiento. | |
| 3. Modularidad y abstracción* | 25 | Interfaz pública de un módulo con lo expuesto y lo oculto justificado. | Interfaz definida con justificación parcial. | Módulos sin límites claros. | No define módulos. | |
| 4. Decisiones de diseño* | 25 | Tres o más ADR coherentes con los hallazgos, incluida una de no construir. | Decisiones justificadas con consecuencias parciales. | Decisiones genéricas. | Sin decisiones. | |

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

**Resumen breve:** evaluaste el diseño real con principios conocidos, comprobaste que las dependencias entre módulos van en una sola dirección y registraste qué cambiar, qué mantener y qué no construir todavía.

**Dinámica participativa:** cada equipo presenta en un minuto la violación de un principio que encontró en su código y cómo la resolvió.

**Metacognición:** ¿qué principio te costó más reconocer en código real y por qué?

**Proyección:** en S4 compararás estilos arquitectónicos (capas, hexagonal, microservicios) y justificarás por qué el monolito modular sigue siendo la mejor opción para este proyecto.

## Bibliografía

- Martin, R. C. (2017). *Clean architecture: A craftsman's guide to software structure and design*. Prentice Hall.
- Spring. (s. f.). *Spring Modulith reference documentation: Fundamentals*. https://docs.spring.io/spring-modulith/reference/fundamentals.html
