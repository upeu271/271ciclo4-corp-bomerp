# Lenguaje de Programación II 2027-1

Curso de construcción de la aplicación full-stack: backend REST, SPA, seguridad, optimización, pruebas y estabilización.

**Repositorio:** [upeu271/271ciclo4-corp-bomerp](https://github.com/upeu271/271ciclo4-corp-bomerp)

## Producto del curso

Producto del curso = Producto U3:

```text
Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
```

Resultado esperado del curso: Optimizas, integras y estabilizas la aplicación full-stack y sustentas el Proyecto Integrador.

## Contenido

### U1: Backend REST empresarial

Producto U1: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.

Resultado esperado U1: Desarrollas un backend REST ejecutable, conectado a la base de datos y organizado por capas, con CRUD, objetos relacionados y una operación cabecera–detalle.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S1](sesiones/S01_Arquitectura_Backend_REST_Profesional.md) | Arquitectura backend REST profesional | Proyecto backend | Conexión, verificación, DTO y OpenAPI |
| [S2](sesiones/S02_CRUD_REST_Completo_Entidad_Principal.md) | CRUD REST completo de una entidad principal | Producto | CRUD REST completo con validación y errores |
| [S3](sesiones/S03_Gestion_Objetos_Relacionados_REST_ORM.md) | Gestión de objetos relacionados mediante REST y ORM | Catálogo | Asociación Categoria–Producto |
| [S4](sesiones/S04_Procesamiento_Operaciones_Dominio_Cabeceradetalle.md) | Procesamiento de operaciones del dominio con cabecera–detalle | Ventas | Operación cabecera–detalle transaccional |
| [S5](sesiones/S05_Consultas_Empresariales_Reportes_REST_Integracion.md) | Consultas empresariales, reportes REST e integración con el futuro frontend | Consultas | Filtros, reportes y CORS |
| [S6](sesiones/S06_Evaluacion_Unidad_1.md) | Evaluación de la Unidad I | Backend REST | Sustentación del producto U1 |

### U2: Frontend SPA empresarial seguro

Producto U2: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.

Resultado esperado U2: Construyes una SPA conectada al backend, con navegación, CRUD, formularios transaccionales y seguridad con JWT, guards e interceptores.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S7](sesiones/S07_Creacion_Arquitectura_SPA.md) | Creación y arquitectura de la SPA | SPA | Layout, rutas, servicios y primer CRUD |
| [S8](sesiones/S08_CRUD_Tablas_Dependientes.md) | CRUD de tablas dependientes | SPA | CRUD de tablas dependientes |
| [S9](sesiones/S09_Formularios_Transaccionales_Cabeceradetalle.md) | Formularios transaccionales con cabecera–detalle | SPA | Formularios cabecera–detalle |
| [S10](sesiones/S10_Seguridad_Backend.md) | Seguridad backend | Seguridad | JWT, roles y permisos en el backend |
| [S11](sesiones/S11_Seguridad_Frontend.md) | Seguridad frontend | Seguridad | Login, guards e interceptores |
| [S12](sesiones/S12_Evaluacion_Unidad_2.md) | Evaluación de la Unidad II | SPA segura | Sustentación del producto U2 |

### U3: Proyecto Integrador Full-Stack

Producto U3: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.

Resultado esperado U3: Optimizas, integras y estabilizas la aplicación full-stack y sustentas el Proyecto Integrador.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S13](sesiones/S13_Optimizacion_Preparacion_Produccion.md) | Optimización y preparación para producción | Optimización | Carga diferida, caché y logging |
| [S14](sesiones/S14_Integracion_Estabilizacion.md) | Integración y estabilización | Estabilización | Paginación, auditoría y pruebas end-to-end |
| [S15](sesiones/S15_Evaluacion_Unidad_3.md) | Evaluación de la Unidad III | Full-stack | Sustentación del producto U3 |
| [S16](sesiones/S16_Continuacion_Evaluacion.md) | Continuación de la evaluación de la Unidad III | Cierre | Evaluación final o pendientes |

## Arquitectura

```mermaid
flowchart TB
    U["Usuario"] --> S["BomERP"]
```

## Enlaces

- [Sílabo 2026-2](silabo_lp2_2026_2.md)
- [Guía del Proyecto Integrador](../proyecto-integrador/index.md)
