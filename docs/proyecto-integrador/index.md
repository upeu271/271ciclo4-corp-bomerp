# Guía del Proyecto Integrador del Ciclo 4

## 1. Propósito

El Proyecto Integrador del Ciclo 4 articula **Análisis y Diseño de Sistemas de Información, Base de Datos II, Lenguaje de Programación II** alrededor de un mismo sistema.

### Composición de equipos e integración

No todos los integrantes llevan los 3 cursos. Por eso:

- Cada sesión de cada curso se evalúa de forma autónoma; la integración nunca es requisito para aprobar la rúbrica de un curso.
- La integración se evalúa solo en la [sustentación de Unidad 3](u3/guia-sustentacion.md).
- Cada integrante defiende la parte que construyó, según los cursos que lleva.

### Competencia o capacidad del proyecto

Al finalizar, el equipo demuestra que puede diseñar, implementar, operar y defender una aplicación full-stack empresarial: arquitectura técnica, base Oracle administrada, backend REST, SPA, seguridad, pruebas, documentación y sustentación integral.

### Competencias relacionadas

| Código | Curso | Competencia | Relación con el proyecto |
|---|---|---|---|
| CE021 | ADS | Ingeniería de Requerimientos | Evidencia el diseño técnico: arquitectura, UML, decisiones y trazabilidad. |
| CE022 | BD2 | Ingeniería de la Información | Evidencia la base Oracle administrada, segura, optimizada, auditada y resiliente. |
| CE023 | LP2 | Programación | Evidencia el backend REST, la SPA y la integración full-stack. |

## 2. El Proyecto

El producto integrador es una **aplicación full-stack empresarial con diseño técnico profesional y base de datos Oracle administrada**.

El ejemplo del docente es BomERP, que continúa el producto del ciclo 3: `Categoria`, `Producto`, `Venta`, `DetalleVenta` y `Usuario`. Catálogo y Ventas forman el flujo obligatorio; Inventario y Compras se delimitan como módulos futuros sin ampliar la evaluación. Cada equipo declara su propio dominio en el [brief técnico](brief.md).

BD2 no diseña la base desde cero: la administra, la fortalece y la hace operable. ADS diseña, BD2 sostiene los datos y LP2 construye la aplicación.

No se considera proyecto integrador:

- Productos separados sin integración técnica.
- Diseño técnico que no se refleja en la aplicación.
- Base Oracle trabajada como ejercicios aislados.
- Backend y frontend sin trazabilidad con el diseño.

## 3. Evolución del Proyecto

| Curso | Aporte principal | Producto |
|---|---|---|
| ADS | Arquitectura, vistas, dominio, UML, patrones, integraciones, ADRs y trazabilidad. | Diseño Técnico Profesional Documentado. |
| BD2 | PL/SQL, administración Oracle, seguridad, auditoría, optimización, respaldo y monitoreo. | Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente. |
| LP2 | Backend REST modular, SPA segura, optimización, monitoreo, pruebas y estabilización. | Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica. |

### Alineamiento por sesiones

| Sesiones | ADS | BD2 | LP2 | Integración esperada |
|---|---|---|---|---|
| S1-S4 | Fundamentos, C4, SOLID y estilos. | PL/SQL, triggers, excepciones y consultas. | Backend, CRUD, relacionados y cabecera–detalle. | El diseño orienta la base y la API; el primer recurso queda expuesto por REST. |
| S5-S6 | Evaluación U1 de arquitectura (S5). | Índices y evaluación U1 (S6). | Consultas, reportes, CORS y evaluación U1 (S6). | Primer corte integrado: arquitectura, motor transaccional y backend listo para la SPA. |
| S7-S12 | Dominio, clases, UML dinámico, patrones e integración. | Instancia, seguridad, almacenamiento, rendimiento y particiones. | SPA, CRUD dependiente, cabecera–detalle y seguridad. | Segundo corte: diseño, base administrada y aplicación full-stack segura. |
| S13-S15 | Integración, ADRs y trazabilidad. | Respaldo, recuperación y monitoreo. | Optimización, paginación, auditoría y pruebas end-to-end. | Consolidación final con evidencias de diseño, datos, aplicación y operación. |
| S16 | Evaluación final. | Evaluación final. | Evaluación final. | Cierre y verificación individual. |

## 4. Cronograma

| Hito | Momento | Producto esperado |
|---|---|---|
| S2 | [Brief técnico](brief.md) | Alcance declarado. |
| S5/S6 | Primer corte integrado | Arquitectura base documentada, motor transaccional Oracle optimizado y backend REST funcional preparado para la SPA. |
| S12 | Producto intermedio | Aplicación full-stack funcional con diseño de integración y base Oracle administrada, optimizada y asegurada. |
| S15 | Producto final | Aplicación Full-Stack empresarial integrada con diseño técnico profesional documentado y base Oracle resiliente, optimizada, monitoreada y estabilizada. |
| S16 | Cierre individual | Evaluación final individual. |

### Entregables de Unidad 1

Artefactos de referencia: [Producto integrado U1](u1/index.md).

| Curso | Producto U1 | Artefactos mínimos | Evidencia de integración |
|---|---|---|---|
| ADS | Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados. | Contexto, atributos de calidad, C4, SOLID y ADRs. | La arquitectura define componentes y endpoints que LP2 implementa y BD2 soporta. |
| BD2 | Motor transaccional Oracle optimizado. | Tablas, PL/SQL, triggers, excepciones, consultas e índices. | Los objetos Oracle sostienen las reglas y consultas del backend. |
| LP2 | Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas. | Proyecto ejecutable, DTO, OpenAPI, CRUD, cabecera–detalle, consultas, CORS, logs y pruebas. | La API respeta los límites de ADS y usa las estructuras de BD2. |

### Entregables de Unidad 2

Artefactos de referencia: [Producto integrado U2](u2/index.md).

| Curso | Producto U2 | Artefactos mínimos | Evidencia de integración |
|---|---|---|---|
| ADS | Catálogo UML con patrones de diseño e integración aplicados. | Dominio, clases, secuencia, actividad, patrones e integración. | Los modelos orientan servicios, tablas y flujos de la SPA. |
| BD2 | Base de datos empresarial administrada, optimizada y asegurada. | Usuarios, roles, auditoría, rendimiento y particiones. | Oracle sostiene la seguridad y el rendimiento de la aplicación. |
| LP2 | Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso. | SPA con rutas, CRUD, formularios, JWT, guards e interceptores. | La SPA consume endpoints reales con datos consistentes. |

### Entregables de Unidad 3

Artefactos de referencia: [Producto integrado U3](u3/index.md).

| Curso | Producto U3 | Artefactos mínimos | Evidencia de integración |
|---|---|---|---|
| ADS | Diseño Técnico Profesional Documentado. | Arquitectura final, ADRs y matriz de trazabilidad. | El diseño justifica la aplicación y la base. |
| BD2 | Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente. | Respaldo, recuperación, monitoreo y diagnóstico. | Oracle es operable y recuperable. |
| LP2 | Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica. | Optimización, paginación, auditoría y pruebas end-to-end. | El flujo final se ejecuta y se sustenta. |

## 5. Repositorio académico y topics

```text
campus-<campus>
semestre-2027-1
linea-software
tipo-pi
ads
bd2
lp2
seccion-g<N>
grupo-<numero>-<nombre-proyecto>
```

Estándar oficial: [topics para repositorios académicos](https://upeuoficial.github.io/planb/anexos/estandar-topics-repositorios/).

## 6. Producto y evaluación por unidad

**Tabla 1. Producto y evaluación por curso y unidad**

| Curso | Unidad 1 | Unidad 2 | Unidad 3 | Matriz de competencias |
|---|---|---|---|---|
| ADS | [U1](u1/ads-producto.md) | [U2](u2/ads-producto.md) | [U3](u3/ads-producto.md) | [matriz](u1/ads-matriz-competencias.md) |
| BD2 | [U1](u1/bd2-producto.md) | [U2](u2/bd2-producto.md) | [U3](u3/bd2-producto.md) | [matriz](u1/bd2-matriz-competencias.md) |
| LP2 | [U1](u1/lp2-producto.md) | [U2](u2/lp2-producto.md) | [U3](u3/lp2-producto.md) | [matriz](u1/lp2-matriz-competencias.md) |

## 7. Resultado Esperado

Al cierre del ciclo, demuestras que conviertes un diseño técnico profesional en una solución full-stack empresarial operativa: arquitectura, base Oracle y aplicación pertenecen al mismo sistema y evolucionaron de forma coordinada.
