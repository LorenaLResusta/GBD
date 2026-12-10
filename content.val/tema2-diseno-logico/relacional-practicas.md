---
title: "Pràctiques · Model relacional"
weight: 21
bookToc: true
math: true
---

# Tema 2 · Pràctiques: model relacional
{{< ra "RA2:b,c,d,e,f,g,i" >}}

| Pràctica | Tipus | Nivell | CE principals |
|---|---|---|---|
| [2.15 Biblioteca: de l'E/R a les taules](#pràctica-215--biblioteca-de-ler-a-les-taules) | Guiada | ●○○ | RA2.c-f |
| [2.16 Simulador d'integritat referencial](#pràctica-216--simulador-dintegritat-referencial) | Guiada | ●●○ | RA2.g, RA3.e |
| [2.17 Tres formes de transformar una jerarquia](#pràctica-217--tres-formes-de-transformar-una-jerarquia) | Autònoma | ●●○ | RA2.c, RA2.e, RA2.f |
| [2.18 Enginyeria inversa d'un esquema](#pràctica-218--enginyeria-inversa-dun-esquema) | Repte | ●●● | RA2.b, RA2.e |
| [2.19 Catàleg de restriccions d'un hotel](#pràctica-219--catàleg-de-restriccions-dun-hotel) | Autònoma | ●●○ | RA2.i |
| [Projecte EduGest · Tema 2](#projecte-edugest--tema-2-model-lògic) | Projecte | ●●○ | RA2.b-g, RA2.i |
| [2.20 Entendre un esquema relacional](#pràctica-220--entendre-un-esquema-relacional) | Guiada | ●○○ | RA2.c-e |
| [Tasca 1 · Naviera](#tasca-1--naviera-capitans-contenidors-ports-i-vaixells) | Guiada | ●○○ | RA2.c-f |
| [Tasca 2 · Institut](#tasca-2--institut-mòduls-matrícules-delegats-i-casellers) | Autònoma | ●●○ | RA2.c-f, RA2.i |
| [Tasca 3 · Concessionari](#tasca-3--concessionari-vendes-revisions-i-mecànics) | Autònoma | ●●○ | RA2.c-f |
| [Tasca 4 · Cases rurals](#tasca-4--cases-rurals) | Autònoma | ●●○ | RA2.c-f |
| [Tasca 5 · Esquema abstracte 1](#tasca-5--esquema-abstracte-1-ternària-11n-i-agregació) | Repte | ●●● | RA2.c-f, RA2.i |
| [Tasca 6 · Esquema abstracte 2](#tasca-6--esquema-abstracte-2-agregació-amb-relació-11-i-existència) | Repte | ●●● | RA2.c-f, RA2.i |
| [Tasca 7 · Esquema abstracte 3](#tasca-7--esquema-abstracte-3-ternària-amb-una-entitat-repetida) | Repte | ●●● | RA2.c-f, RA2.i |
| [Banc d'exercicis](#banc-dexercicis) | Autònoma | ●○○ a ●●● | RA2, RA3 |

> [!TIP]
> Per a escriure esquemes relacionals usa sempre la mateixa notació: `TABLA(`<u>clave_primaria</u>`, atributo, `*clave_ajena*`)`, i davall de cada taula, les claus alienes amb la taula a la qual apunten, les claus alternatives i els atributs que **admeten nuls**.

---

## Pràctica 2.15 · Biblioteca: de l'E/R a les taules

{{< practica num="2.15" tipo="Guiada" duracion="2 sessions" nivel="1" ra="RA2: c, d, e, f" sgbd="Paper o ferramenta de modelatge" entrega="Esquema relacional + diagrama relacional" >}}

#### Objectiu

Aplicar una a una les regles de transformació al model conceptual de la pràctica 2.1 i obtindre un esquema relacional complet i justificat.

#### Context

Partim del diagrama de la biblioteca municipal de la [pràctica 2.1](/tema2-diseno-logico/er-practicas#pràctica-21--biblioteca-municipal-de-lenunciat-al-diagrama):

{{< diagrama src="chen-biblioteca.svg" caption="Diagrama de Chen de la biblioteca: autors, llibres i exemplars" >}}

#### Pas a pas: un exemple resolt

Transformem la **ludoteca** de la pràctica 2.1. Així veuràs cada regla aplicada a una cosa que ja coneixes.

{{< figura src="pasos/chen-ludoteca.svg" alt="Diagrama de Chen de la ludoteca" caption="Punt de partida: l'E/R de la ludoteca." >}}

{{% steps %}}

1. **Cada entitat forta dona una taula** i el seu identificador és la clau primària (subratllada):

    | Entitat | Taula |
    |---|---|
    | JUEGO | JUEGO(<u>cod_juego</u>, titulo, editorial, anio) |
    | DISENADOR | DISENADOR(<u>cod_disenador</u>, nombre, pais) |
    | SOCIO | SOCIO(<u>num_carne</u>, dni, nombre, telefono) · UK(dni) |

2. **L'entitat feble s'emporta la clau de la seua propietària:**

    COPIA(<u>*cod_juego*, num_copia</u>, estado) · FK(cod_juego) → JUEGO

3. **La N:M es convertix en una taula nova** amb les dues claus:

    DISENA(<u>*cod_juego*, *cod_disenador*</u>)

4. **La N:M repetible afig la data a la clau:**

    PRESTAMO(<u>*num_carne*, *cod_juego*, *num_copia*, fecha_salida</u>, fecha_limite, fecha_devol)
    · FK(cod_juego, num_copia) → COPIA · FK(num_carne) → SOCIO

    | num_carne | cod_juego | num_copia | fecha_salida | fecha_devol |
    |---|---|:-:|---|---|
    | 7 | CATAN | 1 | 02/03 | 09/03 |
    | 7 | CATAN | 1 | 20/04 | NULL |

    El soci 7 s'ha emportat **la mateixa còpia dues vegades**: sense la data en la clau, la segona fila seria impossible.

5. **Comprova les claus alienes compostes.** `(cod_juego, num_copia)` apunta a COPIA **juntes**, mai cada columna per separat.

6. **Dibuixa el diagrama relacional:**

    ```mermaid
    erDiagram
        JUEGO ||--|{ COPIA : "tiene"
        JUEGO ||--|{ DISENA : ""
        DISENADOR ||--|{ DISENA : ""
        COPIA ||--o{ PRESTAMO : ""
        SOCIO ||--o{ PRESTAMO : ""
    ```

{{% /steps %}}

#### Desenvolupament

{{% steps %}}

1. **Entitats fortes → taules.** Cada entitat forta dóna una taula amb els seus atributs; l'identificador passa a ser la clau primària.

    - AUTOR(<u>cod_autor</u>, nombre, nacionalidad)
    - LIBRO(<u>isbn</u>, titulo, anio, editorial)
    - SOCIO(<u>num_socio</u>, dni, nombre, telefono) · `dni` UK

2. **Entitat feble → taula amb la clau del propietari.** La clau primària d'`EJEMPLAR` combina la clau de `LIBRO` i el seu discriminador. Eixa part de la clau també és clau aliena.

    - EJEMPLAR(<u>*isbn*, num_ejemplar</u>, estado) · FK isbn → LIBRO

3. **Relació N:M → taula nova.** `ESCRIBE` es convertix en una taula amb les claus de les dues entitats.

    - ESCRIBE(<u>*cod_autor*, *isbn*</u>) · FK cod_autor → AUTOR, FK isbn → LIBRO

4. **Relació N:M amb atributs i repetible → taula nova amb la data en la clau.** Com que un soci pot emportar-se el mateix exemplar en ocasions distintes, la clau inclou la data d'eixida.

    - PRESTAMO(<u>*num_socio*, *isbn*, *num_ejemplar*, fecha_salida</u>, fecha_prevista, fecha_devolucion)
    - FK num_socio → SOCIO; FK (isbn, num_ejemplar) → EJEMPLAR · `fecha_devolucion` admet NULL

5. **Revisa les claus alienes compostes.** Una clau aliena apunta a la clau primària **completa** de la taula referenciada: (isbn, num_ejemplar) → EJEMPLAR(isbn, num_ejemplar), no cada columna per separat.

6. **Dibuixa el diagrama relacional** en una ferramenta de modelatge (per exemple, draw.io) o en paper.

{{% /steps %}}

{{< solucion id="tema2-052" title="Diagrama relacional resultant" />}}

#### Comprovació

{{% comprobacion %}}
- [ ] Hi ha **6** taules: 4 per les entitats i 2 per les relacions N:M.
- [ ] La clau primària de `PRESTAMO` té 4 columnes, o has justificat una clau artificial amb una clau alternativa (UK) sobre eixes 4 columnes.
- [ ] La clau aliena de `PRESTAMO` a `EJEMPLAR` és **composta**.
- [ ] Has indicat quines columnes admeten nuls.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Crear dues claus alienes separades `isbn → LIBRO` i `num_ejemplar → EJEMPLAR`. `num_ejemplar` per si sol no identifica res.
> - Oblidar la restricció «un llibre té almenys un autor». La participació mínima 1 de `LIBRO` en `ESCRIBE` **no** es pot garantir amb una clau aliena: cal documentar-la (RA2.i).

#### Ampliació

Substituïx la clau composta de `PRESTAMO` per un identificador artificial `id_prestamo`. Quina restricció de clau alternativa (UK) necessites per a no perdre informació? Quins avantatges i inconvenients té cada opció?

---

## Pràctica 2.16 · Simulador d'integritat referencial

{{< practica num="2.16" tipo="Guiada" duracion="1 sessió" nivel="2" ra="RA2: g · RA3: e" sgbd="Paper" entrega="Full de respostes" >}}

#### Objectiu

Predir l'efecte de les operacions d'esborrat i modificació segons la política d'integritat referencial de cada clau aliena.

#### Context

Un fragment d'EduGest amb estes dades:

**GRUPO**

| cod_grupo | cod_ciclo | id_tutor |
|---|---|---|
| 1DAM | DAM | 103 |
| 1DAW | DAW | 106 |
| 2ASIR | ASIR | NULL |

**ALUMNO**

| id_alumno | nombre | cod_grupo |
|---|---|---|
| 1 | Adrián | 1DAM |
| 2 | Rubén | 1DAM |
| 14 | Carla | 1DAW |
| 30 | Zoe | NULL |

**MATRICULA**

| id_matricula | id_alumno | id_modulo |
|---|---|---|
| 10001 | 1 | 2 |
| 10002 | 1 | 3 |
| 10050 | 14 | 12 |

Claus alienes: `ALUMNO.cod_grupo → GRUPO` i `MATRICULA.id_alumno → ALUMNO`.

#### Enunciat

Per a cada escenari, indica si l'operació **s'executa o es rebutja** i, si s'executa, com queden les tres taules.

| # | Política de la clau aliena alumne → grup | Política de la clau aliena matrícula → alumne | Operació |
|---|---|---|---|
| A | Restringit | En cascada | Esborrar el grup 1DAM |
| B | Posada a nuls | En cascada | Esborrar el grup 1DAM |
| C | En cascada | Restringit | Esborrar el grup 1DAM |
| D | En cascada | En cascada | Esborrar el grup 1DAM |
| E | qualsevol | qualsevol | Esborrar el grup 2ASIR |
| F | qualsevol | qualsevol | Afegir l'alumne 40, Eva, al grup 3DAM |

{{< solucion id="tema2-053" title="Solucions" />}}

#### Ampliació

Quina política triaries per a cada clau aliena d'EduGest? Justifica almenys tres decisions. Recorda que en un centre educatiu les matrícules i les notes són **documents oficials**.

> [!CAUTION]
> L'esborrat en cascada és còmode, però convertix un error humà (esborrar el grup equivocat) en una pèrdua massiva de dades. Usa'l només quan les files filles no tinguen sentit sense la fila pare **i** no tinguen valor per si mateixes.
#### Pas a pas: com predir una operació

{{% steps %}}

1. **Localitza la clau aliena afectada.** Si esborres una fila de GRUPO, mira quines taules apunten a GRUPO (ací, ALUMNO).

2. **Mira la seua política i aplica la regla:**

    | Política | Què passa amb les files filles en esborrar el pare |
    |---|---|
    | `NO ACTION` / `RESTRICT` | L'esborrament **falla** si hi ha filles |
    | `ON DELETE CASCADE` | Les filles **s'esborren** també |
    | `ON DELETE SET NULL` | La clau aliena de les filles passa a **NULL** |

3. **Seguix la cadena.** Un esborrament en cascada pot provocar-ne un altre. Exemple amb `ALUMNO → GRUPO ON DELETE CASCADE` i `MATRICULA → ALUMNO ON DELETE CASCADE`:

    ```mermaid
    flowchart LR
      G["DELETE grup 1DAM"] --> A["S'esborren Adrián i Rubén (ALUMNO)"]
      A --> M["S'esborren les matrícules 10001 i 10002"]
    ```

4. **Compta les files que canvien** per a comprovar la teua resposta:

    {{< grafico tipo="barras" titulo="Files esborrades en eliminar el grup 1DAM (amb cascada en les dues claus)" datos="GRUPO=1;ALUMNO=2;MATRICULA=2" unidad="files" >}}

5. **Fes el mateix amb cada operació de l'enunciat** i escriu el resultat en una taula: operació, funciona?, files afectades.

{{% /steps %}}


---

## Pràctica 2.17 · Tres formes de transformar una jerarquia

{{< practica num="2.17" tipo="Autónoma" duracion="2 sessions" nivel="2" ra="RA2: c, e, f" sgbd="Paper o Data Modeler" entrega="Tres esquemes + taula comparativa" >}}

#### Objectiu

Comparar les alternatives de transformació d'una jerarquia i triar la més adequada segons el cas.

#### Enunciat

Usa la jerarquia d'empleats de la clínica veterinària de la [pràctica 2.4](/tema2-diseno-logico/er-practicas#pràctica-24--clínica-veterinària-amb-jerarquies): `EMPLEADO` (total i disjunta) amb `VETERINARIO`, `AUXILIAR` i `ADMINISTRATIVO`.

{{< diagrama src="chen-jerarquia-empleados.svg" caption="Jerarquia d'especialització en notació de Chen" >}}

1. **Opció 1. Una sola taula** amb tots els atributs i un discriminador `tipo`.
2. **Opció 2. Una taula per a la superclasse i una per subclasse**, cadascuna amb la clau primària de la superclasse com a clau aliena.
3. **Opció 3. Només taules per a les subclasses**, cadascuna amb els atributs comuns repetits.

Per a cada opció, escriu l'esquema relacional i respon:

| Pregunta | Opció 1 | Opció 2 | Opció 3 |
|---|---|---|---|
| Quants nuls apareixen? | | | |
| Com s'obté un llistat de **tots** els empleats? | | | |
| Com es garantix que la jerarquia és **disjunta**? | | | |
| Com es garantix que és **total**? | | | |
| Què passa amb la relació «un veterinari realitza consultes»? | | | |

Acaba recomanant una opció per a la clínica.

#### Pas a pas: les tres opcions amb un exemple

Partim de la jerarquia del **taller**: VEHICULO (matrícula, marca, model) amb COCHE (portes) i MOTO (cilindrada).

{{< figura src="pasos/chen-taller.svg" alt="Jerarquia de vehicles" caption="La jerarquia de partida." >}}

{{% steps %}}

1. **Opció 1: una sola taula amb discriminador.**

    | matricula | marca | modelo | tipo | puertas | cilindrada |
    |---|---|---|---|:-:|:-:|
    | 1234-ABC | Seat | Ibiza | COCHE | 5 | NULL |
    | 5678-DEF | Honda | CBR | MOTO | NULL | 600 |
    | 9012-GHI | Ford | Transit | NULL | NULL | NULL |

2. **Opció 2: una taula per a la superclasse i una per subclasse.**

    VEHICULO(<u>matricula</u>, marca, modelo) · COCHE(<u>*matricula*</u>, puertas) · MOTO(<u>*matricula*</u>, cilindrada)

3. **Opció 3: només taules per a les subclasses.**

    COCHE(<u>matricula</u>, marca, modelo, puertas) · MOTO(<u>matricula</u>, marca, modelo, cilindrada)

    Compte! La furgoneta (ni cotxe ni moto) **no cap** en cap taula: esta opció no servix si la jerarquia és parcial.

4. **Compara les tres opcions:**

    | Criteri | Opció 1 | Opció 2 | Opció 3 |
    |---|:-:|:-:|:-:|
    | Nombre de taules | 1 | 3 | 2 |
    | Columnes amb molts NULL | Sí | No | No |
    | Servix per a jerarquia parcial | Sí | Sí | **No** |
    | Consultes sense JOIN | Sí | No | Sí |

5. **Tria i justifica** amb una característica del cas (quants atributs propis té cada subclasse, si és total o parcial…).

{{% /steps %}}

#### Comprovació

- [ ] En l'opció 1 proposes una restricció de fila que obliga a omplir `num_colegiado` quan `tipo = 'VET'`.
- [ ] En l'opció 2 identifiques que la disjunció **no** es garantix només amb claus alienes.
- [ ] En l'opció 3 detectes que la relació amb `CONSULTA` només afecta `VETERINARIO` i que el DNI podria repetir-se entre subclasses.

{{% details title="Pista: la regla de fila de l'opció 1" %}}
Fes-te tres preguntes per cada opció: quins atributs són obligatoris **només** per a un tipus d'empleat? Com sap el SGBD quin tipus és cada fila? Quines combinacions de «tipus» i «atributs omplits» són vàlides? La regla de fila de l'opció 1 ha d'acceptar només eixes combinacions: veterinari amb número de col·legiat, auxiliar amb titulació i administratiu sense cap dels dos.
{{% /details %}}

---

## Pràctica 2.18 · Enginyeria inversa d'un esquema

{{< practica num="2.18" tipo="Reto" duracion="1 sessió" nivel="3" ra="RA2: b, e" sgbd="Paper o draw.io" entrega="Diagrama E/R reconstruït + informe" >}}

#### Objectiu

Interpretar un esquema relacional existent, reconstruir el model conceptual del qual procedix i detectar decisions de disseny discutibles.

#### Context

Herets la base de dades d'un **club de pàdel**. No hi ha documentació, només este esquema:

```text
JUGADOR(id_jugador, nombre, telefono, nivel, id_pareja_habitual*)
    FK id_pareja_habitual → JUGADOR
PISTA(num_pista, tipo, cubierta)
RESERVA(num_pista*, fecha, hora_inicio, id_jugador*, precio)
    FK num_pista → PISTA, FK id_jugador → JUGADOR
PARTICIPA(num_pista*, fecha*, hora_inicio*, id_jugador*)
    FK (num_pista, fecha, hora_inicio) → RESERVA, FK id_jugador → JUGADOR
TORNEO(id_torneo, nombre, fecha_inicio)
INSCRIPCION(id_torneo*, id_jugador1*, id_jugador2*, categoria)
    FK id_torneo → TORNEO, FK id_jugador1 → JUGADOR, FK id_jugador2 → JUGADOR
```

#### Enunciat

1. Subratlla les claus primàries que deduïsques i justifica-les.
2. Dibuixa el diagrama E/R del qual procedix: entitats, relacions (inclosa la reflexiva), cardinalitats i entitats febles.
3. Què significa `RESERVA.id_jugador` i què significa `PARTICIPA`? Són redundants?
4. Detecta almenys **dos problemes**. Per exemple, què impedix inscriure la mateixa parella dues vegades canviant l'ordre dels jugadors?
5. Proposa les restriccions (clau alternativa, regla de fila o textuals) que els resolen.

{{% details title="Pista per al punt 4" %}}
Amb `INSCRIPCION(id_torneo, id_jugador1, id_jugador2)` com a clau, les files (T1, 5, 8) i (T1, 8, 5) són distintes per al SGBD però representen la mateixa parella. Una regla de fila («`id_jugador1` menor que `id_jugador2`») obliga a guardar sempre la parella en el mateix ordre. Què impedix que un jugador s'inscriga amb ell mateix?
{{% /details %}}
#### Pas a pas: de l'esquema a l'E/R

{{% steps %}}

1. **Classifica cada taula** per la seua clau primària. Exemple amb un esquema xicotet:

    | Taula | Clau primària | Què és en l'E/R? |
    |---|---|---|
    | CLIENTE(<u>id_cliente</u>, nombre) | Pròpia | Entitat forta |
    | PEDIDO(<u>id_pedido</u>, fecha, *id_cliente*) | Pròpia | Entitat forta + relació 1:N amb CLIENTE |
    | LINEA(<u>*id_pedido*, num_linea</u>, cantidad) | Clau aliena + número | Entitat **feble** de PEDIDO |
    | SUMINISTRA(<u>*id_prov*, *id_producto*</u>) | Només claus alienes | Relació **N:M** |

2. **Una clau aliena dins d'una taula forta** és una relació 1:N. Si apunta a la mateixa taula, és **reflexiva** (per exemple, `EMPLEADO.id_jefe → EMPLEADO`).

3. **Dibuixa el que has deduït:**

    ```mermaid
    erDiagram
        CLIENTE ||--o{ PEDIDO : "hace"
        PEDIDO ||--|{ LINEA : "tiene"
    ```

4. **Busca problemes amb dades de prova.** Exemple: en PAREJA(<u>id_jugador1, id_jugador2</u>), les files (5, 8) i (8, 5) són la **mateixa** parella però la clau ho permet. Solució: regla de fila `id_jugador1 < id_jugador2`.

5. **Escriu les restriccions** que resolen cada problema.

{{% /steps %}}


---

## Pràctica 2.19 · Catàleg de restriccions d'un hotel

{{< practica num="2.19" tipo="Autónoma" duracion="1 sessió" nivel="2" ra="RA2: i · RA3: e" sgbd="Document de text" entrega="Catàleg de restriccions" >}}

#### Objectiu

Classificar les regles de negoci segons on poden implementar-se i documentar les que el model lògic no arreplega.

#### Context

Esquema simplificat d'un hotel:

```text
HABITACION(num_hab, tipo, capacidad, precio_noche)
CLIENTE(id_cliente, dni, nombre, fecha_nacimiento)
RESERVA(id_reserva, id_cliente*, num_hab*, fecha_entrada, fecha_salida, num_personas, importe)
```

#### Enunciat

Classifica cada regla en una d'estes categories: **PK / clau alternativa**, **FK**, **atribut obligatori**, **regla de fila** o **no representable** (documentar i implementar a el tema 5). En l'últim cas, usa el format de documentació de la teoria.

1. Dos clients no poden tindre el mateix DNI.
2. La data d'eixida és posterior a la d'entrada.
3. El nombre de persones no supera la capacitat de l'habitació.
4. Una habitació no pot tindre dues reserves que se solapen en dates.
5. El tipus d'habitació és «individual», «doble» o «suite».
6. El client que reserva ha de ser major d'edat en la data d'entrada.
7. L'import és el preu per nit multiplicat pel nombre de nits.
8. Tota reserva correspon a un client existent.

#### Pas a pas: com classificar una restricció

{{% steps %}}

1. **Pregunta't a quantes files mira la regla.** És la clau per a saber com s'implementa:

    ```mermaid
    flowchart TD
      A{La regla mira…?} -->|una columna d'una fila| B[CHECK de columna / domini]
      A -->|diverses columnes d'una fila| C[CHECK de fila]
      A -->|que no es repetisca un valor| D[PRIMARY KEY o UNIQUE]
      A -->|una fila d'una altra taula| E[FOREIGN KEY]
      A -->|diverses files o un càlcul| F[No representable: es documenta]
    ```

2. **Mira exemples resolts** d'un altre domini (una acadèmia):

    | Regla | Tipus | Implementació |
    |---|---|---|
    | El codi del curs no es repetix | Unicitat | `PRIMARY KEY` |
    | La nota està entre 0 i 10 | Domini | `CHECK (nota BETWEEN 0 AND 10)` |
    | La data de fi és posterior a la d'inici | Fila | `CHECK (fecha_fin > fecha_inicio)` |
    | Tota matrícula és d'un alumne existent | Referencial | `FOREIGN KEY` |
    | Una aula no té dos cursos a la mateixa hora | Diverses files | Documentar (o guió de comprovació) |

3. **Aplica l'arbre a les huit regles de l'hotel** i ompli la mateixa taula.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Les regles 3, 4, 6 i 7 estan classificades com a no representables o justificades com a tals.
- [ ] La regla 2 és una regla de fila: `fecha_salida` posterior a `fecha_entrada`.
- [ ] Per a la regla 7 es discuteix si convé **guardar** l'import o **calcular-lo**.
{{% /comprobacion %}}

---

## Projecte EduGest · Tema 2: model lògic

{{< practica num="EduGest-2" tipo="Proyecto" duracion="Treball transversal (2 setmanes)" nivel="2" ra="RA2: b, c, d, e, f, g, i" sgbd="draw.io o una altra ferramenta de modelatge" entrega="edugest/docs/03-modelo-relacional.md + diagrama" >}}

#### Enunciat

Transforma **el teu** model E/R d'EduGest (pràctica EduGest-2) en un model relacional:

1. Esquema relacional complet amb claus primàries, alienes i alternatives, i les columnes que admeten nuls.
2. Taula de traçabilitat: element de l'E/R → regla aplicada → taula o columna resultant (com la del [cas guiat](/tema2-diseno-logico/relacional-teoria#8-cas-guiat-edugest-del-model-er-al-relacional)).
3. Política d'esborrat de cada clau aliena, justificada.
4. Diagrama relacional fet amb una eina gràfica.
5. Catàleg de restriccions no representables (com a mínim les cinc de l'enunciat del projecte).

#### Pas a pas: com organitzar la transformació d'EduGest

{{% steps %}}

1. **Partix del teu diagrama E/R** i numera cada entitat i cada relació.
2. **Construïx la taula de traçabilitat mentre transformes**, no al final:

    | Element de l'E/R | Regla aplicada | Resultat |
    |---|---|---|
    | Entitat ALUMNO | Entitat forta → taula | ALUMNO(<u>id_alumno</u>, nia, nombre…) |
    | Relació pertany (ALUMNO N:1 GRUPO) | 1:N → FK en el costat N | ALUMNO.cod_grupo → GRUPO |
    | Relació es matricula (N:M) | N:M → taula nova | MATRICULA(…) |

3. **Decidix la política d'esborrament de cada clau aliena** amb una pregunta: «si esborre el pare, les filles tenen sentit soles?». Si no → `CASCADE`; si són històriques → `NO ACTION`; si poden quedar soltes → `SET NULL`.
4. **Dibuixa el diagrama relacional** amb la ferramenta i compara'l amb l'esquema escrit.
5. **Acaba amb el catàleg de restriccions** no representables.

{{% /steps %}}

#### Comprovació

{{% comprobacion %}}
- [ ] Totes les relacions N:M de l'E/R s'han convertit en taules.
- [ ] La relació «imparteix» conserva la informació de professor, mòdul, grup i curs acadèmic.
- [ ] Cap clau aliena de matrícules o notes usa l'esborrat en cascada sense justificar-ho.
{{% /comprobacion %}}

---

## Tasques de transformació: de l'E/R al model relacional

Les tasques d'este apartat parteixen d'un **diagrama EER ja fet**, dibuixat amb la mateixa notació que el [banc d'exercicis del tema 2](/tema2-diseno-logico/er-practicas#banc-dexercicis). Cal obtindre l'**esquema relacional** i anotar les **pèrdues semàntiques**: allò que el diagrama diu i les taules no poden garantir per si soles.

A diferència del diagrama E/R, on caben diverses solucions, la transformació d'un diagrama donat és quasi única. Els noms de les claus alienes poden variar (`cod_emp`, `codigo_empleado`…), però les **PK, FK, UK i VNN** han de ser les mateixes.

### Notació de l'esquema

Cada taula s'escriu amb les seues columnes i, davall, les seues restriccions:

```text
CONTENEDOR (cod_contenedor, descripcion, dni_capitan, cod_puerto)
   PK:  cod_contenedor
   FK:  dni_capitan → CAPITAN
   FK:  cod_puerto  → PUERTO
   VNN: dni_capitan, cod_puerto
```

| Marca | Nom | Admet duplicats? | Admet nuls? |
|---|---|---|---|
| **PK** | Clau primària | No | No |
| **UK** | Clau alternativa (*unique key*) | No | No, si és clau candidata (s'afig VNN) |
| **FK** | Clau aliena | Sí\* | Sí\* |
| **VNN** | Valor no nul (*valor obligatorio*) | — | No |

\* Tret que la columna forme part també d'una PK o UK, o tinga VNN.

> [!TIP]
> És la mateixa informació que la notació `TABLA(`<u>clave</u>`, columna, `*clave_ajena*`)` de les pràctiques anteriors, però en forma de llista. Amb ella és més fàcil revisar que no falta cap restricció i, a el tema 3, cada línia es convertix quasi directament en una taula de la base de dades.

### Regles de transformació (resum)

| Element de l'E/R | Resultat en el model relacional |
|---|---|
| Entitat forta | Taula. L'identificador passa a PK; les claus alternatives, a UK. |
| Entitat feble per identificació (**ID**) | Taula. PK = PK de l'entitat propietària + discriminador. La part heretada és també FK. |
| Entitat feble per existència (**E**) | Taula amb PK pròpia. La FK cap a la propietària porta **VNN**. |
| Relació 1:N | La PK del costat 1 viatja com a **FK** a la taula del costat N, amb els atributs de la relació. Si el costat N no pot existir sense l'altre (mínim 1), la FK porta **VNN**. |
| Relació N:M | **Taula nova**. PK = les dues claus (més l'atribut que permeta repetir la parella, si n'hi ha). Cada clau és FK. |
| 1:1 amb (0,1) i (0,1) | **Taula nova**: PK = clau d'una entitat; UK = clau de l'altra. |
| 1:1 amb (0,1) i (1,1) | Es propaga la clau a la taula de l'entitat que participa obligatòriament, amb **UK** i **VNN**. |
| 1:1 amb (1,1) i (1,1) | **Una sola taula**: PK = clau d'una entitat; UK = clau de l'altra. |
| Reflexiva | Igual que la binària del mateix tipus, amb la mateixa taula en els dos extrems (columnes renomenades). |
| Ternària N:N:N | Taula amb les tres claus com a PK. |
| Ternària 1:N:N | PK = claus dels dos costats N; la del costat 1, amb **VNN**. |
| Ternària 1:1:N | PK = clau del costat N + una de les del costat 1; l'altra combinació, **UK**. |
| Generalització | Taula per a la superclasse i una per subclasse, amb la PK de la superclasse com a PK i FK. Total i disjunta **no es poden** expressar: són pèrdues. |
| Agregació | La relació agregada es tracta com una taula més; la seua clau és la que l'identifica. |
| Atribut multivalorat | Taula nova amb la PK de l'entitat i el valor. |

> [!IMPORTANT]
> **Pèrdues semàntiques habituals.** Les claus no poden garantir: el mínim 1 del costat 1 d'una relació 1:N («tot professor imparteix almenys un mòdul»), l'existència d'una entitat respecte a una relació quan estan en taules distintes, les generalitzacions totals o disjuntes i les restriccions entre relacions («C només es relaciona amb D si ho està amb B»). S'anoten i es resolen en la implementació amb regles de fila, guions de comprovació (Tema 5).

---

## Pràctica 2.20 · Entendre un esquema relacional

{{< practica num="2.20" tipo="Guiada" duracion="1 sessió" nivel="1" ra="RA2: c, d, e" sgbd="Paper" entrega="Full de respostes" >}}

#### Objectiu

Fer el camí invers: a partir d'unes taules amb les seues restriccions, **deduir les cardinalitats** de la relació que representen.

#### Context

Abans de transformar diagrames convé saber «llegir» un esquema. Cada restricció (PK, UK, FK, VNN) respon a una pregunta sobre la relació: pot repetir-se?, pot faltar?

#### Pas a pas: llegir un esquema i deduir les cardinalitats

{{% steps %}}

1. **Mira la clau primària de la taula intermèdia.** Exemple: MATRICULA(<u>*id_alumno*, *cod_asig*</u>).

    | Si la PK és… | Aleshores… |
    |---|---|
    | (id_alumno, cod_asig) | Un alumne, moltes assignatures i al revés: **N:M** |
    | només id_alumno | Cada alumne, una sola assignatura: **1:N** |

2. **Mira si la clau aliena admet nuls** (VNN o no):

    | Columna | Admet NULL? | Mínim |
    |---|:-:|:-:|
    | ALUMNO.cod_grupo amb VNN | No | 1 (obligatori) |
    | ALUMNO.cod_grupo sense VNN | Sí | 0 (opcional) |

3. **Comprova amb dades inventades.** Escriu dues o tres files i pregunta't si serien vàlides:

    | id_alumno | cod_asig |
    |---|---|
    | 1 | BD |
    | 1 | SO |
    | 2 | BD |

    Si l'esquema les admet, un alumne pot tindre diverses assignatures i una assignatura diversos alumnes.

4. **Recorda el que l'esquema no diu:** amb claus no es pot obligar que un alumne tinga **almenys una** matrícula.

{{% /steps %}}

#### Desenvolupament

El joc consistix a respondre a quatre preguntes usant la taula de la notació (duplicats i nuls). Primer, un cas abstracte:

```text
T1 (A, B, C)          T2 (E, F)
   PK: A                 PK: E
                         FK: F → T1
```

- Amb quantes files de `T2` pot relacionar-se una fila de `T1`? El valor d'`A` pot aparéixer a la columna `F` de **moltes** files de `T2` (una FK admet duplicats), o de cap: **(0,N)**.
- Amb quantes files de `T1` es relaciona una fila de `T2`? `F` guarda **un únic** valor i pot ser nul (la FK admet nuls): **(0,1)**.

Ara, la relació entre alumnes i assignatures («els alumnes es matriculen d'assignatures»). Per a cada esquema respon a:

1. De quantes assignatures pot matricular-se un alumne?
2. Està obligat l'alumne a matricular-se d'alguna assignatura?
3. Quants alumnes pot tindre una assignatura?
4. És necessari que les assignatures tinguen alumnes?

| Cas | Esquema |
|---|---|
| A | `ASIGNATURA (codigo, nombre, curso)` PK: codigo · `ALUMNO (dni, nombre, asig)` PK: dni · FK: asig → ASIGNATURA |
| B | Igual que A, afegint **VNN: asig** |
| C | `ALUMNO (dni, nombre)` PK: dni · `ASIGNATURA (codigo, nombre, curso, dni)` PK: codigo · UK: dni · FK: dni → ALUMNO |
| D | `ALUMNO (dni, nombre)` PK: dni · `ASIGNATURA (codigo, nombre, curso)` PK: codigo · `MATRICULA (dni, asig)` PK: (dni, asig) · FK: dni → ALUMNO · FK: asig → ASIGNATURA |
| E | Igual que D, però amb **PK: dni** en `MATRICULA` |
| F | `ASIGNATURA (codigo, nombre, curso, dni, nombre_alumno)` PK: codigo · UK: dni · VNN: dni (no hi ha taula `ALUMNO`) |

{{< solucion id="tema2-054" title="Solució (intenta-ho abans d'obrir-la)" />}}

#### Comprovació

{{% comprobacion %}}
- [ ] Per a cada cas has escrit les quatre respostes i la cardinalitat (mín, màx) de cada costat.
- [ ] Has relacionat cada resposta amb una restricció concreta (PK, UK, FK o VNN).
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Pensar que una FK no admet duplicats. Allò que no es repetix és la **PK** de la taula referenciada, no la columna que la referencia.
> - Confondre el cas E amb el D: una taula intermèdia no implica sempre N:M; depén de la seua clau primària.

#### Ampliació

Escriu l'esquema que correspon a «un alumne es matricula d'**una o diverses** assignatures i una assignatura té **com a màxim 30** alumnes». Quina part pots expressar amb PK, UK, FK i VNN i quina part queda com a pèrdua semàntica?

---

### Pas a pas: ordre de treball per a totes les tasques

{{% steps %}}

1. **Fes una taula per entitat** (fortes primer, febles després amb la clau de la seua propietària).
2. **Recorre les relacions 1:N:** la clau del costat 1 passa com a clau aliena al costat N. Si el mínim del costat 1 és 1, la clau aliena porta **VNN**.
3. **Recorre les N:M:** cadascuna crea una taula amb les dues claus. Si la relació es repetix, afig la data a la clau.
4. **Recorre les 1:1:** la clau aliena va al costat amb mínim 1 (o al que tinga menys nuls) i porta **UK**.
5. **Escriu les pèrdues semàntiques** en una llista final.

| Relació en l'E/R | Taula nova? | On va la clau aliena |
|---|:-:|---|
| 1:N | No | En la taula del costat N |
| N:M | Sí | En la taula nova (les dues) |
| 1:1 | No | En un costat, amb UNIQUE |
| N:M repetible | Sí | En la taula nova + data en la PK |

{{% /steps %}}

### Tasca 1 · Naviera: capitans, contenidors, ports i vaixells

{{< practica num="1" etiqueta="Tasca" tipo="Guiada" duracion="1 sessió" nivel="1" ra="RA2: c, d, e, f" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Transformar relacions 1:N amb participació obligatòria i una N:M que guarda un històric.

#### Context

És el diagrama de l'[exercici 4 del tema 2](/tema2-diseno-logico/er-practicas#exercici-4--naviliera-capitans-contenidors-ports-i-vaixells).

{{< figura src="tema2/ej04.svg" alt="CAPITÀ transporta CONTENIDOR (1:N), CONTENIDOR arriba a PORT (N:1), CAPITÀ governa VAIXELL (N:M amb fecha_inicio i fecha_fin)" caption="Diagrama de partida: naviera" >}}

#### Enunciat

Obtín l'esquema relacional del diagrama, indicant per a cada taula la seua PK, les seues FK, les seues UK i les columnes amb VNN. Anota les pèrdues semàntiques.

#### Tasques

1. Escriu una taula per entitat.
2. Decidix on van les claus de *transporta* i *arriba a*. Porten VNN?
3. Converteix *governa* en taula. Quines columnes formen la seua PK? Per què no basta amb (capità, vaixell)?
4. Llista les pèrdues semàntiques.

#### Comprovació

{{% comprobacion %}}
- [ ] Hi ha 5 taules.
- [ ] `CONTENEDOR` té dues FK, ambdues amb VNN.
- [ ] La PK de `GOBIERNA` inclou `fecha_inicio`.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Crear una taula per a cada relació 1:N. Només les N:M (i algunes 1:1) generen taula nova.
> - Deixar la PK de `GOBIERNA` en (dni, matrícula): impediria que un capità torne a governar el mateix vaixell.

{{< solucion id="tema2-055" title="Solució" />}}

#### Ampliació

La naviera vol saber en quin **vaixell** viatja cada contenidor. Afig la relació al diagrama i transforma només la part que canvia.

---

### Tasca 2 · Institut: mòduls, matrícules, delegats i casellers

{{< practica num="2" etiqueta="Tasca" tipo="Autónoma" duracion="1 sessió" nivel="2" ra="RA2: c, d, e, f, i" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Transformar dues relacions reflexives (1:N i N:M) i una 1:1 amb mínims 0 als dos costats.

#### Context

És el diagrama de l'[exercici 6 del tema 2](/tema2-diseno-logico/er-practicas#exercici-6--institut-mòduls-matrícules-delegats-i-armariets).

{{< figura src="tema2/ej06.svg" alt="PROFESSOR imparteix MÒDUL; MÒDUL és requisit de MÒDUL; ALUMNE es matricula en MÒDUL; ALUMNE és delegat d'ALUMNE; ALUMNE té CASELLER" caption="Diagrama de partida: institut" >}}

#### Enunciat

Obtín l'esquema relacional complet amb PK, FK, UK i VNN, i anota les pèrdues semàntiques.

#### Tasques

1. Transforma les entitats i la relació *imparteix*.
2. Transforma les dues reflexives. Quina necessita taula pròpia i quina no?
3. Transforma *té* aplicant la regla de la 1:1 amb (0,1) i (0,1).
4. Llista les pèrdues semàntiques.

#### Comprovació

{{% comprobacion %}}
- [ ] Hi ha 7 taules.
- [ ] El delegat és una FK d'`ALUMNO` a la mateixa taula `ALUMNO`.
- [ ] `TIENE` té una PK i una UK.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Posar `fecha_matricula` en `ALUMNO` (en la solució antiga apareixia a les dues taules). Només va en `MATRICULA`.
> - Usar el mateix nom de columna per als dos mòduls d'`ES_REQUISITO`.

{{< solucion id="tema2-056" title="Solució" />}}

#### Ampliació

Un alumne pot repetir i matricular-se **dues vegades** del mateix mòdul en cursos distints. Què canvia en `MATRICULA`?

---

### Tasca 3 · Concessionari: vendes, revisions i mecànics

{{< practica num="3" etiqueta="Tasca" tipo="Autónoma" duracion="1 sessió" nivel="2" ra="RA2: c, d, e, f" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Transformar una entitat feble per identificació, una reflexiva 1:N i claus alternatives.

#### Context

És el diagrama de l'[exercici 10 del tema 2](/tema2-diseno-logico/er-practicas#exercici-10--concessionari-vendes-revisions-i-mecànics).

{{< figura src="tema2/ej10.svg" alt="CLIENT compra COTXE (1:N), COTXE passa REVISIÓ (feble, identificadora), MECÀNIC realitza REVISIÓ, MECÀNIC supervisa MECÀNIC" caption="Diagrama de partida: concessionari" >}}

#### Enunciat

Obtín l'esquema relacional amb PK, FK, UK i VNN. Indica quines columnes de `REVISION` són alhora PK i FK.

#### Comprovació

{{% comprobacion %}}
- [ ] La PK de `REVISION` és composta i inclou la matrícula.
- [ ] `nif` i `dni` són UK.
- [ ] La FK del client en `COCHE` admet nuls (cotxe sense vendre).
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Escriure `PK (codigo, matricula)` sense marcar `matricula` com a FK.
> - Posar VNN en `cod_cliente` de `COCHE`: el diagrama diu (0,1), un cotxe pot estar sense vendre.

{{< solucion id="tema2-057" title="Solució" />}}

#### Ampliació

El taller guarda **quines peces** es canvien en cada revisió i quantes. Afig l'entitat `PIEZA` i transforma la nova relació. Quantes columnes té la PK de la taula nova?

---

### Tasca 4 · Cases rurals

{{< practica num="4" etiqueta="Tasca" tipo="Autónoma" duracion="1-2 sessions" nivel="2" ra="RA2: c, d, e, f" sgbd="Paper" entrega="Dos esquemes relacionals + pèrdues semàntiques" >}}

#### Objectiu

Transformar una cadena d'entitats febles amb **claus alienes compostes** i distingir la dependència en identificació (identificadora) de la dependència en existència (E).

#### Context

El primer diagrama és el de l'[exercici 11 del tema 2](/tema2-diseno-logico/er-practicas#exercici-11--cases-rurals-províncies-ciutats-i-habitacions). El segon és la variant de la seua ampliació.

{{< figura src="tema2/ej11.svg" alt="PROVÍNCIA té CIUTAT (feble). CASA_RURAL està en CIUTAT. CASA_RURAL disposa d'HABITACIÓ (feble). CLIENT s'allotja en HABITACIÓ." caption="Diagrama 4.1: cases rurals" >}}

{{< figura src="tema2/tarea-rurales-b.svg" alt="PROVÍNCIA té CIUTAT (feble, identificadora). CASA depén en existència de CIUTAT (E). PERSONA viu en CASA. PERSONA posseïx CASA amb data de compra." caption="Diagrama 4.2: variant amb residents i propietaris" >}}

#### Enunciat

Obtín l'esquema relacional dels dos diagrames.

#### Tasques

1. Escriu la PK de `CIUDAD`. Quantes columnes té la FK que la referencia des de `CASA_RURAL`?
2. Transforma `HABITACION` i la relació *s'allotja*.
3. En el diagrama 4.2, quina diferència hi ha en l'esquema entre la dependència **ID** de `CIUDAD` i la **E** de `CASA`?

#### Comprovació

{{% comprobacion %}}
- [ ] Totes les FK que apunten a `CIUDAD` tenen **dues** columnes.
- [ ] La PK de `SE_ALOJA` inclou la data d'entrada.
- [ ] En 4.2, `CASA` té PK pròpia i la seua FK a `CIUDAD` porta VNN.
{{% /comprobacion %}}

#### Errors habituals

> [!WARNING]
> - Escriure `FK: nombre_ciudad → CIUDAD` amb una sola columna. La FK ha d'apuntar a la PK **completa** (era l'error de la solució antiga).
> - Incloure la ciutat en la PK de `CASA` en el diagrama 4.2: la dependència és d'existència, no d'identificació.

{{< solucion id="tema2-058" title="Solució" />}}

#### Ampliació

Un client vol reservar **diverses habitacions** amb una sola reserva (número de reserva, data i forma de pagament). Redissenya la part de l'E/R afectada i transforma-la.

---

### Tasca 5 · Esquema abstracte 1: ternària 1:1:N i agregació

{{< practica num="5" etiqueta="Tasca" tipo="Reto" duracion="1 sessió" nivel="3" ra="RA2: c, d, e, f, i" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Aplicar les regles a un esquema sense significat (lletres), on només compten l'estructura i les cardinalitats.

#### Context

Els esquemes abstractes obliguen a aplicar les regles sense apoiar-se en el sentit comú de l'enunciat. Els atributs subratllats són identificadors; `a0` és el discriminador de l'entitat feble `A`.

{{< figura src="tema2/tarea-abstracto-1.svg" alt="A feble de C per R1 (identificadora), reflexiva R3 sobre A, F i G especialitzen A (parcial, disjunta), ternària R2 entre A, D i E (1:1:N), agregació de C-R4-B relacionada amb D per R5" caption="Esquema abstracte 1" >}}

#### Enunciat

Obtín l'esquema lògic relacional i enuncia les **pèrdues semàntiques**.

#### Tasques

1. Quina és la PK d'`A`? I la de `F` i `G`?
2. Quina clau identifica l'agregació? Transforma *R5*.
3. Transforma la ternària *R2* (1 al costat d'`A`, 1 al costat de `D`, N al costat d'`E`): PK i UK.
4. Enuncia les pèrdues.

#### Comprovació

- [ ] Totes les FK cap a `A` tenen dues columnes.
- [ ] `R2` té PK i UK distintes.
- [ ] Has anotat que no es capta que la generalització siga disjunta.

{{< solucion id="tema2-059" title="Solució" />}}

---

### Tasca 6 · Esquema abstracte 2: agregació amb relació 1:1 i existència

{{< practica num="6" etiqueta="Tasca" tipo="Reto" duracion="1 sessió" nivel="3" ra="RA2: c, d, e, f, i" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Transformar una agregació d'una N:M, una 1:1 amb atribut i dependència en existència, una ternària 1:N:N i una reflexiva sobre una subclasse.

{{< figura src="tema2/tarea-abstracto-2.svg" alt="A feble de C (R1, identificadora); F i E especialitzen A (parcial, disjunta); R2 reflexiva 1:N sobre F; R3 N:M entre F i E; agregació de C-R4-D (N:M, D depén en existència de R4) relacionada 1:1 amb A per R5 (atribut m, E); ternària R6 entre C, D i B (1:N:N)" caption="Esquema abstracte 2" >}}

#### Enunciat

Obtín l'esquema lògic relacional i enuncia les pèrdues semàntiques.

#### Tasques

1. Transforma l'agregació: com que *R4* és N:M, la seua taula és la que representa l'agregació.
2. Col·loca *R5* (1:1, atribut `m`, l'agregació depén en existència de *R5*).
3. Transforma *R6* (1 al costat de `C`).

#### Comprovació

- [ ] La taula `R4` porta la clau d'`A`, l'atribut `m`, una UK i VNN.
- [ ] `R6` té PK de dues columnes i la tercera amb VNN.

{{< solucion id="tema2-060" title="Solució" />}}

---

### Tasca 7 · Esquema abstracte 3: ternària amb una entitat repetida

{{< practica num="7" etiqueta="Tasca" tipo="Reto" duracion="1-2 sessions" nivel="3" ra="RA2: c, d, e, f, i" sgbd="Paper" entrega="Esquema relacional + pèrdues semàntiques" >}}

#### Objectiu

Transformar una ternària en què una entitat participa dues vegades, una 1:1 amb (0,1) als dos costats i una generalització total i solapada.

{{< figura src="tema2/tarea-abstracto-3.svg" alt="G feble de B (R5, identificadora); R6 1:1 G-H; agregació C-R4-D (C N, D 1) relacionada amb G per R3 (atribut m, E) i N:M amb F per R2; F i E especialitzen A (T,S); R1 ternària F-F-E" caption="Esquema abstracte 3" >}}

#### Enunciat

Obtín l'esquema lògic relacional i enuncia les pèrdues semàntiques. En *R1*, `F` apareix dues vegades: anomena **F1** l'extrem amb N i **F2** l'extrem amb 1.

#### Tasques

1. Quina clau identifica l'agregació si *R4* és 1:N?
2. Transforma *R3* (G amb 1, l'agregació amb N i dependència en existència).
3. Transforma *R6* amb la regla de la 1:1 amb mínims 0.
4. Transforma *R1* (F1: N, F2: 1, E: 1).

#### Comprovació

- [ ] L'agregació queda representada per la taula `C`.
- [ ] `R6` té PK d'una columna i UK de dues.
- [ ] `R1` té PK (F1, F2) i UK (F1, E).

{{< solucion id="tema2-061" title="Solució" />}}

---


## Banc d'exercicis

> [!NOTE]
> Els exercicis del banc demanen l'esquema relacional i, en alguns casos, les restriccions i polítiques d'esborrat que l'acompanyen. Tot es resol sobre el paper: la implementació en un gestor la faràs quan arribes a la [Tema 3](/tema3-diseno-fisico/teoria).

### Bloc 1: Exercicis de transformació de relacions binàries i claus

#### Exercici 1: Transformació de relació binària 1:N (clients i comandes)

**Enunciat:**
Un client fa diverses comandes en una botiga en línia, però cada comanda és feta per un únic client. Dels clients es coneix el seu `id_cliente`, `nombre`, `email` i `telefono`. De les comandes es coneix `num_pedido`, `fecha_pedido` i `importe_total`.

- a) Expressa l'**esquema relacional formal** derivat d'esta relació $1:N$.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 2: Transformació de relació binària N:M (metges i pacients)

**Enunciat:**
Un metge atén diversos pacients en un centre hospitalari i un pacient pot ser atés per diferents metges especialistes. Dels metges es coneix `num_colegiado`, `nombre` i `especialidad`. Dels pacients es registra `id_paciente`, `dni`, `nombre` i `fecha_nacimiento`. De cada atenció mèdica realitzada es guarda la `fecha_atencion` i el `diagnostico`.

- a) Expressa l'**esquema relacional formal** resultant per a la relació $N:M$.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 3: Transformació de relació 1:1 opcional (empleats i vehicles d'empresa)

**Enunciat:**
Una empresa assigna un cotxe d'empresa a certs empleats clau. Un empleat només pot tindre assignat com a màxim un cotxe, i un cotxe pertany com a màxim a un únic empleat. Alguns empleats no tenen cotxe assignat. Dels empleats es coneix `id_empleado` i `nombre`. Dels vehicles es coneix `matricula`, `modelo` i `color`.

- a) Indica quina estratègia de propagació de clau és la més adequada per a evitar la presència innecessària de valors nuls.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 4: Entitat feble per identificació (edificis i aules)

**Enunciat:**
Un campus universitari organitza les seues aules dins d'edificis. De cada edifici es coneix `cod_edificio` i `nombre_edificio`. De les aules es coneix `num_aula` (101, 102, 201...) i `capacidad_puestos`. El número d'aula no és únic en tot el campus, sinó únicament dins de cada edifici determinat.

- a) Expressa l'**esquema relacional formal** especificant la clau primària composta de la taula `AULA`.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 5: Entitat feble per existència i identificació (pacients i ingressos)

**Enunciat:**
En un hospital, un pacient pot fer diversos ingressos al llarg del temps. De cada pacient s'emmagatzema `id_paciente`, `dni` i `nombre`. De cada ingrés es registra `num_ingreso` (1, 2, 3... seqüencial per a cada pacient), `fecha_ingreso` i `habitacion`. L'ingrés no pot existir ni identificar-se sense el pacient al qual pertany.

- a) Expressa l'esquema relacional formal per a `PACIENTE` i `INGRESO`.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

### Bloc 2: Exercicis de relacions reflexives, atributs especials i jerarquies

#### Exercici 6: Relació reflexiva 1:N (organigrama d'empleats)

**Enunciat:**
En una empresa, cada empleat té un únic cap directe, que és al seu torn un altre empleat de la plantilla. De cada empleat es coneix `id_empleado`, `nombre`, `puesto` i `salario`.

- a) Expressa l'**esquema relacional formal** indicant com s'implementa l'autoreferència.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 7: Relació reflexiva N:M (estructura composta de peces / BOM)

**Enunciat:**
Una fàbrica de maquinària registra peces industrials. De cada peça s'emmagatzema `cod_pieza`, `nombre_pieza` i `precio`. Una peça pot estar composta per diverses subpeces components, i al seu torn una subpeça forma part de la fabricació de múltiples peces superiors. En cada acoblament s'indica la `cantidad_unidades`.

- a) Expressa l'**esquema relacional formal** definint la taula intermèdia d'acoblament.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 8: Atribut multivalorat (telèfons de contacte de clients)

**Enunciat:**
De cada client d'un banc es coneix `id_cliente`, `nombre` i `email`. Un client pot disposar de diversos números de telèfon de contacte (`telefono`).

- a) Indica per què no es poden guardar els telèfons com una llista separada per comes dins de la mateixa cel·la de la taula `CLIENTE`.
- b) Expressa l'esquema relacional formal transformant l'atribut multivalorat en una taula independent.
- c) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 9: Atribut compost (adreça estructurada)

**Enunciat:**
De cada proveïdor es coneix el seu `nif`, `nombre_empresa` i l'atribut compost `direccion` (format per `calle`, `numero`, `piso`, `codigo_postal` i `ciudad`).

- a) Mostra com es transforma l'atribut compost al model relacional lògic.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 10: Transformació de jerarquia EER (opció de taula única amb discriminador)

**Enunciat:**
Una empresa classifica els seus empleats en dos tipus exclusius: `PROGRAMADOR` (amb l'atribut `lenguaje_principal`) i `ADMINISTRATIVO` (amb l'atribut `nivel_ofimatica`). Els atributs comuns a tots els empleats són `id_empleado`, `nombre` i `salario`.

- a) Mostra l'esquema relacional aplicant l'estratègia de **taula única** amb una columna discriminadora `tipo_empleado`.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 11: Transformació de jerarquia EER (opció de taula per categoria amb claus alienes)

**Enunciat:**
Considera la mateixa jerarquia d'empleats de l'exercici 10, però aplica l'estratègia de **taula per al supertipus i taules per a cada subtipus**.

- a) Expressa l'**esquema relacional formal** per a les 3 taules resultants (`EMPLEADO`, `PROGRAMADOR`, `ADMINISTRATIVO`).
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

### Bloc 3: Casos integradors complexos (3 a 5 entitats)

#### Exercici 12: Sistema de gestió de concessionari de vehicles

**Enunciat:**
Dissenya l'esquema relacional per a un concessionari a partir dels requisits següents:

- **Clients:** `id_cliente` (PK), `nif`, `nombre` i `telefono`.
- **Cotxes:** `matricula` (PK), `modelo`, `precio_venta` i el client comprador (`id_cliente`). Un client pot comprar diversos cotxes.
- **Revisions:** Cada cotxe passa revisions al taller. La revisió s'identifica de manera feble per `num_revision` (1, 2, 3...) dins de cada cotxe (`matricula`), registrant `fecha_revision` i `coste`.
- **Mecànics:** Cada revisió és realitzada per un únic mecànic (`id_mecanico` [PK], `nombre`, `especialidad`). Un mecànic supervisa altres mecànics (relació reflexiva $1:N$).

- a) Redacta l'**esquema relacional formal complet** de totes les taules amb les seues PK i FK.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 13: Gestió d'hotels, habitacions febles i reserves de clients

**Enunciat:**
Una cadena hotelera administra establiments:

- **Hotels:** `id_hotel` (PK), `nombre_hotel`, `ciudad`.
- **Habitacions:** `num_habitacion` (101, 102...) identificat de manera feble respecte a l'`id_hotel`. Es guarda la `capacidad` i `precio_noche`.
- **Clients:** `id_cliente` (PK), `dni`, `nombre`, `email`.
- **Reserves:** Un client reserva una habitació específica d'un hotel per a un rang de dates (`fecha_inicio`, `fecha_fin`, `precio_total`). Un client fa moltes reserves i una habitació rep distintes reserves en dates diferents.

- a) Redacta l'**esquema relacional formal complet**.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 14: Sistema de videoclub / plataforma de continguts

**Enunciat:**
Es requerix estructurar la base de dades d'un videoclub digital:

- **Pel·lícules:** `id_pelicula` (PK), `titulo`, `duracion`, `año`.
- **Actors:** `id_actor` (PK), `nombre`, `nacionalidad`. Una pel·lícula compta amb diversos actors i un actor participa en diverses pel·lícules (registrant el `papel_desempeñado`).
- **Socis:** `num_socio` (PK), `dni`, `nombre`, `fecha_alta`. Un soci apadrina o recomana la plataforma a altres nous socis (relació reflexiva $1:N$ `APADRINA`).
- **Lloguers:** Un soci lloga pel·lícules registrant `fecha_alquiler` i `precio_alquiler`.

- a) Redacta l'**esquema relacional formal complet**.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 15: Fabricació industrial i control de qualitat

**Enunciat:**
Una fàbrica de maquinària d'alta precisió organitza el seu catàleg:

- **Línies de muntatge:** `id_linea` (PK), `denominacion`.
- **Peces:** `cod_pieza` (PK), `nombre_pieza`, `peso`. Una peça està composta per altres subpeces components (relació reflexiva $N:M$ `ENSAMBLADA_CON` amb atribut `cantidad`).
- **Inspeccions de qualitat:** Cada peça fabricada en una línia passa inspeccions. La inspecció s'identifica de manera feble per `num_inspeccion` relatiu a la peça (`cod_pieza`), registrant `fecha_inspeccion`, `resultado` (Aprovat/Rebutjat) i la línia de muntatge on es va realitzar.

- a) Redacta l'**esquema relacional formal complet**.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 16: Xarxa de transports urbans (línies, parades febles i transbordaments)

**Enunciat:**
Una empresa municipal de transports gestiona autobusos:

- **Línies:** `cod_linea` (PK), `nombre_linea`, `frecuencia`.
- **Parades febles:** Cada línia realitza parades en una seqüència ordenada `num_orden` (1, 2, 3...) relativa a la línia (`cod_linea`), registrant `calle_ubicacion`.
- **Transbordaments reflexius:** Dues línies poden connectar-se en punts de transbord (relació reflexiva $N:M$ `TRANSBORDO` entre línies amb atribut `tiempo_minutos_andando`).
- **Autobusos:** `matricula` (PK), `modelo`, adscrits a una línia.

- a) Redacta l'**esquema relacional formal complet**.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 17: Organització de torneig esportiu

**Enunciat:**
Una federació de bàsquet gestiona la seua lliga:

- **Equips:** `id_equipo` (PK), `nombre_club`, `ciudad`.
- **Jugadors:** `num_ficha` (PK), `nombre`, `dorsal`, pertanyent a un equip. Un jugador actua com a capità de l'equip (relació $1:1$ de capitania).
- **Partits:** `id_partido` (PK), `fecha`, enfrontant dos equips distints (un local i un altre visitant).
- **Incidències febles:** Cada partit genera incidències a l'acta identificades per `num_incidencia` seqüencial relatiu al partit (`id_partido`), registrant el `minuto` i el `tipo_incidencia`.

- a) Redacta l'**esquema relacional formal complet**.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.

---

#### Exercici 18: Anàlisi d'inconsistències en taules relacionals

**Enunciat:**
Donada la taula següent `PEDIDO_DESNORMALIZADO`:

| `num_pedido` | `fecha` | `id_cliente` | `nombre_cliente` | `id_producto` | `precio` | `cantidad` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `5001` | `'2026-10-01'` | `10` | `'Juan'` | `'P1'` | `15.00` | `2` |
| `5001` | `'2026-10-01'` | `10` | `'Juan'` | `'P2'` | `30.00` | `1` |
| `5002` | `'2026-10-02'` | `10` | `'Juan Perez'` | `'P1'` | `15.00` | `5` |

- a) Identifica quins problemes de redundància i inconsistència presenta esta taula plana.
- b) Redissenya l'estructura descomponent-la en un esquema de 4 taules relacionals ben definides amb les seues respectives claus primàries i alienes (`CLIENTE`, `PRODUCTO`, `PEDIDO`, `LINEA_PEDIDO`).

---

#### Exercici 19: Definició d'accions d'integritat referencial

**Enunciat:**
Considera les taules `CURSO(id_curso [PK], nombre)` i `ALUMNO(id_alumno [PK], nombre, id_curso [FK])`.

- Explica què passa a la taula `ALUMNO` en esborrar el curs 5 en cadascun dels escenaris de configuració de la clau aliena següents:
  1. Esborrat en cascada
  2. Esborrat restringit
  3. Posada a nuls

---

#### Exercici 20: Cas integrador d'hospital i targetes de visita febles

**Enunciat:**
Un centre sanitari gestiona els seus pacients i ingressos:

- **Pacients:** `id_paciente` (PK), `dni`, `nombre`.
- **Plantes d'hospital:** `num_planta` (PK), `denominacion`.
- **Llits febles:** Cada planta té llits numerats `num_cama` (1, 2, 3...) relatius a eixa planta (`num_planta`).
- **Assignacions / ingressos:** Un pacient és ingressat en un llit d'una planta en una `fecha_ingreso`.
- **Targetes de visita febles:** Per cada pacient ingressat s'emeten fins a 4 targetes de visita autoritzades, identificades per un `num_tarjeta` (1, 2, 3, 4) relatiu al pacient (`id_paciente`), amb `horario_autorizado`.

- a) Redacta l'**esquema relacional formal complet** identificant totes les entitats febles i claus compostes.
- b) Indique les **restriccions** que acompanyen l'esquema (claus alternatives, atributs obligatoris, regles de domini) i la **política d'esborrat** de cada clau forana, justificant-la.
