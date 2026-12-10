---
title: "Pràctiques"
weight: 11
bookToc: true
---

# Tema 6 · Pràctiques · Còpies de seguretat, importació i exportació

{{< ra "RA6:a,b,c,d,e,f,g,h" >}}

| Pràctica | Tipus | Nivell | CE principals |
|---|---|---|---|
| [6.1 Còpia lògica i restauració de la base de dades EduGest](#pràctica-61--còpia-lògica-i-restauració-de-la-base-de-dades-edugest) | Guiada | ●●○ | RA6.a, RA6.b, RA6.c |
| [6.2 Exportar dades a CSV, JSON i SQL](#pràctica-62--exportar-dades-a-csv-json-i-sql) | Guiada | ●○○ | RA6.d, RA6.e |
| [6.3 Importar amb SQL\*Loader i llegir els errors](#pràctica-63--importar-amb-sqlloader-i-llegir-els-errors) | Autònoma | ●●○ | RA6.f, RA6.g |
| [6.4 D'Oracle a PostgreSQL](#pràctica-64--doracle-a-postgresql) | Guiada | ●●○ | RA6.e, RA6.f, RA6.h |
| [6.5 Repte: pla de còpies i simulacre de desastre](#pràctica-65--repte-pla-de-còpies-i-simulacre-de-desastre) | Repte | ●●● | RA6.a, RA6.b, RA6.c, RA6.g |
| [Projecte EduGest · Tema 6](#projecte-edugest--tema-6-seguretat-de-la-informació) | Projecte | ●●● | RA6 complet |

> [!IMPORTANT]
> Estes pràctiques suposen que tens EduGest carregat i els contenidors `oracle26ai` en marxa (i, per a la pràctica 6.4, PostgreSQL) (guia d'[entorn](/guia/entorno)). Les comprovacions de files suposen les dades originals: 32 alumnes i 143 matrícules.

---

## Pràctica 6.1 · Còpia lògica i restauració de la base de dades EduGest

{{< practica num="6.1" tipo="Guiada" duracion="2 sessions" nivel="2" ra="RA6: a, b, c" sgbd="Oracle 26ai · Data Pump · Docker" entrega="edugest_exp.log + edugest_imp.log + captures de la comprovació" >}}

#### Objectiu

Fer una còpia lògica de l'esquema `EDUGEST`, traure-la del contenidor i restaurar-la en un esquema de proves, comprovant que no s'ha perdut res.

#### Pas a pas: el viatge d'una còpia

{{% steps %}}

1. **Mira el camí complet** que seguix la còpia des de la base de dades fins al teu equip i de tornada:

    ```mermaid
    flowchart LR
      BD[(Esquema EDUGEST)] -->|expdp| DMP[edugest.dmp en el contenidor]
      DMP -->|docker cp| PC[El teu equip]
      DMP -->|impdp + remap_schema| COPIA[(Esquema EDUGEST_COPIA)]
    ```

2. **Exporta i llig el final del log.** Ha d'acabar sense errors:

    ```text
    Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
    Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
      /opt/oracle/admin/FREE/dpdump/…/edugest.dmp
    Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed
    ```

3. **Compara les files** de l'original i de la còpia taula a taula:

    | Taula | EDUGEST | EDUGEST_COPIA | Coincidix? |
    |---|---:|---:|:-:|
    | ALUMNO | 60 | 60 | ✓ |
    | MATRICULA | 240 | 240 | ✓ |
    | FALTA_ASISTENCIA | 120 | 120 | ✓ |

    {{< grafico tipo="barras" titulo="Files per taula en la còpia restaurada (exemple)" datos="ALUMNO=60;MATRICULA=240;FALTA_ASISTENCIA=120;MODULO=36" unidad="files" >}}

4. **Distingix els dos tipus de còpia:**

    | | Còpia lògica (Data Pump) | Còpia física (RMAN) |
    |---|---|---|
    | Què guarda | Objectes i files | Fitxers de la base de dades |
    | Servix per a | Moure un esquema, recuperar una taula | Recuperar tota la base de dades |
    | Es pot restaurar en un altre usuari | Sí (`remap_schema`) | No |

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Localitza el directori de Data Pump.** Com a `SYSTEM` a `FREEPDB1`:

    ```sql
    SELECT directory_path FROM dba_directories WHERE directory_name = 'DATA_PUMP_DIR';
    ```

    Anota la ruta. És la mateixa carpeta que conté les dades de la base de dades, o una apartada?

2. **Exporta l'esquema.** En una terminal del teu equip:

    ```bash
    docker exec -it oracle26ai expdp system/Oracle_2026@//localhost:1521/FREEPDB1 \
      schemas=EDUGEST directory=DATA_PUMP_DIR dumpfile=edugest_%U.dmp logfile=edugest_exp.log
    ```

    Llig les últimes línies. Ha d'aparéixer `successfully completed`. Anota quantes files va exportar d'`ALUMNO` i de `MATRICULA`.

3. **Trau la còpia del contenidor** i comprova la seua grandària:

    ```bash
    mkdir -p copias
    docker cp oracle26ai:<ruta-del-pas-1>/edugest_01.dmp ./copias/
    docker cp oracle26ai:<ruta-del-pas-1>/edugest_exp.log ./copias/
    ```

4. **Crea l'usuari de proves** (com a `SYSTEM`):

    ```sql
    CREATE USER edugest_copia IDENTIFIED BY "Copia_2026"
      DEFAULT TABLESPACE users QUOTA UNLIMITED ON users;
    GRANT CREATE SESSION, CREATE TABLE, CREATE SEQUENCE TO edugest_copia;
    ```

5. **Restaura en l'esquema de proves:**

    ```bash
    docker exec -it oracle26ai impdp system/Oracle_2026@//localhost:1521/FREEPDB1 \
      directory=DATA_PUMP_DIR dumpfile=edugest_%U.dmp logfile=edugest_imp.log \
      remap_schema=EDUGEST:EDUGEST_COPIA
    ```

6. **Comprova la restauració** comparant recomptes i diferències:

    ```sql
    SELECT 'ALUMNO' tabla, (SELECT COUNT(*) FROM edugest.alumno) original,
                           (SELECT COUNT(*) FROM edugest_copia.alumno) copia FROM dual
    UNION ALL
    SELECT 'MATRICULA', (SELECT COUNT(*) FROM edugest.matricula),
                        (SELECT COUNT(*) FROM edugest_copia.matricula) FROM dual;

    SELECT * FROM edugest.alumno MINUS SELECT * FROM edugest_copia.alumno;
    ```

7. **Obtín només l'estructura.** Executa `impdp` amb `sqlfile=estructura.sql` (sense `remap_schema` i sense importar). Obri el fitxer generat: reconeixes les sentències `CREATE TABLE` del tema 2?

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] `edugest_exp.log` acaba amb `successfully completed` i el bolcat `.dmp` està fora del contenidor.
- [ ] El pas 6 mostra 32 alumnes i 143 matrícules en l'original i en la còpia, i la consulta amb `MINUS` torna 0 files.
- [ ] Saps explicar per què es restaura primer en `EDUGEST_COPIA` i no damunt d'`EDUGEST`.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - `ORA-39087` o `ORA-39070`: el nom del directori és incorrecte o t'has connectat a la CDB. Usa `FREEPDB1`.
> - `ORA-01918: user 'EDUGEST_COPIA' does not exist`: et vas saltar el pas 4.
> - El `.dmp` no apareix en fer `docker cp`: la ruta ha de ser la del pas 1, **dins del contenidor**.

#### Ampliació

Repetix l'exportació amb `content=metadata_only` i amb `tables=ALUMNO query=ALUMNO:"WHERE cod_grupo='1DAM'"`. Compara la grandària dels tres bolcats.

---

## Pràctica 6.2 · Exportar dades a CSV, JSON i SQL

{{< practica num="6.2" tipo="Guiada" duracion="1 sessió" nivel="1" ra="RA6: d, e" sgbd="Oracle 26ai · SQLcl · SQL Developer" entrega="alumnado.csv + alumnado.json + alumnado_insert.sql" >}}

#### Objectiu

Exportar el mateix resultat a diferents formats amb ferramentes de línia d'ordres i amb l'assistent gràfic.

#### Pas a pas: la mateixa dada en tres formats

{{% steps %}}

1. **Mira com queda una mateixa fila** en cada format. Fila d'exemple: grup `1DAW`, nom `1r DAW, vesprada`, tutor sense assignar.

    | Format | Com es veu |
    |---|---|
    | CSV | `"1DAW","1r DAW, vesprada",` |
    | JSON | `{"cod_grupo":"1DAW","nombre":"1r DAW, vesprada","id_tutor":null}` |
    | SQL | `INSERT INTO grupo VALUES ('1DAW','1r DAW, vesprada',NULL);` |

2. **Fixa't en els dos casos difícils:**

    | Cas | CSV | JSON | SQL |
    |---|---|---|---|
    | Text amb coma | Necessita cometes | Sense problema | Sense problema |
    | Valor nul | Camp buit | `null` | `NULL` |

3. **Canvia el format en SQLcl** amb una sola ordre abans de la consulta:

    ```sql
    SET SQLFORMAT CSV
    SELECT * FROM grupo;
    SET SQLFORMAT JSON
    SELECT * FROM grupo;
    SET SQLFORMAT INSERT
    SELECT * FROM grupo;
    SET SQLFORMAT DEFAULT
    ```

4. **Compara la grandària dels fitxers** que obtingues:

    {{< grafico tipo="barras" titulo="Grandària del mateix llistat en cada format (exemple)" datos="CSV=2.1;JSON=5.8;SQL=6.4" unidad="KB" nota="El CSV és el més xicotet perquè no repetix els noms de les columnes." >}}

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **CSV amb SQLcl.** Connectat com a `EDUGEST`:

    ```sql
    SET SQLFORMAT csv
    SPOOL alumnado.csv
    SELECT nia, nombre, apellidos, cod_grupo FROM alumno ORDER BY nia;
    SPOOL OFF
    ```

    Obri el fitxer amb un editor de text i amb un full de càlcul. Es veuen bé els accents en els dos?

2. **JSON i sentències `INSERT`:**

    ```sql
    SET SQLFORMAT json
    SPOOL alumnado.json
    SELECT nia, nombre, apellidos, cod_grupo FROM alumno ORDER BY nia;
    SPOOL OFF

    SET SQLFORMAT insert
    SPOOL alumnado_insert.sql
    SELECT nia, nombre, apellidos, cod_grupo FROM alumno ORDER BY nia;
    SPOOL OFF
    SET SQLFORMAT default
    ```

3. **Assistent gràfic.** En SQL Developer: clic dret sobre la taula `GRUPO` → *Exportar*. Tria format *CSV*, marca *Capçalera* i guarda el fitxer. Repetix amb format *insert*.

4. **Compara les tres eixides** en una taula: format, grandària del fitxer i què passa amb una columna que continga una coma o un valor nul.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] `alumnado.csv` té 33 línies (capçalera i 32 alumnes).
- [ ] `alumnado_insert.sql` conté 32 sentències `INSERT`.
- [ ] Has localitzat en el CSV un camp entre cometes i pots explicar per què.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> Si el fitxer es crea buit, vas oblidar tancar amb `SPOOL OFF` o vas executar la consulta abans de `SPOOL`. Si els accents isquen malament en el full de càlcul, és un problema de **codificació** en obrir-lo, no de l'exportació.

---

## Pràctica 6.3 · Importar amb SQL\*Loader i llegir els errors

{{< practica num="6.3" tipo="Autónoma" duracion="1 sessió" nivel="2" ra="RA6: f, g" sgbd="Oracle 26ai · SQL*Loader" entrega="carga_alumnos.ctl + carga.log + carga.bad + informe" >}}

#### Objectiu

Carregar un fitxer CSV en una taula, localitzar les files rebutjades i explicar la causa de cada rebuig a partir del registre.

#### Enunciat

Crea la taula de destinació com a `EDUGEST`:

```sql
CREATE TABLE alumno_carga (
  nia        CHAR(8)       CONSTRAINT pk_alumno_carga PRIMARY KEY,
  nombre     VARCHAR2(50)  NOT NULL,
  apellidos  VARCHAR2(80),
  cod_grupo  VARCHAR2(6)   CONSTRAINT ck_alumno_carga_grupo
             CHECK (cod_grupo IN ('1DAM','2DAM','1DAW','2DAW','1ASIR','2ASIR'))
);
```

Guarda este contingut com a `alumnos_nuevos.csv` (UTF-8):

```text
nia,nombre,apellidos,cod_grupo
10460001,Lucía,Marín Soler,1ASIR
10460002,Pau,Giner Calvo,1ASIR
10460003,Aitana,Pérez Ruiz,1ASIR
10460004,Marc,"Vidal, Ferrando",1ASIR
10460002,Pablo,Giner Calvo,1ASIR
10460006,,Sempere Mira,1ASIR
10460007,Nuria,Beltrán Pons,3ASIR
10460008,Iván,Cano Lillo,1ASIR
```

1. Escriu el fitxer de control `carga_alumnos.ctl` (usa `CHARACTERSET UTF8`, `OPTIONS (SKIP=1)` per a saltar la capçalera, `APPEND` i els separadors adequats).
2. Copia els dos fitxers al contenidor (`docker cp ... oracle26ai:/tmp/`) i executa `sqlldr` amb `docker exec -w /tmp`, indicant `log=` i `bad=`.
3. Obri el `.log` i el `.bad`. Ompli una taula amb una fila per cada registre rebutjat: número de línia, codi `ORA-` i causa.
4. Corretgix el CSV (no la taula) i torna a carregar **només** les files rebutjades.

{{% details title="Pista: estructura del fitxer de control" %}}
Necessites `OPTIONS`, `LOAD DATA`, `CHARACTERSET`, `INFILE`, `APPEND`, `INTO TABLE`, `FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'`, `TRAILING NULLCOLS` i la llista de columnes entre parèntesis. Consulta l'exemple de la teoria §5.3.
{{% /details %}}

#### Pas a pas: com treballa SQL*Loader

{{% steps %}}

1. **Mira els fitxers que entren i ixen:**

    ```mermaid
    flowchart LR
      CSV[alumnos.csv] --> L{{sqlldr}}
      CTL[carga_alumnos.ctl] --> L
      L --> T[(Taula ALUMNO)]
      L --> LOG[carga.log: resum]
      L --> BAD[carga.bad: files rebutjades]
    ```

2. **Escriu el fitxer de control amb este esquelet:**

    ```text
    OPTIONS (SKIP=1)
    LOAD DATA
    CHARACTERSET UTF8
    INFILE 'alumnos.csv'
    APPEND INTO TABLE alumno
    FIELDS TERMINATED BY ';' OPTIONALLY ENCLOSED BY '"'
    (nia, nombre, apellidos, fecha_nacimiento DATE "YYYY-MM-DD", email)
    ```

3. **Llig el resum del `.log`:**

    ```text
      18 Rows successfully loaded.
       2 Rows not loaded due to data errors.
    ```

    {{< grafico tipo="barras" titulo="Resultat de la càrrega (exemple)" datos="Carregades=18;Rebutjades=2" unidad="files" >}}

4. **Busca la causa de cada rebuig** en el `.log` i apunta-la:

    | Línia del CSV | Error | Causa | Correcció en el CSV |
    |:-:|---|---|---|
    | 7 | ORA-01840 | Data `2008-13-02` (mes 13) | `2008-02-13` |
    | 15 | ORA-00001 | NIA repetit | Posar el NIA correcte |

5. **Torna a carregar només les files corregides** (el `.bad` ja conté només eixes files).

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Després de la primera càrrega, `SELECT COUNT(*) FROM alumno_carga;` torna **5** i el log indica 3 files rebutjades.
- [ ] Has identificat una violació de clau primària (`ORA-00001`), un valor nul en columna obligatòria (`ORA-01400`) i una violació de `CHECK` (`ORA-02290`).
- [ ] Després de la correcció, la taula té 8 files sense duplicats.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - `SQL*Loader-350: Syntax error`: revisa comes i parèntesis del `.ctl`.
> - Accents corruptes (`LucÃ­a`): falta `CHARACTERSET UTF8` o el CSV no està guardat en UTF-8.
> - `SQL*Loader-500: Unable to open file`: el CSV no està en la carpeta des d'on executes (`-w /tmp`).

---

## Pràctica 6.4 · D'Oracle a PostgreSQL

{{< practica num="6.4" tipo="Guiada" duracion="1 sessió" nivel="2" ra="RA6: e, f, h" sgbd="Oracle 26ai · SQLcl · PostgreSQL 17" entrega="alumnado.csv + captures de la verificació" >}}

#### Objectiu

Transferir informació entre dos sistemes gestors diferents i comprovar que no es perd ni es deforma.

#### Pas a pas: moure dades entre gestors

{{% steps %}}

1. **Mira el recorregut:**

    ```mermaid
    flowchart LR
      O[(Oracle: ALUMNO)] -->|SQLcl SET SQLFORMAT CSV| C[alumno.csv]
      C -->|psql \copy| P[(PostgreSQL: alumno)]
    ```

2. **Traduïx els tipus** abans de crear la taula de destinació:

    | Oracle | PostgreSQL |
    |---|---|
    | `VARCHAR2(80)` | `VARCHAR(80)` |
    | `NUMBER(6)` | `INTEGER` |
    | `NUMBER(4,2)` | `NUMERIC(4,2)` |
    | `DATE` | `DATE` (o `TIMESTAMP` si guarda l'hora) |
    | `CHAR(1)` amb `'S'`/`'N'` | `BOOLEAN` o `CHAR(1)` |

3. **Exporta les dates en ISO** (`YYYY-MM-DD`): és el format que entenen tots els gestors.

4. **Verifica amb les mateixes consultes en els dos costats:**

    | Comprovació | Oracle | PostgreSQL |
    |---|:-:|:-:|
    | `SELECT COUNT(*) FROM alumno` | 60 | 60 |
    | `SELECT MIN(fecha_nacimiento) FROM alumno` | 2001-03-14 | 2001-03-14 |
    | `SELECT COUNT(*) FROM alumno WHERE email IS NULL` | 4 | 4 |

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Exporta l'alumnat des d'Oracle** a CSV, amb les dates en ISO 8601:

    ```sql
    SET SQLFORMAT csv
    SPOOL alumnado.csv
    SELECT nia, nombre, apellidos, cod_grupo,
           TO_CHAR(fecha_nacimiento, 'YYYY-MM-DD') AS fecha_nacimiento
    FROM   alumno ORDER BY nia;
    SPOOL OFF
    ```

    Obri el fitxer: ha de tindre una capçalera i 32 files.

2. **Arranca PostgreSQL** i crea la taula de destinació. Els tipus d'Oracle es **mapen** als de la destinació (`VARCHAR2` → `VARCHAR`, `DATE` → `DATE`):

    ```bash
    docker run -d --name pg17 -e POSTGRES_PASSWORD=Postgres_2026 -p 5432:5432 postgres:17
    docker cp alumnado.csv pg17:/tmp/
    docker exec -it pg17 psql -U postgres
    ```

    ```sql
    CREATE TABLE alumnado (
        nia              VARCHAR(8)   PRIMARY KEY,
        nombre           VARCHAR(100) NOT NULL,
        apellidos        VARCHAR(100) NOT NULL,
        cod_grupo        VARCHAR(10),
        fecha_nacimiento DATE
    );
    ```

3. **Importa el CSV** amb `\copy`:

    ```sql
    \copy alumnado FROM '/tmp/alumnado.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8')
    ```

4. **Verifica** en PostgreSQL i compara amb Oracle:

    ```sql
    SELECT COUNT(*) FROM alumnado;
    SELECT * FROM alumnado WHERE nia = '10450037';
    SELECT cod_grupo, COUNT(*) FROM alumnado GROUP BY cod_grupo ORDER BY 1;
    SELECT pg_typeof(fecha_nacimiento) FROM alumnado LIMIT 1;
    ```

    A Oracle, `SELECT COUNT(*) FROM alumno;` i `SELECT cod_grupo, COUNT(*) FROM alumno GROUP BY cod_grupo ORDER BY 1;` han de donar els mateixos números.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] El recompte de PostgreSQL és 32 i coincidix amb Oracle.
- [ ] L'alumne de NIA 10450037 apareix com «Adrián Ferri Baeza», amb l'accent ben posat.
- [ ] La data de naixement és de tipus `date` i els alumnes sense grup tenen `cod_grupo` nul.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> Si `\copy` informa de `invalid byte sequence for encoding "UTF8"`, el fitxer no està en UTF-8. Si diu `extra data after last expected column`, el CSV té més columnes que la taula de destinació: revisa que la `SELECT` i el `CREATE TABLE` coincidisquen.

---

## Pràctica 6.5 · Repte: pla de còpies i simulacre de desastre

{{< practica num="6.5" tipo="Reto" duracion="2 sessions" nivel="3" ra="RA6: a, b, c, g" sgbd="Oracle 26ai · Data Pump · Docker" entrega="plan_copias.md + copia_edugest.sh + registre del simulacre" >}}

#### Enunciat

L'institut et demana que protegisques EduGest. Has de lliurar:

1. **Un pla de còpies** (una pàgina) amb: què es copia, tipus de còpia, freqüència, on es guarda (regla 3-2-1), qui pot restaurar, quant es conserva, RPO i RTO justificats per a la secretaria durant el període d'avaluacions.
2. **Un guió** `copia_edugest.sh` que exporte l'esquema amb Data Pump, pose la data en el nom del fitxer, traga el `.dmp` i el `.log` del contenidor, **comprove** que el log conté `successfully completed` i avise si no és així.
3. **Un simulacre de desastre** sobre `EDUGEST_COPIA`: pren una còpia, esborra dades amb un `DELETE` sense `WHERE`, restaura-les amb `impdp` (`table_exists_action=REPLACE`) i demostra amb recomptes que has tornat a l'estat anterior. Registra l'hora d'inici i de fi: eixe és el teu RTO real.

{{% details title="Pista: comprovar el log en un guió" %}}
`grep -q "successfully completed" edugest_exp.log || echo "ERROR: la còpia ha fallat"`.
{{% /details %}}

#### Pas a pas: un pla de còpies senzill

{{% steps %}}

1. **Aprén la regla 3-2-1:** 3 còpies de les dades, en 2 suports distints i 1 fora del centre.

    ```mermaid
    flowchart LR
      BD[(Dades originals)] --> C1[Còpia 1: disc del servidor]
      BD --> C2[Còpia 2: NAS del centre]
      BD --> C3[Còpia 3: núvol o fora de l'edifici]
    ```

2. **Ompli el pla en una taula.** Exemple:

    | Què | Tipus | Quan | On | Quant es guarda |
    |---|---|---|---|---|
    | Esquema EDUGEST | Data Pump complet | Cada nit (02:00) | NAS + núvol | 30 dies |
    | Esquema EDUGEST | Data Pump complet | Cada diumenge | Disc extern | 12 setmanes |

3. **Calcula el RPO i el RTO:**

    | Concepte | Pregunta | Exemple |
    |---|---|---|
    | RPO | Quantes dades puc perdre com a màxim? | 24 hores (una còpia al dia) |
    | RTO | Quant tarde a tornar a funcionar? | 1 hora |

4. **Fes el simulacre i cronometra cada pas:**

    {{< grafico tipo="barras" titulo="Temps de cada pas del simulacre (exemple)" datos="Detectar el problema=5;Localitzar la còpia=3;impdp=4;Comprovar recomptes=3" unidad="minuts" >}}

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] El pla complix 3-2-1 i justifica l'RPO.
- [ ] El guió genera un fitxer amb data en el nom i detecta una fallada (prova-ho amb un usuari o directori inexistent).
- [ ] El registre del simulacre inclou els recomptes abans, després del desastre i després de la restauració.
{{% /comprobacion %}}

---

## Projecte EduGest · Tema 6: seguretat de la informació

{{< practica num="EduGest-6" tipo="Proyecto" duracion="Treball transversal (1 setmana)" nivel="3" ra="RA6: a, b, c, d, e, f, g, h" sgbd="Oracle 26ai · PostgreSQL 17" entrega="edugest/10_seguridad/ + docs/10-seguridad.md" >}}

#### Enunciat

1. **Procediment de còpia i restauració** d'Oracle, amb les ordres exactes, els usuaris necessaris i la ubicació dels fitxers.
2. **Guió d'exportació** del llistat d'alumnat d'un grup en CSV i JSON.
3. **Guió d'importació** d'un fitxer d'alumnat nou amb control de rebutjats i un informe de la càrrega.
4. **Transferència** de l'alumnat d'EduGest a PostgreSQL amb verificació de recomptes.
5. **Taula d'errors** amb almenys cinc missatges que hages obtingut, la seua causa i la seua solució.

#### Pas a pas: organitzar el lliurament

| Apartat | Fitxer | Com comproves que funciona |
|---|---|---|
| Còpia i restauració | `docs/10-copias.md` | Restaurar en `EDUGEST_COPIA` i comparar recomptes |
| Exportació | `export_grupo.sql` | Obrir el CSV i el JSON i comptar files |
| Importació | `carga_alumnos.ctl` | Llegir el `.log`: files carregades i rebutjades |
| Transferència | `oracle_a_postgres.sh` | Mateix `COUNT(*)` en els dos gestors |
| Taula d'errors | `docs/10-copias.md` | Cinc errors reals amb causa i solució |

```mermaid
flowchart LR
  A[Còpia] --> B[Exportar] --> C[Importar] --> D[Transferir] --> E[Documentar errors]
```

#### Comprovació

{{% comprobacion %}}
- [ ] Un company pot restaurar EduGest seguint **només** el teu document.
- [ ] Cada transferència té la seua comprovació de recomptes.
- [ ] Les còpies que isquen de l'equip estan identificades amb data i s'indica com xifrar-les.
{{% /comprobacion %}}
