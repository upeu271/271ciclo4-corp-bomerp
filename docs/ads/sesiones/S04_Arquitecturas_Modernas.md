# S4 - Arquitecturas modernas

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cada pocos años aparece un estilo arquitectónico que promete resolverlo todo, y cada equipo siente la presión de adoptarlo. Pero ningún estilo es mejor en abstracto: cada uno gana en algo y paga en otra cosa. En esta sesión comparas los estilos más usados hoy con los atributos de calidad de tu propio sistema y justificas cuál conviene, cuál no y en qué momento cambiaría la decisión.

### 1.2 Índice

1. Monolito modular y arquitectura en capas.
2. Arquitectura hexagonal y Clean Architecture.
3. Microservicios y trade-offs.
4. Escalabilidad horizontal y stateless.
5. Cuándo Domain-Driven Design orienta la elección.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Comparar y justificar** estilos arquitectónicos frente a los atributos de calidad y las restricciones de un proyecto, identificando sus trade-offs y las condiciones que cambiarían la decisión.

### 1.4 Producto de sesión

Documento `estilos-arquitectonicos.md` con la matriz ponderada de estilos de BomERP, el diseño hexagonal del módulo `ventas` como alternativa, la evidencia de que el backend es stateless, las condiciones que harían reconsiderar la decisión y la ADR que la registra.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los atributos de calidad de S1 y la evaluación de diseño de S3. Leer el caso de 1.6. | Guías de S1 y S3 y esta guía. |
| Clase presencial | La comparación se arma por incrementos: el docente evalúa en vivo un estilo y cada estudiante replica la evaluación de los demás. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de la matriz ponderada y de la ADR del estilo. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la empresa que partió su sistema en treinta servicios

Una empresa mediana dividió su sistema en treinta microservicios para "escalar como las grandes". Tenía cinco desarrolladores. Cada cambio de negocio tocaba cuatro servicios, cada despliegue necesitaba coordinación, y una consulta simple viajaba por la red seis veces. Dos años después, los volvió a unir en un solo sistema dividido en módulos, y entregó más rápido que nunca.

**Activación de conocimientos previos**

En S1 elegiste un estilo frente a una alternativa: ¿qué atributo de calidad pesó más en esa decisión?

**Comprensión**

¿Qué condición del equipo o del negocio hizo que los microservicios fueran una mala elección para esa empresa?

### 1.7 Ubicación en el curso

- Unidad: U1 - Arquitectura y Diseño Estructural.
- Producto del curso: Diseño Técnico Profesional Documentado.
- Producto de unidad: Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados.
- Avance del producto en esta sesión: estilo arquitectónico justificado frente a alternativas, con sus trade-offs.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Fundamentos"] --> B["S2: Modelo C4"] --> C["S3: Diseño estructural y SOLID"] --> D["S4: Arquitecturas modernas"] --> E["S5: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Estilos según cómo se separan las piezas**

```mermaid
flowchart TB
    A["¿Cómo se separa el sistema?"] --> B["Por capas técnicas: controlador, servicio, repositorio"]
    A --> C["Por módulos de negocio en un solo ejecutable: monolito modular"]
    A --> D["Por puertos y adaptadores alrededor del dominio: hexagonal y Clean"]
    A --> E["Por servicios desplegables por separado: microservicios"]
    C --> B
    D --> B
```

Lectura del diagrama: los estilos responden de forma distinta a la misma pregunta. Las capas separan por tipo de código; el monolito modular separa por negocio sin dividir el ejecutable; hexagonal y Clean protegen el dominio de la tecnología; los microservicios separan hasta el despliegue. Los dos primeros se combinan: cada módulo del monolito tiene sus capas.

### 2.2 Monolito modular y arquitectura en capas

La **arquitectura en capas** organiza el código por responsabilidad técnica: presentación, negocio, datos. Cada capa usa solo la de abajo. Es simple y conocida, pero por sí sola no impide que el código de ventas toque directamente las tablas del catálogo.

El **monolito modular** es un solo ejecutable dividido en **módulos de negocio** con límites explícitos y verificados. Obtiene la simplicidad de un solo despliegue y la separación de responsabilidades de los servicios, sin la red de por medio. Si un módulo un día necesita escalar o desplegarse aparte, su límite ya está trazado.

### 2.3 Arquitectura hexagonal y Clean Architecture

La **arquitectura hexagonal** (puertos y adaptadores) pone el **dominio** en el centro y define **puertos**: interfaces que el dominio necesita (guardar una venta, notificar) u ofrece (registrar una venta). Los **adaptadores** implementan esos puertos con una tecnología: JPA, REST, correo. **Clean Architecture** sigue la misma idea con anillos concéntricos y la **regla de dependencia**: el código de adentro nunca conoce al de afuera. Ganan independencia de la tecnología y facilidad de prueba; pagan con más interfaces y más clases.

### 2.4 Microservicios y trade-offs

Los **microservicios** son servicios pequeños, cada uno con su propia base de datos, que se despliegan y escalan por separado y se comunican por la red. Un **trade-off** es lo que se gana a cambio de lo que se pierde:

**Tabla 2. Trade-offs de los estilos**

| Estilo | Gana | Paga |
|---|---|---|
| Capas | Simplicidad y convención conocida | Sin límites de negocio entre partes |
| Monolito modular | Un despliegue y límites de negocio verificables | Escala todo junto |
| Hexagonal / Clean | Dominio independiente de la tecnología | Más interfaces y clases por caso de uso |
| Microservicios | Despliegue y escala independientes por servicio | Red, consistencia distribuida, observabilidad y operación |

### 2.5 Escalabilidad horizontal y stateless

**Escalar horizontalmente** es agregar copias idénticas de la aplicación detrás de un balanceador, en vez de comprar una máquina más grande. Solo funciona si la aplicación es **stateless**: no guarda en su memoria nada que la siguiente petición necesite. El estado vive en la base de datos o en un almacén compartido; así cualquier copia puede atender cualquier petición. Un monolito modular stateless escala horizontalmente igual que un servicio.

### 2.6 Cuándo Domain-Driven Design orienta la elección

**Domain-Driven Design** (DDD) es un enfoque que diseña el software a partir del modelo del negocio, con su propio lenguaje y sus reglas. Cuando el dominio es **complejo** (muchas reglas que cambian, varios expertos, invariantes difíciles), DDD orienta hacia hexagonal o Clean, porque protegen ese modelo de la tecnología. Cuando el dominio es mayormente registrar y consultar datos, esa protección cuesta más de lo que aporta.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** comparación guiada de estilos arquitectónicos para BomERP y justificación de la elección (Producto de la sesión en 1.4).

**Propósito de la actividad:** pasar de "usamos monolito modular" a "usamos monolito modular porque..., y lo reconsideraríamos si...".

**Orientaciones metodológicas:** la comparación se arma por incrementos: cada paso agrega una tabla o un diagrama a partir de una pregunta. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir los criterios de comparación.
- **3.3** Evaluar los estilos con una matriz ponderada.
- **3.4** Diseñar `ventas` con arquitectura hexagonal.
- **3.5** Comparar el diseño hexagonal con el actual.
- **3.6** Comprobar que el backend es stateless.
- **3.7** Definir las condiciones que cambiarían la decisión.
- **3.8** Registrar la decisión.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Ten a mano la Tabla 4 de S1 (atributos de calidad priorizados), la Tabla 5 de S1 (restricciones) y la matriz de dependencias de S3.

**Producto del paso:** un archivo nuevo `docs/estilos-arquitectonicos.md`.

### 3.2 Definir los criterios de comparación

**Pregunta:** ¿con qué se compara un estilo? Con los atributos y restricciones del proyecto, no con su popularidad.

**Tabla 3. Criterios y pesos**

| Criterio | Origen | Peso |
|---|---|---:|
| Integridad de la venta y el stock | Atributo 1 de S1 | 30% |
| Mantenibilidad durante 16 semanas | Atributo 4 de S1 | 25% |
| Simplicidad de despliegue y operación | Restricción: equipo pequeño | 20% |
| Escalabilidad del tráfico de consulta | Atributo 3 de S1 | 15% |
| Independencia de la tecnología | Deseable, no crítico | 10% |

**Producto del paso:** cinco criterios con peso que suma 100%, cada uno con su origen.

### 3.3 Evaluar los estilos con una matriz ponderada

**Pregunta:** ¿qué tan bien cumple cada estilo cada criterio? Califica de 1 (mal) a 5 (muy bien) y multiplica por el peso.

**Tabla 4. Matriz ponderada de estilos para BomERP**

| Criterio (peso) | Capas | Monolito modular | Hexagonal | Microservicios |
|---|---:|---:|---:|---:|
| Integridad (30%) | 4 | 5 | 5 | 2 |
| Mantenibilidad (25%) | 2 | 5 | 4 | 3 |
| Simplicidad (20%) | 5 | 4 | 3 | 1 |
| Escalabilidad (15%) | 3 | 4 | 4 | 5 |
| Independencia de la tecnología (10%) | 2 | 3 | 5 | 4 |
| **Total ponderado** | **3.35** | **4.45** | **4.20** | **2.70** |

Integridad baja en microservicios porque la venta y el stock vivirían en servicios distintos: registrar una venta exigiría coordinar dos bases de datos. Hexagonal queda cerca del monolito modular: es una buena alternativa, no un error.

**Producto del paso:** la matriz con los totales calculados y una frase que justifique la calificación más baja de cada estilo.

**Error frecuente:** calificar sin justificar. Una calificación de 2 sin una razón escrita no se puede discutir ni revisar.

### 3.4 Diseñar `ventas` con arquitectura hexagonal

**Pregunta:** ¿cómo quedaría el módulo `ventas` si se protegiera su dominio con puertos y adaptadores?

**Figura 3. Módulo `ventas` con arquitectura hexagonal**

```mermaid
flowchart TB
    REST["Adaptador de entrada: VentaController (REST)"] --> PIN["Puerto de entrada: RegistrarVentaUseCase"]
    subgraph DOM["Dominio de ventas"]
        PIN --> V["Venta y DetalleVenta: reglas, total y estados"]
        V --> POUT1["Puerto de salida: VentaRepositoryPort"]
        V --> POUT2["Puerto de salida: StockPort"]
    end
    POUT1 --> JPA["Adaptador de salida: JPA y Oracle"]
    POUT2 --> CAT["Adaptador de salida: ProductoService de catalogo"]
```

En este diseño, `Venta` no tiene anotaciones de JPA: es una clase del dominio pura, y un adaptador la traduce a la entidad persistente.

**Producto del paso:** el diagrama hexagonal del módulo `ventas`, con un puerto de entrada y al menos dos de salida.

### 3.5 Comparar el diseño hexagonal con el actual

**Pregunta:** ¿qué ganaría y qué pagaría BomERP si `ventas` fuera hexagonal hoy?

**Tabla 5. Diseño actual frente a hexagonal en `ventas`**

| Aspecto | Actual (capas dentro del módulo) | Hexagonal |
|---|---|---|
| Clases para registrar una venta | Controlador, servicio, mapper, repositorio, entidades | Además: caso de uso, dos puertos, adaptadores y una clase de dominio separada de la entidad |
| Probar la regla del total sin base de datos | Con el servicio simulado (LP2 S4) | Directo, sin Spring |
| Cambiar Oracle por otra base | Afecta entidades y repositorio | Afecta solo el adaptador de salida |
| Costo para un equipo que aprende el framework | Bajo | Alto |

**Producto del paso:** la tabla y una conclusión de dos líneas.

### 3.6 Comprobar que el backend es stateless

**Pregunta:** ¿podría el backend tener varias copias detrás de un balanceador?

**Tabla 6. Evidencia de diseño stateless**

| Pregunta | Respuesta en BomERP | Evidencia |
|---|---|---|
| ¿Guarda datos de la sesión del usuario en memoria? | No | No hay sesión HTTP; desde U2 la identidad viaja en un token |
| ¿Dos copias pueden atender al mismo cliente? | Sí | LP2 S1 ejecutó dos instancias (8080 y 8081) sobre la misma base |
| ¿Dónde vive el estado? | En Oracle | Ventas, stock y auditoría son tablas |

**Producto del paso:** la tabla con evidencia tomada de LP2.

### 3.7 Definir las condiciones que cambiarían la decisión

**Pregunta:** ¿qué tendría que pasar para que el estilo elegido deje de ser el mejor?

**Tabla 7. Condiciones de reconsideración**

| Si ocurre... | Se reconsideraría... | Porque... |
|---|---|---|
| El catálogo recibe cien veces más consultas que las ventas | Separar `catalogo` como servicio | Escalaría solo lo que lo necesita |
| Las reglas de venta se vuelven complejas y cambian cada mes | Hexagonal en `ventas` | Protegería el dominio de los cambios de tecnología |
| Otro equipo independiente se hace cargo de un módulo | Separar ese módulo | Despliegues sin coordinación |

**Producto del paso:** al menos tres condiciones observables, no opiniones.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Recalcula la matriz con un peso de 40% para escalabilidad y explica qué cambia.
2. Diseña el puerto `StockPort` como interfaz Java con sus dos métodos.
3. Describe qué haría falta para que dos servicios separados registren una venta sin perder la integridad.

### 3.8 Registrar la decisión

**Tabla 8. Decisión del estilo arquitectónico**

| Código | Decisión | Justificación | Consecuencia |
|---|---|---|---|
| ADR-007 | Monolito modular stateless, con capas dentro de cada módulo | Mayor puntaje ponderado (4.45): integridad local de la venta y el stock, un solo despliegue y límites verificados | Se escala con copias idénticas; un módulo puede separarse si se cumple una condición de la Tabla 7 |
| ADR-008 | Hexagonal queda como alternativa documentada para `ventas` | Segunda opción (4.20); su costo hoy supera su beneficio | Se revisa si las reglas de venta crecen |

**Producto del paso:** dos decisiones con justificación y consecuencia, continuando la numeración de S3.

### 3.9 Documentar y subir el avance

Guarda en `docs/estilos-arquitectonicos.md` las tablas y figuras de los pasos 3.2 a 3.8.

```powershell
git add .
git commit -m "S4: comparacion de estilos y decision arquitectonica"
git tag s04
git push origin main --tags
```

**Producto del paso:** comparación publicada con la etiqueta `s04`.

**Evidencia de aprendizaje:** matriz ponderada con criterios del proyecto, diseño hexagonal alternativo, evidencia stateless, condiciones de reconsideración y la ADR del estilo.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Justifica el estilo arquitectónico de **tu proyecto** frente a sus alternativas.

1. Define criterios y pesos a partir de los atributos y restricciones de tu proyecto.
2. Evalúa al menos cuatro estilos con una matriz ponderada y justifica cada calificación baja.
3. Diseña un módulo de tu proyecto con el estilo que quedó en segundo lugar.
4. Demuestra con evidencia si tu backend es stateless.
5. Registra la decisión y las condiciones que te harían reconsiderarla.

### 4.2 Propósito

Demostrar que puedes elegir un estilo arquitectónico con argumentos verificables y no por moda.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S04_ADS_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de la matriz, los diagramas y la evidencia stateless, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una calificación que cambiaste después de discutirla con tu equipo, y por qué.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué los microservicios no son la mejor opción para cualquier sistema? ¿Qué tendría que cambiar en tu proyecto para que lo fueran?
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
- Los criterios de comparación salen de los atributos y restricciones del proyecto, con pesos que suman 100%.
- La matriz evalúa al menos cuatro estilos y justifica las calificaciones bajas.
- Hay un diseño alternativo de un módulo con otro estilo.
- La evidencia stateless se toma de la aplicación real del equipo.
- La decisión incluye condiciones observables de reconsideración.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué criterio pesó más en tu matriz y de dónde salió?
2. ¿Qué gana y qué paga la arquitectura hexagonal?
3. ¿Por qué tu backend puede escalar horizontalmente?
4. ¿Qué condición observable te haría separar un módulo como servicio?

### 4.6 Rúbrica de evaluación

**Tabla 9. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Criterios y matriz ponderada* | 25 | Criterios trazados al proyecto, cuatro estilos evaluados y calificaciones justificadas. | Matriz completa con justificación parcial. | Matriz sin pesos o sin justificación. | Sin comparación. | |
| 2. Trade-offs y diseño alternativo* | 25 | Diseño alternativo de un módulo y comparación de lo que gana y paga. | Diseño alternativo sin comparación. | Trade-offs genéricos. | Sin diseño alternativo. | |
| 3. Escalabilidad y stateless* | 25 | Evidencia real de diseño stateless y de varias instancias. | Evidencia parcial. | Afirmación sin evidencia. | No aborda escalabilidad. | |
| 4. Decisión y reconsideración* | 25 | ADR coherente con la matriz y condiciones observables de reconsideración. | Decisión justificada sin condiciones. | Decisión genérica. | Sin decisión. | |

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

**Resumen breve:** comparaste cuatro estilos con criterios del propio proyecto, viste lo que cada uno gana y paga, y registraste una decisión que dice también cuándo dejaría de ser la mejor.

**Dinámica participativa:** cada equipo dice en una frase qué estilo quedó en segundo lugar y qué tendría que cambiar para que gane.

**Metacognición:** ¿qué estilo te parecía mejor antes de la matriz y por qué cambió tu opinión, si cambió?

**Proyección:** en S5 presentarás y sustentarás la arquitectura documentada de la Unidad I: vistas, principios y decisiones.

## Bibliografía

- Cockburn, A. (2005). *Hexagonal architecture*. https://alistair.cockburn.us/hexagonal-architecture/
- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
- Martin, R. C. (2017). *Clean architecture: A craftsman's guide to software structure and design*. Prentice Hall.
- Newman, S. (2021). *Building microservices* (2.ª ed.). O'Reilly Media.
- Richards, M., & Ford, N. (2020). *Fundamentals of software architecture*. O'Reilly Media.
