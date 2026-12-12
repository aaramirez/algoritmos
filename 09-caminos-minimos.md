---
titulo: "Caminos mínimos"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Caminos mínimos

*El depósito de Tienda Ejemplo está en Puerto, y cada mañana el área de reparto necesita la ruta más corta a cada barrio de Ciudad Ejemplo. Este capítulo resuelve ese problema de cinco maneras, Dijkstra, Bellman-Ford, el recorrido de un grafo acíclico, Floyd-Warshall y A*, demuestra por qué cada una es correcta y muestra que todas hacen lo mismo, relajar aristas, en distinto orden.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/09-caminos-minimos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: la ruta de reparto más corta

El depósito de Tienda Ejemplo está en **Puerto**, uno de los ocho barrios de Ciudad Ejemplo, la ciudad de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html). Cada mañana salen de allí las camionetas con los pedidos, y el área de reparto quiere la ruta más corta a cada barrio por las 14 avenidas de la ciudad, cada una con su largo en kilómetros.

> **Imagínalo así.** Arma la ciudad con hilos: un nudo por barrio y, entre dos barrios, un hilo tan largo como la avenida que los une. Toma el nudo de Puerto y levántalo despacio. Los barrios se van despegando de la mesa, uno tras otro, y cada uno queda colgando de los hilos que quedaron tensos. La altura a la que cuelga cada nudo es su distancia a Puerto, y los hilos tensos son las rutas más cortas. Los algoritmos de este capítulo hacen ese experimento con números.

Un **grafo ponderado** (*weighted graph*) es un grafo $G = (V, E)$ con una función de peso $w: E \to \mathbb{R}$. Aquí los vértices son los barrios, las aristas son las avenidas y el peso es el largo. El **peso de un camino** (*path weight*) $p = v_0 v_1 \dots v_k$ es la suma de los pesos de sus aristas,

$$
w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i),
$$

y la **distancia** (*distance*) de $s$ a $v$, que se escribe $\delta(s, v)$, es el menor peso entre todos los caminos de $s$ a $v$, o $\infty$ si no hay ninguno. Un **camino mínimo** (*shortest path*) es un camino que alcanza esa distancia.

El problema del depósito es el de **un origen** (*single-source*): las distancias de $s$ a todos los vértices. El de **todos los pares** (*all-pairs*) pide la tabla completa. El de un solo par no es más fácil: no se conoce ningún algoritmo que lo resuelva, en el peor caso, más rápido que el de un origen.

En el capítulo 8, la **búsqueda en anchura** (*breadth-first search*, BFS) encontraba caminos con el menor número de **saltos**. Con kilómetros eso ya no sirve. Desde Puerto, Los Cedros está a dos saltos por Bellavista (P–B–E, 6 + 6 = 12 km), pero la ruta más corta da tres saltos: P–C–D–E, 3 + 5 + 3 = **11 km**. BFS es el caso particular en que todas las aristas pesan lo mismo.

*Diagrama: **Las distancias desde el depósito.** El grafo de Ciudad Ejemplo con el largo de cada avenida en su recuadro (el dibujo no está a escala). Junto a cada barrio, en azul, su distancia mínima desde Puerto: Centro 3, Mirador 4, Bellavista 6, La Vega 7, El Prado 8, San Rafael 8 y Los Cedros 11 km. Las líneas gruesas forman el árbol de caminos mínimos: cada barrio cuelga de su padre, el barrio desde el que se llega a él en la ruta más corta. La ruta a Los Cedros, P–C–D–E, va en morado. Las avenidas punteadas no están en ninguna ruta mínima desde Puerto.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-1))

Las siete rutas forman un **árbol de caminos mínimos** (*shortest-path tree*): basta guardar, para cada barrio, su **padre** (*predecessor*), el barrio anterior en la ruta, y la ruta se lee al revés siguiendo los padres. En la ciudad, el árbol tiene las aristas P–C, P–M, P–B, C–V, C–D, B–R y D–E.

Una advertencia: con pesos negativos, la distancia puede dejar de existir. Si un ciclo pesa menos que cero, cada vuelta abarata el camino y no hay mínimo. Mientras no haya un ciclo así alcanzable desde $s$, $\delta(s, v)$ se alcanza con un camino simple, de a lo sumo $|V| - 1$ aristas.

## Relajación y la propiedad de subestructura óptima

**Lema 9.1** (los tramos de un camino mínimo son mínimos). Si $p = v_0 v_1 \dots v_k$ es un camino mínimo de $v_0$ a $v_k$, entonces para todo $0 \le i \le j \le k$ el tramo $p_{ij} = v_i \dots v_j$ es un camino mínimo de $v_i$ a $v_j$.

**Demostración · [Lema 9.1](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-subcaminos).** Parte $p$ en tres tramos, $p_{0i}$, $p_{ij}$ y $p_{jk}$, así que $w(p) = w(p_{0i}) + w(p_{ij}) + w(p_{jk})$. Si hubiera un camino $q$ de $v_i$ a $v_j$ con $w(q) < w(p_{ij})$, el paseo (*walk*, un camino que puede repetir vértices) $p_{0i}\,q\,p_{jk}$ iría de $v_0$ a $v_k$ con peso $w(p_{0i}) + w(q) + w(p_{jk}) < w(p)$, y $p$ no sería mínimo.

∎

Es el argumento de cortar y pegar de la programación dinámica del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html), y es la **subestructura óptima** (*optimal substructure*) del problema: como P–C–D–E es la ruta más corta a Los Cedros, P–C–D es la más corta a El Prado y C–D–E, la más corta de Centro a Los Cedros. De ahí sale también la **desigualdad triangular** (*triangle inequality*): para toda arista $(u, v)$, $\delta(s, v) \le \delta(s, u) + w(u, v)$, porque ir a $u$ por la ruta más corta y seguir por la arista es una manera, quizá no la mejor, de llegar a $v$.

Todos los algoritmos del capítulo mantienen, para cada vértice $v$, una **estimación** $d[v]$ de su distancia: el largo del mejor camino de $s$ a $v$ encontrado hasta ahora. Empiezan con $d[s] = 0$ y $d[v] = \infty$ para los demás, y la mejoran con una sola operación, la **relajación** (*relaxation*) de una arista:

```
def relajar(u, v, w):
    if d[u] + w < d[v]:      # ¿llegar a v por u es mejor que lo que ya se conoce?
        d[v] = d[u] + w
        padre[v] = u
```

Relajar es preguntarle a una arista si la desigualdad triangular se cumple y, si no se cumple, arreglarla.

*Diagrama: **Relajar una arista, y el orden en que relaja cada algoritmo.** Arriba, la avenida Bellavista–San Rafael. Antes, San Rafael se conoce por Mirador, a 4 + 7 = 11 km. Al relajar B–R, 6 + 2 = 8 es menor que 11: $d[R]$ baja a 8 y su padre pasa de M a B. En el medio, el pseudocódigo: $d[v]$ solo baja y siempre es el largo de un camino que existe. Abajo, los cinco algoritmos del capítulo como cinco maneras de ordenar las relajaciones, con cuándo sirve cada uno y su costo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-2))

Dos propiedades de la relajación bastan para demostrar casi todo lo que sigue.

**Lema 9.2** (propiedad de cota superior). Si se empieza con $d[s] = 0$ y $d[v] = \infty$ para $v \ne s$, y ningún ciclo negativo se alcanza desde $s$, después de cualquier sucesión de relajaciones vale $d[v] \ge \delta(s, v)$ para todo $v$, y si $d[v]$ alcanza $\delta(s, v)$ ya no cambia más.

**Demostración · [Lema 9.2](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-cota).** Por inducción en el número de relajaciones. Al inicio vale: $d[s] = 0 = \delta(s,s)$, porque sin ciclos negativos alcanzables volver a $s$ no puede costar menos que 0, e $\infty$ es mayor o igual que cualquier cosa. Si una relajación cambia $d[v]$, el nuevo valor es $d[u] + w(u,v) \ge \delta(s,u) + w(u,v) \ge \delta(s,v)$, por la hipótesis y la desigualdad triangular. Como $d[v]$ nunca baja de $\delta(s,v)$ y una relajación solo lo cambia para bajarlo, al alcanzarlo se queda quieto.

∎

**Lema 9.3** (propiedad de relajación de caminos). Sea $p = v_0 v_1 \dots v_k$ un camino mínimo con $v_0 = s$. Si se relajan sus aristas en orden, $(v_0, v_1)$, después $(v_1, v_2)$, y así hasta $(v_{k-1}, v_k)$, aunque entre medio se relajen otras aristas cualesquiera, al final $d[v_k] = \delta(s, v_k)$.

**Demostración · [Lema 9.3](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-relajar-caminos).** Por inducción en $i$: después de relajar $(v_{i-1}, v_i)$, $d[v_i] = \delta(s, v_i)$. Para $i = 0$, $d[s] = 0 = \delta(s,s)$ desde el principio. Supón que $d[v_{i-1}] = \delta(s, v_{i-1})$ antes de relajar $(v_{i-1}, v_i)$; por la cota superior, sigue así. Al relajar, $d[v_i] \le \delta(s, v_{i-1}) + w(v_{i-1}, v_i) = \delta(s, v_i)$, donde la igualdad es el [Lema 9.1](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-subcaminos): el tramo de $p$ hasta $v_i$ es mínimo. Con la cota superior, $d[v_i] = \delta(s, v_i)$, y no vuelve a cambiar.

∎

No importa cuántas relajaciones inútiles se hagan: basta que las aristas de cada camino mínimo se relajen alguna vez en orden. Los algoritmos que siguen son estrategias para garantizarlo gastando lo menos posible.

## Dijkstra con una cola de prioridad y su demostración de corrección

El algoritmo que Edsger Dijkstra publicó en 1959 sirve cuando ningún peso es negativo. Divide los vértices en **definitivos**, cuya distancia ya se conoce, y **pendientes**. En cada paso toma el pendiente con menor $d$, lo declara definitivo y relaja las aristas que salen de él. Es un algoritmo voraz (*greedy*, capítulo 11): elige lo mejor del momento y nunca se arrepiente.

Para encontrar rápido al pendiente con menor $d$ se usa una **cola de prioridad** (*priority queue*), el montículo (*heap*) del [capítulo 7](https://aaramirez.github.io/algoritmos/07-monticulos.html):

```
import heapq

def dijkstra(ady, s):
    dist = {v: float("inf") for v in ady}
    dist[s], padre = 0, {s: None}
    monticulo, definitivos = [(0, s)], set()
    while monticulo:
        d, u = heapq.heappop(monticulo)      # el pendiente con menor distancia
        if u in definitivos:                 # una copia vieja de u: se ignora
            continue
        definitivos.add(u)
        for v, w in ady[u]:
            if d + w < dist[v]:              # relajar (u, v)
                dist[v], padre[v] = d + w, u
                heapq.heappush(monticulo, (dist[v], v))
    return dist, padre
```

El módulo `heapq` de Python no tiene la operación de disminuir una llave, así que cuando $d[v]$ baja se inserta una copia nueva de $v$ y la vieja se descarta cuando sale. Es el **borrado perezoso** (*lazy deletion*) que el capítulo 7 describe junto a `disminuir_llave`.

Desde Puerto, los barrios salen en el orden de su distancia, y dos estimaciones bajan en el camino: San Rafael, de 11 a 8, y Los Cedros, de 12 a 11.

*Diagrama: **Dijkstra desde Puerto, paso a paso.** Cada fila es una extracción del montículo: a la izquierda, el barrio que sale y su distancia; en el medio, las estimaciones de los ocho barrios después de relajar sus avenidas (azul si ya es definitiva, naranja si bajó en ese paso, ∞ si todavía no se alcanzó); a la derecha, lo que queda en el montículo. San Rafael baja de 11 a 8 en el paso 4 y Los Cedros de 12 a 11 en el paso 6. Las entradas tachadas son copias viejas que se ignoran al salir.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-3))

> **Laboratorio interactivo: Mapa de reparto: elige origen y destino y mira a Dijkstra expandir nodos, con las distancias tentativas**
>
> Pulsa «Un paso» y sigue el montículo y la tabla: cada paso saca un barrio o relaja una de sus avenidas, y la lectura de abajo explica la cuenta. Cuando sale el destino, aparece su ruta. Después elige otro origen o destino, o pon una avenida en obras y cambia su largo: ¿cuánto tiene que crecer C–D para que la ruta a Los Cedros cambie? ¿Cuántas relajaciones hay siempre al final, y por qué son 2E?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-1

**Teorema 9.4** (corrección de Dijkstra). Si todos los pesos son no negativos, cuando Dijkstra declara definitivo a un vértice $u$ vale $d[u] = \delta(s, u)$. En particular, al terminar, $d[v] = \delta(s, v)$ para todo $v$, y los padres forman un árbol de caminos mínimos.

**Idea:** si el primer vértice que sale con un valor equivocado tuviera un camino más corto, ese camino cruzaría la frontera por un vértice que ya tenía su distancia correcta y que es más barato, y ese vértice habría salido antes.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dijkstra).** Supón que no, y sea $u$ el primer vértice que sale con $d[u] \ne \delta(s, u)$; por la cota superior, $d[u] > \delta(s, u)$, así que $\delta(s,u) < \infty$ y hay un camino mínimo $p$ de $s$ a $u$. Además $u \ne s$, porque $s$ sale primero con $d[s] = 0$. En el momento en que $u$ sale, $s$ es definitivo y $u$ no, así que $p$ tiene una primera arista $(x, y)$ con $x$ definitivo e $y$ pendiente. Como $x$ salió antes que $u$, por la elección de $u$ tenía $d[x] = \delta(s, x)$, y al salir relajó $(x, y)$. Por la relajación de caminos, $d[y] = \delta(s, y)$.

Como $y$ está antes que $u$ en $p$ y **ningún peso es negativo**, $\delta(s, y) \le \delta(s, u)$. Entonces

$$
d[y] = \delta(s, y) \le \delta(s, u) < d[u].
$$

Pero $u$ salió del montículo cuando $y$ también estaba pendiente, así que $d[u] \le d[y]$. Las dos desigualdades se contradicen. Los padres forman un árbol porque cada vértice alcanzable distinto de $s$ tiene exactamente un padre, que salió antes que él, y siguiéndolos se llega a $s$ por un camino de peso $d[v] = \delta(s,v)$.

∎

La demostración usa que los pesos no son negativos en un solo lugar, $\delta(s, y) \le \delta(s, u)$, y esa línea es la que se rompe en la sección siguiente.

**Costo.** Cada vértice sale una vez como definitivo y cada arista se relaja una vez desde cada extremo. Con el montículo binario y borrado perezoso hay a lo sumo $|E| + 1$ inserciones y otras tantas extracciones, de $O(\log |E|) = O(\log |V|)$ cada una: en total, $O((|V| + |E|) \log |V|)$. La versión original buscaba el mínimo recorriendo un arreglo, en $O(|V|^2)$, que gana cuando el grafo es denso. Con los montículos de Fibonacci (*Fibonacci heaps*), que disminuyen una llave en $O(1)$ amortizado, baja a $O(|E| + |V| \log |V|)$; están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

Si solo interesa un destino, Dijkstra puede parar en cuanto ese destino sale del montículo: su distancia ya es definitiva.

### Práctica (en la terminal): Dijkstra sobre Ciudad Ejemplo, comprobado con networkx

Vas a programar Dijkstra con `heapq`, calcular las rutas desde el depósito y compararlas con la biblioteca networkx. Después vas a cerrar una avenida y ver qué rutas cambian. Crea la carpeta del curso con un entorno virtual (si ya la tienes de otro capítulo, basta con entrar, activarlo e instalar networkx):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\algoritmos
cd $HOME\algoritmos
python -m venv .venv
.venv\Scripts\activate
pip install networkx

# macOS y Linux
mkdir -p ~/algoritmos
cd ~/algoritmos
python3 -m venv .venv
source .venv/bin/activate
pip install networkx
```

1. Guarda este programa como `caminos.py`:

```
"""Caminos mínimos desde el depósito de Tienda Ejemplo, en Puerto (Ciudad Ejemplo).

Dijkstra con un montículo binario (heapq) y la comprobación con networkx.
Uso: python caminos.py
"""
import heapq

BARRIOS = {"P": "Puerto", "C": "Centro", "M": "Mirador", "V": "La Vega",
           "D": "El Prado", "R": "San Rafael", "E": "Los Cedros", "B": "Bellavista"}
AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]

def adyacencia(avenidas):
    ady = {v: [] for v in BARRIOS}
    for u, v, km in avenidas:
        ady[u].append((v, km))
        ady[v].append((u, km))             # las avenidas son de doble sentido
    return ady

def dijkstra(ady, s):
    """Devuelve (dist, padre, extracciones, relajaciones)."""
    dist = {v: float("inf") for v in ady}
    padre = {s: None}
    dist[s] = 0
    monticulo, definitivos = [(0, s)], set()
    extracciones = relajaciones = 0
    while monticulo:
        d, u = heapq.heappop(monticulo)
        if u in definitivos:               # copia vieja: u ya salió con una distancia menor
            continue
        definitivos.add(u)
        extracciones += 1
        for v, km in ady[u]:
            relajaciones += 1
            if d + km < dist[v]:           # relajar la arista u-v
                dist[v] = d + km
                padre[v] = u
                heapq.heappush(monticulo, (dist[v], v))
    return dist, padre, extracciones, relajaciones

def ruta(padre, v):
    camino = []
    while v is not None:
        camino.append(v)
        v = padre[v]
    return "-".join(reversed(camino))

if __name__ == "__main__":
    import networkx as nx
    dist, padre, ext, rel = dijkstra(adyacencia(AVENIDAS), "P")
    print("Desde el depósito en Puerto:")
    for v in sorted(dist, key=dist.get):
        print(f"  {BARRIOS[v]:<11} {dist[v]:>3} km   {ruta(padre, v)}")
    print(f"{ext} extracciones y {rel} relajaciones (2E = {2 * len(AVENIDAS)})")

    G = nx.Graph()
    G.add_weighted_edges_from(AVENIDAS, weight="km")
    print("networkx da las mismas distancias:", nx.single_source_dijkstra_path_length(G, "P", weight="km") == dist)

    # Una obra cierra la avenida Centro-El Prado: ¿qué rutas cambian?
    sin_cd = [a for a in AVENIDAS if {a[0], a[1]} != {"C", "D"}]
    dist2, padre2, _, _ = dijkstra(adyacencia(sin_cd), "P")
    for v in BARRIOS:
        if dist2[v] != dist[v]:
            print(f"Sin la avenida C-D, {BARRIOS[v]} pasa de {dist[v]} a {dist2[v]} km: {ruta(padre2, v)}")
```

2. Córrelo:

```
# Windows
python caminos.py

# macOS y Linux
python3 caminos.py
```

**Qué observar:** las distancias y las rutas son las de la figura, hay 8 extracciones y 28 relajaciones (el doble de las 14 avenidas) y networkx confirma los números. Al cerrar Centro–El Prado solo cambian El Prado, a 9 km por La Vega, y Los Cedros, a 12 por Bellavista: una obra en una avenida del árbol solo cambia las rutas del subárbol que cuelga de ella.

## Pesos negativos: Bellman-Ford y la detección de ciclos negativos

Los kilómetros nunca son negativos, pero los costos sí pueden serlo. Supón que el área de reparto mide cada tramo en costo neto (combustible menos lo que se cobra) y que el tramo de Mirador a Centro incluye recoger una devolución que la tienda cobra: su costo neto es de **−2**. El tramo tiene sentido, de Mirador hacia Centro, así que el grafo ahora es **dirigido** y sus aristas son **arcos** (*arcs*).

Con un arco negativo, Dijkstra falla. En el grafo de la figura, Centro sale con 3 antes que Mirador, que tiene 4. Cuando sale Mirador y relaja M→C, ofrece $4 - 2 = 2 < 3$, pero Centro ya es definitivo, y el error se arrastra a La Vega y a El Prado: un camino puede abaratarse **después** de pasar por un vértice más caro.

En un grafo no dirigido, una arista negativa ya es un ciclo negativo: se va y se vuelve por ella. Por eso los pesos negativos se estudian en grafos dirigidos.

El algoritmo de **Bellman-Ford** no elige un orden inteligente: relaja **todos** los arcos, en cualquier orden, y repite la ronda $|V| - 1$ veces. Después hace una ronda más de control.

```
def bellman_ford(vertices, arcos, s):
    dist = {v: float("inf") for v in vertices}
    dist[s] = 0
    for ronda in range(len(vertices) - 1):
        for u, v, w in arcos:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    hay_ciclo = any(dist[u] + w < dist[v] for u, v, w in arcos)   # ronda de control
    return dist, hay_ciclo
```

Lo encontraron por separado Shimbel (1955), Ford (1956), Bellman (1958) y Moore (1959).

**Teorema 9.5** (corrección de Bellman-Ford). Si desde $s$ no se alcanza ningún ciclo de peso negativo, después de $|V| - 1$ rondas vale $d[v] = \delta(s, v)$ para todo $v$ y la ronda de control no mejora nada. Si desde $s$ se alcanza un ciclo negativo, la ronda de control mejora algún $d[v]$.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-bellman-ford).** *Sin ciclos negativos.* Sea $v$ alcanzable y sea $p = v_0 \dots v_k$ un camino mínimo simple de $s$ a $v$, con $k \le |V| - 1$. La ronda $i$ relaja todos los arcos, entre ellos $(v_{i-1}, v_i)$: los arcos de $p$ se relajan en orden, uno por ronda, y por la relajación de caminos, tras la ronda $k$ vale $d[v] = \delta(s, v)$. Si $v$ no es alcanzable, $d[v]$ sigue en $\infty$ por la cota superior. Como entonces $d[v] = \delta(s,v)$ para todo $v$ y la desigualdad triangular vale, ninguna relajación de control mejora nada.

*Con un ciclo negativo.* Sea $c = v_0 v_1 \dots v_k$, con $v_k = v_0$, un ciclo alcanzable con $\sum_{i=1}^{k} w(v_{i-1}, v_i) < 0$; tras las $|V|-1$ rondas, sus $d[v_i]$ son finitos. Si la ronda de control no mejorara nada, valdría $d[v_i] \le d[v_{i-1}] + w(v_{i-1}, v_i)$ para cada $i$. Sumando las $k$ desigualdades, como cada vértice del ciclo aparece una vez a cada lado,

$$
\sum_{i=1}^{k} d[v_i] \le \sum_{i=1}^{k} d[v_{i-1}] + \sum_{i=1}^{k} w(v_{i-1}, v_i) \quad\Longrightarrow\quad 0 \le \sum_{i=1}^{k} w(v_{i-1}, v_i),
$$

lo que contradice que el ciclo es negativo.

∎

Hay $|V|$ rondas de $|E|$ relajaciones: el costo es $O(|V|\,|E|)$, mucho más que Dijkstra. Si una ronda completa no cambió nada, se puede parar. El orden de los arcos importa para la velocidad, no para la corrección.

*Diagrama: **Un arco negativo.** A la izquierda, el grafo dirigido con el tramo M→C de costo −2. Junto a cada vértice, lo que calcula Dijkstra y la distancia correcta: Dijkstra deja Centro en 3, La Vega en 7 y El Prado en 9, y lo correcto es 2, 6 y 8. A la derecha, Bellman-Ford con los arcos en el peor orden posible, del último al primero. Cada ronda alarga en un arco los caminos que ya son correctos (en naranja, lo que cambió): el camino P→M→C→V→D tiene cuatro arcos y queda listo en la ronda 4. La ronda de control, en verde, no cambia nada.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-4))

> **Laboratorio interactivo: Pon una arista negativa y mira a Dijkstra equivocarse y a Bellman-Ford acertar**
>
> Mueve el costo del tramo M→C y pulsa «Hasta el final»: la tabla de abajo compara a los dos algoritmos con la respuesta correcta. ¿Desde qué valor se equivoca Dijkstra, y por qué justo desde ahí? Después marca el tramo de vuelta C→M y deja el costo de M→C en −2: aparece un ciclo negativo; mira qué dice la ronda de control. Avanza con «Un paso de cada uno» para ver en qué ronda se estabiliza Bellman-Ford con estos arcos, que están en el orden favorable.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-3

Bellman-Ford tiene una virtud que Dijkstra no tiene: cada vértice puede hacer su parte solo con lo que le cuentan sus vecinos. Esa versión distribuida es la base del enrutamiento por **vector distancia** (*distance vector*) de la última sección.

## Caminos mínimos en un grafo acíclico en tiempo lineal

Si el grafo dirigido no tiene ciclos, es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG), y hay un orden que garantiza la relajación de caminos sin repetir nada: el **orden topológico** (*topological order*) del capítulo 8, en el que cada arco va de un vértice anterior a uno posterior. Se recorren los vértices en ese orden y se relajan los arcos que salen de cada uno, una sola vez.

```
def caminos_en_dag(orden_topologico, sucesores, s):
    dist = {v: float("inf") for v in orden_topologico}
    dist[s] = 0
    for u in orden_topologico:
        for v, w in sucesores[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    return dist
```

**Teorema 9.6** (caminos mínimos en un grafo acíclico). En un grafo dirigido acíclico, con pesos de cualquier signo, el algoritmo anterior termina con $d[v] = \delta(s, v)$ para todo $v$, en tiempo $\Theta(|V| + |E|)$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dag).** Sin ciclos no hay ciclos negativos, así que las distancias están bien definidas. Si $v$ es alcanzable, sea $p = v_0 \dots v_k$ un camino mínimo de $s$ a $v$. En el orden topológico, $v_0, v_1, \dots, v_k$ aparecen en ese orden, y el algoritmo relaja $(v_{i-1}, v_i)$ cuando procesa $v_{i-1}$: los arcos de $p$ se relajan en orden, y por la relajación de caminos $d[v] = \delta(s,v)$. Si no es alcanzable, sigue en $\infty$. El orden topológico cuesta $\Theta(|V| + |E|)$ con una búsqueda en profundidad (*depth-first search*, DFS), y el recorrido mira cada vértice y cada arco una vez.

∎

El mismo recorrido da el **camino más largo**, que en un grafo general es tan difícil como los problemas del capítulo 14 (cambiar los signos crea ciclos negativos). Sin ciclos basta usar `max` en lugar de `min`.

Así se calcula el **camino crítico** (*critical path*) de un proyecto. Las nueve tareas de un pedido, con las dependencias del capítulo 8, tienen cada una su duración. Una tarea empieza cuando terminan todas las que la preceden, así que su inicio más temprano es el camino más largo que llega a ella. Un solo recorrido en orden topológico da **28 minutos**, por pago, reservar, recoger, empacar, despachar y notificar: acortar la factura no adelanta nada; acortar la recogida en bodega, sí. Es el **método del camino crítico** (*Critical Path Method*, CPM) de planificación de proyectos, tema de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

*Diagrama: **El camino crítico de un pedido.** Las nueve tareas como un grafo acíclico: cada arco sale de una tarea que tiene que terminar antes de que empiece la otra, y pesa lo que dura la tarea de la que sale. En cada recuadro, la duración y el minuto más temprano en que la tarea puede empezar, que es el camino más largo que llega a ella. El camino crítico, en rosa, suma 2 + 1 + 12 + 8 + 4 + 1 = 28 minutos. Abajo, el orden topológico con que se recorre.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-5))

Es también la programación dinámica del capítulo 12 vista de otro modo: llenar la tabla en orden topológico es calcular caminos mínimos, o máximos, en el grafo acíclico de los subproblemas.

## Todos los pares: Floyd-Warshall

Para recorridos con varias paradas, el área de reparto necesita la distancia entre **cada par** de barrios. Una opción es correr Dijkstra desde cada vértice, con costo $O(|V|(|V| + |E|)\log |V|)$. Otra, que admite pesos negativos y es muy corta de programar, es el algoritmo de **Floyd-Warshall**, que publicó Robert Floyd en 1962 sobre una idea de Stephen Warshall, del mismo año, para la clausura transitiva (*transitive closure*), saber quién alcanza a quién; Bernard Roy había llegado a lo mismo en 1959.

Numera los vértices $1, \dots, n$ y llama $d_k(i, j)$ al largo del camino mínimo de $i$ a $j$ cuyos vértices **intermedios** están todos en $\{1, \dots, k\}$. Con $k = 0$ no se permite ningún intermedio: $d_0(i, j)$ es $w(i, j)$ si hay arista, 0 si $i = j$ e $\infty$ si no. Con $k = n$ se permite todo, y $d_n(i, j) = \delta(i, j)$.

**Teorema 9.7** (recurrencia de Floyd-Warshall). Si el grafo no tiene ciclos negativos, para $k \ge 1$:

$$
d_k(i, j) = \min\big(d_{k-1}(i, j),\ d_{k-1}(i, k) + d_{k-1}(k, j)\big).
$$

**Demostración · [Teorema 9.7](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-floyd).** Sea $p$ un camino mínimo de $i$ a $j$ con intermedios en $\{1, \dots, k\}$; sin ciclos negativos, se puede tomar simple. Si $k$ no es un intermedio de $p$, todos sus intermedios están en $\{1, \dots, k-1\}$ y $w(p) = d_{k-1}(i,j)$. Si lo es, aparece una sola vez y parte a $p$ en un tramo de $i$ a $k$ y otro de $k$ a $j$, los dos con intermedios en $\{1, \dots, k-1\}$; por cortar y pegar, cada tramo es mínimo en su clase y $w(p) = d_{k-1}(i,k) + d_{k-1}(k,j)$. Así $d_k(i,j)$ es uno de los dos términos. Y es el menor, porque cada término es el peso de un paseo de $i$ a $j$ con intermedios en $\{1, \dots, k\}$, y sin ciclos negativos un paseo no pesa menos que el camino simple que contiene.

∎

El programa es la recurrencia con tres ciclos anidados, y el de afuera es $k$:

```
for k in vertices:                # permitir k como intermedio
    for i in vertices:
        for j in vertices:
            if D[i][k] + D[k][j] < D[i][j]:
                D[i][j] = D[i][k] + D[k][j]
```

Basta una sola matriz, que se reescribe en el lugar: durante la vuelta $k$, la fila y la columna de $k$ no cambian, porque $D[k][k] = 0$. El costo es $\Theta(|V|^3)$ en tiempo y $\Theta(|V|^2)$ en memoria, sin importar cuántas aristas haya. Y detecta ciclos negativos: hay uno si y solo si al final algún $D[i][i]$ es negativo.

*Diagrama: **Dos vueltas de Floyd-Warshall en Ciudad Ejemplo.** La matriz después de la vuelta k = C (izquierda) y de la vuelta k = V (derecha), en el orden P, C, M, V, D, R, E, B. En azul, la fila y la columna de k, que no cambian en su vuelta; en naranja, las casillas que bajan, con el valor viejo y el nuevo. Con Centro como intermedio aparecen cinco pares que seguían en ∞, como P–V = 3 + 4 = 7; con La Vega bajan tres que ya tenían valor, como C–R, de 9 a 8. La vuelta k = P, antes, había agregado B–C = 9 y B–M = 10.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-7))

En Ciudad Ejemplo, la tabla completa es esta (simétrica, porque las avenidas son de doble sentido); la fila de Puerto repite las distancias de Dijkstra:

| km | P | C | M | V | D | R | E | B |
|---|---|---|---|---|---|---|---|---|
| **P** Puerto | 0 | 3 | 4 | 7 | 8 | 8 | 11 | 6 |
| **C** Centro | 3 | 0 | 2 | 4 | 5 | 8 | 8 | 9 |
| **M** Mirador | 4 | 2 | 0 | 3 | 5 | 7 | 8 | 9 |
| **V** La Vega | 7 | 4 | 3 | 0 | 2 | 4 | 5 | 6 |
| **D** El Prado | 8 | 5 | 5 | 2 | 0 | 6 | 3 | 8 |
| **R** San Rafael | 8 | 8 | 7 | 4 | 6 | 0 | 5 | 2 |
| **E** Los Cedros | 11 | 8 | 8 | 5 | 3 | 5 | 0 | 6 |
| **B** Bellavista | 6 | 9 | 9 | 6 | 8 | 2 | 6 | 0 |

El par más alejado es Puerto y Los Cedros, a 11 km. El depósito quedó en uno de los extremos de la ciudad: desde La Vega, en cambio, ningún barrio está a más de 7 km.

### Práctica (en la terminal): Bellman-Ford con un tramo negativo y la tabla de todos los pares

Vas a correr Bellman-Ford sobre el grafo del tramo con devolución, con y sin ciclo negativo, y a calcular con Floyd-Warshall la tabla de distancias de la ciudad. Usa la carpeta `algoritmos` con el entorno activado y el `caminos.py` de la práctica anterior en la misma carpeta.

1. Guarda este programa como `todos_los_pares.py`:

```
"""Bellman-Ford con un tramo negativo y Floyd-Warshall para todos los pares de barrios.

Usa caminos.py (la práctica anterior). Uso: python todos_los_pares.py
"""
from caminos import AVENIDAS, BARRIOS, adyacencia, dijkstra

INF = float("inf")

def bellman_ford(vertices, arcos, s):
    """Devuelve (dist, rondas hechas, hay ciclo negativo alcanzable)."""
    dist = {v: INF for v in vertices}
    dist[s] = 0
    for ronda in range(1, len(vertices)):          # V - 1 rondas como máximo
        cambio = False
        for u, v, w in arcos:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                cambio = True
        if not cambio:                             # nada cambió: ya son las definitivas
            break
    ciclo = any(dist[u] + w < dist[v] for u, v, w in arcos)   # la ronda de control
    return dist, ronda, ciclo

# Un tramo con bono por recoger una devolución: M -> C cuesta -2 (orden de arcos desfavorable)
arcos = [("V", "D", 2), ("C", "V", 4), ("M", "C", -2), ("P", "M", 4), ("P", "C", 3)]
print("Bellman-Ford:", bellman_ford("PCMVD", arcos, "P"))
print("Con la vuelta C -> M de costo 1:", bellman_ford("PCMVD", arcos + [("C", "M", 1)], "P"))

def floyd_warshall(vertices, avenidas):
    D = {(i, j): 0 if i == j else INF for i in vertices for j in vertices}
    for u, v, km in avenidas:
        D[u, v] = D[v, u] = km
    for k in vertices:                             # permitir k como barrio intermedio
        for i in vertices:
            for j in vertices:
                if D[i, k] + D[k, j] < D[i, j]:
                    D[i, j] = D[i, k] + D[k, j]
    return D

orden = "PCMVDREB"
D = floyd_warshall(orden, AVENIDAS)
print("\n    " + " ".join(f"{j:>3}" for j in orden))
for i in orden:
    print(f"{i:>3} " + " ".join(f"{D[i, j]:>3}" for j in orden))
ady = adyacencia(AVENIDAS)
iguales = all(dijkstra(ady, s)[0][t] == D[s, t] for s in orden for t in orden)
print("Coincide con correr Dijkstra desde cada barrio:", iguales)
mas_lejos = max(D, key=D.get)
print(f"El par más alejado: {BARRIOS[mas_lejos[0]]} y {BARRIOS[mas_lejos[1]]}, a {D[mas_lejos]} km")
```

2. Córrelo:

```
# Windows
python todos_los_pares.py

# macOS y Linux
python3 todos_los_pares.py
```

**Qué observar:** con los arcos en el peor orden, Bellman-Ford usa las 4 rondas de la figura y entrega Centro 2, La Vega 6 y El Prado 8. Con el tramo de vuelta, el ciclo M→C→M cuesta −1 y la ronda de control lo delata (`True`); las distancias que imprime no significan nada. La matriz de Floyd-Warshall es la tabla de arriba, coincide con las 8 corridas de Dijkstra, y el par más alejado es Puerto y Los Cedros, a 11 km.

## A*: Dijkstra con una brújula, y cuándo la heurística es admisible

Dijkstra no sabe adónde va: se expande como una mancha de aceite, y si el destino está al este gasta lo mismo explorando el oeste. Cuando se busca la ruta a **un** destino y se sabe algo de la geometría, se puede hacer mejor.

> **Imagínalo así.** Si buscas una dirección en una ciudad que no conoces y ves a lo lejos la torre que está al lado, no recorres todas las calles a la misma distancia de donde estás: prefieres las que te acercan a la torre. No estás seguro de que lleguen (puede haber un río en medio), pero es una buena apuesta. A* es Dijkstra con esa brújula.

El algoritmo **A*** («A estrella», *A-star*) es de Peter Hart, Nils Nilsson y Bertram Raphael (1968), que lo crearon en el Stanford Research Institute (SRI) para que el robot Shakey planificara sus movimientos. Agrega una **heurística** (*heuristic*) $h(v)$, una estimación de lo que falta de $v$ al destino $t$, y ordena el montículo por

$$
f(v) = g(v) + h(v),
$$

donde $g(v)$ es el $d[v]$ de Dijkstra, lo ya recorrido. Todo lo demás es igual. Con $h = 0$, A* **es** Dijkstra.

**Definición 9.8** (heurística admisible y consistente). Una heurística $h$ para el destino $t$ es **admisible** (*admissible*) si nunca sobrestima: $h(v) \le \delta(v, t)$ para todo $v$. Es **consistente** (*consistent*), o monótona, si $h(t) = 0$ y $h(u) \le w(u, v) + h(v)$ para toda arista $(u, v)$: una desigualdad triangular entre la estimación y las aristas.

Toda heurística consistente es admisible: siguiendo un camino mínimo $v = v_0, \dots, v_k = t$ y sumando las desigualdades, $h(v) \le w(v_0, v_1) + \dots + w(v_{k-1}, v_k) + h(t) = \delta(v, t)$. En un mapa de calles, la distancia en línea recta es consistente, porque ninguna calle es más corta que la recta. En una cuadrícula donde solo se avanza en horizontal o en vertical, lo es la **distancia Manhattan** (*Manhattan distance*) $|\Delta x| + |\Delta y|$.

**Teorema 9.9** (A* con heurística consistente). Si los pesos son no negativos y $h$ es consistente, A* devuelve un camino mínimo hasta $t$, y nunca necesita volver a abrir un vértice que ya expandió.

**Idea:** A* es Dijkstra en un grafo con los pesos corregidos por la heurística, y esos pesos no son negativos.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-astar).** Define los **pesos reducidos** $w_h(u, v) = w(u, v) - h(u) + h(v)$. Por la consistencia, $w_h(u, v) \ge 0$. En cualquier camino $p$ de $s$ a $v$ la suma es telescópica: $w_h(p) = w(p) - h(s) + h(v)$. Entre todos los caminos de $s$ a un mismo $v$, los pesos reducidos difieren de los originales en la misma constante $h(v) - h(s)$, así que los caminos mínimos son los mismos, y Dijkstra con $w_h$ mantiene $d_h[v] = d[v] - h(s) + h(v)$. Ordenar por $d_h[v]$ es ordenar por $d[v] + h(v) = f(v)$, porque $h(s)$ es la misma para todos. Entonces A* hace exactamente lo que hace Dijkstra en el grafo con pesos $w_h \ge 0$, y por el [Teorema 9.4](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dijkstra) cada vértice sale con su distancia correcta y sale una sola vez. En particular, $t$.

∎

Una heurística que sobrestima, en cambio, puede hacer que A* se apure y devuelva una ruta más larga que la óptima. Entre $h = 0$ (Dijkstra, sin brújula) y la heurística perfecta $h(v) = \delta(v, t)$, que solo expande la ruta, está todo el arte: cuanto más se acerca $h$ a la distancia real, sin pasarse, menos expande A*.

*Diagrama: **Dijkstra frente a A* en una cuadrícula.** El mismo mapa de 16 por 9 casillas, con una manzana larga en el medio, el origen O a la izquierda y el destino D a la derecha. Dijkstra, a la izquierda, expande 112 casillas: una mancha que crece igual hacia todos lados. A*, con la distancia Manhattan, expande 44, estiradas hacia D y hacia el hueco de abajo. Las dos rutas, en morado, miden 17 cuadras.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-6))

> **Laboratorio interactivo: Dijkstra frente a A*: el mismo mapa, con el número de nodos que explora cada uno**
>
> Pulsa «Reproducir» y mira las dos fronteras crecer en el mismo mapa: el contador de cada lado dice cuántas casillas expandió. Toca el mapa para poner o quitar manzanas, o cambia el selector para mover O o D. Después elige la heurística «Manhattan × 3», que sobrestima, y pulsa «Destino bajo la manzana»: ¿cuántas casillas se ahorra A* y qué precio paga? Con h = 0, ¿en qué se diferencia de Dijkstra?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-2

## Dónde se usan: mapas, enrutadores y videojuegos (el enrutamiento de Internet está en Redes de computadoras)

**Mapas.** En la red vial de un país, con millones de esquinas, un Dijkstra por consulta es demasiado lento. Los navegadores combinan A*, la **búsqueda bidireccional** (*bidirectional search*), que avanza desde los dos extremos, y atajos precalculados, las **jerarquías de contracción** (*contraction hierarchies*), con las que cada consulta explora unos pocos cientos de vértices. Así trabaja OSRM (*Open Source Routing Machine*), el motor de rutas libre de OpenStreetMap.

**Enrutadores.** En los protocolos de **estado de enlace** (*link state*), como OSPF (*Open Shortest Path First*) e IS-IS (*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio), cada router recibe el mapa completo de la red y corre Dijkstra. En los de **vector distancia**, como RIP (*Routing Information Protocol*), cada router solo sabe lo que le dicen sus vecinos, y el cálculo es un Bellman-Ford distribuido. OSPF y RIP están definidos en los [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) y [2453](https://www.rfc-editor.org/rfc/rfc2453) (*Request for Comments*, la serie de normas de Internet). Todo eso está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html).

**Videojuegos y bibliotecas.** Los personajes de un videojuego usan A* sobre una cuadrícula o sobre una **malla de navegación** (*navigation mesh*), polígonos que cubren el suelo transitable. En Python, networkx trae `dijkstra_path`, `bellman_ford_path`, `floyd_warshall` y `astar_path`, y `scipy.sparse.csgraph.shortest_path` los ofrece sobre matrices dispersas.

> **Un caso real.** Dijkstra contó en una entrevista de 2001 que diseñó su algoritmo en 1956, en unos veinte minutos, en la terraza de un café de Ámsterdam, sin lápiz ni papel. Necesitaba un problema que cualquiera entendiera para mostrar la computadora ARMAC, y eligió la ruta más corta entre ciudades de los Países Bajos, sobre un mapa de 64 ciudades. Lo publicó en 1959, en una nota de tres páginas que resolvía también el árbol generador mínimo del capítulo 10. Según él, no tener lápiz lo obligó a evitar toda complicación evitable.

> **En la práctica.** **El área de reparto de la tienda.** Corre Dijkstra desde el depósito cada mañana y cada vez que una obra cierra una avenida, y guarda la tabla de todos los pares para armar recorridos con varias entregas. Pero pasar una vez por cada barrio y volver es otro problema, el del agente viajero: en Ciudad Ejemplo, el mejor recorrido por las avenidas, C–P–B–R–E–D–V–M–C, mide 26 km, y no se conoce un algoritmo eficiente para hallarlo (capítulo 14).

## La idea clave

Una distancia en un grafo ponderado se calcula con estimaciones que empiezan en infinito y solo bajan al **relajar** una arista: si llegar a $v$ por $u$ es mejor, se anota. Si las aristas de cada camino mínimo se relajan alguna vez en orden, las estimaciones llegan a la distancia exacta, y los algoritmos difieren en ese orden. **Dijkstra** relaja desde el vértice pendiente más cercano, sin pesos negativos, en $O((V + E)\log V)$ con un montículo. **Bellman-Ford** relaja todo $V - 1$ veces, en $O(VE)$, y delata los ciclos negativos con una ronda más. En un **grafo acíclico** basta el orden topológico, en tiempo lineal, y sirve para el camino crítico. **Floyd-Warshall** agrega un intermedio por vez y da todos los pares en $\Theta(V^3)$. **A*** suma una estimación consistente de lo que falta y explora menos sin perder la ruta óptima. Todos los algoritmos de caminos mínimos relajan aristas; difieren en el orden en que lo hacen.

## Pruébate

### Pruébate

- **En el Dijkstra desde Puerto, ¿cuántas veces entra San Rafael al montículo y con qué valores?**
  Respuesta: Dos: con 11, cuando sale Mirador (4 + 7), y con 8, cuando sale Bellavista (6 + 2). La copia de 11 sale después de Los Cedros y se descarta porque San Rafael ya es definitivo.
- **¿Qué línea de la demostración de Dijkstra usa que los pesos no son negativos?**
  Respuesta: La que dice que $\delta(s, y) \le \delta(s, u)$ porque $y$ está antes que $u$ en un camino mínimo. Con un arco negativo después de $y$, el camino puede abaratarse más adelante y esa desigualdad falla.
- **Si a todos los pesos se les suma la misma constante para que ninguno sea negativo, ¿se puede usar Dijkstra?**
  Respuesta: No: un camino de $k$ aristas sube $k$ veces la constante, así que se castigan los caminos con más aristas y el mínimo puede cambiar. En el grafo del tramo M→C con −2, sumar 2 a todo hace que P→C (5) le gane a P→M→C (6 + 0 = 6), cuando en realidad P→M→C es mejor (2 < 3).
- **¿Por qué Bellman-Ford hace $|V| - 1$ rondas y no menos?**
  Respuesta: Porque un camino mínimo simple puede tener hasta $|V| - 1$ arcos, y en el peor orden de los arcos cada ronda solo garantiza un arco más. Si una ronda no cambia nada, se puede parar antes.
- **En Floyd-Warshall, ¿por qué el ciclo de $k$ tiene que ser el de afuera?**
  Respuesta: Porque $d_k$ se calcula a partir de $d_{k-1}$ completa: antes de permitir el intermedio $k$, todas las distancias con intermedios en $\{1, \dots, k-1\}$ tienen que estar listas. Con $k$ adentro, se combinarían caminos que todavía no son mínimos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se detecta una oportunidad de arbitraje entre monedas con Bellman-Ford, y por qué hace falta tomar el logaritmo de los tipos de cambio?
   Pista: busca «currency arbitrage negative cycle Bellman-Ford logarithm».
2. ¿Qué hace el algoritmo de Johnson para calcular todos los pares con pesos negativos usando Dijkstra, y qué papel cumple Bellman-Ford en él?
   Pista: busca «Johnson's algorithm reweighting potential».
3. ¿Qué es la técnica ALT (A*, *landmarks* y desigualdad triangular) y cómo elige sus puntos de referencia?
   Pista: busca «Goldberg Harrelson 2005 computing the shortest path A* meets graph theory».
4. ¿Qué es el problema de la cuenta al infinito (*count to infinity*) en RIP y cómo lo mitiga el horizonte dividido (*split horizon*)?
5. ¿Qué es el algoritmo de Thorup (1999) y en qué modelo calcula caminos mínimos desde un origen en tiempo lineal?
   Pista: busca «Thorup undirected single-source shortest paths linear time».

## Para saber más

### Para saber más

- [A note on two problems in connexion with graphs](https://doi.org/10.1007/BF01386390) · el artículo original de Dijkstra, de 1959, en inglés
- [Introduction to the A* Algorithm](https://www.redblobgames.com/pathfinding/a-star/introduction.html) · la explicación interactiva de Red Blob Games, de BFS a Dijkstra y A* en cuadrículas, en inglés
- [Shortest Paths, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/08-sssp.pdf) · el capítulo de caminos mínimos desde un origen de su libro gratuito, con Dijkstra, Bellman-Ford y grafos acíclicos, en inglés
- [Shortest Paths en networkx](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html) · la documentación de los algoritmos de caminos mínimos de la biblioteca, en inglés
