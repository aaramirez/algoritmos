---
titulo: "Árboles generadores mínimos y unión-búsqueda"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/algoritmos/10-arboles-generadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Árboles generadores mínimos y unión-búsqueda

*Tienda Ejemplo tiene el depósito de Puerto y siete bodegas de barrio en Ciudad Ejemplo, y quiere unirlos con lanzaderas diarias por las avenidas, gastando lo menos posible. De los 56 km de avenidas le bastan 19. Este capítulo demuestra por qué, con la propiedad del corte, y construye la red con tres algoritmos voraces: Kruskal, con la estructura de unión-búsqueda; Prim, con un montículo, y Borůvka, que se reparte entre muchos procesadores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/10-arboles-generadores.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: tender la red de bodegas al menor costo

El depósito de Tienda Ejemplo está en Puerto, y desde allí salen los repartos del capítulo 9. Para entregar más rápido, la tienda abrió una **bodega de barrio** en cada uno de los otros siete barrios de Ciudad Ejemplo. Cada mañana la mercancía tiene que llegar a todas, y para eso el área de reparto contrata **lanzaderas**: una camioneta que va y viene por una avenida entre las bodegas de sus extremos. Cada una cuesta según los km de su avenida, y la mercancía puede hacer transbordo en cualquier bodega.

La pregunta es qué avenidas cubrir. Con las 14 se gastan 56 km, y sobra mucho: si de Centro se llega a Mirador y de Mirador a La Vega, una lanzadera directa de Centro a La Vega es un lujo. Lo que se necesita es que desde Puerto se llegue a todas las bodegas, por el camino que sea, con el menor total de kilómetros.

> **Imagínalo así.** Piensa en unir con mangueras ocho tanques de agua. No importa por cuántos tanques pase el agua para llegar a uno, solo que llegue, y cada metro de manguera cuesta. Nunca vale la pena cerrar un circuito: si el agua ya llega de A a C pasando por B, una manguera de A a C no agrega nada. Y hay una regla de bolsillo: si divides los tanques en dos bandos, la manguera más corta entre los dos bandos siempre sirve.

En el lenguaje del capítulo 8, la ciudad es un **grafo no dirigido con pesos** (*weighted undirected graph*) $G = (V, E)$: 8 vértices, 14 aristas y un peso $w(e) > 0$ por arista, los km. Un subconjunto de aristas que conecta todos los vértices y no tiene ciclos es un **árbol generador** (*spanning tree*): tiene exactamente $|V| - 1$ aristas, 7 en la ciudad. Un **árbol generador mínimo** (*minimum spanning tree*, AGM o MST) es uno de peso total mínimo. Como los pesos son positivos, la red más barata que conecta todo es siempre un árbol: si tuviera un ciclo, quitar una arista del ciclo la dejaría conectada y más barata. La teoría de los árboles está en [Matemáticas discretas, cap. 10](https://aaramirez.github.io/matematicas-discretas/10-arboles.html).

La ciudad tiene 1.122 árboles generadores, y probarlos todos no es un método: un grafo completo (*complete graph*, con una arista entre cada par de vértices) de $n$ vértices tiene $n^{n-2}$ (la fórmula de Cayley), más de $10^{40}$ con 30 vértices. Los algoritmos de este capítulo encuentran el mínimo en tiempo $O(E \log V)$, y en la ciudad dan **19 km**: C–M, V–D, R–B, C–P, M–V, D–E y V–R, la misma red de fibra mínima de Matemáticas discretas con otro nombre.

*Diagrama: **Árbol generador mínimo frente a árbol de caminos mínimos.** Los dos usan 7 de las 14 avenidas y llegan al depósito de Puerto y a las siete bodegas de barrio. A la izquierda, en verde, el árbol generador mínimo: 19 km de lanzaderas en total. A la derecha, en azul, el árbol de caminos mínimos desde el depósito de Puerto que calculó Dijkstra en el capítulo 9: 27 km. Junto a cada barrio, la distancia desde Puerto siguiendo las lanzaderas del árbol: en el mínimo, Bellavista queda a 14 km; en el de caminos mínimos, a 6.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-1))

Son dos problemas distintos que se confunden con facilidad. El árbol de caminos mínimos minimiza la distancia **de cada bodega al depósito**; el árbol generador mínimo, la **suma** de las avenidas, sin preocuparse de cuánto viaja cada paquete. El mínimo ahorra 8 km de lanzaderas, pero lleva la mercancía de Bellavista por un rodeo de 14 km.

## La propiedad del corte y la del ciclo

Todos los algoritmos del capítulo son **voraces** (*greedy*): agregan la arista que parece mejor en ese momento y nunca se arrepienten. Que esa elección local no arruine la solución global hay que demostrarlo (el capítulo 11 trata eso), y aquí basta un teorema.

Un **corte** (*cut*) de $G$ es una partición de los vértices en dos grupos, $S$ y $V \setminus S$. Una arista **cruza** el corte si tiene un extremo en cada grupo. Un corte **respeta** un conjunto de aristas $A$ si ninguna arista de $A$ lo cruza. Y una arista que cruza el corte es **ligera** (*light edge*) si ninguna otra arista que lo cruza pesa menos.

**Teorema 10.1** (propiedad del corte). Sea $A$ un conjunto de aristas contenido en algún árbol generador mínimo de $G$. Sea $(S, V \setminus S)$ un corte que respeta $A$ y sea $e$ una arista ligera que lo cruza. Entonces $A \cup \{e\}$ también está contenido en algún árbol generador mínimo.

**Demostración · [Teorema 10.1](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-corte).** **Idea:** un intercambio. Si el árbol mínimo que contiene a $A$ no usa $e$, se le cambia por $e$ una arista suya que cruza el mismo corte, y el peso no sube.

Sea $T$ un árbol generador mínimo con $A \subseteq T$. Si $e \in T$, no hay nada que probar. Si no, sea $e = uv$ con $u \in S$ y $v \notin S$. En $T$ hay un único camino de $u$ a $v$; empieza en $S$ y termina fuera, así que alguna arista $f$ de ese camino cruza el corte. Como el corte respeta $A$, $f \notin A$. Sea $T' = T - f + e$. Quitar $f$ parte a $T$ en dos pedazos, uno con $u$ y otro con $v$ (porque $f$ estaba en su único camino), y $e$ los vuelve a unir: $T'$ es conexo, tiene $|V| - 1$ aristas y es un árbol generador. Como $e$ es ligera, $w(e) \le w(f)$, así que $w(T') = w(T) - w(f) + w(e)$ es a lo sumo $w(T)$. Entonces $T'$ también es mínimo, y contiene a $A \cup \{e\}$ porque $f \notin A$. $\blacksquare$

∎

Con $A = \varnothing$ dice algo fácil de recordar: **la arista más liviana de cualquier corte está en algún árbol mínimo**, y si es la única más liviana, está en todos. La versión con $A$ es la que usan los algoritmos: si lo elegido es parte de una solución óptima, agregar una arista ligera de un corte que no lo atraviesa la mantiene así. Esa arista se llama **segura** (*safe edge*).

La segunda propiedad mira los ciclos en lugar de los cortes, y sirve para descartar.

**Teorema 10.2** (propiedad del ciclo). Sea $C$ un ciclo de $G$ y sea $e$ una arista de $C$ estrictamente más pesada que todas las demás aristas de $C$. Entonces ningún árbol generador mínimo contiene a $e$.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-ciclo).** Supón que un árbol mínimo $T$ contiene a $e = uv$. Quitar $e$ parte a $T$ en dos pedazos, con $u$ de un lado y $v$ del otro: es un corte. El resto del ciclo, $C - e$, es un camino de $u$ a $v$, así que alguna de sus aristas, $f$, cruza ese corte. Entonces $T - e + f$ es un árbol generador de peso $w(T) - w(e) + w(f)$, menor que $w(T)$ porque $w(f) < w(e)$. Eso contradice que $T$ sea mínimo. $\blacksquare$

∎

*Diagrama: **Las dos propiedades en la ciudad.** A la izquierda, el corte que pone a Puerto, Centro y Mirador de un lado (zona azul) y a los otros cinco barrios del otro. Lo cruzan cinco avenidas, en ámbar: C–V de 4 km, C–D de 5, P–B de 6, M–V de 3 y M–R de 7. La más liviana, M–V, en verde, es la única de 3 km del corte, así que está en todo árbol mínimo. A la derecha, el ciclo Centro – Mirador – La Vega, con avenidas de 2, 3 y 4 km: la más pesada, C–V, punteada en rosa, no está en ningún árbol mínimo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-2))

Las dos propiedades son espejos: el corte dice qué arista **entra** con seguridad; el ciclo, cuál **sale**. Si todos los pesos fueran distintos, el árbol mínimo sería único (un buen ejercicio con el corte). En la ciudad hay empates, pero ninguno obliga a elegir: el árbol de 19 km es único, y el siguiente pesa 20.

## El algoritmo de Kruskal

Joseph Kruskal publicó en 1956 la idea más directa: recorrer las aristas de la más liviana a la más pesada y quedarse con cada una que no cierre un ciclo con las ya elegidas.

```
def kruskal(V, aristas):
    A = []                                       # el bosque que se va formando
    for (u, v, w) in sorted(aristas, key=peso):  # de la más liviana a la más pesada
        if u y v están en árboles distintos de A:
            A.append((u, v, w))                  # la arista une dos árboles
    return A
```

Durante la ejecución, $A$ es un **bosque** (*forest*): varios árboles que se van uniendo, desde un árbol por barrio hasta uno solo.

En la ciudad entran las tres avenidas de 2 km y las tres de 3, y quedan dos árboles, $\{C, M, P, V, D, E\}$ y $\{R, B\}$. C–V se rechaza, porque Centro y La Vega ya están unidos por Mirador; P–M también. V–R une los dos árboles y completa las 7 aristas: 19 km. Las cinco avenidas más largas ni se miran.

*Diagrama: **Kruskal sobre la ciudad.** Arriba, tres momentos del bosque, con un color por árbol. ① Entran las tres avenidas de 2 km y quedan cinco árboles: {C, M}, {V, D}, {R, B} y los barrios solos P y E. ② Entran las tres de 3 km y quedan dos; C–V y P–M, de 4 km, se rechazan (punteadas en rosa) porque sus extremos ya están en el mismo árbol. ③ V–R une los dos árboles: 7 aristas y 19 km. Abajo, las 14 avenidas en el orden en que Kruskal las recorre: siete entran, dos se rechazan y las últimas cinco no se examinan.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-3))

**Teorema 10.3** (corrección y costo de Kruskal). Si $G$ es conexo, Kruskal devuelve un árbol generador mínimo. Con las aristas ordenadas por un algoritmo de comparación y una estructura de unión-búsqueda para la pregunta «¿están en árboles distintos?», tarda $O(E \log V)$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-kruskal).** **Corrección.** El invariante (*invariant*), lo que vale antes de cada vuelta, es: *antes de cada vuelta, $A$ está contenido en algún árbol generador mínimo*. Al inicio $A = \varnothing$ y vale. Supón que vale y que la vuelta acepta $e = uv$, con $u$ y $v$ en árboles distintos de $A$. Sea $S$ el conjunto de vértices del árbol de $u$. El corte $(S, V \setminus S)$ respeta $A$, porque cada arista de $A$ tiene sus dos extremos dentro de un mismo árbol, y $e$ lo cruza. Además $e$ es ligera: si una arista $f$ más liviana cruzara el corte, se habría examinado antes que $e$; si entonces se aceptó, está en $A$ y no cruza el corte; si se rechazó, sus extremos ya estaban en un mismo árbol, y siguen estándolo ahora, así que tampoco cruza. Por la propiedad del corte, $A \cup \{e\}$ está contenido en un árbol mínimo. Las aristas rechazadas no cambian $A$.

Al terminar, $A$ no tiene ciclos (nunca se agregó una arista entre dos vértices de un mismo árbol) y es conexo: si quedaran dos árboles, como $G$ es conexo alguna arista los uniría, y al examinarla se habría aceptado. Así que $A$ es un árbol generador contenido en un árbol mínimo, es decir, es un árbol mínimo.

**Costo.** Ordenar las $E$ aristas cuesta $O(E \log E)$, y como $E \le V^2$, $\log E \le 2 \log V$: es $O(E \log V)$. Después hay a lo sumo $2E$ preguntas de «¿en qué árbol está?» y $V - 1$ uniones, que con la estructura de la próxima sección cuestan $O(E\,\alpha(V))$ en total, menos que el ordenamiento. $\blacksquare$

∎

El cuello de botella de Kruskal es el ordenamiento: si los pesos son enteros pequeños y se ordenan por conteo (*counting sort*, capítulo 3), cuesta casi $O(E)$. Lo que queda es contestar muchas veces, y rápido, si dos vértices ya están conectados.

## Unión-búsqueda con unión por rango y compresión de caminos (la cota de la inversa de Ackermann está en Algoritmos avanzados)

La pregunta de Kruskal es un caso de un problema general: mantener **conjuntos disjuntos** (*disjoint sets*) que se van fusionando. La estructura de **unión-búsqueda** (*union-find*) ofrece tres operaciones:

- `crear(x)`: un conjunto nuevo $\{x\}$;
- `find(x)`: el **representante** del conjunto que contiene a $x$, un elemento cualquiera del conjunto, el mismo para todos sus miembros, que sirve de nombre;
- `union(x, y)`: fusiona los conjuntos de $x$ y de $y$.

En Kruskal, los conjuntos son los árboles del bosque, y la pregunta «¿están en árboles distintos?» es `find(u) != find(v)`.

> **Imagínalo así.** Piensa en una cadena de mando. Cada soldado conoce solo a su superior directo; para saber a qué ejército pertenece, pregunta hacia arriba hasta llegar a un general. Dos soldados están en el mismo ejército si llegan al mismo general, y para unir dos ejércitos basta que un general pase a obedecer al otro. El peligro es que la cadena se vuelva larguísima.

La representación de Bernard Galler y Michael Fischer (1964) es un **bosque** en el que cada elemento apunta a su **padre**, y la raíz, que se apunta a sí misma, es el representante. `find(x)` sube hasta la raíz; `union(x, y)` cuelga una raíz de la otra. Sin más cuidado, las uniones pueden formar una fila, $1 \to 2 \to \cdots \to n$, y entonces $n$ consultas desde el fondo cuestan $\Theta(n^2)$. Hay dos remedios, y se usan juntos.

**Unión por rango** (*union by rank*). Cada raíz guarda su **rango** (*rank*), que empieza en 0 y acota la altura de su árbol. Al unir, la raíz de menor rango cuelga de la de mayor; si empatan, una cuelga de la otra y la de arriba sube su rango en 1.

**Teorema 10.4** (la unión por rango mantiene los árboles bajos). Con unión por rango (y sin compresión), toda raíz de rango $r$ tiene al menos $2^r$ elementos en su árbol, y la altura del árbol es a lo sumo $r$. En consecuencia, con $n$ elementos ningún árbol tiene altura mayor que $\lfloor \log_2 n \rfloor$, y `find` cuesta $O(\log n)$.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-rango).** Por inducción en el número de uniones. Al inicio, cada raíz tiene rango 0, un elemento ($2^0$) y altura 0. Supón que vale antes de unir las raíces $a$ y $b$, de rangos $r_a \ge r_b$, y que $b$ pasa a colgar de $a$.

*Si $r_a > r_b$*, el rango de $a$ no cambia, su árbol solo gana elementos, y la altura nueva es a lo sumo $\max(r_a, r_b + 1) = r_a$, porque los vértices del árbol de $b$ bajan un nivel.

*Si $r_a = r_b = r$*, el rango de $a$ pasa a $r + 1$. El árbol nuevo tiene al menos $2^r + 2^r = 2^{r+1}$ elementos, y su altura es a lo sumo $\max(r, r + 1) = r + 1$.

En los dos casos la afirmación sigue valiendo, y las raíces que no participan no cambian. Como un árbol no puede tener más de $n$ elementos, $2^r \le n$, así que $r \le \log_2 n$, y la altura también. $\blacksquare$

∎

**Compresión de caminos** (*path compression*). Cuando `find(x)` llega a la raíz, ya conoce la respuesta para todo el camino; en una segunda pasada hace que todos apunten directo a la raíz. La compresión no cambia los rangos, que pasan a ser solo cotas de la altura.

```
def find(x):
    raiz = x
    while padre[raiz] != raiz:          # primera pasada: subir hasta la raíz
        raiz = padre[raiz]
    while padre[x] != raiz:             # segunda pasada: comprimir el camino
        padre[x], x = raiz, padre[x]
    return raiz

def union(x, y):
    a, b = find(x), find(y)
    if a == b:
        return False                    # ya estaban en el mismo conjunto
    if rango[a] < rango[b]:
        a, b = b, a
    padre[b] = a                        # la raíz de menor rango cuelga de la de mayor
    if rango[a] == rango[b]:
        rango[a] += 1
    return True
```

*Diagrama: **El bosque de unión-búsqueda de Kruskal en la ciudad.** Cada flecha va de un barrio a su padre, y las raíces (en azul) llevan su rango. ① Después de aceptar M–V: Centro es la raíz de rango 2, con Puerto, Mirador y La Vega debajo, y El Prado cuelga de La Vega; San Rafael es raíz de rango 1, con Bellavista, y Los Cedros está solo. Llega D–E: `find(D)` sube por el camino rosa, D → V → C. ② La compresión deja a El Prado apuntando directo a Centro, y Los Cedros, de rango 0, cuelga de Centro, de rango 2, sin que la altura crezca. Abajo, las reglas de `find` y de `union`.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-4))

Con las dos mejoras juntas, Robert Tarjan demostró en 1975 que $m$ operaciones sobre $n$ elementos cuestan $O(m\,\alpha(n))$, donde $\alpha$ es la **inversa de la función de Ackermann** (*inverse Ackermann function*), que no pasa de 4 para ningún $n$ que quepa en el universo; Michael Fredman y Michael Saks (1989) probaron que no se puede hacer mejor. La demostración, con análisis amortizado (*amortized analysis*), está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

> **Laboratorio interactivo: Kruskal con unión-búsqueda: mira cada arista preguntar si sus extremos ya están conectados y cuáles se rechazan por cerrar un ciclo**
>
> Pulsa «Siguiente arista» y mira los dos paneles a la vez: a la izquierda, la avenida que Kruskal examina; a la derecha, el bosque de unión-búsqueda, con el camino que recorre cada `find` resaltado y el rango sobre cada raíz. Lee abajo los punteros seguidos y la altura del bosque. Después apaga «Unión por rango», «Compresión de caminos» o las dos y repite: ¿cuánto crece la altura? La tabla final hace la misma cuenta con 2.000 elementos, al azar y en el peor caso.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-lab-2

En la ciudad las mejoras apenas se notan: Kruskal sigue 7 punteros en total y el bosque termina con altura 2. Con una fila de 2.000 elementos, la tabla del laboratorio muestra la diferencia: millones de punteros sin mejoras, unos pocos miles con cualquiera de las dos.

La unión-búsqueda sirve para mucho más: detectar ciclos en un grafo que llega arista por arista, contar **componentes conexas** (*connected components*) sin recorrer el grafo, o juntar las cuentas de un mismo cliente cuando dos registros comparten un correo. En Python está en `networkx.utils.UnionFind` y, desde SciPy 1.6, en `DisjointSet` de `scipy.cluster.hierarchy`.

## El algoritmo de Prim con un montículo

Kruskal hace crecer muchos árboles a la vez. El otro enfoque clásico hace crecer **uno solo**, desde un vértice, agregando en cada paso la arista más liviana que sale del árbol. Lo publicó Robert Prim en 1957, en Bell Labs; Vojtěch Jarník lo había descrito en 1930 y Edsger Dijkstra lo redescubrió en 1959.

Su corrección es la propiedad del corte con $S$ igual a los vértices que ya están en el árbol: ese corte respeta las aristas elegidas, y la más liviana que lo cruza es segura. Por inducción, tras $V - 1$ pasos el árbol es mínimo.

Las candidatas viven en un **montículo** (*heap*) de mínimos, el del capítulo 7, ordenado por peso. En la versión **perezosa** (*lazy*), cuando un vértice entra al árbol, sus aristas hacia afuera entran al montículo; al sacar la mínima, si sus dos extremos ya están en el árbol, se descarta.

```
def prim(G, s):
    en_arbol = {s}
    arbol = []
    H = montículo con las aristas (w, s, v) que salen de s
    while len(en_arbol) < |V|:
        (w, u, v) = extraer_min(H)       # la más liviana de las candidatas guardadas
        if v in en_arbol:
            continue                     # copia vieja: ya no cruza el corte
        en_arbol.add(v)
        arbol.append((u, v, w))
        for (w2, v, x) in aristas de v:
            if x not in en_arbol:
                insertar(H, (w2, v, x))
    return arbol
```

En la ciudad, desde el depósito de Puerto, el montículo arranca con C–P (3), P–M (4) y P–B (6). Sale C–P y entra Centro, con sus aristas. Siguen C–M, M–V, V–D y D–E. Luego salen C–V y P–M, de 4 km, con sus dos extremos ya dentro: se descartan. V–R y R–B completan el árbol: nueve extracciones, siete aristas y los mismos 19 km de Kruskal.

*Diagrama: **Prim desde el depósito de Puerto.** A la izquierda, el mapa con el árbol que crece: los números del 1 al 7 dicen en qué orden entra cada avenida, y las punteadas rosas, C–V y P–M, salieron del montículo cuando sus dos extremos ya estaban en el árbol. A la derecha, las nueve extracciones del montículo en orden, con lo que pasa en cada una: siete hacen entrar un barrio nuevo y dos se descartan. El total es el mismo de Kruskal, 19 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-5))

**Teorema 10.5** (costo de Prim con un montículo binario). La versión perezosa de Prim con un montículo binario tarda $O(E \log V)$ y usa $O(E)$ de memoria extra.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-prim).** Cada arista $uv$ entra al montículo a lo sumo dos veces, una cuando entra $u$ y otra cuando entra $v$, así que hay a lo sumo $2E$ inserciones y $2E$ extracciones, y el montículo nunca tiene más de $2E$ elementos. Cada operación cuesta $O(\log E)$ (capítulo 7), y $\log E \le 2 \log V$. El resto del trabajo, revisar las aristas de cada vértice que entra, es $O(V + E)$. En total, $O(E \log V)$. $\blacksquare$

∎

La versión **ansiosa** (*eager*) guarda un solo valor por vértice, la arista más liviana que lo une al árbol, y lo baja con disminuir llave; con montículos de Fibonacci (*Fibonacci heaps*; Fredman y Tarjan, 1984) cuesta $O(E + V \log V)$. Y en un grafo completo, la versión original, con un arreglo de $V$ distancias que se recorre entero en cada paso, cuesta $O(V^2)$: lineal en el tamaño del grafo.

Si Prim te recuerda a Dijkstra (capítulo 9), es porque tienen el mismo esqueleto. La única diferencia es la llave: Dijkstra ordena por la distancia total desde el origen, $d(u) + w(uv)$; Prim, solo por el peso de la arista, $w(uv)$. Por eso uno da el árbol de caminos mínimos de 27 km y el otro, el árbol mínimo de 19.

> **Laboratorio interactivo: Kruskal y Prim en el mismo grafo: mira crecer un bosque y un árbol hasta dar el mismo costo**
>
> Pulsa «Un paso de cada uno» o «Reproducir». A la izquierda, Kruskal recorre las avenidas en orden y colorea cada árbol de su bosque; a la derecha, Prim crece desde el barrio elegido, con sus candidatas del montículo en ámbar. Cambia el barrio de inicio de Prim: ¿cambia el orden?, ¿cambia el árbol? Después elige «Todas iguales» y «Al azar» y mira si los dos siguen eligiendo las mismas aristas.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-lab-1

### Práctica (en la terminal): Kruskal con unión-búsqueda y Prim con `heapq`, sobre la ciudad

Vas a programar los dos algoritmos con la biblioteca estándar, comprobar que dan las mismas 7 avenidas y comparar el árbol mínimo con el árbol de caminos mínimos desde Puerto. Entra a la carpeta del curso y activa el entorno (si no la tienes, créala como en el capítulo 1):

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

1. Guarda este programa como `agm.py`:

```
"""Árbol generador mínimo de Ciudad Ejemplo con Kruskal (unión-búsqueda) y con Prim (heapq).

El depósito de Puerto y siete bodegas de barrio de Tienda Ejemplo, y las 14 avenidas, en km.
Uso: python agm.py
"""
import heapq

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]
BARRIOS = "CPMVDREB"

class UnionBusqueda:
    """Bosque de unión-búsqueda con unión por rango y compresión de caminos."""
    def __init__(self, elementos):
        self.padre = {x: x for x in elementos}
        self.rango = {x: 0 for x in elementos}
        self.punteros = 0                       # punteros que sigue find, en total

    def find(self, x):
        raiz = x
        while self.padre[raiz] != raiz:
            raiz = self.padre[raiz]
            self.punteros += 1
        while self.padre[x] != raiz:            # compresión: todo el camino apunta a la raíz
            self.padre[x], x = raiz, self.padre[x]
        return raiz

    def union(self, x, y):
        a, b = self.find(x), self.find(y)
        if a == b:
            return False                        # ya estaban conectados
        if self.rango[a] < self.rango[b]:
            a, b = b, a
        self.padre[b] = a                       # la raíz de menor rango cuelga de la de mayor
        if self.rango[a] == self.rango[b]:
            self.rango[a] += 1
        return True

def kruskal(barrios, avenidas):
    uf, arbol = UnionBusqueda(barrios), []
    for u, v, km in sorted(avenidas, key=lambda a: a[2]):
        if uf.union(u, v):
            arbol.append((u, v, km))
            print(f"  Kruskal: {u}-{v} {km} km entra")
            if len(arbol) == len(barrios) - 1:
                break
        else:
            print(f"  Kruskal: {u}-{v} {km} km cerraria un ciclo")
    return arbol, uf.punteros

def prim(barrios, avenidas, inicio):
    vecinos = {b: [] for b in barrios}
    for u, v, km in avenidas:
        vecinos[u].append((km, u, v))
        vecinos[v].append((km, v, u))
    dentro, arbol = {inicio}, []
    monticulo = list(vecinos[inicio])
    heapq.heapify(monticulo)
    while len(dentro) < len(barrios):
        km, u, v = heapq.heappop(monticulo)     # la arista más corta que sale del árbol
        if v in dentro:
            continue                            # copia vieja: sus dos extremos ya están
        dentro.add(v)
        arbol.append((u, v, km))
        for arista in vecinos[v]:
            if arista[2] not in dentro:
                heapq.heappush(monticulo, arista)
    return arbol

def distancias_en_arbol(arbol, origen):
    vecinos = {}
    for u, v, km in arbol:
        vecinos.setdefault(u, []).append((v, km))
        vecinos.setdefault(v, []).append((u, km))
    dist, pila = {origen: 0}, [origen]
    while pila:
        u = pila.pop()
        for v, km in vecinos[u]:
            if v not in dist:
                dist[v] = dist[u] + km
                pila.append(v)
    return dist

if __name__ == "__main__":
    arbol_k, punteros = kruskal(BARRIOS, AVENIDAS)
    print("Kruskal:", sum(a[2] for a in arbol_k), "km;", punteros, "punteros seguidos por find")
    arbol_p = prim(BARRIOS, AVENIDAS, "P")
    print("Prim desde Puerto:", [f"{u}-{v}" for u, v, _ in arbol_p], sum(a[2] for a in arbol_p), "km")
    mismo = {frozenset(a[:2]) for a in arbol_k} == {frozenset(a[:2]) for a in arbol_p}
    print("Las mismas aristas:", mismo)

    caminos_minimos = [("P", "C", 3), ("P", "M", 4), ("P", "B", 6), ("C", "V", 4),
                       ("C", "D", 5), ("B", "R", 2), ("D", "E", 3)]   # el árbol de Dijkstra del capítulo 9
    for nombre, arbol in [("AGM", arbol_k), ("caminos minimos", caminos_minimos)]:
        d = distancias_en_arbol(arbol, "P")
        print(f"{nombre:>15}: {sum(a[2] for a in arbol)} km de lanzaderas; desde Puerto:",
              " ".join(f"{b}={d[b]}" for b in BARRIOS if b != "P"))
```

2. Córrelo:

```
# Windows
python agm.py

# macOS y Linux
python3 agm.py
```

3. Cambia `"P"` por `"E"` en la llamada a `prim` y vuelve a correrlo.

**Qué observar:** Kruskal rechaza C–V y P–M, acepta V–R y se detiene sin mirar las cinco más largas; `find` sigue 7 punteros en total. Prim desde Puerto agrega P–C, C–M, M–V, V–D, D–E, V–R y R–B: otro orden, las mismas aristas, 19 km. Desde Los Cedros cambia el orden y no el árbol. Las dos últimas líneas son la primera figura: 8 km menos de lanzaderas, pero Bellavista a 14 km del depósito en lugar de 6.

## Borůvka, en una sección, y por qué se paraleliza bien

El algoritmo más antiguo es de Otakar Borůvka, que lo publicó en 1926 para diseñar la red eléctrica de Moravia, en la actual República Checa; Georges Sollin lo redescubrió en 1965. Funciona por **rondas**: en cada ronda, **cada** árbol del bosque elige, al mismo tiempo que los demás, la arista más liviana que sale de él, y todas las elegidas se agregan juntas, hasta que queda un solo árbol.

En la ciudad bastan dos rondas. En la primera, cada barrio elige su avenida más corta, y las cinco elegidas dejan tres árboles: $\{C, M, P\}$, $\{V, D, E\}$ y $\{R, B\}$. En la segunda, los dos primeros eligen M–V y el tercero, V–R. Queda un árbol, otra vez de 19 km.

*Diagrama: **Borůvka sobre la ciudad, en dos rondas.** A la izquierda, la ronda 1: cada barrio lanza una flecha por su avenida más corta (las dobles son avenidas que eligieron sus dos extremos). Las cinco avenidas elegidas forman tres árboles, en azul, morado y ámbar. A la derecha, la ronda 2: cada árbol elige su salida más corta. El azul y el morado eligen la misma, M–V de 3 km, y el ámbar elige V–R de 4 km. Queda un solo árbol, el mismo de 19 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-6))

Cada arista elegida es la más liviana del corte que separa su árbol del resto: es segura. Un cuidado: como todas se agregan a la vez, los empates pueden fabricar un ciclo (en un triángulo de aristas iguales, cada vértice podría elegir una distinta). Se evita desempatando siempre igual, por ejemplo por el número de la arista.

**Teorema 10.6** (rondas de Borůvka). Borůvka termina en a lo sumo $\lfloor \log_2 V \rfloor$ rondas, y cada ronda cuesta $O(V + E)$. En total, $O(E \log V)$ en un grafo conexo.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-boruvka).** Sea $k > 1$ el número de árboles al empezar una ronda. Cada árbol elige una arista hacia otro árbol, así que cada árbol nuevo contiene al menos dos de los viejos, y quedan a lo sumo $\lfloor k/2 \rfloor$. Empezando con $V$ árboles de un vértice, después de $i$ rondas quedan a lo sumo $V/2^i$, y el algoritmo termina cuando queda 1: a lo sumo $\lfloor \log_2 V \rfloor$ rondas. En cada ronda se recorre una vez cada arista para encontrar la mínima de cada árbol y se reetiquetan los vértices con su árbol nuevo (con un recorrido, o con unión-búsqueda): $O(V + E)$. Como el grafo es conexo, $V - 1 \le E$, y el total es $O(E \log V)$. $\blacksquare$

∎

Su ventaja aparece con muchos procesadores. Kruskal es secuencial: cada arista espera a que se decidan las más livianas. Prim también: el árbol crece de a un vértice. En Borůvka cada árbol busca su arista mínima **sin mirar a los demás**, así que mil procesadores atienden mil árboles a la vez, y solo hay $\log_2 V$ rondas, unas 30 para mil millones de vértices. Por eso es la base de los algoritmos de árbol mínimo para tarjetas gráficas y grafos repartidos entre muchas máquinas, y del algoritmo distribuido de Gallager, Humblet y Spira (1983). Y como cada ronda achica el grafo a la mitad, es pieza del algoritmo aleatorizado (*randomized*) de Karger, Klein y Tarjan (1995), de tiempo lineal esperado (en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html)).

## Agrupamiento con un árbol generador: cortar las aristas más largas

El área de reparto quiere dividir la ciudad en **zonas**, cada una con su equipo de motociclistas, lo más separadas posible entre sí. Es un problema de **agrupamiento** (*clustering*), y Kruskal lo resuelve si se **detiene antes**: cuando quedan $k$ árboles, esos son las zonas. Equivale a borrarle al árbol mínimo sus $k - 1$ aristas más largas. Es el **agrupamiento de enlace simple** (*single-linkage clustering*); su relación con el árbol mínimo la señalaron John Gower y Gavin Ross en 1969. Lo que optimiza es el **espaciado** (*spacing*): la menor distancia entre dos barrios de zonas distintas, aquí la avenida más corta que une dos zonas.

**Teorema 10.7** (Kruskal detenido maximiza el espaciado). Sea $\mathcal{C}$ la división en $k$ zonas que deja Kruskal al detenerse con $k$ árboles, y sea $d^*$ el peso de la próxima arista que habría aceptado. Entonces el espaciado de $\mathcal{C}$ es $d^*$, y ninguna división en $k$ zonas tiene un espaciado mayor.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-espaciado).** Primero, el espaciado de $\mathcal{C}$ es $d^*$. Toda arista entre dos zonas de $\mathcal{C}$ pesa al menos $d^*$: las más livianas que $d^*$ ya se examinaron, y si una de ellas uniera dos zonas se habría aceptado. Y la arista que Kruskal aceptaría a continuación une dos zonas y pesa exactamente $d^*$.

Ahora sea $\mathcal{C}'$ otra división en $k$ zonas. Como las dos tienen $k$ zonas y son distintas, hay dos vértices $p$ y $q$ que están en la misma zona de $\mathcal{C}$ y en zonas distintas de $\mathcal{C}'$. En la zona de $\mathcal{C}$ que los contiene, el bosque de Kruskal tiene un camino de $p$ a $q$, y todas sus aristas pesan a lo sumo $d^*$, porque se aceptaron antes que la arista de peso $d^*$. Ese camino empieza en la zona de $p$ en $\mathcal{C}'$ y termina en otra, así que alguna de sus aristas une dos zonas distintas de $\mathcal{C}'$. Entonces el espaciado de $\mathcal{C}'$ es a lo sumo el peso de esa arista, que es a lo sumo $d^*$. $\blacksquare$

∎

En la ciudad, con $k = 2$ se borra V–R, la arista más larga del árbol: quedan {San Rafael, Bellavista} y los otros seis barrios, con espaciado 4 km. Con $k = 5$ se borran también las tres de 3 km, con espaciado 3. Para $k = 3$ y $k = 4$ hay empates de 3 km, y la división no es única.

*Diagrama: **Zonas de reparto con Kruskal detenido.** El árbol mínimo de 19 km sobre el mapa de la ciudad; cada color es una zona, y las aristas del árbol que se cortan van punteadas. A la izquierda, con k = 2 se corta V–R, la más larga: San Rafael y Bellavista forman una zona aparte, y la avenida más corta entre las dos zonas mide 4 km. A la derecha, con k = 5 se cortan también las tres de 3 km, C–P, M–V y D–E: quedan {Puerto}, {Centro, Mirador}, {La Vega, El Prado}, {Los Cedros} y {San Rafael, Bellavista}, con espaciado 3 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-7))

El método tiene un defecto conocido, el **efecto cadena** (*chaining*): dos grupos unidos por una fila de puntos intermedios terminan en la misma zona, y un punto aislado puede quedarse con una zona para él solo. Otros criterios, como el enlace completo, el de Ward o el de *k*-medias (*k-means*), están en [Aprendizaje estadístico](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

### Práctica (en la terminal): Zonas de reparto con Kruskal detenido

Vas a dividir en zonas, primero, los ocho barrios y, después, 300 direcciones de entrega inventadas alrededor de cuatro centros, y a dibujar el resultado. Usa la carpeta `algoritmos` con el entorno activado y el archivo `agm.py` de la práctica anterior. Si no instalaste matplotlib en el capítulo 1, instálalo:

```
pip install numpy matplotlib
```

1. Guarda este programa como `zonas.py`, en la misma carpeta que `agm.py`:

```
"""Zonas de reparto: agrupar con Kruskal detenido antes de tiempo (agrupamiento de enlace simple).

Primero los 8 barrios de Ciudad Ejemplo; después 300 direcciones de entrega inventadas.
Uso: python zonas.py   (escribe zonas.png)
"""
import math
import random
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from agm import AVENIDAS, BARRIOS, UnionBusqueda

def zonas(puntos, aristas, k):
    """Kruskal que se detiene cuando quedan k grupos. Devuelve los grupos, el espaciado y las aristas usadas."""
    uf, grupos, usadas = UnionBusqueda(puntos), len(puntos), []
    aristas = sorted(aristas, key=lambda a: a[2])
    for u, v, d in aristas:
        if grupos == k:
            break
        if uf.union(u, v):
            grupos -= 1
            usadas.append((u, v))
    espaciado = min(d for u, v, d in aristas if uf.find(u) != uf.find(v))
    por_raiz = {}
    for p in puntos:
        por_raiz.setdefault(uf.find(p), []).append(p)
    return list(por_raiz.values()), espaciado, usadas

for k in (2, 5):
    grupos, esp, _ = zonas(BARRIOS, AVENIDAS, k)
    print(f"Ciudad en {k} zonas:", [''.join(sorted(g)) for g in grupos], f"espaciado {esp} km")

rng = random.Random(10)
centros = [(2, 2), (8, 3), (5, 8), (9, 9)]
puntos = [(cx + rng.gauss(0, 0.9), cy + rng.gauss(0, 0.9)) for cx, cy in centros for _ in range(75)]
ids = range(len(puntos))
aristas = [(i, j, math.dist(puntos[i], puntos[j])) for i in ids for j in ids if i < j]
print(len(puntos), "direcciones y", len(aristas), "aristas posibles")
for k in (2, 3, 4, 5):
    grupos, esp, usadas = zonas(ids, aristas, k)
    print(f"  {k} zonas: tamaños {sorted(len(g) for g in grupos)}, espaciado {esp:.2f} km")

grupos, esp, usadas = zonas(ids, aristas, 4)
for u, v in usadas:
    plt.plot([puntos[u][0], puntos[v][0]], [puntos[u][1], puntos[v][1]], color="0.75", lw=0.8)
for g in grupos:
    plt.scatter([puntos[i][0] for i in g], [puntos[i][1] for i in g], s=12)
plt.title(f"4 zonas de reparto: espaciado {esp:.2f} km")
plt.axis("equal")
plt.savefig("zonas.png", dpi=120)
print("Dibujo guardado en zonas.png")
```

2. Córrelo y abre `zonas.png`:

```
# Windows
python zonas.py

# macOS y Linux
python3 zonas.py
```

**Qué observar:** la ciudad en 2 zonas separa a San Rafael y Bellavista (espaciado 4 km), y en 5 deja {C, M}, {V, D}, {R, B}, Puerto y Los Cedros (espaciado 3). Con las 300 direcciones, 2 y 3 zonas salen razonables, pero 4 zonas dan tamaños 1, 75, 75 y 149: una dirección aislada se queda con una zona y los dos grupos de arriba siguen unidos. Es el efecto cadena. El espaciado sí es el máximo posible, como promete el teorema; lo que falla es que el espaciado no era lo que convenía medir.

> **Un caso real.** En 2004, Pedro Felzenszwalb y Daniel Huttenlocher publicaron «Efficient Graph-Based Image Segmentation», un método para partir una foto en regiones que sigue siendo una referencia. Cada píxel es un vértice, cada par de píxeles vecinos es una arista, y su peso es cuánto difieren sus colores. El algoritmo es Kruskal con unión-búsqueda: recorre las aristas de la más liviana a la más pesada y une las regiones de sus extremos, salvo cuando la diferencia en el borde es grande comparada con la variación dentro de cada región. Con unos cuatro millones de aristas por foto de un megapíxel, el costo casi lineal de la unión-búsqueda es lo que lo hace práctico. Está en scikit-image, en `skimage.segmentation`, con el nombre `felzenszwalb`.

> **En la práctica.** **Las lanzaderas de la tienda.** El área de reparto no programa su árbol mínimo: usa `minimum_spanning_tree` de networkx, que acepta `algorithm="kruskal"` (el de omisión), `"prim"` o `"boruvka"`, o `minimum_spanning_tree` de `scipy.sparse.csgraph`. Los 19 km también le sirven de cota: una ruta que salga del depósito de Puerto, pase por las siete bodegas de barrio y vuelva, sin su último tramo, las conecta todas, así que mide al menos 19 km (la mejor mide 26: es el agente viajero del capítulo 14). Y en sus redes Ethernet, el protocolo de árbol generador (*Spanning Tree Protocol*, STP) apaga enlaces redundantes para que las tramas (*frames*) no circulen en ciclos; ojo, que elige un árbol de caminos mínimos hacia un conmutador raíz (*root bridge*), no un árbol mínimo (en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html)).

## La idea clave

Conectar todos los vértices al menor costo total es encontrar un árbol generador mínimo, y lo justifica todo la **propiedad del corte**: si lo elegido es parte de un árbol óptimo, la arista más liviana de un corte que no lo atraviesa también lo es; su espejo, la propiedad del ciclo, dice que la más pesada de un ciclo sobra. Kruskal recorre las aristas en orden y descarta las que cierran ciclos, preguntándole a la **unión-búsqueda**, que con unión por rango y compresión de caminos contesta en tiempo casi constante; Prim hace crecer un solo árbol con un montículo, como Dijkstra con otra llave; Borůvka une todos los árboles a la vez en $\log_2 V$ rondas. Los tres cuestan $O(E \log V)$ y en Ciudad Ejemplo dan las mismas 7 avenidas: 19 km en lugar de 56. Detener Kruskal antes da las zonas más separadas posibles. Agregar siempre la arista más barata que cruza un corte nunca es un error: esa es la propiedad del corte.

## Pruébate

### Pruébate

- **¿Por qué la red de lanzaderas más barata no puede tener un ciclo?**
  Respuesta: Porque los pesos son positivos: quitar una avenida del ciclo deja todo conectado y baja el costo.
- **En el corte que pone a San Rafael y Bellavista de un lado y al resto del otro, ¿qué avenidas cruzan y cuál entra al árbol?**
  Respuesta: Cruzan V–R (4), R–E (5), P–B (6), E–B (6) y M–R (7). La más liviana, V–R, es la única de 4 km, así que está en todo árbol mínimo.
- **¿Por qué Kruskal se detiene sin examinar las cinco avenidas más largas?**
  Respuesta: Porque con V–R ya tiene $V - 1 = 7$ aristas sin ciclos: un árbol generador. Cualquier arista más cerraría un ciclo.
- **Con unión por rango, ¿cuántos elementos tiene como mínimo un árbol cuya raíz tiene rango 5? ¿Y qué altura máxima puede tener un bosque de 1.000 elementos?**
  Respuesta: Al menos $2^5 = 32$ elementos. La altura es a lo sumo $\lfloor \log_2 1000 \rfloor = 9$.
- **¿En qué se diferencian Prim y Dijkstra, si los dos sacan candidatos de un montículo?**
  Respuesta: En la llave: Dijkstra usa la distancia total desde el origen, $d(u) + w(uv)$; Prim, solo $w(uv)$. Desde Puerto, uno da 27 km de árbol y el otro 19.
- **Para 2 zonas de reparto, ¿qué avenida se borra del árbol mínimo y cuánto vale el espaciado?**
  Respuesta: V–R, la más larga del árbol. Quedan {San Rafael, Bellavista} y el resto, con espaciado 4 km.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un árbol de Steiner, en qué se diferencia de un árbol generador mínimo y por qué encontrarlo es NP-difícil?
   Pista: busca «Steiner tree problem Steiner points NP-hard».
2. ¿Por qué el árbol generador mínimo euclidiano de $n$ puntos del plano está contenido en su triangulación de Delaunay, y qué costo permite eso?
   Pista: busca «Euclidean minimum spanning tree Delaunay triangulation O(n log n)».
3. ¿Qué es un árbol generador de cuello de botella mínimo y por qué todo árbol generador mínimo lo es?
   Pista: busca «minimum bottleneck spanning tree».
4. ¿Cómo se usa la unión-búsqueda para estimar el umbral de percolación de una rejilla?
   Pista: busca «percolation threshold union-find Monte Carlo» o el algoritmo de Hoshen y Kopelman.
5. ¿Cómo se mantiene actualizado un árbol generador mínimo cuando las aristas aparecen, desaparecen o cambian de peso?
   Pista: busca «dynamic minimum spanning tree Holm de Lichtenberg Thorup».

## Para saber más

### Para saber más

- [Minimum Spanning Trees, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/07-mst.pdf) · el capítulo de su libro gratuito, con Borůvka, Jarník y Kruskal y la propiedad del corte, en inglés
- [Minimum Spanning Trees (Algorithms, 4.ª ed.)](https://algs4.cs.princeton.edu/43mst/) · Sedgewick y Wayne, con código de Prim perezoso y ansioso y de Kruskal, en inglés
- [Union-Find (Algorithms, 4.ª ed.)](https://algs4.cs.princeton.edu/15uf/) · las variantes de unión-búsqueda, de la ingenua a la de rango y compresión, con mediciones, en inglés
- [Efficient Graph-Based Image Segmentation](https://cs.brown.edu/people/pfelzens/segment/) · la página de Felzenszwalb con el artículo de 2004 y su código, en inglés
- [El árbol generador mínimo en networkx](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.tree.mst.minimum_spanning_tree.html) · la documentación oficial, con Kruskal, Prim y Borůvka, en inglés
