# Base de Datos II 2027-1

Curso de administración de bases de datos Oracle: PL/SQL, seguridad, optimización, respaldo, recuperación y monitoreo de la base del sistema.

**Repositorio:** [upeu271/271ciclo4-corp-bomerp](https://github.com/upeu271/271ciclo4-corp-bomerp)

## Producto del curso

Producto del curso = Producto U3:

```text
Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
```

Resultado esperado del curso: Garantizas la continuidad del negocio con respaldo, recuperación, monitoreo y diagnóstico, y sustentas el producto final.

## Contenido

### U1: Programación y optimización (Oracle XE)

Producto U1: Motor transaccional Oracle optimizado.

Resultado esperado U1: Implementas lógica transaccional en el servidor y optimizas consultas con PL/SQL, triggers, excepciones, estadísticas e índices.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S1](sesiones/S01_PL_SQL_Aplicado_Negocio.md) | PL/SQL aplicado al negocio | Esquema del catálogo | Tablas, función y procedimientos PL/SQL |
| [S2](sesiones/S02_Triggers_DML_Auditoria.md) | Triggers DML y auditoría | Triggers | Reglas automáticas y auditoría básica |
| [S3](sesiones/S03_Manejo_Excepciones_Robustez.md) | Manejo de excepciones y robustez | Excepciones | Errores controlados y registro |
| [S4](sesiones/S04_Optimizacion_Consultas_SQL.md) | Optimización de consultas SQL | Consultas | Plan de ejecución y estadísticas |
| [S5](sesiones/S05_Indices_Optimizacion.md) | Índices para optimización | Índices | Índices según selectividad |
| [S6](sesiones/S06_Evaluacion_Unidad_1.md) | Evaluación de la Unidad I | Motor transaccional | Sustentación del producto U1 |

### U2: Administración, almacenamiento, seguridad y optimización

Producto U2: Base de datos empresarial administrada, optimizada y asegurada.

Resultado esperado U2: Administras la instancia, los usuarios, el almacenamiento, la seguridad, la auditoría y el rendimiento de la base.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S7](sesiones/S07_Arquitectura_Oracle_Instancia.md) | Arquitectura Oracle e instancia | Instancia | SGA, PGA y procesos |
| [S8](sesiones/S08_Gestion_Usuarios_Roles_Privilegios.md) | Gestión de usuarios, roles y privilegios | Seguridad | Usuarios, roles y mínimo privilegio |
| [S9](sesiones/S09_Administracion_Almacenamiento_Seguridad.md) | Administración del almacenamiento y seguridad | Almacenamiento | Tablespaces, redo, undo y auditoría |
| [S10](sesiones/S10_Optimizacion_Rendimiento.md) | Optimización del rendimiento | Rendimiento | Planes, estadísticas, AWR e índices |
| [S11](sesiones/S11_Particionamiento_Escalabilidad.md) | Particionamiento y escalabilidad | Particiones | Estrategia para tablas de alto volumen |
| [S12](sesiones/S12_Evaluacion_Unidad_2.md) | Evaluación de la Unidad II | Base administrada | Sustentación del producto U2 |

### U3: Continuidad del negocio y operación empresarial

Producto U3: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.

Resultado esperado U3: Garantizas la continuidad del negocio con respaldo, recuperación, monitoreo y diagnóstico, y sustentas el producto final.

| Sesión | Tema (sílabo) | Módulo que se toca | Trabajo principal |
|---|---|---|---|
| [S13](sesiones/S13_Backup_Recovery_RMAN.md) | Backup y recovery con RMAN | Respaldo | RMAN, Data Pump y recuperación |
| [S14](sesiones/S14_Monitoreo_Diagnostico.md) | Monitoreo y diagnóstico | Monitoreo | Sesiones, bloqueos y rendimiento |
| [S15](sesiones/S15_Evaluacion_Unidad_3.md) | Evaluación de la Unidad III | Base resiliente | Sustentación del producto U3 |
| [S16](sesiones/S16_Continuacion_Evaluacion.md) | Continuación de la evaluación de la Unidad III | Cierre | Evaluación final o pendientes |

## Arquitectura

```mermaid
flowchart TB
    U["Usuario"] --> S["BomERP"]
```

## Enlaces

- [Sílabo 2026-2](silabo_bd2_2026_2.md)
- [Guía del Proyecto Integrador](../proyecto-integrador/index.md)
