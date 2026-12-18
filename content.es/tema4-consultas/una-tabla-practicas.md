---
title: "Prácticas · Consultas sobre una tabla"
weight: 11
bookToc: true
---

# Tema 4 · Prácticas: consultas sobre una tabla
{{< ra "RA4:a,b" >}}

| Práctica | Tipo | Nivel | CE principales |
|---|---|---|---|
| [4.1 Primeras consultas y herramientas](#práctica-41--primeras-consultas-y-herramientas) | Guiada | ●○○ | RA4.a, RA4.b |
| [4.2 Consultas para secretaría](#práctica-42--consultas-para-secretaría) | Autónoma | ●●○ | RA4.b |
| [4.3 Laboratorio de valores nulos](#práctica-43--laboratorio-de-valores-nulos) | Guiada | ●●○ | RA4.b |
| [4.4 Funciones para informes](#práctica-44--funciones-para-informes) | Autónoma | ●●○ | RA4.b |
| [4.5 Validar datos con SQL](#práctica-45--validar-datos-con-sql) | Reto | ●●● | RA4.b |
| [Proyecto EduGest · Tema 4](#proyecto-edugest--tema-4-consultas-del-día-a-día) | Proyecto | ●●○ | RA4.a, RA4.b |

> [!IMPORTANT]
> Todas las prácticas usan el esquema de referencia **EDUGEST** con los datos del [script 02](/guia/proyecto-edugest#4-scripts-descargables). Antes de empezar, ejecuta en tu sesión:
>
> ```sql
> ALTER SESSION SET NLS_DATE_FORMAT = 'DD/MM/YYYY';
> ```
>
> Si has modificado los datos en otras prácticas, vuelve a ejecutar los scripts 01 y 02 para que tus resultados coincidan con las soluciones.

---

## Práctica 4.1 · Primeras consultas y herramientas

{{< practica num="4.1" tipo="Guiada" duracion="1 sesión" nivel="1" ra="RA4: a, b" sgbd="Oracle 26ai · SQL Developer (o extensión de VS Code)" entrega="p6_1.sql + captura del generador de consultas" >}}

{{< teoria "4.1" >}}

#### Objetivo

Conocer las herramientas de consulta (hoja de trabajo, generador de consultas, pestaña de datos) y escribir las primeras consultas sobre una tabla.

#### Paso a paso: anatomía de una consulta

{{% steps %}}

1. **Lee la consulta en el orden en que la ejecuta {{< g "oracle" "Oracle" >}}**, no en el que se escribe:

    ```mermaid
    flowchart LR
      F["1. FROM: ¿de qué tabla?"] --> W["2. WHERE: ¿qué filas?"] --> S["3. SELECT: ¿qué columnas?"] --> O["4. ORDER BY: ¿en qué orden?"]
    ```

2. **Mira un ejemplo con una tabla pequeña.** Tabla `MODULO` (solo algunas filas):

    | id_modulo | nombre | cod_ciclo | horas |
    |:-:|---|---|:-:|
    | 1 | Sistemas informáticos | DAW | 160 |
    | 2 | Bases de datos | DAW | 160 |
    | 3 | Programación | DAM | 256 |
    | 4 | Lenguajes de marcas | DAW | 96 |

    ```sql
    SELECT nombre, horas
    FROM   modulo
    WHERE  cod_ciclo = 'DAW'
    ORDER  BY horas DESC;
    ```

    | nombre | horas |
    |---|:-:|
    | Sistemas informáticos | 160 |
    | Bases de datos | 160 |
    | Lenguajes de marcas | 96 |

3. **Haz lo mismo con el filtro de {{< g "sql" "SQL" >}} Developer** (paso 1 de la práctica) y comprueba que salen las mismas filas.

4. **Fíjate en el contador de filas** al pie del resultado: es la forma más rápida de saber si la consulta está bien.

{{% /steps %}}

#### Desarrollo

{{% steps %}}

1. **Explora sin SQL.** En el navegador de conexiones, despliega *Tablas* → `MODULO` → pestaña *Datos*. Usa el filtro de la parte superior (escribe `cod_ciclo = 'DAW'`). Observa que la herramienta **genera** una condición SQL.

2. **Usa el generador de consultas.** Abre una hoja de trabajo, clic derecho → *Generador de consultas*. Arrastra la tabla `PROFESOR`, marca `NOMBRE`, `APELLIDOS` y `ESPECIALIDAD`, y añade el criterio `ID_DEPARTAMENTO = 1`. Pasa a la pestaña *SQL* y copia la consulta generada. Haz una captura.

3. **Escribe y ejecuta** cada consulta con `Ctrl+Intro`. Comprueba que el número de filas coincide.

    ```sql
    -- 1. Todos los grupos
    SELECT * FROM grupo;                                              -- 6 filas

    -- 2. Nombre y horas de los módulos de 2º de DAM
    SELECT nombre, horas FROM modulo WHERE cod_ciclo = 'DAM' AND curso = 2;   -- 5 filas

    -- 3. Grupos de tarde
    SELECT cod_grupo, cod_ciclo FROM grupo WHERE turno = 'T';         -- 2 filas

    -- 4. Profesorado ordenado por fecha de alta, del más antiguo al más reciente
    SELECT nombre, apellidos, fecha_alta FROM profesor ORDER BY fecha_alta;   -- 12 filas
    ```

4. **Ejecuta el script completo** con `F5` y compara: el resultado aparece como texto en la *Salida de script*, como en SQLcl.

5. **Exporta un resultado.** Clic derecho sobre la rejilla del resultado 4 → *Exportar* → formato CSV.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] Las cuatro consultas devuelven 6, 5, 2 y 12 filas.
- [ ] La consulta del generador es equivalente a `SELECT nombre, apellidos, especialidad FROM profesor WHERE id_departamento = 1;` y devuelve 8 filas.
- [ ] Sabes explicar la diferencia entre ejecutar con `Ctrl+Intro` y con `F5`.
{{% /comprobacion %}}

---

## Práctica 4.2 · Consultas para secretaría

{{< practica num="4.2" tipo="Autónoma" duracion="3 sesiones" nivel="2" ra="RA4: b" sgbd="Oracle 26ai · esquema EDUGEST" entrega="p6_2.sql comentado" >}}

{{< teoria "4.2" >}}

#### Objetivo

Resolver de forma autónoma consultas reales sobre una tabla combinando proyección, selección, ordenación, operadores y eliminación de duplicados.

#### Contexto

Secretaría necesita respuestas rápidas a preguntas del día a día. Escribe una consulta para cada una. Antes de mirar la solución, comprueba que obtienes **el mismo número de filas**.

#### Enunciado

**Bloque A · Proyección y ordenación**

**A1.** Código, nombre y horas de todos los módulos de ASIR, de más a menos horas.

{{< solucion id="tema4-001" title="Solución A1" />}}

**A2.** Nombre completo del profesorado en el formato «Apellidos, Nombre», ordenado alfabéticamente, con una columna llamada `profesor`.

{{< solucion id="tema4-002" title="Solución A2" />}}

**A3.** Las distintas especialidades del profesorado, sin repetir.

{{< solucion id="tema4-003" title="Solución A3" />}}

**A4.** Los distintos pares (ciclo, curso) que existen en la tabla de módulos.

{{< solucion id="tema4-004" title="Solución A4" />}}

**Bloque B · Selección**

**B1.** Alumnado que vive en Elche o en El Campello (nombre, apellidos y localidad).

{{< solucion id="tema4-005" title="Solución B1" />}}

**B2.** Módulos que tienen entre 96 y 128 horas, ambas incluidas.

{{< solucion id="tema4-006" title="Solución B2" />}}

**B3.** Alumnado nacido antes de 2005, del mayor al menor.

{{< solucion id="tema4-007" title="Solución B3" />}}

**B4.** Profesorado del departamento 1 que **no** tiene la especialidad «Informática».

{{< solucion id="tema4-008" title="Solución B4" />}}

**B5.** Módulos cuyo nombre contiene la palabra «web» (en cualquier combinación de mayúsculas).

{{< solucion id="tema4-009" title="Solución B5" />}}

**B6.** Matrículas en segunda convocatoria o posterior (id de matrícula, alumno, módulo, convocatoria y nota).

{{< solucion id="tema4-010" title="Solución B6" />}}

**B7.** Faltas **justificadas** de 3 horas.

{{< solucion id="tema4-011" title="Solución B7" />}}

**B8.** Faltas registradas en diciembre de 2025.

{{< solucion id="tema4-012" title="Solución B8" />}}

**Bloque C · Valores nulos y límites**

**C1.** Matrículas **sin calificar**.

{{< solucion id="tema4-013" title="Solución C1" />}}

**C2.** Grupos sin tutor asignado.

{{< solucion id="tema4-014" title="Solución C2" />}}

**C3.** Las tres matrículas con peor nota (entre las calificadas), con desempate por `id_matricula`.

{{< solucion id="tema4-015" title="Solución C3" />}}

**C4.** Los dos profesores con más antigüedad en el centro.

{{< solucion id="tema4-016" title="Solución C4" />}}

#### Paso a paso: de la pregunta a la consulta

{{% steps %}}

1. **Traduce la pregunta de secretaría por partes.** Ejemplo: *«Nombre y correo de los alumnos de Elche, ordenados por apellidos.»*

    | Parte de la pregunta | Cláusula |
    |---|---|
    | «Nombre y correo» | `SELECT nombre, apellidos, email` |
    | «de los alumnos» | `FROM alumno` |
    | «de Elche» | `WHERE localidad = 'Elche'` |
    | «ordenados por apellidos» | `ORDER BY apellidos` |

2. **Escribe la consulta y ejecútala:**

    ```sql
    SELECT nombre, apellidos, email
    FROM   alumno
    WHERE  localidad = 'Elche'
    ORDER  BY apellidos;
    ```

3. **Usa el operador adecuado para cada tipo de filtro:**

    | Quiero… | Operador | Ejemplo |
    |---|---|---|
    | Un valor exacto | `=` | `cod_grupo = '1DAW'` |
    | Uno de varios valores | `IN` | `cod_grupo IN ('1DAW', '2DAW')` |
    | Un intervalo | `BETWEEN` | `fecha_nac BETWEEN DATE '2006-01-01' AND DATE '2006-12-31'` |
    | Un texto que empieza por… | `LIKE` | `apellidos LIKE 'Gar%'` |
    | Valores vacíos | `IS NULL` | `email IS NULL` |

4. **Comprueba el resultado con dos filas a mano:** busca en la tabla un alumno que **debe** salir y otro que **no**.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] Cada consulta empieza con un comentario que repite la pregunta.
- [ ] Ninguna consulta compara con `= NULL` ni usa fechas como texto.
- [ ] Todas las consultas que devuelven listados tienen `ORDER BY`.
- [ ] El número de filas de cada consulta coincide con la solución.
{{% /comprobacion %}}

#### Errores habituales

> [!WARNING]
> - En B4, la condición `especialidad <> 'Informática'` excluye también a quien tenga la especialidad a `NULL`. En estos datos no hay ninguno, pero en una consulta real tendrías que decidir si incluirlos con `OR especialidad IS NULL`.
> - En B8, `fecha BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'` no incluiría una falta del 31 a las 10:00. En estos datos todas las fechas son a las 00:00, pero acostúmbrate al intervalo semiabierto.

#### Ampliación

Escribe B5 de dos formas distintas (con `UPPER` y con `LOWER`) y comprueba que dan el mismo resultado.

---

## Práctica 4.3 · Laboratorio de valores nulos

{{< practica num="4.3" tipo="Guiada" duracion="1 sesión" nivel="2" ra="RA4: b" sgbd="Oracle 26ai · esquema EDUGEST" entrega="Tabla de predicciones + resultados reales" >}}

{{< teoria "4.3" >}}

#### Objetivo

Comprender la lógica de tres valores **prediciendo** el resultado de consultas con `NULL` antes de ejecutarlas.

#### Paso a paso: la lógica de tres valores

{{% steps %}}

1. **Recuerda que `NULL` no es un valor:** es «no se sabe». Cualquier comparación con `NULL` da **desconocido**, y `WHERE` solo deja pasar las filas con **verdadero**.

    | Comparación | Resultado |
    |---|---|
    | `5 = 5` | Verdadero |
    | `5 = NULL` | **Desconocido** |
    | `NULL = NULL` | **Desconocido** |
    | `NULL IS NULL` | Verdadero |

2. **Mira el ejemplo con cuatro alumnos:**

    | id | cod_grupo |
    |:-:|---|
    | 1 | 1DAM |
    | 2 | 1DAW |
    | 3 | NULL |
    | 4 | 2DAM |

    | Condición | ¿Qué filas pasan? | Número |
    |---|---|:-:|
    | `cod_grupo <> '1DAM'` | 2, 4 (¡la 3 no!) | 2 |
    | `cod_grupo <> '1DAM' OR cod_grupo IS NULL` | 2, 3, 4 | 3 |
    | `cod_grupo NOT IN ('1DAM', NULL)` | ninguna | 0 |

    {{< grafico tipo="barras" titulo="Filas que devuelve cada condición (ejemplo de 4 alumnos)" datos="<> '1DAM'=2;<> '1DAM' OR IS NULL=3;NOT IN ('1DAM', NULL)=0" unidad="filas" >}}

3. **Antes de ejecutar cada consulta del laboratorio, apuesta**: escribe cuántas filas crees que saldrán. Después ejecútala y compara.

{{% /steps %}}

{{< null-logic >}}

#### Desarrollo

Para cada consulta, **escribe primero tu predicción** del número de filas. Después ejecútala y anota el resultado real. Si no coinciden, explica por qué.

Datos de partida: `ALUMNO` tiene 32 filas; 3 sin grupo, 4 sin DNI, 3 sin email y 5 sin teléfono. `MATRICULA` tiene 143 filas, de las que 6 están sin calificar.

| # | Consulta | Tu predicción | Real |
|---|---|---|---|
| 1 | `SELECT COUNT(*) FROM alumno WHERE dni = NULL;` | | |
| 2 | `SELECT COUNT(*) FROM alumno WHERE dni IS NULL;` | | |
| 3 | `SELECT COUNT(*) FROM alumno WHERE cod_grupo <> '1DAM';` | | |
| 4 | `SELECT COUNT(*) FROM alumno WHERE cod_grupo <> '1DAM' OR cod_grupo IS NULL;` | | |
| 5 | `SELECT COUNT(*) FROM alumno WHERE email IS NULL OR telefono IS NULL;` | | |
| 6 | `SELECT COUNT(*) FROM matricula WHERE nota_final >= 5;` | | |
| 7 | `SELECT COUNT(*) FROM matricula WHERE NOT (nota_final >= 5);` | | |
| 8 | `SELECT COUNT(*) FROM matricula WHERE NVL(nota_final, 0) < 5;` | | |
| 9 | `SELECT COUNT(*) FROM alumno WHERE cod_grupo NOT IN ('1DAM', '2DAM');` | | |
| 10 | `SELECT COUNT(*) FROM alumno WHERE cod_grupo NOT IN ('1DAM', NULL);` | | |

{{< solucion id="tema4-017" title="Resultados reales y explicación" />}}

> [!CAUTION]
> El caso 10 es una trampa clásica que aparecerá de nuevo en el tema 4 con las subconsultas: `WHERE id NOT IN (SELECT ...)` no devuelve nada si la subconsulta devuelve algún `NULL`.

---

## Práctica 4.4 · Funciones para informes

{{< practica num="4.4" tipo="Autónoma" duracion="2 sesiones" nivel="2" ra="RA4: b" sgbd="Oracle 26ai · esquema EDUGEST" entrega="p6_4.sql comentado" >}}

{{< teoria "4.4" >}}

#### Objetivo

Usar las funciones de fila de {{< g "oracle" "Oracle" >}} para transformar y presentar los datos.

#### Enunciado

**F1.** Genera la **etiqueta del casillero** de cada alumno de 1DAM: inicial del nombre, punto, primer apellido en mayúsculas y el NIA entre corchetes. Ejemplo: `A. FERRI [10450037]`.

{{< solucion id="tema4-018" title="Solución F1" />}}

**F2.** Para cada módulo de DAW, muestra el código, el nombre y una columna `duracion` con el texto «Corto» (menos de 100 horas), «Medio» (de 100 a 159) o «Largo» (160 o más).

{{< solucion id="tema4-019" title="Solución F2" />}}

**F3.** Para el profesorado, muestra el nombre, la fecha de alta con el formato «01/09/2009» y el número de **años completos** de antigüedad a fecha 1 de septiembre de 2026.

{{< solucion id="tema4-020" title="Solución F3" />}}

**F4.** Muestra el teléfono del alumnado de 2DAM de forma que, si no tiene, aparezca «Sin teléfono», y una columna `contacto` que muestre el email si existe y, si no, el teléfono.

{{< solucion id="tema4-021" title="Solución F4" />}}

**F5.** Nombre del día de la semana (en castellano) de cada falta de asistencia de la matrícula 10044.

{{< solucion id="tema4-022" title="Solución F5" />}}

**F6.** Para las matrículas del alumno 9, muestra la nota con **dos decimales** como texto (`TO_CHAR`), la nota redondeada y una columna `estado` con «Aprobado», «Suspenso» o «Pendiente».

{{< solucion id="tema4-023" title="Solución F6" />}}

#### Paso a paso: funciones con un ejemplo de cada tipo

{{% steps %}}

1. **Prueba cada función con `DUAL`** antes de usarla en la tabla:

    | Tipo | Ejemplo | Resultado |
    |---|---|---|
    | Texto | `UPPER('ana')` | `ANA` |
    | Texto | `SUBSTR('Bases de datos', 1, 5)` | `Bases` |
    | Número | `ROUND(7.456, 1)` | `7.5` |
    | Fecha | `EXTRACT(YEAR FROM DATE '2026-09-15')` | `2026` |
    | Conversión | `TO_CHAR(DATE '2026-09-15', 'DD/MM/YYYY')` | `15/09/2026` |
    | Nulos | `NVL(NULL, 0)` | `0` |

2. **Combina funciones de dentro hacia fuera.** Ejemplo: iniciales en mayúsculas.

    ```sql
    SELECT UPPER(SUBSTR(nombre, 1, 1)) || '. ' || apellidos AS alumno
    FROM   alumno
    FETCH FIRST 3 ROWS ONLY;
    ```

    | ALUMNO |
    |---|
    | A. García López |
    | R. Martín Soler |
    | C. Pérez Gil |

3. **Usa `CASE` para poner una etiqueta según el valor:**

    ```sql
    SELECT nota_final,
           CASE WHEN nota_final >= 9 THEN 'Sobresaliente'
                WHEN nota_final >= 5 THEN 'Aprobado'
                WHEN nota_final IS NULL THEN 'Sin calificar'
                ELSE 'Suspenso' END AS calificacion
    FROM   matricula;
    ```

4. **Pon siempre un alias** a las columnas calculadas para que el informe se entienda.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] F1 funciona aunque un apellido tenga tildes.
- [ ] F3 calcula años **completos**, no la diferencia de años del calendario.
- [ ] F5 muestra los días en castellano aunque tu sesión esté en inglés.
{{% /comprobacion %}}

---

## Práctica 4.5 · Validar datos con SQL

{{< practica num="4.5" tipo="Reto" duracion="1 sesión" nivel="3" ra="RA4: b" sgbd="Oracle 26ai · esquema EDUGEST" entrega="p6_5.sql + informe de calidad de datos" >}}

{{< teoria "4.5" >}}

#### Objetivo

Usar consultas y funciones del {{< g "sgbd" "SGBD" >}} para auditar la **calidad de los datos**, una tarea profesional habitual antes de migrar o explotar una base de datos.

#### Contexto

Jefatura sospecha que hay datos mal introducidos. Te pide un informe de calidad.

#### Enunciado

1. **Letra del DNI.** La letra de un DNI es el carácter que ocupa la posición `MOD(número, 23) + 1` en la cadena `'TRWAGMYFPDXBNJZSQVHLCKE'`. Escribe una consulta que muestre el profesorado cuyo DNI tiene la letra **incorrecta**.
2. **Formato del correo.** Lista el alumnado cuyo email no cumple el patrón `texto@alu.edugest.es`.
3. **NIA.** Comprueba que todos los NIA tienen exactamente 8 dígitos numéricos.
4. **Coherencia de edades.** ¿Hay alumnado menor de 16 años a fecha 15/09/2025? ¿Y mayor de 30?
5. **Fechas de faltas.** ¿Hay faltas registradas en sábado o domingo?
6. Redacta un **informe** con los problemas encontrados y propón, para cada uno, una restricción (Tema 3) o una comprobación en un guion (Tema 5) que lo habría evitado.

{{% details title="Pista para el apartado 1" %}}
```sql
SELECT nombre, apellidos, dni,
       SUBSTR('TRWAGMYFPDXBNJZSQVHLCKE', MOD(TO_NUMBER(SUBSTR(dni, 1, 8)), 23) + 1, 1) AS letra_correcta
FROM   profesor
WHERE  SUBSTR(dni, 9, 1) <> SUBSTR('TRWAGMYFPDXBNJZSQVHLCKE', MOD(TO_NUMBER(SUBSTR(dni, 1, 8)), 23) + 1, 1);
```
Debes encontrar **2** profesores con la letra incorrecta. ¿Valdría esta consulta para un NIE (que empieza por X, Y o Z)?
{{% /details %}}

{{% details title="Pista para el apartado 5" %}}
`TO_CHAR(fecha, 'D')` depende del territorio de la sesión (en unos países la semana empieza en domingo y en otros en lunes). Es más fiable `TO_CHAR(fecha, 'DY', 'NLS_DATE_LANGUAGE=ENGLISH') IN ('SAT', 'SUN')`.
{{% /details %}}
#### Paso a paso: buscar datos incorrectos

{{% steps %}}

1. **Escribe la regla y busca lo contrario.** Para validar, no se buscan las filas buenas, sino las que **incumplen** la regla:

    | Regla | Consulta que busca los errores |
    |---|---|
    | El NIA tiene 8 dígitos | `WHERE NOT REGEXP_LIKE(nia, '^[0-9]{8}$')` |
    | El correo termina en `@alu.edugest.es` | `WHERE email NOT LIKE '%@alu.edugest.es'` |
    | No hay faltas en fin de semana | `WHERE TO_CHAR(fecha, 'DY', 'NLS_DATE_LANGUAGE=SPANISH') IN ('SÁB', 'DOM')` |

2. **Calcula la letra del DNI paso a paso** con el ejemplo 12345678:

    | Paso | Cálculo | Resultado |
    |---|---|---|
    | 1 | `MOD(12345678, 23)` | 14 |
    | 2 | Posición 14 + 1 = 15 en `'TRWAGMYFPDXBNJZSQVHLCKE'` | `Z` |
    | 3 | DNI completo | 12345678Z |

    ```sql
    SELECT SUBSTR('TRWAGMYFPDXBNJZSQVHLCKE', MOD(12345678, 23) + 1, 1) AS letra FROM dual;
    ```

3. **Resume los problemas encontrados** en un gráfico para el informe:

    {{< grafico tipo="barras" horizontal="true" titulo="Problemas encontrados por regla (ejemplo)" datos="Letra del DNI=2;Correo=3;NIA=1;Edad=1;Faltas en fin de semana=0" unidad="filas" >}}

4. **Propón una restricción para cada problema** (tema 3), por ejemplo un `CHECK` con `REGEXP_LIKE`.

{{% /steps %}}


---

## Proyecto EduGest · Tema 4: consultas del día a día

{{< practica num="EduGest-4" tipo="Proyecto" duracion="Trabajo transversal (1 semana)" nivel="2" ra="RA4: a, b" sgbd="Oracle 26ai · esquema EDUGEST" entrega="edugest/05_consultas_basicas.sql" >}}

#### Enunciado

Entrevista (o imagina) a tres perfiles de EduGest: secretaría, tutoría y jefatura. Para cada uno, escribe **cinco preguntas** que se respondan con una consulta sobre **una sola tabla** y resuélvelas. Cada consulta debe:

1. Ir precedida de un comentario con el perfil, la pregunta y el número de filas que devuelve.
2. Usar al menos una de estas técnicas: `CASE`, una función de fecha, una función de texto, `NVL`/`COALESCE`, `FETCH FIRST`, `LIKE`, `IN` o `BETWEEN`.
3. Estar ordenada cuando devuelva un listado.

Incluye también una consulta creada con el **generador de consultas** de {{< g "sql" "SQL" >}} Developer y explica qué ha generado.

#### Paso a paso: formato de cada consulta

Cada consulta del proyecto lleva un comentario con tres datos. Ejemplo:

```sql
-- Perfil:   Secretaría
-- Pregunta: ¿Qué alumnos de 1DAW no tienen correo?
-- Filas:    3
SELECT nia, apellidos, nombre
FROM   alumno
WHERE  cod_grupo = '1DAW'
AND    email IS NULL
ORDER  BY apellidos, nombre;
```

| Perfil | Pregunta | Técnica usada |
|---|---|---|
| Secretaría | Alumnos sin correo | `IS NULL` |
| Tutoría | Alumnos que cumplen 18 este curso | Función de fecha |
| Jefatura | Los 5 módulos con más horas | `FETCH FIRST` |

#### Comprobación

{{% comprobacion %}}
- [ ] 15 consultas, todas ejecutables sin errores.
- [ ] Las técnicas indicadas aparecen al menos una vez cada una.
- [ ] Las preguntas son realistas y distintas a las de la práctica 4.2.
{{% /comprobacion %}}
