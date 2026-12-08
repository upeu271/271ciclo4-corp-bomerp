# S12 - Evaluación de la Unidad II

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad II de **Base de Datos II**. El sílabo (sesión 12) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad II (sesiones S7-S11).
2. Presentar y sustentar el producto de la unidad: **Base de datos empresarial administrada, optimizada y asegurada**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad II es:

> Administras la instancia, los usuarios, el almacenamiento, la seguridad, la auditoría y el rendimiento de la base.

El producto completo vive en [`bd2-producto.md`](../../proyecto-integrador/u2/bd2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S7 | Ficha de la instancia: CDB y PDB, memoria (SGA y PGA), procesos de fondo, archivos y estado guardado de la PDB. | Arquitectura de la instancia |
| S8 | Usuarios dueño, de aplicación y de reportes, roles `ROL_BOMERP_APP` y `ROL_BOMERP_REPORTES`, perfil y matriz de privilegios. | Seguridad y mínimo privilegio |
| S9 | Tablespace `TS_BOMERP` con ruta absoluta, FRA, modo `ARCHIVELOG` y políticas de auditoría unificada. | Almacenamiento y auditoría |
| S10 | Estadísticas al día, instantáneas e informe AWR, sentencias costosas en `V$SQL` e índice medido antes y después. | Optimización del rendimiento |
| S11 | Tabla particionada por intervalo mensual, poda verificada, variantes Hash, List y Composite, y `DROP PARTITION` medido. | Particionamiento y escalabilidad |

## 3. Evaluación teórico-práctica (S7-S11)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S7 | Arquitectura de Oracle e instancia | Instancia frente a base de datos, CDB y PDB, SGA y PGA, procesos de fondo, archivos de control, datos y redo. |
| S8 | Gestión de usuarios, roles y privilegios | Privilegios de sistema y de objeto, roles, perfiles, mínimo privilegio, cuentas separadas por uso. |
| S9 | Administración de almacenamiento y seguridad | Tablespaces y datafiles, rutas en el volumen persistente, `ARCHIVELOG`, auditoría unificada. |
| S10 | Optimización del rendimiento | Estadísticas, plan de ejecución, AWR, `V$SQL`, medición antes y después. |
| S11 | Particionamiento y escalabilidad | Range, Interval, Hash, List y Composite, poda de particiones, índices locales, ciclo de vida. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S7, ¿qué pasaba con `FREEPDB1` al reiniciar el contenedor antes de guardar su estado?
2. En S8, ¿por qué `BOMERP_APP` no tiene `DELETE` sobre `VENTAS` y qué error recibe si lo intenta?
3. En S8, ¿qué diferencia hay entre otorgar un privilegio a un usuario y a un rol?
4. En S9, ¿por qué el datafile de `TS_BOMERP` debe estar dentro de `/opt/oracle/oradata`?
5. En S9, ¿qué cambia en la base al activar `ARCHIVELOG` y qué registra la política `POL_AUDITORIA_VENTAS`?
6. En S10, ¿qué diferencia observaste en el plan antes y después de recolectar estadísticas?
7. En S10, ¿cómo encontraste la sentencia más costosa y qué mejora mediste con `IX_VENTAS_FECHA`?
8. En S11, ¿por qué `TO_CHAR(FECHA, ...)` produjo `PARTITION RANGE ALL` y cuánto tardó `DROP PARTITION` frente a `DELETE`?

## 4. Sustentación

**Tabla 3. Distribución de tiempo por integrante**

| Momento | Tiempo | Propósito |
|---|---:|---|
| Presentación técnica | 8 min | Explicar el producto, las decisiones y su evolución. |
| Demo técnica | 5 min | Ejecutar en vivo, con un caso de éxito y uno de error. |
| Preguntas individuales | 5 min | Verificar dominio y aporte propio (Tabla 2). |

**Tabla 4. Entregables obligatorios**

| Entregable | Evidencia mínima | Criterio de aceptación |
|---|---|---|
| Producto de unidad | `bd2-producto.md` adaptado al dominio del equipo | Coherente con el sílabo y con lo ejecutable. |
| Repositorio y documentación | Topics académicos y documentación publicada | Reproducible por otra persona. |
| Sustentación individual | Video pitch (1-3 min) y defensa | Autoría demostrada. |

Criterios mínimos de aceptación:

- Los scripts de S7 a S11 se ejecutan en orden sobre un contenedor nuevo y terminan sin errores.
- La base reinicia con la PDB abierta y los datafiles dentro del volumen persistente.
- La matriz de privilegios se demuestra en vivo con un permiso concedido y uno denegado.
- La auditoría registra una operación real y se muestra la consulta que la evidencia.
- Cada optimización y el particionamiento se sustentan con mediciones antes y después.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`bd2-producto.md`](../../proyecto-integrador/u2/bd2-producto.md); no se duplica aquí.
