---
titulo: "Árboles binarios de búsqueda y árboles balanceados"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Árboles binarios de búsqueda y árboles balanceados

*La tienda quiere dos cosas que hasta ahora no van juntas: encontrar un producto tan rápido como en una lista ordenada y agregar productos nuevos sin mover a todos los demás. El árbol binario de búsqueda las da, mientras no se tuerza: con los SKU en orden de alta, se vuelve una lista. Este capítulo demuestra por qué, lo endereza con rotaciones (árboles AVL y rojinegros), abre los nodos para leer menos del disco (árboles B) y termina en el trie que autocompleta el buscador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html.

El material de Computación está en proceso de curado: puede tener errores.

## Árboles con raíz: altura, profundidad y recorridos en preorden, inorden y postorden

El catálogo de Tienda Ejemplo ya tiene dos estructuras, y a cada una le falta algo. La lista ordenada por SKU del capítulo 1 encuentra cualquier producto en 8 comparaciones, pero dar de alta un producto en medio obliga a correr todos los que van detrás (capítulo 4). La tabla hash del capítulo 5 busca e inserta en tiempo constante, pero no sabe nada del **orden**: no puede responder «¿qué productos cuestan entre 20 y 23 dólares (USD)?» ni «¿cuál es el siguiente SKU después del 72?» sin mirarlos todos. Este capítulo construye una estructura que hace las dos cosas en $O(\log n)$, y para eso necesita árboles.

> **Imagínalo así.** En un camino de montaña, cada bifurcación tiene un letrero: «pueblos con nombre antes de la M, a la izquierda; después, a la derecha». Quien busca un pueblo no recorre todos: lee un letrero por cruce y descarta media montaña cada vez. Abrir un pueblo nuevo es fácil: se baja por los letreros hasta un camino sin salida y se construye ahí. Si los pueblos se fundan en orden alfabético, en cambio, cada uno queda a la derecha del anterior y la montaña se vuelve un solo sendero larguísimo.

Los árboles se definen en el capítulo 10 de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html); aquí basta el vocabulario. Un **árbol con raíz** (*rooted tree*) tiene un nodo distinguido, la **raíz** (*root*); cada otro nodo tiene un único **padre** (*parent*), y los nodos que cuelgan de uno son sus **hijos** (*children*). Un nodo sin hijos es una **hoja** (*leaf*). Un nodo y todo lo que cuelga de él forman un **subárbol** (*subtree*). En un **árbol binario** (*binary tree*) cada nodo tiene a lo sumo dos hijos, el **izquierdo** y el **derecho**.

La **profundidad** (*depth*) de un nodo es el número de aristas desde la raíz hasta él; la raíz tiene profundidad 0. La **altura** (*height*) de un nodo es el número de aristas del camino más largo desde él hasta una hoja, y la altura del árbol es la de su raíz. Por convención, una hoja tiene altura 0 y el árbol vacío, −1. Esa altura, $h$, será el costo de casi todo en este capítulo.

### Tres maneras de recorrer un árbol

**Recorrer** (*traverse*) un árbol es visitar cada nodo una vez. En un árbol binario hay tres órdenes naturales, según cuándo se visita la raíz respecto de sus dos subárboles:

```
def preorden(t):                  # raíz, izquierdo, derecho
    if t:
        visitar(t)
        preorden(t.izq)
        preorden(t.der)

def inorden(t):                   # izquierdo, raíz, derecho
    if t:
        inorden(t.izq)
        visitar(t)
        inorden(t.der)

def postorden(t):                 # izquierdo, derecho, raíz
    if t:
        postorden(t.izq)
        postorden(t.der)
        visitar(t)
```

El **preorden** (*preorder*) visita a cada padre antes que a sus hijos: sirve para copiar un árbol, porque al reconstruirlo cada nodo encuentra a su padre ya creado. El **postorden** (*postorder*) visita a los hijos antes que al padre: sirve para calcular algo que depende de los subárboles, como la altura de cada nodo. El **inorden** (*inorder*) es el que importa en un árbol de búsqueda.

Los tres cuestan $\Theta(n)$: hay $n$ llamadas con un nodo, cada una con trabajo constante, y $n + 1$ con un hueco vacío.

*Diagrama: **Un árbol binario de búsqueda y sus tres recorridos.** Los ocho SKU de la muestra del catálogo (17, 40, 61, 72, 88, 102, 136 y 175) en un árbol de raíz 88. A la izquierda, la profundidad de cada nivel; a la derecha, la altura del árbol, 3, que la fija la hoja más profunda, el 72. Abajo, los tres recorridos: el preorden empieza por la raíz, el postorden termina en ella y el inorden da las llaves en orden creciente.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-1))

## El árbol binario de búsqueda: buscar, insertar, borrar y el sucesor

**Definición 6.1** (árbol binario de búsqueda). Un **árbol binario de búsqueda** (*binary search tree*, BST) es un árbol binario cuyos nodos guardan llaves comparables y cumplen la **propiedad de búsqueda**: para todo nodo $v$, las llaves del subárbol izquierdo de $v$ son menores que la de $v$, y las del subárbol derecho son mayores.

La propiedad habla de **todo** el subárbol, no solo de los hijos: en la figura, 72 está a la derecha de 61, pero también en el subárbol izquierdo de 88, y por eso es menor que 88.

**Teorema 6.2** (el inorden está ordenado). El recorrido en inorden de un árbol binario de búsqueda visita las llaves en orden creciente.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-inorden).** Por inducción fuerte en el número de nodos $n$. Si $n = 0$, no hay nada que visitar. Si $n \ge 1$, sea $r$ la raíz. El inorden visita primero el subárbol izquierdo, después $r$ y después el subárbol derecho. Los dos subárboles son árboles binarios de búsqueda con menos de $n$ nodos, así que, por la hipótesis de inducción, cada uno se visita en orden creciente. Por la propiedad de búsqueda, toda llave de la izquierda es menor que la de $r$, y toda llave de la derecha, mayor. La concatenación de una lista creciente de llaves menores que $r$, la llave de $r$ y otra lista creciente de llaves mayores es creciente. $\blacksquare$

∎

**Buscar** es la búsqueda binaria del capítulo 1, con el árbol en el papel de los índices: se compara con la raíz y se baja a la izquierda o a la derecha. **Insertar** es buscar la llave hasta caer en un hueco vacío y colgar ahí el nodo nuevo:

```
def buscar(t, x):
    while t and t.llave != x:
        t = t.izq if x < t.llave else t.der
    return t                          # el nodo, o None si no está

def insertar(t, x, valor):
    if t is None:
        return Nodo(x, valor)
    if x < t.llave:
        t.izq = insertar(t.izq, x, valor)
    elif x > t.llave:
        t.der = insertar(t.der, x, valor)
    else:
        t.valor = valor               # ya estaba: se reemplaza el valor
    return t
```

Las dos bajan por un solo camino desde la raíz: cuestan $O(h)$, a lo sumo $h + 1$ comparaciones.

El **mínimo** es el nodo al que se llega bajando siempre a la izquierda, y el **máximo**, siempre a la derecha. El **sucesor** (*successor*) de una llave $x$, la menor llave mayor que $x$, es lo que la tabla hash no sabe responder. Si el nodo de $x$ tiene subárbol derecho, el sucesor es el mínimo de ese subárbol. Si no lo tiene, es el ancestro más cercano del que $x$ cuelga por la izquierda: el sucesor de 72, en la figura, es 88. Las dos reglas caben en un solo descenso desde la raíz, que recuerda el último nodo donde se dobló a la izquierda:

```
def sucesor(t, x):
    candidato = None
    while t:
        if x < t.llave:
            candidato, t = t, t.izq   # t es mayor que x: puede ser la respuesta
        else:
            t = t.der
    return candidato                  # funciona aunque x no esté en el árbol
```

Cada vez que el descenso dobla a la izquierda, el nodo es mayor que $x$ y todo lo que queda por ver es menor que él: el último donde dobló es el menor de los mayores. Con el sucesor se responde la **consulta por rango** (*range query*): se busca el primer producto de al menos 20 USD y se avanza de sucesor en sucesor hasta pasar de 23, en $O(h + k)$ para $k$ resultados.

**Borrar** tiene tres casos, que Thomas Hibbard describió en 1962. Si el nodo es una hoja, se quita. Si tiene un solo hijo, ese hijo sube a su lugar. Si tiene dos, no se puede quitar sin dejar dos subárboles huérfanos; entonces se busca su sucesor, que es el mínimo de su subárbol derecho y por eso no tiene hijo izquierdo, se copia en el lugar del nodo y se borra el sucesor de abajo, que cae en uno de los dos casos fáciles.

```
def borrar(t, x):
    if t is None:
        return None
    if x < t.llave:
        t.izq = borrar(t.izq, x)
    elif x > t.llave:
        t.der = borrar(t.der, x)
    elif t.izq is None:               # hoja o un solo hijo
        return t.der
    elif t.der is None:
        return t.izq
    else:                             # dos hijos: el sucesor ocupa su lugar
        s = t.der
        while s.izq:
            s = s.izq
        t.llave, t.valor = s.llave, s.valor
        t.der = borrar(t.der, s.llave)
    return t
```

El sucesor puede ocupar el lugar sin romper nada: es mayor que todo el subárbol izquierdo y menor que todo lo que queda a la derecha. Borrar también cuesta $O(h)$.

*Diagrama: **Borrar en tres casos.** Tres paneles con el árbol de la figura anterior; arriba, el árbol antes, con el nodo que se borra en rojo, y abajo, el árbol después. ① 17 es una hoja: se quita. ② 61 tiene un solo hijo, 72, que sube a su lugar (verde). ③ 40 tiene dos hijos: su sucesor, 61, el mínimo de su subárbol derecho (azul), se copia en su lugar, y 72 sube a donde estaba 61. En los tres casos el inorden sigue en orden creciente.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-2))

## El problema: llaves en orden producen una lista con forma de árbol

Todas las operaciones cuestan $O(h)$, y aquí está la trampa: $h$ depende del **orden** en que llegaron las llaves. La tienda da de alta sus productos con SKU crecientes, así que cada SKU nuevo es mayor que todos los anteriores y queda como hijo derecho del último. El árbol de 200 productos tiene altura 199: es una lista enlazada con punteros izquierdos vacíos, y buscar cuesta en promedio 100,5 comparaciones, las mismas de la búsqueda lineal del capítulo 1.

*Diagrama: **Las mismas llaves en orden de alta.** Los ocho SKU de la muestra, insertados de menor a mayor. A la izquierda, el árbol sin balancear: una escalera de altura 7 donde cada llave cuelga a la derecha de la anterior. A la derecha, un árbol AVL con las mismas llaves en el mismo orden: cuatro rotaciones lo dejaron con raíz 72 y altura 3. Abajo, lo que cuesta buscar en cada uno, y la altura con los 200 productos: 199 frente a 7.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-3))

¿Y si las llaves llegaran al azar? Entonces el árbol resulta bastante bueno, y se puede demostrar cuánto.

**Teorema 6.3** (árbol de búsqueda con llaves al azar). Si se insertan $n$ llaves distintas en un árbol vacío, en un orden elegido al azar entre los $n!$ posibles, la búsqueda de una llave del árbol, elegida al azar, hace en promedio

$$
C_n = 2\left(1 + \frac{1}{n}\right)H_n - 3 \;=\; 1{,}39\,\log_2 n + O(1)
$$

comparaciones, donde $H_n = 1 + \tfrac12 + \dots + \tfrac1n \approx \ln n$ es el **número armónico** (*harmonic number*).

**Demostración · [Teorema 6.3](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-azar).** Buscar una llave de profundidad $d$ cuesta $d + 1$ comparaciones. Sea $D(n)$ la suma esperada de las profundidades de todos los nodos. La primera llave insertada es la raíz, y su posición en el orden de las llaves es igual de probable entre $1$ y $n$. Si es la $i$-ésima, las $i - 1$ menores forman el subárbol izquierdo y las $n - i$ mayores el derecho, cada grupo insertado en un orden al azar; todas salvo la raíz quedan un nivel más abajo que en su subárbol. Entonces $D(0) = 0$ y

$$
D(n) = (n - 1) + \frac{1}{n}\sum_{i=1}^{n}\big(D(i-1) + D(n-i)\big) = (n - 1) + \frac{2}{n}\sum_{j=0}^{n-1} D(j).
$$

Multiplicando por $n$ y restando la misma igualdad para $n - 1$ queda $nD(n) - (n-1)D(n-1) = 2(n-1) + 2D(n-1)$, es decir, $nD(n) = (n+1)D(n-1) + 2(n-1)$. Dividiendo por $n(n+1)$ y usando $\frac{2(n-1)}{n(n+1)} = \frac{4}{n+1} - \frac{2}{n}$:

$$
\frac{D(n)}{n+1} = \frac{D(n-1)}{n} + \frac{4}{n+1} - \frac{2}{n} = \sum_{k=1}^{n}\left(\frac{4}{k+1} - \frac{2}{k}\right) = 2H_n + \frac{4}{n+1} - 4.
$$

Así $D(n) = 2(n+1)H_n - 4n$, y el promedio es $C_n = 1 + D(n)/n = 2(1 + 1/n)H_n - 3$. Como $H_n = \ln n + O(1)$ y $2\ln n = (2 \ln 2)\log_2 n \approx 1{,}386\,\log_2 n$, se obtiene la segunda forma. $\blacksquare$

∎

Es la recurrencia del quicksort con pivote al azar del capítulo 3: la raíz hace de pivote. Con los 200 productos, $C_{200} \approx 8{,}8$ comparaciones, apenas un 30 % más que las 6,8 del árbol más bajo posible. La altura esperada también es logarítmica, unos $4{,}311 \ln n$ para $n$ grande, como demostró Luc Devroye en 1986.

Pero nadie garantiza un orden al azar: fechas, pedidos y SKU crecen, y un atacante puede elegir sus llaves. Hace falta una garantía para **cualquier** orden. Como un árbol binario de altura $h$ tiene a lo sumo $1 + 2 + \dots + 2^h = 2^{h+1} - 1$ nodos, todo árbol con $n$ nodos cumple $h \ge \lfloor \log_2 n \rfloor$. Un árbol **balanceado** (*balanced*) es el que mantiene, después de cada inserción y cada borrado, una altura $O(\log n)$, a lo sumo un factor constante por encima de ese mínimo.

> **Laboratorio interactivo: Inserta llaves en orden y al azar y compara la altura del árbol sin balancear y del AVL**
>
> Elige el orden de llegada de las llaves 1 a $n$ y pulsa «Insertar todas»: las mismas llaves van a un árbol binario de búsqueda sin balancear y a un AVL, lado a lado. Con «En orden» y $n = 255$, compara la altura de los dos con $\lfloor \log_2 n \rfloor$. Prueba «Casi en orden»: ¿basta con desordenar un 10 % para salvar al árbol sin balancear? Después pulsa varias veces «Otro orden al azar» y mira cuánto se separa el árbol sin balancear del AVL, y cuántas rotaciones gastó el AVL.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-lab-1

## Rotaciones y árboles AVL

La herramienta para enderezar un árbol sin desordenarlo es la **rotación** (*rotation*). Una rotación a la derecha en un nodo $z$ con hijo izquierdo $y$ sube a $y$ al lugar de $z$, baja a $z$ como hijo derecho de $y$ y le pasa a $z$ el antiguo subárbol derecho de $y$. La rotación a la izquierda es el espejo.

```
def rotar_der(z):
    y = z.izq
    z.izq, y.der = y.der, z           # el subárbol del medio cambia de padre
    actualizar(z)                     # recalcula la altura guardada en el nodo
    actualizar(y)
    return y                          # el padre de z debe apuntar ahora a y
```

**Lema 6.4** (una rotación conserva el orden). Una rotación cambia tres enlaces, cuesta $O(1)$ y el árbol resultante sigue siendo un árbol binario de búsqueda con el mismo inorden.

**Demostración · [Lema 6.4](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-rotacion).** Sean $A$ y $B$ los subárboles izquierdo y derecho de $y$, y $C$ el subárbol derecho de $z$. Antes de rotar, la propiedad de búsqueda dice que $A < y < B < z < C$ (cada letra representa todas sus llaves), y el inorden es $A, y, B, z, C$. Después, $y$ tiene a la izquierda $A$ y a la derecha a $z$, que tiene a la izquierda $B$ y a la derecha $C$: el inorden es otra vez $A, y, B, z, C$. Cada nodo sigue teniendo a su izquierda solo llaves menores y a su derecha solo mayores, así que el árbol sigue siendo de búsqueda. Cambian el hijo izquierdo de $z$, el derecho de $y$ y el del padre de $z$. $\blacksquare$

∎

El primer árbol balanceado lo publicaron Georgi Adelson-Velsky y Evgenii Landis en 1962, y lleva sus iniciales.

**Definición 6.5** (árbol AVL). El **factor de balance** (*balance factor*) de un nodo es la altura de su subárbol izquierdo menos la del derecho. Un **árbol AVL** (*AVL tree*) es un árbol binario de búsqueda en el que todo nodo tiene factor de balance $-1$, $0$ o $+1$.

La condición parece débil, porque los desniveles de un nivel se acumulan, pero alcanza.

**Teorema 6.6** (altura de un AVL). Un árbol AVL con $n$ nodos tiene altura $h \le 1{,}4404\,\log_2(n + 1) - 1$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-avl-altura).** Sea $N(h)$ el menor número de nodos de un AVL de altura $h$. Se tiene $N(0) = 1$ y $N(1) = 2$. Un AVL mínimo de altura $h \ge 2$ tiene una raíz y dos subárboles AVL: uno de altura $h - 1$ (alguno tiene que tenerla) y, para gastar los menos nodos posibles, otro de altura $h - 2$, lo más bajo que permite la condición. Entonces $N(h) = N(h-1) + N(h-2) + 1$. Sumando 1 a los dos lados, $N(h) + 1$ cumple la recurrencia de Fibonacci, con $N(0) + 1 = 2 = F_3$ y $N(1) + 1 = 3 = F_4$; así, $N(h) = F_{h+3} - 1$.

Sea $\varphi = (1 + \sqrt5)/2 \approx 1{,}618$, que cumple $\varphi^2 = \varphi + 1$. Por inducción, $F_k \ge \varphi^{k-2}$ para $k \ge 1$: vale para $F_1 = 1 \ge \varphi^{-1}$ y $F_2 = 1 = \varphi^0$, y si vale para $k - 1$ y $k - 2$, entonces $F_k \ge \varphi^{k-3} + \varphi^{k-4} = \varphi^{k-4}(\varphi + 1) = \varphi^{k-2}$.

Un AVL de altura $h$ con $n$ nodos cumple $n \ge N(h)$, así que $n + 1 \ge F_{h+3} \ge \varphi^{h+1}$, y tomando logaritmos, $h + 1 \le \log_\varphi(n + 1) = \log_2(n+1) / \log_2 \varphi$. Como $1/\log_2\varphi \approx 1{,}4404$, queda la cota. $\blacksquare$

∎

Con un millón de productos, un AVL tiene a lo sumo altura 27, frente al mínimo de 19; uno sin balancear podría tener 999.999.

**Insertar en un AVL** empieza como en cualquier árbol de búsqueda. Después, al volver por el camino hacia la raíz, se actualizan las alturas y se mira el factor de balance de cada nodo. El primero que queda en $+2$ o $-2$, llamémoslo $z$, cae en uno de cuatro casos, según por dónde entró la llave nueva: por la izquierda de su hijo izquierdo (izquierda-izquierda), por la derecha de su hijo izquierdo (izquierda-derecha) o los espejos. Los casos «rectos» se arreglan con una rotación simple en $z$; los «quebrados», con una **rotación doble** (*double rotation*): primero en el hijo, para enderezar el quiebre, y después en $z$.

```
def insertar_avl(t, x):
    if t is None:
        return Nodo(x)
    if x < t.llave:
        t.izq = insertar_avl(t.izq, x)
    else:
        t.der = insertar_avl(t.der, x)
    actualizar(t)
    balance = altura(t.izq) - altura(t.der)
    if balance > 1:                           # cargado a la izquierda
        if x > t.izq.llave:                   # izquierda-derecha: primero enderezar
            t.izq = rotar_izq(t.izq)
        return rotar_der(t)
    if balance < -1:                          # cargado a la derecha
        if x < t.der.llave:                   # derecha-izquierda
            t.der = rotar_der(t.der)
        return rotar_izq(t)
    return t
```

*Diagrama: **Rotación simple y rotación doble.** Los triángulos son subárboles, con su altura debajo. Arriba, el caso izquierda-izquierda: $z$ queda con factor +2 porque el subárbol $A$ de su hijo $y$ creció a $h + 1$; la rotación a la derecha en $z$ sube a $y$, baja a $z$ y le pasa el subárbol $B$. El inorden, A y B z C, no cambia, y la altura vuelve a ser la de antes de insertar. Abajo, el caso izquierda-derecha: el exceso está en $x$, el hijo derecho de $y$, y una rotación en $z$ no lo arreglaría. Se rota primero a la izquierda en $y$ y después a la derecha en $z$: $x$, la llave del medio, queda arriba.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-4))

En los cuatro casos, la rotación deja el subárbol con la **misma altura que tenía antes de la inserción**, así que ningún ancestro de $z$ cambia su factor de balance: una inserción hace a lo sumo una rotación, simple o doble, más $O(\log n)$ actualizaciones de altura. **Borrar** sigue la misma idea, pero una rotación puede dejar el subárbol un nivel más bajo y desbalancear a un ancestro, así que en el peor caso hace una rotación por nivel: $O(\log n)$.

> **Laboratorio interactivo: Rotaciones paso a paso: provoca un desbalance y mira la rotación simple o doble que lo arregla**
>
> Elige uno de los cuatro casos y avanza con «Siguiente paso». Junto a cada nodo está su factor de balance; el que llega a +2 o −2 se pinta de rojo y la rotación se anima. Compara el caso izquierda-izquierda con el izquierda-derecha: ¿cuántas rotaciones necesita cada uno, y qué llave queda arriba? Después usa «En un árbol más grande», avanza hasta el final e inserta 45 y luego 47: ¿en qué nodo ocurre la rotación, y cambia la altura del árbol completo?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-lab-2

### Práctica (en la terminal): Un árbol sin balancear y un AVL con los SKU del catálogo

Vas a insertar los 200 SKU del catálogo en un árbol sin balancear y en un AVL, en orden de alta y al azar, y a medir alturas y comparaciones; después, con hasta 100.000 llaves. Solo usa la biblioteca estándar. Entra a la carpeta del curso y activa el entorno; necesitas el módulo `catalogo.py` del capítulo 1:

```
# Windows (PowerShell)
cd $HOME\algoritmos
.venv\Scripts\activate

# macOS y Linux
cd ~/algoritmos
source .venv/bin/activate
```

1. Guarda este programa como `arboles.py`:

```
"""Árbol binario de búsqueda sin balancear frente a un AVL, con los SKU del catálogo de Tienda Ejemplo.

Uso: python arboles.py
"""
import math
import random
import time

from catalogo import catalogo

class Nodo:
    __slots__ = ("llave", "valor", "izq", "der", "alt")

    def __init__(self, llave, valor):
        self.llave, self.valor = llave, valor
        self.izq = self.der = None
        self.alt = 0                                   # altura del subárbol (una hoja tiene 0)

def insertar_abb(raiz, llave, valor):
    """Árbol binario de búsqueda sin balancear. Iterativo: una lista de 5.000 nodos no agota la pila."""
    nuevo = Nodo(llave, valor)
    if raiz is None:
        return nuevo
    p = raiz
    while True:
        if llave < p.llave:
            if p.izq is None:
                p.izq = nuevo
                return raiz
            p = p.izq
        else:
            if p.der is None:
                p.der = nuevo
                return raiz
            p = p.der

def alt(t):
    return t.alt if t else -1

def actualizar(t):
    t.alt = 1 + max(alt(t.izq), alt(t.der))

def rotar_der(y):
    x = y.izq
    y.izq, x.der = x.der, y
    actualizar(y)
    actualizar(x)
    return x

def rotar_izq(x):
    y = x.der
    x.der, y.izq = y.izq, x
    actualizar(x)
    actualizar(y)
    return y

def insertar_avl(t, llave, valor):
    if t is None:
        return Nodo(llave, valor)
    if llave < t.llave:
        t.izq = insertar_avl(t.izq, llave, valor)
    else:
        t.der = insertar_avl(t.der, llave, valor)
    actualizar(t)
    balance = alt(t.izq) - alt(t.der)
    if balance > 1:                                    # cargado a la izquierda
        if llave > t.izq.llave:                        # caso izquierda-derecha: rotación doble
            t.izq = rotar_izq(t.izq)
        return rotar_der(t)
    if balance < -1:                                   # cargado a la derecha
        if llave < t.der.llave:                        # caso derecha-izquierda: rotación doble
            t.der = rotar_der(t.der)
        return rotar_izq(t)
    return t

def medir(t):
    """Altura y comparaciones promedio de una búsqueda exitosa (profundidad + 1), sin recursión."""
    pila, suma, n, h = [(t, 0)], 0, 0, -1
    while pila:
        u, d = pila.pop()
        if u:
            suma, n, h = suma + d + 1, n + 1, max(h, d)
            pila += [(u.izq, d + 1), (u.der, d + 1)]
    return h, suma / n

def inorden(t):
    pila, u = [], t
    while pila or u:
        while u:
            pila.append(u)
            u = u.izq
        u = pila.pop()
        yield u.llave
        u = u.der

productos = catalogo()
print("Los 200 productos del catálogo, insertados por SKU:")
for como, orden in [("en orden de SKU", productos), ("al azar", random.Random(6).sample(productos, 200))]:
    abb = avl = None
    for sku, _, _, precio in orden:
        abb = insertar_abb(abb, sku, precio)
        avl = insertar_avl(avl, sku, precio)
    (ha, ca), (hv, cv) = medir(abb), medir(avl)
    print(f"  {como:>15}: sin balancear altura {ha:3d} y {ca:5.1f} comparaciones en promedio;"
          f" AVL altura {hv} y {cv:.1f}")
    assert list(inorden(abb)) == list(inorden(avl)) == sorted(p[0] for p in productos)
print("  El inorden de los dos árboles es la lista de SKU ordenada.")

print("\n      n   orden   altura sin bal.   altura AVL   floor(log2 n)   1,44 log2(n+1)   segundos")
for n in [1_000, 2_000, 4_000, 100_000]:
    for orden in (["en orden", "al azar"] if n <= 4_000 else ["al azar"]):
        llaves = list(range(n))
        if orden == "al azar":
            random.Random(n).shuffle(llaves)
        t0 = time.perf_counter()
        abb = avl = None
        for k in llaves:
            abb = insertar_abb(abb, k, None)
            avl = insertar_avl(avl, k, None)
        seg = time.perf_counter() - t0
        print(f"{n:>9_}".replace("_", ".") + f"   {orden:>8}   {medir(abb)[0]:>14}   {medir(avl)[0]:>10}"
              f"   {math.floor(math.log2(n)):>13}   {1.4404 * math.log2(n + 1):>14.1f}   {seg:8.2f}")
```

2. Córrelo (tarda unos segundos):

```
# Windows (PowerShell)
python arboles.py

# macOS y Linux
python3 arboles.py
```

**Qué observar:** en orden de SKU, el árbol sin balancear tiene altura 199 y gasta 100,5 comparaciones por búsqueda, como la búsqueda lineal; el AVL tiene altura 7, el mínimo posible, y gasta 6,8. Al azar, el árbol sin balancear queda en altura 13 y 8,5 comparaciones, cerca de las 8,8 del [Teorema 6.3](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-azar). En la tabla, el árbol sin balancear en orden tiene altura $n - 1$ y su tiempo se multiplica por unos 4 cada vez que $n$ se duplica, porque construirlo cuesta $\Theta(n^2)$; al azar, su altura crece despacio (24, 25, 26 y 37), pero siempre está por encima de la del AVL, que nunca pasa de la cota de la columna de al lado. Los segundos dependen de tu máquina.

## Árboles rojinegros y por qué los usan las bibliotecas estándar

El AVL vigila la altura exacta de cada subárbol. En 1972, Rudolf Bayer propuso una condición más floja, que en 1978 Leonidas Guibas y Robert Sedgewick reformularon pintando los nodos de dos colores, y de ahí el nombre.

**Definición 6.7** (árbol rojinegro). Un **árbol rojinegro** (*red-black tree*) es un árbol binario de búsqueda en el que cada nodo es rojo o negro, los huecos vacíos cuentan como hojas negras y se cumple:

1. la raíz es negra;
2. un nodo rojo no tiene hijos rojos;
3. para cada nodo, todos los caminos desde él hasta un hueco vacío de su subárbol cruzan la misma cantidad de nodos negros.

Esa cantidad, sin contar al propio nodo, es su **altura negra** (*black-height*), $bn(v)$.

**Teorema 6.8** (altura de un árbol rojinegro). Un árbol rojinegro con $n$ nodos tiene altura $h \le 2\log_2(n + 1)$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-rn-altura).** Primero, por inducción en la altura de $v$: el subárbol de un nodo $v$ tiene al menos $2^{bn(v)} - 1$ nodos. Si $v$ es un hueco vacío, $bn(v) = 0$ y $2^0 - 1 = 0$. Si no, cada hijo tiene altura negra $bn(v)$ (si es rojo) o $bn(v) - 1$ (si es negro), y por hipótesis al menos $2^{bn(v)-1} - 1$ nodos; con $v$, son al menos $2(2^{bn(v)-1} - 1) + 1 = 2^{bn(v)} - 1$.

Segundo, en el camino más largo de la raíz a un hueco, con $h + 1$ nodos además del hueco, no hay dos rojos seguidos y la raíz es negra, así que al menos la mitad de los nodos bajo la raíz, contando el hueco, son negros: $bn(\text{raíz}) \ge h/2$. Con lo anterior, $n \ge 2^{h/2} - 1$, y despejando, $h \le 2\log_2(n+1)$. $\blacksquare$

∎

La cota es peor que la del AVL (2 contra 1,44), así que en el peor caso un árbol rojinegro es más alto y sus búsquedas un poco más largas. A cambio, mantenerlo es más barato. Al insertar, el nodo nuevo entra rojo, lo que no cambia ninguna altura negra; si su padre también es rojo, se arregla recoloreando hacia arriba o, como mucho, con **dos rotaciones**. Borrar necesita a lo sumo **tres**. Los recoloreos pueden subir $O(\log n)$ niveles en el peor caso, pero son $O(1)$ amortizados por operación.

*Diagrama: **Reparar un árbol rojinegro después de insertar.** Arriba, el ejemplo: los ocho SKU de la muestra se insertan en orden, y falta el último, 175. ① Entra rojo, como hijo de 136, que también es rojo (enlace grueso). ② Su tío, 88, es rojo: se recolorea, y el choque sube dos niveles, a 102 y 72. ③ El tío de 102, el 17, es negro: una rotación a la izquierda en 40 y un intercambio de colores lo terminan. Abajo, la regla para cualquier inserción: los recoloreos pueden subir varias veces, pero en cuanto el tío es negro bastan una o dos rotaciones y el arreglo termina.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-5))

Los colores tienen una lectura natural: si cada nodo rojo se une a su padre negro, queda un **árbol 2-3-4** (*2-3-4 tree*), con nodos de 1 a 3 llaves y 2 a 4 hijos, y **todas las hojas a la misma profundidad**. Las rotaciones y recoloreos del rojinegro son las divisiones y fusiones de nodos del 2-3-4, un caso pequeño de los árboles B de la sección siguiente.

*Diagrama: **Un árbol rojinegro y su árbol 2-3-4.** A la izquierda, el árbol que se obtiene al insertar los ocho SKU de la muestra en orden con el algoritmo rojinegro: negros (relleno oscuro) 72, 17, 61, 88 y 136; rojos 40, 102 y 175. Ningún rojo tiene un hijo rojo, y todo camino de la raíz a un hueco cruza dos negros. A la derecha, cada rojo se une a su padre: la raíz se vuelve un nodo de tres llaves, 40, 72 y 102, con cuatro hijos, y 175 se une a 136. Todas las hojas del 2-3-4 están al mismo nivel.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-6))

Esa combinación, altura garantizada y pocas modificaciones, es la que eligieron las bibliotecas estándar. El `TreeMap` de Java es un árbol rojinegro, y también el `std::map` de las bibliotecas de C++ más usadas. Desde Java 8, el `HashMap` convierte en árbol rojinegro una cubeta con 8 o más llaves, como contó el capítulo 5. El núcleo de Linux trae su propia implementación. Python no trae ningún árbol balanceado; el paquete `sortedcontainers` da un diccionario ordenado con una lista de sublistas ordenadas, más amigable con la caché.

### Práctica (en la terminal): Consultas por rango y sucesor con un diccionario ordenado

Vas a ordenar los 200 productos por precio en una `SortedList` de `sortedcontainers`, pedirle un rango de precios, el sucesor y el predecesor de un precio, y comparar un rango sobre un millón de precios contra recorrer un `dict`. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior, e instala el paquete:

```
pip install sortedcontainers
```

1. Guarda este programa como `rangos.py`:

```
"""Un diccionario ordenado frente a un dict: rangos, sucesor y rango de un precio en el catálogo.

Uso: python rangos.py   (necesita pip install sortedcontainers)
"""
import random
import timeit

from sortedcontainers import SortedList

from catalogo import catalogo

productos = catalogo()
por_precio = SortedList((precio, sku, nombre) for sku, nombre, _, precio in productos)

print("Productos entre 20 y 23 USD, en orden de precio:")
for precio, sku, nombre in por_precio.irange((20,), (23, "~")):
    print(f"  {precio:6.2f}  {sku}  {nombre}")

i = por_precio.bisect_left((50,))
print("\nEl más barato de al menos 50 USD (el sucesor de 50):", por_precio[i])
print("El más caro de menos de 50 USD (el predecesor):     ", por_precio[i - 1])
print("Productos de menos de 50 USD:", i, "de", len(por_precio))
print("El más barato y el más caro:", por_precio[0][:2], por_precio[-1][:2])

# Lo mismo con un millón de precios: la lista ordenada frente a recorrer un dict.
rng = random.Random(2026)
precios = {f"P{i:07d}": round(rng.uniform(1, 500), 2) for i in range(1_000_000)}
ordenada = SortedList((p, k) for k, p in precios.items())

def rango_dict():
    return sorted((p, k) for k, p in precios.items() if 20 <= p <= 20.5)

def rango_ordenado():
    return list(ordenada.irange((20,), (20.5, "~")))

assert rango_dict() == rango_ordenado()
for nombre, f in [("dict, recorriendo todo", rango_dict), ("SortedList.irange", rango_ordenado)]:
    t = min(timeit.repeat(f, number=3, repeat=3)) / 3
    print(f"{nombre:>22}: {len(f())} precios entre 20 y 20,50 en {t * 1000:8.3f} ms")
```

2. Córrelo (tarda unos segundos en armar el millón de precios):

```
# Windows (PowerShell)
python rangos.py

# macOS y Linux
python3 rangos.py
```

**Qué observar:** entre 20 y 23 USD hay nueve productos, de la «Sartén modelo A» a la «Cafetera modelo A» (`SKU-00040`, 22,90) y las «Mancuernas modelo C», y salen ya ordenados. El sucesor de 50 es el «Peluche modelo F» a 51,90 y el predecesor, los «Bloques modelo B» (`SKU-00175`) a 48,90; 155 de los 200 productos cuestan menos de 50. Con un millón de precios, las dos formas encuentran los mismos 987, pero el `dict` tarda decenas de milisegundos porque mira todo, y la lista ordenada, centésimas de milisegundo: más de mil veces menos. Los tiempos dependen de tu máquina.

## Árboles B en una sección: muchos hijos por nodo para leer menos del disco (los índices de las bases de datos están en Bases de datos)

Todo lo anterior supone que seguir un puntero es barato. Con los datos en disco, no. Leer un bloque cuesta del orden de diez milisegundos en un disco mecánico y de decenas de microsegundos en uno de estado sólido, frente a unos cien nanosegundos de la memoria principal, y el disco no entrega una llave suelta sino una **página** (*page*) entera, de 4, 8 o 16 KiB (*kibibytes*, de 1.024 bytes). Un AVL de mil millones de llaves tiene unos 30 niveles: 30 lecturas de disco por búsqueda. La idea es meter **muchas llaves en cada nodo**, tantas como quepan en una página.

Rudolf Bayer y Edward McCreight presentaron en 1970 el **árbol B** (*B-tree*). En la versión de grado mínimo $t \ge 2$, cada nodo guarda sus llaves en orden y, si no es hoja, tiene un hijo más que llaves: el hijo $i$ contiene las llaves que caen entre la llave $i - 1$ y la $i$ del nodo. Todo nodo salvo la raíz tiene entre $t - 1$ y $2t - 1$ llaves, y **todas las hojas están a la misma profundidad**. Buscar lee un nodo por nivel y hace una búsqueda binaria dentro de él. Insertar baja hasta una hoja; si un nodo se llena, se **divide** en dos y la llave del medio sube al padre, así que el árbol crece por la raíz y nunca se desbalancea. El árbol 2-3-4 de la figura anterior es el caso $t = 2$.

**Teorema 6.9** (altura de un árbol B). Un árbol B de grado mínimo $t$ con $n \ge 1$ llaves tiene altura $h \le \log_t \dfrac{n+1}{2}$.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#c6-arbolb).** La raíz tiene al menos una llave y, si $h \ge 1$, al menos dos hijos. Cada nodo interno que no es la raíz tiene al menos $t$ hijos. Entonces en la profundidad $i \ge 1$ hay al menos $2t^{i-1}$ nodos, cada uno con al menos $t - 1$ llaves, y

$$
n \;\ge\; 1 + (t-1)\sum_{i=1}^{h} 2t^{i-1} \;=\; 1 + 2(t-1)\frac{t^h - 1}{t - 1} \;=\; 2t^h - 1.
$$

Despejando, $t^h \le (n+1)/2$. $\blacksquare$

∎

Con páginas de unos mil hijos ($t = 500$), mil millones de llaves caben en un árbol de altura 3: cuatro lecturas por búsqueda, y la raíz y el segundo nivel, que se consultan en cada búsqueda, suelen quedar en la memoria. Por eso los índices de casi todas las bases de datos relacionales y muchos sistemas de archivos son árboles B o su variante B+, que guarda los datos solo en las hojas y las enlaza para recorrer rangos. Cómo los usa una base de datos está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html), y el modelo de memoria externa, en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html). La idea sirve también en memoria: el `BTreeMap` de Rust es un árbol B, porque varias llaves seguidas aprovechan mejor las líneas de caché del capítulo 1.

## *Tries*: el autocompletado del buscador de la tienda

Cuando alguien escribe «ca» en el buscador de la tienda, el equipo del buscador quiere mostrar enseguida las búsquedas más frecuentes que empiezan así: cafetera, cable, camiseta. Es una **consulta por prefijo** (*prefix query*). Un árbol de búsqueda de palabras la responde con el sucesor, pero cada comparación de cadenas cuesta hasta una operación por letra, y todas las palabras con «ca» repiten esas dos letras.

El ***trie***, también llamado **árbol de prefijos** (*prefix tree*), aprovecha esa repetición. René de la Briandais lo propuso en 1959, y Edward Fredkin le dio el nombre en 1960, del inglés *retrieval*, recuperación. Cada nodo representa un prefijo y tiene un hijo por cada letra que puede seguir; la raíz es el prefijo vacío. Una palabra es el camino de la raíz a un nodo marcado como **final** (*terminal*). Las palabras que comparten un prefijo comparten el camino, y las que empiezan con «ca» son exactamente las que cuelgan del nodo «ca».

```
class NodoTrie:
    def __init__(self):
        self.hijos = {}               # letra -> NodoTrie
        self.final = False

def insertar(raiz, palabra):
    u = raiz
    for letra in palabra:
        u = u.hijos.setdefault(letra, NodoTrie())
    u.final = True

def nodo_del_prefijo(raiz, prefijo):
    u = raiz
    for letra in prefijo:
        if letra not in u.hijos:
            return None               # ninguna palabra empieza así
        u = u.hijos[letra]
    return u
```

Buscar o insertar una palabra de $L$ letras cuesta $O(L)$, **sin importar cuántas palabras haya**: con 26 búsquedas o con veinte millones, llegar al nodo «ca» son dos pasos. El precio es la memoria: hasta un nodo por letra guardada. Un arreglo de hijos con una casilla por letra es lo más rápido y desperdicia casi todas; un diccionario, como arriba, ahorra memoria.

*Diagrama: **El *trie* del autocompletado.** Seis búsquedas que empiezan con «ca» (cable, cafetera, cámara, camiseta, carpa y cartuchera), dibujadas de izquierda a derecha, una letra por nodo, sin tildes. Las dos primeras letras se guardan una sola vez; después el árbol se ramifica en b, f, m y r. Los nodos verdes son finales: ahí termina una búsqueda completa. En azul, el camino de «cam», que visita cuatro nodos con la raíz; de él cuelgan cámara y camiseta.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-diagrama-7))

Para autocompletar hay que elegir, entre todo lo que cuelga del nodo, las palabras más buscadas, y recorrer el subárbol de «c» puede ser enorme. Lo habitual es guardar en cada nodo sus $k$ sugerencias más frecuentes: una consulta cuesta $O(L + k)$.

Las ramas sin bifurcaciones, como «etera» después de «caf», se pueden comprimir en una sola arista con varias letras: es el ***trie* comprimido** o **árbol radix** (*radix tree*), y su versión binaria, **Patricia** (*Practical Algorithm To Retrieve Information Coded In Alphanumeric*), la publicó Donald Morrison en 1968. Los *tries* comprimidos están en los enrutadores, que buscan el prefijo más largo de una dirección IP (*Internet Protocol*, el protocolo de internet; en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html)).

> **Laboratorio interactivo: Autocompletado: escribe letra por letra y mira el camino en el *trie* y las palabras que quedan**
>
> El buscador ya tiene 26 búsquedas de una semana, con cuántas veces se escribió cada una. Empieza con «ca»: mira el camino de la raíz, el subárbol que cuelga del último nodo y las cinco sugerencias. Agrega una «m» y mira cómo se achica el subárbol. Compara los dos contadores: los nodos que visitó el *trie* y las letras que habría comparado recorrer la lista entera. Después escribe una letra que no siga a ninguna, como «cx»: ¿en cuántos pasos sabe el *trie* que no hay nada?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html#06-lab-3

### Práctica (en la terminal): Un *trie* con los artículos del catálogo

Vas a armar un *trie* con los 36 artículos del catálogo («Cafetera», «Cámara web», «Cojín»…), cada uno con sus productos, y a autocompletar varios prefijos contando los nodos visitados. Usa la carpeta `algoritmos` con el entorno activado y el módulo `catalogo.py`.

1. Guarda este programa como `trie.py`:

```
"""Un trie con los artículos del catálogo: autocompletar letra por letra.

Uso: python trie.py
"""
import bisect
import unicodedata

from catalogo import catalogo

def normalizar(texto):
    """Minúsculas y sin tildes: «Cámara» y «camara» se buscan igual."""
    sin_tildes = unicodedata.normalize("NFD", texto.lower())
    return "".join(c for c in sin_tildes if unicodedata.category(c) != "Mn")

class NodoTrie:
    __slots__ = ("hijos", "productos")

    def __init__(self):
        self.hijos = {}                  # letra -> NodoTrie
        self.productos = []              # los productos del artículo que termina en este nodo

def insertar(raiz, nombre, producto):
    u = raiz
    for letra in normalizar(nombre):
        u = u.hijos.setdefault(letra, NodoTrie())
    u.productos.append(producto)

def autocompletar(raiz, prefijo, limite=5):
    """Devuelve hasta `limite` artículos que empiezan con el prefijo, en orden alfabético."""
    u, visitados = raiz, 1
    for letra in normalizar(prefijo):    # bajar una letra por nodo
        if letra not in u.hijos:
            return [], visitados
        u, visitados = u.hijos[letra], visitados + 1
    encontrados, pila = [], [u]          # recoger lo que cuelga del nodo
    while pila:
        v = pila.pop()
        if v.productos:
            encontrados.append(v.productos)
        pila += [v.hijos[c] for c in sorted(v.hijos, reverse=True)]
    return encontrados[:limite], visitados

productos = catalogo()
raiz = NodoTrie()
for sku, nombre, _, precio in productos:
    articulo = nombre.split(" modelo ")[0]           # «Cafetera modelo A» -> «Cafetera»
    insertar(raiz, articulo, (articulo, sku, precio))

total = 0
pila = [raiz]
while pila:
    v = pila.pop()
    total += 1
    pila += v.hijos.values()
articulos = sorted({normalizar(p[1].split(" modelo ")[0]) for p in productos})
print(f"El trie tiene {total} nodos para {len(articulos)} artículos que suman {sum(map(len, articulos))} letras.")

for prefijo in ["c", "ca", "cám", "co", "taza"]:
    sugerencias, visitados = autocompletar(raiz, prefijo)
    print(f"\n«{prefijo}»: {visitados} nodos visitados")
    for grupo in sugerencias:
        desde = min(precio for _, _, precio in grupo)
        print(f"   {grupo[0][0]:<18} {len(grupo)} productos, desde {desde:6.2f} USD")

# La alternativa sin trie: la lista ordenada de artículos y dos búsquedas binarias.
inicio = bisect.bisect_left(articulos, "ca")
fin = bisect.bisect_left(articulos, "cb")
print(f"\nCon la lista ordenada y bisect, posiciones {inicio} a {fin - 1}: {articulos[inicio:fin]}")
```

2. Córrelo:

```
# Windows (PowerShell)
python trie.py

# macOS y Linux
python3 trie.py
```

**Qué observar:** el *trie* tiene 271 nodos para 36 artículos que suman 314 letras: los prefijos compartidos, como «ca» o «co», se guardan una vez. Cada prefijo visita un nodo por letra más la raíz: «c» visita 2 y «cám» visita 4; la tilde se normaliza. Con «ca» salen Cafetera, Calculadora, Cámara web, Cargador y Carpeta; con «taza», el *trie* se detiene en el tercer nodo, porque ningún artículo sigue con «z». Al final, la lista ordenada con dos búsquedas binarias encuentra los mismos cinco artículos, a $O(L \log n)$ en lugar de $O(L)$.

> **Un caso real.** El núcleo de Linux decide qué proceso corre en cada procesador con un árbol rojinegro. Desde la versión 2.6.23, de 2007, el planificador CFS (*Completely Fair Scheduler*, planificador completamente justo) de Ingo Molnár guarda las tareas listas ordenadas por el tiempo de procesador que llevan consumido y elige la de más a la izquierda, la que menos ha corrido, con un puntero guardado para leerla en $O(1)$. Cada tarea que se despierta o se duerme es una inserción o un borrado en $O(\log n)$. EEVDF (*Earliest Eligible Virtual Deadline First*, primero el plazo virtual más temprano entre las tareas elegibles), el planificador que lo reemplazó en la versión 6.6 (2023), cambió el criterio de elección, pero sigue guardando las tareas en un árbol rojinegro. Cómo planifica un sistema operativo está en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

> **En la práctica.** **Tres estructuras para un mismo catálogo.** El equipo del buscador de la tienda encuentra la ficha de un SKU en una tabla hash, que no necesita orden; responde los filtros «precio entre» con un diccionario ordenado, que da rangos y sucesores, y autocompleta con un *trie* que guarda en cada nodo las cinco búsquedas más frecuentes de la semana y se reconstruye cada noche. Debajo, la base de datos guarda los productos en un árbol B+. Lo que decide cada vez es qué operación tiene que ser barata.

## La idea clave

Un árbol binario de búsqueda guarda las llaves de modo que el inorden las da ordenadas; buscar, insertar, borrar y encontrar el sucesor bajan por un camino y cuestan $O(h)$. Con llaves al azar, $h$ es logarítmica y una búsqueda cuesta unas $1{,}39 \log_2 n$ comparaciones para $n$ grande; con llaves en orden, como los SKU de las altas, el árbol se vuelve una lista y $h = n - 1$. Las rotaciones cambian la forma sin cambiar el inorden, y con ellas el AVL mantiene $h \le 1{,}44 \log_2(n+1)$ y el rojinegro, $h \le 2 \log_2(n+1)$ con pocas rotaciones por operación, por eso lo eligen las bibliotecas. El árbol B abre cada nodo a cientos de hijos para leer pocas páginas del disco, y el *trie* busca por letras en $O(L)$, sin importar cuántas palabras tenga. Un árbol balanceado garantiza altura logarítmica, y con ella búsquedas, inserciones y borrados en O(log n).

## Pruébate

### Pruébate

- **Escribe el preorden y el postorden del árbol que resulta de insertar 50, 30, 70, 20, 40 y 60 en ese orden.**
  Respuesta: El árbol tiene raíz 50, con 30 (hijos 20 y 40) a la izquierda y 70 (hijo izquierdo 60) a la derecha. Preorden: 50 30 20 40 70 60. Postorden: 20 40 30 60 70 50.
- **En el árbol de la figura 1, ¿cuál es el sucesor de 61 y cuál el de 175?**
  Respuesta: 61 tiene subárbol derecho, así que su sucesor es el mínimo de ese subárbol: 72. 175 es el máximo del árbol: no tiene sucesor, y la función devuelve None.
- **Al borrar un nodo con dos hijos se usa su sucesor. ¿Por qué el sucesor no puede tener hijo izquierdo?**
  Respuesta: Porque es el mínimo del subárbol derecho: se llega a él bajando siempre a la izquierda, y se detiene justo cuando no hay hijo izquierdo. Por eso borrarlo de su lugar original cae en el caso de cero o un hijo.
- **¿Cuántos nodos tiene como mínimo un AVL de altura 4? ¿Y uno de altura 5?**
  Respuesta: N(h) = F(h+3) − 1: N(4) = F(7) − 1 = 12 y N(5) = F(8) − 1 = 20. También sale de N(h) = N(h−1) + N(h−2) + 1 con N(2) = 4 y N(3) = 7.
- **¿Por qué una inserción en un AVL hace a lo sumo una rotación (simple o doble), y un borrado puede necesitar varias?**
  Respuesta: Después de la rotación, el subárbol rebalanceado vuelve a la altura que tenía antes de insertar, así que ningún ancestro nota el cambio. Al borrar, la rotación puede dejar el subárbol un nivel más bajo que antes, y eso puede desbalancear al ancestro siguiente, hasta la raíz.
- **¿Qué altura puede tener, como máximo, un árbol B de grado mínimo 100 con un millón de llaves?**
  Respuesta: h ≤ log₁₀₀((10⁶ + 1)/2) ≈ log₁₀₀(500.000) ≈ 2,85, así que h ≤ 2: tres niveles, tres lecturas de página por búsqueda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué descubrió Jeffrey Eppinger en 1983 sobre la altura de un árbol de búsqueda cuando se alternan muchas inserciones y borrados de Hibbard al azar, y por qué el borrado asimétrico tiene la culpa?
   Pista: busca «Eppinger 1983 empirical study insertion deletion binary search trees».
2. ¿Qué es un *treap* y cómo usa prioridades al azar para que el árbol tenga la forma de uno construido con llaves al azar, aunque lleguen en orden?
   Pista: busca «treap Seidel Aragon randomized search trees».
3. ¿Qué es un árbol rojinegro inclinado a la izquierda (*left-leaning red-black tree*) y por qué su código es mucho más corto?
   Pista: busca «Sedgewick 2008 left-leaning red-black trees».
4. ¿Qué es un árbol de búsqueda ternario y en qué se diferencia de un *trie* con un arreglo de hijos?
   Pista: busca «Bentley Sedgewick 1997 ternary search trees».
5. ¿Qué es un árbol de Merkle-Patricia y para qué lo usa la cadena de bloques de Ethereum?

## Para saber más

### Para saber más

- [Open Data Structures: Red-Black Trees](https://opendatastructures.org/ods-python/9_Red_Black_Trees.html) · el capítulo de árboles rojinegros del libro abierto de Pat Morin, con su relación con los árboles 2-3-4, en inglés
- [AVL Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/AVLtree.html) · el visualizador de David Galles (Universidad de San Francisco), con árboles AVL, rojinegros, B y tries, en inglés
- [Red-black Trees (rbtree) in Linux](https://docs.kernel.org/core-api/rbtree.html) · la documentación de los árboles rojinegros del núcleo de Linux, en inglés
- [Sorted Containers](https://grantjenks.com/docs/sortedcontainers/) · la documentación del paquete de la práctica, con su comparación contra árboles, en inglés
