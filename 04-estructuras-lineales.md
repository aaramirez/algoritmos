---
titulo: "Arreglos, listas, pilas y colas"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arreglos, listas, pilas y colas

*El carrito de compras, la cola de pedidos por preparar y el botón de deshacer del panel de la tienda guardan lo mismo, una secuencia, pero cada uno necesita que una operación distinta sea barata. Este capítulo separa lo que una estructura promete de cómo lo cumple, demuestra que el arreglo dinámico agrega al final en tiempo constante amortizado y arma con arreglos y listas enlazadas las pilas, las colas y las deques que usan todos los capítulos que siguen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Tipo abstracto frente a implementación: qué promete y cómo lo cumple

Tienda Ejemplo guarda secuencias por todas partes: el carrito de cada cliente, los pedidos pagados que el área de reparto atiende en orden de llegada, los cambios que se pueden deshacer en el editor de fichas del panel interno. Las tres guardan «una cosa detrás de otra», pero el carrito se recorre entero, la cola saca siempre del frente y el historial, siempre del final.

> **Imagínalo así.** El menú de un restaurante dice qué platos hay y qué trae cada uno, pero no cómo se cocinan. Dos cocinas pueden servir el mismo menú: una tiene la sopa siempre lista y tarda en las parrillas; la otra hace todo al momento. Para el cliente, el menú es el mismo; lo que cambia es cuánto espera según lo que pida.

Un **tipo abstracto de datos** (*abstract data type*, ADT) es el menú: un conjunto de operaciones con lo que cada una promete, sin decir cómo. Una **estructura de datos** (*data structure*) es la cocina: una manera concreta de organizar los datos en la memoria para cumplir esas promesas. Barbara Liskov y Stephen Zilles formularon la idea en 1974: un programa que usa un tipo solo a través de sus operaciones no se rompe cuando cambia la implementación.

El tipo abstracto de este capítulo es la **secuencia** (*sequence*), o lista: elementos en orden, con operaciones para obtener el de la posición $i$, insertar o borrar en una posición, buscar, agregar al final y contar. El arreglo y la lista enlazada cumplen ese contrato con costos muy distintos.

*Diagrama: **Un tipo abstracto, dos implementaciones.** Arriba, el contrato de la secuencia: seis operaciones, sin una palabra sobre la memoria. En el medio, dos maneras de cumplirlo con los mismos cinco SKU: un arreglo dinámico, un bloque contiguo con casillas libres al final, y una lista enlazada, nodos sueltos unidos por **punteros** (*pointers*), cada uno con la dirección del nodo siguiente. Abajo, el costo de cada operación en el peor caso: el arreglo gana al obtener por posición; la lista, al insertar o borrar al principio o junto a un nodo que ya se tiene. Buscar un valor cuesta lo mismo en las dos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-1))

Los lenguajes reflejan esa separación. En Java, `List` es una **interfaz** (*interface*), un contrato sin código, que implementan `ArrayList` y `LinkedList`. En Python, `collections.abc.MutableSequence` describe el contrato y `list` es un arreglo dinámico, no una lista enlazada, pese a su nombre. No hay una estructura mejor que otra en general: hay una que hace barata la operación que más se usa.

## El arreglo: acceso en tiempo constante y memoria contigua

Un **arreglo** (*array*) es un bloque de memoria **contiguo** (*contiguous*) dividido en $n$ casillas del mismo tamaño $w$, numeradas desde 0. Si la primera casilla está en la dirección $b$, la casilla $i$ está en

$$
\text{dirección}(A[i]) = b + i \cdot w.
$$

Para leer `A[5]` el procesador no recorre nada: hace una multiplicación y una suma y va directo. Es el acceso en tiempo constante que el modelo RAM del capítulo 1 supone, y el arreglo es la estructura que lo hace realidad. La fórmula explica también por qué los índices empiezan en 0, la convención que Edsger Dijkstra defendió en 1982 en [«Why numbering should start at zero»](https://www.cs.utexas.edu/~EWD/transcriptions/EWD08xx/EWD831.html).

El precio del bloque contiguo aparece al insertar. Para meter un elemento en la posición $k$ hay que correr un lugar a la derecha los $n - k$ que están desde ahí, empezando por el último para no pisar ninguno; borrar los corre a la izquierda. Al principio, el peor caso, es $\Theta(n)$. Y el tamaño se fija al pedir el bloque: si se llena, no hay dónde crecer.

*Diagrama: **El arreglo en la memoria.** Arriba, ocho casillas de 8 bytes que empiezan en la dirección 1000: `A[5]` está en 1000 + 8 · 5 = 1040, y llegar ahí no requiere mirar las anteriores. En el medio, insertar el SKU 51 en la posición 2: los cuatro elementos de la derecha se corren un lugar, del último al primero (① a ④), y recién entonces se escribe el 51 (⑤). Abajo, lo que guarda cada casilla: en una `list` de Python, referencias a objetos que viven en otra parte; en un arreglo de NumPy o del módulo `array`, los valores mismos, uno detrás de otro.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-2))

La contigüidad tiene además un premio que el modelo RAM no ve. La memoria le entrega al procesador **líneas de caché** (*cache lines*) de 64 bytes, así que al leer un valor de 8 bytes llegan también sus siete vecinos: recorrer un arreglo en orden usa todo lo que llega, y saltar de nodo en nodo por la memoria desperdicia casi todo. La práctica de la caché del capítulo 1 lo midió; el porqué está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html).

## El arreglo dinámico: duplicar al llenarse y el costo amortizado constante (el análisis amortizado a fondo está en Algoritmos avanzados)

Un carrito puede tener 1 producto o 40, y nadie sabe cuántos de antemano. El **arreglo dinámico** (*dynamic array*) separa dos números: el **tamaño** (*size*), cuántos elementos hay, y la **capacidad** (*capacity*), cuántas casillas tiene el bloque. Agregar escribe en la primera casilla libre; si no queda ninguna, pide un bloque del **doble** de capacidad, copia todo y libera el viejo.

```
class ArregloDinamico:
    def __init__(self):
        self.A, self.tam = [None], 0           # capacidad 1

    def agregar(self, x):
        if self.tam == len(self.A):            # lleno: duplicar
            nuevo = [None] * (2 * len(self.A))
            for i in range(self.tam):          # copiar cuesta tam
                nuevo[i] = self.A[i]
            self.A = nuevo
        self.A[self.tam] = x
        self.tam += 1
```

Una inserción que copia es cara: cuesta tanto como los elementos que ya hay. Pero las copias son cada vez más espaciadas, y lo que importa es el total.

**Teorema 4.1** (costo de n inserciones al final). Sea un arreglo dinámico que empieza vacío con capacidad 1 y duplica su capacidad cuando se llena. Si cada escritura y cada copia de un elemento cuestan 1, una secuencia cualquiera de $n \ge 1$ operaciones `agregar` cuesta en total menos de $3n$.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#c4-dinamico).** Cada `agregar` escribe un elemento: en total, $n$. Además, el arreglo copia cuando está lleno, y eso ocurre justo cuando el tamaño es igual a la capacidad. Las capacidades son $1, 2, 4, 8, \dots$, así que la copia número $j$ (contando desde 0) mueve $2^j$ elementos y la hace la inserción número $2^j + 1$. Solo cuentan las inserciones que ocurren, $2^j + 1 \le n$: las copias son las de $j = 0, 1, \dots, J$, con $2^J \le n - 1$. El total copiado es

$$
\sum_{j=0}^{J} 2^j = 2^{J+1} - 1 \le 2(n - 1) - 1 < 2n.
$$

Sumando las escrituras, el costo total es menor que $n + 2n = 3n$. $\blacksquare$

∎

Repartido entre las $n$ operaciones, cada `agregar` cuesta menos de 3: es $O(1)$ **amortizado** (*amortized*). No es un promedio sobre entradas al azar, como el caso medio del capítulo 1, sino una garantía para **cualquier** secuencia: una operación puede costar $\Theta(n)$, pero ninguna secuencia de $n$ cuesta más de $3n$.

Hay una manera contable de verlo, el **método del banquero** (*accounting method*). Cada `agregar` paga 3 monedas: gasta 1 en escribir su elemento y guarda 2. Cuando el arreglo pasa de capacidad $m$ a $2m$, los $m/2$ elementos que llegaron desde la última duplicación tienen $2 \cdot m/2 = m$ monedas ahorradas, justo lo que cuesta copiar los $m$ elementos. El saldo nunca es negativo, así que 3 monedas por operación alcanzan. Este método y el del potencial están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

*Diagrama: **El costo de cada inserción en un arreglo que se duplica.** Cada barra es una de las 17 primeras inserciones, empezando con capacidad 1. La parte azul es escribir el elemento; la naranja, copiar todo al bloque nuevo. Las inserciones 2, 3, 5, 9 y 17 encuentran el arreglo lleno y forman picos de 2, 3, 5, 9 y 17; las demás cuestan 1. La línea morada es el costo promedio acumulado: se queda por debajo de 3, la cota del teorema. Debajo de las barras, la capacidad después de cada inserción. Abajo, las copias por elemento con tres reglas de crecimiento, medidas en la práctica: multiplicar por 2 o por 1,5 da una constante; sumar 100 casillas, un número que crece con $n$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-3))

El factor 2 no es obligatorio. Con un factor $c > 1$, las copias suman menos de $n \cdot c/(c - 1)$: 2 por elemento con $c = 2$, 3 con $c = 1{,}5$. En cambio, crecer **sumando** $k$ casillas copia $k + 2k + 3k + \dots$, del orden de $n^2/(2k)$ elementos: $\Theta(n)$ por inserción. `ArrayList` de Java y el `std::vector` de Microsoft crecen un 50 %; el de GCC duplica; la `list` de CPython reserva alrededor de un 12,5 % de más (capacidades 4, 8, 16, 24, 32, 40, 52, 64…). Un factor grande copia menos; uno chico desperdicia menos memoria. Al borrar, el arreglo se achica a la mitad solo cuando el uso baja de un cuarto, por la misma razón que la tabla hash del capítulo 5: con un solo umbral, insertar y borrar en el borde haría redimensionar cada vez.

### Práctica (en la terminal): Mira crecer una lista de Python y cuenta las copias

Vas a ver cuándo la `list` de Python pide un bloque más grande, a contar las copias de tres reglas de crecimiento y a medir qué pasa al insertar siempre al principio. Usa la biblioteca estándar y `catalogo.py` del capítulo 1. Entra a la carpeta del curso y activa el entorno (si no la tienes, créala como en el capítulo 1):

```
# Windows (PowerShell)
cd $HOME\algoritmos
.venv\Scripts\activate

# macOS y Linux
cd ~/algoritmos
source .venv/bin/activate
```

1. Guarda este programa como `arreglo.py`:

```
"""El arreglo dinámico por dentro: cuándo crece una lista de Python y cuánto cuesta crecer."""
import sys
import timeit

from catalogo import catalogo

# 1. Una lista de Python guarda referencias de 8 bytes; getsizeof deja ver su capacidad.
skus, antes = [], 0
for sku, *_ in catalogo():
    skus.append(sku)
    capacidad = (sys.getsizeof(skus) - sys.getsizeof([])) // 8
    if capacidad != antes:
        print(f"Al agregar el elemento {len(skus):3d}: capacidad {antes:3d} -> {capacidad:3d}")
        antes = capacidad

# 2. Un arreglo dinámico hecho a mano que cuenta cuántos elementos copia al crecer.
def copias(n, crecer):
    capacidad, tam, copiados = 1, 0, 0
    for _ in range(n):
        if tam == capacidad:
            copiados += tam                 # pedir un bloque nuevo y copiar todo
            capacidad = crecer(capacidad)
        tam += 1
    return copiados

print("\n        n   copias por elemento: duplicar   x1,5   sumar 100")
for n in (1_000, 10_000, 100_000, 1_000_000):
    print(f"{n:>9_}".replace("_", ".") +
          f"   {copias(n, lambda c: 2 * c) / n:23.2f}"
          f"   {copias(n, lambda c: c + max(1, c // 2)) / n:5.2f}"
          f"   {copias(n, lambda c: c + 100) / n:9.1f}")

# 3. Agregar al final frente a insertar al principio.
print("\n      n   append al final   insert(0) al principio")
for n in (20_000, 40_000, 80_000):
    t_fin = timeit.timeit("a = []\nfor i in range(n): a.append(i)", globals={"n": n}, number=3) / 3
    t_ini = timeit.timeit("a = []\nfor i in range(n): a.insert(0, i)", globals={"n": n}, number=3) / 3
    print(f"{n:>7_}".replace("_", ".") + f"   {t_fin * 1000:11.1f} ms   {t_ini * 1000:16.1f} ms")
```

2. Córrelo (tarda unos segundos):

```
# Windows (PowerShell)
python arreglo.py

# macOS y Linux
python3 arreglo.py
```

**Qué observar:** con Python 3.12 en 64 bits, la capacidad pasa por 4, 8, 16, 24, 32, 40, 52, 64, 76… hasta 200, un 12,5 % más cada vez (otras versiones pueden variar). Duplicar da entre 1 y 2 copias por elemento y multiplicar por 1,5, entre 2 y 3, como predice $c/(c-1)$; sumar 100 da 4,5, 49,5, 499,5 y 4.999,5: crece con $n$. En los tiempos, `append` se duplica al duplicar $n$ y `insert(0, …)` se multiplica por unos 4 (en la máquina donde se probó, de 127 a 544 y a 2.103 ms): cada inserción mueve todo, y el total es $\Theta(n^2)$.

## Listas enlazadas simples y dobles, y el nodo centinela

La otra manera de guardar una secuencia renuncia a la contigüidad, como una búsqueda del tesoro donde cada pista dice dónde está la siguiente. En una **lista enlazada** (*linked list*), cada elemento vive en un **nodo** (*node*) con el dato y un puntero al nodo siguiente. La lista se conoce por su primer nodo, la **cabeza** (*head*), y el último apunta a `None`. Allen Newell, Cliff Shaw y Herbert Simon la idearon en 1955 y 1956 para su lenguaje IPL, y Lisp (1958) construyó sobre ella todo un lenguaje.

```
class Nodo:
    def __init__(self, dato, sig=None):
        self.dato, self.sig = dato, sig

def insertar_inicio(lista, x):           # Θ(1)
    lista.cabeza = Nodo(x, lista.cabeza)

def insertar_despues(p, x):              # Θ(1): p es un nodo que ya tienes
    p.sig = Nodo(x, p.sig)

def obtener(lista, i):                   # Θ(i): hay que dar i saltos
    p = lista.cabeza
    for _ in range(i):
        p = p.sig
    return p.dato
```

Es el arreglo al revés. Insertar al principio, o después de un nodo que ya se tiene en la mano, cambia dos punteros sin mover datos: $\Theta(1)$. Pero llegar a la posición $i$ cuesta $i$ saltos. Con un puntero a la **cola** (*tail*), el último nodo, agregar al final es $\Theta(1)$; borrar el último, no, porque hay que modificar al penúltimo, y en una lista simple solo se llega a él recorriendo.

> **Laboratorio interactivo: Arreglo o lista: inserta al principio, al final y en medio, y compara cuántos elementos se mueven y cuántos punteros cambian**
>
> El arreglo y la lista empiezan con los mismos 8 SKU, y el arreglo está lleno. Elige insertar o borrar, al principio, en medio o al final, y pulsa «Hacer 1 vez»: en naranja, lo que se movió o se recorrió; en azul, lo nuevo y los punteros que cambiaron. La tabla acumula los costos. Inserta 10 veces al principio y después 10 veces al final, y compara las dos columnas. ¿Qué operación es cara para el arreglo y barata para la lista? ¿Y al revés? Borra el último varias veces: ¿por qué la lista simple tiene que recorrer?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-lab-1

### La lista doble

Una **lista doblemente enlazada** (*doubly linked list*) agrega a cada nodo un puntero `ant` al anterior. Cuesta un puntero más por nodo, pero ahora un nodo que se tiene en la mano se puede borrar en $\Theta(1)$, sin buscar a su predecesor:

```
n.ant.sig = n.sig
n.sig.ant = n.ant
```

Solo que esas dos líneas fallan en los bordes. Si `n` es el primero, `n.ant` es `None` y hay que mover la cabeza; si es el último, la cola; si es el único, las dos. Insertar en una lista vacía también es un borde. Cada borde es un `if`, y cada `if`, un lugar donde equivocarse.

### El nodo centinela

El truco que elimina los bordes es un nodo falso. Un **centinela** (*sentinel*, o *dummy node*) es un nodo sin dato que nunca se borra. En la **lista doble circular con centinela**, `c.sig` es el primer nodo y `c.ant`, el último; con la lista vacía, los dos apuntan a la propia `c`. Todo nodo de datos tiene siempre anterior y siguiente, aunque sea el centinela, y las operaciones no preguntan nada:

```
def insertar_despues(p, x):    # insertar al inicio: p = c; al final: p = c.ant
    n = Nodo(x)
    n.ant, n.sig = p, p.sig
    p.sig.ant = n
    p.sig = n

def borrar(n):                 # n es un nodo de datos, nunca c
    n.ant.sig = n.sig
    n.sig.ant = n.ant
```

La corrección descansa en un invariante, como los del capítulo 1, pero de una estructura de datos en lugar de un ciclo.

**Teorema 4.2** (el invariante de la lista con centinela). Llama $I$ a la propiedad «para todo nodo $x$ de la estructura, incluido $c$, vale `x.sig.ant` $= x$ y `x.ant.sig` $= x$». Si $I$ vale antes de `insertar_despues(p, x)` o de `borrar(n)`, vale después.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#c4-centinela).** En `insertar_despues`, sea $q$ el valor de `p.sig` antes de la operación; por $I$, `q.ant` $= p$. Al terminar: `n.ant` $= p$ y `p.sig` $= n$, así que `n.ant.sig` $= n$; `n.sig` $= q$ y `q.ant` $= n$, así que `n.sig.ant` $= n$. Para $p$: `p.sig.ant` $=$ `n.ant` $= p$, y `p.ant` no cambió. Para $q$: `q.ant.sig` $=$ `n.sig` $= q$, y `q.sig` no cambió. Ningún otro nodo cambió. Si $p = q$ (la lista estaba vacía y $p = c$), los dos argumentos valen a la vez, porque `p.sig` y `p.ant` pasan a ser $n$.

En `borrar(n)`, sean $a$ = `n.ant` y $s$ = `n.sig`. Después, `a.sig` $= s$ y `s.ant` $= a$, así que $a$ y $s$ siguen cumpliendo $I$ entre ellos, y $n$ ya no es parte de la estructura. Si $a = s$, se trata de $c$ con un solo nodo de datos, y queda `c.sig` $=$ `c.ant` $= c$. $\blacksquare$

∎

*Diagrama: **Tres listas enlazadas.** Arriba, una lista simple: insertar 51 después del nodo `p` (el 40) cambia dos punteros, y el orden importa: primero el nodo nuevo apunta al 61 (①), después `p` apunta al nuevo (②). Al revés, el 61 y todo lo que sigue quedarían perdidos. En el medio, una lista doble: cada nodo apunta al anterior y al siguiente, y borrar un nodo conocido son dos asignaciones, salvo en los bordes, marcados en naranja. Abajo, la lista doble circular con centinela: el nodo `c`, sin dato, cierra el círculo, y con la lista vacía apunta a sí mismo. Los bordes desaparecen.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-4))

> **Laboratorio interactivo: Lista enlazada: inserta y borra nodos, con y sin centinela, y mira los casos especiales que desaparecen**
>
> Empieza «Sin centinela»: inserta y borra en los dos extremos, después pulsa «Vaciar» e inserta un nodo, y borra hasta dejar uno solo. En el código, las líneas azules son las que se ejecutaron y las naranjas, los casos especiales. Pasa a «Con centinela» y repite lo mismo: mira el contador de preguntas y de casos especiales de cada versión. ¿Qué hace el centinela cuando la lista está vacía?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-lab-2

Las listas con centinela son de todos los días. El núcleo (*kernel*) de Linux enlaza procesos y dispositivos con `list_head`, una lista doble circular cuya cabeza hace de centinela. La versión en Python puro de `collections.OrderedDict` lo dice en un comentario: el centinela nunca se borra, «lo que simplifica el algoritmo». Y `functools.lru_cache` combina una tabla hash del capítulo 5, que encuentra el nodo de cada llave, con una lista doble que lo mueve al frente al usarlo y saca el del fondo cuando la caché se llena.

Aun así, la lista pierde contra el arreglo más seguido de lo que dice su tabla: cada nodo es un objeto aparte, con decenas de bytes de más, y recorrerla salta por la memoria. Bjarne Stroustrup, el creador de C++, mostró en 2012 que insertar y borrar en posiciones al azar era más rápido con `std::vector` que con `std::list` aun con cientos de miles de elementos, porque las dos tienen que **buscar** la posición primero. La lista gana cuando ya se tiene el nodo en la mano, como en el `lru_cache`.

## Pilas: deshacer, paréntesis balanceados y evaluar expresiones

En una pila de platos se pone el plato arriba y se saca el de arriba. Una **pila** (*stack*) es el tipo abstracto donde **el último en entrar es el primero en salir** (*last in, first out*, LIFO): **apilar** (*push*) pone un elemento arriba, **desapilar** (*pop*) saca el de arriba y **tope** (*top*) lo mira sin sacarlo. Con un arreglo dinámico que opera al final (en Python, `append` y `pop`) o con una lista enlazada que opera en la cabeza, todo cuesta $\Theta(1)$, amortizado en el primer caso.

El ejemplo más visible es **deshacer** (*undo*). En el editor de fichas de la tienda, cada cambio se apila, y Ctrl+Z desapila el último y lo revierte. Lo deshecho pasa a una segunda pila, la de **rehacer** (*redo*), que se vacía con cada cambio nuevo. La **pila de llamadas** (*call stack*) del capítulo 2, donde cada llamada apila su marco, es la pila más usada del mundo: cada hilo (*thread*) de ejecución de cada programa tiene la suya.

### Paréntesis balanceados

Una expresión como `(13,90 + 2 × [79,90 − {5}])` está **balanceada** si cada signo que abre tiene quien lo cierre, del mismo tipo y en orden. Formalmente, ignorando los demás caracteres, son balanceadas la cadena vacía, `(B)`, `[B]` y `{B}` si $B$ lo es, y la concatenación $B_1B_2$ de dos balanceadas. Contar no basta: `)(` tiene uno de cada uno y no está balanceada, y `( [ ) ]` tampoco, porque se cruzan.

La pila lo decide en una pasada: cada signo que abre se apila, y cada uno que cierra desapila el de arriba y comprueba que sea su pareja. Falla si la pila está vacía al cerrar, si la pareja no coincide o si al final quedan signos abiertos.

**Teorema 4.3** (corrección del verificador de paréntesis). El verificador acepta una cadena si y solo si la cadena está balanceada. Hace $\Theta(n)$ operaciones de pila para una cadena de largo $n$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#c4-parentesis).** **Si está balanceada, la acepta.** Se prueba algo más fuerte, por inducción sobre la definición: si $B$ está balanceada y el verificador la lee empezando con cualquier pila $S$, termina con la pila $S$, sin fallar y sin tocar nada de $S$. Para la cadena vacía es inmediato. Para `(B)`: el `(` se apila sobre $S$; por hipótesis, $B$ deja la pila en $S$ más `(`; el `)` encuentra arriba su pareja y la desapila. Igual con `[B]` y `{B}`. Para $B_1B_2$: $B_1$ deja $S$ y $B_2$ empieza con $S$. Con $S$ vacía, la cadena termina con la pila vacía y se acepta.

**Si la acepta, está balanceada.** Por inducción en el largo. La cadena vacía está balanceada. Si $w$ no es vacía y se acepta, su primer signo abre (si cerrara, fallaría con la pila vacía). Sea $j$ el primer momento en que la pila vuelve a quedar vacía, que existe porque al final está vacía. Hasta ahí, el primer signo nunca salió de la pila, así que el signo de la posición $j$ es su pareja y $w = (u)v$ (o con corchetes o llaves). Al leer $u$, la pila nunca bajó del primer signo, así que el verificador acepta $u$ por sí sola; también acepta $v$, que empieza y termina con la pila vacía. Las dos son más cortas que $w$: por hipótesis están balanceadas, y entonces $w$ también.

Cada carácter provoca a lo sumo una operación de pila de costo $\Theta(1)$. $\blacksquare$

∎

> **Laboratorio interactivo: Pila de paréntesis: escribe una expresión y mira la pila decidir si está balanceada**
>
> Avanza paso a paso con la expresión del ejemplo: cada signo que abre sube a la pila y cada uno que cierra se encuentra con el de arriba. Después elige los ejemplos que fallan, «Sobra un cierre», «Falta un cierre» y «Se cruzan», y mira en qué paso se decide. Escribe tus propias expresiones: ¿cuánto llega a medir la pila con `((([[[{{{}}}]]])))`?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-lab-3

Ningún **autómata finito** (*finite automaton*), una máquina de estados con memoria fija, reconoce los paréntesis balanceados de cualquier profundidad; con una pila, sí. Esa escalera, de los autómatas finitos a los **autómatas de pila** (*pushdown automata*), que agregan una pila, se sube en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

### Evaluar expresiones

El total del pedido 59521, un reloj de 13,90 USD y dos parlantes de 79,90, es `13,90 + 2 × 79,90`, y para evaluarlo hay que saber que la multiplicación va primero. La **notación postfija** (*postfix notation*), o **polaca inversa** (*reverse Polish notation*, RPN), pone cada operador después de sus operandos: `13,90 2 79,90 × +`, sin paréntesis ni precedencias. El nombre viene de la notación prefija del lógico polaco Jan Łukasiewicz (1924).

Se evalúa con una pila: cada número se apila; cada operador desapila dos, opera y apila el resultado. Friedrich Bauer y Klaus Samelson propusieron en 1955 usar así una pila para traducir fórmulas, y la calculadora HP-35 (1972) se manejaba en notación polaca inversa.

*Diagrama: **Una pila calcula el total de un pedido.** Arriba, la expresión infija, como se escribe, pasa a postfija con la playa de maniobras: el × queda antes que el + porque tiene mayor precedencia. Abajo, cinco pasos, uno por ficha. ① a ③ apilan los tres números. ④ El × desapila 79,90 y 2, los multiplica y apila 159,80. ⑤ El + desapila 159,80 y 13,90 y apila 173,70, el total del pedido. El elemento recién apilado está en azul. Cada ficha cuesta $\Theta(1)$, así que evaluar es lineal.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-5))

Para pasar de infija a postfija, Dijkstra publicó en 1961 la **playa de maniobras** (*shunting yard*): los números van directo a la salida y los operadores esperan en una pila, como vagones en un desvío, hasta que llega uno de menor o igual precedencia o un `)`. Las máquinas virtuales (*virtual machines*) de Java, WebAssembly y Python, los programas que ejecutan su código ya traducido, trabajan con código postfijo: son **máquinas de pila** (*stack machines*), y construir un compilador para una de ellas es tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

### Práctica (en la terminal): Una pila que verifica, traduce y evalúa

Vas a programar el verificador de paréntesis, la playa de maniobras y la evaluación postfija, y a comprobar que Python compila las expresiones para una máquina de pila. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior.

1. Guarda este programa como `pila.py`:

```
"""Tres usos de una pila: paréntesis balanceados, pasar a notación postfija y evaluarla."""
PAREJA = {")": "(", "]": "[", "}": "{"}

def balanceado(texto):
    pila = []                                   # una lista de Python es una pila: append y pop al final
    for i, c in enumerate(texto):
        if c in "([{":
            pila.append(c)
        elif c in ")]}":
            if not pila:
                return f"no: el '{c}' de la posicion {i} no tiene quien lo abra"
            if pila.pop() != PAREJA[c]:
                return f"no: el '{c}' de la posicion {i} cierra otro tipo de signo"
    return "si" if not pila else f"no: falta cerrar {''.join(pila)}"

PRECEDENCIA = {"+": 1, "-": 1, "*": 2, "/": 2}

def a_postfija(fichas):
    """El algoritmo de la playa de maniobras (shunting yard) de Dijkstra, para + - * / y paréntesis."""
    salida, ops = [], []
    for f in fichas:
        if f in PRECEDENCIA:
            while ops and ops[-1] != "(" and PRECEDENCIA[ops[-1]] >= PRECEDENCIA[f]:
                salida.append(ops.pop())
            ops.append(f)
        elif f == "(":
            ops.append(f)
        elif f == ")":
            while ops[-1] != "(":
                salida.append(ops.pop())
            ops.pop()                           # descarta el "("
        else:
            salida.append(f)                    # un número va directo a la salida
    while ops:
        salida.append(ops.pop())
    return salida

def evaluar(postfija):
    pila = []
    for f in postfija:
        if f in PRECEDENCIA:
            b, a = pila.pop(), pila.pop()       # el de arriba es el segundo operando
            pila.append({"+": a + b, "-": a - b, "*": a * b, "/": a / b}[f])
        else:
            pila.append(float(f))
        print(f"   {f:>6}  pila: {[round(x, 2) for x in pila]}")
    return pila.pop()

for t in ["(13.90 + 2 * [79.90 - {5}])", "(()", "())", "( [ ) ]", "{[()()]}"]:
    print(f"{t:30} balanceado? {balanceado(t)}")

for expresion in ["13.90 + 2 * 79.90", "( 13.90 + 2 ) * 79.90"]:
    postfija = a_postfija(expresion.split())
    print(f"\n{expresion}  ->  postfija: {' '.join(postfija)}")
    print(f"   valor: {evaluar(postfija):.2f}")
```

2. Córrelo, y después pídele a Python que muestre cómo compila una expresión parecida:

```
# Windows (PowerShell)
python pila.py
python -c "import dis; dis.dis('a + b * c')"

# macOS y Linux
python3 pila.py
python3 -c "import dis; dis.dis('a + b * c')"
```

**Qué observar:** el verificador acepta la primera y la última expresión y explica cada rechazo: en `())` sobra el cierre de la posición 2, en `(()` falta cerrar un `(` y en `( [ ) ]` el `)` encuentra un `[`. `13.90 + 2 * 79.90` pasa a `13.90 2 79.90 * +` y la pila termina en 173.7, el total del pedido; con paréntesis, la salida cambia de orden y da 1270.41. `dis` muestra lo mismo hecho por Python: tres `LOAD_NAME` apilan `a`, `b` y `c`, y dos `BINARY_OP`, `*` y después `+`, desapilan dos y apilan el resultado (en Python 3.10 o anteriores se llaman `BINARY_MULTIPLY` y `BINARY_ADD`).

## Colas y colas circulares: los pedidos de la tienda en orden de llegada

En la fila de un banco atienden primero al que llegó primero. Una **cola** (*queue*) es el tipo abstracto de esa fila: **el primero en entrar es el primero en salir** (*first in, first out*, FIFO). Sus operaciones son **encolar** (*enqueue*), que agrega al final, y **desencolar** (*dequeue*), que saca el del frente.

En Tienda Ejemplo, cada pedido con el pago aprobado entra a la cola de preparación (el 60235, el 60236, el 60237…) y cada preparador libre toma el del frente. Atender primero al que vence antes es la cola de prioridad del capítulo 7; aquí manda el orden de llegada.

La implementación ingenua, una `list` con `append` y `pop(0)`, corre todo el arreglo en cada `pop(0)`: $\Theta(n)$ por pedido y $\Theta(n^2)$ para atender la cola. Hay dos implementaciones correctas: una lista enlazada que encola tras la cola y desencola en la cabeza, y la más usada, la **cola circular** (*circular queue*) o **búfer de anillo** (*ring buffer*).

La cola circular usa un arreglo de capacidad $m$ y dos números: `cabeza`, la casilla del primero, y `tam`, cuántos hay. El primero está en `A[cabeza]` y la próxima casilla libre es `(cabeza + tam) mod m`. Desencolar avanza la cabeza, también módulo $m$, y nada se mueve: los índices dan la vuelta como las agujas de un reloj.

```
class ColaCircular:
    def __init__(self, capacidad):
        self.A, self.cabeza, self.tam = [None] * capacidad, 0, 0

    def encolar(self, x):
        if self.tam == len(self.A):
            raise OverflowError("cola llena")
        self.A[(self.cabeza + self.tam) % len(self.A)] = x
        self.tam += 1

    def desencolar(self):
        if self.tam == 0:
            raise IndexError("cola vacia")
        x, self.A[self.cabeza] = self.A[self.cabeza], None
        self.cabeza, self.tam = (self.cabeza + 1) % len(self.A), self.tam - 1
        return x
```

Guardar `tam` evita una ambigüedad: con solo el índice del primero y el del próximo libre, una cola llena y una vacía se verían iguales. Si la cola se llena, se puede **rechazar** o hacer esperar al que encola, que frena a un productor (*producer*, el que encola) más rápido que el consumidor (*consumer*, el que desencola), o **crecer** como el arreglo dinámico, copiando desde la cabeza a un arreglo del doble. Con una capacidad potencia de 2, el módulo es una operación de bits, `i & (m - 1)`.

*Diagrama: **La cola circular y la ventana deslizante.** Arriba, una cola de 6 casillas por la que ya pasaron los pedidos 60235 y 60236. La cabeza está en la casilla 2, con el 60237, el próximo en salir; hay 5 pedidos, así que el 60242 entrará en la casilla (2 + 5) mod 6 = 1: después de la casilla 5 viene la 0. El 60241 ya dio la vuelta. Abajo, el máximo de cada ventana de 3 semanas de ventas. La fila «deque» muestra lo que guarda la deque después de cada semana, de adelante hacia atrás, y el de adelante (morado) es el máximo de la ventana. La ventana de las semanas 7 a 9 está resaltada.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html#04-diagrama-6))

Las colas circulares están debajo de casi todo lo que mueve datos: las tarjetas de red reciben paquetes en anillos que la tarjeta llena por un extremo y el sistema operativo vacía por el otro. Entre los servicios de una tienda, los pedidos viajan por **colas de mensajes** (*message queues*) como RabbitMQ, Kafka o Amazon SQS, que persisten la cola y la reparten entre máquinas; están en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). Y la búsqueda en anchura del capítulo 8 recorre un grafo con una cola.

## Deques y la ventana deslizante

Una **deque** (*double-ended queue*, cola de dos extremos; se pronuncia «dek») agrega y saca por los dos lados en $\Theta(1)$: generaliza a la pila y a la cola. La cola circular se vuelve deque con dos operaciones más, agregar adelante (la cabeza retrocede, módulo $m$) y sacar del final; así está hecha `ArrayDeque` de Java.

En Python, `collections.deque` es una lista doble de **bloques** de 64 casillas: los extremos cuestan $\Theta(1)$ sin copias, cada bloque aprovecha la caché, y el acceso por índice en el medio cuesta $\Theta(n)$. Con `maxlen`, descarta por un lado lo que sobra al agregar por el otro: «los últimos 10 productos vistos» o un deshacer limitado a 50 cambios son una línea.

### El máximo en una ventana deslizante

El equipo de ventas quiere, cada semana, el máximo de las ventas de un producto en las últimas 3 semanas, con las mismas doce semanas del capítulo 12: 12, 9, 15, 11, 18, 14, 20, 10, 16, 22, 19 y 25. Una **ventana deslizante** (*sliding window*) de largo $k$ son los últimos $k$ elementos, y avanza uno por vez. Recalcular cada máximo mira $k$ valores: $\Theta(nk)$. Con una deque basta $\Theta(n)$.

La idea es descartar a quien ya no puede ganar: si la semana 7 vendió 20, las anteriores que vendieron menos no volverán a ser máximo, porque toda ventana futura que las contenga contiene también a la semana 7. La deque guarda los índices de los candidatos, en orden de llegada y con ventas **decrecientes**:

```
from collections import deque

def maximos(a, k):
    d, res = deque(), []                 # índices con a[d[0]] > a[d[1]] > ...
    for i, x in enumerate(a):
        while d and a[d[-1]] <= x:       # no pueden volver a ser máximo: salen por atrás
            d.pop()
        d.append(i)
        if d[0] <= i - k:                # quedó fuera de la ventana: sale por delante
            d.popleft()
        if i >= k - 1:
            res.append(a[d[0]])          # el de adelante es el máximo
    return res
```

Los máximos son 15, 15, 18, 18, 20, 20, 20, 22, 22 y 25. El invariante: después de procesar la posición $i$, la deque tiene, en orden, índices de la ventana con valores estrictamente decrecientes, y el máximo de la ventana está entre ellos, así que es el de adelante. Los que salen por atrás valen a lo sumo $x$ y ya no pueden ganar en una ventana que contiene a $x$; el que sale por delante ya no está en la ventana.

El costo es otro argumento amortizado: una vuelta del `while` puede sacar muchos índices, pero cada índice entra una vez y sale a lo sumo una vez, así que toda la secuencia cuesta $\Theta(n)$. La misma técnica da el mínimo, y una suma que se actualiza al entrar y salir da el promedio móvil de «los últimos 7 días» sin volver a sumar.

Las deques también reparten trabajo en paralelo. En el **robo de trabajo** (*work stealing*) del `ForkJoinPool` de Java y de Cilk, cada procesador usa su deque como pila por un extremo, y uno que se queda sin trabajo roba del otro extremo de la deque de un vecino.

### Práctica (en la terminal): La cola de pedidos, una cola circular y la ventana deslizante

Vas a pasar ocho pedidos por una cola circular de 6 casillas, a medir cuánto cuesta atender una cola larga con `list.pop(0)` y con `deque.popleft()`, y a calcular los máximos de la ventana deslizante con las ventas del capítulo y con un millón de valores. Usa la carpeta `algoritmos` con el entorno activado, como en las prácticas anteriores.

1. Guarda este programa como `colas.py`:

```
"""Colas y deques: la cola de pedidos, una cola circular hecha a mano y el máximo en una ventana deslizante."""
import random
import timeit
from collections import deque

class ColaCircular:
    """Cola de capacidad fija sobre un arreglo: cabeza es el primero, tam cuántos hay."""

    def __init__(self, capacidad):
        self.A, self.cabeza, self.tam = [None] * capacidad, 0, 0

    def encolar(self, x):
        if self.tam == len(self.A):
            raise OverflowError("cola llena")
        self.A[(self.cabeza + self.tam) % len(self.A)] = x
        self.tam += 1

    def desencolar(self):
        if self.tam == 0:
            raise IndexError("cola vacia")
        x, self.A[self.cabeza] = self.A[self.cabeza], None
        self.cabeza, self.tam = (self.cabeza + 1) % len(self.A), self.tam - 1
        return x

# 1. Ocho pedidos pagados llegan a una cola circular de 6 casillas.
cola = ColaCircular(6)
for pedido in range(60235, 60240):
    cola.encolar(pedido)
print("Sale", cola.desencolar(), "y sale", cola.desencolar())
for pedido in range(60240, 60243):
    cola.encolar(pedido)
print("Arreglo por dentro:", cola.A, "| cabeza:", cola.cabeza, "| tam:", cola.tam)

# 2. Atender una cola de n pedidos: list.pop(0) frente a deque.popleft().
print("\n      n   lista.pop(0)   deque.popleft()")
for n in (25_000, 50_000, 100_000):
    t_lista = timeit.timeit("while c: c.pop(0)", setup=f"c = list(range({n}))", number=1)
    t_deque = timeit.timeit("while c: c.popleft()", setup=f"from collections import deque; c = deque(range({n}))", number=1)
    print(f"{n:>7_}".replace("_", ".") + f"   {t_lista * 1000:9.1f} ms   {t_deque * 1000:12.1f} ms")

# 3. El máximo de cada ventana de k semanas, con una deque de índices.
def maximos(a, k):
    d, res, ops = deque(), [], 0        # d guarda índices con valores decrecientes
    for i, x in enumerate(a):
        while d and a[d[-1]] <= x:      # los que no pueden volver a ser máximo salen por atrás
            d.pop()
            ops += 1
        d.append(i)
        ops += 1
        if d[0] <= i - k:               # el que salió de la ventana sale por delante
            d.popleft()
            ops += 1
        if i >= k - 1:
            res.append(a[d[0]])
    return res, ops

ventas = [12, 9, 15, 11, 18, 14, 20, 10, 16, 22, 19, 25]
print("\nVentas semanales:", ventas)
print("Máximo de cada ventana de 3 semanas:", maximos(ventas, 3)[0])
rng = random.Random(4)
grande = [rng.randint(0, 1000) for _ in range(1_000_000)]
res, ops = maximos(grande, 50)
ingenuo = (len(grande) - 49) * 50
print(f"Con un millón de valores y k = 50: {ops:_} operaciones de la deque contra {ingenuo:_} lecturas del método ingenuo".replace("_", "."))
```

2. Córrelo:

```
# Windows (PowerShell)
python colas.py

# macOS y Linux
python3 colas.py
```

**Qué observar:** salen el 60235 y el 60236, y el arreglo queda `[60241, 60242, 60237, 60238, 60239, 60240]` con la cabeza en 2: los dos últimos pedidos dieron la vuelta sin mover a nadie. `deque.popleft()` tarda pocos milisegundos y se duplica al duplicar $n$; `list.pop(0)` tarda cientos de veces más y se multiplica por cerca de 4 en cada fila (en la máquina donde se probó, 54, 257 y 1.110 ms). Los máximos son los del texto, y con un millón de valores la deque hace 1.999.997 operaciones, menos de $2n$ (un millón de entradas y 999.997 salidas, casi todas por atrás), contra casi 50 millones de lecturas: el costo no depende de $k$.

> **Un caso real.** En 2011, Martin Fowler describió la arquitectura de LMAX, una plataforma de operaciones financieras de Londres cuyo procesador de negocio atendía unos 6 millones de órdenes por segundo en un solo hilo. Su corazón, publicado como software libre con el nombre de Disruptor, es una cola circular de 20 millones de casillas que varios consumidores leen a la vez (uno guarda en disco, otro replica, otro ejecuta), cada uno con su contador; el productor no sobrescribe una casilla hasta que todos la leyeron. La capacidad es potencia de 2 para que el módulo sea una operación de bits, y los contadores son enteros de 64 bits que solo crecen. Un arreglo preasignado que se recorre en orden, en lugar de colas enlazadas con candados (*locks*) entre las etapas.

> **En la práctica.** **El equipo del buscador y el área de reparto.** El carrito es una `list`: se recorre para calcular el total y rara vez se inserta en medio. «Vistos recientemente» es una `deque(maxlen=10)`, y el editor de fichas guarda dos pilas. La cola de preparación vive en un servicio de colas de mensajes, para no perder pedidos si una máquina se reinicia; cuando el área de reparto quiso ordenar por fecha de entrega, se cambió por la cola de prioridad del capítulo 7 sin tocar a quienes encolan, porque solo usaban `encolar` y `desencolar`. Esa es la ventaja de programar contra el tipo abstracto.

## La idea clave

Un tipo abstracto de datos dice qué operaciones hay; una estructura de datos decide cuánto cuesta cada una. El **arreglo** llega a cualquier posición con una cuenta, en $\Theta(1)$, y aprovecha la caché, pero insertar en medio mueve todo lo de la derecha. El **arreglo dinámico** multiplica su capacidad al llenarse, y aunque una inserción copie todo, $n$ inserciones cuestan menos de $3n$: $O(1)$ amortizado. La **lista enlazada** inserta y borra junto a un nodo conocido en $\Theta(1)$, pero llega a la posición $i$ en $i$ saltos, y con un **centinela** se escribe sin casos especiales. Sobre ellas se arman la **pila** (deshacer, paréntesis, expresiones), la **cola** (los pedidos en orden de llegada, en un arreglo circular) y la **deque**, que da el máximo de una ventana deslizante en tiempo lineal. Elegir una estructura es elegir qué operación será barata y cuál será cara.

## Pruébate

### Pruébate

- **¿Por qué `A[i]` cuesta Θ(1) en un arreglo y Θ(i) en una lista enlazada?**
  Respuesta: En el arreglo, la dirección se calcula: base + i · w. En la lista, la única forma de llegar al i-ésimo nodo es seguir i punteros desde la cabeza.
- **Un arreglo dinámico que se duplica tiene 16 elementos y capacidad 16. ¿Cuánto cuesta la próxima inserción y por qué eso no contradice el O(1) amortizado?**
  Respuesta: Cuesta 17: copiar los 16 al bloque de 32 y escribir el nuevo. Pero las 15 siguientes cuestan 1 cada una: los picos son caros y cada vez más escasos, y n inserciones cuestan menos de 3n.
- **Si el arreglo creciera sumando 10 casillas en vez de duplicarse, ¿cuánto costarían n inserciones?**
  Respuesta: Copiaría 10 + 20 + 30 + … hasta n, del orden de n²/20 elementos: Θ(n²) en total, Θ(n) por inserción en promedio.
- **¿Qué casos especiales desaparecen en una lista doble circular con centinela?**
  Respuesta: Insertar en la lista vacía y borrar el primero, el último o el único nodo: todo nodo de datos tiene anterior y siguiente, aunque sea el centinela.
- **¿Qué responde el verificador de paréntesis con `{[(])}` y en qué paso?**
  Respuesta: Rechaza al leer el `]` de la posición 3: en la pila están `{`, `[` y `(`, y el de arriba, `(`, no es su pareja.
- **¿Por qué `list.pop(0)` es mala idea para una cola y qué conviene usar?**
  Respuesta: Porque corre todos los demás elementos: Θ(n) por operación y Θ(n²) para vaciar la cola. Conviene `collections.deque` con `popleft` o una cola circular, que desencolan en Θ(1).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué algunas bibliotecas eligen un factor de crecimiento menor que la razón áurea (≈ 1,618) para sus arreglos dinámicos?
   Pista: busca «fbvector growth factor memory reuse».
2. ¿Qué es una lista enlazada XOR y cómo guarda en un solo campo los dos punteros de una lista doble?
3. ¿Qué es un *gap buffer* y por qué lo usan editores de texto como Emacs para escribir en medio de un archivo?
   Pista: busca «gap buffer Emacs».
4. ¿Qué es una lista por saltos (*skip list*) y por qué buscar en ella cuesta O(log n) en promedio?
   Pista: busca «Pugh 1990 skip lists probabilistic alternative to balanced trees».
5. ¿Qué es el método del potencial del análisis amortizado y qué función de potencial sirve para el arreglo dinámico?
   Pista: busca «potential method dynamic table».

## Para saber más

### Para saber más

- [Open Data Structures: Array-Based Lists](https://opendatastructures.org/ods-python/2_Array_Based_Lists.html) · arreglos dinámicos, colas y deques sobre arreglos, del libro abierto de Pat Morin, en inglés
- [Open Data Structures: Linked Lists](https://opendatastructures.org/ods-python/3_Linked_Lists.html) · listas simples y dobles con nodo centinela, del mismo libro, en inglés
- [TimeComplexity](https://wiki.python.org/moin/TimeComplexity) · el costo de cada operación de list, deque, set y dict en CPython, en inglés
- [The LMAX Architecture](https://martinfowler.com/articles/lmax.html) · el artículo de Martin Fowler sobre LMAX, en inglés
