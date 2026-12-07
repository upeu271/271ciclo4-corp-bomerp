# Unidad 2 - Producto integrado

## Corte U2

El corte de Unidad 2 demuestra que diseño UML, base Oracle administrada y aplicación full-stack funcionan como un solo sistema.

## Dominio de ejemplo

**BomERP: catálogo y ventas de un ERP comercial** (`Categoria`, `Producto`, `Venta`, `DetalleVenta`). Es el ejemplo del docente, no el dominio obligatorio: cada grupo declara el suyo en el [brief](../brief.md).

## Producto integrado U2

**Aplicación full-stack funcional con diseño de integración y base Oracle administrada, optimizada y asegurada.**

## Productos por curso

| Curso | Producto U2 | Archivo |
|---|---|---|
| ADS | Catálogo UML con patrones de diseño e integración aplicados. | [ADS U2](ads-producto.md) |
| BD2 | Base de datos empresarial administrada, optimizada y asegurada. | [BD2 U2](bd2-producto.md) |
| LP2 | Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso. | [LP2 U2](lp2-producto.md) |

## Integración esperada

```mermaid
flowchart TB
    ADS["ADS U2"] --> P["Producto integrado U2"]
    BD2["BD2 U2"] --> P["Producto integrado U2"]
    LP2["LP2 U2"] --> P["Producto integrado U2"]
```

## Evidencia mínima para presentar

- Repositorio con topics académicos.
- Catálogo UML con patrones y diseño de integración.
- Usuarios, roles, privilegios, almacenamiento, auditoría, rendimiento y particiones.
- SPA con navegación, CRUD, formulario cabecera–detalle, JWT, guards e interceptores.
- Pruebas del flujo completo, desde la autenticación hasta la persistencia.
