---
titulo: "Algoritmos voraces"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos voraces

*Dar el vuelto con la moneda más grande, preparar primero el lote que vence antes, unir los dos símbolos más raros: un algoritmo voraz elige lo mejor del momento y no se arrepiente nunca. A veces eso basta para llegar al óptimo y a veces es un desastre. Este capítulo enseña a distinguir los dos casos con los turnos del andén de la tienda, los códigos de Huffman y dos maneras de demostrar que la elección local no pierde nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html.

El material de Computación está en proceso de curado: puede tener errores.

## La idea voraz y cuándo falla: el cambio de monedas con monedas raras

Tienda Ejemplo cobra en dólares, y la caja de retiro de su depósito en Puerto tiene monedas de 25, 10, 5 y 1 centavo. Para dar 67 centavos de vuelto, quien atiende toma la moneda más grande que no se pasa del monto, la entrega y repite con lo que falta. 25, otra de 25, 10, 5, 1 y 1: seis monedas, y no hay forma de hacerlo con menos.

> **Imagínalo así.** Piensa en alguien que sube una montaña con niebla y solo ve un metro a su alrededor. Su regla: dar siempre el paso que más sube. Si la montaña tiene una sola cima, llega a ella sin mapa. Si tiene varias, puede quedarse en una loma baja, convencido de que está arriba, porque desde ahí todos los pasos bajan. Un algoritmo voraz camina así: cada decisión es la mejor que se ve en ese momento, y nunca se deshace.

Un **algoritmo voraz** (*greedy algorithm*), también llamado goloso, construye la solución por pasos: en cada uno toma la opción que parece mejor según una regla local, sin mirar las consecuencias y sin volver atrás. La **programación dinámica** (*dynamic programming*) del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html), que guarda la respuesta de cada subproblema para no calcularla dos veces, resuelve todos los subproblemas antes de decidir; el voraz decide primero y resuelve después el único subproblema que queda.

Eso lo hace rápido, pero no siempre acierta. Si se acaban las monedas de 5 y la caja queda con 25, 10 y 1, la regla da 30 centavos con 25 y cinco de 1: seis monedas, cuando tres de 10 bastaban. Con monedas de 1, 3 y 4, da 6 como 4 + 1 + 1 en lugar de 3 + 3. Y con las fichas de recarga del metro de Ciudad Ejemplo, de 3 y 5 créditos, ni siquiera puede pagar 9: toma una de 5 y quedan 4, imposibles de formar, cuando tres fichas de 3 lo pagan.

*Diagrama: **La misma regla con tres juegos de monedas.** Cada recuadro aplica «la moneda más grande que quepa». Arriba, con 25, 10, 5 y 1, da 67 centavos en 6 monedas, lo mejor posible (verde). En el medio, sin la de 5, da 30 con 25 y cinco de 1 (rojo), cuando tres de 10 bastaban. Abajo, con fichas de 3 y 5, toma 5 para pagar 9 y se queda con 4 sin salida.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-1))

Un sistema de monedas en el que el voraz siempre usa el menor número de monedas se llama **canónico** (*canonical coin system*). El de 25, 10, 5 y 1 lo es. Con monedas cualesquiera, el cambio se resuelve con programación dinámica en tiempo $O(nk)$ para un monto $n$ y $k$ tipos de moneda, y la práctica la usa para cazar los montos donde el voraz falla.

Un voraz es correcto cuando se cumplen dos cosas:

- **la propiedad de la elección voraz** (*greedy-choice property*): existe una solución óptima que empieza con la elección de la regla;
- **la subestructura óptima** (*optimal substructure*), la del capítulo 12: lo que queda es un subproblema del mismo tipo, y su solución óptima, junto con la elección, es óptima para el problema completo.

La segunda suele ser fácil; demostrar la primera es el trabajo de las secciones siguientes.

## Selección de actividades: los turnos del almacén

El depósito de la tienda en Puerto tiene un solo andén de carga. Los camiones de reparto y los proveedores piden turnos para usarlo, cada uno con hora de inicio y de fin, y dos turnos que se superponen no caben. El área de reparto quiere aceptar **la mayor cantidad posible**. Un día cualquiera llegan 14 solicitudes, entre las 8:00 y las 20:00.

Es el problema de **selección de actividades** (*activity selection*), o planificación de intervalos (*interval scheduling*). Cada actividad $i$ es un intervalo semiabierto $[s_i, f_i)$, y dos actividades son **compatibles** si sus intervalos no se cortan. Se busca un conjunto de actividades compatibles de tamaño máximo. Probar los $2^{14} = 16.384$ subconjuntos es exponencial: hace falta una regla.

Una regla voraz elige una actividad, descarta las que chocan con ella y repite. Cuatro criterios razonables:

1. **Empieza antes**, para no dejar el andén vacío.
2. **Dura menos**, para ocuparlo lo menos posible.
3. **Menos choques** con las que quedan, para descartar poco.
4. **Termina antes**, para liberarlo cuanto antes.

Con las 14 solicitudes, «empieza antes» acepta 4 turnos, «dura menos» 6, y «menos choques» y «termina antes» 7, el máximo. Pero acertar un día no prueba nada: las tres primeras tienen contraejemplos pequeños.

*Diagrama: **Tres reglas voraces y su contraejemplo.** Cada recuadro es un juego de turnos sobre una línea de tiempo. Las barras rojas son las que elige la regla del recuadro; las verdes, las que elige «termina antes»; las de fondo rojo y borde verde, las que eligen las dos. «Empieza antes» toma el turno largo y logra 1 cuando caben 3. «Dura menos» toma el turno corto del medio, que choca con los otros dos, y logra 1 cuando caben 2. «Menos choques» empieza por un turno que no está en ninguna solución óptima y logra 3 cuando caben 4.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-2))

La cuarta regla no tiene contraejemplo, y la sección siguiente lo demuestra. El algoritmo ordena por hora de fin y recorre la lista una vez, aceptando cada actividad que empieza después de que terminó la última aceptada:

```
def seleccionar(actividades):
    """actividades: lista de (inicio, fin). Devuelve un subconjunto compatible de tamaño máximo."""
    elegidas, libre_desde = [], float("-inf")
    for s, f in sorted(actividades, key=lambda a: a[1]):    # por hora de fin
        if s >= libre_desde:
            elegidas.append((s, f))
            libre_desde = f
    return elegidas
```

Ordenar cuesta $O(n \log n)$ y el recorrido, $O(n)$: basta comparar con la última aceptada. Con las 14 solicitudes, el andén queda con los turnos de 8:30 a 10:00, 10:00 a 11:30, 12:00 a 13:00, 13:30 a 14:30, 14:30 a 15:30, 15:30 a 17:30 y 18:00 a 19:30.

> **Laboratorio interactivo: Selección de actividades: arrastra intervalos y compara cuatro reglas voraces; solo una siempre gana**
>
> Elige una regla y pulsa «Un paso» para verla aceptar un turno (verde) y descartar los que chocan con él (gris); la tabla dice cuántos turnos logra cada regla y cuál es el óptimo. Carga los tres contraejemplos del selector. Después arrastra las barras para armar tu propio día: ¿puedes hacer perder a «termina antes»?
>
> Arrastra una barra para moverla; arrastra su borde derecho para alargarla o acortarla. Cada cuadro es media hora.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-lab-1

## Demostrar un algoritmo voraz: el argumento de intercambio y el de mantenerse adelante

Hay dos maneras clásicas de demostrar que un voraz es óptimo, comparándolo con una solución óptima cualquiera:

- **Mantenerse adelante** (*greedy stays ahead*): paso a paso, el voraz va al menos tan bien como la óptima según alguna medida, así que al final no puede quedar atrás.
- **El argumento de intercambio** (*exchange argument*): se cambia una pieza de la óptima por la elección voraz sin empeorarla, y repitiendo, la óptima se transforma en la voraz.

Ordena las actividades por fin, de modo que $f_1 \le f_2 \le \dots \le f_n$, y sea $G = \{g_1, \dots, g_k\}$ lo que elige el voraz, en el orden en que lo elige.

**Lema 11.1** (el voraz se mantiene adelante). Sea $O = \{o_1, \dots, o_m\}$ cualquier conjunto de actividades compatibles, ordenado por fin. Para todo $r \le \min(k, m)$, la $r$-ésima actividad voraz termina antes o a la vez que la $r$-ésima de $O$: $f(g_r) \le f(o_r)$.

**Demostración · [Lema 11.1](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-adelante).** Por inducción en $r$. Para $r = 1$, el voraz elige la actividad que termina antes de todas, así que $f(g_1) \le f(o_1)$.

Sea $r > 1$ y supón que $f(g_{r-1}) \le f(o_{r-1})$. Como las actividades de $O$ son compatibles, $o_r$ empieza después de que termina $o_{r-1}$: $s(o_r) \ge f(o_{r-1}) \ge f(g_{r-1})$. Entonces $o_r$ es compatible con todo lo que el voraz eligió hasta $g_{r-1}$, y estaba disponible cuando el voraz eligió su $r$-ésima actividad. El voraz tomó la disponible que termina antes, así que $f(g_r) \le f(o_r)$.

∎

**Teorema 11.2** («termina antes» es óptima). El conjunto que elige la regla «termina antes» tiene el mayor tamaño posible entre todos los conjuntos de actividades compatibles.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-actividades).** **Mantenerse adelante.** Sea $O$ un conjunto óptimo, de tamaño $m$, y supón que el voraz eligió menos: $k < m$. Por el lema, $f(g_k) \le f(o_k)$, y como $o_{k+1}$ empieza después de que termina $o_k$, también empieza después de que termina $g_k$. Entonces, cuando el voraz eligió $g_k$, la actividad $o_{k+1}$ seguía disponible, y el voraz no se habría detenido ahí. Contradicción: $k = m$.

**Intercambio.** Sea $a_1$ la actividad que termina antes de todas. Hay una solución óptima que la contiene: si $O$ es óptima y no contiene a $a_1$, sea $o_1$ su primera actividad. Como $f(a_1) \le f(o_1) \le s(o_2)$, el conjunto $O' = (O \setminus \{o_1\}) \cup \{a_1\}$ sigue siendo compatible y tiene el mismo tamaño: también es óptimo. Esa es la propiedad de la elección voraz. Las actividades de $O'$ distintas de $a_1$ son una solución del subproblema que queda, el de las actividades que empiezan después de $f(a_1)$, y tienen que ser óptimas allí: si hubiera una solución mejor del subproblema, junto con $a_1$ mejoraría a $O'$. Es la subestructura óptima. El voraz hace exactamente eso: toma $a_1$ y resuelve el subproblema con la misma regla. Por inducción en el número de actividades, su resultado es óptimo.

∎

*Diagrama: **Las dos demostraciones, en una línea de tiempo.** Arriba, mantenerse adelante: la fila verde es la solución voraz G y la gris, una óptima O. Las líneas punteadas comparan los finales: g₁ termina antes que o₁, g₂ antes que o₂, y así, de modo que la siguiente actividad de O siempre le queda libre al voraz. Abajo, el intercambio: en O se cambia o₁ (rojo) por a₁, la que termina antes de todas (verde), que no choca con o₂; la solución nueva O′ tiene el mismo tamaño.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-3))

La receta sirve para cualquier voraz: tomar una óptima, encontrar su primera diferencia con la voraz, mostrar que esa pieza se cambia sin empeorar y concluir por inducción. Las reglas que fallan fallan en el cambio: con «dura menos», la actividad más corta puede romper dos de la óptima a la vez. Si la demostración no sale, el contraejemplo suele estar ahí.

## Planificar tareas con plazos y minimizar el retraso

El depósito tiene un solo equipo que arma los pedidos de cada ruta, un lote a la vez. Hoy hay cinco lotes, cada uno con su duración y su **plazo** (*deadline*), la hora en que sale el camión de esa ruta:

| Lote | A | B | C | D | E |
|---|---|---|---|---|---|
| Duración | 4 h | 1 h | 2 h | 1 h | 2 h |
| Plazo | 12:00 | 10:00 | 16:00 | 13:00 | 18:00 |

El trabajo suma 10 horas, de 8:00 a 18:00; solo se decide el orden. Si el lote $j$ termina a la hora $f_j$ y su plazo es $d_j$, su **retraso** (*lateness*) es $\max(0, f_j - d_j)$, y el área de reparto quiere **minimizar el mayor retraso** (*maximum lateness*). Tres reglas voraces razonables:

- **Más corto primero** (*shortest processing time*): B, D, C, E, A. El lote A, con plazo a las 12:00, termina a las 18:00: **6 horas** de retraso.
- **Menos holgura**, el menor margen entre duración y plazo: A tiene holgura 0 y va primero, y B termina a las 13:00 con plazo a las 10:00: **3 horas**.
- **Plazo más cercano primero** (*earliest deadline first*, EDF), sin mirar las duraciones: B, A, D, C, E, con un peor retraso de **1 hora**. Ningún orden de los 120 posibles lo mejora.

*Diagrama: **Cinco lotes en tres órdenes.** Arriba, los lotes con su duración y su plazo. Abajo, tres diagramas de Gantt de 8:00 a 18:00, uno por regla: cada bloque es un lote, verde si termina a tiempo y rojo si termina tarde, y la línea con ▲ marca su plazo. Plazo más cercano: peor retraso de 1 hora. Más corto primero: A queda al final, 6 horas tarde. Menor holgura: A va primero y empuja a B 3 horas más allá de su plazo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-4))

Sorprende que la regla correcta ignore las duraciones. La propuso James R. Jackson en 1955 para las líneas de producción, y se la conoce como **regla de Jackson** o EDD (*earliest due date*). Su demostración es un intercambio con una pieza nueva: dos lotes $i$ y $j$ están **invertidos** si $d_i < d_j$ y aun así $j$ va antes que $i$ en el orden.

**Teorema 11.3** (el plazo más cercano primero minimiza el mayor retraso). Ordenar las tareas por plazo, sin tiempos muertos entre ellas, da el menor retraso máximo posible.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-edf).** **Idea:** se arreglan las inversiones de una solución óptima de a una, sin empeorarla, hasta llegar a la del voraz.

Hay una solución óptima sin tiempos muertos: correr las tareas hacia la izquierda no retrasa ninguna. Y todos los órdenes sin tiempos muertos ni inversiones tienen el mismo retraso máximo: solo difieren en el orden de tareas con el mismo plazo, que van seguidas, y la última de ellas termina a la misma hora.

Sea $O$ una solución óptima sin tiempos muertos. Si tiene alguna inversión, tiene una entre dos tareas **seguidas**: recorriendo $O$ de izquierda a derecha, en algún punto el plazo tiene que bajar. Sean $j$ e $i$ esas dos tareas, con $j$ justo antes de $i$ y $d_i < d_j$, e intercámbialas. Las demás tareas no se mueven. La tarea $i$ termina más temprano que antes, así que su retraso no sube. La tarea $j$ termina ahora a la hora $f$ en que antes terminaba $i$, y su retraso nuevo es $\max(0, f - d_j) \le \max(0, f - d_i)$, que era el retraso de $i$ en $O$. Ninguna tarea quedó con un retraso mayor que el máximo de $O$, así que el orden nuevo también es óptimo, y tiene una inversión menos. Repitiendo, se llega a un orden óptimo sin inversiones, cuyo retraso máximo es el del voraz.

∎

El costo es el de ordenar: $\Theta(n \log n)$. Las reglas que fallaron optimizan otra cosa: «más corto primero» minimiza la **suma** de las horas de término (la regla de Wayne Smith, 1956): 23 horas con los cinco lotes, contra 30 del orden por plazo. Si cambia el objetivo, cambia la regla correcta.

C. L. Liu y James Layland demostraron en 1973 que, con tareas periódicas interrumpibles, EDF cumple todos los plazos mientras la carga del procesador no pase del 100 %, y Linux usa EDF en su política `SCHED_DEADLINE` desde 2014. Los planificadores por dentro están en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

### Práctica (en la terminal): El vuelto, los turnos del andén y los lotes con plazo, en Python

Vas a comparar cada regla voraz con la respuesta exacta: programación dinámica para el vuelto, fuerza bruta para los turnos y las 120 permutaciones para los lotes. Solo usa la biblioteca estándar. Entra a la carpeta del curso y activa el entorno (si no la tienes, estos comandos la crean, como en el [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html)):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\algoritmos
cd $HOME\algoritmos
python -m venv .venv
.venv\Scripts\activate

# macOS y Linux
mkdir -p ~/algoritmos
cd ~/algoritmos
python3 -m venv .venv
source .venv/bin/activate
```

1. Guarda este programa como `voraces.py`:

```
"""Algoritmos voraces: el vuelto, los turnos del andén y los lotes con plazo.

Compara cada regla voraz con la respuesta exacta, calculada a la fuerza o con programación dinámica.
Uso: python voraces.py
"""
from itertools import combinations, permutations

def vuelto_voraz(monedas, x):
    """Siempre la moneda más grande que cabe. Devuelve la lista de monedas, o None si se atasca."""
    usadas = []
    for m in sorted(monedas, reverse=True):
        while x >= m:
            usadas.append(m)
            x -= m
    return usadas if x == 0 else None

def vuelto_optimo(monedas, x):
    """El menor número de monedas, con programación dinámica (capítulo 12)."""
    mejor = [[]] + [None] * x
    for v in range(1, x + 1):
        for m in monedas:
            r = mejor[v - m] if m <= v else None
            if r is not None and (mejor[v] is None or len(r) + 1 < len(mejor[v])):
                mejor[v] = r + [m]
    return mejor[x]

print("EL VUELTO")
for monedas in [(1, 5, 10, 25), (1, 10, 25), (1, 3, 4), (3, 5)]:
    fallas = []
    for x in range(1, 100):
        v, o = vuelto_voraz(monedas, x), vuelto_optimo(monedas, x)
        if o is not None and (v is None or len(v) > len(o)):
            fallas.append(x)
    primero = fallas[0] if fallas else "-"
    print(f"  monedas {monedas}: el voraz falla en {len(fallas)} montos de 1 a 99; el primero es {primero}")
print("  30 sin la moneda de 5:", vuelto_voraz((1, 10, 25), 30), "contra", vuelto_optimo((1, 10, 25), 30))

# Las 14 solicitudes de turno del andén de carga: (inicio, fin) en medias horas desde las 8:00.
TURNOS = [(0, 9), (1, 4), (3, 6), (4, 7), (6, 9), (8, 10), (9, 14), (11, 13),
          (12, 17), (13, 15), (15, 19), (18, 21), (16, 24), (20, 23)]

def hora(u):
    return f"{8 + u // 2}:{30 * (u % 2):02d}"

def choca(a, b):
    return a[0] < b[1] and b[0] < a[1]

REGLAS = {
    "empieza antes": lambda t, quedan: t[0],
    "dura menos": lambda t, quedan: t[1] - t[0],
    "menos choques": lambda t, quedan: sum(choca(t, o) for o in quedan if o != t),
    "termina antes": lambda t, quedan: t[1],
}

def seleccionar(turnos, regla):
    quedan, elegidos = list(turnos), []
    while quedan:
        mejor = min(quedan, key=lambda t: (regla(t, quedan), t[0]))
        elegidos.append(mejor)
        quedan = [t for t in quedan if t != mejor and not choca(t, mejor)]
    return elegidos

def optimo_a_la_fuerza(turnos):
    for k in range(len(turnos), 0, -1):
        for grupo in combinations(turnos, k):
            if all(not choca(a, b) for a, b in combinations(grupo, 2)):
                return list(grupo)
    return []

print("\nLOS TURNOS DEL ANDÉN")
print("  óptimo a la fuerza:", len(optimo_a_la_fuerza(TURNOS)), "turnos")
for nombre, regla in REGLAS.items():
    elegidos = seleccionar(TURNOS, regla)
    print(f"  {nombre:14} {len(elegidos)} turnos:", ", ".join(hora(a) + "-" + hora(b) for a, b in sorted(elegidos)))

# Los cinco lotes del día: duración y plazo, en horas desde las 8:00.
LOTES = {"A": (4, 4), "B": (1, 2), "C": (2, 8), "D": (1, 5), "E": (2, 10)}

def mayor_retraso(orden):
    t, peor = 0, 0
    for lote in orden:
        duracion, plazo = LOTES[lote]
        t += duracion
        peor = max(peor, t - plazo)
    return peor

print("\nLOS LOTES CON PLAZO")
ordenes = {
    "plazo más cercano": sorted(LOTES, key=lambda k: LOTES[k][1]),
    "más corto primero": sorted(LOTES, key=lambda k: LOTES[k]),
    "menos holgura": sorted(LOTES, key=lambda k: LOTES[k][1] - LOTES[k][0]),
}
for nombre, orden in ordenes.items():
    print(f"  {nombre:18} {''.join(orden)}: mayor retraso {mayor_retraso(orden)} h")
mejor = min(permutations(LOTES), key=mayor_retraso)
print(f"  óptimo entre las 120 permutaciones: {mayor_retraso(mejor)} h")
```

2. Córrelo:

```
# Windows
python voraces.py

# macOS y Linux
python3 voraces.py
```

3. Agrega a la lista del primer ciclo el sistema `(1, 7, 10)`, vuelve a correrlo y busca su primer contraejemplo.

**Qué observar:** con 25, 10, 5 y 1 el voraz no falla en ningún monto de 1 a 99; sin la moneda de 5 falla en 30 montos, desde el 30, y con fichas de 3 y 5 en 56, casi siempre porque se atasca. En el andén, la fuerza bruta confirma los 7 turnos que «termina antes» encuentra en una pasada. En los lotes, el plazo más cercano empata con lo mejor de las 120 permutaciones: 1 hora. Con `(1, 7, 10)` el voraz falla por primera vez en 14: 10 + 1 + 1 + 1 + 1 contra 7 + 7.

## Códigos de Huffman como algoritmo voraz

La tienda registra cada visita a su web en un archivo de eventos, con la categoría visitada. Con seis categorías, un **código de largo fijo** (*fixed-length code*) necesita 3 bits por evento. Pero por cada 100 eventos, 45 son de Electrónica, 16 de Juguetes, 13 de Hogar, 12 de Cocina, 9 de Deportes y 5 de Papelería. ¿No convendría darle a Electrónica un código más corto, aunque Papelería reciba uno más largo?

> **Imagínalo así.** El código Morse ya lo hace: la E, la letra más frecuente del inglés, es un solo punto, y la Q, que es rara, es raya-raya-punto-raya. El código de Huffman hace lo mismo, pero con una garantía: los largos que elige son los mejores posibles.

Con largos variables hay que saber dónde termina cada código. Para eso se usa un **código de prefijo** (*prefix code*): ningún código es el comienzo de otro, así que al leer de izquierda a derecha, en cuanto los bits forman un código, ese es el símbolo. Un código de prefijo es un árbol binario: cada símbolo es una hoja y su código es el camino desde la raíz, 0 a la izquierda y 1 a la derecha, de largo igual a la profundidad $d(c)$ de la hoja. Si $f(c)$ es la frecuencia del símbolo $c$, el total de bits del árbol $T$ es

$$
B(T) = \sum_{c} f(c)\, d(c).
$$

En 1951, David Huffman, estudiante de posgrado en el MIT (*Massachusetts Institute of Technology*, Instituto Tecnológico de Massachusetts), eligió en el curso de Robert Fano un trabajo en lugar del examen final: encontrar el código de prefijo de costo mínimo. El método de Fano y Claude Shannon, de arriba hacia abajo, no siempre era óptimo. Huffman construyó el árbol de abajo hacia arriba y lo publicó en 1952. Es un voraz:

1. Cada símbolo empieza como un árbol de una sola hoja, con su frecuencia como peso.
2. Mientras quede más de un árbol, sacar los **dos más livianos** y unirlos bajo una raíz nueva cuyo peso es la suma.
3. El árbol que queda es el código.

Con un **montículo** (*heap*, la cola de prioridad del [capítulo 7](https://aaramirez.github.io/algoritmos/07-monticulos.html), que entrega siempre el elemento menor), cada paso saca dos árboles e inserta uno en $O(\log n)$, y hay $n - 1$ uniones: $O(n \log n)$ en total.

```
import heapq

def huffman(frecuencias):
    """frecuencias: {símbolo: veces}. Devuelve {símbolo: código}."""
    monticulo = [(f, i, s) for i, (s, f) in enumerate(frecuencias.items())]
    heapq.heapify(monticulo)
    n = len(monticulo)
    while len(monticulo) > 1:
        f1, _, a = heapq.heappop(monticulo)           # los dos más livianos
        f2, _, b = heapq.heappop(monticulo)
        heapq.heappush(monticulo, (f1 + f2, n, (a, b)))
        n += 1                                         # n desempata: nunca se comparan árboles
    codigos = {}
    def recorrer(arbol, prefijo):
        if isinstance(arbol, tuple):
            recorrer(arbol[0], prefijo + "0")
            recorrer(arbol[1], prefijo + "1")
        else:
            codigos[arbol] = prefijo or "0"
    recorrer(monticulo[0][2], "")
    return codigos
```

Con las categorías, las uniones son 5 con 9, 12 con 13, 14 con 16, 25 con 30 y 45 con 55. Electrónica recibe el código `0`; Cocina, Hogar y Juguetes, 3 bits, y Deportes y Papelería, 4. El costo es $45 \cdot 1 + (16 + 13 + 12) \cdot 3 + (9 + 5) \cdot 4 = 224$ bits por cada 100 eventos, contra 300 del código fijo: un 25 % menos.

*Diagrama: **El árbol de Huffman de las seis categorías.** Las hojas verdes llevan la categoría, su frecuencia por cada 100 eventos y su código. Los círculos azules son las raíces que se fueron creando, con su peso, y el número del círculo pequeño, de ① a ⑤, dice en qué orden se unieron, el de la lista de arriba. Cada rama izquierda es un 0 y cada derecha, un 1. A la derecha, la cuenta: 224 bits contra 300 del código fijo, y la **entropía** (*entropy*), el mínimo teórico de bits que permiten esas frecuencias, unos 222.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-5))

¿Por qué los dos más livianos? Hay un lema para cada propiedad de un voraz correcto. Se puede suponer que el árbol es **lleno** (*full binary tree*): todo nodo interno tiene dos hijos, porque si uno tuviera un solo hijo, subirlo acortaría códigos.

**Lema 11.4** (elección voraz de Huffman). Sean $x$ e $y$ los dos símbolos de menor frecuencia. Hay un árbol óptimo en el que $x$ e $y$ son hermanos y están a la mayor profundidad.

**Demostración · [Lema 11.4](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman-eleccion).** Sea $T$ un árbol óptimo y sean $a$ y $b$ dos hojas hermanas a la mayor profundidad de $T$ (existen porque $T$ es lleno), con $f(a) \le f(b)$. Como $x$ e $y$ son los menos frecuentes, $f(x) \le f(a)$ y $f(y) \le f(b)$. Intercambia en $T$ las hojas $x$ y $a$. El costo cambia en

$$
f(x)\,d(a) + f(a)\,d(x) - f(x)\,d(x) - f(a)\,d(a) = -\big(f(a) - f(x)\big)\big(d(a) - d(x)\big) \le 0,
$$

porque los dos factores son mayores o iguales a cero: $a$ es más frecuente que $x$ y está más abajo. Intercambiar después $y$ con $b$ tampoco sube el costo, por la misma cuenta. El árbol que resulta cuesta a lo sumo lo que $T$, así que es óptimo, y tiene a $x$ e $y$ como hermanos en el nivel más profundo. (Si $x$ o $y$ ya ocupaban el lugar de $a$ o $b$, el intercambio correspondiente no hace nada.)

∎

**Lema 11.5** (subestructura óptima de Huffman). Sea $C'$ el alfabeto que resulta de quitar $x$ e $y$ y agregar un símbolo nuevo $z$ con $f(z) = f(x) + f(y)$. Si $T'$ es un árbol óptimo para $C'$, el árbol $T$ que se obtiene al colgar $x$ e $y$ de la hoja $z$ es óptimo para el alfabeto original.

**Demostración · [Lema 11.5](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman-sub).** En $T$, $x$ e $y$ están un nivel más abajo que $z$ en $T'$, así que $B(T) = B(T') + f(x) + f(y)$. Supón que hay un árbol $T_2$ para el alfabeto original con $B(T_2) < B(T)$. Por el lema anterior, se puede suponer que en $T_2$ los símbolos $x$ e $y$ son hermanos. Si se reemplazan por una sola hoja $z$, sale un árbol $T_2'$ para $C'$ con $B(T_2') = B(T_2) - f(x) - f(y) < B(T) - f(x) - f(y) = B(T')$, lo que contradice que $T'$ fuera óptimo.

∎

**Teorema 11.6** (Huffman es óptimo). El algoritmo de Huffman produce un código de prefijo de costo mínimo.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman).** Por inducción en el número de símbolos. Con uno o dos símbolos no hay nada que decidir. Con más, la primera unión del algoritmo junta a $x$ e $y$ en un símbolo $z$ y sigue con el alfabeto $C'$, que tiene un símbolo menos. Por hipótesis de inducción, el resto del algoritmo construye un árbol óptimo $T'$ para $C'$, y por el segundo lema, colgar $x$ e $y$ de $z$ da un árbol óptimo para el alfabeto completo. El primer lema es el que garantiza que esa primera unión no cerró el camino al óptimo.

∎

Huffman es óptimo **entre los códigos de prefijo que dan a cada símbolo un número entero de bits**. Su promedio queda a menos de un bit por símbolo de la entropía, el límite de Shannon, y la **codificación aritmética** (*arithmetic coding*), que codifica el mensaje entero como un solo número, se acerca más. Esa parte está en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

> **Laboratorio interactivo: Árbol de Huffman: escribe un texto y mira cómo se arma el árbol y cuántos bits ahorra**
>
> Pulsa «Unir los dos más livianos»: los dos árboles de menor peso se juntan bajo una raíz nueva, resaltada. Al terminar, la tabla da el código de cada letra y el total contra un código fijo y un byte por letra. Prueba «aaaaaaaabbbcd» y después «abcdefgh»: ¿cuándo ahorra Huffman frente al código fijo y cuándo nada? Con «aaaaaaab», ¿por qué no baja de 1 bit por letra?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-lab-2

### Práctica (en la terminal): El código de Huffman de los nombres del catálogo

Vas a construir el código de Huffman de las seis categorías y el de los nombres de los 200 productos de la tienda, y a compararlo con un byte por letra y con `zlib`, el módulo de compresión de la biblioteca estándar. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior, y el módulo `catalogo.py` del [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html).

1. Guarda este programa como `huffman.py`:

```
"""El código de Huffman de los nombres del catálogo de Tienda Ejemplo, contra un byte por letra y contra zlib.

Uso: python huffman.py
"""
import heapq
import zlib
from collections import Counter
from catalogo import catalogo

def huffman(frecuencias):
    """Devuelve {símbolo: código}. Cada árbol del montículo es (peso, desempate, símbolo o (izq, der))."""
    monticulo = [(f, i, s) for i, (s, f) in enumerate(frecuencias.items())]
    heapq.heapify(monticulo)
    contador = len(monticulo)
    while len(monticulo) > 1:
        f1, _, a = heapq.heappop(monticulo)        # los dos árboles más livianos
        f2, _, b = heapq.heappop(monticulo)
        heapq.heappush(monticulo, (f1 + f2, contador, (a, b)))
        contador += 1
    codigos = {}

    def recorrer(arbol, prefijo):
        if isinstance(arbol, tuple):
            recorrer(arbol[0], prefijo + "0")
            recorrer(arbol[1], prefijo + "1")
        else:
            codigos[arbol] = prefijo or "0"
    recorrer(monticulo[0][2], "")
    return codigos

categorias = {"Electrónica": 45, "Juguetes": 16, "Hogar": 13, "Cocina": 12, "Deportes": 9, "Papelería": 5}
codigos = huffman(categorias)
for c in categorias:
    print(f"{c:12} {categorias[c]:3}  {codigos[c]}")
print("Bits por cada 100 eventos:", sum(categorias[c] * len(codigos[c]) for c in categorias), "contra 300 con 3 bits fijos\n")

texto = "\n".join(nombre for _, nombre, _, _ in catalogo()).encode("utf-8")
frec = Counter(texto)
codigos = huffman(frec)
bits = sum(frec[b] * len(codigos[b]) for b in frec)
print(f"Nombres del catálogo: {len(texto)} bytes, {len(frec)} bytes distintos")
for b, n in frec.most_common(5):
    print(f"   {chr(b)!r:6} aparece {n:4} veces: código {codigos[b]}")
print(f"Un byte por letra: {8 * len(texto):6} bits")
print(f"Huffman:           {bits:6} bits ({bits / len(texto):.2f} por byte)")
print(f"zlib (DEFLATE):    {8 * len(zlib.compress(texto, 9)):6} bits")
```

2. Córrelo:

```
# Windows
python huffman.py

# macOS y Linux
python3 huffman.py
```

**Qué observar:** las categorías reciben los códigos de la figura y suman 224 bits. Los nombres del catálogo ocupan 3.792 bytes, con 45 distintos; la o, el espacio y la e reciben 3 bits, y el total baja de 30.336 a 16.442 bits, unos 4,3 por byte. `zlib` llega a unos 5.200 bits porque antes de Huffman busca repeticiones, como «modelo A», que Huffman, byte por byte, no ve. Si cambias el orden del diccionario de categorías, los códigos pueden cambiar en los empates, pero el total no.

## La mochila fraccionaria

Como se verá en el capítulo 12, la tienda reparte 10 mil USD de publicidad entre cinco campañas que se compran enteras o no se compran. Supón ahora que se pueden comprar **por partes**: media campaña de video es la mitad de los días de pauta, cuesta la mitad y vende la mitad. Es la **mochila fraccionaria** (*fractional knapsack*): de cada objeto $i$, de costo $c_i$ y valor $v_i$, se toma una cantidad $a_i$ entre 0 y $c_i$, que aporta $v_i \cdot a_i / c_i$, sin pasar del presupuesto $W$.

| Campaña | Costo (miles de USD) | Ventas extra (miles de USD) | Por cada mil |
|---|---|---|---|
| Anuncios en buscadores | 6 | 13 | 2,17 |
| Redes sociales | 5 | 10 | 2,00 |
| Video | 5 | 9 | 1,80 |
| Correo a clientes | 3 | 5 | 1,67 |
| Cupones en la app | 2 | 3 | 1,50 |

El voraz gasta el presupuesto en orden de **valor por unidad de costo**, $r_i = v_i / c_i$. Con 10 mil: buscadores entera (6 mil, 13 de ventas extra) y 4 de los 5 mil de redes sociales (8). Total: **21**.

**Teorema 11.7** (el voraz es óptimo en la mochila fraccionaria). Gastar el presupuesto en orden decreciente de $v_i / c_i$ da el mayor valor posible.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-fraccionaria).** Numera los objetos de modo que $r_1 \ge r_2 \ge \dots \ge r_n$ y sea $a^*$ la solución voraz. El valor de una solución $a$ es $\sum_i r_i a_i$. Toma cualquier solución factible $a$ distinta de $a^*$ y sea $i$ el primer índice donde difieren. El voraz gastó en $i$ todo lo que podía, dados los gastos anteriores, que coinciden, así que $a_i < a^*_i$. Si hay algún $j > i$ con $a_j > 0$, pasa $\delta = \min(a^*_i - a_i,\ a_j)$ de $j$ a $i$: el gasto total no cambia y el valor cambia en $\delta(r_i - r_j) \ge 0$. Si no hay ninguno, a $a$ le sobra presupuesto (gasta lo mismo que $a^*$ antes de $i$, menos en $i$ y nada después), y agregar $a^*_i - a_i$ al objeto $i$ solo sube el valor. Cada movida iguala $a_i$ con $a^*_i$ o deja $a_j$ en cero, así que en un número finito de movidas $a$ se convierte en $a^*$ sin haber perdido valor. Ninguna solución vale más que la voraz.

∎

El costo es el de ordenar las razones, $O(n \log n)$. Se puede bajar a $O(n)$ buscando el **objeto crítico**, el que parte el presupuesto, con la mediana de medianas del [capítulo 2](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html) adaptada a pesos.

*Diagrama: **La mochila fraccionaria y la 0-1 con el mismo presupuesto.** Arriba, las cinco campañas ordenadas por ventas extra por cada mil USD. Cada barra mide 10 mil USD. En la fraccionaria, el voraz llena la barra en orden de razón: buscadores entera y 4 de los 5 mil de redes sociales, 21, el óptimo. En la 0-1 no se puede partir: el voraz compra buscadores, ya no le cabe ninguna de 5 mil, completa con correo y llega a 18 (rojo). El óptimo, redes sociales y video, vale 19.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-6))

La diferencia está en el intercambio: en la fraccionaria se mueve $\delta$ en cantidades tan pequeñas como haga falta; en la 0-1, sacar buscadores para meter redes sociales libera 6 mil y ocupa 5, la elección voraz cierra el camino al óptimo y hace falta la programación dinámica del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html).

## Matroides, en una sección: por qué lo voraz funciona donde funciona

Cada voraz tuvo hasta aquí su propia demostración. ¿Hay una razón común? En parte.

**Definición 11.8** (matroide). Un **matroide** (*matroid*) es un par $(E, \mathcal{I})$, donde $E$ es un conjunto finito y $\mathcal{I}$ es una familia de subconjuntos de $E$, llamados **independientes**, que cumple tres condiciones. El conjunto vacío es independiente. Todo subconjunto de un independiente es independiente: es la **herencia** (*hereditary property*). Y si $A$ y $B$ son independientes y $|A| < |B|$, hay algún $x \in B \setminus A$ tal que $A \cup \{x\}$ es independiente: es el **intercambio** (*exchange property*).

Hassler Whitney los definió en 1935, buscando lo común entre los vectores linealmente independientes y las aristas sin ciclos de un grafo. Este último es el **matroide gráfico** (*graphic matroid*): los independientes son los bosques. El intercambio vale porque un bosque con más aristas tiene menos componentes, así que alguna de sus aristas une dos componentes del bosque más chico sin cerrar un ciclo.

Sobre un matroide con pesos corre el voraz genérico: ordenar de mayor a menor peso y agregar cada elemento si el conjunto sigue siendo independiente.

**Teorema 11.9** (teorema de Rado y Edmonds). Si $(E, \mathcal{I})$ es un matroide y cada elemento tiene un peso positivo, el voraz genérico encuentra un independiente de peso máximo. Y al revés: si una familia con la propiedad de herencia no es un matroide, hay pesos para los que el voraz falla.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-rado).** Se demuestra la primera parte, que es otro mantenerse adelante. Por el intercambio, todos los independientes maximales tienen el mismo tamaño $r$: si uno fuera más chico que otro, se le podría agregar un elemento del otro. Con pesos positivos, el óptimo $O$ es maximal, igual que la solución voraz $G$. Ordena los dos de mayor a menor peso: $g_1, \dots, g_r$ y $o_1, \dots, o_r$. Supón que en algún lugar $w(g_k) < w(o_k)$ y toma el primero. Como $\{o_1, \dots, o_k\}$ tiene más elementos que $\{g_1, \dots, g_{k-1}\}$, por el intercambio hay un $o_j$, con $j \le k$, que no está entre los primeros $k-1$ del voraz y se les puede agregar sin perder la independencia. Su peso es $w(o_j) \ge w(o_k) > w(g_k)$, así que el voraz lo examinó antes que a $g_k$, cuando lo que llevaba elegido era una parte de $\{g_1, \dots, g_{k-1}\}$. Por herencia, agregarlo era legal en ese momento, y el voraz lo habría tomado. Contradicción: $w(g_k) \ge w(o_k)$ para todo $k$, y $G$ pesa al menos lo que $O$.

∎

Richard Rado lo publicó en 1957, y Jack Edmonds, con la equivalencia completa, en 1971. Kruskal, en el [capítulo 10](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html), es el voraz genérico sobre el matroide gráfico, con los pesos de menor a mayor porque busca el mínimo. El teorema habla de máximos con pesos positivos, pero alcanza: con $M$ mayor que todo peso, los pesos $w' = M - w$ son positivos, el voraz devuelve un árbol generador (un independiente maximal), y como todos tienen el mismo número de aristas, el de mayor peso $w'$ es el de menor peso $w$. Por eso el árbol generador mínimo de Ciudad Ejemplo, los 19 km de la red de fibra, sale sin probar ninguno de los 1.122 árboles generadores de la ciudad. La demostración con la propiedad del corte está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html).

Pero no todo voraz correcto viene de un matroide. La selección de actividades no lo es: $\{[0, 20)\}$ y $\{[1, 5), [5, 9)\}$ son compatibles, el segundo es más grande, y ninguno de sus intervalos cabe junto al primero. Si cada turno tuviera un peso y se buscara el peso máximo, no se conoce una regla voraz correcta: esa versión se resuelve con programación dinámica en $O(n \log n)$, con las técnicas del capítulo 12. Huffman y la regla de Jackson tampoco son matroides; para ellos queda el intercambio, caso por caso.

> **Un caso real.** Cada vez que un navegador baja una página comprimida con `gzip`, se abre un `.zip` o se dibuja una imagen **PNG** (*Portable Network Graphics*, gráficos de red portátiles), hay un código de Huffman en juego. El formato **DEFLATE** (en inglés, «desinflar»), que Phil Katz diseñó para PKZIP y Peter Deutsch describió en el **RFC** 1951 (*Request for Comments*, la serie de documentos que publica las normas de Internet), primero reemplaza las repeticiones por referencias a lo que ya apareció y después codifica el resultado con Huffman, con códigos de 15 bits como máximo. Las fotos **JPEG** (*Joint Photographic Experts Group*, el comité que definió el formato) y el audio **MP3** (*MPEG-1 Audio Layer III*) también terminan con Huffman, y **HTTP/2** (*Hypertext Transfer Protocol*, versión 2, el protocolo con que el navegador pide las páginas) comprime las cabeceras con un código de Huffman fijo ([RFC 7541](https://www.rfc-editor.org/rfc/rfc7541)).

## La idea clave

Un algoritmo voraz elige en cada paso lo mejor del momento, sin volver atrás. Es rápido y a veces se equivoca, como con monedas de 25, 10 y 1. Es correcto cuando la elección local puede extenderse a una solución óptima y lo que queda es un subproblema del mismo tipo. Eso se demuestra **manteniéndose adelante**, como «termina antes» en el andén, o con un **intercambio**, como el plazo más cercano en los lotes, los dos más livianos de Huffman o la mejor razón de la mochila fraccionaria. Los matroides explican a Kruskal, pero no todos los casos: un voraz es correcto solo si se demuestra.

## Pruébate

### Pruébate

- **¿Qué dos propiedades hacen falta para que un algoritmo voraz sea correcto?**
  Respuesta: La propiedad de la elección voraz (hay una solución óptima que empieza con la elección de la regla) y la subestructura óptima (lo que queda es un subproblema del mismo tipo, y su solución óptima, junto con la elección, es óptima).
- **Con monedas de 1, 3 y 4, ¿cómo da el voraz 6 centavos y cuál es la mejor manera?**
  Respuesta: El voraz da 4 + 1 + 1, tres monedas; lo mejor es 3 + 3, dos monedas.
- **Da un ejemplo de tres actividades donde la regla «dura menos» pierde.**
  Respuesta: [0, 6), [6, 12) y [5, 7): la más corta es [5, 7), que choca con las otras dos, así que la regla elige 1 actividad cuando caben 2.
- **En la demostración de la regla de Jackson, ¿por qué intercambiar dos lotes seguidos invertidos no sube el retraso máximo?**
  Respuesta: Porque el lote de plazo más cercano termina antes que antes, y el otro termina a la hora en que antes terminaba el primero, pero con un plazo más tardío: su retraso nuevo es a lo sumo el que tenía el primero.
- **Con frecuencias 1, 1, 2 y 4, ¿qué largos de código da Huffman y cuántos bits en total?**
  Respuesta: Se unen 1 con 1 (peso 2), 2 con 2 (peso 4) y 4 con 4. Los largos son 3, 3, 2 y 1, y el total es 1·3 + 1·3 + 2·2 + 4·1 = 14 bits.
- **¿Por qué el voraz por razón valor/costo es óptimo en la mochila fraccionaria y no en la 0-1?**
  Respuesta: En la fraccionaria se puede pasar una cantidad tan pequeña como haga falta de un objeto de menor razón a uno de mayor razón sin pasarse del presupuesto. En la 0-1 los objetos son indivisibles y el intercambio puede no caber.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se decide, en tiempo polinomial, si un sistema de monedas es canónico?
   Pista: busca «Pearson 2005 polynomial-time algorithm for the change-making problem».
2. ¿Qué algoritmo minimiza el número de tareas que terminan tarde, y por qué no basta con ordenar por plazo?
   Pista: busca «Moore-Hodgson algorithm number of late jobs».
3. ¿Qué son los códigos de Huffman canónicos y por qué DEFLATE solo necesita guardar el largo de cada código?
   Pista: busca «canonical Huffman code [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951) code lengths».
4. ¿Cómo funciona el Huffman adaptativo, que actualiza el árbol mientras lee el texto sin conocer las frecuencias de antemano?
   Pista: busca «adaptive Huffman coding Vitter algorithm FGK».
5. ¿Por qué el voraz que maximiza una función submodular garantiza al menos el 63 % del óptimo, y qué tiene que ver el número $1 - 1/e$?
   Pista: busca «Nemhauser Wolsey Fisher 1978 greedy submodular maximization».

## Para saber más

### Para saber más

- [Greedy Algorithms, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/04-greedy.pdf) · el capítulo de algoritmos voraces de su libro gratuito, con planificación de intervalos, Huffman y argumentos de intercambio, en inglés
- [RFC 1951: DEFLATE Compressed Data Format Specification](https://www.rfc-editor.org/rfc/rfc1951) · cómo usan los códigos de Huffman gzip, zip y PNG, en inglés
- [Deadline Task Scheduling](https://docs.kernel.org/scheduler/sched-deadline.html) · la documentación de SCHED_DEADLINE, la planificación EDF del núcleo de Linux, en inglés
- [heapq](https://docs.python.org/3/library/heapq.html) · el montículo de la biblioteca estándar de Python, el que usa la implementación de Huffman, en inglés
