---
title: "Prácticas · Modificación de datos y transacciones"
weight: 11
bookToc: true
---

# Tema 5 · Prácticas: modificación de datos y transacciones
{{< ra "RA2:g" "RA5:a,b,c,d,f,g,h" >}}

| Práctica | Tipo | Nivel | CE principales |
|---|---|---|---|
| [5.1 Altas, cambios y bajas en EduGest](#práctica-51--altas-cambios-y-bajas-en-edugest) | Guiada | ●○○ | RA5.a, RA5.b |
| [5.2 Copias, históricos e INSERT … SELECT](#práctica-52--copias-históricos-e-insert--select) | Guiada | ●●○ | RA5.c |
| [5.3 Modificaciones con subconsultas](#práctica-53--modificaciones-con-subconsultas) | Autónoma | ●●○ | RA5.b-d |
| [5.4 Laboratorio de transacciones](#práctica-54--laboratorio-de-transacciones) | Guiada | ●●○ | RA5.f, RA5.g |
| [5.5 Dos sesiones, un dato: concurrencia y bloqueos](#práctica-55--dos-sesiones-un-dato-concurrencia-y-bloqueos) | Guiada | ●●● | RA5.d, RA5.h |
| [5.6 Carga de notas con MERGE](#práctica-56--carga-de-notas-con-merge) | Autónoma | ●●○ | RA5.b, RA5.c |
| [Proyecto EduGest · Tema 5](#proyecto-edugest--tema-5-modificación-de-datos) | Proyecto | ●●● | RA5 completo |

> [!IMPORTANT]
> Antes de **cada** práctica, restaura EduGest ejecutando los scripts 01 y 02 del [proyecto](/guia/proyecto-edugest#4-scripts-descargables). Los números de filas afectadas que se indican suponen los datos originales.

---

## Práctica 5.1 · Altas, cambios y bajas en EduGest

{{< practica num="5.1" tipo="Guiada" duracion="2 sesiones" nivel="1" ra="RA5: a, b" sgbd="Oracle 26ai · SQL Developer" entrega="p8_1.sql + capturas de la rejilla" >}}

{{< teoria "5.1" >}}

#### Objetivo

Insertar, modificar y borrar datos con {{< g "sql" "SQL" >}} y con la herramienta gráfica, comprobando en cada paso el efecto de las restricciones y la necesidad de confirmar los cambios.

#### Paso a paso: las tres operaciones con un ejemplo

{{% steps %}}

1. **Mira cómo cambia la tabla con cada sentencia.** Tabla `ALUMNO` de partida (dos filas):

    | id_alumno | nombre | telefono | cod_grupo |
    |:-:|---|---|---|
    | 1 | Adrián | 611000111 | 1DAM |
    | 2 | Rubén | NULL | NULL |

    | Sentencia | Qué cambia |
    |---|---|
    | `INSERT INTO alumno (nombre, telefono, cod_grupo) VALUES ('Marina', '622000222', '1DAM');` | Aparece la fila 3 (el `id` lo pone Oracle) |
    | `UPDATE alumno SET cod_grupo = '1DAM' WHERE cod_grupo IS NULL;` | Rubén pasa a 1DAM |
    | `DELETE FROM alumno WHERE id_alumno = 3;` | Desaparece Marina |

2. **Comprueba antes de modificar.** Ejecuta primero un `SELECT` con el mismo `WHERE`: te dice cuántas filas vas a tocar.

    ```sql
    SELECT COUNT(*) FROM alumno WHERE cod_grupo IS NULL;   -- 1
    UPDATE alumno SET cod_grupo = '1DAM' WHERE cod_grupo IS NULL;   -- 1 row updated
    ```

3. **Recuerda que nadie más ve tus cambios hasta el `COMMIT`:**

    ```mermaid
    sequenceDiagram
      participant S1 as Tu sesión
      participant BD as Base de datos
      participant S2 as Otra sesión
      S1->>BD: INSERT Marina
      S2->>BD: SELECT … Marina
      BD-->>S2: no aparece
      S1->>BD: COMMIT
      S2->>BD: SELECT … Marina
      BD-->>S2: ahora sí aparece
    ```

4. **Lee el error cuando una restricción te frena** y relaciónalo con su regla (como en la práctica 3.1).

{{% /steps %}}

#### Desarrollo

{{% steps %}}

1. **Alta de una alumna.** Fíjate en que no indicamos `id_alumno`:

    ```sql
    INSERT INTO alumno (nia, dni, nombre, apellidos, fecha_nacimiento, email, localidad, cod_grupo)
    VALUES ('10452001', '48123456J', 'Marina', 'López Ortega', DATE '2007-03-14',
            'marinalopez@alu.edugest.es', 'Alicante', '1DAM');

    SELECT id_alumno, nombre, apellidos FROM alumno WHERE nia = '10452001';
    ```

    El identificador generado debe ser **1001**, porque la columna identidad empieza en ese valor.

2. **Comprueba el aislamiento.** Abre una **segunda conexión** (otra hoja de trabajo con *Nueva sesión*, `Ctrl+Mayús+N`, o SQLcl) y busca a Marina. **No aparece**: el cambio no está confirmado. Vuelve a la primera sesión y ejecuta `COMMIT;`. Repite la consulta en la segunda: ahora sí aparece.

3. **Matricúlala** en Bases de datos de DAM para 2026-27:

    ```sql
    INSERT INTO matricula (id_alumno, id_modulo, curso_academico, fecha_matricula)
    VALUES (1001, (SELECT id_modulo FROM modulo WHERE codigo = '0484' AND cod_ciclo = 'DAM'),
            '2026-27', DATE '2026-09-10');
    ```

    ¿Qué valor ha tomado `convocatoria`? ¿Y `nota_final`? ¿Por qué?

4. **Prueba las restricciones** con estas inserciones incorrectas y anota el error de cada una:

    ```sql
    -- a) Matrícula duplicada (mismo alumno, módulo y curso)
    INSERT INTO matricula (id_alumno, id_modulo, curso_academico) VALUES (1001, 2, '2026-27');
    -- b) Curso académico con formato incorrecto
    INSERT INTO matricula (id_alumno, id_modulo, curso_academico) VALUES (1001, 3, '2026/27');
    -- c) Nota fuera de rango
    UPDATE matricula SET nota_final = 11 WHERE id_alumno = 1001;
    ```

5. **Modifica** el teléfono de Marina y el grupo de los tres alumnos sin grupo:

    ```sql
    UPDATE alumno SET telefono = '612345678' WHERE id_alumno = 1001;     -- 1 fila
    SELECT id_alumno, nombre FROM alumno WHERE cod_grupo IS NULL;       -- comprobar antes: 3 filas
    UPDATE alumno SET cod_grupo = '1DAW' WHERE cod_grupo IS NULL;       -- 3 filas
    ```

6. **Edita con la rejilla.** Abre la tabla `ALUMNO` → pestaña *Datos*, cambia la localidad de Marina a «Elche» y pulsa *Confirmar* (`F11`). Abre el *Log de sentencias* (*Ver → Log*) y observa el `UPDATE` que ha generado la herramienta.

7. **Borra** a Marina. ¿Qué pasa con su matrícula? Consulta antes las claves ajenas en `USER_CONSTRAINTS`:

    ```sql
    DELETE FROM alumno WHERE id_alumno = 1001;
    SELECT COUNT(*) FROM matricula WHERE id_alumno = 1001;   -- 0: borrada en cascada
    COMMIT;
    ```

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] El paso 4 produce ORA-00001 (`UQ_MATRICULA`), ORA-02290 (`CK_MATRICULA_CURSO`) y ORA-02290 (`CK_MATRICULA_NOTA`).
- [ ] La matrícula del paso 3 tiene `convocatoria = 1` (valor por defecto) y `nota_final` a `NULL`.
- [ ] Tras el paso 7, `SELECT COUNT(*) FROM alumno;` devuelve 32.
{{% /comprobacion %}}

#### Errores habituales

> [!WARNING]
> - Si la segunda sesión **se queda colgada** en el paso 5 o 6, es que intenta modificar una fila bloqueada por la primera sesión, que aún no ha hecho `COMMIT`. Lo estudiarás en la práctica 5.5.
> - Cerrar SQL Developer con cambios pendientes muestra un aviso para confirmarlos o deshacerlos. **Lee el aviso.**

---

## Práctica 5.2 · Copias, históricos e INSERT … SELECT

{{< practica num="5.2" tipo="Guiada" duracion="1 sesión" nivel="2" ra="RA5: c" sgbd="Oracle 26ai · EDUGEST" entrega="p8_2.sql" >}}

{{< teoria "5.2" >}}

#### Objetivo

Guardar en tablas el resultado de consultas: copias de seguridad rápidas, tablas de histórico y tablas de resumen.

#### Paso a paso: copiar antes de tocar

{{% steps %}}

1. **Haz una copia con `CREATE TABLE … AS SELECT` (CTAS):**

    ```sql
    CREATE TABLE bak_matricula AS SELECT * FROM matricula;
    SELECT COUNT(*) FROM bak_matricula;   -- mismas filas que matricula
    ```

    | Se copia | No se copia |
    |---|---|
    | Columnas, tipos y filas | Clave primaria, claves ajenas, `CHECK` e índices |
    | Los `NOT NULL` | Los comentarios |

2. **Carga una tabla con el resultado de una consulta (`INSERT … SELECT`).** Ejemplo: resumen por grupo.

    ```sql
    INSERT INTO resumen_grupo (cod_grupo, alumnos)
    SELECT cod_grupo, COUNT(*) FROM alumno GROUP BY cod_grupo;
    ```

    | cod_grupo | alumnos |
    |---|:-:|
    | 1DAM | 12 |
    | 1DAW | 10 |
    | 2DAM | 8 |

    {{< grafico tipo="barras" titulo="Contenido de resumen_grupo (ejemplo)" datos="1DAM=12;1DAW=10;2DAM=8" unidad="alumnos" >}}

3. **Simula un desastre y recupera:**

    ```mermaid
    flowchart LR
      A[CTAS: copia] --> B[DELETE sin WHERE + COMMIT] --> C[INSERT … SELECT desde la copia] --> D[Datos recuperados]
    ```

{{% /steps %}}

#### Desarrollo

{{< ilustra id="insert-select" alt="INSERT SELECT: de la tabla alumno se eligen con una consulta las filas de 2DAW y se copian en la tabla historico. Las originales siguen en alumno." pie="La consulta elige las filas y el INSERT las copia; no se mueven, se duplican." >}}

{{% steps %}}

1. **Copia de seguridad con CTAS** antes de un cambio delicado:

    ```sql
    CREATE TABLE bak_matricula AS SELECT * FROM matricula;
    SELECT COUNT(*) FROM bak_matricula;     -- 143
    ```

    Compara las restricciones de `MATRICULA` y de `BAK_MATRICULA` en `USER_CONSTRAINTS`. ¿Cuáles se han copiado?

2. **Tabla de histórico** con su propio diseño y carga con `INSERT ... SELECT`:

    ```sql
    CREATE TABLE historico_nota (
        curso_academico  CHAR(7),
        nia              CHAR(8),
        alumno           VARCHAR2(130),
        cod_ciclo        VARCHAR2(5),
        cod_modulo       CHAR(4),
        nota_final       NUMBER(4,2),
        fecha_archivo    DATE DEFAULT SYSDATE,
        CONSTRAINT pk_historico_nota PRIMARY KEY (curso_academico, nia, cod_ciclo, cod_modulo)
    );

    INSERT INTO historico_nota (curso_academico, nia, alumno, cod_ciclo, cod_modulo, nota_final)
    SELECT m.curso_academico, a.nia, a.apellidos || ', ' || a.nombre, mo.cod_ciclo, mo.codigo, m.nota_final
    FROM   matricula m
           JOIN alumno a  ON a.id_alumno  = m.id_alumno
           JOIN modulo mo ON mo.id_modulo = m.id_modulo
    WHERE  m.curso_academico = '2025-26';
    -- 143 filas creadas
    COMMIT;
    ```

3. **Tabla de resumen** para el cuadro de mando:

    ```sql
    CREATE TABLE resumen_grupo AS
    SELECT a.cod_grupo,
           COUNT(*)                                          AS matriculas,
           SUM(CASE WHEN m.nota_final >= 5 THEN 1 ELSE 0 END) AS aprobadas,
           ROUND(AVG(m.nota_final), 2)                       AS media,
           SYSDATE                                           AS calculado
    FROM   matricula m JOIN alumno a ON a.id_alumno = m.id_alumno
    GROUP  BY a.cod_grupo;

    SELECT cod_grupo, matriculas, aprobadas, media FROM resumen_grupo ORDER BY cod_grupo;
    ```

    | COD_GRUPO | MATRICULAS | APROBADAS | MEDIA |
    |---|---|---|---|
    | 1ASIR | 25 | 21 | 7.07 |
    | 1DAM | 35 | 27 | 6.4 |
    | 1DAW | 30 | 24 | 6.19 |
    | 2DAM | 33 | 23 | 6.17 |
    | 2DAW | 20 | 15 | 5.93 |

4. **Restaura desde la copia.** Simula un desastre y recupera los datos:

    ```sql
    UPDATE matricula SET nota_final = NULL;   -- desastre: 143 filas
    COMMIT;                                   -- ¡y además confirmado!

    UPDATE matricula m
    SET    nota_final = (SELECT b.nota_final FROM bak_matricula b WHERE b.id_matricula = m.id_matricula);
    COMMIT;

    SELECT COUNT(nota_final) FROM matricula;  -- 137 otra vez
    ```

5. **Limpia:** `DROP TABLE bak_matricula PURGE; DROP TABLE resumen_grupo PURGE;`

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] `BAK_MATRICULA` solo conserva las restricciones `NOT NULL`.
- [ ] `HISTORICO_NOTA` tiene 143 filas y su {{< g "pk" "clave primaria" >}} impide archivar dos veces el mismo curso: repite el `INSERT` y comprueba que falla con ORA-00001.
- [ ] Tras el paso 4, las notas vuelven a ser las originales.
{{% /comprobacion %}}

#### Ampliación

¿Por qué la clave primaria de `HISTORICO_NOTA` incluye `cod_ciclo`? Piensa en el módulo 0484, que existe en DAM y en DAW.

---

## Práctica 5.3 · Modificaciones con subconsultas

{{< practica num="5.3" tipo="Autónoma" duracion="2 sesiones" nivel="2" ra="RA5: b, c, d" sgbd="Oracle 26ai · EDUGEST" entrega="p8_3.sql (cada sentencia con su SELECT de comprobación)" >}}

{{< teoria "5.3" >}}

#### Objetivo

Escribir modificaciones que dependen de datos de otras tablas, comprobando antes y después las filas afectadas.

#### Enunciado

Ejecuta las tareas **en orden** sobre los datos originales. Para cada una escribe: (1) un `SELECT` que muestre las filas que se van a modificar, (2) la sentencia de modificación y (3) un `SELECT` de verificación. El número de filas afectadas debe coincidir con el indicado.

| # | Tarea | Filas |
|---|---|---|
| M1 | Dar de alta a la alumna Marina López Ortega (NIA 10452001, nacida el 14/03/2007, de Alicante, grupo 1DAM) | 1 |
| M2 | Matricular a Marina en **todos** los módulos de 1º de DAM para el curso 2026-27 con una sola sentencia | 5 |
| M3 | Subir a 5 las notas de Bases de datos de DAM (`0484`) comprendidas entre 4,5 y 5 (sin incluir el 5) | 2 |
| M4 | Asignar el grupo 1DAW a los alumnos sin grupo nacidos en 2006 | 3 |
| M5 | Asignar como tutor de 2ASIR al único profesor del departamento de Informática que no imparte clase (sin escribir su identificador) | 1 |
| M6 | Justificar todas las faltas de la alumna Martina Alemany Vidal | 3 |
| M7 | Borrar las faltas justificadas anteriores al 1 de noviembre de 2025 | 5 |
| M8 | Aumentar un 10 % (redondeado) las horas de los módulos de 2º de DAW | 4 |
| M9 | Cambiar el dominio del correo de **todo** el profesorado de `@edugest.es` a `@iesserragelada.es` | 12 |
| M10 | Dar de baja a Adrián Ferri Baeza (id 1). Antes, cuenta cuántas filas de **cada tabla** desaparecerán | 1 + 5 + 3 |

{{% details title="Pistas" %}}
- **M2:** `INSERT INTO matricula (...) SELECT 1001, id_modulo, '2026-27', ... FROM modulo WHERE ...`. Si Marina no tiene el id 1001 en tu base de datos, obtén el id con una subconsulta por su NIA.
- **M6:** las faltas no tienen el alumno: hay que llegar a él a través de la matrícula. `WHERE id_matricula IN (SELECT m.id_matricula FROM matricula m JOIN alumno a ... )`. Martina tiene 3 faltas y una ya está justificada: sin condición adicional se modifican 3; si añades `AND justificada = 'N'`, solo 2. Las dos opciones dejan el mismo resultado.
- **M9:** `REPLACE(email, '@edugest.es', '@iesserragelada.es')`. ¿Cumple el nuevo correo el `CHECK` del email?
- **M10:** las faltas desaparecen porque `fk_falta_matricula` también tiene `ON DELETE CASCADE`.
{{% /details %}}

{{< solucion id="tema5-001" title="Solución (M3, M5 y M10)" />}}

#### Paso a paso: una modificación con subconsulta

{{% steps %}}

1. **Escribe primero la subconsulta y ejecútala sola.** Ejemplo: *subir medio punto a las matrículas de los alumnos de 1DAW*.

    ```sql
    SELECT id_alumno FROM alumno WHERE cod_grupo = '1DAW';   -- 10 alumnos
    ```

2. **Comprueba cuántas filas tocarás:**

    ```sql
    SELECT COUNT(*) FROM matricula
    WHERE  id_alumno IN (SELECT id_alumno FROM alumno WHERE cod_grupo = '1DAW');   -- 40
    ```

3. **Ahora sí, modifica:**

    ```sql
    UPDATE matricula
    SET    nota_final = LEAST(nota_final + 0.5, 10)
    WHERE  id_alumno IN (SELECT id_alumno FROM alumno WHERE cod_grupo = '1DAW');
    ```

    | id_alumno | antes | después |
    |:-:|:-:|:-:|
    | 14 | 6,0 | 6,5 |
    | 15 | 9,8 | 10,0 (tope) |

4. **Repite el patrón con `DELETE`:** primero `SELECT COUNT(*)` con el mismo `WHERE`, luego el `DELETE`.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] Las filas afectadas coinciden con la tabla. Si no coinciden, **no** confirmes: haz `ROLLBACK` y revisa la condición.
- [ ] Al final, `SELECT COUNT(*) FROM alumno;` devuelve 32 (33 con Marina menos Adrián) y `SELECT COUNT(*) FROM matricula;` devuelve 143 (+5 −5).
- [ ] Ninguna sentencia usa identificadores escritos a mano cuando el enunciado pide obtenerlos.

> [!CAUTION]
> M10 elimina documentos académicos en cascada. En un sistema real no se borraría al alumno: se marcaría como **baja** (por ejemplo, con una columna `fecha_baja`) para conservar su expediente. Escribe en tu script un comentario que proponga esta alternativa.
{{% /comprobacion %}}

---

## Práctica 5.4 · Laboratorio de transacciones

{{< practica num="5.4" tipo="Guiada" duracion="1 sesión" nivel="2" ra="RA5: f, g" sgbd="Oracle 26ai" entrega="p8_4.sql + tabla de resultados" >}}

{{< teoria "5.4" >}}

#### Objetivo

Comprobar experimentalmente el funcionamiento de `COMMIT`, `ROLLBACK`, `SAVEPOINT`, la confirmación implícita del {{< g "ddl" "DDL" >}} y la atomicidad de sentencia.

#### Preparación

```sql
CREATE TABLE cuenta (
    id_cuenta  CHAR(1)       CONSTRAINT pk_cuenta PRIMARY KEY,
    titular    VARCHAR2(50)  NOT NULL,
    saldo      NUMBER(12,2)  NOT NULL CONSTRAINT ck_cuenta_saldo CHECK (saldo >= 0)
);
INSERT INTO cuenta VALUES ('A', 'Asociación de alumnado', 1000);
INSERT INTO cuenta VALUES ('B', 'Viaje de fin de curso',   200);
INSERT INTO cuenta VALUES ('C', 'Cantina',                 50);
COMMIT;
```

#### Paso a paso: seguir una transacción

{{% steps %}}

1. **Dibuja la línea de tiempo** de la transacción. Ejemplo:

    ```mermaid
    flowchart LR
      I[INSERT A] --> S[SAVEPOINT p1] --> U[UPDATE B] --> R[ROLLBACK TO p1] --> C[COMMIT]
    ```

2. **Apunta qué queda después de cada paso:**

    | Paso | Sentencia | ¿Queda A? | ¿Queda el cambio B? |
    |:-:|---|:-:|:-:|
    | 1 | `INSERT A` | Sí (pendiente) | — |
    | 2 | `SAVEPOINT p1` | Sí | — |
    | 3 | `UPDATE B` | Sí | Sí (pendiente) |
    | 4 | `ROLLBACK TO p1` | Sí | **No** |
    | 5 | `COMMIT` | **Sí, definitivo** | No |

3. **Recuerda qué sentencias confirman solas:** cualquier sentencia DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) hace un `COMMIT` automático **antes** de ejecutarse.

4. **Antes de cada prueba del laboratorio, escribe tu predicción** en la tabla y después compruébala.

{{% /steps %}}

{{< tx-lab >}}

#### Desarrollo

Ejecuta cada experimento y **predice** los saldos finales antes de consultar `SELECT * FROM cuenta ORDER BY id_cuenta;`.

| Exp. | Sentencias | A | B | C |
|---|---|---|---|---|
| 1 | `UPDATE cuenta SET saldo = saldo - 100 WHERE id_cuenta = 'A';` `UPDATE cuenta SET saldo = saldo + 100 WHERE id_cuenta = 'B';` `ROLLBACK;` | | | |
| 2 | Las dos mismas actualizaciones y `COMMIT;` | | | |
| 3 | `UPDATE cuenta SET saldo = saldo + 10 WHERE id_cuenta = 'C';` `SAVEPOINT s1;` `UPDATE cuenta SET saldo = 0;` `ROLLBACK TO SAVEPOINT s1;` `COMMIT;` | | | |
| 4 | `UPDATE cuenta SET saldo = saldo - 50 WHERE id_cuenta = 'B';` `UPDATE cuenta SET saldo = saldo - 100 WHERE id_cuenta = 'C';` (falla) `COMMIT;` | | | |
| 5 | `UPDATE cuenta SET saldo = saldo + 1000 WHERE id_cuenta = 'A';` `CREATE TABLE prueba (x NUMBER);` `ROLLBACK;` | | | |
| 6 | `UPDATE cuenta SET saldo = saldo - 10;` y cierra la sesión **de forma anómala** (cierra la ventana de la terminal o mata el proceso). Vuelve a conectar | | | |

{{< solucion id="tema5-002" title="Resultados esperados" />}}

#### Comprobación

{{% comprobacion %}}
- [ ] Has predicho correctamente al menos 5 de los 6 experimentos. Si no, explica en qué te equivocaste.
- [ ] Puedes explicar con tus palabras la **atomicidad de sentencia** (experimento 4) y por qué es peligrosa si la aplicación confirma sin comprobar los errores.
{{% /comprobacion %}}

#### Ampliación: la transferencia segura

Escribe la transferencia de 500 € de A a C como una transacción que **no** confirme nada si alguna de las dos actualizaciones no afecta exactamente a una fila. Usa `SQL%ROWCOUNT` en un bloque anónimo (adelanto del tema 5):

```sql
BEGIN
    UPDATE cuenta SET saldo = saldo - 500 WHERE id_cuenta = 'A';
    IF SQL%ROWCOUNT <> 1 THEN ROLLBACK; RAISE_APPLICATION_ERROR(-20001, 'Cuenta origen inexistente'); END IF;
    UPDATE cuenta SET saldo = saldo + 500 WHERE id_cuenta = 'Z';     -- cuenta inexistente
    IF SQL%ROWCOUNT <> 1 THEN ROLLBACK; RAISE_APPLICATION_ERROR(-20002, 'Cuenta destino inexistente'); END IF;
    COMMIT;
END;
/
```

---

## Práctica 5.5 · Dos sesiones, un dato: concurrencia y bloqueos

{{< practica num="5.5" tipo="Guiada" duracion="2 sesiones" nivel="3" ra="RA5: d, h" sgbd="Oracle 26ai · dos sesiones simultáneas (dos hojas con sesión propia o dos terminales SQLcl) + SYSTEM" entrega="Cronogramas completados + capturas" >}}

{{< teoria "5.5" >}}

#### Objetivo

Observar en directo los efectos de las distintas políticas de bloqueo y de los niveles de aislamiento.

#### Preparación

Usa la tabla `CUENTA` de la práctica 5.4 restaurada a A = 1000, B = 200, C = 50. Abre **dos sesiones** como `EDUGEST`: **S1** y **S2**. En {{< g "sql" "SQL" >}} Developer, abre la segunda hoja con *Hoja de trabajo SQL no compartida* (`Ctrl+Mayús+N`); si no, las dos hojas comparten sesión y no verás nada.

#### Experimento 1 · Las lecturas no se bloquean

| t | S1 | S2 |
|---|---|---|
| 1 | `UPDATE cuenta SET saldo = 0 WHERE id_cuenta = 'A';` | |
| 2 | | `SELECT saldo FROM cuenta WHERE id_cuenta = 'A';` → ¿? |
| 3 | `COMMIT;` | |
| 4 | | `SELECT saldo FROM cuenta WHERE id_cuenta = 'A';` → ¿? |

{{% details title="Resultado" %}}
En t2, S2 ve **1000** sin esperar: {{< g "oracle" "Oracle" >}} le muestra la última versión confirmada. En t4 ve **0**. No hay lecturas sucias ni lectores bloqueados.
{{% /details %}}

#### Experimento 2 · Las escrituras sobre la misma fila esperan

| t | S1 | S2 |
|---|---|---|
| 1 | `UPDATE cuenta SET saldo = saldo + 100 WHERE id_cuenta = 'B';` | |
| 2 | | `UPDATE cuenta SET saldo = saldo + 200 WHERE id_cuenta = 'B';` → ¿? |
| 3 | Como `SYSTEM`, en una tercera sesión: `SELECT sid, username, blocking_session, event FROM v$session WHERE username = 'EDUGEST';` | |
| 4 | `COMMIT;` | → ¿qué ocurre en S2? |
| 5 | | `COMMIT;` y consulta el saldo de B |

{{% details title="Resultado" %}}
En t2, S2 se queda **esperando**. En t3 verás que la sesión de S2 tiene `blocking_session` igual al SID de S1 y el evento `enq: TX - row lock contention`. En t4 S2 continúa. El saldo final de B es 200 + 100 + 200 = **500**: no se pierde ninguna actualización porque cada `UPDATE` lee el valor **actual** al ejecutarse.
{{% /details %}}

#### Experimento 3 · La actualización perdida (en la aplicación)

Simulamos dos aplicaciones que **leen** el saldo, calculan el nuevo valor **fuera** de la base de datos y lo escriben:

| t | S1 | S2 |
|---|---|---|
| 1 | `SELECT saldo FROM cuenta WHERE id_cuenta = 'C';` → 50 | |
| 2 | | `SELECT saldo FROM cuenta WHERE id_cuenta = 'C';` → 50 |
| 3 | `UPDATE cuenta SET saldo = 80 WHERE id_cuenta = 'C';` (50 + 30) | |
| 4 | `COMMIT;` | |
| 5 | | `UPDATE cuenta SET saldo = 70 WHERE id_cuenta = 'C';` (50 + 20) |
| 6 | | `COMMIT;` |

El saldo final es **70**: se ha perdido el ingreso de 30 de S1. Repite el experimento con las dos soluciones y comprueba que el saldo final es 100:

{{< tabs >}}
{{% tab "Pesimista: FOR UPDATE" %}}
En t1 y t2, ambas sesiones leen con `SELECT saldo FROM cuenta WHERE id_cuenta = 'C' FOR UPDATE;`. S2 **espera** en t2 hasta que S1 confirma en t4, y entonces lee 80. Escribe 80 + 20 = 100.
{{% /tab %}}
{{% tab "Optimista: comprobar al escribir" %}}
En t5, S2 escribe `UPDATE cuenta SET saldo = 70 WHERE id_cuenta = 'C' AND saldo = 50;` → **0 filas**: el saldo ya no es el que leyó. La aplicación vuelve a leer (80) y escribe `... SET saldo = 100 WHERE id_cuenta = 'C' AND saldo = 80;` → 1 fila.
{{% /tab %}}
{{< /tabs >}}

#### Experimento 4 · NOWAIT y WAIT

| t | S1 | S2 |
|---|---|---|
| 1 | `SELECT * FROM cuenta WHERE id_cuenta = 'A' FOR UPDATE;` | |
| 2 | | `SELECT * FROM cuenta WHERE id_cuenta = 'A' FOR UPDATE NOWAIT;` → ¿? |
| 3 | | `SELECT * FROM cuenta WHERE id_cuenta = 'A' FOR UPDATE WAIT 3;` → ¿? |
| 4 | `ROLLBACK;` | |

{{% details title="Resultado" %}}
t2: error inmediato `ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired`. t3: espera 3 segundos y da `ORA-30006: resource busy; acquire with WAIT timeout expired`. Son útiles en aplicaciones que no deben quedarse colgadas.
{{% /details %}}

#### Experimento 5 · Interbloqueo

| t | S1 | S2 |
|---|---|---|
| 1 | `UPDATE cuenta SET saldo = saldo - 1 WHERE id_cuenta = 'A';` | |
| 2 | | `UPDATE cuenta SET saldo = saldo - 1 WHERE id_cuenta = 'B';` |
| 3 | `UPDATE cuenta SET saldo = saldo + 1 WHERE id_cuenta = 'B';` (espera) | |
| 4 | | `UPDATE cuenta SET saldo = saldo + 1 WHERE id_cuenta = 'A';` |
| 5 | → ¿? | |

{{< ilustra id="interbloqueo" alt="La sesión 1 tiene bloqueada la fila A y pide la B. La sesión 2 tiene bloqueada la B y pide la A. Cada una espera a la otra y ninguna puede avanzar." pie="Un círculo de esperas: cada sesión tiene lo que necesita la otra." >}}

{{% details title="Resultado" %}}
A los pocos segundos, Oracle detecta el ciclo y una de las sesiones (normalmente la que esperaba primero, S1) recibe `ORA-00060: deadlock detected while waiting for resource`. Solo se deshace **esa sentencia**: la sesión sigue teniendo bloqueada la fila A y debe hacer `ROLLBACK`. Repite el experimento haciendo que **las dos** sesiones actualicen primero A y después B: el {{< g "interbloqueo" "interbloqueo" >}} desaparece (S2 simplemente espera).
{{% /details %}}

#### Experimento 6 · Informe consistente con READ ONLY

| t | S1 (jefatura, informe) | S2 (secretaría) |
|---|---|---|
| 1 | `SET TRANSACTION READ ONLY;` `SELECT SUM(saldo) FROM cuenta;` | |
| 2 | | `UPDATE cuenta SET saldo = saldo + 1000 WHERE id_cuenta = 'A';` `COMMIT;` |
| 3 | `SELECT SUM(saldo) FROM cuenta;` → ¿mismo valor que en t1? | |
| 4 | `COMMIT;` y repite la suma | |

#### Paso a paso: dos ventanas, un dato

{{% steps %}}

1. **Coloca las dos sesiones una al lado de otra** (SQL Developer con *Nueva sesión* y SQLcl, por ejemplo). Llámalas A y B.

2. **Sigue el guion en orden** y escribe lo que ves en cada momento:

    | Tiempo | Sesión A | Sesión B | Qué pasa |
    |:-:|---|---|---|
    | t1 | `UPDATE alumno SET telefono = '1' WHERE id_alumno = 1;` | | A bloquea la fila 1 |
    | t2 | | `SELECT telefono FROM alumno WHERE id_alumno = 1;` | B ve el valor **antiguo** (no espera) |
    | t3 | | `UPDATE alumno SET telefono = '2' WHERE id_alumno = 1;` | B **se queda esperando** |
    | t4 | `COMMIT;` | | B se desbloquea y hace su cambio |

3. **Mira el bloqueo desde fuera** mientras B espera:

    ```mermaid
    sequenceDiagram
      participant A as Sesión A
      participant F as Fila 1
      participant B as Sesión B
      A->>F: UPDATE (bloquea)
      B->>F: UPDATE (espera…)
      A->>F: COMMIT (libera)
      F-->>B: continúa
    ```

4. **Provoca un interbloqueo** cruzando dos filas: A bloquea la 1 y luego pide la 2; B bloquea la 2 y luego pide la 1. Oracle detecta el ciclo y devuelve `ORA-00060` a una de las dos.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] Has completado los seis cronogramas con los resultados obtenidos.
- [ ] Has capturado la consulta de `v$session` del experimento 2 mostrando la sesión bloqueada.
- [ ] Explicas, para cada experimento, qué problema de concurrencia aparece o se evita.
{{% /comprobacion %}}

---

## Práctica 5.6 · Carga de notas con MERGE

{{< practica num="5.6" tipo="Autónoma" duracion="1 sesión" nivel="2" ra="RA5: b, c" sgbd="Oracle 26ai · asistente de importación de SQL Developer" entrega="p8_6.sql + notas_0484_dam.csv" >}}

{{< teoria "5.6" >}}

#### Contexto

El profesor de Bases de datos de DAM entrega las notas finales en un CSV. Algunas matrículas ya tenían nota (hay que actualizarla si ha cambiado) y se ha incorporado una alumna nueva que no estaba matriculada.

#### Enunciado

1. Crea el fichero `notas_0484_dam.csv` con este contenido:

    ```text
    NIA,NOTA
    10450037,5.25
    10450074,5
    10450111,8
    10450148,7
    10452001,6.5
    ```

2. Crea la tabla de carga `carga_notas_0484 (nia CHAR(8), nota NUMBER(4,2))` e **impórtala** con el asistente de {{< g "sql" "SQL" >}} Developer (clic derecho → *Importar datos*).
3. Escribe un `MERGE` que, para cada fila del CSV, actualice la nota de la matrícula del curso 2025-26 en el módulo 0484 de DAM **solo si es distinta**.
4. Para el NIA 10452001, que no tiene matrícula de 2025-26, el `MERGE` no debe hacer nada: escribe una consulta que lo detecte como **incidencia**.
5. Ejecuta el `MERGE` dos veces. ¿Cuántas filas se fusionan cada vez?

#### Paso a paso: qué hace un MERGE

{{% steps %}}

1. **Piensa en dos listas:** la de destino (`MATRICULA`) y la de origen (el CSV). Para cada fila del origen, `MERGE` decide:

    ```mermaid
    flowchart TD
      O[Fila del CSV] --> Q{¿Existe en MATRICULA?}
      Q -->|Sí| U[WHEN MATCHED: UPDATE]
      Q -->|No| I[WHEN NOT MATCHED: INSERT o nada]
    ```

2. **Mira un ejemplo pequeño:**

    | nia (CSV) | nota CSV | nota actual | Acción |
    |---|:-:|:-:|---|
    | 10451001 | 7 | 5 | Actualiza a 7 |
    | 10451002 | 6 | 6 | Nada (igual) si filtras con `WHERE` |
    | 10452001 | 8 | — | Sin matrícula: incidencia |

3. **Escribe el esqueleto** y rellénalo:

    ```sql
    MERGE INTO matricula m
    USING (SELECT … FROM carga_notas_0484 c JOIN alumno a ON a.nia = c.nia) o
    ON (m.id_alumno = o.id_alumno AND m.id_modulo = o.id_modulo AND m.curso = '2025-26')
    WHEN MATCHED THEN
      UPDATE SET m.nota_final = o.nota
      WHERE  DECODE(m.nota_final, o.nota, 0, 1) = 1;
    ```

4. **Ejecútalo dos veces:** la segunda vez debe decir `0 rows merged`. Eso demuestra que el proceso se puede repetir sin estropear nada.

{{% /steps %}}

#### Comprobación

- [ ] La primera ejecución fusiona **3** filas (la de 10450111 ya tenía un 8) y la segunda, **0**.
- [ ] La consulta de incidencias devuelve el NIA 10452001.

{{% details title="Pista: el MERGE" %}}
```sql
MERGE INTO matricula m
USING (SELECT c.nota, mt.id_matricula
       FROM   carga_notas_0484 c
              JOIN alumno a     ON a.nia = c.nia
              JOIN matricula mt ON mt.id_alumno = a.id_alumno
              JOIN modulo mo    ON mo.id_modulo = mt.id_modulo
       WHERE  mo.codigo = '0484' AND mo.cod_ciclo = 'DAM' AND mt.curso_academico = '2025-26') o
ON (m.id_matricula = o.id_matricula)
WHEN MATCHED THEN UPDATE SET m.nota_final = o.nota
                  WHERE m.nota_final IS NULL OR m.nota_final <> o.nota;
```
{{% /details %}}

---

## Proyecto EduGest · Tema 5: modificación de datos

{{< practica num="EduGest-5" tipo="Proyecto" duracion="Trabajo transversal (1 semana)" nivel="3" ra="RA5: a, b, c, d, f, g, h" sgbd="Oracle 26ai · SQLcl" entrega="edugest/08_modificaciones/*.sql + docs/08-transacciones.md" >}}

#### Enunciado

1. **Alta de alumnado nuevo.** Escribe un guion `alta_nuevo_alumnado.sql` que dé de alta a **diez** alumnos nuevos de primero con sus matrículas, en una sola transacción.
2. **Baja lógica.** Añade a `ALUMNO` una columna `fecha_baja` y escribe el guion que da de baja a un alumno **sin borrar** su expediente.
3. **Política de concurrencia.** En `08-transacciones.md`, decide y justifica la estrategia de bloqueo (pesimista u optimista) para tres operaciones de la aplicación: poner notas, matricular y registrar faltas.
4. **Integridad.** Revisa tu catálogo de restricciones (temas 2 y 3): ¿alguna puede implementarse con una restricción diferida o con un guion transaccional? Documenta las que quedan sin implementar (RA2.i).

#### Paso a paso: estructura de un guion transaccional

{{% steps %}}

1. **Usa siempre esta estructura:**

    ```mermaid
    flowchart TD
      A[Cabecera y SPOOL] --> B[Comprobaciones previas con SELECT]
      B --> C[INSERT / UPDATE]
      C --> D[Comprobaciones posteriores]
      D --> E{¿Todo correcto?}
      E -->|Sí| F[COMMIT]
      E -->|No| G[ROLLBACK]
    ```

2. **Escribe las comprobaciones como consultas que deben dar un número concreto:**

    | Comprobación | Consulta | Esperado |
    |---|---|:-:|
    | Alumnos nuevos | `SELECT COUNT(*) FROM alumno WHERE fecha_alta = DATE '2026-09-10'` | 10 |
    | Matrículas nuevas | `SELECT COUNT(*) FROM matricula WHERE fecha_matricula = DATE '2026-09-10'` | 50 |

3. **Para la baja lógica,** no borres: marca la fecha.

    ```sql
    UPDATE alumno SET fecha_baja = SYSDATE WHERE nia = '10451001';
    ```

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] Todos los guiones son transaccionales: un error deja la base de datos como estaba.
- [ ] Ningún guion contiene {{< g "ddl" "DDL" >}} entre sentencias {{< g "dml" "DML" >}} de la misma transacción.
- [ ] La estrategia de concurrencia está justificada con argumentos de la práctica 5.5.
{{% /comprobacion %}}
