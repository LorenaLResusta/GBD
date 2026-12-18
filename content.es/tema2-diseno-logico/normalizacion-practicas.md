---
title: "Prácticas · Normalización"
weight: 31
bookToc: true
math: true
---

# Tema 2 · Prácticas: normalización
{{< ra "RA2:c,d,f,h,i" >}}

| Práctica | Tipo | Nivel | CE principales |
|---|---|---|---|
| [2.21 Normalizar las facturas de un taller](#práctica-221--normalizar-las-facturas-de-un-taller) | Guiada | ●○○ | RA2.c, RA2.d, RA2.h |
| [2.22 Dependencias, cierres y claves](#práctica-222--dependencias-cierres-y-claves) | Guiada | ●●○ | RA2.f, RA2.h |
| [2.23 ¿En qué forma normal está?](#práctica-223--en-qué-forma-normal-está) | Autónoma | ●●○ | RA2.h |
| [2.24 Reservas de un hotel rural](#práctica-224--reservas-de-un-hotel-rural) | Autónoma | ●●○ | RA2.c, RA2.d, RA2.f, RA2.h |
| [2.25 FNBC y dependencias perdidas](#práctica-225--fnbc-y-dependencias-perdidas) | Reto | ●●● | RA2.h, RA2.i |
| [2.26 ¿Normalizar o desnormalizar?](#práctica-226--normalizar-o-desnormalizar) | Reto | ●●● | RA2.h |
| [Proyecto EduGest · Tema 2](#proyecto-edugest--tema-2-informe-de-normalización) | Proyecto | ●●○ | RA2.c, RA2.d, RA2.f, RA2.h, RA2.i |

---

## Práctica 2.21 · Normalizar las facturas de un taller

{{< practica num="2.21" tipo="Guiada" duracion="2 sesiones" nivel="1" ra="RA2: c, d, h" sgbd="Hoja de cálculo o papel" entrega="Documento con cada paso de la normalización" >}}

{{< teoria "2.21" >}}

#### Objetivo

Seguir el procedimiento completo de normalización sobre un documento real (una factura) hasta obtener un esquema en 3FN.

#### Contexto

Un taller mecánico guarda sus facturas en una hoja de cálculo. Cada fila es una línea de factura:

| num_factura | fecha | matricula | modelo | dni_cliente | cliente | telefonos_cliente | cod_servicio | servicio | precio_actual | precio_aplicado | cantidad | mecanico | especialidad_mecanico |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F-101 | 03/10/2026 | 1234-LMN | Seat Ibiza | 11111111H | Pedro Ruiz | 600100200 | S01 | Cambio de aceite | 45 | 40 | 1 | Ana | Motor |
| F-101 | 03/10/2026 | 1234-LMN | Seat Ibiza | 11111111H | Pedro Ruiz | 600100200 | S07 | Filtro de aire | 18 | 18 | 1 | Ana | Motor |
| F-102 | 04/10/2026 | 5678-PQR | Kia Ceed | 22222222J | Laura Gil | 611200300, 966123456 | S01 | Cambio de aceite | 45 | 45 | 1 | Luis | Motor |
| F-102 | 04/10/2026 | 5678-PQR | Kia Ceed | 22222222J | Laura Gil | 611200300, 966123456 | S12 | Neumático | 80 | 75 | 4 | Marta | Ruedas |

Reglas del negocio (confirmadas con el taller):

- Cada factura corresponde a **un** vehículo y a **un** cliente, en una fecha.
- Cada vehículo pertenece a un único cliente; un cliente puede tener varios vehículos.
- `precio_actual` es el precio de catálogo del servicio; `precio_aplicado` es el que se cobró en esa factura (puede haber descuento).
- En una factura, cada servicio aparece en una sola línea y lo realiza un mecánico. Cada mecánico tiene una especialidad.

#### Paso a paso: un ejemplo resuelto

Antes de normalizar las facturas del taller, sigue este ejemplo con los **pedidos de una papelería**:

| num_pedido | fecha | cod_cliente | nombre_cliente | cod_prod | descripcion | precio | cantidad |
|---|---|---|---|---|---|---:|:-:|
| 1 | 01/10 | C1 | Ana | P1 | Cuaderno | 2,00 | 3 |
| 1 | 01/10 | C1 | Ana | P2 | Bolígrafo | 0,50 | 10 |
| 2 | 02/10 | C2 | Luis | P1 | Cuaderno | 2,00 | 1 |

{{% steps %}}

1. **Escribe las {{< g "dependencia" "dependencias funcionales" >}}** («si conozco X, conozco Y»):

    | Dependencia | Se lee |
    |---|---|
    | num_pedido → fecha, cod_cliente | Del número de pedido sale su fecha y su cliente |
    | cod_cliente → nombre_cliente | Del cliente sale su nombre |
    | cod_prod → descripcion, precio | Del producto sale su descripción y su precio |
    | num_pedido, cod_prod → cantidad | La cantidad depende del pedido **y** del producto |

2. **Busca la clave:** (num_pedido, cod_prod). Con esas dos columnas se deducen todas las demás.

3. **1FN:** todos los valores son simples (no hay listas en una celda). ✓

4. **2FN: quita lo que depende solo de una parte de la clave.**

    | Tabla | Por qué |
    |---|---|
    | PEDIDO(<u>num_pedido</u>, fecha, cod_cliente, nombre_cliente) | Depende solo de num_pedido |
    | PRODUCTO(<u>cod_prod</u>, descripcion, precio) | Depende solo de cod_prod |
    | LINEA(<u>*num_pedido*, *cod_prod*</u>, cantidad) | Depende de la clave entera |

5. **3FN: quita lo que depende de algo que no es clave** (transitivas). En PEDIDO, `nombre_cliente` depende de `cod_cliente`:

    CLIENTE(<u>cod_cliente</u>, nombre_cliente) · PEDIDO(<u>num_pedido</u>, fecha, *cod_cliente*)

6. **Mira el resultado y cuenta las repeticiones que has eliminado:**

    ```mermaid
    erDiagram
        CLIENTE ||--o{ PEDIDO : ""
        PEDIDO ||--|{ LINEA : ""
        PRODUCTO ||--o{ LINEA : ""
    ```

    {{< grafico tipo="barras" titulo="Veces que se guarda «Cuaderno, 2,00 €»" datos="Tabla original=2;Después de normalizar=1" unidad="veces" >}}

{{% /steps %}}

#### Desarrollo

{{% steps %}}

1. **Dependencias funcionales.** A partir de las reglas, escribe:
    - `num_factura → fecha, matricula`
    - `matricula → modelo, dni_cliente`
    - `dni_cliente → cliente` (y los teléfonos, que son multivaluados)
    - `cod_servicio → servicio, precio_actual`
    - `num_factura, cod_servicio → precio_aplicado, cantidad, mecanico`
    - `mecanico → especialidad_mecanico`

2. **Clave candidata.** `num_factura` y `cod_servicio` no aparecen a la derecha de ninguna dependencia. Calcula $\{num\_factura, cod\_servicio\}^+$ y comprueba que contiene todos los atributos (salvo los teléfonos, que se tratan en 1FN).

3. **1FN.** Saca `telefonos_cliente` a TELEFONO_CLIENTE(<u>*dni_cliente*, telefono</u>).

4. **2FN.** Elimina las dependencias parciales respecto a la clave (num_factura, cod_servicio):
    - FACTURA_2(<u>num_factura</u>, fecha, matricula, modelo, dni_cliente, cliente)
    - SERVICIO(<u>cod_servicio</u>, servicio, precio_actual)
    - LINEA(<u>*num_factura*, *cod_servicio*</u>, precio_aplicado, cantidad, mecanico, especialidad_mecanico)

5. **3FN.** Elimina las dependencias transitivas:
    - En FACTURA_2: `num_factura → matricula → modelo, dni_cliente → cliente`.
    - En LINEA: `(num_factura, cod_servicio) → mecanico → especialidad_mecanico`.

6. **Verifica** que con las tablas finales desaparecen las {{< g "anomalia" "anomalías" >}} del principio.

{{% /steps %}}

{{< solucion id="tema2-062" title="Solución: esquema en 3FN" />}}

#### Comprobación

{{% comprobacion %}}
- [ ] Obtienes 7 tablas y todas tienen {{< g "pk" "clave primaria" >}}.
- [ ] Ninguna tabla contiene a la vez `cliente` y `num_factura`.
- [ ] El cliente de una factura se obtiene a través del vehículo (factura → vehículo → cliente).
- [ ] Explicas por qué `precio_actual` y `precio_aplicado` están en tablas distintas.
{{% /comprobacion %}}

#### Errores habituales

> [!WARNING]
> - Guardar `dni_cliente` también en FACTURA «para no tener que pasar por el vehículo». Sería una dependencia transitiva: si el vehículo cambia de dueño, las facturas antiguas mostrarían datos contradictorios. Ojo: si el negocio exige conservar quién pagó cada factura aunque el coche cambie de dueño, entonces **sí** es un dato propio de la factura. Pregunta al cliente.
> - Borrar `precio_aplicado` por pensar que es redundante con `precio_actual`.

#### Ampliación

Comprueba en tu solución que la descomposición es **sin pérdida**: para cada par de tablas que se combinan, indica el atributo común y de qué tabla es clave. Cuando termines el tema 4, escribe el `JOIN` que reconstruye la hoja original.

---

## Práctica 2.22 · Dependencias, cierres y claves

{{< practica num="2.22" tipo="Guiada" duracion="1 sesión" nivel="2" ra="RA2: f, h" sgbd="Papel" entrega="Hoja de ejercicios" >}}

{{< teoria "2.22" >}}

#### Objetivo

Dominar el cálculo del cierre de atributos para encontrar todas las {{< g "candidata" "claves candidatas" >}} de una relación.

#### Enunciado

Para cada relación, calcula las claves candidatas indicando los cierres que has calculado. Después indica la forma normal más alta que cumple.

| # | Relación | Dependencias |
|---|---|---|
| a | R(A, B, C, D) | A → B, B → C, C → D |
| b | R(A, B, C, D) | AB → C, C → D, D → A |
| c | R(A, B, C, D, E) | A → BC, CD → E, B → D, E → A |
| d | CURSO(cod_curso, aula, hora, profesor) | cod_curso → profesor; aula, hora → cod_curso; profesor, hora → aula |

{{< solucion id="tema2-063" title="Soluciones" />}}
#### Paso a paso: calcular un cierre

Ejemplo: R(A, B, C, D, E) con A → B, B → C, CD → E. Calculamos {A, D}⁺.

{{% steps %}}

1. **Empieza con los atributos de partida:** {A, D}.

2. **Recorre las dependencias una y otra vez** y añade la parte derecha si tienes toda la parte izquierda:

    | Vuelta | Dependencia usada | ¿Tengo la izquierda? | Cierre |
    |:-:|---|:-:|---|
    | 0 | — | — | {A, D} |
    | 1 | A → B | ✓ | {A, B, D} |
    | 1 | B → C | ✓ | {A, B, C, D} |
    | 1 | CD → E | ✓ | {A, B, C, D, E} |
    | 2 | (ninguna añade nada) | — | **{A, B, C, D, E}** |

3. **Si el cierre contiene todos los atributos, es superclave.** {A, D}⁺ los tiene todos.

4. **Comprueba si es mínima** quitando un atributo: {A}⁺ = {A, B, C} (falta D y E) y {D}⁺ = {D}. Ninguna basta sola: **{A, D} es clave candidata**.

5. **Truco para empezar:** los atributos que **nunca** aparecen a la derecha de una dependencia están en todas las claves (aquí, A y D).

{{% /steps %}}


---

## Práctica 2.23 · ¿En qué forma normal está?

{{< practica num="2.23" tipo="Autónoma" duracion="1 sesión" nivel="2" ra="RA2: h" sgbd="Papel" entrega="Tabla de respuestas justificadas" >}}

{{< teoria "2.23" >}}

#### Enunciado

Indica la forma normal más alta de cada relación (la {{< g "pk" "clave primaria" >}} está subrayada) y, si no está en 3FN, normalízala.

1. ALUMNO(<u>nia</u>, nombre, idiomas) donde `idiomas` = «inglés, francés».
2. PRESTAMO(<u>isbn, num_socio, fecha</u>, titulo, nombre_socio, fecha_devolucion).
3. EMPLEADO(<u>id_emp</u>, nombre, cod_postal, poblacion), con `cod_postal → poblacion`.
4. VUELO(<u>num_vuelo, fecha</u>, avion, plazas_avion, piloto), con `avion → plazas_avion`.
5. PRODUCTO(<u>id_producto</u>, nombre, precio, iva), donde todos dependen solo de `id_producto`.
6. NOTA(<u>id_alumno, id_modulo, evaluacion</u>, nota, nombre_modulo).

#### Paso a paso: decidir la forma normal

Sigue este árbol con cada relación. Para en la primera pregunta que conteste «no».

```mermaid
flowchart TD
  A{¿Todos los valores son atómicos?} -->|No| N0[No está en 1FN]
  A -->|Sí| B{¿Algún atributo no clave depende de una parte de una clave?}
  B -->|Sí| N1[1FN]
  B -->|No| C{¿Algún atributo no clave depende de otro no clave?}
  C -->|Sí| N2[2FN]
  C -->|No| D{¿Toda dependencia tiene una superclave a la izquierda?}
  D -->|No| N3[3FN]
  D -->|Sí| N4[FNBC]
```

| Ejemplo | Clave | Dependencia que molesta | Forma normal |
|---|---|---|---|
| R(A, B, C) con AB → C, B → C | AB | B → C (parcial) | 1FN |
| R(A, B, C) con A → B, B → C | A | B → C (transitiva) | 2FN |
| R(A, B, C) con AB → C, C → B | AB y AC | C → B (C no es superclave) | 3FN |
| R(A, B) con A → B | A | ninguna | FNBC |

#### Comprobación

{{% comprobacion %}}
- [ ] La relación 1 no está en 1FN.
- [ ] Las relaciones 2 y 6 están en 1FN (dependencias parciales).
- [ ] Las relaciones 3 y 4 están en 2FN (dependencias transitivas).
- [ ] La relación 5 está en FNBC.

{{% details title="Pista para la relación 4" %}}
La clave es compuesta (num_vuelo, fecha). `avion` depende de toda la clave (el mismo número de vuelo puede usar aviones distintos en días distintos), pero `plazas_avion` depende de `avion`, que no es clave: dependencia transitiva.
{{% /details %}}
{{% /comprobacion %}}

---

## Práctica 2.24 · Reservas de un hotel rural

{{< practica num="2.24" tipo="Autónoma" duracion="2 sesiones" nivel="2" ra="RA2: c, d, f, h" sgbd="Papel o Data Modeler" entrega="Informe de normalización completo" >}}

{{< teoria "2.24" >}}

#### Contexto

Un hotel rural gestiona las reservas con este formulario en papel, que han pasado a una hoja de cálculo:

| cod_reserva | fecha_reserva | dni_cliente | nombre_cliente | email | num_hab | tipo_hab | precio_noche_tipo | fecha_entrada | fecha_salida | extras | importe_extras |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R1 | 01/09 | 33333333P | Elena Sanz | elena@mail.es | 3 | Doble | 85 | 10/10 | 12/10 | Desayuno, Parking | 30 |
| R1 | 01/09 | 33333333P | Elena Sanz | elena@mail.es | 4 | Doble | 85 | 10/10 | 12/10 | Desayuno | 20 |
| R2 | 05/09 | 44444444A | Iván Mora | ivan@mail.es | 1 | Suite | 140 | 15/10 | 16/10 | | 0 |

Una reserva puede incluir varias habitaciones, cada una con sus propios extras. El precio por noche depende del tipo de habitación. Cada extra tiene un precio por noche fijo.

#### Enunciado

1. Lista las {{< g "anomalia" "anomalías" >}} que observas.
2. Escribe las {{< g "dependencia" "dependencias funcionales" >}} y justifica las que no sean evidentes.
3. Determina la {{< g "candidata" "clave candidata" >}}.
4. Normaliza hasta 3FN mostrando el resultado de cada forma normal.
5. Decide qué hacer con `importe_extras`: ¿es un atributo derivado? ¿Debe guardarse?
6. Escribe al menos dos restricciones que no queden recogidas (por ejemplo, que una habitación no tenga dos reservas solapadas).

#### Paso a paso: plantilla del informe

Usa estas tablas en tu informe del hotel rural. Están rellenas con el ejemplo de la papelería de la práctica 2.21.

{{% steps %}}

1. **Tabla de dependencias:**

    | # | Dependencia | Regla del negocio que la justifica |
    |:-:|---|---|
    | 1 | cod_cliente → nombre_cliente | Cada cliente tiene un nombre |

2. **Tabla de pasos:**

    | Paso | Problema encontrado | Tablas resultantes |
    |---|---|---|
    | 1FN | — | — |
    | 2FN | descripcion depende solo de cod_prod | PRODUCTO, LINEA |
    | 3FN | nombre_cliente depende de cod_cliente | CLIENTE |

3. **Comprobación de que no se pierde información:** cada tabla nueva comparte una columna con otra y esa columna es clave en una de las dos.

4. **Esquema final** con claves primarias y ajenas, y un diagrama:

    ```mermaid
    flowchart LR
      T[Tabla original] -->|2FN| A[3 tablas] -->|3FN| B[4 tablas]
    ```

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] `extras` se trata como multivaluado en 1FN y termina en una tabla con su propia clave.
- [ ] El precio por noche se asocia al **tipo** de habitación, no a la reserva.
- [ ] El esquema final tiene entre 6 y 8 tablas, y todas están en 3FN.
{{% /comprobacion %}}

---

## Práctica 2.25 · FNBC y dependencias perdidas

{{< practica num="2.25" tipo="Reto" duracion="1 sesión" nivel="3" ra="RA2: h, i" sgbd="Papel" entrega="Análisis razonado" >}}

{{< teoria "2.25" >}}

#### Contexto

En una autoescuela, cada **profesor** da clase en **una sola** sede. Un alumno, en cada sede a la que acude, tiene asignado **un único** profesor.

CLASE(alumno, sede, profesor) con `alumno, sede → profesor` y `profesor → sede`.

#### Enunciado

1. Calcula las {{< g "candidata" "claves candidatas" >}}.
2. Demuestra que la relación está en 3FN pero no en FNBC.
3. Descomponla en FNBC y comprueba que la descomposición es sin pérdida.
4. ¿Qué dependencia se pierde? Escribe un ejemplo de datos que la incumpla y que las nuevas tablas aceptarían.
5. Recomienda una solución para la autoescuela y explica cómo garantizarías la regla perdida (adelanta lo que harías en el tema 5).

{{% details title="Pista" %}}
Las claves son (alumno, sede) y (alumno, profesor). La descomposición en FNBC es PROFESOR_SEDE(<u>profesor</u>, sede) y ALUMNO_PROFESOR(<u>alumno, profesor</u>). Prueba a asignar al mismo alumno dos profesores de la misma sede.
{{% /details %}}
#### Paso a paso: el ejemplo clásico de FNBC

CLASE(alumno, asignatura, profesor) con dos reglas: cada profesor da **una** asignatura (profesor → asignatura) y un alumno tiene **un** profesor por asignatura (alumno, asignatura → profesor).

{{% steps %}}

1. **Busca las claves:** (alumno, asignatura) y (alumno, profesor).

2. **Comprueba 3FN:** asignatura es **parte de una clave**, así que profesor → asignatura no rompe la 3FN. ✓ Está en 3FN.

3. **Comprueba FNBC:** profesor **no** es superclave y determina algo. ✗ No está en FNBC.

    | alumno | asignatura | profesor |
    |---|---|---|
    | Ana | BD | Pérez |
    | Luis | BD | Pérez |
    | Ana | SO | Gil |

    «Pérez da BD» se repite en dos filas.

4. **Descompón:** IMPARTE(<u>profesor</u>, asignatura) y CLASE(<u>alumno, *profesor*</u>).

5. **Mira qué se pierde:** la regla «un alumno tiene un solo profesor por asignatura» ya no está dentro de una sola tabla. Hay que comprobarla con una consulta o documentarla.

    | Opción | Redundancia | Regla garantizada por la clave |
    |---|:-:|:-:|
    | Quedarse en 3FN | Sí | Sí |
    | Pasar a FNBC | No | No |

{{% /steps %}}


---

## Práctica 2.26 · ¿Normalizar o desnormalizar?

{{< practica num="2.26" tipo="Reto" duracion="1 sesión" nivel="3" ra="RA2: h" sgbd="Documento" entrega="Informe de decisión (1 página por caso)" >}}

{{< teoria "2.26" >}}

#### Enunciado

Para cada propuesta de un compañero, decide si la aceptas, la rechazas o la aceptas con condiciones. Justifica la decisión con argumentos de integridad, rendimiento y mantenimiento.

1. «Guardemos el `nombre_ciclo` en cada fila de MATRICULA para que los informes de secretaría no necesiten tres JOIN».
2. «Añadamos `num_alumnos` a la tabla GRUPO, porque el panel de jefatura lo consulta cada vez que se abre».
3. «En la tabla de pedidos de la tienda online guardemos la dirección de envío completa, aunque ya esté en CLIENTE».
4. «Para el cuadro de mando de la dirección, creemos una tabla con una fila por ciclo, curso y año con la nota media y el número de aprobados, que se recalcula cada noche».

#### Paso a paso: decidir con números

{{% steps %}}

1. **Escribe la consulta que más se repite** y cuenta cuántos JOIN necesita. Ejemplo: «listado de pedidos con el nombre del cliente», 5000 veces al día, 1 JOIN.

2. **Escribe cuántas veces cambia el dato** que copiarías. Ejemplo: el nombre del cliente cambia 2 veces al año.

3. **Compara en una tabla:**

    | | Normalizado | Desnormalizado (nombre copiado en PEDIDO) |
    |---|---|---|
    | JOIN en la consulta | 1 | 0 |
    | Filas que hay que cambiar si cambia el nombre | 1 | Todos los pedidos del cliente |
    | Riesgo de datos distintos | No | Sí |

    {{< grafico tipo="barras" titulo="Lecturas frente a cambios en un año (ejemplo)" datos="Lecturas del listado=1825000;Cambios de nombre=2" unidad="operaciones" log="true" nota="Muchas lecturas y casi ningún cambio: aquí la desnormalización podría compensar." >}}

4. **Decide y escribe cómo evitarás el riesgo** (por ejemplo, un guion que actualice las copias).

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] El caso 3 se identifica como un dato **histórico** (la dirección puede cambiar después del pedido).
- [ ] El caso 4 se relaciona con los sistemas OLAP del tema 1.
- [ ] Cuando aceptas una redundancia, explicas **cómo** se mantiene sincronizada.
{{% /comprobacion %}}

---

## Proyecto EduGest · Tema 2: informe de normalización

{{< practica num="EduGest-2" tipo="Proyecto" duracion="Trabajo transversal (1 semana)" nivel="2" ra="RA2: c, d, f, h, i" sgbd="Documento Markdown" entrega="edugest/docs/04-normalizacion.md" >}}

#### Enunciado

1. **Migración de la hoja heredada.** Normaliza la hoja MATRICULA_HOJA de la [teoría](/tema2-diseno-logico/normalizacion-teoria#1-por-qué-normalizar-las-anomalías) añadiéndole estas columnas: `email_tutor`, `departamento_tutor`, `faltas_totales`. Indica cómo encaja el resultado en tu modelo de EduGest.
2. **Verificación de tu esquema.** Para cada tabla de tu modelo relacional (EduGest-2), escribe sus {{< g "dependencia" "dependencias funcionales" >}} y justifica que está en 3FN (o en FNBC).
3. **Comparación con la solución de referencia.** Ya puedes consultar el [modelo de referencia](/guia/proyecto-edugest#3-modelo-de-referencia). Escribe una tabla con las diferencias y, para cada una, si tu decisión era también válida o si la corriges.
4. **Catálogo de restricciones actualizado** con las que hayan aparecido al normalizar.

#### Paso a paso: cómo revisar EduGest

{{% steps %}}

1. **Toma tu esquema relacional** y revisa las tablas una a una.
2. **Para cada tabla escribe sus dependencias** y su clave en una fila:

    | Tabla | Clave | Dependencias | Forma normal |
    |---|---|---|---|
    | ALUMNO | id_alumno | id_alumno → nia, nombre, cod_grupo | FNBC |

3. **Usa el árbol de la práctica 2.23** para decidir la forma normal.
4. **Si alguna no está en 3FN, descomponla** y anota el cambio en el informe.
5. **Si decides dejar algo desnormalizado**, justifícalo con números como en la práctica 2.26.

{{% /steps %}}

#### Comprobación

{{% comprobacion %}}
- [ ] `faltas_totales` se identifica como un atributo **derivado** y se justifica si se guarda o se calcula.
- [ ] Ninguna tabla del esquema final tiene dependencias parciales ni transitivas.
- [ ] Las diferencias con la referencia están argumentadas, no solo listadas.

> [!TIP]
> A partir del tema 3 todo el grupo trabajará con el esquema de referencia para que los resultados de las consultas coincidan. Si tu diseño era distinto pero correcto, menciónalo en tu documentación: esa capacidad de justificar alternativas es exactamente lo que evalúa RA6.
{{% /comprobacion %}}
