---
title: "Pràctiques"
weight: 11
bookToc: true
---

# Tema 1 · Pràctiques

{{< ra "RA1" >}}

| Pràctica | Tipus | Nivell | CE principals |
|---|---|---|---|
| [1.1 De la fulla de càlcul al SGBD](#pràctica-11--de-la-fulla-de-càlcul-al-sgbd) | Guiada | ●○○ | RA1.a, RA1.d |
| [1.2 Primer contacte amb Oracle](#pràctica-12--primer-contacte-amb-oracle-dins-dun-sgbd) | Guiada | ●●○ | RA1.e |
| [1.3 Triar un SGBD per a cada cas](#pràctica-13--triar-un-sgbd-per-a-cada-cas) | Autònoma | ●●○ | RA1.b, RA1.f |
| [Projecte EduGest · Tema 1](#projecte-edugest--tema-1-informe-danàlisi) | Projecte | ●●○ | RA1.d |

---

## Pràctica 1.1 · De la fulla de càlcul al SGBD

{{< practica num="1.1" tipo="Guiada" duracion="2 sessions" nivel="1" ra="RA1: a, d" sgbd="Full de càlcul (LibreOffice Calc / Excel)" entrega="Document amb les respostes" >}}

#### Objectiu

Detectar els problemes que provoca guardar la informació en fitxers independents i justificar amb arguments tècnics per què una organització necessita un sistema gestor de bases de dades.

#### Context

L'acadèmia d'idiomes **Lingua** ho gestiona tot amb un full de càlcul que compartixen la secretària i dos professors per correu electrònic. Cada fila representa la inscripció d'un alumne en un curs:

| fila | alumne | telefon | email | curs | professor | tlf_professor | preu | pagat |
|---|---|---|---|---|---|---|---|---|
| 1 | Ana Ruiz | 611222333 | ana@mail.com | Anglés B1 | John Smith | 699111222 | 90 € | Sí |
| 2 | Ana Ruiz | 611222333 | ana.ruiz@mail.com | Francés A2 | Marie Blanc | 699333444 | 80 € | No |
| 3 | Luis Gil | 622333444 | luis@mail.com | Anglés B1 | John Smith | 699111222 | 90 € | Sí |
| 4 | Eva Mora | 633444555 | eva@mail.com | Anglés B1 | Jhon Smith | 699111000 | 95 € | Sí |
| 5 | Luis Gil | 622333444 | luis@mail.com | Alemany A1 | | | 100 | Sí |

A més, el professor d'anglés guarda una **còpia pròpia** del fitxer en el seu portàtil, on afig les notes dels seus alumnes.

#### Requisits

- Haver llegit els apartats 3 i 4 de la teoria (fitxers tradicionals i SGBD).
- Un full de càlcul per a reproduir la taula (opcional).

#### Enunciat

Analitza el full i respon de manera raonada:

1. Localitza almenys **quatre inconsistències** en les dades. Indica la fila i la columna de cadascuna.
2. Identifica la **redundància**: quines dades es repetixen i quantes vegades caldria modificar el full si John Smith canvia de telèfon?
3. Descriu una **anomalia d'inserció**, una de **modificació** i una d'**esborrat** amb exemples concrets d'este full.
4. Quins problemes provoca la **còpia pròpia** del professor d'anglés?
5. Què ocorre si la secretària i un professor obrin i guarden el fitxer alhora?
6. Redacta un paràgraf dirigit a la direcció de l'acadèmia que justifique l'ús d'un SGBD. Usa almenys cinc de les funcions d'un SGBD que apareixen en la teoria.

#### Pas a pas: un exemple resolt

Abans d'analitzar el full de Lingua, mira com s'analitza un altre de paregut. El gimnàs **FitVida** apunta en un full les classes a què s'inscriu cada soci:

| fila | soci | telefon | classe | monitor | tlf_monitor | quota |
|---|---|---|---|---|---|---|
| 1 | Marta Sanz | 600111222 | Pilates | Iván Ros | 677000111 | 30 € |
| 2 | Marta Sanz | 600111999 | Spinning | Lucía Paz | 677000222 | 25 € |
| 3 | Pedro Gil | 600333444 | Pilates | Ivan Ros | 677000111 | 35 € |
| 4 | Sara Vidal | 600555666 | Pilates | Iván Ros | 677000111 | 30 € |

{{% steps %}}

1. **Busca un fet amb dos valors distints.** Un soci només té un telèfon i una classe té una sola quota. Marca el que no quadra:

    | Fila | Columna | Problema | Tipus |
    |---|---|---|---|
    | 2 | telefon | Marta té `600111999` i en la fila 1 `600111222` | Inconsistència |
    | 3 | monitor | «Ivan» sense accent: és una altra persona? | Inconsistència |
    | 3 | quota | Pilates costa 35 € i en les altres files 30 € | Inconsistència |

2. **Compta quantes vegades es repetix cada dada.** Cada repetició és una còpia que cal mantindre igual que les altres:

    | Dada | Vegades que apareix | Còpies que sobren |
    |---|:-:|:-:|
    | Telèfon del monitor de Pilates | 3 | 2 |
    | Quota de Pilates | 3 | 2 |
    | Dades de Marta Sanz | 2 | 1 |

    {{< grafico tipo="barras" titulo="Còpies de cada dada en el full de FitVida" datos="Tlf. monitor Pilates=3;Quota Pilates=3;Dades de Marta=2;Tlf. monitor Spinning=1" unidad="còpies" nota="Com més còpies, més fàcil és que alguna quede desactualitzada." >}}

3. **Imagina tres operacions i mira què falla.** Així es troben les anomalies:

    | Operació | Què passa en el full? | Anomalia |
    |---|---|---|
    | Obrir la classe de *Ioga* sense socis encara | No hi ha fila on posar-la: cada fila necessita un soci | Inserció |
    | Iván Ros canvia de telèfon | Cal tocar 3 files; si se n'oblida una, queden dos telèfons | Modificació |
    | Pedro Gil es dona de baixa (fila 3) | Només perds Pedro… però si fora l'únic de la seua classe, perdries també la classe i la seua quota | Esborrament |

4. **Relaciona cada problema amb una funció del SGBD:**

    | Problema en el full | Funció del SGBD que el resol |
    |---|---|
    | Dades repetides i distintes | Disseny integrat: cada dada es guarda una sola vegada |
    | Quota escrita «35 €» o «35» | Integritat: tipus de dades i restriccions |
    | Dues persones guarden el fitxer alhora | Control de concurrència |
    | Còpia en el portàtil d'un monitor | Accés compartit i centralitzat |
    | S'esborra el fitxer per error | Còpies de seguretat i recuperació |

5. **Dibuixa la diferència** entre treballar amb fitxers i treballar amb un SGBD:

    ```mermaid
    flowchart LR
      subgraph Fitxers["Sense SGBD"]
        S1[Secretaria] --> F1[(full_socis.xlsx)]
        M1[Monitor] --> F2[(copia_portatil.xlsx)]
      end
      subgraph Amb["Amb SGBD"]
        S2[Secretaria] --> G{{SGBD}}
        M2[Monitor] --> G
        G --> BD[(Base de dades única)]
      end
    ```

{{% /steps %}}

Ara repetix els mateixos cinc passos amb el full de **Lingua**.

#### Desenvolupament

{{% steps %}}

1. **Busca valors distints per a un mateix fet.** Recorre el full columna a columna. Pregunta't: «Pot tindre este dada un únic valor correcte?». Per exemple, el correu d'una persona o el preu d'un curs.

2. **Compta les repeticions.** Per a cada entitat (alumne, professor, curs), anota quantes files repetixen les seues dades. Això és redundància.

3. **Pensa en operacions, no en dades.** Per a trobar anomalies imagina tres situacions: donar d'alta un curs nou que encara no té alumnes, canviar el preu de l'anglés B1 i donar de baixa l'única alumna d'un curs.

4. **Relaciona cada problema amb una funció del SGBD.** Per exemple: redundància ↔ disseny integrat de les dades; accés simultani ↔ control de concurrència.

{{% /steps %}}

{{% details title="Pista per a l'apartat 3" %}}
- **Inserció:** es pot registrar el curs *Italià A1* amb el seu preu si encara no hi ha cap alumne inscrit?
- **Modificació:** si l'anglés B1 puja a 95 €, quantes files cal canviar? Què passa si se n'oblida una?
- **Esborrat:** si Luis Gil es dona de baixa d'alemany (fila 5), quina informació sobre el curs d'alemany desapareix?
{{% /details %}}

#### Comprovació

{{% comprobacion %}}
La teua resposta és completa si:

- [ ] Trobes les inconsistències del correu d'Ana (files 1 i 2), del nom i el telèfon del professor (fila 4), del preu d'anglés B1 (fila 4) i del format del preu (fila 5, sense «€»).
- [ ] Indiques que el telèfon de John Smith hauria de canviar-se en **3 files**.
- [ ] Les tres anomalies s'expliquen amb un exemple del full, no amb una definició genèrica.
- [ ] El paràgraf final menciona concurrència, integritat, seguretat, independència de les dades i còpies de seguretat.

{{< solucion id="tema1-001" title="Solució orientativa" />}}
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Confondre **redundància** amb **inconsistència**. La redundància és repetir una dada; la inconsistència és que les seues còpies no coincidisquen. La primera provoca la segona.
> - Respondre amb definicions copiades en lloc d'exemples del full. El criteri RA1.d demana **avaluar** la utilitat del SGBD en un cas concret.

#### Ampliació

Proposa com dividiries el full en **diverses taules** perquè cada dada aparega una sola vegada. No cal usar la notació formal: basta amb indicar quines columnes aniria en cada taula i com es relacionen. Guarda la proposta: la revisarem en el tema 2 (normalització).

---

## Pràctica 1.2 · Primer contacte amb Oracle: dins d'un SGBD

{{< practica num="1.2" tipo="Guiada" duracion="3 sessions" nivel="2" ra="RA1: e" sgbd="Oracle AI Database 26ai Free · Docker · SQL Developer o SQLcl" entrega="Fitxer d'eixida (SPOOL) + respostes" >}}

#### Objectiu

Instal·lar un SGBD real i reconéixer en ell els elements estudiats en la teoria: instància i base de dades, processos, memòria, fitxers de dades, diccionari de dades, usuaris i sessions.

#### Context

T'incorpores al departament de sistemes d'EduGest. Abans de començar a desenvolupar, el teu responsable et demana que poses en marxa l'entorn i que redactes una breu **fitxa tècnica** del servidor de bases de dades.

#### Requisits

- Docker Desktop (Windows/macOS) o Docker Engine (Linux) funcionant.
- 8 GB de RAM i 15 GB lliures en disc.
- La guia d'[instal·lació de l'entorn](/guia/entorno).

#### Pas a pas: què veuràs dins d'Oracle

Abans d'escriure consultes, tin a mà este mapa. Cada consulta de la pràctica mira una de les seues peces:

```mermaid
flowchart TB
  U[Tu: SQL Developer / SQLcl] -->|sessió| I
  subgraph I["Instància FREE (memòria i processos)"]
    SGA[SGA: memòria compartida]
    P[Processos: PMON · SMON · DBW0 · LGWR · CKPT]
  end
  I -->|llig i escriu blocs| D
  subgraph D["Base de dades FREEPDB1 (fitxers en disc)"]
    DF[(Fitxers de dades .dbf)]
    DIC[(Diccionari de dades)]
  end
```

| Pas | Consulta | Quina peça del mapa mires | Exemple de resultat |
|:-:|---|---|---|
| 3 | `v$version`, `v$instance` | La instància | `FREE · OPEN · 23.26.0.0.0` |
| 3 | `v$pdbs` | Les bases de dades connectables | `FREEPDB1 · READ WRITE` |
| 4 | `v$bgprocess` | Els processos | `PMON`, `SMON`, `DBW0`, `LGWR`, `CKPT`… |
| 5 | `v$parameter` | La memòria i el bloc | `db_block_size = 8192` |
| 6 | `dba_data_files` | Els fitxers de dades | `/opt/oracle/oradata/FREE/FREEPDB1/system01.dbf` |
| 7 | `dictionary` | El diccionari de dades | Més de 3000 vistes |
| 8 | `v$session` | Les sessions obertes | La teua sessió i la de SQL Developer |

{{% steps %}}

1. **Executa una consulta i llig el resultat amb calma.** Exemple amb el pas 5:

    ```sql
    SELECT name, value
    FROM   v$parameter
    WHERE  name IN ('db_block_size', 'processes');
    ```

    | NAME | VALUE |
    |---|---|
    | db_block_size | 8192 |
    | processes | 320 |

    Interpreta-ho amb les teues paraules: «Oracle llig i escriu el disc en blocs de 8 KB».

2. **Apunta cada resultat en la teua fitxa tècnica.** Usa una taula com esta:

    | Dada | Valor en el meu equip |
    |---|---|
    | Versió | |
    | Nom de la instància | |
    | PDB i mode d'obertura | |
    | Grandària de bloc | |
    | Nombre de fitxers de dades | |

3. **Compara la grandària dels fitxers.** En executar el pas 6 obtindràs alguna cosa semblant a açò (els valors canvien d'un equip a un altre):

    {{< grafico tipo="barras" horizontal="true" titulo="Grandària dels tablespaces de FREEPDB1 (exemple)" datos="SYSTEM=290;SYSAUX=350;UNDOTBS1=100;USERS=5" unidad="MB" nota="Valors d'exemple: compara'ls amb els del teu equip." >}}

4. **Fes la prova de les dues sessions.** Obri una altra connexió i repetix la consulta de `v$session`:

    | Abans | Després |
    |---|---|
    | 1 sessió de `SYSTEM` | 2 sessions de `SYSTEM` amb distint `PROGRAM` |

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Instal·la i arranca Oracle AI Database 26ai Free** seguint la [guia de l'entorn](/guia/entorno#2-oracle-ai-database-26ai-free-en-un-contenidor). Espera al missatge `DATABASE IS READY TO USE!`.

2. **Connecta't com a `SYSTEM` al servei `FREEPDB1`** i activa el registre de la sessió per a conservar les evidències:

    ```sql
    SPOOL p1_2_salida.txt
    SHOW USER
    SHOW CON_NAME
    ```

3. **Identifica la versió i la instància.** Una *instància* és el conjunt de processos i memòria que dona servei; la *base de dades* són els fitxers en disc.

    ```sql
    SELECT banner_full FROM v$version;

    SELECT instance_name, host_name, version_full, status, startup_time
    FROM   v$instance;

    -- Bases de dades connectables (multitenant)
    SELECT con_id, name, open_mode FROM v$pdbs;
    ```

4. **Observa els processos en segon pla.** Cadascun correspon a un component de la teoria:

    ```sql
    SELECT name, description
    FROM   v$bgprocess
    WHERE  paddr <> '00'
    AND    name IN ('PMON', 'SMON', 'DBW0', 'LGWR', 'CKPT', 'MMON', 'RECO')
    ORDER  BY name;
    ```

5. **Revisa la memòria i la grandària de bloc.** El bloc és la unitat mínima de lectura i escriptura en disc (nivell intern d'ANSI/SPARC).

    ```sql
    SELECT name, value
    FROM   v$parameter
    WHERE  name IN ('db_block_size', 'sga_target', 'pga_aggregate_target', 'processes');
    ```

6. **Localitza els fitxers físics** de la base de dades connectable:

    ```sql
    SELECT tablespace_name, file_name, ROUND(bytes / 1024 / 1024) AS mb
    FROM   dba_data_files
    ORDER  BY tablespace_name;

    SELECT tablespace_name, contents, status FROM dba_tablespaces;
    ```

    Comprova que existixen de veritat des del terminal del teu equip:

    ```bash
    docker exec oracle26ai ls -lh /opt/oracle/oradata/FREE/FREEPDB1
    ```

7. **Consulta el diccionari de dades.** És la base de dades que descriu la base de dades (metadades).

    ```sql
    SELECT COUNT(*) AS vistas_diccionario FROM dictionary;

    SELECT table_name, comments
    FROM   dictionary
    WHERE  table_name IN ('USER_TABLES', 'USER_CONSTRAINTS', 'DBA_USERS', 'V$SESSION');
    ```

8. **Identifica els usuaris i les sessions obertes:**

    ```sql
    SELECT username, account_status, created
    FROM   dba_users
    WHERE  oracle_maintained = 'N'
    ORDER  BY created;

    SELECT sid, username, program, status
    FROM   v$session
    WHERE  username IS NOT NULL;
    ```

    Obri **una segona connexió** (per exemple, SQL Developer i SQLcl alhora) i repetix l'última consulta. Què canvia?

9. **Tanca el registre** amb `SPOOL OFF`.

{{% /steps %}}

> [!TIP]
> Les vistes que comencen per `V$` són **vistes dinàmiques de rendiment**: mostren l'estat de la instància en memòria en eixe moment. Les que comencen per `DBA_`, `ALL_` i `USER_` formen el **diccionari de dades**: descriuen els objectes guardats en la base de dades.

#### Preguntes

1. Quina diferència hi ha entre la **instància** `FREE` i la **base de dades** `FREEPDB1`?
2. Associa cada procés del pas 4 amb una funció del SGBD (escriptura de dades, registre de transaccions, recuperació després d'una fallada...).
3. Quina és la grandària de bloc? Per què un SGBD llig blocs i no files soltes?
4. En quin nivell de l'arquitectura ANSI/SPARC situaries els fitxers `.dbf` del pas 6? I la vista `USER_TABLES`?
5. Quants usuaris no mantinguts per Oracle hi ha? Quin usuari usaries per a treballar en el projecte i per què **no** hauries d'usar `SYSTEM`?

#### Comprovació

{{% comprobacion %}}
- [ ] `v$version` mostra *Oracle AI Database 26ai Free*.
- [ ] `v$pdbs` mostra `FREEPDB1` en mode `READ WRITE`.
- [ ] Apareixen almenys els processos `PMON`, `SMON`, `DBW0`, `LGWR` i `CKPT`.
- [ ] El fitxer `p1_2_salida.txt` conté l'eixida de totes les consultes.
- [ ] En obrir la segona connexió apareix una sessió més en `v$session`.

{{< solucion id="tema1-002" title="Solució de les preguntes" />}}
{{% /comprobacion %}}

#### Errors habituals

| Error | Causa | Solució |
|---|---|---|
| `ORA-00942: table or view does not exist` en consultar `v$...` | Estàs connectat amb un usuari sense privilegis d'administració | Connecta't com a `SYSTEM` |
| `ORA-12514` | La base de dades encara arranca o has escrit mal el servei | Espera i usa `FREEPDB1` |
| `docker: Error response from daemon: Conflict` | Ja existix un contenidor amb eixe nom | `docker start oracle26ai` en lloc de `docker run` |

#### Ampliació

Executa `docker stats oracle26ai` mentre llances diverses consultes. Anota la memòria que consumix el contenidor i relaciona-la amb el paràmetre `sga_target`. Després executa l'script `edugest_00_usuario.sql` del [projecte EduGest](/guia/proyecto-edugest) i comprova que el nou usuari apareix en `dba_users`.

---

## Pràctica 1.3 · Triar un SGBD per a cada cas

{{< practica num="1.3" tipo="Autónoma" duracion="2 sessions" nivel="2" ra="RA1: b, d, f" sgbd="Navegador web (documentació oficial, DB-Engines)" entrega="Informe comparatiu (màx. 4 pàgines)" >}}

#### Objectiu

Classificar els SGBD amb criteris tècnics i justificar quin convé en situacions professionals distintes.

#### Context

Una consultora de desenvolupament rep quatre encàrrecs i et demana una recomanació raonada del sistema d'emmagatzematge de cadascun.

#### Enunciat

| Cas | Descripció |
|---|---|
| **A. App de receptes sense connexió** | Aplicació Android que guarda receptes i llistes de la compra al mòbil. Ha de funcionar sense Internet. Un únic usuari. |
| **B. Botiga en línia** | Catàleg de 5000 productes, comandes, pagaments i factures. Diversos empleats treballen alhora. Els pagaments no poden quedar a mitges. |
| **C. Xarxa professional** | Milions d'usuaris. La funció principal és recomanar contactes de «segon i tercer grau» (amics d'amics). |
| **D. Monitoratge d'hivernacles** | 3000 sensors envien temperatura i humitat cada 10 segons. Es consulten gràfiques per rangs de temps. |

Per a cada cas:

1. Classifica la necessitat segons el **model de dades**, el **nombre d'usuaris**, la **ubicació** i el **propòsit** (OLTP, OLAP o un altre).
2. Proposa **dos** SGBD concrets i compara'ls en una taula: model, llicència, desplegament (local, núvol), suport de transaccions i última versió estable (consulta el web oficial).
3. Recomana'n un i justifica la decisió en un paràgraf. Indica també què **perdries** amb l'altra opció.

Acaba amb una taula resum i una conclusió: existix un SGBD que siga el millor per a tot?

#### Pas a pas: un cas resolt

Així es resol un cas paregut, **E. Biblioteca municipal**: préstecs de llibres a 4000 socis, tres bibliotecàries alhora en el taulell i una web de consulta del catàleg.

{{% steps %}}

1. **Subratlla les paraules clau de l'enunciat.** «tres bibliotecàries alhora» → multiusuari; «préstecs» → dades que no poden quedar a mitges; «catàleg» → dades estructurades.

2. **Classifica la necessitat** amb els quatre criteris de la teoria:

    | Criteri | Valor per a la biblioteca |
    |---|---|
    | Model de dades | Relacional (socis, llibres i préstecs amb estructura fixa) |
    | Nombre d'usuaris | Multiusuari |
    | Ubicació | Centralitzada (un servidor de l'ajuntament) |
    | Propòsit | OLTP: moltes operacions curtes (prestar, tornar) |

3. **Tria dos candidats i compara'ls:**

    | | PostgreSQL | MySQL |
    |---|---|---|
    | Model | Relacional | Relacional |
    | Llicència | Lliure (PostgreSQL License) | Lliure (GPL) i comercial |
    | Desplegament | Local o núvol | Local o núvol |
    | Transaccions ACID | Sí | Sí (motor InnoDB) |

4. **Seguix este arbre per a comprovar la teua elecció:**

    ```mermaid
    flowchart TD
      A{Un sol usuari i sense xarxa?} -->|Sí| E[Embegut: SQLite]
      A -->|No| B{Dades amb estructura fixa i transaccions?}
      B -->|Sí| R[Relacional: Oracle, PostgreSQL, MySQL]
      B -->|No| C{Què importa més?}
      C -->|Relacions entre elements| G[Grafs]
      C -->|Mesures en el temps| T[Sèries temporals]
      C -->|Documents variables| D[Documental]
    ```

5. **Escriu la recomanació en tres frases:** què tries, per què (una característica del cas) i què perds amb l'altra opció.

    > Recomane **PostgreSQL** perquè diverses bibliotecàries registren préstecs alhora i necessiten transaccions ACID. És lliure, així que l'ajuntament no paga llicències. Amb MySQL tindríem el mateix, però l'equip ja coneix PostgreSQL.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Cada cas té classificació, comparativa, recomanació i el desavantatge de l'alternativa.
- [ ] Les versions i llicències procedixen de fonts oficials i estan citades amb data de consulta.
- [ ] Almenys un cas usa un SGBD relacional i almenys un altre un de no relacional.
- [ ] El cas B justifica la necessitat de **transaccions ACID**.

{{% details title="Pista: per on començar" %}}
- Fixa't en les paraules clau de cada enunciat: «sense connexió» i «un únic usuari» → embegut; «pagaments no poden quedar a mitges» → transaccions; «amics d'amics» → relacions entre nodes; «cada 10 segons» i «rangs de temps» → sèries temporals.
- [DB-Engines](https://db-engines.com/en/ranking) classifica centenars de SGBD per model i popularitat. Usa'l com a punt de partida, però contrasta les dades en el web oficial de cada producte.
{{% /details %}}
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> Triar el SGBD «més popular» o «el que conec» no és una justificació. Cada recomanació ha de recolzar-se en una característica del cas.

#### Ampliació

Afig un cas E proposat per tu, a partir d'una empresa real del teu entorn (per exemple, la de les teues pràctiques en empresa), i resol-lo amb el mateix esquema.

---

## Projecte EduGest · Tema 1: informe d'anàlisi

{{< practica num="EduGest-1" tipo="Proyecto" duracion="Treball transversal (1 setmana)" nivel="2" ra="RA1: c, d, f · Ampliació" sgbd="Document Markdown en el repositori" entrega="edugest/docs/01-analisis.md" >}}

#### Objectiu

Iniciar el projecte transversal amb una anàlisi del sistema actual i la justificació tècnica de la solució.

#### Enunciat

Llig l'[enunciat d'EduGest](/guia/proyecto-edugest) i redacta `01-analisis.md` amb estos apartats:

1. **Situació actual.** El centre usa un full de càlcul per cicle i un altre de faltes per cada professor. Descriu tres problemes concrets que provoca.
2. **Usuaris del sistema.** Identifica els perfils (secretaria, professorat, tutoria, direcció, alumnat, administrador de la base de dades) i què necessita fer cadascun. Relaciona'ls amb els perfils d'usuari d'un SGBD.
3. **Solució proposada.** Tipus de SGBD (model, ubicació, llicència) i justificació. Explica per què usarem Oracle per a la part relacional.
4. **Glossari.** Deu termes del tema amb la teua pròpia definició.

#### Pas a pas: com redactar l'anàlisi

{{% steps %}}

1. **Comença pels problemes, amb exemples reals.** Una taula ajuda a no quedar-se en el genèric:

    | Problema | Exemple en el centre | Conseqüència |
    |---|---|---|
    | Dades repetides | El correu de cada alumne està en el full de matrícula i en el de faltes | Si canvia, un dels dos queda malament |
    | Fitxers solts | Cada professor té el seu full de faltes | Tutoria no veu les faltes del seu grup |
    | Sense control d'accés | El full s'envia per correu | Qualsevol veu dades personals |

2. **Dibuixa qui usa el sistema** i què fa cada perfil:

    ```mermaid
    flowchart LR
      SEC[Secretaria] -->|matricula| BD[(EduGest)]
      PROF[Professorat] -->|posa faltes i notes| BD
      TUT[Tutoria] -->|consulta el seu grup| BD
      ALU[Alumnat] -->|consulta les seues notes| BD
      DBA[Administrador BD] -->|còpies i usuaris| BD
    ```

3. **Relaciona cada perfil amb els usuaris d'un SGBD:**

    | Perfil d'EduGest | Tipus d'usuari del SGBD | Dues operacions |
    |---|---|---|
    | Secretaria | Usuari final | Donar d'alta alumnes, matricular |
    | Professorat | Usuari final | Posar faltes, posar notes |
    | Administrador | Administrador (DBA) | Fer còpies, crear usuaris |

4. **Justifica el SGBD amb una característica del cas**, no amb una preferència: «diversos perfils treballen alhora sobre les mateixes dades → necessitem un SGBD relacional multiusuari amb transaccions».

5. **Acaba amb el glossari** en una taula de dues columnes (terme i la teua definició).

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] El document està en el repositori, en Markdown, i es llig bé en GitHub o GitLab.
- [ ] Cada perfil d'usuari té almenys dos operacions concretes.
- [ ] L'elecció del SGBD es recolza en característiques del cas, no en preferències.
{{% /comprobacion %}}
