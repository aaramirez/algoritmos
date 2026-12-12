---
titulo: "Representar y recorrer grafos"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Representar y recorrer grafos

*Las recomendaciones de Tienda Ejemplo, las tareas de preparar un pedido y las 14 avenidas de Ciudad Ejemplo son grafos. Casi todo lo que se les pregunta (a cuántos saltos está un barrio, en qué orden se prepara un pedido, qué productos forman un grupo cerrado) se responde con uno de dos recorridos. Este capítulo guarda un grafo en memoria, lo recorre en anchura y en profundidad en tiempo O(V + E) y demuestra por qué cada respuesta es correcta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Grafos como modelo: la red de recomendaciones de la tienda (la teoría de grafos está en Matemáticas discretas)

Debajo de cada producto, Tienda Ejemplo (`www.tienda.ejemplo.com`) muestra «Quienes compraron esto también compraron…». El equipo de recomendaciones lo arma con el historial de pedidos: si muchos clientes que compraron la cafetera compran después la licuadora, anota una flecha de la cafetera a la licuadora. Con nueve productos salen trece flechas, y las preguntas del equipo son preguntas de grafos: ¿a qué productos se llega desde la cafetera?, ¿cuáles se recomiendan en círculo?

> **Imagínalo así.** El plano del metro no respeta distancias ni curvas: muestra estaciones y cuál conecta con cuál. Para saber cuántas paradas faltan, o si se puede llegar sin salir del sistema, basta y sobra. Un grafo es eso: lo que queda de un problema cuando se borra todo salvo quién está conectado con quién.

Un **grafo** (*graph*) $G = (V, E)$ es un conjunto de **vértices** (*vertices*) y un conjunto de **aristas** (*edges*) que unen pares de vértices. En un **grafo dirigido** (*directed graph*) cada arista, llamada **arco** (*arc*), va de $u$ a $v$, y eso no dice nada de $v$ a $u$: las recomendaciones son dirigidas. Las avenidas de Ciudad Ejemplo forman un grafo **no dirigido** (*undirected*), porque se transitan en los dos sentidos, y **ponderado** (*weighted*): cada avenida tiene su largo en km.

*Diagrama: **El grafo de recomendaciones de la tienda.** Nueve productos y trece arcos: un arco X → Y dice «quien compra X también suele comprar Y». La cafetera, la licuadora y la sartén se recomiendan en círculo; lo mismo el parlante, los audífonos y el cargador; el reloj de pared y los bloques se recomiendan entre sí, y la olla recibe recomendaciones pero ninguna vuelve hacia atrás. Los recuadros punteados marcan esos cuatro grupos: al final del capítulo tendrán nombre, componentes fuertemente conexas, y un algoritmo que los encuentra.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-1))

Los **vecinos** (*neighbors*) de $u$ son los vértices a los que llega una arista desde $u$, y su número es el **grado** (*degree*); en un grafo dirigido se distingue el **grado de salida** (*out-degree*) del **de entrada** (*in-degree*). Un **camino** (*path*) es una sucesión de vértices, cada uno vecino del anterior, y un **ciclo** (*cycle*), un camino que vuelve al punto de partida. Si hay un camino de $u$ a $v$, $v$ es **alcanzable** (*reachable*) desde $u$.

Dentro de una fórmula, $V$ y $E$ también son el **número** de vértices y de aristas: se escribe $O(V + E)$, como en el libro de Cormen y coautores. Sin arcos repetidos, $E \le V(V-1)$. Un grafo con $E$ cerca de $V^2$ es **denso** (*dense*), y uno con $E$ del orden de $V$, **disperso** (*sparse*). Casi todos los grafos reales son dispersos: una esquina toca tres o cuatro calles.

La teoría (definiciones, grados, el lema del apretón de manos) está en [Matemáticas discretas, cap. 8](https://aaramirez.github.io/matematicas-discretas/08-grafos.html). Aquí la pregunta es cómo guardar un grafo en memoria y recorrerlo sin perderse ni pasar dos veces por el mismo lugar. El capítulo usa las recomendaciones y las 14 avenidas de la ciudad, que el área de reparto recorre desde el depósito de la tienda en Puerto y que vuelven en los capítulos 9 a 11.

## Lista de adyacencia frente a matriz de adyacencia

La **lista de adyacencia** (*adjacency list*) guarda, para cada vértice, la lista de sus vecinos. En Python es un diccionario de listas:

```
reco = {
    "CA": ["LI", "OL", "PA"],   # Cafetera
    "LI": ["SA", "OL"],         # Licuadora
    "SA": ["CA"],               # Sartén
    "OL": ["RE"],               # Olla
    "PA": ["AU", "RE"],         # Parlante
    "AU": ["CG"],               # Audífonos
    "CG": ["PA"],               # Cargador
    "RE": ["BL"],               # Reloj de pared
    "BL": ["RE"],               # Bloques
}
```

La **matriz de adyacencia** (*adjacency matrix*) numera los vértices de 0 a $V-1$ y guarda una tabla de $V \times V$ con un 1 en la fila $u$ y la columna $v$ si hay un arco de $u$ a $v$. En un grafo no dirigido es simétrica; en uno ponderado, la casilla guarda el peso, y la lista, pares (vecino, peso).

*Diagrama: **El grafo de recomendaciones guardado de dos maneras.** A la izquierda, la lista de adyacencia: cada producto con los productos a los que apunta, por ejemplo la cafetera (CA) con la licuadora, la olla y el parlante. A la derecha, la matriz de 9 × 9, con un 1 en la fila u y la columna v si hay un arco de u a v: trece unos y sesenta y ocho ceros. Abajo, el costo de cada operación: la lista ocupa V + E = 22 casillas y la matriz V² = 81; la matriz responde en un paso si hay un arco, y la lista recorre los vecinos de un vértice en O(grado) y todo el grafo en O(V + E), frente a O(V²) de la matriz.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-2))

El costo de recorrer todo el grafo con la lista sale del **lema del apretón de manos** (*handshaking lemma*): en un grafo no dirigido la suma de los grados es $2E$, porque cada arista se cuenta desde sus dos extremos, y en uno dirigido la suma de los grados de salida es $E$.

En un grafo disperso la diferencia es enorme: una red de un millón de esquinas ocupa unos pocos millones de casillas como lista y un billón ($10^{12}$) como matriz, casi todas ceros. La matriz gana cuando el grafo es denso o cuando el algoritmo pregunta muchas veces «¿hay arco de $u$ a $v$?», como el de Floyd-Warshall del capítulo 9. Una tercera opción guarda los vecinos en un `set`, la tabla hash del capítulo 5: responde esa pregunta en $O(1)$ esperado y ocupa $\Theta(V + E)$. NetworkX, la biblioteca de grafos más usada en Python, guarda un diccionario de diccionarios, y `scipy.sparse.csgraph`, una matriz dispersa (*sparse matrix*) que solo almacena las casillas distintas de cero.

## Búsqueda en anchura (BFS): distancias en número de saltos

El área de reparto quiere saber cuántas avenidas, como mínimo, separan el depósito de Puerto de cada barrio.

> **Imagínalo así.** Una piedra cae en un estanque. La onda llega primero a todo lo que está a un palmo, después a lo que está a dos palmos, y nunca toca un punto lejano antes que uno cercano. Un rumor hace lo mismo: el primer día lo saben los vecinos de quien lo contó; el segundo, los vecinos de los vecinos.

La **búsqueda en anchura** (*breadth-first search*, BFS) recorre el grafo así, por capas. Parte de un vértice **origen** (*source*) $s$ y usa una **cola** (*queue*), la del capítulo 4, donde sale primero el que entró primero:

```
from collections import deque

def bfs(ady, s):
    dist = {s: 0}
    padre = {s: None}
    cola = deque([s])
    while cola:
        u = cola.popleft()
        for v in ady[u]:
            if v not in dist:          # v no se había descubierto
                dist[v] = dist[u] + 1
                padre[v] = u
                cola.append(v)
    return dist, padre
```

Cada vértice tiene un color: **blanco** si no se descubrió (en el código, no está en `dist`); **gris** si está en la cola; **negro** si ya salió y se miraron sus vecinos. Las flechas de `padre` forman el **árbol de BFS** (*breadth-first tree*): siguiéndolas desde cualquier vértice se vuelve al origen.

*Diagrama: **BFS sobre la ciudad desde Puerto.** Puerto está a 0 saltos; Centro, Mirador y Bellavista, a 1; La Vega, El Prado, San Rafael y Los Cedros, a 2. En verde, el árbol de BFS: P–C, P–M, P–B, C–V, C–D, M–R y B–E. Punteadas, las avenidas que BFS mira pero no usa. A la derecha, la cola en cada paso: empieza con P; al sacar P entran C, M y B; al sacar C entran V y D; al sacar M entra R; al sacar B entra E; los de la capa 2 salen sin agregar a nadie y la cola se vacía. Abajo, las cinco avenidas que unen dos barrios de una misma capa: cada una cierra un ciclo impar.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-3))

Sea $\delta(s, v)$ la **distancia en saltos** (*shortest-path distance*): el menor número de aristas de un camino de $s$ a $v$, o $\infty$ si $v$ no es alcanzable. BFS promete que `dist[v]` es exactamente $\delta(s, v)$, y la demostración se apoya en una propiedad de la cola.

**Lema 8.1** (la cola de BFS está ordenada por capas). En todo momento, si la cola contiene $v_1, v_2, \dots, v_r$, con $v_1$ al frente, entonces $\text{dist}[v_1] \le \text{dist}[v_2] \le \dots \le \text{dist}[v_r] \le \text{dist}[v_1] + 1$.

**Demostración · [Lema 8.1](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-cola).** Por inducción en las operaciones sobre la cola. Al inicio solo está $s$. Si se saca $v_1$, la cadena de $v_2, \dots, v_r$ sigue en pie, y $\text{dist}[v_r] \le \text{dist}[v_1] + 1 \le \text{dist}[v_2] + 1$. Si se agrega $v$ mientras se procesa $u$, que acaba de salir del frente, entonces $\text{dist}[v] = \text{dist}[u] + 1$; como $u$ era el frente, $\text{dist}[v_r] \le \text{dist}[u] + 1 = \text{dist}[v] \le \text{dist}[v_1] + 1$.

∎

**Teorema 8.2** (corrección de BFS). Al terminar `bfs(ady, s)`, un vértice $v$ tiene `dist[v]` si y solo si es alcanzable desde $s$, y en ese caso $\text{dist}[v] = \delta(s, v)$. El camino que sigue `padre` desde $v$ es un camino mínimo.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-bfs).** **Idea:** si algún vértice quedara mal, se toma el más cercano al origen y se contradice el lema.

Por inducción, `dist[v]` es el largo de un camino real, el de `padre`, así que $\text{dist}[v] \ge \delta(s, v)$. Supón que algún vértice alcanzable termina sin `dist` o con $\text{dist}[v] > \delta(s, v)$, y elige el de $\delta(s, v)$ más chico. No es $s$, así que tiene un camino mínimo $s \leadsto u \to v$ con $\delta(s, u) = \delta(s, v) - 1$, y por la elección de $v$, $u$ quedó bien: entró a la cola con $\text{dist}[u] = \delta(s, u)$ y salió. Al salir, BFS miró la arista $(u, v)$. Si $v$ era blanco, recibió $\text{dist}[u] + 1 = \delta(s, v)$. Si no, ya estaba descubierto: o salió antes que $u$, y por el lema $\text{dist}[v] \le \text{dist}[u]$, o estaba en la cola, y $\text{dist}[v] \le \text{dist}[u] + 1$. Siempre $\text{dist}[v] \le \delta(s, v)$: contradicción. Los no alcanzables nunca se descubren, porque BFS solo sigue aristas. Y como cada `padre` está una capa más cerca, el camino de `padre` tiene $\text{dist}[v]$ aristas. $\blacksquare$

∎

**Teorema 8.3** (costo de BFS). Con listas de adyacencia, BFS cuesta $O(V + E)$; con matriz, $O(V^2)$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-costo).** Un vértice entra a la cola solo si es blanco y en ese momento deja de serlo: entra y sale a lo sumo una vez. Al salir $u$ se recorre su lista, con trabajo constante por entrada, y la suma de los largos de las listas es $E$ (dirigido) o $2E$ (no dirigido). Con la matriz, cada vértice lee su fila entera: $V \cdot V$. $\blacksquare$

∎

Desde Puerto, BFS dice que Los Cedros está a 2 saltos, por P–B–E, que suma 12 km. Pero el camino más corto **en km** es P–C–D–E, de 11 km y 3 avenidas: menos tramos no es menos km. Con pesos hace falta el algoritmo de Dijkstra, que es BFS con la cola de prioridad (*priority queue*) del capítulo 7 en lugar de una cola común: el capítulo 9.

Edward Moore publicó BFS en 1959 para salir de un laberinto por el camino más corto, y C. Y. Lee, en 1961, para trazar las conexiones de un circuito. Hoy está detrás del «contacto de 2.º grado» de las redes sociales y de los rastreadores web (*web crawlers*).

## Búsqueda en profundidad (DFS): tiempos de descubrimiento y de fin, y la clasificación de aristas

> **Imagínalo así.** En un laberinto sin mapa sirve el hilo de Ariadna: avanza siempre por un pasillo nuevo, desenrollando el hilo; en un callejón o en un lugar conocido, enrolla hasta la última bifurcación con un pasillo sin explorar. Así se recorre todo y se vuelve a la entrada. Charles Trémaux convirtió esa regla en método en el siglo XIX, y Édouard Lucas lo publicó en 1882.

La **búsqueda en profundidad** (*depth-first search*, DFS) es ese método: se mete por un camino tan hondo como puede y retrocede solo cuando no queda nada nuevo. En la versión recursiva, la pila de llamadas (*call stack*) del capítulo 2 hace de hilo:

```
def dfs(ady):
    d, f, t = {}, {}, 0
    def visitar(u):
        nonlocal t
        t += 1
        d[u] = t                       # u se descubre: pasa a gris
        for v in ady[u]:
            if v not in d:
                visitar(v)
        t += 1
        f[u] = t                       # u termina: pasa a negro
    for u in ady:
        if u not in d:
            visitar(u)
    return d, f
```

DFS lleva un reloj `t` y marca cada vértice dos veces: su **tiempo de descubrimiento** (*discovery time*) $d[u]$, al entrar, y su **tiempo de fin** (*finishing time*) $f[u]$, al salir. Entre los dos, $u$ está gris: en la pila de llamadas. El ciclo de afuera vuelve a empezar desde cada vértice que quedó blanco, así que DFS recorre todo el grafo y deja un **bosque de DFS** (*depth-first forest*). Cuesta $O(V + E)$, por el mismo argumento que BFS.

**Teorema 8.4** (teorema del paréntesis). En una DFS, para dos vértices cualesquiera $u$ y $v$ pasa exactamente una de tres cosas: los intervalos $[d[u], f[u]]$ y $[d[v], f[v]]$ están separados; el de $v$ está dentro del de $u$, y $v$ es descendiente de $u$; o al revés.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-parentesis).** Supón $d[u] < d[v]$. Si $d[v] < f[u]$, $v$ se descubrió con $u$ en la pila, así que `visitar(v)` corre dentro de `visitar(u)`: $v$ es descendiente de $u$, y la llamada anidada termina antes, $f[v] < f[u]$. Si $f[u] < d[v]$, los intervalos están separados, y ninguno desciende del otro porque al descubrirse $v$, $u$ ya no estaba en la pila. $\blacksquare$

∎

De este teorema sale el del **camino blanco** (*white-path theorem*): $v$ termina como descendiente de $u$ si y solo si, en el momento $d[u]$, hay un camino de $u$ a $v$ hecho solo de vértices blancos.

### La clasificación de aristas

Cada arco $(u, v)$ que DFS examina cae en una de cuatro clases, según el color de $v$ en ese momento:

- **De árbol** (*tree edge*): $v$ es blanco, y DFS baja por ella.
- **De retroceso** (*back edge*): $v$ es gris, un antepasado de $u$ en la pila. Cierra un ciclo.
- **De avance** (*forward edge*): $v$ es negro y $d[u] < d[v]$: un descendiente ya terminado, alcanzado por un atajo.
- **De cruce** (*cross edge*): $v$ es negro y $d[u] > d[v]$: un vértice de otra rama que terminó antes.

*Diagrama: **DFS sobre el grafo de recomendaciones, desde la cafetera.** Cada producto lleva su tiempo de descubrimiento y de fin: CA 1/18, LI 2/11, SA 3/4, OL 5/10, RE 6/9, BL 7/8, PA 12/17, AU 13/16 y CG 14/15. En verde, los arcos de árbol; en rosa punteado, los de retroceso SA → CA, BL → RE y CG → PA, que delatan ciclos; en morado, el de avance CA → OL; en ámbar punteado, el de cruce PA → RE. A la derecha, los intervalos [d, f] sobre una línea de tiempo de 1 a 18: se anidan como paréntesis.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-4))

En las recomendaciones, la DFS desde la cafetera baja por la licuadora hasta la sartén, cuyo arco vuelve a la cafetera, gris: retroceso, y el ciclo CA → LI → SA → CA. Cuando la cafetera mira por fin a la olla, la olla ya terminó en la rama de la licuadora: avance. Y el parlante apunta al reloj, que terminó en otra rama: cruce.

En un grafo **no dirigido** toda arista es de árbol o de retroceso: si $\{u, v\}$ fuera de avance o de cruce, $v$ habría terminado sin mirar su arista hacia $u$, y DFS no termina un vértice sin mirar todas sus aristas.

Python corta la recursión a las 1.000 llamadas anidadas, y un camino de unos pocos miles de vértices basta para desbordarla. En grafos grandes se usa una pila explícita con, para cada vértice, el índice del próximo vecino por mirar; así está escrito el laboratorio. Apilar todos los vecinos de una vez también recorre todo, pero no da los mismos tiempos de fin, y las secciones siguientes los necesitan.

> **Laboratorio interactivo: BFS y DFS lado a lado: dibuja un grafo y mira las dos fronteras avanzar, con la cola y la pila a la vista**
>
> Empieza con la ciudad y el origen en Puerto, y pulsa «Un paso» varias veces: BFS saca vértices del frente de la cola y escribe su distancia en saltos; DFS se mete por un camino y escribe d/f. Cambia a «Recomendaciones (dirigido)» y mira las aristas punteadas: las que no son de árbol. Después usa el lienzo vacío para dibujar tu propio grafo: ¿qué forma tiene que tener para que BFS y DFS descubran los vértices en el mismo orden? ¿Y para que la pila de DFS crezca tanto como el número de vértices?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-1

### Práctica (en la terminal): BFS y DFS en Python, y el costo lineal medido

Vas a recorrer la ciudad desde Puerto con BFS, clasificar los arcos de las recomendaciones con DFS y medir BFS en redes cada vez más grandes. Solo usa la biblioteca estándar. Crea la carpeta del curso con un entorno virtual (si ya la tienes de otro capítulo, basta con entrar y activarlo):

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

1. Guarda este programa como `recorridos.py`:

```
"""BFS y DFS sobre la ciudad y sobre el grafo de recomendaciones de la tienda."""
import time
from collections import deque

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]
ciudad = {b: [] for b in "CPMVDREB"}          # lista de adyacencia, no dirigida
for u, v, km in AVENIDAS:
    ciudad[u].append(v)
    ciudad[v].append(u)

reco = {"CA": ["LI", "OL", "PA"], "LI": ["SA", "OL"], "SA": ["CA"], "OL": ["RE"],
        "PA": ["AU", "RE"], "AU": ["CG"], "CG": ["PA"], "RE": ["BL"], "BL": ["RE"]}

def bfs(ady, s):
    dist, padre, cola = {s: 0}, {s: None}, deque([s])
    while cola:
        u = cola.popleft()
        for v in ady[u]:
            if v not in dist:                   # blanco: se descubre
                dist[v], padre[v] = dist[u] + 1, u
                cola.append(v)
    return dist, padre

def camino(padre, v):
    return [] if v is None else camino(padre, padre[v]) + [v]

def dfs(ady):
    d, f, clase, t = {}, {}, {}, 0
    def visitar(u):
        nonlocal t
        t += 1
        d[u] = t
        for v in ady[u]:
            if v not in d:
                clase[u, v] = "arbol"
                visitar(v)
            elif v not in f:
                clase[u, v] = "retroceso"       # v sigue en la pila: hay un ciclo
            elif d[u] < d[v]:
                clase[u, v] = "avance"
            else:
                clase[u, v] = "cruce"
        t += 1
        f[u] = t
    for u in ady:
        if u not in d:
            visitar(u)
    return d, f, clase

dist, padre = bfs(ciudad, "P")
print("BFS desde Puerto (saltos):", dist)
print("Camino a Los Cedros:", "-".join(camino(padre, "E")))

d, f, clase = dfs(reco)
print("DFS de las recomendaciones (d/f):", {u: f"{d[u]}/{f[u]}" for u in reco})
for tipo in ("retroceso", "avance", "cruce"):
    print(f"  arcos de {tipo}:", [f"{u}->{v}" for (u, v), c in clase.items() if c == tipo])

print("\n      V          E    tiempo BFS   ns por (V + E)")
for k in (100, 200, 400, 800):                  # cuadrícula de k x k esquinas
    red = [[] for _ in range(k * k)]
    for i in range(k * k):
        if i % k < k - 1:
            red[i].append(i + 1); red[i + 1].append(i)
        if i < k * k - k:
            red[i].append(i + k); red[i + k].append(i)
    V, E = k * k, sum(map(len, red)) // 2
    t = float("inf")
    for _ in range(3):                          # el mejor de tres intentos
        t0 = time.perf_counter()
        bfs(red, 0)
        t = min(t, time.perf_counter() - t0)
    print(f"{V:>7}  {E:>9}   {t * 1000:8.1f} ms   {t / (V + E) * 1e9:8.0f}")
```

2. Córrelo:

```
# Windows
python recorridos.py

# macOS y Linux
python3 recorridos.py
```

**Qué observar:** las distancias desde Puerto son las de la figura, y el camino a Los Cedros es P-B-E, el de menos tramos, no el de menos km. Los tiempos d/f de las recomendaciones son los del diagrama de la DFS, con tres arcos de retroceso, uno de avance y uno de cruce. En la tabla, $V$ y $E$ se multiplican por 4 en cada fila y el tiempo, por un factor parecido: los nanosegundos por vértice más arista se quedan en el mismo orden (en la máquina donde se probó, entre 250 y 900, según lo ocupada que estuviera). Un algoritmo cuadrático multiplicaría el tiempo por 16 en cada fila. Eso es $O(V + E)$ medido.

## Orden topológico de un grafo dirigido acíclico

Cuando se aprueba el pago de un pedido, el área de reparto tiene nueve tareas por delante, y algunas esperan a otras: no se empaca antes de recoger en bodega ni se avisa a la clienta antes de despachar. Con un arco de $a$ a $b$ si $a$ va antes que $b$, un **orden topológico** (*topological order*) es una lista de los vértices en la que todo arco apunta hacia adelante. Existe solo si el grafo es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG): en un ciclo, cada tarea tendría que ir antes que sí misma.

*Diagrama: **Las tareas de preparar un pedido.** Arriba, las nueve tareas y sus diez dependencias como grafo dirigido acíclico: el pago aprobado va antes de reservar inventario y de generar la factura; reservar va antes de recoger en bodega, y recoger antes de empacar; la factura va antes de imprimir la etiqueta; empacar, la etiqueta y asignar repartidor van antes de despachar; despachar y la factura van antes de notificar a la clienta. Abajo, el mismo grafo con las tareas en el orden que da el algoritmo de Kahn: PG, AR, RI, FA, RC, ET, EM, DE y NO. Todas las flechas van de izquierda a derecha.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-5))

El orden topológico como extensión lineal de un orden parcial, y el algoritmo de Arthur Kahn (1962), que saca una y otra vez una tarea que ya no espera a nadie, están en [Matemáticas discretas, cap. 7](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html). Aquí interesa la otra manera, que sale gratis de la DFS. Primero, DFS reconoce los ciclos.

**Lema 8.5** (ciclos y aristas de retroceso). Un grafo dirigido tiene un ciclo si y solo si una DFS sobre él encuentra una arista de retroceso.

**Demostración · [Lema 8.5](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-aciclico).** Si $(u, v)$ es de retroceso, el camino del árbol de $v$ a $u$ más el arco $(u, v)$ es un ciclo. Al revés, sea $v$ el primer vértice de un ciclo que DFS descubre y $u$ el que lo precede en el ciclo. En el momento $d[v]$ el resto del ciclo es blanco, así que hay un camino blanco de $v$ a $u$: por el teorema del camino blanco, $u$ termina como descendiente de $v$, y cuando DFS mire $(u, v)$, $v$ seguirá gris. $\blacksquare$

∎

**Teorema 8.6** (orden topológico por tiempos de fin). En un DAG, los vértices listados de mayor a menor tiempo de fin de una DFS forman un orden topológico.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-topo).** Basta ver que $f[v] < f[u]$ para cada arco $(u, v)$. Al examinarlo, $u$ es gris. $v$ no puede ser gris, porque el arco sería de retroceso y habría un ciclo. Si $v$ es blanco, se vuelve descendiente de $u$ y, por el teorema del paréntesis, $f[v] < f[u]$. Si es negro, ya terminó y $u$ todavía no. $\blacksquare$

∎

El algoritmo es la DFS más una línea: cada vértice, al terminar, va al final de una lista, que al final se invierte. Cuesta $O(V + E)$, igual que Kahn, y los dos detectan ciclos: la DFS por una arista de retroceso, Kahn porque la cola se vacía antes de sacar todos los vértices. Con el pedido, Kahn da PG, AR, RI, FA, RC, ET, EM, DE, NO, y la DFS, AR, PG, FA, ET, RI, RC, EM, DE, NO. Las dos son correctas: estas dependencias admiten 70 órdenes válidos.

> **Laboratorio interactivo: Orden topológico: arma las dependencias de un pedido y mira el orden en que se pueden preparar**
>
> Pulsa «Un paso» y sigue el algoritmo de Kahn: cada tarea muestra cuántas dependencias le faltan, y entra a la cola cuando llega a cero. Al terminar, la lectura compara el orden de Kahn con el de la DFS y cuenta todos los órdenes válidos. Después agrega «cobrar después de notificar» y mira qué tareas no salen nunca. Toca dos tareas para agregar o quitar una dependencia: ¿cuál quitarías para que el número de órdenes válidos crezca más?
>
> Toca una tarea y después otra para agregar la dependencia «la primera va antes que la segunda»; si ya existía, se quita.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-2

La programación dinámica del capítulo 12 llena su tabla en un orden topológico del grafo de subproblemas, y el capítulo 9 calcula caminos mínimos en un DAG en tiempo lineal siguiendo este orden. En Python, `graphlib.TopologicalSorter` (desde la versión 3.9) ordena y además entrega por tandas las tareas que pueden correr en paralelo.

## Componentes fuertemente conexas: los algoritmos de Kosaraju y de Tarjan

Dos vértices $u$ y $v$ de un grafo dirigido están **fuertemente conectados** (*strongly connected*) si cada uno es alcanzable desde el otro. Es una relación de equivalencia (*equivalence relation*; [Matemáticas discretas, cap. 6](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html)), y sus clases son las **componentes fuertemente conexas** (*strongly connected components*, SCC): los grupos máximos de vértices que se alcanzan todos entre sí. Para la tienda, un grupo de productos que se recomiendan en círculo.

Si se contrae cada componente a un vértice queda el **grafo de componentes** (*component graph*), o condensación (*condensation*), que siempre es un DAG: si dos componentes se alcanzaran en los dos sentidos, serían una sola. Las recomendaciones tienen cuatro componentes, {CA, LI, SA}, {PA, AU, CG}, {OL} y {RE, BL}, unidas por cuatro arcos.

### Kosaraju: dos recorridos

Si se invierten todos los arcos, las componentes no cambian (los ciclos se recorren al revés, pero siguen siendo ciclos) y los arcos entre componentes cambian de sentido. El **grafo transpuesto** (*transpose graph*) $G^T$ tiene el arco $(v, u)$ por cada arco $(u, v)$ de $G$. El algoritmo de Kosaraju:

1. Haz una DFS de $G$ y anota los vértices en el orden en que terminan.
2. Construye $G^T$.
3. Haz una DFS de $G^T$ tomando las raíces de mayor a menor tiempo de fin. Cada árbol es una componente.

Para una componente $C$, sea $f(C)$ el mayor tiempo de fin de sus vértices en la primera DFS.

**Lema 8.7** (los arcos entre componentes bajan en tiempo de fin). Si $C \ne C'$ son componentes y hay un arco $(u, v)$ con $u \in C$ y $v \in C'$, entonces $f(C) > f(C')$.

**Demostración · [Lema 8.7](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-kosaraju).** Sea $x$ el primer vértice de $C \cup C'$ que se descubre. Si $x \in C$, en el momento $d[x]$ todo $C \cup C'$ es blanco y alcanzable desde $x$ (por el arco $(u, v)$ hacia $C'$): por el camino blanco, todo es descendiente de $x$, y $f[x] = f(C)$ supera a cualquier fin de $C'$. Si $x \in C'$, todo $C'$ termina a más tardar en $f[x] = f(C')$; desde $C'$ no se llega a $C$ (serían una sola componente), así que $C$ sigue blanco en ese momento y termina después. $\blacksquare$

∎

**Teorema 8.8** (corrección de Kosaraju). Cada árbol de la DFS del paso 3 es exactamente una componente fuertemente conexa, y el algoritmo cuesta $O(V + E)$.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-kosaraju-ok).** **Idea:** la segunda DFS siempre empieza en una componente de la que no puede escaparse.

Por inducción en los árboles ya construidos. El siguiente empieza en el vértice $r$ de mayor fin entre los que quedan; sea $C$ su componente, con $f(C) = f[r]$. Todo $C$ es alcanzable desde $r$ en $G^T$ y ninguno de sus vértices quedó en un árbol anterior, así que todo $C$ cae en este árbol. Un arco de $G^T$ que sale de $C$ hacia $C'$ es un arco de $C'$ a $C$ en $G$, y por el lema $f(C') > f(C) = f[r]$: $C'$ ya quedó entera en un árbol anterior, y la DFS no entra. El costo son dos DFS y construir $G^T$. $\blacksquare$

∎

*Diagrama: **El algoritmo de Kosaraju sobre el grafo de recomendaciones.** A la izquierda, sus tres pasos: una DFS en G que deja el orden de fin SA, BL, RE, OL, LI, CG, AU, PA, CA; invertir los arcos; y una DFS en el grafo transpuesto que empieza por el último en terminar, la cafetera, y encuentra {CA, SA, LI}; luego, desde el parlante, {PA, CG, AU}; luego {OL} y {RE, BL}. A la derecha, el grafo de componentes: el grupo de cocina apunta a la olla y al de electrónica, y los dos apuntan a {RE, BL}. Es acíclico.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-6))

> **Laboratorio interactivo: Componentes fuertemente conexas: mira las dos pasadas de Kosaraju colorear el grafo**
>
> Pulsa «Un paso» y sigue la fase 1: cada producto muestra d/f y entra a la lista de fin al terminar. En la fase 3 el grafo aparece con los arcos invertidos y cada componente se pinta de un color. Después toca la olla y luego la cafetera para agregar el arco OL → CA: ¿cuántas componentes quedan y por qué la olla se une al grupo de cocina? Prueba también a quitar CG → PA.
>
> Toca un producto y después otro para agregar el arco «quien compra el primero también compra el segundo»; si ya existía, se quita.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-3

S. Rao Kosaraju describió el algoritmo en 1978 sin publicarlo, y Micha Sharir lo publicó en 1981 para el análisis de flujo de datos (*data-flow analysis*) de los compiladores.

### Tarjan: un solo recorrido

Robert Tarjan lo había resuelto en 1972 con una sola DFS y sin $G^T$. Cada vértice recibe un **índice** (*index*), su orden de descubrimiento, y un valor $\text{low}[u]$: el menor índice alcanzable desde el subárbol de $u$ con a lo sumo un arco hacia un vértice que sigue en una pila auxiliar, donde los vértices entran al descubrirse. Si al terminar $u$ vale $\text{low}[u] = \text{índice}[u]$, nada debajo de $u$ sube más arriba: $u$ es la raíz de una componente, y se sacan de la pila los vértices hasta $u$.

En las recomendaciones, los índices van de CA = 0 a CG = 8. La sartén apunta a la cafetera, que está en la pila, y su low baja a 0, que se propaga a la licuadora. Se cierran, en orden, {RE, BL} (low 4, el índice del reloj), {OL}, {PA, AU, CG} y {CA, LI, SA}: Tarjan entrega las componentes en **orden topológico inverso** del grafo de componentes. Suele ser algo más rápido que Kosaraju, porque recorre el grafo una sola vez.

*Diagrama: **El algoritmo de Tarjan sobre el grafo de recomendaciones.** A la izquierda, cada producto con su índice de descubrimiento y su low, del color de su componente. Las flechas grises son el árbol de la DFS; las rosadas llegan a un vértice que sigue en la pila y bajan el low (de la sartén a la cafetera, de los bloques al reloj y del cargador al parlante), y las punteadas llegan a una componente ya cerrada, que no cuenta. A la derecha, la pila en los cuatro momentos en que un vértice termina con low igual a su índice: salen él y los que están encima, en color, y las componentes aparecen en orden topológico inverso.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-7))

### Práctica (en la terminal): Orden topológico con graphlib y componentes con Kosaraju y Tarjan

Vas a ordenar las tareas del pedido con Kahn, con la DFS y con `graphlib`, ver qué pasa cuando una dependencia cierra un ciclo y encontrar las componentes de las recomendaciones con los dos algoritmos. Usa la carpeta `algoritmos` con el entorno activado.

1. Guarda este programa como `dependencias.py`:

```
"""Orden topológico de las tareas de un pedido y componentes fuertemente conexas de las recomendaciones."""
from collections import deque
from graphlib import TopologicalSorter, CycleError

# tarea -> tareas que dependen de ella (arcos «va antes que»)
pedido = {"PG": ["RI", "FA"], "AR": ["DE"], "RI": ["RC"], "FA": ["ET", "NO"], "RC": ["EM"],
          "ET": ["DE"], "EM": ["DE"], "DE": ["NO"], "NO": []}
reco = {"CA": ["LI", "OL", "PA"], "LI": ["SA", "OL"], "SA": ["CA"], "OL": ["RE"],
        "PA": ["AU", "RE"], "AU": ["CG"], "CG": ["PA"], "RE": ["BL"], "BL": ["RE"]}

def kahn(ady):
    falta = {u: 0 for u in ady}                 # grado de entrada
    for u in ady:
        for v in ady[u]:
            falta[v] += 1
    cola = deque(u for u in ady if falta[u] == 0)
    orden = []
    while cola:
        u = cola.popleft()
        orden.append(u)
        for v in ady[u]:
            falta[v] -= 1
            if falta[v] == 0:
                cola.append(v)
    return orden if len(orden) == len(ady) else None   # None: hay un ciclo

def por_fin(ady, raices):
    """Vértices en orden de tiempo de fin creciente (DFS)."""
    visto, fin = set(), []
    def visitar(u):
        visto.add(u)
        for v in ady[u]:
            if v not in visto:
                visitar(v)
        fin.append(u)
    for u in raices:
        if u not in visto:
            visitar(u)
    return fin

def transpuesto(ady):
    t = {u: [] for u in ady}
    for u in ady:
        for v in ady[u]:
            t[v].append(u)
    return t

def kosaraju(ady):
    orden = por_fin(ady, ady)[::-1]
    t, asignado, componentes = transpuesto(ady), set(), []
    for r in orden:
        if r in asignado:
            continue
        grupo, pila = [], [r]                   # DFS iterativo en el transpuesto
        asignado.add(r)
        while pila:
            u = pila.pop()
            grupo.append(u)
            for v in t[u]:
                if v not in asignado:
                    asignado.add(v)
                    pila.append(v)
        componentes.append(grupo)
    return componentes

def tarjan(ady):
    indice, low, pila, en_pila, componentes = {}, {}, [], set(), []
    def visitar(u):
        indice[u] = low[u] = len(indice)
        pila.append(u); en_pila.add(u)
        for v in ady[u]:
            if v not in indice:
                visitar(v)
                low[u] = min(low[u], low[v])
            elif v in en_pila:
                low[u] = min(low[u], indice[v])
        if low[u] == indice[u]:                 # u es la raíz de una componente
            grupo = []
            while True:
                w = pila.pop(); en_pila.discard(w); grupo.append(w)
                if w == u:
                    break
            componentes.append(grupo)
    for u in ady:
        if u not in indice:
            visitar(u)
    return componentes, low

print("Kahn:          ", " ".join(kahn(pedido)))
print("DFS (fin dec.):", " ".join(por_fin(pedido, pedido)[::-1]))
antes = {u: [p for p in pedido if u in pedido[p]] for u in pedido}   # graphlib pide predecesores
print("graphlib:      ", " ".join(TopologicalSorter(antes).static_order()))

pedido["NO"].append("PG")                       # una dependencia imposible
print("\nCon NO -> PG, Kahn devuelve:", kahn(pedido))
try:
    list(TopologicalSorter({u: [p for p in pedido if u in pedido[p]] for u in pedido}).static_order())
except CycleError as e:
    print("graphlib encuentra el ciclo:", " -> ".join(e.args[1]))

print("\nKosaraju:", kosaraju(reco))
componentes, low = tarjan(reco)
print("Tarjan:  ", componentes)
print("low:     ", low)
```

2. Córrelo:

```
# Windows
python dependencias.py

# macOS y Linux
python3 dependencias.py
```

**Qué observar:** Kahn y `graphlib` dan el orden de la figura y la DFS, otro también válido. Con la dependencia NO -> PG, Kahn devuelve `None` porque la cola se vacía antes de tiempo, y `graphlib` lanza `CycleError` con el ciclo completo, PG -> RI -> RC -> EM -> DE -> NO -> PG. Kosaraju y Tarjan encuentran las mismas cuatro componentes en órdenes opuestos, y `low` es 0 en el grupo de cocina, 3 en la olla, 4 en el reloj y los bloques y 6 en el grupo de electrónica: cada componente comparte el índice de su raíz.

## Grafos bipartitos y detección de ciclos

Un grafo no dirigido es **bipartito** (*bipartite*) si sus vértices se pueden pintar con dos colores de modo que cada arista una colores distintos. El historial de compras de la tienda lo es por construcción: clientes de un lado, productos del otro, y cada arista une un cliente con un producto que compró; las recomendaciones salen de ahí. El teorema de Dénes König (1936), en [Matemáticas discretas, cap. 8](https://aaramirez.github.io/matematicas-discretas/08-grafos.html), dice que un grafo es bipartito si y solo si no tiene ciclos de largo impar.

La demostración de König ya es un algoritmo, y es BFS: se pinta cada vértice según la paridad de su capa. Por el teorema de BFS, los extremos de una arista están en la misma capa o en capas vecinas, así que el único problema posible es una arista **dentro** de una capa. Si aparece, los dos caminos de BFS hasta el antepasado común más esa arista forman un ciclo impar, y el grafo no es bipartito; si no, la pintura funciona. Cuesta $O(V + E)$, con una BFS por componente. En la ciudad, BFS desde Puerto pone a Centro y a Mirador en la capa 1, y la avenida C–M los une: con P forman el triángulo P–C–M. La figura de BFS tiene cinco avenidas así: C–M, V–D, V–R, D–E y R–E.

Detectar ciclos depende de si el grafo es dirigido:

- **No dirigido:** hay un ciclo si y solo si la DFS encuentra un vecino ya descubierto que no es su padre. Toma $O(V)$ aunque $E$ sea grande, porque un grafo sin ciclos tiene a lo sumo $V - 1$ aristas. Para agregar aristas de a una y preguntar cada vez, conviene la unión-búsqueda (*union-find*) del capítulo 10.
- **Dirigido:** hay un ciclo si y solo si la DFS encuentra un vértice **gris**. Uno negro no basta: el arco de cruce PA → RE llega a un vértice terminado y no cierra ningún ciclo. Por eso hacen falta tres colores. Kahn sirve igual: si sobran vértices, hay un ciclo.

| Pregunta | Recorrido |
|---|---|
| ¿Qué se alcanza desde $s$? | BFS o DFS |
| ¿A cuántos saltos está cada vértice? | BFS |
| ¿Hay un ciclo? | DFS (un gris, en dirigidos) |
| ¿En qué orden se resuelven las dependencias? | DFS por fin decreciente, o Kahn |
| ¿Cuáles son las componentes fuertemente conexas? | dos DFS (Kosaraju) o una (Tarjan) |
| ¿Es bipartito? | BFS con dos colores |

Todas cuestan $O(V + E)$. Nada de esto se programa desde cero en el trabajo diario: NetworkX trae `bfs_tree`, `topological_sort`, `strongly_connected_components` e `is_bipartite`, y `scipy.sparse.csgraph` hace lo mismo sobre matrices dispersas.

> **Un caso real.** En 2000, Andrei Broder y siete coautores de AltaVista, IBM y Compaq recorrieron con BFS un grafo de la Web de unos 200 millones de páginas y 1.500 millones de enlaces, y calcularon sus componentes fuertemente conexas. El artículo, «Graph structure in the Web», encontró la forma de **corbatín** (*bow-tie*): un núcleo fuertemente conexo de unos 56 millones de páginas; de un lado, páginas que llegan al núcleo pero no vuelven; del otro, páginas a las que se llega desde él pero que no regresan. Una consecuencia: entre dos páginas al azar hay un camino de enlaces solo en una de cada cuatro parejas, y un rastreador que sigue enlaces desde pocas semillas nunca verá parte de la Web.

## La idea clave

Un grafo se guarda como lista de adyacencia, $\Theta(V + E)$ y la opción para grafos dispersos, o como matriz, $\Theta(V^2)$ y una respuesta en un paso a «¿son vecinos?». Sobre la lista, BFS avanza por capas con una cola y da las distancias en saltos: desde Puerto, ningún barrio está a más de 2 tramos. DFS se hunde con una pila y deja tiempos de descubrimiento y de fin que se anidan como paréntesis; con ellos se clasifican las aristas, se detectan ciclos, se obtiene un orden topológico y, con una segunda pasada sobre el transpuesto, las componentes fuertemente conexas. BFS y DFS recorren cualquier grafo en O(V + E), y casi todo algoritmo de grafos es uno de los dos con algo agregado.

## Pruébate

### Pruébate

- **Un grafo no dirigido tiene 10.000 vértices y 30.000 aristas. ¿Cuántas casillas ocupa como lista y cuántas como matriz?**
  Respuesta: Como lista, V + 2E = 70.000, porque cada arista aparece en las listas de sus dos extremos. Como matriz, V² = 100.000.000, casi todas ceros.
- **¿Por qué BFS usa una cola y no una pila?**
  Respuesta: Porque la cola hace salir los vértices por capas (el lema de la cola): todos los de distancia k antes que cualquiera de distancia k + 1. Con una pila las capas se mezclan y las distancias dejan de ser mínimas.
- **En la DFS de las recomendaciones, ¿qué clase de arco es CA → OL y por qué?**
  Respuesta: De avance: cuando la cafetera lo mira, la olla ya es negra (terminó en el tiempo 10, en la rama de la licuadora) y d[CA] = 1 < d[OL] = 5.
- **Con los intervalos [1, 8] y [3, 5] de dos vértices u y v en una DFS, ¿qué se puede decir? ¿Y con [1, 4] y [3, 6]?**
  Respuesta: En el primer caso v es descendiente de u. El segundo par es imposible: por el teorema del paréntesis, dos intervalos están separados o uno dentro del otro.
- **Si se agrega el arco OL → CA a las recomendaciones, ¿cuántas componentes fuertemente conexas quedan?**
  Respuesta: Tres: {CA, LI, SA, OL}, {PA, AU, CG} y {RE, BL}. La olla ya era alcanzable desde la cafetera, y ahora la cafetera también lo es desde la olla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda bidireccional y por qué explora muchos menos vértices que una BFS desde el origen?
   Pista: compara b^d con 2·b^(d/2) para un grafo donde cada vértice tiene b vecinos.
2. ¿Qué es la profundización iterativa (*iterative deepening*) y por qué la usan los programas que juegan ajedrez?
   Pista: busca «iterative deepening depth-first search Korf 1985».
3. ¿Qué son los puntos de articulación y los puentes de un grafo, y cómo los encuentra una DFS con valores low?
   Pista: busca «Hopcroft Tarjan articulation points bridges DFS».
4. ¿Qué es el problema 2-SAT y por qué se resuelve en tiempo lineal con componentes fuertemente conexas?
   Pista: busca «2-SAT implication graph strongly connected components Aspvall Plass Tarjan».
5. ¿Qué es el formato CSR (*compressed sparse row*) y por qué lo prefieren las bibliotecas que guardan grafos enormes?
   Pista: busca «compressed sparse row graph representation».

## Para saber más

### Para saber más

- [Algorithms, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/) · libro gratuito de la Universidad de Illinois; sus capítulos 5 y 6 tratan los recorridos, la DFS y las componentes fuertemente conexas, en inglés
- [Breadth-First Search (MIT 6.006)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-9-breadth-first-search/) · la clase de BFS del curso abierto del MIT, en inglés
- [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) · el algoritmo de Tarjan (1972) con su pseudocódigo y la referencia al artículo original, en inglés
- [graphlib](https://docs.python.org/3/library/graphlib.html) · la documentación del orden topológico de la biblioteca estándar de Python, en inglés
- [Graph structure in the Web](https://doi.org/10.1016/S1389-1286%2800%2900083-9) · el artículo de Broder y coautores (2000) sobre la forma de corbatín de la Web, en inglés
