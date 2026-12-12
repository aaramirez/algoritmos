---
titulo: "Ordenamiento"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/algoritmos/03-ordenamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ordenamiento

*La búsqueda binaria del capítulo 1 solo funciona si el catálogo está ordenado, y mergesort, del capítulo 2, ordena en n log n. ¿Se puede hacer mejor? Este capítulo recorre los ordenamientos que importan (inserción, quicksort, conteo y radix), demuestra que ninguno que solo compare puede bajar de n log n y muestra qué usan Python, Java, C++, Rust y Go cuando llamas a sort.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/03-ordenamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué ordenar: buscar, agrupar y detectar duplicados en el catálogo

Tienda Ejemplo ordena su catálogo de 200 productos muchas veces al día: por SKU para buscar, por precio cuando el cliente pide «de menor a mayor», por categoría para armar la web. Casi nunca se ordena por ordenar: se ordena para que otra cosa sea barata.

> **Imagínalo así.** Piensa en una baraja que te reparten carta por carta. Casi todos hacen lo mismo sin pensarlo: toman cada carta nueva y la deslizan hasta su lugar entre las que ya tienen en la mano. Con cinco cartas funciona de maravilla. Con un mazo entero sería eterno, y por eso un crupier no ordena así: parte el mazo en montones, ordena cada uno y los junta. Este capítulo trata de las dos estrategias y de por qué la segunda no puede mejorarse mucho más.

Tres usos que se repiten en el curso:

- **Buscar.** Con el catálogo ordenado por SKU, la búsqueda binaria encuentra cualquier producto en 8 comparaciones en lugar de 200 (capítulo 1).
- **Agrupar.** Ordenados por categoría, los 35 productos de Hogar quedan juntos y se recorren de un tirón, sin revisar los otros 165.
- **Detectar duplicados.** El equipo de precios quiere saber cuántos precios se repiten. Comparando cada producto con todos hacen falta $\binom{200}{2} = 19.900$ comparaciones. Ordenando por precio, los iguales quedan vecinos y basta una pasada de 199: de los 200 precios, solo 81 son distintos, y el más repetido, 17,90 USD, lo tienen 14 productos.

El problema: dada una lista de $n$ elementos, cada uno con una **llave** (*key*) comparable (el precio, el SKU), devolver una **permutación** (*permutation*) de la lista con las llaves en orden no decreciente. Casi todo el capítulo trabaja en el **modelo de comparaciones** (*comparison model*): lo único que se puede hacer con dos llaves es preguntar cuál es menor. La última parte rompe esa regla, y gana velocidad.

## Inserción, selección y burbuja: los cuadráticos y cuándo la inserción gana

### Inserción

El **ordenamiento por inserción** (*insertion sort*) es el de la baraja: recorre la lista de izquierda a derecha y desliza cada elemento hacia la izquierda hasta que encuentra uno menor o igual.

```
def insercion(a):
    for i in range(1, len(a)):
        x = a[i]
        j = i - 1
        while j >= 0 and a[j] > x:
            a[j + 1] = a[j]          # desplaza a la derecha
            j -= 1
        a[j + 1] = x
```

Su invariante: *al empezar la vuelta $i$, el prefijo $a[0..i-1]$ contiene los mismos elementos que tenía al principio, ahora en orden*. Vale al inicio, porque un prefijo de un elemento está ordenado; cada vuelta inserta $a[i]$ en su lugar dentro del prefijo, y al terminar el prefijo es la lista entera.

*Diagrama: **La inserción ordena la muestra de la tienda.** Cada fila es una vuelta: la parte verde ya está ordenada y la caja azul es el elemento que se acaba de insertar; la flecha muestra cuánto se deslizó. 79,90 salta por encima de 331,90; 11,90 recorre todo el prefijo hasta el principio, con cinco desplazamientos. A la derecha, comparaciones y desplazamientos de cada vuelta. En total: 18 comparaciones y 12 desplazamientos, exactamente uno por cada **inversión** de la lista.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-1))

El costo depende de cuánto desorden haya, y hay una forma exacta de medirlo. Una **inversión** (*inversion*) es un par de posiciones $i < j$ con $a[i] > a[j]$: dos elementos en el orden equivocado. La muestra de 8 precios tiene 12; una lista ordenada, 0, y una invertida, $n(n-1)/2$, el máximo.

**Teorema 3.1** (la inserción y las inversiones). Si la lista tiene $I$ inversiones, la inserción hace exactamente $I$ desplazamientos y entre $I$ y $I + n - 1$ comparaciones. Por eso su costo es $\Theta(n + I)$: $\Theta(n)$ en el mejor caso y $\Theta(n^2)$ en el peor y en el caso medio.

**Demostración · [Teorema 3.1](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#a3-inversiones).** Cada desplazamiento mueve $a[j]$ una posición a la derecha, por encima de $x$, con $a[j] > x$ y $a[j]$ antes que $x$: deshace exactamente una inversión, la del par $(a[j], x)$, y no crea ni deshace ninguna otra, porque el orden relativo de los demás pares no cambia. Al final no queda ninguna, así que hubo $I$ desplazamientos. En cada vuelta $i$, cada comparación que da «mayor» produce un desplazamiento, y a lo sumo una comparación da «menor o igual» y detiene el ciclo: el total está entre $I$ e $I + n - 1$. Con $I = 0$ el costo es $n - 1$; con la lista invertida, $I = n(n-1)/2$. Si todas las permutaciones son igual de probables, cada uno de los $\binom{n}{2}$ pares está invertido con probabilidad $1/2$, y el valor esperado es $n(n-1)/4$, todavía cuadrático. $\blacksquare$

∎

El teorema dice cuándo la inserción gana. Si la lista está **casi ordenada** (pocas inversiones), es lineal: la tienda que agrega diez productos nuevos al final de un catálogo ordenado los acomoda en unas pocas comparaciones. Y para $n$ pequeño gana por sus constantes mínimas; por eso las bibliotecas terminan con inserción los trozos de una o dos decenas de elementos que deja la recursión de mergesort o quicksort.

### Selección y burbuja

El **ordenamiento por selección** (*selection sort*) busca el mínimo de la lista, lo pone primero, busca el mínimo del resto, lo pone segundo, y así. Hace siempre $n(n-1)/2$ comparaciones, esté como esté la lista: no aprovecha ningún orden previo. Su virtud: a lo sumo $n - 1$ intercambios, útil cuando escribir es mucho más caro que leer.

El **ordenamiento de burbuja** (*bubble sort*) recorre la lista intercambiando vecinos desordenados; tras cada pasada, el mayor de lo que queda «sube» al final. Si se detiene cuando una pasada no intercambia nada, es lineal con una lista ordenada, pero en general hace los mismos intercambios que la inserción y más comparaciones. Knuth, en el tercer tomo de *The Art of Computer Programming*, concluye que no tiene nada que lo recomiende salvo un nombre pegadizo.

### Práctica (en la terminal): Inserción y selección con los precios de la tienda

Vas a contar las comparaciones de los dos cuadráticos con los 200 precios en cuatro órdenes distintos, y a medir cuánto pierde la inserción frente a `sorted()` cuando la lista crece. Entra a la carpeta `algoritmos` del capítulo 1 y activa el entorno; el programa usa `catalogo.py`.

1. Guarda este programa como `cuadraticos.py`:

```
"""Inserción y selección sobre los precios de Tienda Ejemplo: comparaciones según cómo llegan los datos.

Uso: python cuadraticos.py
"""
import random
import time
from catalogo import catalogo

def insercion(a):
    """Ordena a en el lugar. Devuelve (comparaciones, desplazamientos)."""
    comps = movs = 0
    for i in range(1, len(a)):
        x, j = a[i], i - 1
        while j >= 0:
            comps += 1
            if a[j] <= x:
                break
            a[j + 1] = a[j]                    # desplaza a la derecha
            movs += 1
            j -= 1
        a[j + 1] = x
    return comps, movs

def seleccion(a):
    """Ordena a en el lugar. Devuelve (comparaciones, intercambios)."""
    comps = inter = 0
    for i in range(len(a) - 1):
        k = i
        for j in range(i + 1, len(a)):
            comps += 1
            if a[j] < a[k]:
                k = j
        if k != i:
            a[i], a[k] = a[k], a[i]
            inter += 1
    return comps, inter

precios = [p[3] for p in catalogo()]          # en orden de SKU: casi al azar por precio
rng = random.Random(3)
casi = sorted(precios)
cambios = 0
while cambios < 10:                           # diez cambios de vecinos distintos, al azar
    i = rng.randrange(len(casi) - 1)
    if casi[i] < casi[i + 1]:
        casi[i], casi[i + 1] = casi[i + 1], casi[i]
        cambios += 1
casos = {"en orden de SKU": precios, "casi ordenados": casi,
         "ya ordenados": sorted(precios), "invertidos": sorted(precios, reverse=True)}
print("Los 200 precios        inserción (comp, mov)   selección (comp, inter)")
for nombre, datos in casos.items():
    print(f"  {nombre:<20} {str(insercion(datos[:])):>22}   {str(seleccion(datos[:])):>22}")

print("\n     n   inserción     sorted()   inserción / sorted()")
for n in [1000, 2000, 4000, 8000]:
    datos = [rng.random() for _ in range(n)]
    t0 = time.perf_counter(); insercion(datos[:]); t1 = time.perf_counter()
    sorted(datos); t2 = time.perf_counter()
    print(f"{n:>6}   {(t1 - t0) * 1000:7.1f} ms   {(t2 - t1) * 1000:7.2f} ms   {(t1 - t0) / (t2 - t1):12.0f}")
```

2. Córrelo:

```
# Windows
python cuadraticos.py

# macOS y Linux
python3 cuadraticos.py
```

**Qué observar:** la selección hace 19.900 comparaciones en los cuatro casos. La inserción hace 199 con los precios ya ordenados, 209 con los casi ordenados (10 desplazamientos, uno por inversión) y unas 10.000 en orden de SKU, donde los precios están revueltos y hay 9.869 inversiones. Con los invertidos no llega a 19.900 porque los precios repetidos no son inversiones. En la tabla, duplicar $n$ multiplica el tiempo de la inserción por cerca de 4, y su desventaja frente a `sorted()` pasa de cientos a miles de veces (los tiempos dependen de tu máquina).

## Quicksort: partición de Lomuto y de Hoare, peor caso y pivote aleatorio con tiempo esperado O(n log n)

Mergesort divide sin pensar y trabaja al combinar. En 1959, durante una estancia en la Universidad Estatal de Moscú, Tony Hoare inventó lo opuesto: trabajar al dividir para que combinar no cueste nada. Lo publicó en 1961 como «Algorithm 64» en *Communications of the ACM*, y en 1962 con su análisis en *The Computer Journal*. Es el **quicksort**:

1. Elegir un elemento, el **pivote** (*pivot*).
2. **Partir** (*partition*) la lista: los menores o iguales que el pivote a la izquierda, los mayores a la derecha.
3. Ordenar cada lado por recursión. No hay paso 3: los dos lados ya están en su lugar relativo.

Todo el trabajo está en la partición, que se hace **en el lugar**, sin lista auxiliar. Hay dos formas clásicas.

### La partición de Lomuto

La popularizó Jon Bentley en *Programming Pearls*, que se la atribuye a Nico Lomuto. El pivote está al final; un índice $j$ recorre la lista y otro, $i$, marca dónde termina la zona de los menores o iguales.

```
def lomuto(a, lo, hi):
    p, i = a[hi], lo                 # el pivote está en a[hi]
    for j in range(lo, hi):
        if a[j] <= p:
            a[i], a[j] = a[j], a[i]
            i += 1
    a[i], a[hi] = a[hi], a[i]        # el pivote va a su lugar
    return i
```

El invariante: *al empezar cada vuelta, $a[lo..i-1] \le p$, $a[i..j-1] > p$ y $a[j..hi-1]$ está sin revisar*. Al terminar, la zona sin revisar está vacía, y el intercambio final deja el pivote entre las dos zonas, en la posición que ocupará en la lista ordenada. La partición hace exactamente $hi - lo$ comparaciones: una por elemento.

### La partición de Hoare

La original es más astuta. Dos índices avanzan desde los extremos hacia el centro: $i$ se detiene en un elemento mayor o igual que el pivote, $j$ en uno menor o igual, y se intercambian. Cuando se cruzan, la lista queda partida en dos zonas.

```
def hoare(a, lo, hi):
    p = a[lo]                        # el pivote está en a[lo]
    i, j = lo - 1, hi + 1
    while True:
        i += 1
        while a[i] < p:
            i += 1
        j -= 1
        while a[j] > p:
            j -= 1
        if i >= j:
            return j                 # a[lo..j] <= p <= a[j+1..hi]
        a[i], a[j] = a[j], a[i]
```

Hoare no deja el pivote en su lugar final: solo garantiza que todo lo de $a[lo..j]$ es menor o igual que todo lo de $a[j+1..hi]$, y la recursión sigue sobre esas dos zonas. A cambio, hace en promedio unas tres veces menos intercambios que Lomuto, porque solo mueve elementos que de verdad están del lado equivocado, y se porta bien con llaves repetidas.

*Diagrama: **Las dos particiones con el mismo pivote, 48,90.** Arriba, Lomuto con el pivote al final: los menores o iguales se van juntando a la izquierda; las cajas ámbar son los dos elementos que se intercambian en cada paso. Al final, 48,90 queda en la posición 4 (rosa = mayores, verde = menores o iguales), su lugar definitivo. Abajo, Hoare con el pivote llevado al principio: $i$ y $j$ avanzan desde los extremos y se intercambian cuando los dos están del lado equivocado. Tras tres intercambios se cruzan, y la lista queda partida en las posiciones 0 a 3 y 4 a 7, con el pivote todavía sin su lugar final.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-2))

### El peor caso

Si el pivote parte siempre la lista en dos mitades, la recurrencia es la de mergesort, $T(n) = 2T(n/2) + \Theta(n)$, y el costo es $\Theta(n \log n)$. Si lo parte en un lado vacío y otro con $n - 1$ elementos, es $T(n) = T(n-1) + \Theta(n)$, que suma $(n-1) + (n-2) + \cdots + 1 = n(n-1)/2$: $\Theta(n^2)$.

Y ese peor caso es fácil de provocar. Con la regla «el pivote es el primero» (o el último), una lista **ya ordenada** produce exactamente esa partición en cada nivel. El catálogo de la tienda viene ordenado por SKU: ordenarlo otra vez con esa regla cuesta 19.900 comparaciones y apila 199 llamadas recursivas.

*Diagrama: **El árbol de recursión de quicksort con 8 elementos.** Cada franja azul es una llamada con su trozo de la lista, y el cuadro ámbar es el pivote, que queda en su lugar. A la izquierda, la lista 1 a 8 ya ordenada con el primero como pivote: cada llamada separa solo el pivote, y el árbol se vuelve una escalera de 8 niveles con 7 + 6 + … + 1 = 28 comparaciones. A la derecha, con la mediana como pivote: 4 niveles y 13 comparaciones. La columna «comp.» suma las comparaciones de cada nivel.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-3))

Hay dos remedios. Uno es elegir mejor: la **mediana de tres** (*median of three*), la mediana del primero, el del medio y el último, arregla las listas ordenadas e invertidas. Pero quien conozca la regla puede fabricar entradas malas; en 1999 Doug McIlroy publicó «A Killer Adversary for Quicksort», que las construye para casi cualquier quicksort determinista. El otro remedio es que no haya regla que adivinar: elegir el pivote **al azar**.

```
import random

def quicksort(a, lo=0, hi=None):
    if hi is None:
        hi = len(a) - 1
    if lo < hi:
        k = random.randint(lo, hi)
        a[k], a[hi] = a[hi], a[k]    # el pivote al azar va al final
        q = lomuto(a, lo, hi)
        quicksort(a, lo, q - 1)
        quicksort(a, q + 1, hi)
```

Con el pivote al azar no hay entradas malas, solo ejecuciones con mala suerte, que son muy improbables. El costo pasa a ser una variable aleatoria, y se calcula su valor esperado.

**Teorema 3.2** (quicksort con pivote al azar). Con $n$ llaves distintas y el pivote elegido uniformemente al azar en cada llamada, el número esperado de comparaciones de quicksort, para **cualquier** entrada, es

$$
\mathbb{E}[C_n] = 2(n+1)H_n - 4n \;\le\; 2n \ln n \;\approx\; 1{,}39\, n \log_2 n,
$$

donde $H_n = 1 + \frac12 + \cdots + \frac1n$ es el $n$-ésimo **número armónico** (*harmonic number*), que crece como $\ln n$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#a3-quick-esperado).** Llamemos $z_1 < z_2 < \cdots < z_n$ a las llaves en orden. Dos llaves se comparan a lo sumo una vez, porque toda comparación es contra un pivote, y el pivote queda fuera de las llamadas siguientes. Sea $X_{ij}$ la **variable indicadora** (*indicator variable*) de que $z_i$ y $z_j$ ($i < j$) se comparan: vale 1 si se comparan y 0 si no; entonces $C_n = \sum_{i<j} X_{ij}$ y, por la **linealidad de la esperanza** (*linearity of expectation*: la esperanza de una suma es la suma de las esperanzas, aunque los términos dependan entre sí; [Matemáticas discretas, cap. 14](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html)),

$$
\mathbb{E}[C_n] = \sum_{i<j} \Pr[z_i \text{ y } z_j \text{ se comparan}].
$$

Mira el conjunto $Z_{ij} = \{z_i, z_{i+1}, \ldots, z_j\}$. Mientras ninguno de sus elementos sea elegido como pivote, todos siguen juntos en la misma llamada. El primero de $Z_{ij}$ que sea pivote decide: si es $z_i$ o $z_j$, los dos se comparan; si es uno del medio, $z_i$ y $z_j$ quedan en lados distintos y no se comparan nunca. Como el pivote es uniforme, cada uno de los $j - i + 1$ elementos de $Z_{ij}$ tiene la misma probabilidad de ser el primero, y

$$
\Pr[z_i \text{ y } z_j \text{ se comparan}] = \frac{2}{j - i + 1}.
$$

Agrupando por $d = j - i$, hay $n - d$ pares a distancia $d$:

$$
\mathbb{E}[C_n] = \sum_{d=1}^{n-1} (n-d)\,\frac{2}{d+1} = 2\sum_{k=2}^{n} \frac{n+1-k}{k} = 2(n+1)(H_n - 1) - 2(n-1) = 2(n+1)H_n - 4n.
$$

Como $H_n \le 1 + \ln n$, queda $\mathbb{E}[C_n] \le 2(n+1)(1 + \ln n) - 4n = 2n\ln n + (2\ln n + 2 - 2n) \le 2n\ln n$, porque $\ln n + 1 \le n$ para todo $n \ge 1$. $\blacksquare$

∎

Para el catálogo de 200 productos la fórmula da unas 1.563 comparaciones: lejos de las 19.900 del pivote malo, y solo un 2 % por encima de las 1.529 de $n \log_2 n$. Que el valor *esperado* sea bueno no bastaría si la variación fuera grande, pero no lo es: se puede demostrar que la probabilidad de gastar, digamos, el doble del valor esperado tiende a cero muy rápido cuando $n$ crece.

Dos detalles prácticos. Si la recursión va primero al lado **más chico** y el otro se resuelve con un ciclo, la pila queda en $O(\log n)$ aun en el peor caso. Y con Lomuto, una lista de llaves todas iguales vuelve a ser cuadrática; la solución es una **partición en tres** (*three-way partition*), menores, iguales y mayores: el problema de la bandera holandesa de Edsger Dijkstra.

> **Laboratorio interactivo: Quicksort con pivote malo: ordena una lista ya ordenada con el primer elemento como pivote y luego con uno al azar**
>
> Con la lista «ya ordenada» y el pivote «el primero», avanza paso a paso: cada franja de abajo es una partición y baja un nivel por elemento. Mira la profundidad y las comparaciones al final. Cambia el pivote a «al azar» y repite; después pulsa «Repetir 200 veces» para ver el mínimo, el promedio y el máximo. Prueba también la lista invertida: ¿cuáles reglas la arreglan y cuáles no?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-lab-2

### Práctica (en la terminal): Quicksort sobre el catálogo ya ordenado

Vas a ordenar los 200 SKU, que ya vienen en orden, con el primero como pivote y con uno al azar, y a comparar el promedio de 100 ejecuciones con la fórmula del teorema. Después vas a ver qué pasa con 5.000 elementos y el límite de recursión de Python. En `algoritmos`, con el entorno activo:

1. Guarda este programa como `quicksort.py`:

```
"""Quicksort con pivote malo y con pivote al azar sobre el catálogo de Tienda Ejemplo.

El catálogo ya viene ordenado por SKU: el peor caso del pivote «el primero».
Uso: python quicksort.py
"""
import random
import sys
from catalogo import catalogo

comparaciones = 0
profundidad = 0

def particion(a, lo, hi):
    """Lomuto: el pivote es a[hi]. Devuelve su posición final."""
    global comparaciones
    p, i = a[hi], lo
    for j in range(lo, hi):
        comparaciones += 1
        if a[j] <= p:
            a[i], a[j] = a[j], a[i]
            i += 1
    a[i], a[hi] = a[hi], a[i]
    return i

def quicksort(a, lo, hi, regla, rng, nivel=1):
    global profundidad
    if lo >= hi:
        return
    profundidad = max(profundidad, nivel)
    k = lo if regla == "primero" else rng.randint(lo, hi)
    a[k], a[hi] = a[hi], a[k]                 # el pivote elegido va al final
    q = particion(a, lo, hi)
    quicksort(a, lo, q - 1, regla, rng, nivel + 1)
    quicksort(a, q + 1, hi, regla, rng, nivel + 1)

def esperado(n):
    """Comparaciones esperadas con pivote al azar: 2(n+1)H_n - 4n."""
    return 2 * (n + 1) * sum(1 / k for k in range(1, n + 1)) - 4 * n

def correr(datos, regla, semilla=0):
    global comparaciones, profundidad
    comparaciones = profundidad = 0
    a = datos[:]
    quicksort(a, 0, len(a) - 1, regla, random.Random(semilla))
    assert a == sorted(datos)
    return comparaciones, profundidad

skus = [p[0] for p in catalogo()]             # ya ordenados
n = len(skus)
print("Catálogo de", n, "SKU, ya ordenado")
print("  pivote el primero: %d comparaciones, profundidad %d (n(n-1)/2 = %d)" % (*correr(skus, "primero"), n * (n - 1) // 2))
ejecuciones = [correr(skus, "azar", s) for s in range(100)]
prom = sum(c for c, _ in ejecuciones) / len(ejecuciones)
print(f"  pivote al azar, 100 ejecuciones: promedio {prom:.0f} comparaciones (fórmula {esperado(n):.0f}), "
      f"mínimo {min(c for c, _ in ejecuciones)}, máximo {max(c for c, _ in ejecuciones)}, "
      f"profundidad máxima {max(d for _, d in ejecuciones)}")

grande = list(range(5000))
print("\nLista ordenada de 5.000 (límite de recursión:", sys.getrecursionlimit(), ")")
print("  pivote al azar: %d comparaciones, profundidad %d (fórmula %.0f)" % (*correr(grande, "azar"), esperado(5000)))
try:
    correr(grande, "primero")
except RecursionError as e:
    print("  pivote el primero:", type(e).__name__, "-", e)
```

2. Córrelo:

```
# Windows
python quicksort.py

# macOS y Linux
python3 quicksort.py
```

**Qué observar:** con el primero como pivote, el catálogo ordenado cuesta exactamente 19.900 comparaciones, $n(n-1)/2$, con 199 niveles de recursión. Con el pivote al azar, el promedio de 100 ejecuciones queda muy cerca de las 1.563 de la fórmula (en la máquina donde se probó, 1.557), el peor de los 100 no llega a 2.000 y la profundidad no pasa de unas dos decenas. Con 5.000 elementos, el pivote al azar usa menos de 30 niveles y el primero revienta la pila con un `RecursionError`: el peor caso también puede romper el programa.

## Estabilidad y ordenar en el lugar

Dos propiedades que no se ven en la notación $O$ deciden a menudo qué algoritmo usar.

Un ordenamiento es **estable** (*stable*) si los elementos con llaves iguales conservan su orden original. El catálogo tiene 14 productos a 17,90 USD; ordenado por precio con un algoritmo estable, esos 14 siguen en orden de SKU: `SKU-00023`, `SKU-00026`, `SKU-00090`… Con uno inestable pueden salir en cualquier orden.

La estabilidad importa por una razón concreta: permite ordenar por **varias llaves** en pasadas sucesivas. Si el cliente pide «por categoría y, dentro de cada una, por precio», basta ordenar primero por precio y después, de forma estable, por categoría: la segunda pasada agrupa las categorías sin desordenar los precios dentro de cada una. Es lo que hace la tabla de una hoja de cálculo cuando haces clic en una columna y luego en otra, y es la idea del radix de más adelante.

Un ordenamiento es **en el lugar** (*in place*) si usa $O(1)$ memoria extra, o a lo sumo $O(\log n)$ para la pila, además de la lista. Con 200 productos da igual; con mil millones de registros, duplicar la memoria puede no ser posible. La tabla resume todo el capítulo; los costos son $\Theta(\cdot)$, y el caso medio de quicksort es con pivote al azar. Incluye **heapsort**, que se estudia en el capítulo 7: acomoda la lista, en el mismo arreglo, como un **montículo** (*heap*), un árbol con el mayor siempre arriba, y saca el mayor una y otra vez hacia el final.

| Algoritmo | Peor caso | Caso medio | Memoria | Estable |
|---|---|---|---|---|
| Inserción | $n^2$ | $n^2$ ($n$ si ya está ordenada) | $O(1)$ | sí |
| Selección | $n^2$ | $n^2$ | $O(1)$ | no |
| Burbuja | $n^2$ | $n^2$ | $O(1)$ | sí |
| Mergesort | $n \log n$ | $n \log n$ | $n$ | sí |
| Quicksort | $n^2$ | $n \log n$ | $\log n$ | no |
| Heapsort | $n \log n$ | $n \log n$ | $O(1)$ | no |
| Conteo | $n + k$ | $n + k$ | $n + k$ | sí |
| Radix | $d(n + k)$ | $d(n + k)$ | $n + k$ | sí |

Heapsort es el único de la tabla que junta $\Theta(n \log n)$ garantizado y memoria $O(1)$, y aun así casi nunca es el más rápido, porque salta por la memoria y desaprovecha la caché. Ninguno de los rápidos clásicos es a la vez estable, en el lugar y $\Theta(n \log n)$ en el peor caso.

## La cota inferior Ω(n log n) para ordenar por comparaciones: el árbol de decisión

Mergesort y heapsort hacen $O(n \log n)$ comparaciones. ¿Habrá algo mejor, un ordenamiento por comparaciones en $O(n)$ o en $O(n \log \log n)$? No, y se puede demostrar sin conocer el algoritmo: la cota vale para **todos** los que solo comparan.

La herramienta es el **árbol de decisión** (*decision tree*). Fija $n$ y piensa en un algoritmo cualquiera que solo compara llaves. Cada comparación que hace depende de las respuestas anteriores, así que su comportamiento es un árbol binario: cada nodo interno es una comparación «$a_i : a_j$», sus dos ramas son las respuestas y cada hoja es un orden de salida ya decidido. Una ejecución es un camino de la raíz a una hoja, y su largo es el número de comparaciones.

*Diagrama: **El árbol de decisión de la inserción con tres elementos a, b y c.** Cada óvalo azul compara dos llaves de la entrada original; la rama de la izquierda es la respuesta «menor que» y la de la derecha, «mayor que». Las hojas verdes son los seis órdenes posibles de salida, con cuántas comparaciones cuesta llegar a cada una. Dos hojas están a profundidad 2 y cuatro a profundidad 3. A la derecha, el argumento: un árbol de altura $h$ tiene a lo sumo $2^h$ hojas, y hacen falta al menos $3! = 6$, así que $h \ge \lceil \log_2 6 \rceil = 3$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-4))

**Teorema 3.3** (cota inferior para ordenar por comparaciones). Todo algoritmo que ordena $n$ llaves distintas usando solo comparaciones hace, en el peor caso, al menos $\lceil \log_2 n! \rceil$ comparaciones, y $\log_2 n! = \Omega(n \log n)$.

**Demostración · [Teorema 3.3](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#a3-cota).** Si el algoritmo es correcto, cada una de las $n!$ permutaciones de la entrada tiene que terminar en una hoja distinta: si dos permutaciones distintas llegaran a la misma hoja, el algoritmo haría los mismos movimientos con las dos y una de ellas saldría mal ordenada. Así, el árbol tiene al menos $n!$ hojas alcanzables. Un árbol binario de altura $h$ tiene a lo sumo $2^h$ hojas, porque cada nivel a lo sumo duplica los nodos del anterior. Entonces $2^h \ge n!$, es decir, $h \ge \log_2 n!$, y como $h$ es entero, $h \ge \lceil \log_2 n! \rceil$. La altura es el peor caso.

Para el orden: los $n/2$ factores más grandes de $n!$ valen al menos $n/2$ cada uno, así que $n! \ge (n/2)^{n/2}$ y

$$
\log_2 n! \;\ge\; \frac{n}{2}\log_2 \frac{n}{2} \;=\; \frac{n}{2}\log_2 n - \frac{n}{2} \;=\; \Omega(n \log n). \qquad \blacksquare
$$

∎

La fórmula de Stirling da el valor fino, $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n) \approx n \log_2 n - 1{,}44\,n$. Para los 200 productos son 1.246 comparaciones como mínimo; mergesort hace a lo sumo 1.345 y quicksort con pivote al azar, 1.563 en promedio. Con la muestra de 8 precios, $\lceil \log_2 8! \rceil = \lceil \log_2 40.320 \rceil = 16$, y el mergesort del capítulo 2 usó exactamente 16.

Con algo más de trabajo, el mismo argumento vale para el **caso medio**: la profundidad promedio de las hojas de un árbol con $n!$ hojas también es al menos $\log_2 n!$.

Que la cota se alcance exactamente es otra historia. Lester Ford y Selmer Johnson publicaron en 1959 la **inserción por fusión** (*merge insertion*), que llega a $\lceil \log_2 n! \rceil$ para todo $n \le 11$. Para $n = 12$ la cota da 29, pero en 1965 Mark Wells demostró, con una búsqueda exhaustiva por computadora, que hacen falta 30: la cota es un piso que no siempre se alcanza.

> **Laboratorio interactivo: Árbol de decisión: ordena tres elementos y cuenta las hojas que obligan a log₂(n!) comparaciones**
>
> Elige el orden de los tres precios de la entrada y mira el camino que recorre la inserción hasta su hoja. Cambia a la selección: su árbol tiene 8 hojas, y dos son imposibles, porque repite una comparación cuya respuesta ya podía deducir. Abajo, mueve n de 2 a 12 y compara la cota ⌈log₂ n!⌉ con mergesort, con el mejor algoritmo conocido y con la inserción. ¿En qué n la cota deja de alcanzarse?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-lab-3

## Ordenar sin comparar: conteo, radix y cubetas

La cota anterior tiene una letra chica: vale para algoritmos que **solo comparan**. Si se sabe algo más de las llaves (que son enteros pequeños, que son cadenas de cifras, que están repartidas de forma pareja), se puede usar la llave como **índice** de un arreglo, una operación que el árbol de decisión no contempla. Con eso se baja a tiempo lineal.

### Ordenamiento por conteo

Los 200 productos tienen una de 6 categorías. Para ordenarlos por categoría no hace falta comparar nada: se cuenta cuántos hay de cada una (35 de Hogar, 33 de cada una de las otras), se calcula dónde empieza cada grupo y se pone cada producto en su lugar. Es el **ordenamiento por conteo** (*counting sort*), descrito por Harold Seward en su tesis del MIT de 1954.

```
def conteo(a, k, llave):
    """Ordena a de forma estable; llave(x) es un entero entre 0 y k - 1."""
    cuenta = [0] * k
    for x in a:
        cuenta[llave(x)] += 1
    inicio, total = [0] * k, 0
    for v in range(k):               # dónde empieza cada valor en la salida
        inicio[v], total = total, total + cuenta[v]
    salida = [None] * len(a)
    for x in a:                      # en el orden original: estable
        salida[inicio[llave(x)]] = x
        inicio[llave(x)] += 1
    return salida
```

*Diagrama: **El ordenamiento por conteo sobre la muestra.** Arriba, los 8 productos de la muestra ya ordenados por precio; la llave es la categoría, un entero de 0 a 5, y ①…⑧ es el orden en que se recorren. A la derecha, la tabla: cuántos hay de cada categoría y dónde empieza cada grupo en la salida, que es la suma de las cuentas anteriores. Abajo, la salida: cada producto cae en `inicio[llave]` y ese inicio sube en 1. Los dos de Cocina (22,90 y 67,90) y los dos de Electrónica (79,90 y 331,90) salen en el orden en que entraron: el resultado queda por categoría y, dentro de cada una, por precio.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-7))

Cuesta $\Theta(n + k)$, con $k$ el número de valores posibles de la llave, y es estable porque recorre la entrada en orden. Es imbatible cuando $k$ es del orden de $n$ o menor. Para los precios en centavos, en cambio, $k$ llegaría a casi 40.000 para 200 productos: el arreglo de cuentas sería 200 veces más grande que la lista.

### Radix

La salida para llaves con un rango grande es ordenar **cifra por cifra**. El **radix** (*radix sort*), en su versión LSD (*least significant digit*, la cifra menos significativa primero), ordena por la última cifra, después por la penúltima y así hasta la primera, cada vez con un ordenamiento por conteo **estable**. Es el método de las clasificadoras de tarjetas perforadas que descienden de las máquinas de Herman Hollerith para el censo de Estados Unidos de 1890: la clasificadora repartía las tarjetas en 10 casilleros según una columna, el operador las juntaba en orden y repetía con la columna siguiente.

*Diagrama: **Radix LSD sobre la parte entera de los 8 precios de la muestra.** A la izquierda, la entrada: 013, 022, 067, 331, 079, 011, 036 y 048, con tres cifras cada una. Cada columna siguiente es una pasada estable por una sola cifra, la roja: unidades, decenas y centenas. Después de las unidades, 331 y 011 (terminados en 1) van primero; después de las decenas, 011 y 013 quedan en ese orden porque la pasada anterior ya los había ordenado por unidades. Tras la tercera pasada, la lista está ordenada sin una sola comparación entre precios.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-5))

**Teorema 3.4** (corrección y costo del radix LSD). Si las llaves tienen $d$ cifras en base $k$ y cada pasada es un ordenamiento estable por una cifra, después de la pasada $t$ la lista está ordenada según las $t$ últimas cifras. Con conteo en cada pasada, el costo total es $\Theta(d(n + k))$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#a3-radix).** Por inducción en $t$. Tras la pasada 1, la lista está ordenada por la última cifra. Supongamos que tras la pasada $t - 1$ está ordenada por las $t - 1$ últimas cifras, y toma dos llaves $x$ e $y$. Si su cifra $t$ (contando desde la derecha) es distinta, la pasada $t$ las deja en el orden de esa cifra, que es el orden según las $t$ últimas. Si es igual, la pasada, por ser estable, las deja en el orden en que estaban, que por hipótesis es el de las $t - 1$ últimas cifras, y con la cifra $t$ igual, también el de las $t$ últimas. Cada pasada de conteo cuesta $\Theta(n + k)$, y hay $d$. $\blacksquare$

∎

Sin estabilidad, la pasada $t$ desordenaría lo que lograron las anteriores. Para $n$ enteros de $b$ bits, tomar «cifras» de $r$ bits da $d = b/r$ pasadas con $k = 2^r$; con $r \approx \log_2 n$, el costo es $\Theta(bn/\log n)$, lineal si $b$ es $O(\log n)$. NumPy, por ejemplo, ordena con radix los enteros de 16 bits o menos cuando se le pide un orden estable.

### Cubetas

El **ordenamiento por cubetas** (*bucket sort*) supone que las llaves son números reales repartidos de forma uniforme en $[0, 1)$. Pone la llave $x$ en la cubeta $\lfloor n x \rfloor$ de $n$ cubetas, ordena cada una con inserción y las concatena: cada cubeta recibe en promedio una llave y el costo esperado es $\Theta(n)$. Si la suposición falla y todo cae en una cubeta, vuelve a ser cuadrático.

Ninguno de los tres contradice la cota del árbol de decisión: no son algoritmos de comparaciones. Usan la llave para calcular una dirección de memoria, algo que en el modelo RAM del capítulo 1 cuesta un paso y que un árbol de comparaciones no puede hacer.

## Lo que usan los lenguajes: Timsort, introsort y pdqsort

En producción nadie escribe su propio ordenamiento: llama a `sort`. Detrás hay híbridos que combinan las piezas de este capítulo para ganar con los datos reales, que rara vez están al azar: listas casi ordenadas, concatenaciones de dos ordenadas, listas al revés.

> **Laboratorio interactivo: Ocho algoritmos en paralelo: elige datos al azar, casi ordenados o invertidos y mira cuál termina primero**
>
> Elige el tipo de datos y pulsa «Reproducir»: los ocho algoritmos ordenan los mismos números, a razón de una operación por paso (una comparación, un movimiento o, en el conteo y el radix, la lectura de una llave). Las barras azules se comparan, las rojas se mueven, y el número que aparece al terminar es el puesto. Prueba los cuatro tipos de datos: ¿cuál gana con los casi ordenados? ¿Qué le pasa al quicksort con pocos valores distintos? ¿Qué algoritmos no se enteran de cómo vienen los datos?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-lab-1

**Timsort.** Tim Peters lo escribió en 2002 para Python 2.3, y desde entonces es el `sorted()` y el `list.sort()` de Python. Java lo adoptó en 2011 (Java 7) para ordenar objetos, Android lo hereda, y V8, el motor de JavaScript de Chrome, lo usa para `Array.prototype.sort` desde 2018. Es un mergesort **adaptativo**: busca **corridas** (*runs*), tramos ya en orden creciente o estrictamente decreciente (estos se dan vuelta), alarga las cortas hasta un mínimo (*minrun*, entre 32 y 64 elementos) con **inserción binaria** (*binary insertion sort*), la inserción de este capítulo pero buscando el lugar de cada elemento con una búsqueda binaria, y las mezcla de a pares. Una lista de menos de 64 elementos ni siquiera se parte: la inserción binaria la ordena entera. Cuando una corrida gana muchas veces seguidas, la mezcla entra en modo **galope** (*galloping*) y salta con una **búsqueda exponencial** (*exponential search*): mira 1, 2, 4, 8… posiciones adelante hasta pasarse y termina con una binaria en el último tramo. Desde Python 3.11, el orden de las mezclas sigue la regla de **powersort** de Ian Munro y Sebastian Wild (2018). Resultado: estable, $O(n \log n)$ en el peor caso y $n - 1$ comparaciones si la lista ya está ordenada.

*Diagrama: **Timsort sobre una lista de 21 números (ilustración).** Con tan pocos elementos, Timsort real lo ordenaría todo con inserción binaria; la figura usa un mínimo de corrida reducido a 6 para que se vean las corridas y las mezclas. ① Una pasada encuentra tres corridas naturales: una creciente de 8 (azul), una decreciente de 7 (rosa) y una creciente de 6 (verde). ② La decreciente se da vuelta en el lugar; una corrida más corta que el mínimo se alargaría con inserción binaria. ③ Las corridas vecinas se mezclan: primero la segunda con la tercera (13 elementos, morado) y al final todo. Si la entrada ya estaba ordenada, la pasada ① encuentra una sola corrida y el trabajo termina con $n - 1$ comparaciones.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/03-ordenamiento.html#03-diagrama-6))

**Introsort.** David Musser lo propuso en 1997 y es el `std::sort` de las bibliotecas de C++ más usadas: un quicksort con mediana de tres que vigila la profundidad de su recursión y, si pasa de unas $2 \log_2 n$ llamadas, cambia a heapsort para ese trozo. Los trozos pequeños se terminan con inserción. Tiene la velocidad de quicksort en el caso común y $O(n \log n)$ garantizado, pero no es estable; para eso C++ ofrece `std::stable_sort`, un mergesort.

**pdqsort.** El *pattern-defeating quicksort* de Orson Peters (publicado en 2016 y descrito en un artículo de 2021) mejora introsort: si una partición sale muy dispareja, revuelve un poco el arreglo para romper el patrón; reconoce trozos ya ordenados y trata bien las llaves repetidas. Go lo adoptó en 2022 (versión 1.19) para `sort.Sort`, y Rust lo usó en `sort_unstable` hasta que en 2024 (Rust 1.81) lo reemplazó por ipnsort, de Lukas Bergdoll y el mismo Orson Peters.

Java, para los tipos primitivos, usa el quicksort de **dos pivotes** (*dual-pivot quicksort*) de Vladimir Yaroslavskiy: ahí la estabilidad no importa, porque dos enteros iguales son indistinguibles.

### Práctica (en la terminal): Cuántas comparaciones hace sorted() y para qué sirve que sea estable

Vas a contar las comparaciones que Timsort le pide a Python con 100.000 números en cinco órdenes distintos, y a ordenar el catálogo por dos llaves con dos pasadas estables. En `algoritmos`, con el entorno activo:

1. Guarda este programa como `timsort.py`:

```
"""Cuántas comparaciones hace sorted() de Python (Timsort) según cómo llegan los datos, y su estabilidad.

Uso: python timsort.py
"""
import math
import random
from catalogo import catalogo

class Contada:
    """Envuelve un valor y cuenta cada comparación que Python le pide."""
    total = 0

    def __init__(self, v):
        self.v = v

    def __lt__(self, otro):
        Contada.total += 1
        return self.v < otro.v

def comparaciones(datos):
    Contada.total = 0
    sorted(Contada(v) for v in datos)
    return Contada.total

rng = random.Random(1)
n = 100_000
base = list(range(n))
casi = base[:]
for _ in range(100):                          # cien elementos fuera de lugar
    i, j = rng.randrange(n), rng.randrange(n)
    casi[i], casi[j] = casi[j], casi[i]
azar = base[:]
rng.shuffle(azar)
dos = sorted(azar[: n // 2]) + sorted(azar[n // 2:])
print(f"n = {n:_}".replace("_", "."), f"   log2(n!) = {math.lgamma(n + 1) / math.log(2):,.0f}".replace(",", "."))
for nombre, datos in [("ya ordenada", base), ("invertida", base[::-1]), ("dos mitades ordenadas", dos),
                      ("casi ordenada", casi), ("al azar", azar)]:
    print(f"  {nombre:<22} {comparaciones(datos):>10,}".replace(",", "."))

# Estabilidad: ordenar por categoría y, dentro de cada una, por precio, con dos pasadas.
productos = catalogo()
por_precio = sorted(productos, key=lambda p: p[3])
por_categoria = sorted(por_precio, key=lambda p: p[2])          # estable: respeta el orden por precio
assert por_categoria == sorted(productos, key=lambda p: (p[2], p[3]))
print("\nLos 5 productos más baratos de Hogar (empates en orden de SKU):")
for p in [p for p in por_categoria if p[2] == "Hogar"][:5]:
    print(f"  {p[0]}  {p[3]:6.2f}  {p[1]}")
```

2. Córrelo:

```
# Windows
python timsort.py

# macOS y Linux
python3 timsort.py
```

**Qué observar:** la lista ya ordenada y la invertida cuestan 99.999 comparaciones cada una, $n - 1$: Timsort ve una sola corrida (la invertida, decreciente, la da vuelta). Dos mitades ordenadas cuestan unas 200.000: dos corridas y una mezcla. Con cien elementos fuera de lugar, unas 111.000. Solo la lista al azar llega a millón y medio, apenas un 1 % sobre la cota $\log_2 n!$ de la primera línea. Abajo, la doble pasada equivale a ordenar por `(categoría, precio)`, y los dos cojines de 7,90 USD salen en orden de SKU.

> **Un caso real.** En 2015, Stijn de Gouw y Frank de Boer, del CWI (*Centrum Wiskunde & Informatica*, el instituto nacional de investigación en matemáticas e informática de los Países Bajos) de Ámsterdam, junto con colegas de Leiden y de Darmstadt, intentaron demostrar formalmente que Timsort es correcto con KeY, una herramienta de verificación de programas Java. La demostración no cerraba, y encontraron por qué: Timsort guarda las corridas pendientes en una pila de tamaño fijo, calculado con una regla sobre sus tamaños que solo se comprobaba en la cima de la pila. Con una entrada larga armada a propósito, la pila se desbordaba y Java lanzaba `ArrayIndexOutOfBoundsException` en `TimSort.pushRun`. El error estaba en Java, en Android y en Python, llevaba más de una década sin que las pruebas lo vieran, y OpenJDK y CPython lo corrigieron. Es el mismo mensaje del caso de la búsqueda binaria de Java del capítulo 1: probar no reemplaza a demostrar.

> **En la práctica.** **El equipo del buscador de la tienda.** El buscador no reordena los 200 productos con cada consulta: los guarda ordenados por cada criterio frecuente y, cuando cambia un precio, reubica ese producto, una inserción en una lista casi ordenada. Para «los 10 más baratos» usa un montículo (capítulo 7). Cuando ordena, llama a `sorted()` con `key=` y aprovecha la estabilidad para las llaves múltiples. Y lo que no cabe en memoria, como el histórico de pedidos, lo ordena la base de datos con un **ordenamiento externo** (*external sort*), un mergesort de trozos guardados en disco (los índices y el `ORDER BY` por dentro están en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)).

## La idea clave

Se ordena para que buscar, agrupar y detectar duplicados sea barato. La **inserción** cuesta $\Theta(n + I)$, con $I$ las inversiones, y gana en listas cortas o casi ordenadas. **Quicksort** trabaja al partir (Lomuto o Hoare) y no al combinar; con un pivote fijo cae en $\Theta(n^2)$ con algo tan común como una lista ya ordenada, y con un pivote al azar hace en promedio $2(n+1)H_n - 4n \approx 1{,}39\,n \log_2 n$ comparaciones para cualquier entrada. La **estabilidad** permite ordenar por varias llaves. El **árbol de decisión** da la cota $\lceil \log_2 n! \rceil = \Omega(n \log n)$; el **conteo** y el **radix** la esquivan usando la llave como índice, y los lenguajes usan híbridos (Timsort, introsort, pdqsort) que aprovechan el orden que traen los datos. Ningún ordenamiento por comparaciones baja de n log n; para ir más rápido hay que saber algo más de las llaves.

## Pruébate

### Pruébate

- **¿Cuántas inversiones tiene la lista 3, 1, 2, 5, 4, y cuántos desplazamientos hará la inserción?**
  Respuesta: Tres inversiones: (3, 1), (3, 2) y (5, 4). La inserción hace exactamente un desplazamiento por inversión: 3.
- **¿Por qué la selección hace las mismas comparaciones con una lista ordenada que con una al azar?**
  Respuesta: Porque para hallar el mínimo del resto siempre recorre todo el resto, sin importar lo que encuentre: hace $(n-1) + (n-2) + \cdots + 1 = n(n-1)/2$ comparaciones en cualquier caso.
- **¿Qué entrada hace cuadrático a quicksort con el último elemento como pivote, y por qué el pivote al azar lo evita?**
  Respuesta: Una lista ya ordenada (o invertida): cada partición deja un lado vacío. Con el pivote al azar no hay entrada mala; el costo esperado es $O(n \log n)$ para cualquier entrada, y lo malo depende solo de la suerte de cada ejecución.
- **En el análisis de quicksort, ¿por qué la probabilidad de comparar $z_i$ con $z_j$ es $2/(j-i+1)$?**
  Respuesta: Porque se comparan solo si el primer pivote elegido entre $z_i, \ldots, z_j$ es uno de los dos extremos, y cada uno de esos $j - i + 1$ elementos tiene la misma probabilidad de ser el primero.
- **¿Por qué el radix LSD necesita que cada pasada sea estable?**
  Respuesta: Porque al ordenar por la cifra $t$, las llaves con esa cifra igual deben quedar en el orden que dejaron las pasadas anteriores; si la pasada las desordena, se pierde lo ganado con las cifras menos significativas.
- **Si el conteo ordena en tiempo lineal, ¿por qué no contradice la cota $\Omega(n \log n)$?**
  Respuesta: Porque la cota vale solo para algoritmos que comparan llaves. El conteo usa la llave como índice de un arreglo, una operación que el árbol de decisión no modela.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el ordenamiento de Shell (Donald Shell, 1959) y por qué su costo depende de la secuencia de saltos que se elija?
   Pista: busca «Shellsort gap sequence Ciura».
2. ¿Qué son las redes de ordenamiento, como la bitónica de Batcher (1968), y por qué se usan en tarjetas gráficas?
   Pista: busca «bitonic sorter GPU sorting network».
3. ¿Por qué decidir si una lista tiene elementos repetidos también exige $\Omega(n \log n)$, aun en un modelo que permite sumar y multiplicar?
   Pista: busca «element distinctness lower bound Ben-Or 1983».
4. ¿Qué es el *smoothsort* que Edsger Dijkstra publicó en 1981 y qué tiene en común con heapsort?
5. ¿Qué mide el Sort Benchmark y qué técnicas usan los sistemas que ordenan cientos de terabytes?
   Pista: busca «sortbenchmark.org GraySort».

## Para saber más

### Para saber más

- [Notas de Tim Peters sobre Timsort (listsort.txt)](https://github.com/python/cpython/blob/main/Objects/listsort.txt) · la explicación del autor: corridas, galope y powersort, en inglés
- [Getting things sorted in V8](https://v8.dev/blog/array-sort) · por qué JavaScript cambió a Timsort en 2018, en inglés
- [Pattern-defeating Quicksort](https://arxiv.org/abs/2106.05123) · el artículo de Orson Peters sobre pdqsort, en inglés
- [Sorting Techniques, documentación de Python](https://docs.python.org/3/howto/sorting.html) · key=, estabilidad y ordenar por varias llaves, en inglés
