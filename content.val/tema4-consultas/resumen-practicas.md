---
title: "Pràctiques · Resum, composicions i subconsultes"
weight: 21
bookToc: true
---

# Tema 4 · Pràctiques: resum, composicions i subconsultes
{{< ra "RA4:a,c,d,e,f,g" >}}

| Pràctica | Tipus | Nivell | CE principals |
|---|---|---|---|
| [4.6 Consultes resum](#pràctica-46--consultes-resum) | Guiada | ●○○ | RA4.c |
| [4.7 Composicions pas a pas](#pràctica-47--composicions-pas-a-pas) | Guiada | ●●○ | RA4.d, RA4.e |
| [4.8 Informes per a cap d'estudis](#pràctica-48--informes-per-a-cap-destudis) | Autònoma | ●●○ | RA4.c-e |
| [4.9 Subconsultes](#pràctica-49--subconsultes) | Autònoma | ●●○ | RA4.f |
| [4.10 Optimització: mesurar abans i després](#pràctica-410--optimització-mesurar-abans-i-després) | Guiada | ●●● | RA4.g |
| [4.11 Repte: el quadre de comandament](#pràctica-411--repte-el-quadre-de-comandament) | Repte | ●●● | RA4.c-g |
| [Projecte EduGest · Tema 4](#projecte-edugest--tema-4-informes) | Projecte | ●●● | RA4 complet |

> [!IMPORTANT]
> Treballa sobre **EDUGEST amb les dades originals** (scripts 01 i 02) i amb `ALTER SESSION SET NLS_DATE_FORMAT = 'DD/MM/YYYY';`. Intenta cada consulta abans d'obrir la solució; com a mínim, comprova que obtens el **mateix nombre de files**.

---

## Pràctica 4.6 · Consultes resum

{{< practica num="4.6" tipo="Guiada" duracion="2 sessions" nivel="1" ra="RA4: c" sgbd="Oracle 26ai · EDUGEST" entrega="p7_1.sql" >}}

#### Objectiu

Usar funcions d'agregat, `GROUP BY` i `HAVING`, i entendre com influïxen els valors nuls en els resultats.

#### Pas a pas: com agrupa Oracle

{{% steps %}}

1. **Imagina que Oracle fa muntons.** Amb `GROUP BY localidad`, cada localitat és un muntó i les funcions d'agregat es calculen dins de cada muntó:

    ```mermaid
    flowchart LR
      T[(ALUMNO: 6 files)] --> E[Elx: 3]
      T --> A[Alacant: 2]
      T --> S[Santa Pola: 1]
    ```

2. **Escriu la consulta:**

    ```sql
    SELECT localidad, COUNT(*) AS alumnos
    FROM   alumno
    GROUP  BY localidad
    ORDER  BY alumnos DESC;
    ```

    | LOCALIDAD | ALUMNOS |
    |---|:-:|
    | Elche | 3 |
    | Alicante | 2 |
    | Santa Pola | 1 |

    {{< grafico tipo="barras" titulo="Alumnes per localitat (exemple)" datos="Elx=3;Alacant=2;Santa Pola=1" unidad="alumnes" >}}

3. **Distingix `WHERE` i `HAVING`:**

    | Clàusula | Filtra… | Exemple |
    |---|---|---|
    | `WHERE` | Files, **abans** d'agrupar | `WHERE nota_final < 5` |
    | `HAVING` | Grups, **després** d'agrupar | `HAVING COUNT(*) >= 2` |

4. **Recorda la regla d'or:** en el `SELECT` només hi pot haver columnes del `GROUP BY` o funcions d'agregat. Si no, `ORA-00979: not a GROUP BY expression`.

5. **Compta condicions amb `CASE` dins de `COUNT`:** `COUNT(CASE WHEN nota_final >= 5 THEN 1 END)` compta només els aprovats.

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Totals generals.** Quants alumnes hi ha, quants tenen grup i en quants grups distints estan?

    ```sql
    SELECT COUNT(*) AS alumnos, COUNT(cod_grupo) AS con_grupo, COUNT(DISTINCT cod_grupo) AS grupos
    FROM   alumno;
    ```

    | ALUMNOS | CON_GRUPO | GRUPOS |
    |---|---|---|
    | 32 | 29 | 5 |

    *1 fila*


2. **Agrupar per una columna.** Nombre d'alumnes per localitat, de més a menys.

    ```sql
    SELECT localidad, COUNT(*) AS alumnos
    FROM   alumno
    GROUP  BY localidad
    ORDER  BY alumnos DESC, localidad;
    ```

    | LOCALIDAD | ALUMNOS |
    |---|---|
    | Alicante | 13 |
    | Mutxamel | 6 |
    | Sant Joan d'Alacant | 4 |
    | El Campello | 3 |
    | Elche | 3 |
    | San Vicente del Raspeig | 3 |

    *6 files*


3. **Agrupar per diverses columnes.** Faltes i hores de falta per mes i per tipus (justificada o no).

    ```sql
    SELECT TO_CHAR(fecha, 'YYYY-MM') AS mes, justificada,
           COUNT(*) AS faltas, SUM(horas) AS horas
    FROM   falta_asistencia
    GROUP  BY TO_CHAR(fecha, 'YYYY-MM'), justificada
    ORDER  BY mes, justificada;
    ```

    | MES | JUSTIFICADA | FALTAS | HORAS |
    |---|---|---|---|
    | 2025-09 | N | 3 | 5 |
    | 2025-09 | S | 2 | 2 |
    | 2025-10 | N | 4 | 6 |
    | 2025-10 | S | 3 | 4 |
    | 2025-11 | N | 2 | 5 |
    | 2025-11 | S | 2 | 4 |
    | 2025-12 | N | 2 | 2 |
    | 2026-01 | N | 5 | 10 |
    | 2026-02 | N | 3 | 5 |
    | 2026-02 | S | 5 | 11 |
    | 2026-03 | N | 5 | 11 |
    | 2026-03 | S | 4 | 5 |
    | 2026-04 | N | 3 | 6 |
    | 2026-04 | S | 1 | 1 |
    | 2026-05 | S | 2 | 4 |

    *15 files*


4. **Filtrar grups.** Mòduls (per `id_modulo`) amb almenys un suspés i el seu nombre de suspesos, només si n'hi ha **dos o més**.

    ```sql
    SELECT id_modulo, COUNT(*) AS suspensos
    FROM   matricula
    WHERE  nota_final < 5
    GROUP  BY id_modulo
    HAVING COUNT(*) >= 2
    ORDER  BY suspensos DESC, id_modulo;
    ```

    | ID_MODULO | SUSPENSOS |
    |---|---|
    | 3 | 4 |
    | 18 | 3 |
    | 2 | 2 |
    | 6 | 2 |
    | 7 | 2 |
    | 10 | 2 |
    | 11 | 2 |
    | 13 | 2 |

    *8 files*


5. **Comptar condicions.** Per a cada convocatòria: matrícules, aprovades, suspeses i sense qualificar.

    ```sql
    SELECT convocatoria,
           COUNT(*) AS total,
           SUM(CASE WHEN nota_final >= 5 THEN 1 ELSE 0 END) AS aprobadas,
           SUM(CASE WHEN nota_final <  5 THEN 1 ELSE 0 END) AS suspensas,
           COUNT(*) - COUNT(nota_final)                    AS sin_calificar
    FROM   matricula
    GROUP  BY convocatoria
    ORDER  BY convocatoria;
    ```

    | CONVOCATORIA | TOTAL | APROBADAS | SUSPENSAS | SIN_CALIFICAR |
    |---|---|---|---|---|
    | 1 | 140 | 108 | 26 | 6 |
    | 2 | 3 | 2 | 1 | 0 |

    *2 files*


6. **Provoca els errors típics** i anota el missatge:

    ```sql
    SELECT localidad, nombre, COUNT(*) FROM alumno GROUP BY localidad;   -- ORA-00979
    SELECT localidad, COUNT(*) FROM alumno;                              -- ORA-00937
    SELECT localidad FROM alumno WHERE COUNT(*) > 3 GROUP BY localidad;  -- ORA-00934
    ```

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Al pas 1 entens per què `COUNT(*)` i `COUNT(cod_grupo)` donen resultats distints.
- [ ] Al pas 5, la suma d'aprovades, suspeses i sense qualificar coincidix amb el total de cada convocatòria.
- [ ] Saps corregir cada un dels tres errors del pas 6.
{{% /comprobacion %}}


## Pràctica 4.7 · Composicions pas a pas

{{< practica num="4.7" tipo="Guiada" duracion="2 sessions" nivel="2" ra="RA4: d, e" sgbd="Oracle 26ai · EDUGEST" entrega="p7_2.sql + respostes" >}}

#### Objectiu

Construir composicions de diverses taules seguint el camí de claus alienes, i decidir quan fa falta una composició externa.

#### Pas a pas: compondre taules sense perdre's

{{% steps %}}

1. **Dibuixa el camí entre les taules** abans d'escriure SQL. Cada fletxa és una condició `ON`:

    ```mermaid
    flowchart LR
      FA[FALTA] -->|id_alumno| AL[ALUMNO]
      FA -->|id_modulo| MO[MODULO]
      MO -->|cod_ciclo| CI[CICLO]
    ```

2. **Afig les taules d'una en una i compta files.** Si el nombre creix de colp, falta una condició:

    | Pas | FROM | Files |
    |:-:|---|:-:|
    | 1 | `falta` | 120 |
    | 2 | `+ JOIN alumno ON …` | 120 |
    | 3 | `+ JOIN modulo ON …` | 120 |
    | 4 | `+ CROSS JOIN modulo` (sense condició) | 2640 |

    {{< grafico tipo="barras" titulo="Files en cada pas (exemple)" datos="FALTA=120;+ ALUMNO=120;+ MODULO=120;Sense ON (cartesià)=2640" unidad="files" log="true" >}}

3. **Interna enfront d'externa amb un exemple de dues taules:**

    | PROFESOR | | IMPARTE | |
    |---|---|---|---|
    | id | nombre | id_profesor | mòdul |
    | 1 | Ana | 1 | BD |
    | 2 | Luis | | |

    | Consulta | Resultat |
    |---|---|
    | `profesor JOIN imparte` | Ana – BD |
    | `profesor LEFT JOIN imparte` | Ana – BD · **Luis – NULL** |

4. **El parany del `WHERE`:** una condició sobre la taula de la dreta en el `WHERE` elimina les files amb `NULL` i convertix la `LEFT JOIN` en interna. Posa-la en l'`ON`.

{{% /steps %}}

{{< join-lab >}}

#### Desenvolupament

{{% steps %}}

1. **Traça el camí.** Volem, per a cada falta d'assistència, el nom de l'alumne, el nom del mòdul i el cicle. Sobre el diagrama relacional d'EduGest, el camí és:

    ```mermaid
    flowchart LR
        F[FALTA_ASISTENCIA] -- id_matricula --> M[MATRICULA]
        M -- id_alumno --> A[ALUMNO]
        M -- id_modulo --> MO[MODULO]
        MO -- cod_ciclo --> C[CICLO]
    ```

2. **Afig les taules una a una** i comprova el nombre de files en cada pas. Si el nombre **augmenta** de forma inesperada, falta una condició o la composició no seguix una clau aliena.

    ```sql
    -- Pas a: només faltes
    SELECT COUNT(*) FROM falta_asistencia f;                                  -- 46
    -- Pas b: + matrícula
    SELECT COUNT(*) FROM falta_asistencia f
           JOIN matricula m ON m.id_matricula = f.id_matricula;              -- 46
    -- Pas c: + alumne i mòdul
    SELECT COUNT(*) FROM falta_asistencia f
           JOIN matricula m ON m.id_matricula = f.id_matricula
           JOIN alumno a    ON a.id_alumno    = m.id_alumno
           JOIN modulo mo   ON mo.id_modulo   = m.id_modulo;                 -- 46
    ```

3. **Escriu la consulta final**, limitada a les faltes no justificades de 3 hores:

    ```sql
    SELECT f.fecha, a.apellidos || ', ' || a.nombre AS alumno,
           mo.nombre AS modulo, c.cod_ciclo, f.horas
    FROM   falta_asistencia f
           JOIN matricula m ON m.id_matricula = f.id_matricula
           JOIN alumno a    ON a.id_alumno    = m.id_alumno
           JOIN modulo mo   ON mo.id_modulo   = m.id_modulo
           JOIN ciclo c     ON c.cod_ciclo    = mo.cod_ciclo
    WHERE  f.justificada = 'N' AND f.horas = 3
    ORDER  BY f.fecha;
    ```

    | FECHA | ALUMNO | MODULO | COD_CICLO | HORAS |
    |---|---|---|---|---|
    | 22/09/2025 | Quiles Marco, Valeria | Entornos de desarrollo | DAM | 3 |
    | 21/10/2025 | Ripoll Agulló, Iván | Sistemas de gestión empresarial | DAM | 3 |
    | 25/11/2025 | Cerdá Tomás, Nerea | Sistemas informáticos | DAM | 3 |
    | 06/01/2026 | Amorós Guillem, Sara | Diseño de interfaces web | DAW | 3 |
    | 21/01/2026 | Tomás Vidal, Álex | Lenguajes de marcas y sistemas de gestión de información | ASIR | 3 |
    | 25/02/2026 | Alemany Vidal, Martina | Sistemas de gestión empresarial | DAM | 3 |
    | 10/03/2026 | Cerdá Pérez, Tomás | Programación | DAM | 3 |
    | 19/03/2026 | Ferri Baeza, Adrián | Programación | DAM | 3 |
    | 25/03/2026 | Alemany Pérez, Daniel | Entornos de desarrollo | DAW | 3 |
    | 29/04/2026 | Alemany Vidal, Martina | Programación de servicios y procesos | DAM | 3 |

    *10 files*


4. **Provoca un producte cartesià** traient la condició `ON` de `MODULO` (en Oracle, substituïx `JOIN modulo mo ON ...` per `CROSS JOIN modulo mo`). Quantes files ixen ara al pas c? Per què?

5. **Interna enfront d'externa.** Executa les dues consultes i explica la diferència:

    ```sql
    -- (a) Interna
    SELECT c.cod_ciclo, COUNT(g.cod_grupo) AS grupos
    FROM   ciclo c JOIN grupo g ON g.cod_ciclo = c.cod_ciclo
    GROUP  BY c.cod_ciclo ORDER BY c.cod_ciclo;

    -- (b) Externa
    SELECT c.cod_ciclo, COUNT(g.cod_grupo) AS grupos
    FROM   ciclo c LEFT JOIN grupo g ON g.cod_ciclo = c.cod_ciclo
    GROUP  BY c.cod_ciclo ORDER BY c.cod_ciclo;
    ```

    | (a) Interna | | (b) Externa | |
    |---|---|---|---|
    | ASIR | 2 | ASIR | 2 |
    | DAM | 2 | DAM | 2 |
    | DAW | 2 | DAW | 2 |
    | | | **SMR** | **0** |

6. **La trampa del WHERE.** Volem tots els professors i les hores que impartixen **a 2DAM** (0 si no hi impartixen). Compara:

    ```sql
    -- (a) Incorrecta: el WHERE elimina qui no impartix a 2DAM
    SELECT p.nombre, NVL(SUM(i.horas_semanales), 0) AS horas_2dam
    FROM   profesor p LEFT JOIN imparte i ON i.id_profesor = p.id_profesor
    WHERE  i.cod_grupo = '2DAM'
    GROUP  BY p.id_profesor, p.nombre ORDER BY p.id_profesor;     -- 4 files

    -- (b) Correcta: la condició sobre la taula opcional va a l'ON
    SELECT p.nombre, NVL(SUM(i.horas_semanales), 0) AS horas_2dam
    FROM   profesor p LEFT JOIN imparte i
           ON i.id_profesor = p.id_profesor AND i.cod_grupo = '2DAM'
    GROUP  BY p.id_profesor, p.nombre ORDER BY p.id_profesor;     -- 12 files
    ```

    | NOMBRE | HORAS_2DAM |
    |---|---|
    | Marta | 0 |
    | Javier | 3 |
    | Lucía | 6 |
    | Andrés | 4 |
    | Elena | 0 |
    | Raúl | 3 |
    | Nuria | 0 |
    | Pablo | 0 |
    | Carmen | 0 |
    | Sergio | 0 |
    | Laura | 0 |
    | David | 0 |

    *12 files*


{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Les tres consultes del pas 2 tornen 46 files.
- [ ] Al pas 4 obtens 46 × 24 = 1104 files i saps explicar-ho.
- [ ] Saps explicar per què SMR només apareix amb `LEFT JOIN` i per què el `COUNT` dona 0 i no 1.
- [ ] Al pas 6, la versió (b) torna els 12 professors.
{{% /comprobacion %}}

---

## Pràctica 4.8 · Informes per a cap d'estudis

{{< practica num="4.8" tipo="Autónoma" duracion="3 sessions" nivel="2" ra="RA4: c, d, e" sgbd="Oracle 26ai · EDUGEST" entrega="p7_3.sql comentat" >}}

#### Objectiu

Resoldre de forma autònoma consultes de diverses taules, decidint el tipus de composició i combinant-les amb agrupaments.

#### Enunciat

**J1.** Llistat de mòduls amb el nom complet del seu cicle, només de 2n curs.

{{< solucion id="tema4-024" title="Solució J1" />}}

**J2.** Professorat amb el nom del seu departament i, si és cap d'algun departament, el nom d'eixe departament (si no, buit).

{{< solucion id="tema4-025" title="Solució J2" />}}

**J3.** Càrrega docent: per a cada professor que impartix classe, nombre de mòduls, nombre de grups distints i hores setmanals totals, de més a menys hores.

{{< solucion id="tema4-026" title="Solució J3" />}}

**J4.** Tots els grups amb el seu nombre d'alumnes i el seu tutor; han d'aparéixer els grups sense alumnes i sense tutor.

{{< solucion id="tema4-027" title="Solució J4" />}}

**J5.** Percentatge d'aprovats per mòdul de DAM (codi, nom, matrícules qualificades i percentatge amb un decimal), del pitjor al millor percentatge.

{{< solucion id="tema4-028" title="Solució J5" />}}

**J6.** Alumnat amb més de 3 hores de faltes **no justificades** en total (nom, grup i hores).

{{< solucion id="tema4-029" title="Solució J6" />}}

**J7.** Professorat del departament d'Informàtica i Comunicacions que **no** és tutor de cap grup.

{{< solucion id="tema4-030" title="Solució J7" />}}

**J8.** Per a cada alumne de 1DAM, la seua nota en *Bases de dades* (0484) i en *Programació* (0485) en la mateixa fila.

{{< solucion id="tema4-031" title="Solució J8" />}}

#### Pas a pas: construir un informe en tres voltes

{{% steps %}}

1. **Primera volta: les files.** Escriu la composició i comprova que ixen les files correctes, sense agrupar.
2. **Segona volta: el resum.** Afig `GROUP BY` i les funcions d'agregat.
3. **Tercera volta: la presentació.** Àlies, `ROUND`, `ORDER BY` i `NVL` perquè l'informe es llija bé.

Exemple: *nota mitjana per mòdul de 1DAW*.

```sql
SELECT mo.nombre                     AS modulo,
       COUNT(*)                      AS matriculas,
       ROUND(AVG(ma.nota_final), 2)  AS nota_media
FROM   matricula ma
JOIN   modulo    mo ON mo.id_modulo = ma.id_modulo
JOIN   alumno    al ON al.id_alumno = ma.id_alumno
WHERE  al.cod_grupo = '1DAW'
GROUP  BY mo.nombre
ORDER  BY nota_media DESC;
```

| MODULO | MATRICULAS | NOTA_MEDIA |
|---|:-:|:-:|
| Llenguatges de marques | 12 | 7,10 |
| Bases de dades | 12 | 6,45 |
| Programació | 12 | 5,80 |

{{< grafico tipo="barras" titulo="Nota mitjana per mòdul de 1DAW (exemple)" datos="Llenguatges de marques=7.1;Bases de dades=6.45;Programació=5.8" unidad="punts" >}}

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Has triat composició interna o externa segons la pregunta i ho justifiques en un comentari.
- [ ] J4 mostra 2ASIR amb 0 alumnes i «(sin tutor)».
- [ ] J5 no dividix entre les matrícules sense qualificar.
{{% /comprobacion %}}

---

## Pràctica 4.9 · Subconsultes

{{< practica num="4.9" tipo="Autónoma" duracion="2 sessions" nivel="2" ra="RA4: f" sgbd="Oracle 26ai · EDUGEST" entrega="p7_4.sql" >}}

#### Enunciat

**S1.** Alumnat de major edat (pot haver-hi empats).

{{< solucion id="tema4-032" title="Solució S1" />}}

**S2.** Mòduls de DAW amb més hores que **qualsevol** mòdul de 2n de DAM.

{{< solucion id="tema4-033" title="Solució S2" />}}

**S3.** Alumnes que tenen **alguna** falta d'assistència (usa `EXISTS`).

{{< solucion id="tema4-034" title="Solució S3" />}}

**S4.** Alumnes amb grup que **no** tenen cap falta.

{{< solucion id="tema4-035" title="Solució S4" />}}

**S5.** Per a cada alumne de 2DAW, la seua nota mitjana i la diferència amb la mitjana del **seu grup** (subconsulta correlacionada).

{{< solucion id="tema4-036" title="Solució S5" />}}

**S6.** El grup (o grups) amb més alumnes. Resol-ho amb una subconsulta al `HAVING`.

{{< solucion id="tema4-037" title="Solució S6" />}}

**S7.** Explica per què esta consulta no torna files i corregix-la de dues formes:

```sql
SELECT nombre FROM profesor WHERE id_profesor NOT IN (SELECT id_tutor FROM grupo);
```

{{< solucion id="tema4-038" title="Solució S7" />}}
#### Pas a pas: escriure una subconsulta de dins cap a fora

{{% steps %}}

1. **Escriu primer la consulta de dins** i executa-la sola. Exemple: *alumnes amb una nota major que la mitjana*.

    ```sql
    SELECT AVG(nota_final) FROM matricula;   -- 6,2
    ```

2. **Apega-la dins de la de fora** entre parèntesis:

    ```sql
    SELECT id_alumno, nota_final
    FROM   matricula
    WHERE  nota_final > (SELECT AVG(nota_final) FROM matricula);
    ```

3. **Tria l'operador segons el que retorna la de dins:**

    | La subconsulta retorna… | Operador | Exemple |
    |---|---|---|
    | Un valor | `=`, `>`, `<` | `> (SELECT AVG(...))` |
    | Una llista | `IN`, `NOT IN` | `IN (SELECT id_alumno FROM falta)` |
    | Existix alguna fila? | `EXISTS`, `NOT EXISTS` | `NOT EXISTS (SELECT 1 FROM matricula m WHERE m.id_alumno = a.id_alumno)` |

4. **Compte amb `NOT IN` i els nuls:** si la llista té un `NULL`, `NOT IN` no retorna res (ho vas veure en la pràctica 4.3). Usa `NOT EXISTS`.

    ```mermaid
    flowchart LR
      D["Consulta de dins<br/>AVG = 6,2"] -->|valor| F["Consulta de fora<br/>nota_final > 6,2"]
    ```

{{% /steps %}}


---

## Pràctica 4.10 · Optimització: mesurar abans i després

{{< practica num="4.10" tipo="Guiada" duracion="2 sessions" nivel="3" ra="RA4: g" sgbd="Oracle 26ai · SQL Developer (Explicar pla, Autotrace) o SQLcl" entrega="p7_6.sql + taula de mesuraments + captures dels plans" >}}

#### Objectiu

Comprovar amb mesuraments reals com afecten els índexs i la forma d'escriure una consulta al seu pla d'execució i al seu rendiment.

#### Context

EduGest té molt poques dades per a notar diferències. Simularem l'**històric d'accessos** del portal de l'alumnat durant diversos cursos: mig milió de files.

#### Pas a pas: com mesurar

{{% steps %}}

1. **Activa la mesura en SQLcl o SQL\*Plus:**

    ```sql
    SET AUTOTRACE TRACEONLY STATISTICS
    ```

2. **Fixa't en una sola xifra: `consistent gets`** (blocs llegits). Com menys, millor.

3. **Mesura abans i després de cada canvi** i anota-ho en una taula. Exemple:

    | Consulta | Sense índex | Amb índex |
    |---|---:|---:|
    | Buscar els accessos d'un alumne | 1 850 | 12 |
    | Mateixa busca amb `UPPER(columna)` | 1 850 | 1 850 |
    | 20 % de la taula (`seccion = 'NOTAS'`) | 1 850 | 1 850 |

    {{< grafico tipo="barras" titulo="Blocs llegits (consistent gets) en la busca per alumne" datos="Sense índex=1850;Amb índex=12" unidad="blocs" log="true" >}}

4. **Mira el pla per a saber per què:**

    ```sql
    EXPLAIN PLAN FOR SELECT * FROM acceso_portal WHERE id_alumno = 7;
    SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
    ```

    | Operació en el pla | Significa |
    |---|---|
    | `TABLE ACCESS FULL` | Llig tota la taula |
    | `INDEX RANGE SCAN` | Usa l'índex |

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Crea i omple la taula** (connectat com `EDUGEST`). `CONNECT BY LEVEL` és un truc d'Oracle per a generar files:

    ```sql
    CREATE TABLE acceso_portal (
        id_acceso   NUMBER(10)   CONSTRAINT pk_acceso_portal PRIMARY KEY,
        id_alumno   NUMBER(6)    NOT NULL,
        fecha_hora  DATE         NOT NULL,
        ip          VARCHAR2(15) NOT NULL,
        seccion     VARCHAR2(20) NOT NULL
    );

    INSERT INTO acceso_portal
    SELECT LEVEL,
           MOD(LEVEL * 7, 5000) + 1,
           DATE '2022-09-01' + MOD(LEVEL * 13, 1460) + MOD(LEVEL, 86400) / 86400,
           '10.0.' || MOD(LEVEL, 256) || '.' || MOD(LEVEL * 3, 256),
           CASE MOD(LEVEL, 5) WHEN 0 THEN 'NOTAS' WHEN 1 THEN 'FALTAS' WHEN 2 THEN 'HORARIO'
                              WHEN 3 THEN 'MENSAJES' ELSE 'PERFIL' END
    FROM   dual
    CONNECT BY LEVEL <= 500000;
    COMMIT;

    EXEC DBMS_STATS.GATHER_TABLE_STATS(USER, 'ACCESO_PORTAL');
    SET TIMING ON
    ```

2. **Consulta 1: buscar per alumne sense índex.**

    ```sql
    SELECT COUNT(*) FROM acceso_portal WHERE id_alumno = 1234;
    ```

    Obtín el pla (F10 en SQL Developer, o `EXPLAIN PLAN FOR ...` + `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);`). Anota l'operació, el cost i el temps. Ha d'aparéixer `TABLE ACCESS FULL`.

3. **Crea un índex** i repetix el mesurament:

    ```sql
    CREATE INDEX ix_acceso_alumno ON acceso_portal (id_alumno);
    ```

    El pla ha de canviar a `INDEX RANGE SCAN`, amb un cost molt menor. Com que només es demana `COUNT(*)`, Oracle ni tan sols necessita llegir la taula.

4. **Consulta 2: funció sobre la columna.** Compara estes dues consultes equivalents:

    ```sql
    -- (a) Funció sobre la columna fecha_hora
    SELECT COUNT(*) FROM acceso_portal WHERE TRUNC(fecha_hora) = DATE '2024-03-15';
    -- (b) Rang sobre la columna sense modificar-la
    SELECT COUNT(*) FROM acceso_portal
    WHERE  fecha_hora >= DATE '2024-03-15' AND fecha_hora < DATE '2024-03-16';
    ```

    Crea `CREATE INDEX ix_acceso_fecha ON acceso_portal (fecha_hora);` i compara els plans de (a) i (b). Només (b) pot usar l'índex.

5. **Consulta 3: selectivitat.** Amb un índex sobre `seccion`, usa Oracle l'índex per a `WHERE seccion = 'NOTAS'`? Eixa condició torna el 20 % de la taula: el més probable és que l'optimitzador preferisca `TABLE ACCESS FULL`. Comprova-ho i explica per què és la decisió correcta.

6. **Consulta 4: composició.** Mesura la composició amb `ALUMNO` abans i després que existisca l'índex `ix_acceso_alumno`:

    ```sql
    SELECT a.cod_grupo, COUNT(*) AS accesos
    FROM   acceso_portal ap JOIN alumno a ON a.id_alumno = ap.id_alumno
    GROUP  BY a.cod_grupo;
    ```

7. **Neteja** en acabar: `DROP TABLE acceso_portal PURGE;`

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
Completa la taula de mesuraments amb les teues dades (els valors exactes depenen del teu equip):

| Consulta | Sin índice: operación / coste / tiempo | Con índice: operación / coste / tiempo |
|---|---|---|
| 1 · `id_alumno = 1234` | `TABLE ACCESS FULL` / … / … | `INDEX RANGE SCAN` / … / … |
| 2a · `TRUNC(fecha_hora) = ...` | | |
| 2b · rango de fechas | | |
| 3 · `seccion = 'NOTAS'` | | |
| 4 · composición con `ALUMNO` | | |

- [ ] La consulta 1 torna 100 accessos i el seu cost baixa de forma clara amb l'índex.
- [ ] Expliques per què 2a no usa l'índex i com ho aconseguiries sense reescriure-la (índex basat en funció sobre `TRUNC(fecha_hora)`).
- [ ] Expliques per què en la consulta 3 un accés complet pot ser millor que l'índex.

> [!WARNING]
> Els mesuraments de temps varien entre execucions perquè Oracle guarda en memòria cau els blocs llegits. Executa cada consulta **dos o tres voltes** i anota el temps de les últimes. El **cost** del pla és una estimació de l'optimitzador, no un temps.
{{% /comprobacion %}}

#### Ampliació

Afig `/*+ FULL(ap) */` just després de `SELECT` en la consulta 1 amb índex i compara. Els *hints* obliguen l'optimitzador a usar un pla concret; en producció només s'usen quan s'ha demostrat que l'optimitzador s'equivoca.

---

## Pràctica 4.11 · Repte: el quadre de comandament

{{< practica num="4.11" tipo="Reto" duracion="2 sessions" nivel="3" ra="RA4: c, d, e, f, g" sgbd="Oracle 26ai · EDUGEST" entrega="p7_7.sql + defensa oral" >}}

#### Enunciat

La direcció vol un **quadre de comandament** amb una sola consulta per indicador. Resol cadascun amb la tècnica que consideres més adequada i justifica l'elecció:

1. Per a cada cicle (inclòs SMR): nombre de grups, d'alumnes, de matrícules i nota mitjana.
2. Per a cada professor que impartix classe: la nota mitjana dels seus alumnes en els mòduls que impartix **en els grups en què els impartix**. (Compte: la composició entre `IMPARTE` i `MATRICULA` ha d'usar el mòdul **i** el grup de l'alumne.)
3. Alumnes que han suspés **tots** els mòduls en què estan qualificats.
4. Percentatge d'hores de falta justificades sobre el total, per grup.
5. Escriu una de les consultes anteriors de dues formes distintes (per exemple, subconsulta enfront de composició) i compara els seus plans d'execució.

#### Pas a pas: dividir el repte en peces

{{% steps %}}

1. **Resol cada pregunta per separat** i guarda cada consulta amb un comentari.
2. **Per al percentatge, calcula primer les dues xifres** i després dividix:

    | Grup | Hores justificades | Hores totals | % |
    |---|---:|---:|---:|
    | 1DAW | 30 | 120 | 25 % |
    | 2DAW | 45 | 90 | 50 % |

    ```sql
    ROUND(100 * SUM(CASE WHEN justificada = 'S' THEN horas END) / SUM(horas), 1)
    ```

    {{< grafico tipo="barras" titulo="Hores de falta justificades per grup (exemple)" datos="1DAW=25;2DAW=50" unidad="%" >}}

3. **Per a «tots els mòduls suspesos»**, pensa-ho al revés: alumnes per als quals **no existix** cap mòdul aprovat.
4. **Compara les dues versions** d'una consulta amb `EXPLAIN PLAN` i anota quina llig menys blocs.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] L'indicador 1 té 4 files i SMR apareix amb zeros.
- [ ] L'indicador 2 no barreja alumnes d'altres grups amb el mateix mòdul.
- [ ] Pots defendre cada consulta i explicar el seu pla d'execució.

{{% details title="Pista per a l'indicador 3" %}}
«Tots suspesos» equival a «no n'hi ha cap d'aprovat» i «en té almenys un de qualificat»: `NOT EXISTS (... nota_final >= 5)` i `EXISTS (... nota_final IS NOT NULL)`. Una altra forma: `GROUP BY` alumne amb `HAVING MAX(nota_final) < 5`.
{{% /details %}}
{{% /comprobacion %}}

---

## Projecte EduGest · Tema 4: informes

{{< practica num="EduGest-4" tipo="Proyecto" duracion="Treball transversal (2 setmanes)" nivel="3" ra="RA4: a, c, d, e, f, g" sgbd="Oracle 26ai · EDUGEST" entrega="edugest/06_informes.sql + docs/07-optimizacion.md" >}}

#### Enunciat

1. Escriu **deu informes** per a EduGest que en conjunt usen: composicions internes i externes (almenys tres taules en algun), consultes resum amb `HAVING` i subconsultes (una correlacionada i una amb `EXISTS`).
2. **Optimització:** tria dos dels teus informes, obtín el seu pla d'execució, proposa una millora (índex o reescriptura) i documenta l'abans i el després en `07-optimizacion.md`. Si EduGest té poques dades per a notar la diferència, explica-ho i recolza't en la pràctica 4.10.

#### Pas a pas: documentar una optimització

{{% steps %}}

1. **Tria un informe lent** i guarda el seu pla i els seus `consistent gets`.
2. **Proposa un canvi** (un índex o reescriure la consulta).
3. **Torna a mesurar** i ompli la taula:

    | Informe | Canvi | Blocs abans | Blocs després | Millora |
    |---|---|---:|---:|---:|
    | Faltes per alumne | Índex en `falta(id_alumno)` | 540 | 18 | 30 vegades |

4. **Afig un gràfic** amb les dues xifres i una conclusió d'una frase.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Cada informe té un comentari amb el perfil que l'usa, la pregunta que respon i el nombre de files.
- [ ] El document d'optimització inclou els plans abans i després.
{{% /comprobacion %}}
