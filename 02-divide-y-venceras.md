---
titulo: "Recursión y divide y vencerás"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Recursión y divide y vencerás

*Ordenar los 200 productos de Tienda Ejemplo por precio parece pedir comparar cada uno con todos. No hace falta: se parte el catálogo en dos, se ordena cada mitad y se mezclan. Este capítulo presenta la recursión, el esquema de divide y vencerás y la herramienta para medirlo, la recurrencia, con mergesort, Karatsuba, el par de puntos más cercano y la mediana en tiempo lineal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html.

El material de Computación está en proceso de curado: puede tener errores.

## Recursión: caso base, llamada recursiva y la pila de llamadas

En el capítulo anterior, la búsqueda binaria se escribió con un ciclo. Hay otra manera de decir lo mismo: «para buscar en una zona, mira el del medio; si no es, **busca en la mitad que queda**». La definición usa la propia búsqueda, aplicada a un caso más chico. Eso es la **recursión** (*recursion*): una función que, para resolver su problema, se llama a sí misma con una versión más pequeña.

> **Imagínalo así.** En un cine a oscuras quieres saber en qué fila estás. No puedes contarlas, pero puedes preguntarle a la persona de adelante: «¿en qué fila estás tú?». Ella hace lo mismo con la de adelante, y así hasta la primera fila, que responde «en la 1» sin preguntar a nadie. Cada respuesta vuelve hacia atrás sumando uno. Hay un caso que se responde solo, una pregunta que se pasa a alguien más cerca del final y un camino de vuelta con las respuestas.

Toda función recursiva tiene dos partes:

- un **caso base** (*base case*), que se resuelve directamente, sin llamarse a sí misma: la primera fila del cine;
- una **llamada recursiva** (*recursive call*), que resuelve el problema usando la misma función sobre una entrada más pequeña: preguntarle a la persona de adelante.

La búsqueda binaria de la tienda, en versión recursiva:

```
def binaria_rec(skus, x, lo, hi):
    if lo >= hi:                       # caso base: no quedan candidatos
        return -1
    mid = (lo + hi) // 2
    if skus[mid] < x:
        return binaria_rec(skus, x, mid + 1, hi)   # la mitad derecha
    if skus[mid] > x:
        return binaria_rec(skus, x, lo, mid)       # la mitad izquierda
    return mid
```

Que sea correcta se demuestra por **inducción fuerte** (*strong induction*) sobre el tamaño $hi - lo$: el caso base es correcto, y si la función acierta con todas las zonas más chicas, acierta con esta, por el mismo argumento del invariante del capítulo 1. Que termine se sigue de que el tamaño baja en cada llamada. Recursión e inducción son la misma idea vista desde dos lados ([Matemáticas discretas, cap. 1](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html)).

¿Cómo se ejecuta? Cada llamada necesita su propia copia de `lo`, `hi` y `mid`, y recordar adónde volver cuando termine. El programa guarda esa información en un **marco de activación** (*stack frame*) y apila los marcos en la **pila de llamadas** (*call stack*): una llamada nueva pone un marco encima; al terminar, lo quita y le entrega su resultado al marco de abajo.

*Diagrama: **La pila de llamadas de `binaria_rec` buscando `SKU-00136`.** El tiempo corre de izquierda a derecha. Cada columna muestra la pila en un momento: la primera llamada, con $[0, 200)$, queda abajo; cada llamada nueva se apila encima con su zona más chica: $[101, 200)$, $[101, 150)$, $[126, 150)$, $[126, 138)$ y $[133, 138)$. En la sexta llamada aparece el SKU en la posición 135 (verde). Después los marcos se desapilan uno por uno, y cada uno devuelve el 135 que recibió. La pila llega a 6 marcos, uno por comparación.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-1))

La pila tiene un costo en memoria: tantos marcos como la profundidad de la recursión. En la búsqueda binaria son a lo sumo $\lfloor \log_2 n \rfloor + 1$, nada. Pero una suma recursiva de los precios, `suma(precios, i) = precios[i] + suma(precios, i + 1)`, apila un marco por producto. Python pone un tope, 1.000 marcos por omisión (`sys.getrecursionlimit()`), y lanza `RecursionError` si se supera. Algunos lenguajes eliminan la llamada recursiva cuando es lo último que hace la función (la **recursión de cola**, *tail recursion*) y no gastan pila; Python, a propósito, no lo hace.

## El esquema de divide y vencerás: dividir, conquistar y combinar

La búsqueda binaria parte el problema y descarta una mitad. Muchos problemas no permiten descartar: hay que resolver las dos mitades y juntar las respuestas. Esa es la técnica de **divide y vencerás** (*divide and conquer*), y tiene tres pasos:

1. **Dividir** (*divide*): partir la entrada en $a$ subproblemas del mismo tipo, cada uno de tamaño $n/b$.
2. **Conquistar** (*conquer*): resolver cada subproblema con una llamada recursiva; los suficientemente chicos se resuelven directo.
3. **Combinar** (*combine*): armar la respuesta del problema con las respuestas de los subproblemas.

*Diagrama: **El esquema de divide y vencerás.** Arriba, un problema de tamaño $n$. La flecha «dividir» lo parte en $a$ subproblemas de tamaño $n/b$ (aquí, $a = 2$ y $b = 2$). Cada uno se resuelve por recursión, hasta llegar a casos de tamaño 1 que se resuelven directo (verde). La flecha «combinar» arma la respuesta con un trabajo $f(n)$. A la derecha, la recurrencia que resume el costo: $T(n) = a\,T(n/b) + f(n)$, donde $f(n)$ suma el trabajo de dividir y de combinar.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-2))

El costo de un algoritmo así no se puede escribir de una vez, porque depende del costo de sí mismo en tamaños más chicos. Se escribe como una **recurrencia** (*recurrence*): una ecuación que define $T(n)$ en función de $T$ en valores menores. Si dividir y combinar cuestan $f(n)$ en total,

$$
T(n) = a\,T(n/b) + f(n), \qquad T(1) = \Theta(1).\tag{2.1}
$$

La búsqueda binaria es el caso $a = 1$, $b = 2$, $f(n) = \Theta(1)$. El primer ejemplo con $a = 2$ es el algoritmo que ordena el catálogo.

## Mergesort y su recurrencia T(n) = 2T(n/2) + n

El **ordenamiento por mezcla** (*mergesort*) aplica el esquema al pie de la letra: divide la lista en dos mitades, ordena cada una por recursión y las **mezcla** (*merge*). Se atribuye a John von Neumann, que lo describió en 1945 para la EDVAC (*Electronic Discrete Variable Automatic Computer*), una de las primeras computadoras con programa almacenado.

La clave es que mezclar dos listas ya ordenadas es barato. Basta mirar el primero de cada una, sacar el menor y repetir:

```
def mezclar(a, b):
    salida, i, j = [], 0, 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            salida.append(a[i]); i += 1
        else:
            salida.append(b[j]); j += 1
    return salida + a[i:] + b[j:]

def mergesort(lista):
    if len(lista) <= 1:                 # caso base
        return lista
    medio = len(lista) // 2             # dividir
    izq = mergesort(lista[:medio])      # conquistar
    der = mergesort(lista[medio:])
    return mezclar(izq, der)            # combinar
```

**Proposición 2.1** (corrección de la mezcla). Si $a$ y $b$ están ordenadas, `mezclar(a, b)` devuelve una lista ordenada con todos sus elementos, y hace a lo sumo $|a| + |b| - 1$ comparaciones.

**Demostración · [Proposición 2.1](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#a2-mezcla).** Invariante del ciclo: `salida` tiene los $i + j$ menores elementos de $a$ y $b$, en orden, y todos son menores o iguales que $a[i]$ y que $b[j]$ (los que existan).

Al inicio, `salida` está vacía y la afirmación es trivial. En cada vuelta se agrega el menor entre $a[i]$ y $b[j]$; como $a$ y $b$ están ordenadas, ese elemento es menor o igual que todos los que quedan en las dos listas, así que `salida` sigue ordenada y sigue teniendo los menores. El ciclo termina porque $i + j$ crece en cada vuelta. Al salir, una de las listas se agotó y lo que queda de la otra está ordenado y es mayor o igual que todo lo de `salida`: pegarlo al final da una lista ordenada con todos los elementos.

Cada comparación coloca un elemento en `salida`, y la última posición se llena siempre sin comparar (cuando una lista se agota, el resto se copia), así que hay a lo sumo $|a| + |b| - 1$ comparaciones. $\blacksquare$

∎

Con la proposición, la corrección de `mergesort` sale por inducción fuerte en la longitud: las listas de 0 o 1 elementos ya están ordenadas, y si las dos llamadas devuelven las mitades ordenadas, la mezcla devuelve el todo ordenado.

El costo, contando comparaciones: dividir no compara nada y mezclar $n$ elementos hace a lo sumo $n - 1$, así que

$$
C(n) \le C(\lceil n/2 \rceil) + C(\lfloor n/2 \rfloor) + n - 1, \qquad C(1) = 0.
$$

Para $n$ potencia de 2 se resuelve exactamente: $C(n) \le n \log_2 n - n + 1$. Para cualquier $n$, el peor caso es $n\lceil \log_2 n \rceil - 2^{\lceil \log_2 n \rceil} + 1$, que coincide con la fórmula anterior cuando $n$ es potencia de 2; con los 200 productos del catálogo da $200 \cdot 8 - 256 + 1 = 1.345$. La muestra de 8 productos de la tienda se ordena en 16 comparaciones, y la cota da 17.

*Diagrama: **Mergesort sobre la muestra de 8 productos, ordenada por precio.** Arriba, la lista en orden de SKU: 13,90, 22,90, 67,90, 331,90, 79,90, 11,90, 36,90 y 48,90 USD. Las flechas grises bajan dividiendo en mitades hasta llegar a listas de un elemento. Las flechas azules suben mezclando: cada caja dice cuántas comparaciones costó su mezcla. El nivel de los pares cuesta 4; el de las cuatro, 2 + 3, y la mezcla final, 7. En total, 16 comparaciones, y abajo queda la muestra ordenada, de 11,90 (`SKU-00102`) a 331,90 (`SKU-00072`).* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-3))

> **Laboratorio interactivo: Árbol de recursión de mergesort: mira las llamadas abrirse y combinarse, con el trabajo de cada nivel**
>
> Avanza paso a paso: cada llamada se abre (dividir), baja hasta un elemento y vuelve mezclando. Los dos punteros de la mezcla muestran qué se compara, y el contador lleva las comparaciones por nivel y en total. Prueba con la muestra de la tienda, con una lista ordenada, con una invertida y al azar: ¿cuál cuesta menos comparaciones? ¿Cambia el número de niveles?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-lab-1

### Práctica (en la terminal): Ordena el catálogo con mergesort y cuenta

Vas a ordenar la muestra de la tienda por precio, a contar comparaciones con listas cada vez más grandes y a provocar un `RecursionError`. Entra a la carpeta `algoritmos` del capítulo 1 y activa el entorno (`cd` y `activate`); el programa usa `catalogo.py`.

1. Guarda este programa como `mergesort.py`:

```
"""Mergesort sobre el catálogo de Tienda Ejemplo: cuenta comparaciones y mide la profundidad de la recursión.

Uso: python mergesort.py
"""
import math
import random
import sys
from catalogo import catalogo, MUESTRA

comparaciones = 0
profundidad_max = 0

def mezclar(a, b, clave):
    """Mezcla dos listas ordenadas en una sola, ordenada."""
    global comparaciones
    salida, i, j = [], 0, 0
    while i < len(a) and j < len(b):
        comparaciones += 1
        if clave(a[i]) <= clave(b[j]):        # <= : ante empates gana el de la izquierda
            salida.append(a[i]); i += 1
        else:
            salida.append(b[j]); j += 1
    return salida + a[i:] + b[j:]

def mergesort(lista, clave=lambda p: p, nivel=0):
    global profundidad_max
    profundidad_max = max(profundidad_max, nivel)
    if len(lista) <= 1:                        # caso base
        return lista
    medio = len(lista) // 2                    # dividir
    izq = mergesort(lista[:medio], clave, nivel + 1)   # conquistar
    der = mergesort(lista[medio:], clave, nivel + 1)
    return mezclar(izq, der, clave)            # combinar

productos = catalogo()
por_sku = {p[0]: p for p in productos}
muestra = [por_sku[s] for s in MUESTRA]
print("Muestra por precio:")
for p in mergesort(muestra, clave=lambda p: p[3]):
    print(f"  {p[0]}  {p[3]:7.2f}  {p[1]}")

def peor_caso(n):
    """Máximo de comparaciones de mergesort con n elementos: n⌈log2 n⌉ - 2^⌈log2 n⌉ + 1."""
    k = math.ceil(math.log2(n))
    return n * k - 2 ** k + 1

print(f"  {comparaciones} comparaciones (peor caso con 8 = {peor_caso(8)})")

print("\n       n   comparaciones   peor caso   profundidad")
for n in [200, 2_000, 20_000, 200_000]:
    rng = random.Random(n)
    datos = [rng.random() for _ in range(n)]
    comparaciones = profundidad_max = 0
    assert mergesort(datos) == sorted(datos)
    print(f"{n:>8}   {comparaciones:>13}   {peor_caso(n):>9}   {profundidad_max:>11}")

def suma(precios, i=0):
    """Suma recursiva: una llamada por elemento, así que la pila crece como n."""
    return 0 if i == len(precios) else precios[i] + suma(precios, i + 1)

print("\nLímite de recursión de Python:", sys.getrecursionlimit())
print("suma de los 200 precios:", round(suma([p[3] for p in productos]), 2))
try:
    suma([1.0] * 5000)
except RecursionError as e:
    print("suma de 5.000 precios:", type(e).__name__, "-", e)
```

2. Córrelo:

```
# Windows
python mergesort.py

# macOS y Linux
python3 mergesort.py
```

**Qué observar:** la muestra sale ordenada, del Cuaderno modelo A (11,90) al Teclado modelo A (331,90), con 16 comparaciones. En la tabla, las comparaciones con datos al azar quedan apenas por debajo del peor caso, $n\lceil \log_2 n \rceil - 2^{\lceil \log_2 n \rceil} + 1$: 1.270 contra 1.345 con 200 elementos y unos 3,27 millones contra 3,34 con 200.000, y la profundidad de la recursión es $\lceil \log_2 n \rceil$: 8, 11, 15 y 18. La suma recursiva de los 200 precios funciona, pero con 5.000 la pila supera el límite de 1.000 marcos: la profundidad importa tanto como el número de operaciones.

## Resolver recurrencias: árbol de recursión, sustitución y el teorema maestro aplicado (la demostración está en Matemáticas discretas)

La recurrencia de mergesort, $T(n) = 2T(n/2) + n$, dice cuánto cuesta, pero de forma indirecta. Resolverla es encontrar una expresión cerrada, o al menos su orden. Hay tres métodos, y conviene saber usar los tres.

**El árbol de recursión** (*recursion tree*) dibuja las llamadas como un árbol y suma el trabajo nivel por nivel. En mergesort, la raíz mezcla $n$ elementos; sus dos hijos, $n/2$ cada uno, $n$ en total; los cuatro nietos, $n/4$ cada uno, otra vez $n$. Cada nivel cuesta $n$, y hay $\log_2 n$ niveles hasta llegar a listas de un elemento: en total, $n \log_2 n$. El árbol es la mejor forma de **adivinar** la respuesta.

*Diagrama: **El árbol de recursión de $T(n) = 2T(n/2) + n$.** Cada caja es una llamada, con el tamaño que recibe; dentro, el trabajo que hace al combinar. A la derecha, la suma de cada nivel: $n$, $2 \cdot n/2 = n$, $4 \cdot n/4 = n$… hasta las $n$ hojas de tamaño 1. Hay $\log_2 n$ niveles internos de costo $n$, así que el total es $n \log_2 n$ más el trabajo de las hojas. Abajo, las otras dos formas que puede tomar la columna de la derecha: niveles que se achican (domina la raíz) o que crecen (dominan las hojas).* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-4))

**El método de sustitución** (*substitution method*) **demuestra** lo que el árbol sugirió: se propone una cota y se prueba por inducción. Es el método más general, porque funciona con pisos, techos y recurrencias desparejas.

**Proposición 2.2** (mergesort es O(n log n)). Sea $T(1) = 1$ y $T(n) = 2T(\lfloor n/2 \rfloor) + n$ para $n \ge 2$. Entonces $T(n) \le 2n\log_2 n$ para todo $n \ge 2$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#a2-sustitucion).** Por inducción fuerte en $n$. Casos base: $T(2) = 2 + 2 = 4 \le 2 \cdot 2 \cdot 1 = 4$ y $T(3) = 2 + 3 = 5 \le 2 \cdot 3 \log_2 3 \approx 9{,}5$. Sea $n \ge 4$ y supongamos la cota para todo $m$ con $2 \le m < n$. Como $\lfloor n/2 \rfloor \ge 2$, la hipótesis se aplica:

$$
T(n) \le 2\cdot 2\lfloor n/2\rfloor \log_2\lfloor n/2\rfloor + n \le 2n\log_2(n/2) + n = 2n\log_2 n - 2n + n \le 2n \log_2 n.
$$

El último paso usa $-2n + n = -n \le 0$. $\blacksquare$

∎

La sustitución tiene una trampa clásica. Si se quisiera «probar» $T(n) = O(n)$ suponiendo $T(m) \le c\,m$, se obtendría $T(n) \le 2c\lfloor n/2\rfloor + n \le cn + n$, y uno estaría tentado a decir «$cn + n = O(n)$, listo». Es falso: la inducción exige probar **la misma** desigualdad, $T(n) \le cn$, y $cn + n$ no es $\le cn$. La constante no puede crecer en cada paso.

**El teorema maestro** (*master theorem*) da la respuesta de una vez para la familia más común. Su demostración, que suma la progresión geométrica de los niveles del árbol, está completa en [Matemáticas discretas, cap. 4](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html). Aquí se usa.

**Teorema 2.3** (teorema maestro, versión con potencias). Si $T(n) = a\,T(n/b) + \Theta(n^d)$ con $a \ge 1$, $b > 1$ y $d \ge 0$ (los tamaños pueden redondearse hacia arriba o hacia abajo), entonces

$$
T(n) = \begin{cases} \Theta(n^d) & \text{si } a < b^d \text{ (domina la raíz)}, \\ \Theta(n^d \log n) & \text{si } a = b^d \text{ (todos los niveles pesan igual)}, \\ \Theta(n^{\log_b a}) & \text{si } a > b^d \text{ (dominan las hojas)}. \end{cases}
$$

La lectura es la del árbol: cada nivel tiene $a$ veces más subproblemas que el anterior, y cada uno es $b^d$ veces más barato. El cociente $r = a/b^d$ dice si el trabajo por nivel baja, se mantiene o sube. Con él, los algoritmos del capítulo se analizan en una línea:

| Algoritmo | Recurrencia | $a$, $b$, $d$ | Caso | Costo |
|---|---|---|---|---|
| Búsqueda binaria | $T(n/2) + 1$ | 1, 2, 0 | $a = b^d$ | $\Theta(\log n)$ |
| Mergesort | $2T(n/2) + n$ | 2, 2, 1 | $a = b^d$ | $\Theta(n \log n)$ |
| Karatsuba | $3T(n/2) + n$ | 3, 2, 1 | $a > b^d$ | $\Theta(n^{\log_2 3}) \approx \Theta(n^{1{,}585})$ |
| Strassen | $7T(n/2) + n^2$ | 7, 2, 2 | $a > b^d$ | $\Theta(n^{\log_2 7}) \approx \Theta(n^{2{,}807})$ |
| Par más cercano | $2T(n/2) + n$ | 2, 2, 1 | $a = b^d$ | $\Theta(n \log n)$ |

El teorema no cubre todo. La mediana de medianas, al final del capítulo, parte en dos subproblemas de tamaños **distintos**, $n/5$ y $7n/10$, y ahí no hay $a$ ni $b$: se resuelve por sustitución. Tampoco cubre $f(n) = n \log n$ con $a = b = 2$, que el árbol resuelve en $\Theta(n \log^2 n)$.

> **Laboratorio interactivo: Teorema maestro interactivo: mueve a, b y f(n) y mira qué nivel del árbol domina el costo**
>
> Mueve $a$, $b$ y el exponente $d$ de $f(n)$, o elige uno de los algoritmos del capítulo. El árbol muestra las llamadas de los primeros niveles, y las barras de la derecha, cuánto trabajo hace cada nivel. La franja de abajo reparte el costo total entre la raíz, los niveles del medio y las hojas: mira qué parte crece cuando cruzas $a = b^d$.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-lab-2

## Multiplicar enteros grandes con Karatsuba; Strassen para matrices, en una sección

Multiplicar dos números de $n$ cifras como en la escuela cuesta $n^2$ multiplicaciones de una cifra: cada cifra de uno por cada cifra del otro. Durante siglos se dio por hecho que no se podía hacer mejor; en 1960, Andréi Kolmogórov lo conjeturó en un seminario de la Universidad de Moscú. Una semana después, un estudiante, Anatoli Karatsuba, encontró un método más rápido, publicado en 1962.

La idea es partir cada número en dos mitades de $m = n/2$ cifras: $x = x_1 \cdot 10^m + x_0$ y $y = y_1 \cdot 10^m + y_0$. Entonces

$$
x\,y = x_1 y_1 \cdot 10^{2m} + (x_1 y_0 + x_0 y_1)\cdot 10^{m} + x_0 y_0.
$$

Hacerlo así pide cuatro multiplicaciones de mitades: $4T(n/2) + \Theta(n)$, que según el teorema maestro sigue siendo $\Theta(n^2)$. El truco de Karatsuba es obtener el término del medio con **una sola** multiplicación más:

$$
z_2 = x_1 y_1, \qquad z_0 = x_0 y_0, \qquad z_1 = (x_1 + x_0)(y_1 + y_0) - z_2 - z_0 = x_1 y_0 + x_0 y_1.
$$

Tres multiplicaciones de mitades, más sumas y restas que cuestan $\Theta(n)$: $T(n) = 3T(n/2) + \Theta(n) = \Theta(n^{\log_2 3})$. Con $1234 \times 5678$: $z_2 = 12 \cdot 56 = 672$, $z_0 = 34 \cdot 78 = 2.652$ y $z_1 = 46 \cdot 134 - 672 - 2.652 = 2.840$, así que el producto es $672 \cdot 10^4 + 2.840 \cdot 10^2 + 2.652 = 7.006.652$.

*Diagrama: **El árbol de las llamadas de Karatsuba para $1234 \times 5678$.** Arriba, la llamada inicial parte cada número en mitades de $m = 2$ cifras y hace tres llamadas: $12 \times 56$ ($z_2$), $34 \times 78$ ($z_0$) y $46 \times 134$, el producto de las sumas de mitades del que sale $z_1$. Cada una vuelve a partir en mitades de una cifra y hace otras tres, hasta las 9 hojas (verde), que multiplican directo; algunas reciben dos cifras porque una suma de mitades puede llevarse una, como $10 \times 17$. Al subir, cada caja combina las tres respuestas de sus hijas: resta para obtener $z_1$ y arma $z_2 \cdot 10^{2m} + z_1 \cdot 10^m + z_0$. La columna de la derecha cuenta las llamadas por nivel, 1, 3 y 9: con 4 cifras son 9 multiplicaciones en las hojas, contra las 16 de la escuela.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-7))

### Práctica (en la terminal): Karatsuba contra la escuela, y los enteros de Python

Vas a contar cuántas multiplicaciones de una cifra hace cada método y a medir cuánto crece el tiempo de la multiplicación de enteros de Python al duplicar su tamaño. En `algoritmos`, con el entorno activo:

1. Guarda este programa como `karatsuba.py`:

```
"""Karatsuba frente a la multiplicación de la escuela: cuántas multiplicaciones de una cifra hace cada una.

Después mide la multiplicación de enteros de Python, que usa Karatsuba para números grandes.
Uso: python karatsuba.py
"""
import random
import time

multiplicaciones = 0

def escuela(x, y):
    """Multiplica como en la escuela: cada cifra de x por cada cifra de y."""
    global multiplicaciones
    cx, cy = str(x)[::-1], str(y)[::-1]
    total = 0
    for i, a in enumerate(cx):
        for j, b in enumerate(cy):
            multiplicaciones += 1
            total += int(a) * int(b) * 10 ** (i + j)
    return total

def karatsuba(x, y, n):
    """x e y de n cifras (n potencia de 2): tres multiplicaciones de mitades en lugar de cuatro."""
    global multiplicaciones
    if n == 1:                                 # caso base: cifra por cifra (con un posible acarreo)
        multiplicaciones += 1
        return x * y
    m = n // 2
    x1, x0 = divmod(x, 10 ** m)
    y1, y0 = divmod(y, 10 ** m)
    z2 = karatsuba(x1, y1, m)
    z0 = karatsuba(x0, y0, m)
    z1 = karatsuba(x1 + x0, y1 + y0, m) - z2 - z0
    return z2 * 10 ** (2 * m) + z1 * 10 ** m + z0

print("1234 × 5678 =", karatsuba(1234, 5678, 4))
print("\n cifras   escuela   Karatsuba   escuela / Karatsuba")
rng = random.Random(42)
for k in range(1, 10):
    n = 2 ** k
    x, y = rng.randrange(10 ** (n - 1), 10 ** n), rng.randrange(10 ** (n - 1), 10 ** n)
    multiplicaciones = 0
    assert escuela(x, y) == x * y
    m_esc = multiplicaciones
    multiplicaciones = 0
    assert karatsuba(x, y, n) == x * y
    print(f"{n:>7}   {m_esc:>7}   {multiplicaciones:>9}   {m_esc / multiplicaciones:>19.1f}")

print("\nEnteros de Python: duplicar el tamaño multiplica el tiempo por...")
anterior = None
for bits in [100_000, 200_000, 400_000, 800_000, 1_600_000]:
    a, b = rng.getrandbits(bits), rng.getrandbits(bits)
    mejor = float("inf")
    for _ in range(3):
        t0 = time.perf_counter()
        a * b
        mejor = min(mejor, time.perf_counter() - t0)
    razon = f"× {mejor / anterior:.2f}" if anterior else ""
    print(f"  {bits:>9} bits: {mejor * 1000:8.2f} ms  {razon}")
    anterior = mejor
```

2. Córrelo:

```
# Windows
python karatsuba.py

# macOS y Linux
python3 karatsuba.py
```

**Qué observar:** la columna de la escuela es $n^2$ y la de Karatsuba, $3^k = n^{\log_2 3}$: con 512 cifras son 262.144 contra 19.683, trece veces menos, y la ventaja crece con $n$. En la segunda parte, cada vez que se duplica el tamaño de los enteros, el tiempo de Python se multiplica por cerca de 3, no por 4: es la huella de $3T(n/2)$. Python usa Karatsuba cuando los dos números pasan de 70 «dígitos» internos de 30 bits, unas 630 cifras decimales; por debajo, la escuela gana por sus constantes más chicas.

La misma idea funciona con matrices. Multiplicar dos matrices de $n \times n$ por la definición cuesta $n^3$ multiplicaciones. Partiéndolas en cuatro bloques de $n/2 \times n/2$, el producto pide ocho productos de bloques: $8T(n/2) + \Theta(n^2) = \Theta(n^3)$, sin ganancia. En 1969, Volker Strassen encontró una combinación de **siete** productos de bloques (con 18 sumas y restas) que da el mismo resultado: $7T(n/2) + \Theta(n^2) = \Theta(n^{\log_2 7}) \approx \Theta(n^{2{,}807})$. Abrió una carrera que sigue: el exponente $\omega$ de la multiplicación de matrices está hoy por debajo de 2,372, con métodos que solo convienen para matrices astronómicas. En la práctica, las bibliotecas de álgebra lineal usan el método clásico muy optimizado, y Strassen, a lo sumo, para matrices grandes.

## El par de puntos más cercano en O(n log n)

La tienda tiene casilleros de retiro repartidos por una ciudad, cada uno con sus coordenadas en un plano. El área de reparto quiere saber qué dos casilleros están más cerca, para fusionarlos. Comparar cada par cuesta $\binom{n}{2} = n(n-1)/2$ distancias, $\Theta(n^2)$. Michael Shamos y Dan Hoey publicaron en 1975 un algoritmo de divide y vencerás que lo hace en $\Theta(n \log n)$.

1. **Dividir**: ordenar los puntos por la coordenada $x$ (una vez, al principio) y partirlos con una recta vertical en dos mitades de $n/2$ puntos. La división es por posición en el orden: si varios puntos caen justo sobre la recta, unos quedan en la mitad izquierda y otros en la derecha, y cada uno pertenece a una sola.
2. **Conquistar**: hallar por recursión la distancia mínima a la izquierda, $\delta_I$, y a la derecha, $\delta_D$. Sea $\delta = \min(\delta_I, \delta_D)$.
3. **Combinar**: el par más cercano puede tener un punto de cada lado. Pero entonces los dos están a menos de $\delta$ de la recta: basta mirar la **franja** de ancho $2\delta$ alrededor de ella. Se recorren los puntos de la franja ordenados por $y$, y cada uno se compara solo con los **siete siguientes**.

Lo sorprendente es el paso 3: aunque la franja puede tener casi todos los puntos, cada uno se compara con a lo sumo siete. El lema siguiente lo justifica.

**Lema 2.4** (pocos puntos en la franja). Si dos puntos de la franja están a distancia menor que $\delta$, entre ellos hay a lo sumo seis puntos en el orden por $y$. Por eso basta comparar cada punto con los siete que lo siguen.

**Demostración · [Lema 2.4](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#a2-franja).** Sea $p$ un punto de la franja y $q$ uno posterior en el orden por $y$ con $d(p, q) < \delta$. Entonces $q$ está en el rectángulo $R$ de ancho $2\delta$ (la franja) y alto $\delta$ cuyo borde inferior pasa por $p$. Partamos $R$ en ocho cuadrados de lado $\delta/2$, cuatro de cada lado de la recta, y **asignemos** cada punto de $R$ a un cuadrado de su propia mitad: los de la mitad izquierda, a uno de los cuatro cuadrados izquierdos, y los de la derecha, a uno de los derechos. Un punto que está justo sobre la recta (o en el borde entre dos cuadrados) toca a varios cuadrados, pero va a uno solo, del lado de la mitad a la que pertenece. Dos puntos asignados a un mismo cuadrado estarían a distancia a lo sumo $\delta/\sqrt{2} < \delta$, la diagonal del cuadrado; pero los dos serían de la misma mitad, donde todas las distancias son al menos $\delta$. Así que cada cuadrado recibe a lo sumo un punto, y $R$ tiene a lo sumo 8, contando a $p$. Todo punto entre $p$ y $q$ en el orden por $y$ también está en $R$, así que hay a lo sumo seis, y $q$ está entre los siete siguientes de $p$. $\blacksquare$

∎

*Diagrama: **La franja del par más cercano.** A la izquierda, los casilleros partidos por la recta vertical (punteada); los mejores pares de cada lado, a distancia $\delta_I$ y $\delta_D$, y la franja de ancho $2\delta$ (ámbar) donde puede esconderse un par mejor que cruza la recta. A la derecha, la ampliación del rectángulo de $2\delta \times \delta$ que está sobre un punto $p$, partido en ocho cuadrados de lado $\delta/2$: cada uno tiene a lo sumo un punto, así que $p$ solo necesita compararse con los siete siguientes.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-5))

Si en cada llamada se volviera a ordenar la franja por $y$, el combinar costaría $\Theta(n \log n)$ y el total, $\Theta(n \log^2 n)$. Para llegar a $\Theta(n \log n)$, cada llamada devuelve también sus puntos ordenados por $y$, mezclándolos como en mergesort: combinar queda en $\Theta(n)$ y la recurrencia es la de mergesort, $T(n) = 2T(n/2) + \Theta(n)$.

> **Laboratorio interactivo: Puntos más cercanos: dibuja puntos y mira la franja central que evita comparar todos contra todos**
>
> Toca el plano para agregar casilleros o pide puntos al azar. Después avanza paso a paso: verás la recta que divide, las respuestas de cada mitad y la franja donde se buscan los pares que cruzan. El contador compara las distancias que calcula el algoritmo con las $n(n-1)/2$ de la fuerza bruta.
>
> Toca el plano para agregar un casillero (hasta 40).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-lab-3

## Selección del k-ésimo elemento en tiempo lineal: la mediana de medianas

El equipo de precios quiere la **mediana** del catálogo: el precio que deja la mitad de los productos por debajo y la mitad por encima. Con 200 productos, es el que queda en el lugar 100 si se ordenan. Ordenar cuesta $\Theta(n \log n)$, pero no hace falta ordenar todo para saber quién va en un lugar. El problema general es la **selección** (*selection*): dado $k$, encontrar el $k$-ésimo menor de $n$ elementos.

Una idea rápida: elegir un **pivote** (*pivot*), separar los menores y los mayores, y seguir buscando solo en el lado donde cae el lugar $k$. Si el pivote parte la lista en dos mitades, el costo es $T(n) = T(n/2) + \Theta(n) = \Theta(n)$. Si el pivote es malo (el mínimo, cada vez), es $\Theta(n^2)$. Con un pivote al azar, el tiempo esperado es lineal (es el *quickselect*; el análisis probabilístico es el mismo del quicksort, en el capítulo 3). En 1973, Manuel Blum, Robert Floyd, Vaughan Pratt, Ron Rivest y Robert Tarjan mostraron cómo elegir un pivote **garantizado** bueno, sin azar:

1. Partir los $n$ elementos en grupos de 5 y hallar la mediana de cada grupo (seis comparaciones o menos por grupo).
2. Hallar por recursión la mediana $p$ de esas $\lceil n/5 \rceil$ medianas: la **mediana de medianas** (*median of medians*).
3. Partir la lista alrededor de $p$ y seguir, por recursión, en el lado que contiene el lugar $k$.

*Diagrama: **Por qué la mediana de medianas es un buen pivote.** Cada columna es un grupo de 5 ordenado de abajo hacia arriba, y las columnas están ordenadas por su mediana (la fila del medio, azul). La mediana de medianas $p$ está en el centro. Todo lo que está en el rectángulo de arriba a la derecha (rosa) es mayor o igual que $p$: las medianas mayores y los dos elementos de arriba de su grupo. Son al menos $3n/10 - 6$ elementos. Por simetría, el rectángulo de abajo a la izquierda (verde) es menor o igual. Así, cualquiera de los dos lados de la partición tiene a lo sumo $7n/10 + 6$ elementos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#02-diagrama-6))

**Lema 2.5** (la partición es pareja). Con $n$ elementos distintos, al menos $3n/10 - 6$ son mayores que $p$ y al menos $3n/10 - 6$ son menores. Por eso la llamada recursiva del paso 3 recibe a lo sumo $7n/10 + 6$ elementos.

**Demostración · [Lema 2.5](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#a2-mm-lado).** Hay $g = \lceil n/5 \rceil$ grupos. Al menos la mitad de las medianas, $\lceil g/2 \rceil$, son mayores o iguales que $p$. Cada grupo con una de esas medianas aporta 3 elementos mayores o iguales que $p$ (su mediana y los dos de arriba), salvo el grupo de $p$ y quizá el último grupo incompleto. Descontando esos dos, hay al menos

$$
3\Big(\Big\lceil \frac{1}{2}\Big\lceil \frac{n}{5} \Big\rceil \Big\rceil - 2\Big) \ \ge\ \frac{3n}{10} - 6
$$

elementos mayores que $p$. El argumento para los menores es simétrico. El lado que se descarta tiene al menos $3n/10 - 6$ elementos, así que el que queda tiene a lo sumo $n - (3n/10 - 6) = 7n/10 + 6$. $\blacksquare$

∎

**Teorema 2.6** (selección en tiempo lineal). El algoritmo de la mediana de medianas encuentra el $k$-ésimo menor de $n$ elementos en tiempo $O(n)$ en el peor caso.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html#a2-seleccion).** Los pasos 1 y 3 (medianas de los grupos y partición) cuestan a lo sumo $a\,n$ para alguna constante $a$. El paso 2 es una llamada sobre $\lceil n/5 \rceil$ elementos y, por el lema, la llamada del paso 3 recibe a lo sumo $7n/10 + 6$. Entonces, para $n$ mayor que cierta constante $n_1$,

$$
T(n) \le T(\lceil n/5 \rceil) + T(7n/10 + 6) + a\,n,
$$

y para $n \le n_1$, $T(n)$ es a lo sumo una constante. Probemos por sustitución que $T(n) \le c\,n$ con $c = 20a$ (agrandando $c$ si hace falta para que valga en los casos chicos). Suponiendo la cota para los tamaños menores y usando $\lceil n/5 \rceil \le n/5 + 1$:

$$
T(n) \le c\Big(\frac{n}{5} + 1\Big) + c\Big(\frac{7n}{10} + 6\Big) + a\,n = \frac{9cn}{10} + 7c + a\,n.
$$

Esto es a lo sumo $cn$ si $\frac{cn}{10} - 7c - an \ge 0$, es decir, si $c\,(n - 70) \ge 10an$. Para $n \ge 140$ vale $n - 70 \ge n/2$, y con $c = 20a$ queda $c\,(n-70) \ge 10an$. Tomando $n_1 \ge 140$, la inducción cierra y $T(n) = O(n)$. $\blacksquare$

∎

La clave está en que $\frac{1}{5} + \frac{7}{10} = \frac{9}{10} < 1$: los dos subproblemas juntos son más chicos que el original, y el trabajo total forma una serie geométrica decreciente. Con grupos de 3 la suma daría $\frac{1}{3} + \frac{2}{3} = 1$, y el algoritmo ya no sería lineal.

Con el catálogo de la tienda, la mediana de los 200 precios es 20,90 USD: hay productos a ese precio en los lugares 100 y 101. En la práctica, la mediana de medianas tiene constantes grandes y se usa como red de seguridad. `numpy.partition` usa el *introselect*, que empieza con pivotes rápidos y recurre a la mediana de medianas solo si las cosas van mal. `std::nth_element` de C++ también es un *introselect*, pero en la biblioteca de GCC su respaldo es otro: cuando la recursión se alarga, termina con un montículo (*heapselect*, capítulo 7), que garantiza $O(n \log n)$ y no $O(n)$.

> **Un caso real.** En 2004, Jeffrey Dean y Sanjay Ghemawat, de Google, publicaron MapReduce, un modelo para procesar datos en miles de máquinas a la vez. Su receta es divide y vencerás llevado a un centro de datos: la entrada se parte en trozos que se procesan en paralelo (la fase *map*), y los resultados parciales se agrupan por llave y se combinan (la fase *reduce*). Contar las ventas de cada producto en un año de pedidos, por ejemplo, se reparte en trozos de pedidos que se cuentan por separado y después se suman por SKU. Hadoop, la versión de código abierto (*open source*), y después Apache Spark llevaron la idea a toda la industria (en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html)). El costo de combinar, que en mergesort es una mezcla, aquí es mover datos por la red, y suele ser lo más caro.

> **En la práctica.** **Cuándo dividir conviene y cuándo no.** El equipo del buscador usa divide y vencerás sin escribirlo: `sorted()` de Python usa mezclas, como mergesort, y la multiplicación de enteros grandes cambia a Karatsuba sola. Las tres preguntas para reconocer un buen candidato son siempre las mismas: ¿los subproblemas son del mismo tipo que el problema?, ¿son independientes entre sí?, ¿combinar es barato? Si los subproblemas se repiten (calcular Fibonacci partiendo en $F(n-1)$ y $F(n-2)$), dividir multiplica el trabajo y conviene guardar las respuestas: eso es la programación dinámica del capítulo 12. Y si la recursión es profunda, en Python conviene reescribirla con un ciclo o una pila propia antes de subir `sys.setrecursionlimit`.

## La idea clave

Un algoritmo de divide y vencerás parte el problema en $a$ subproblemas de tamaño $n/b$, los resuelve por recursión y combina las respuestas con un trabajo $f(n)$. Su costo es una **recurrencia**, $T(n) = aT(n/b) + f(n)$, que se adivina con el **árbol de recursión**, se demuestra por **sustitución** y, para $f(n) = \Theta(n^d)$, se lee del **teorema maestro** comparando $a$ con $b^d$. Mergesort ($2T(n/2) + n$) ordena en $\Theta(n \log n)$; Karatsuba ahorra una de cuatro multiplicaciones y baja de $n^2$ a $n^{1{,}585}$; el par más cercano solo mira siete vecinos en la franja, y la mediana de medianas selecciona en tiempo lineal porque sus dos subproblemas suman menos que el original. Si el problema se parte en pedazos iguales y combinarlos es barato, el costo total lo dicta una recurrencia.

## Pruébate

### Pruébate

- **¿Qué dos partes tiene toda función recursiva y qué pasa si falta la primera?**
  Respuesta: Un caso base, que se resuelve sin llamarse a sí misma, y una llamada recursiva sobre una entrada más chica. Sin caso base, la función se llama para siempre (en Python, hasta el `RecursionError`).
- **¿Cuántas comparaciones hace como máximo la mezcla de dos listas ordenadas de 4 y 4 elementos? ¿Y como mínimo?**
  Respuesta: Como máximo 7, $|a| + |b| - 1$. Como mínimo 4, si todos los elementos de una lista son menores que el primero de la otra.
- **Aplica el teorema maestro a $T(n) = 4T(n/2) + n$ y a $T(n) = 2T(n/4) + n$.**
  Respuesta: En la primera, $a = 4 > 2^1$: dominan las hojas, $\Theta(n^{\log_2 4}) = \Theta(n^2)$. En la segunda, $a = 2 < 4^1$: domina la raíz, $\Theta(n)$.
- **¿Por qué Karatsuba gana aunque hace más sumas que la multiplicación de la escuela?**
  Respuesta: Porque las sumas cuestan $\Theta(n)$ por nivel y lo que decide el orden es el número de subproblemas: con 3 en lugar de 4, las hojas del árbol son $3^{\log_2 n} = n^{1{,}585}$ en lugar de $n^2$.
- **En el par más cercano, ¿por qué cada punto de la franja se compara solo con los siete siguientes?**
  Respuesta: Porque cualquier punto a menos de $\delta$ por encima está en un rectángulo de $2\delta \times \delta$ que, partido en ocho cuadrados de lado $\delta/2$, tiene a lo sumo un punto por cuadrado.
- **¿Qué falla en la mediana de medianas si se usan grupos de 3?**
  Respuesta: Los subproblemas tendrían tamaños cercanos a $n/3$ y $2n/3$, que suman $n$: la serie de los niveles ya no decrece y el costo deja de ser lineal (queda $\Theta(n \log n)$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el método de Akra-Bazzi (1998) y cómo resuelve recurrencias con subproblemas de tamaños distintos?
   Pista: busca «Akra-Bazzi method» y compáralo con la recurrencia de la mediana de medianas.
2. ¿Qué son los algoritmos de Toom-Cook y de Schönhage-Strassen, y qué demostraron David Harvey y Joris van der Hoeven en 2019?
   Pista: busca «integer multiplication in time O(n log n) Harvey van der Hoeven».
3. ¿Qué es la transformada rápida de Fourier de Cooley y Tukey (1965) y por qué es un algoritmo de divide y vencerás?
4. ¿Por qué Guido van Rossum decidió que Python no eliminara la recursión de cola?
   Pista: busca «Tail Recursion Elimination Neopythonic 2009».
5. ¿Cómo encontró Michael Rabin en 1976 el par más cercano en tiempo lineal esperado usando azar?
   Pista: busca «closest pair randomized linear time Rabin grid».

## Para saber más

### Para saber más

- [Recursion, capítulo 1 de Algorithms de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/01-recursion.pdf) · recursión, mergesort, quicksort y la mediana de medianas, gratuito, en inglés
- [El teorema maestro demostrado, en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html) · la demostración completa con el árbol de recursión
- [MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) · el artículo de Dean y Ghemawat (2004), en inglés
- [El código de los enteros de CPython](https://github.com/python/cpython/blob/main/Objects/longobject.c) · busca KARATSUBA_CUTOFF para ver dónde Python cambia de método, en inglés
