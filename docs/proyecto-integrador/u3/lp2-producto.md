# Lenguaje de Programación II - Producto de Unidad 3

**Plantilla-ejemplo del producto.** La estructura es exigible; el contenido de BomERP es el ejemplo y cada equipo lo reemplaza por el de su dominio ([brief](../brief.md)).

## Producto

**Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.**

Optimizas, integras y estabilizas la aplicación full-stack y sustentas el Proyecto Integrador.

## 1. Componentes del producto

**Tabla 1. Componentes mínimos**

| Componente | Rol | Sesión |
|---|---|---|
| Optimización y despliegue | Carga diferida, caché, logging y monitoreo. | S13 |
| Paginación y módulos integrados | Listados de alto volumen. | S14 |
| Auditoría y pruebas end-to-end | Estabilización del flujo principal. | S14 |
| Demostración y sustentación | Defensa técnica del producto. | S15-S16 |

**Figura 1. Producto de la unidad completo**

```mermaid
flowchart TB
    A["SPA segura"] --> B["Optimización"] --> C["Paginación y auditoría"] --> D["Pruebas end-to-end"] --> E["Sustentación"]
```

## 2. Rúbrica de evaluación

**Tabla 2. Rúbrica de evaluación**

| Criterio | Peso | CE / Nivel | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Calificación obtenida |
|---|---:|---|---|---|---|---|---:|
| 1. Aplica Lazy Loading, Code Splitting, caché del navegador y Redis cuando corresponda, logging, monitoreo básico y buenas prácticas de despliegue | 25% | CE023-N2 (cierre) | Build optimizado medido (antes/después), decisión de caché/Redis justificada con criterio medido, logging y monitoreo básico verificados en vivo. | Optimización presente, con la decisión de Redis o el monitoreo incompleto. | Solo una de las piezas (optimización, caché o monitoreo) presente. | No presenta evidencia de optimización ni monitoreo. | |
| 2. Implementa paginación en listados de alto volumen e integra funcionalmente los módulos de la aplicación | 25% | CE023-N2 (cierre) | Listado paginado con agregado correcto verificado, e integración funcional completa (checklist end-to-end) entre todos los módulos. | Uno de los dos presente y verificado; el otro parcial. | Paginación o integración mencionada sin verificación real. | No presenta paginación ni integración funcional verificable. | |
| 3. Incorpora auditoría y ejecuta pruebas end-to-end, corrige errores y estabiliza el sistema | 25% | CE023-N2 (cierre) | Auditoría real sobre al menos 2 acciones, prueba end-to-end en verde contra la base real, y al menos un hallazgo real en la bitácora con su corrección. | Dos de los tres elementos presentes y verificados. | Solo uno de los tres elementos presente. | No presenta auditoría, pruebas end-to-end ni bitácora. | |
| 4. Sustenta exclusivamente el Proyecto Integrador mediante una demostración funcional y defensa técnica | 25% | CG | Sustenta con claridad y profesionalismo su aporte individual, con demostración funcional en vivo y defensa técnica precisa. | Sustenta con solvencia, con detalles menores en la demostración o la defensa. | Sustenta con dificultad; demostración o defensa insuficientes. | No sustenta adecuadamente ni demuestra su aporte individual. | |

Nota final = suma de (`Peso` / 100 × `Puntos de la calificación obtenida`) = ____ / 20.

`CG` = Competencia General "Carácter y Aprendizaje Autónomo" del sílabo.

**Tabla 3. Subaspectos de la sustentación**

| Subaspecto | Qué observa |
|---|---|
| 1. Aporte individual | Cada integrante demuestra lo que construyó. |
| 2. Comunicación y orden | Claridad, estructura, tiempo y lenguaje técnico. |
| 3. Presentación personal y actitud | Puntualidad, vestimenta adecuada, actitud profesional, honestidad y coherencia con los valores institucionales. |
| 4. Repositorio y estándares | Topics académicos, organización y commits ([guía](../index.md)). |
| 5. MkDocs o equivalente | Documentación publicada, navegable y alineada. |
| 6. Pitch o demo ejecutiva | Introducción breve del producto y su avance. |

## 3. Trazabilidad

Los criterios 1 a 3 son cita literal de los criterios de evaluación del producto de la Unidad III del sílabo; el criterio 4 es la sustentación del Proyecto Integrador que el mismo sílabo exige (sesión 15).
