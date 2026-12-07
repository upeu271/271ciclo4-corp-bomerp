# Unidad 1 - Producto integrado

## Corte U1

El corte de Unidad 1 demuestra que el equipo tiene una base técnica empresarial: arquitectura documentada, motor transaccional Oracle y un backend REST preparado para la SPA.

## Dominio de ejemplo

**BomERP: catálogo y ventas de un ERP comercial** (`Categoria`, `Producto`, `Venta`, `DetalleVenta`). Es el ejemplo del docente, no el dominio obligatorio: cada grupo declara el suyo en el [brief](../brief.md).

## Producto integrado U1

**Arquitectura base documentada, motor transaccional Oracle optimizado y backend REST funcional preparado para la SPA.**

## Productos por curso

| Curso | Producto U1 | Archivo |
|---|---|---|
| ADS | Arquitectura documentada mediante vistas arquitectónicas y principios de diseño aplicados. | [ADS U1](ads-producto.md) |
| BD2 | Motor transaccional Oracle optimizado. | [BD2 U1](bd2-producto.md) |
| LP2 | Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas. | [LP2 U1](lp2-producto.md) |

## Integración esperada

```mermaid
flowchart TB
    ADS["ADS U1"] --> P["Producto integrado U1"]
    BD2["BD2 U1"] --> P["Producto integrado U1"]
    LP2["LP2 U1"] --> P["Producto integrado U1"]
```

## Evidencia mínima para presentar

- Repositorio con topics académicos.
- Contexto, alcance, atributos de calidad y vistas C4 iniciales.
- Esquema, PL/SQL, triggers, excepciones, consultas optimizadas e índices.
- Backend ejecutable con CRUD, objetos relacionados, operación cabecera–detalle, consultas, CORS, logs y pruebas.
- Trazabilidad entre arquitectura, objetos Oracle, endpoints y pruebas.
