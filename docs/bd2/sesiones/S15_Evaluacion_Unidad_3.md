# S15 - Evaluación de la Unidad III

## 1. Propósito de la evaluación

Esta sesión no enseña contenido nuevo: cierra la Unidad III de **Base de Datos II**. El sílabo (sesión 15) define dos actividades:

1. Resolver la evaluación teórico-práctica de los temas de la Unidad III (sesiones S13-S14).
2. Presentar y sustentar el producto de la unidad: **Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente**.

## 2. Producto evaluado

Del sílabo, el producto de la Unidad III es:

> Garantizas la continuidad del negocio con respaldo, recuperación, monitoreo y diagnóstico, y sustentas el producto final.

El producto completo vive en [`bd2-producto.md`](../../proyecto-integrador/u3/bd2-producto.md).

### Lo que acumulaste sesión por sesión

**Tabla 1. De la sesión al producto evaluado**

| Sesión | Qué produjiste en tu proyecto | Dónde queda en el producto |
|---|---|---|
| S1-S6 | PL/SQL de negocio, triggers de auditoría, excepciones, planes de ejecución e índices medidos. | Motor transaccional (Unidad I) |
| S7-S12 | Instancia, usuarios y roles, almacenamiento con `ARCHIVELOG`, auditoría unificada, rendimiento y particionamiento. | Base administrada y asegurada (Unidad II) |
| S13 | RMAN L0 y L1, validación del respaldo, PITR verificado, Data Pump en directorio persistente y estrategia con RPO y RTO. | Continuidad del negocio |
| S14 | Sesiones, bloqueo diagnosticado y resuelto, objetos y espacio, métricas y el chequeo diario `16_monitoreo.sql`. | Operación y monitoreo |

## 3. Evaluación teórico-práctica (S13-S14)

El docente puede tomarla escrita, oral o mixta.

**Tabla 2. Temario**

| Sesión | Tema | Qué puede evaluar el docente |
|---|---|---|
| S13 | Backup y Recovery con RMAN | L0 frente a L1, `PLUS ARCHIVELOG`, `RESTORE` frente a `RECOVER`, `RESETLOGS`, Data Pump, RPO y RTO. |
| S14 | Monitoreo y diagnóstico | Vistas `V$` y `DBA_`, `BLOCKING_SESSION`, eventos de espera, `V$SYSMETRIC`, `V$SQL`, herramientas de monitoreo. |

Preguntas de referencia (el docente puede formular equivalentes):

1. En S13, ¿por qué el respaldo L1 omitió algunos datafiles y qué respaldó?
2. En S13, ¿qué hora elegiste en `SET UNTIL TIME` y qué consulta demostró que la venta de 199.90 sobrevivió y el `UPDATE` no?
3. En S13, ¿por qué hiciste un nuevo L0 después de `RESETLOGS`?
4. En S13, ¿por qué no se usó `DATA_PUMP_DIR` y cómo verificaste la importación?
5. En S14, ¿cómo encontraste la sesión que bloqueaba la anulación de la SPA y por qué no se mata la que espera?
6. En S14, ¿por qué hay sesiones `INACTIVE` de `BOMERP_APP` y cuándo serían un problema?
7. En S14, ¿qué umbrales tiene tu chequeo diario y qué acción corresponde a cada uno?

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

- Los scripts de S13 y S14 se ejecutan sobre la base y terminan sin errores.
- Se demuestra en vivo una recuperación o se presenta su evidencia completa con RPO y RTO medidos.
- Se provoca y diagnostica un bloqueo desde la aplicación durante la sustentación.
- El chequeo diario se ejecuta en vivo y sus resultados se interpretan.
- Todos los archivos de datos, respaldos y exportaciones están dentro del volumen persistente.
- Cada integrante responde individualmente al menos una pregunta de la Tabla 2.

## 5. Rúbrica de evaluación

La rúbrica (criterios cita literal del sílabo) vive en [`bd2-producto.md`](../../proyecto-integrador/u3/bd2-producto.md); no se duplica aquí.
