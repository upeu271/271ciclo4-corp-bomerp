# S8 - Gestión de usuarios, roles y privilegios

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando todos se conectan a la base con el mismo usuario poderoso, cualquier error o ataque tiene el máximo alcance posible, y nadie puede decir quién hizo qué. Administrar una base empresarial significa dar a cada persona y a cada aplicación exactamente los permisos que necesita, agruparlos para no repetirlos y poder quitarlos sin romper nada. En esta sesión organizas los accesos de la base con usuarios, roles y el principio de mínimo privilegio.

### 1.2 Índice

1. Usuarios y perfiles.
2. Privilegios de sistema.
3. Privilegios de objetos.
4. Roles.
5. Principio de mínimo privilegio.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Crear y verificar** usuarios, roles y privilegios adecuados para el caso empresarial, aplicando el principio de mínimo privilegio a cada actor que se conecta a la base.

### 1.4 Producto de sesión

Roles `ROL_BOMERP_APP` y `ROL_BOMERP_REPORTES`, usuario `BOMERP_APP` con sus permisos a través de un rol, usuario de solo lectura `BOMERP_REPORTES` con un perfil de contraseña, matriz de privilegios por actor y evidencia de operaciones permitidas y rechazadas con `ORA-01031`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los esquemas `BOM_CATALOGO` y `BOM_VENTAS` de U1. Leer el caso de 1.6. | Guías de U1 y S7, y esta guía. |
| Clase presencial | Los accesos se configuran por incrementos: el docente crea en vivo cada rol y lo prueba, y cada estudiante lo replica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la matriz de privilegios y de una operación rechazada por falta de permiso. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el reporte que borró las ventas

Para conectar una herramienta de reportes, un equipo le entregó el usuario de la aplicación porque "ya tenía acceso a todo". Un analista, probando una consulta, ejecutó un `DELETE` sin `WHERE` sobre la tabla de ventas. La herramienta lo permitió, porque ese usuario podía borrar. Al revisar la auditoría, solo aparecía el usuario de la aplicación: no había forma de saber que había sido la herramienta de reportes.

**Activación de conocimientos previos**

En U1, `BOMERP_APP` recibió `SELECT`, `INSERT` y `UPDATE`, pero no `DELETE`, sobre las ventas: ¿qué regla del negocio protegía esa decisión?

**Comprensión**

¿Qué dos decisiones de acceso habrían evitado el borrado y habrían permitido saber quién lo hizo?

### 1.7 Ubicación en el curso

- Unidad: U2 - Administración, almacenamiento, seguridad y optimización.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial administrada, optimizada y asegurada.
- Avance del producto en esta sesión: accesos organizados por roles con mínimo privilegio.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: Arquitectura e instancia"] --> B["S8: Usuarios, roles y privilegios"] --> C["S9: Almacenamiento y auditoría"] --> D["S10: Rendimiento"] --> E["S11: Particionamiento"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Actores, roles y esquemas**

```mermaid
flowchart TB
    APP["Backend LP2"] -->|"usuario BOMERP_APP"| R1["ROL_BOMERP_APP: lee y escribe, sin borrar ventas"]
    BI["Herramienta de reportes"] -->|"usuario BOMERP_REPORTES"| R2["ROL_BOMERP_REPORTES: solo lectura"]
    R1 --> C[("BOM_CATALOGO")]
    R1 --> V[("BOM_VENTAS")]
    R2 --> C
    R2 --> V
    DUENO["BOM_CATALOGO y BOM_VENTAS: dueños de sus tablas"] -.-> C
    DUENO -.-> V
```

Lectura del diagrama: cada actor se conecta con su propio usuario, y cada usuario recibe sus permisos a través de un rol que describe su función. Los dueños de las tablas no se usan para conectarse desde aplicaciones. Si mañana llega otra herramienta de reportes, se le crea un usuario y se le da el mismo rol.

### 2.2 Usuarios y perfiles

Un **usuario** es una identidad que puede conectarse a la base. Un **perfil** (`PROFILE`) limita sus recursos y su contraseña: intentos fallidos antes de bloquear, vida de la contraseña, sesiones simultáneas. Las cuentas de aplicación y las de personas tienen perfiles distintos.

### 2.3 Privilegios de sistema

Un **privilegio de sistema** permite una acción general: `CREATE SESSION` (conectarse), `CREATE TABLE`, `CREATE PROCEDURE`, o los peligrosos `ANY`, como `SELECT ANY TABLE`. Se otorgan con `GRANT ... TO` y se consultan en `DBA_SYS_PRIVS`. `WITH ADMIN OPTION` permite al receptor otorgarlo a otros: casi nunca se necesita.

### 2.4 Privilegios de objetos

Un **privilegio de objeto** permite una acción sobre un objeto concreto: `SELECT`, `INSERT`, `UPDATE`, `DELETE` sobre una tabla, o `EXECUTE` sobre un procedimiento. Lo otorga el dueño o quien tenga `WITH GRANT OPTION`, y se consulta en `DBA_TAB_PRIVS`. Desde Oracle 23ai también existen privilegios sobre un esquema completo (`GRANT SELECT ANY TABLE ON SCHEMA ...`), útiles cuando un esquema crece con muchas tablas.

### 2.5 Roles

Un **rol** agrupa privilegios con un nombre que describe una función. Se otorgan privilegios al rol y el rol a los usuarios: quitar o agregar un permiso se hace una sola vez, en el rol. `SESSION_ROLES` muestra los roles activos de la sesión y `DBA_ROLE_PRIVS`, a quién se otorgó cada rol.

### 2.6 Principio de mínimo privilegio

El **mínimo privilegio** consiste en dar a cada actor solo lo indispensable para su función, ni un permiso más. Reduce el alcance de un error o de una cuenta comprometida. Se verifica en dos sentidos: lo que el actor debe poder hacer funciona, y lo que no debe hacer falla con `ORA-01031: insufficient privileges`.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** organización guiada de los accesos de BomERP con roles y mínimo privilegio (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar cada actor de la base con los permisos justos y verificados, antes de activar la auditoría en S9.

**Orientaciones metodológicas:** se configura por incrementos pequeños: un rol, sus permisos y una prueba de lo permitido y lo prohibido. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Revisar los privilegios actuales.
- **3.3** Diseñar la matriz de privilegios.
- **3.4** Crear el rol de la aplicación.
- **3.5** Pasar `BOMERP_APP` al rol.
- **3.6** Crear el rol y el usuario de reportes.
- **3.7** Aplicar un perfil de contraseña.
- **3.8** Probar lo permitido y lo prohibido.
- **3.9** Conectar con ADS y LP2.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 200
SELECT USERNAME, ACCOUNT_STATUS, PROFILE FROM DBA_USERS WHERE USERNAME LIKE 'BOM%';
```

**Producto del paso:** `BOM_CATALOGO`, `BOM_VENTAS` y `BOMERP_APP` abiertos, con el perfil `DEFAULT`.

### 3.2 Revisar los privilegios actuales

**Pregunta:** ¿qué puede hacer hoy cada usuario?

```sql
SELECT GRANTEE, PRIVILEGE FROM DBA_SYS_PRIVS WHERE GRANTEE LIKE 'BOM%' ORDER BY GRANTEE, PRIVILEGE;

SELECT GRANTEE, OWNER, TABLE_NAME, PRIVILEGE FROM DBA_TAB_PRIVS
WHERE GRANTEE = 'BOMERP_APP' ORDER BY OWNER, TABLE_NAME, PRIVILEGE;
```

**Producto del paso:** `BOMERP_APP` solo tiene `CREATE SESSION` como privilegio de sistema, y privilegios de objeto otorgados uno por uno sobre cada tabla y procedimiento desde U1.

### 3.3 Diseñar la matriz de privilegios

**Pregunta:** ¿qué necesita cada actor, según su función?

**Tabla 2. Matriz de privilegios por actor**

| Objeto | `BOMERP_APP` (backend) | `BOMERP_REPORTES` (reportes) | Dueños |
|---|---|---|---|
| `CATEGORIAS`, `PRODUCTOS` | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | `SELECT` | Todo |
| `VENTAS`, `DETALLE_VENTAS` | `SELECT`, `INSERT`, `UPDATE` (sin `DELETE`) | `SELECT` | Todo |
| `PRODUCTO_AUDITORIA`, `LOG_ERRORES` | Nada | `SELECT` | Todo |
| Procedimientos y funciones del catálogo | `EXECUTE` | Nada | Todo |
| Conectarse | `CREATE SESSION` | `CREATE SESSION` | No se conectan desde aplicaciones |

**Producto del paso:** la matriz completada para tu proyecto, con la razón de cada permiso.

### 3.4 Crear el rol de la aplicación

```sql
CREATE ROLE ROL_BOMERP_APP;

GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.CATEGORIAS TO ROL_BOMERP_APP;
GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.PRODUCTOS TO ROL_BOMERP_APP;
GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.VENTAS TO ROL_BOMERP_APP;
GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.DETALLE_VENTAS TO ROL_BOMERP_APP;
GRANT EXECUTE ON BOM_CATALOGO.FN_VALOR_INVENTARIO_PRODUCTO TO ROL_BOMERP_APP;
GRANT EXECUTE ON BOM_CATALOGO.SP_REGISTRAR_PRODUCTO TO ROL_BOMERP_APP;
GRANT EXECUTE ON BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO TO ROL_BOMERP_APP;
```

**Producto del paso:** el rol con los permisos de la columna `BOMERP_APP` de la Tabla 2.

### 3.5 Pasar `BOMERP_APP` al rol

**Necesidad:** que los permisos del backend vivan en un solo lugar. Primero se otorga el rol y después se retiran los permisos directos, para que el backend nunca quede sin acceso.

```sql
GRANT ROL_BOMERP_APP TO BOMERP_APP;

REVOKE SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.CATEGORIAS FROM BOMERP_APP;
REVOKE SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.PRODUCTOS FROM BOMERP_APP;
REVOKE SELECT, INSERT, UPDATE ON BOM_VENTAS.VENTAS FROM BOMERP_APP;
REVOKE SELECT, INSERT, UPDATE ON BOM_VENTAS.DETALLE_VENTAS FROM BOMERP_APP;
REVOKE EXECUTE ON BOM_CATALOGO.FN_VALOR_INVENTARIO_PRODUCTO FROM BOMERP_APP;
REVOKE EXECUTE ON BOM_CATALOGO.SP_REGISTRAR_PRODUCTO FROM BOMERP_APP;
REVOKE EXECUTE ON BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO FROM BOMERP_APP;

SELECT GRANTEE, TABLE_NAME, PRIVILEGE FROM DBA_TAB_PRIVS WHERE GRANTEE = 'BOMERP_APP';
SELECT GRANTEE, GRANTED_ROLE, DEFAULT_ROLE FROM DBA_ROLE_PRIVS WHERE GRANTEE = 'BOMERP_APP';
```

Reinicia el backend de LP2 y comprueba que sigue funcionando: `GET /api/v1/productos` y el registro de una venta.

**Producto del paso:** `BOMERP_APP` sin permisos de objeto directos, con `ROL_BOMERP_APP` como rol por defecto, y el backend respondiendo igual que antes.

**Error frecuente:** el backend arranca con `ORA-00942: table or view does not exist`. Se retiraron los permisos directos antes de otorgar el rol, o el rol no quedó como `DEFAULT_ROLE = YES`.

**Error frecuente:** un `REVOKE` responde `ORA-01927: cannot REVOKE privileges you did not grant`. Ese permiso nunca se otorgó en tu base (por ejemplo, si no hiciste el paso 3.8 de S1): no hay nada que retirar; continúa con el siguiente.

### 3.6 Crear el rol y el usuario de reportes

```sql
CREATE ROLE ROL_BOMERP_REPORTES;

GRANT SELECT ON BOM_CATALOGO.CATEGORIAS TO ROL_BOMERP_REPORTES;
GRANT SELECT ON BOM_CATALOGO.PRODUCTOS TO ROL_BOMERP_REPORTES;
GRANT SELECT ON BOM_CATALOGO.PRODUCTO_AUDITORIA TO ROL_BOMERP_REPORTES;
GRANT SELECT ON BOM_CATALOGO.LOG_ERRORES TO ROL_BOMERP_REPORTES;
GRANT SELECT ON BOM_VENTAS.VENTAS TO ROL_BOMERP_REPORTES;
GRANT SELECT ON BOM_VENTAS.DETALLE_VENTAS TO ROL_BOMERP_REPORTES;

CREATE USER BOMERP_REPORTES IDENTIFIED BY "Reportes2027";
GRANT CREATE SESSION TO BOMERP_REPORTES;
GRANT ROL_BOMERP_REPORTES TO BOMERP_REPORTES;
```

**Producto del paso:** el usuario `BOMERP_REPORTES` con permisos de solo lectura a través de su rol.

### 3.7 Aplicar un perfil de contraseña

**Necesidad:** que una cuenta de reportes no admita intentos ilimitados de contraseña.

```sql
CREATE PROFILE PERFIL_BOMERP_CONSULTA LIMIT
    FAILED_LOGIN_ATTEMPTS 5
    PASSWORD_LOCK_TIME 1/24
    PASSWORD_LIFE_TIME 90
    SESSIONS_PER_USER 3;

ALTER USER BOMERP_REPORTES PROFILE PERFIL_BOMERP_CONSULTA;

SELECT USERNAME, PROFILE FROM DBA_USERS WHERE USERNAME = 'BOMERP_REPORTES';
```

`PASSWORD_LOCK_TIME 1/24` bloquea la cuenta una hora (un veinticuatroavo de día) después de cinco intentos fallidos.

**Producto del paso:** `BOMERP_REPORTES` con el perfil `PERFIL_BOMERP_CONSULTA`.

**Error frecuente:** `SESSIONS_PER_USER` no se aplica. Ese límite de recursos solo se hace cumplir con `RESOURCE_LIMIT` en `TRUE`; los límites de contraseña sí se aplican siempre. Revísalo con `SHOW PARAMETER resource_limit`.

### 3.8 Probar lo permitido y lo prohibido

En otra terminal, conéctate como cada actor:

```powershell
docker exec -it bomerp-oracle-dev sqlplus BOMERP_REPORTES/Reportes2027@localhost:1521/FREEPDB1
```

```sql
SELECT * FROM SESSION_ROLES;
SELECT COUNT(*) FROM BOM_VENTAS.VENTAS;
UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 1 WHERE ID = 1;
DELETE FROM BOM_VENTAS.VENTAS WHERE ID = 1;
EXIT;
```

```powershell
docker exec -it bomerp-oracle-dev sqlplus BOMERP_APP/123456@localhost:1521/FREEPDB1
```

```sql
SELECT * FROM SESSION_ROLES;
UPDATE BOM_CATALOGO.PRODUCTOS SET STOCK = STOCK WHERE ID = 1;
ROLLBACK;
DELETE FROM BOM_VENTAS.VENTAS WHERE ID = 1;
SELECT COUNT(*) FROM BOM_CATALOGO.LOG_ERRORES;
EXIT;
```

**Tabla 3. Resultados esperados**

| Usuario | Operación | Resultado |
|---|---|---|
| `BOMERP_REPORTES` | Contar ventas | Responde el total |
| `BOMERP_REPORTES` | Cambiar un precio | `ORA-01031: insufficient privileges` |
| `BOMERP_REPORTES` | Borrar una venta | `ORA-01031` |
| `BOMERP_APP` | Actualizar un producto | `1 row updated.` |
| `BOMERP_APP` | Borrar una venta | `ORA-01031`: una venta se anula, no se borra |
| `BOMERP_APP` | Leer `LOG_ERRORES` | `ORA-00942`: no la necesita y ni siquiera la ve |

**Producto del paso:** la tabla con tus resultados. El caso de 1.6 ya no es posible: la herramienta de reportes tiene su propio usuario, que no puede escribir.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Equivoca cinco veces la contraseña de `BOMERP_REPORTES` y desbloquea la cuenta con `ALTER USER ... ACCOUNT UNLOCK`.
2. Crea una vista `BOM_VENTAS.V_VENTAS_DIARIAS` y da a reportes acceso solo a la vista, no a las tablas.
3. Prueba `GRANT SELECT ANY TABLE ON SCHEMA BOM_VENTAS TO ROL_BOMERP_REPORTES` y compara con los permisos tabla por tabla.

### 3.9 Conectar con ADS y LP2

**Tabla 4. Matriz de integración BD2, ADS y LP2**

| Decisión BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| `BOMERP_APP` sin `DELETE` sobre ventas | Una venta se anula (glosario de ADS S6) | `PATCH /ventas/{id}/anular`; no existe un `DELETE` de ventas |
| Un usuario por actor | Seguridad y auditabilidad (ADS S1) | El backend usa su propio usuario; la auditoría de S9 lo distinguirá de reportes |
| Roles en la base, roles en Keycloak | Mínimo privilegio en todas las capas | `ADMIN`, `SUPERVISOR` y `VENDEDOR` de LP2 S10 controlan la API; los roles de Oracle controlan la base |

**Producto del paso:** la matriz con tus decisiones.

### 3.10 Documentar y subir el avance

Agrega en `bd2/` el script `11_roles_privilegios.sql` y en el `README.md` la Tabla 2 y la Tabla 3.

```powershell
git add .
git commit -m "S8: roles, usuarios y minimo privilegio"
git tag s08
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s08`.

**Evidencia de aprendizaje:** matriz de privilegios, roles creados, `BOMERP_APP` migrado a su rol sin interrumpir el backend, usuario de reportes con perfil y las operaciones permitidas y rechazadas.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Organiza los accesos de la base de **tu proyecto**.

1. Revisa los privilegios actuales de tus usuarios y diseña la matriz de privilegios por actor.
2. Crea un rol para la aplicación y pasa a él al usuario técnico, sin interrumpir el backend.
3. Crea un rol y un usuario de solo lectura para reportes.
4. Aplica un perfil de contraseña a las cuentas de consulta.
5. Demuestra para cada actor una operación permitida y una rechazada.

### 4.2 Propósito

Demostrar que puedes aplicar el mínimo privilegio a los actores de tu base, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S08_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué gana la base al otorgar permisos a roles y no a usuarios? ¿Por qué el usuario técnico no debe ser dueño de las tablas?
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
- La matriz de privilegios justifica cada permiso por la función del actor.
- Los permisos se otorgan a roles, no directamente a usuarios.
- El usuario técnico pasó a su rol sin interrumpir la aplicación.
- Hay un usuario de solo lectura con perfil de contraseña.
- Cada actor tiene evidencia de una operación permitida y una rechazada.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un privilegio de sistema y uno de objeto?
2. ¿Por qué se otorgó el rol antes de retirar los permisos directos?
3. ¿Qué evita el perfil de contraseña?
4. ¿Por qué `BOMERP_APP` no puede borrar ventas?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Matriz de privilegios* | 25 | Cada permiso justificado por la función del actor, con lo que se niega. | Matriz completa con justificación parcial. | Matriz sin justificación. | Sin matriz. | |
| 2. Roles y privilegios* | 25 | Permisos agrupados en roles y otorgados a usuarios, sin permisos directos sobrantes. | Roles correctos con permisos directos sobrantes. | Permisos solo directos. | Sin roles. | |
| 3. Usuarios y perfiles* | 25 | Usuario por actor, migración sin interrupción y perfil de contraseña aplicado. | Usuarios correctos sin perfil. | Un solo usuario para varios actores. | Sin usuarios propios. | |
| 4. Verificación del mínimo privilegio* | 25 | Operaciones permitidas y rechazadas demostradas para cada actor. | Evidencia de un solo actor. | Solo operaciones permitidas. | Sin verificación. | |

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

**Resumen breve:** cada actor de la base tiene ahora su propio usuario y un rol con los permisos justos, verificados en lo que puede y en lo que no puede hacer.

**Dinámica participativa:** en una ronda, cada estudiante muestra un `ORA-01031` de su prueba y explica qué decisión lo produjo.

**Metacognición:** ¿qué permiso habías dado "por si acaso" en U1 y hoy decidiste quitar?

**Proyección:** en S9 activarás la auditoría para registrar quién accede y qué hace, y revisarás el almacenamiento físico de la base.

## Bibliografía

- Oracle. (s. f.). *Oracle Database security guide: Managing security for Oracle Database users and configuring privilege and role authorization*. https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/
- Oracle. (s. f.). *Oracle Database SQL language reference: GRANT and CREATE PROFILE*. https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/
