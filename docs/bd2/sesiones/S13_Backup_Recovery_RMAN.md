# S13 - Backup y Recovery con RMAN

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Toda base de datos sufrirá alguna vez un incidente: un disco que falla, un borrado ejecutado sobre la tabla equivocada o una actualización masiva sin condición. La pregunta no es si ocurrirá, sino cuánto se perderá y cuánto tardará el negocio en volver a operar. Un respaldo que nunca se restauró es solo una esperanza. En esta sesión configuras y ejecutas respaldos físicos y lógicos, y recuperas la base hasta un instante exacto en un escenario controlado.

### 1.2 Índice

1. Respaldo completo e incremental (L0/L1).
2. Data Pump.
3. Point-In-Time Recovery (PITR).
4. Escenarios reales de recuperación.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Configurar y ejecutar** respaldos físicos y lógicos de la base, y **recuperarla** hasta un punto exacto en un escenario controlado, midiendo cuánto se pierde y cuánto se tarda.

### 1.4 Producto de sesión

RMAN configurado con *autobackup* del archivo de control y retención; respaldo `INCREMENTAL LEVEL 0` y `LEVEL 1` de la base con sus redo archivados; un incidente simulado y su recuperación con `SET UNTIL TIME` verificada fila por fila; exportación de `BOM_VENTAS` con Data Pump a un directorio dentro del volumen y su importación en `BOM_VENTAS_RESTORE`; y la estrategia de respaldo con RPO y RTO medidos.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener la base en `ARCHIVELOG` con la FRA de S9 y el `SAVE STATE` de S7. Leer el caso de 1.6. | Guías de S7 y S9, y esta guía. |
| Clase presencial | La estrategia de respaldo se construye por incrementos: el docente ejecuta en vivo cada respaldo y la recuperación, y cada estudiante la replica en su contenedor. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la recuperación verificada y de la estrategia con RPO y RTO medidos. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: cinco métodos de respaldo y ninguno funcionaba

En 2017, un administrador de GitLab borró por error el directorio de datos de la base de producción. El equipo descubrió entonces que de sus cinco mecanismos de respaldo ninguno estaba funcionando como se creía: algunos fallaban en silencio desde hacía tiempo. Recuperaron la información desde una copia tomada seis horas antes para otro propósito, y perdieron seis horas de datos de sus usuarios.

*Nota.* Adaptado de *Postmortem of database outage of January 31*, por GitLab, 2017, https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/

**Activación de conocimientos previos**

En S9 activaste `ARCHIVELOG`: ¿qué se guarda en la FRA y para qué sirve si no hay un respaldo?

**Comprensión**

¿Qué tendría que haber hecho el equipo, antes del incidente, para saber que sus respaldos funcionaban?

### 1.7 Ubicación en el curso

- Unidad: U3 - Continuidad del negocio y operación empresarial.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Avance del producto en esta sesión: respaldo y recuperación verificados.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Backup y Recovery"] --> B["S14: Monitoreo y diagnóstico"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Respaldo y recuperación de BomERP**

```mermaid
flowchart TB
    DB[("bomerp-oracle-dev: datafiles")] -->|"BACKUP LEVEL 0"| L0["Respaldo completo en la FRA"]
    DB -->|"BACKUP LEVEL 1: solo bloques cambiados"| L1["Respaldo incremental en la FRA"]
    REDO["Redo archivados (S9)"] --> FRA[("/opt/oracle/oradata/fra")]
    L0 --> FRA
    L1 --> FRA
    FRA -->|"RESTORE + RECOVER UNTIL TIME"| PITR["Base en el instante previo al incidente"]
    ESQ["Esquema BOM_VENTAS"] -->|"expdp"| DMP["bom_ventas.dmp en /opt/oracle/oradata/dpdump"]
    DMP -->|"impdp con remap"| RES["BOM_VENTAS_RESTORE"]
```

Lectura del diagrama: RMAN copia los datafiles (completo o solo lo cambiado) a la FRA, donde ya están los redo archivados desde S9. Para volver a un instante, RMAN restaura el último respaldo útil y aplica los redo hasta ese momento. Data Pump, en paralelo, guarda un esquema como archivo portable. Todo destino vive dentro del volumen persistente.

### 2.2 Respaldo completo e incremental (L0/L1)

**RMAN** (Recovery Manager) es la herramienta de Oracle para respaldos **físicos**: copia bloques de los datafiles. Un respaldo **`INCREMENTAL LEVEL 0`** copia todos los bloques usados y es la base de los incrementales. Un **`LEVEL 1`** copia solo los bloques que cambiaron desde el último respaldo, por eso es más pequeño y rápido. `PLUS ARCHIVELOG` agrega los redo archivados, necesarios para recuperar.

### 2.3 Data Pump

**Data Pump** (`expdp` e `impdp`) hace respaldos **lógicos**: exporta objetos y datos de esquemas o tablas a un archivo portable, que puede importarse en otra base, otra versión u otro esquema. No permite volver a un instante, pero sí recuperar una sola tabla o mover datos entre ambientes.

**Tabla 2. RMAN frente a Data Pump**

| | RMAN | Data Pump |
|---|---|---|
| Tipo | Físico (bloques) | Lógico (objetos y filas) |
| Alcance | Base completa, tablespace o datafile | Esquema, tabla o consulta |
| Recupera hasta un instante | Sí, con redo archivados | No: el estado del momento de la exportación |
| Uso típico | Desastre, falla de disco, error masivo | Copiar un esquema, recuperar una tabla, migrar |

### 2.4 Point-In-Time Recovery (PITR)

El **PITR** devuelve la base al estado de un instante exacto: **`RESTORE`** copia los datafiles desde el respaldo y **`RECOVER`** aplica los redo archivados hasta ese instante. Al abrir, `RESETLOGS` inicia una nueva línea de redo: todo lo posterior al instante elegido se descarta. Por eso exige `ARCHIVELOG` y respaldos anteriores al instante.

### 2.5 Escenarios reales de recuperación

**Tabla 3. Incidente, herramienta y métricas**

| Incidente | Herramienta | Qué se recupera |
|---|---|---|
| Falla del disco de datos | RMAN `RESTORE` y `RECOVER` completo | Todo, hasta el último cambio archivado |
| `DELETE` o `UPDATE` masivo por error | RMAN PITR | Todo, hasta el instante previo al error |
| Una tabla borrada en un esquema | Data Pump o PITR de tabla | Solo esa tabla |
| Copiar datos a otro ambiente | Data Pump | El esquema exportado |

El **RPO** (Recovery Point Objective) es cuánto se puede perder, medido en tiempo; el **RTO** (Recovery Time Objective) es cuánto se puede tardar en volver a operar. Ambos se fijan con el negocio y se **miden** en simulacros como el de hoy.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** configuración y ejecución guiadas de respaldos y de una recuperación controlada de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** demostrar, con una recuperación real, que la base puede volver a un instante exacto y cuánto cuesta hacerlo.

**Orientaciones metodológicas:** se construye por incrementos pequeños: un respaldo, su verificación y el siguiente. La recuperación detiene la base: detén el backend de LP2 antes de 3.7. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Configurar RMAN.
- **3.3** Ejecutar el respaldo completo (L0).
- **3.4** Generar un cambio y ejecutar el respaldo incremental (L1).
- **3.5** Validar que los respaldos se pueden restaurar.
- **3.6** Simular el incidente.
- **3.7** Recuperar hasta el instante previo (PITR).
- **3.8** Verificar la recuperación.
- **3.9** Exportar e importar un esquema con Data Pump.
- **3.10** Documentar la estrategia y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker exec -it bomerp-oracle-dev sqlplus / as sysdba
```

```sql
ARCHIVE LOG LIST
SHOW PARAMETER db_recovery_file_dest
SHOW PDBS
```

**Producto del paso:** `Database log mode: Archive Mode`, la FRA en `/opt/oracle/oradata/fra` y `FREEPDB1` en `READ WRITE`.

**Error frecuente:** `Database log mode: No Archive Mode`. Falta el paso 3.7 de S9; sin `ARCHIVELOG` no hay PITR posible.

### 3.2 Configurar RMAN

```powershell
docker exec -it bomerp-oracle-dev rman target /
```

```text
CONFIGURE CONTROLFILE AUTOBACKUP ON;
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
SHOW ALL;
```

El *autobackup* guarda una copia del archivo de control y del archivo de parámetros después de cada respaldo: sin archivo de control, RMAN no sabe qué respaldos existen. La retención marca como obsoletos los respaldos que ya no hacen falta para volver a cualquier instante de los últimos siete días.

**Producto del paso:** `SHOW ALL` muestra `CONTROLFILE AUTOBACKUP ON` y la ventana de 7 días.

### 3.3 Ejecutar el respaldo completo (L0)

```text
BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG;
LIST BACKUP SUMMARY;
```

**Producto del paso:** `Finished backup`, piezas en `/opt/oracle/oradata/fra/FREE/backupset/...` y, en `LIST BACKUP SUMMARY`, filas `LV 0` para los datafiles, filas `A` para los redo archivados y el *autobackup* del archivo de control.

**Error frecuente:** `ORA-19809: limit exceeded for recovery files`. La FRA llegó al límite de S9 (10 GB): revisa el espacio con `SELECT * FROM V$RECOVERY_AREA_USAGE;` y aumenta `DB_RECOVERY_FILE_DEST_SIZE` o elimina respaldos obsoletos con `DELETE OBSOLETE;`.

### 3.4 Generar un cambio y ejecutar el respaldo incremental (L1)

En otra terminal, conectado a la PDB:

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
INSERT INTO BOM_VENTAS.VENTAS (FECHA, ESTADO, TOTAL) VALUES (SYSTIMESTAMP, 'REGISTRADA', 199.90);
COMMIT;
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') AS DESPUES_DEL_CAMBIO_BUENO FROM DUAL;
```

En RMAN:

```text
BACKUP INCREMENTAL LEVEL 1 DATABASE PLUS ARCHIVELOG;
LIST BACKUP SUMMARY;
```

**Producto del paso:** nuevas filas `LV 1`; en la salida, los datafiles que no cambiaron (por ejemplo, los de `PDB$SEED`) aparecen con `skipping datafile ... because it has not changed`. Anota la hora `DESPUES_DEL_CAMBIO_BUENO`.

### 3.5 Validar que los respaldos se pueden restaurar

**Pregunta:** ¿cómo saber que el respaldo sirve sin esperar a necesitarlo, como en el caso de 1.6?

```text
RESTORE DATABASE VALIDATE;
```

`VALIDATE` lee las piezas y comprueba que están completas y sin bloques corruptos, sin escribir nada en la base.

**Producto del paso:** `Finished restore` sin errores: el respaldo existe y es legible.

### 3.6 Simular el incidente

En la sesión de `sqlplus`:

```sql
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') AS ANTES_DEL_INCIDENTE FROM DUAL;
```

Espera unos segundos y ejecuta el "error":

```sql
UPDATE BOM_VENTAS.VENTAS SET TOTAL = 0 WHERE ESTADO = 'REGISTRADA';
COMMIT;
SELECT COUNT(*) FROM BOM_VENTAS.VENTAS WHERE TOTAL = 0;
EXIT;
```

**Producto del paso:** decenas de miles de ventas con total cero y la hora `ANTES_DEL_INCIDENTE` anotada. Ese es el instante al que hay que volver: después de la venta de 3.4, antes del `UPDATE`.

### 3.7 Recuperar hasta el instante previo (PITR)

**Necesidad:** devolver toda la base al instante `ANTES_DEL_INCIDENTE`. Detén el backend de LP2: la base se cerrará.

En RMAN (`docker exec -it bomerp-oracle-dev rman target /`), reemplaza la hora por la tuya:

```text
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
RUN {
  SET UNTIL TIME "TO_DATE('2027-06-15 10:42:05', 'YYYY-MM-DD HH24:MI:SS')";
  RESTORE DATABASE;
  RECOVER DATABASE;
}
ALTER DATABASE OPEN RESETLOGS;
```

Mide el tiempo desde `SHUTDOWN` hasta que la base abre: es tu **RTO** de este escenario.

**Producto del paso:** `Finished restore`, `media recovery complete` y `Statement processed` al abrir con `RESETLOGS`.

**Error frecuente:** `RMAN-06556: datafile 1 must be restored from backup older than SCN ...`. La hora elegida es anterior al respaldo L0: no hay respaldo desde el cual reconstruir ese instante. El punto de recuperación debe estar después del L0 de 3.3.

**Error frecuente:** después de abrir, el backend no conecta y `SHOW PDBS` muestra `FREEPDB1` en `MOUNTED`. Ábrela con `ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;` y repite el `SAVE STATE` de S7.

### 3.8 Verificar la recuperación

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT COUNT(*) AS VENTAS_EN_CERO FROM BOM_VENTAS.VENTAS WHERE TOTAL = 0;
SELECT ID, TO_CHAR(FECHA, 'YYYY-MM-DD HH24:MI:SS') AS FECHA, TOTAL
FROM BOM_VENTAS.VENTAS WHERE TOTAL = 199.90;
```

**Producto del paso:** `VENTAS_EN_CERO` = 0 (el incidente desapareció) y la venta de 199.90 de 3.4 sigue ahí (lo anterior al instante sobrevivió). Levanta el backend y comprueba que la SPA vuelve a mostrar ventas.

Después de `RESETLOGS`, los respaldos anteriores pertenecen a otra línea de redo: ejecuta un nuevo `BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG;` para que la estrategia vuelva a tener un punto de partida.

### 3.9 Exportar e importar un esquema con Data Pump

**Necesidad:** una copia portable de `BOM_VENTAS`, recuperable sin detener la base.

```powershell
docker exec -it bomerp-oracle-dev bash
```

```bash
mkdir -p /opt/oracle/oradata/dpdump
sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT DIRECTORY_PATH FROM DBA_DIRECTORIES WHERE DIRECTORY_NAME = 'DATA_PUMP_DIR';
CREATE OR REPLACE DIRECTORY BOMERP_DPDUMP AS '/opt/oracle/oradata/dpdump';
EXIT;
```

El directorio por defecto, `DATA_PUMP_DIR`, apunta fuera de `/opt/oracle/oradata`: un respaldo ahí se perdería al recrear el contenedor. Por eso se crea `BOMERP_DPDUMP` dentro del volumen, con el mismo criterio que el datafile de S9 y la FRA.

En la misma terminal `bash`:

```bash
expdp system/123456@localhost:1521/FREEPDB1 schemas=BOM_VENTAS directory=BOMERP_DPDUMP dumpfile=bom_ventas.dmp logfile=bom_ventas_exp.log
impdp system/123456@localhost:1521/FREEPDB1 directory=BOMERP_DPDUMP dumpfile=bom_ventas.dmp logfile=bom_ventas_imp.log remap_schema=BOM_VENTAS:BOM_VENTAS_RESTORE
ls -lh /opt/oracle/oradata/dpdump
```

`remap_schema` importa en un esquema nuevo, sin tocar el original: así se verifica que el archivo se puede restaurar.

```sql
SELECT (SELECT COUNT(*) FROM BOM_VENTAS.VENTAS) AS ORIGINAL,
       (SELECT COUNT(*) FROM BOM_VENTAS_RESTORE.VENTAS) AS RESTAURADO
FROM DUAL;
```

**Producto del paso:** `Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed`, la importación terminada y los dos conteos iguales.

**Error frecuente:** el archivo `.dmp` ya no está después de recrear el contenedor. Se exportó a `DATA_PUMP_DIR`, fuera del volumen: usa `BOMERP_DPDUMP`.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Exporta solo la tabla `BOM_CATALOGO.PRODUCTOS` con `tables=` y restáurala en otro esquema.
2. Ejecuta `REPORT OBSOLETE;` y explica qué respaldos marcaría la retención de 7 días.
3. Calcula cuánto ocupa la FRA con `V$RECOVERY_AREA_USAGE` y estima en cuántas semanas se llenaría.

### 3.10 Documentar la estrategia y subir el avance

**Tabla 4. Estrategia de respaldo de BomERP**

| Elemento | Decisión | Justificación |
|---|---|---|
| Modo de la base | `ARCHIVELOG` con FRA persistente | Condición para PITR |
| Respaldo L0 | Semanal | Punto de partida de los incrementales |
| Respaldo L1 | Diario | Respaldos pequeños; menos redo que aplicar al recuperar |
| Redo archivados | Continuos | Permiten llegar a cualquier instante entre respaldos |
| Validación | `RESTORE DATABASE VALIDATE` semanal y un simulacro mensual | Un respaldo no probado no cuenta (caso 1.6) |
| Data Pump | Exportación diaria de `BOM_CATALOGO` y `BOM_VENTAS` | Recuperar una tabla sin detener la base |
| RPO | Medido: hasta el último redo archivado | Anota tu valor |
| RTO | Medido en 3.7 | Anota tu valor |

Agrega en `bd2/` el script `15_respaldo.sql` con los comandos SQL y RMAN de la sesión, y la Tabla 4 en el `README.md`.

```powershell
git add .
git commit -m "S13: RMAN L0/L1, PITR verificado y Data Pump"
git tag s13
git push origin main --tags
```

**Producto del paso:** repositorio con el script, la estrategia y la etiqueta `s13`.

**Evidencia de aprendizaje:** RMAN configurado, respaldos L0 y L1 con su resumen, validación del respaldo, incidente simulado y recuperación PITR verificada, Data Pump con un directorio persistente y la estrategia con RPO y RTO medidos.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diseña y prueba la estrategia de respaldo de **tu proyecto**.

1. Configura RMAN y ejecuta un respaldo L0 y uno L1 después de un cambio real.
2. Valida que los respaldos se pueden restaurar.
3. Simula un incidente propio de tu dominio y recupera la base hasta el instante previo.
4. Exporta tu esquema principal con Data Pump e impórtalo en otro esquema.
5. Documenta la estrategia con RPO y RTO medidos.

### 4.2 Propósito

Demostrar que puedes proteger tu base contra un incidente real y probarlo, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S13_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de RMAN, de la recuperación y de Data Pump, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Cuánto perderías y cuánto tardarías en volver a operar si mañana falla el disco de tu base? ¿Cómo lo sabes?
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
- Los respaldos L0 y L1 se muestran con `LIST BACKUP SUMMARY` y el L1 omite datafiles sin cambios.
- El respaldo se valida antes de usarlo.
- La recuperación PITR se verifica con una consulta que distingue lo que sobrevivió de lo que se descartó.
- Data Pump usa un directorio dentro del volumen persistente y la importación se verifica.
- La estrategia tiene RPO y RTO medidos.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre `RESTORE` y `RECOVER`?
2. ¿Por qué el respaldo L1 omitió algunos datafiles?
3. ¿Por qué hay que hacer un nuevo L0 después de `RESETLOGS`?
4. ¿Cuándo usarías Data Pump en lugar de RMAN?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Respaldo completo e incremental* | 25 | L0 y L1 con resumen, *autobackup*, retención y validación. | Respaldos sin validación. | Solo L0. | Sin respaldo. | |
| 2. Data Pump* | 25 | Exportación e importación verificadas en directorio persistente. | Exportación sin importación verificada. | Exportación en directorio por defecto. | Sin Data Pump. | |
| 3. Point-In-Time Recovery* | 25 | Incidente simulado y recuperación verificada fila por fila. | Recuperación sin verificación completa. | Recuperación completa, no a un instante. | Sin recuperación. | |
| 4. Escenarios y estrategia* | 25 | Estrategia con RPO y RTO medidos y herramienta por escenario. | Estrategia sin medición. | Estrategia genérica. | Sin estrategia. | |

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

**Resumen breve:** respaldaste la base completa y sus cambios, comprobaste que el respaldo se podía leer, borraste el efecto de un error volviendo a un instante exacto y guardaste un esquema como archivo portable.

**Dinámica participativa:** cada estudiante dice su RTO medido y qué lo haría más corto.

**Metacognición:** ¿qué parte de la recuperación te habría paralizado si hubiera sido un incidente real y no un simulacro?

**Proyección:** en S14 monitorearás sesiones, bloqueos, objetos y rendimiento con las vistas administrativas de Oracle.

## Bibliografía

- GitLab. (2017). *Postmortem of database outage of January 31*. https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/
- Oracle. (s. f.). *Oracle Database backup and recovery user's guide*. https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/
- Oracle. (s. f.). *Oracle Database utilities: Data Pump*. https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/
