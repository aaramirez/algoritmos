---
titulo: "Montículos y colas de prioridad"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/algoritmos/07-monticulos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Montículos y colas de prioridad

*El área de reparto de la tienda no despacha los pedidos en el orden en que llegaron, sino primero el que está más cerca de vencer su plazo. Para eso no hace falta tener todo ordenado: basta con saber siempre cuál es el más urgente. Este capítulo guarda esa idea en un arreglo, demuestra que insertar y extraer cuestan O(log n) y que construir el montículo entero cuesta solo O(n), y la usa para ordenar, para encontrar los más vendidos y para seguir la mediana en línea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/07-monticulos.html.

El material de Computación está en proceso de curado: puede tener errores.

## La cola de prioridad: siempre atender primero al más urgente

Cada pedido pagado de Tienda Ejemplo entra a la cola del área de reparto con un plazo: la hora prometida al cliente. Uno de Quito con entrega al día siguiente puede entrar después de uno de Lima con entrega en tres días, y aun así debe salir antes. Cuando un preparador queda libre, la pregunta es siempre la misma: **¿cuál es el pedido que vence primero?**

> **Imagínalo así.** En la sala de emergencias de un hospital, los pacientes no se atienden por orden de llegada. Una enfermera clasifica a cada uno por gravedad al entrar y, cuando un médico se desocupa, llama al más grave de los que esperan. Nadie ordena la sala completa: solo importa quién va primero ahora. Si entra alguien más grave, pasa adelante.

Esa es una **cola de prioridad** (*priority queue*): un tipo abstracto de datos que guarda elementos con una **prioridad** (*priority*), un número comparable, y ofrece estas operaciones:

- `insertar(x)`: agrega un elemento con su prioridad.
- `minimo()`: devuelve el de menor prioridad sin sacarlo. Aquí, «menor» es «más urgente»: menos minutos para el plazo.
- `extraer_minimo()`: lo devuelve y lo saca.
- `disminuir_llave(x, k)`: le baja la prioridad a un elemento que ya está adentro, porque se volvió más urgente.

Es una **cola de prioridad mínima** (*min-priority queue*). La versión máxima, con `extraer_maximo`, es simétrica: se invierten las comparaciones. La cola común del capítulo 4 es el caso en que la prioridad es la hora de llegada.

Hay varias formas de cumplir ese contrato, y cada una abarata una operación distinta:

*Diagrama: **Cuatro implementaciones de la cola de prioridad.** Cada fila es una estructura y cada columna una operación, con su costo en el peor caso para n elementos. La lista sin ordenar inserta al final en O(1), pero para extraer el mínimo tiene que recorrerla entera. La lista ordenada extrae en O(1), pero cada inserción mueve hasta n elementos. El árbol balanceado del capítulo 6 hace todo en O(log n). El montículo binario (resaltado) también, con el mínimo a la vista en O(1), guardado en un arreglo sin punteros y construido de una vez en O(n).* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-1))

Si el árbol balanceado ya da $O(\log n)$ para todo, ¿para qué otra estructura? Porque el montículo hace **menos trabajo**: no mantiene el orden completo, solo el suficiente para saber quién está arriba. Eso le da un arreglo sin punteros, constantes más chicas y algo que el árbol no puede: armarse en tiempo lineal.

## El montículo binario guardado en un arreglo

Un **montículo binario** (*binary heap*) es un árbol binario con dos propiedades: una de forma y una de orden.

**Definición 7.1** (montículo binario mínimo). Un **árbol binario completo** (*complete binary tree*) es un árbol binario cuyos niveles están todos llenos, salvo quizá el último, que se llena de izquierda a derecha. Un **montículo binario mínimo** (*binary min-heap*) es un árbol binario completo cuyos nodos guardan llaves y cumplen la **propiedad de montículo** (*heap property*): para todo nodo $v$ distinto de la raíz,

$$
\text{llave}(\text{padre}(v)) \le \text{llave}(v).
$$

La propiedad de orden es local: cada padre es menor o igual que sus hijos, y nada más. Entre hermanos no hay ningún orden, y un nodo del nivel 3 puede ser menor que uno del nivel 1 de otra rama. Un montículo **no está ordenado**. Pero de esa regla local sale una consecuencia global.

**Proposición 7.2** (el mínimo está en la raíz). En un montículo mínimo no vacío, la raíz guarda la llave mínima.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-raiz).** Sea $v$ un nodo cualquiera y $r = v_0, v_1, \dots, v_k = v$ el camino desde la raíz. La propiedad de montículo da $\text{llave}(v_{i-1}) \le \text{llave}(v_i)$ para cada $i$, y encadenando las desigualdades, $\text{llave}(r) \le \text{llave}(v)$. Como $v$ era cualquiera, la raíz es un mínimo.

∎

La forma completa tiene otra ventaja: el árbol se puede guardar **en un arreglo, sin punteros**. Se numeran los nodos por niveles, de izquierda a derecha, empezando en 0: la raíz es la posición 0, sus hijos la 1 y la 2, los nietos de la 3 a la 6, y así. Con esa numeración, las relaciones de familia son cuentas:

$$
\text{izq}(i) = 2i + 1, \qquad \text{der}(i) = 2i + 2, \qquad \text{padre}(i) = \left\lfloor \frac{i - 1}{2} \right\rfloor.
$$

El nivel $d$ ocupa las posiciones de $2^d - 1$ a $2^{d+1} - 2$. Como el árbol es completo, no hay huecos: un montículo de $n$ elementos ocupa exactamente las posiciones $0$ a $n - 1$. Algunos libros, como el de Cormen y coautores, cuentan desde 1, y entonces los hijos de $i$ son $2i$ y $2i + 1$; `heapq` de Python cuenta desde 0, como aquí.

*Diagrama: **El mismo montículo, como árbol y como arreglo.** Arriba, diez pedidos con los minutos que faltan para su plazo, dibujados como árbol: cada padre es menor o igual que sus hijos, y el 7 de la raíz es el más urgente. Abajo, el arreglo que de verdad está en memoria, con la posición de cada nodo. Las flechas muestran las cuentas: los hijos de la posición 1 están en 2·1 + 1 = 3 y 2·1 + 2 = 4, y el padre de la 9 está en ⌊(9 − 1)/2⌋ = 4. Los colores marcan los niveles: el nivel d ocupa las posiciones 2^d − 1 a 2^(d+1) − 2.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-2))

**Proposición 7.3** (altura del montículo). Un montículo de $n \ge 1$ elementos tiene altura $h = \lfloor \log_2 n \rfloor$.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-altura).** Un árbol binario completo de altura $h$ tiene los niveles $0$ a $h - 1$ llenos, con $1 + 2 + \dots + 2^{h-1} = 2^h - 1$ nodos, y entre $1$ y $2^h$ nodos en el nivel $h$. Entonces $2^h \le n \le 2^{h+1} - 1 < 2^{h+1}$, es decir, $h \le \log_2 n < h + 1$, y por lo tanto $h = \lfloor \log_2 n \rfloor$.

∎

Con 100.000 pedidos, la altura es 16. Esa cifra es el costo de las operaciones que vienen.

## Subir y hundir: insertar y extraer en O(log n)

Las dos operaciones del montículo siguen el mismo plan: primero se arregla la **forma**, tocando solo el final del arreglo, y después se repara el **orden**, que se rompió en un solo lugar.

**Insertar.** El elemento nuevo va al final del arreglo, la primera hoja libre del árbol. La forma sigue siendo completa, pero el nuevo puede ser menor que su padre. Se lo **sube** (*sift up*): mientras sea menor que su padre, se intercambian.

```
def subir(a, i):
    while i > 0:
        p = (i - 1) // 2
        if a[p] <= a[i]:
            break
        a[i], a[p] = a[p], a[i]
        i = p

def insertar(a, x):
    a.append(x)
    subir(a, len(a) - 1)
```

**Extraer el mínimo.** El mínimo está en la raíz. Para sacarlo sin dejar un hueco, se pone en su lugar el **último** elemento del arreglo, que se puede quitar sin romper la forma. Ahora la raíz puede ser mayor que sus hijos, y se la **hunde** (*sift down*): mientras sea mayor que el menor de sus hijos, se intercambia con ese hijo.

```
def hundir(a, i, n):
    while True:
        izq, der, m = 2 * i + 1, 2 * i + 2, i
        if izq < n and a[izq] < a[m]:
            m = izq
        if der < n and a[der] < a[m]:
            m = der
        if m == i:
            return
        a[i], a[m] = a[m], a[i]
        i = m

def extraer_minimo(a):
    minimo, ultimo = a[0], a.pop()
    if a:
        a[0] = ultimo
        hundir(a, 0, len(a))
    return minimo
```

¿Por qué con el **menor** de los hijos? Porque el que sube va a quedar como padre de su hermano. Si subiera el mayor, quedaría encima de uno menor que él y la propiedad se rompería ahí mismo.

*Diagrama: **Extraer el mínimo, paso a paso.** Cuatro cuadros, de izquierda a derecha y de arriba abajo, con el montículo del diagrama anterior. ① Se saca el 7 de la raíz. ② El último elemento del arreglo, el 30, pasa a la raíz: la forma queda completa, pero el orden se rompió arriba. ③ El 30 se compara con sus dos hijos, 9 y 15, y baja intercambiándose con el menor, el 9. ④ Se compara con sus hijos nuevos, 12 y 22, y baja junto al 12; en la posición 3 sus hijos son 41 y 35, los dos mayores, y se detiene. Al pie de cada cuadro, el arreglo con los elementos que se movieron. Dos niveles bajados, seis comparaciones, dos intercambios.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-3))

### Por qué funcionan

La sutileza es que, al intercambiar, el elemento que se mueve queda junto a un vecino nuevo que no se comparó, y hay que demostrar que no rompe nada. La herramienta es un **invariante de ciclo** (*loop invariant*), como en el capítulo 1.

**Lema 7.4** (corrección de subir). Si antes de `subir(a, i)` el arreglo cumple la propiedad de montículo en todos los pares padre-hijo salvo quizá en el par $(\text{padre}(i), i)$, y además el padre de $i$ es menor o igual que los hijos de $i$ (vale si $i$ es una hoja o si su llave solo bajó), al terminar la cumple en todos.

**Demostración · [Lema 7.4](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-subir).** Se demuestra que al empezar cada vuelta del ciclo vale este invariante:

> (I1) la propiedad se cumple en todos los pares salvo quizá en $(\text{padre}(i), i)$, y (I2) si $i$ tiene padre e hijos, el padre de $i$ es menor o igual que cada hijo de $i$.

**Inicio.** (I1) y (I2) son la hipótesis. En la inserción, $i$ es una hoja recién agregada, sin hijos, y (I2) vale porque no hay nada que comparar.

**Mantenimiento.** Sea $p = \text{padre}(i)$ y supón que $a[i] < a[p]$, así que se intercambian. Llama $x$ al valor que subió (el viejo $a[i]$) e $y$ al que bajó (el viejo $a[p]$), con $x < y$. Se revisan los pares que cambiaron:

- Entre $p$ y la posición $i$: ahora $a[p] = x < y = a[i]$. Se cumple.
- Entre $p$ y su otro hijo $s$, si existe: antes del intercambio el único par roto era $(p, i)$, así que $y \le a[s]$, y entonces $x < y \le a[s]$. Se cumple.
- Entre la posición $i$ y sus hijos: ahora $a[i] = y$, y por (I2) el padre de $i$, que era $y$, ya era menor o igual que esos hijos. Se cumple.
- Entre $\text{padre}(p)$ y $p$: puede romperse, porque $x$ es más chico que $y$. Es justo el par que (I1) permite romper en la vuelta siguiente, con $i \leftarrow p$.

Falta (I2) para la nueva posición $p$: sus hijos guardan $y$ y $a[s]$, y antes del intercambio el par $(\text{padre}(p), p)$ estaba sano, así que $a[\text{padre}(p)] \le y \le a[s]$.

**Terminación.** El ciclo para cuando $i = 0$, y entonces no hay par $(\text{padre}(i), i)$, o cuando $a[\text{padre}(i)] \le a[i]$, y ese par también se cumple. En los dos casos, por (I1), se cumplen todos.

∎

La corrección de `hundir` es el espejo: el invariante dice que solo el par entre $i$ y sus hijos puede estar roto, y que el padre de $i$ es menor o igual que los hijos de $i$. El paso clave es el que se discutió arriba: al subir el menor de los hijos, queda menor o igual que su hermano. La demostración completa es el primer ejercicio de «Pruébate».

**Teorema 7.5** (costo de insertar y extraer). Sea $n$ el tamaño del montículo después de insertar o antes de extraer. `insertar` hace a lo sumo $\lfloor \log_2 n \rfloor$ comparaciones y `extraer_minimo` a lo sumo $2 \lfloor \log_2 n \rfloor$. Las dos son $O(\log n)$ en el peor caso, y `minimo` es $O(1)$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-costo).** Cada vuelta de `subir` hace una comparación y, si no para, sube $i$ un nivel. Desde una hoja a profundidad $\le h$ hasta la raíz hay a lo sumo $h$ niveles, con $h = \lfloor \log_2 n \rfloor$ por la [Proposición 7.3](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-altura). Cada vuelta de `hundir` hace dos comparaciones (una con cada hijo) y, si no para, baja $i$ un nivel, a lo sumo $h$ veces. El resto del trabajo (agregar o quitar el último, mover la raíz) es constante. `minimo` solo lee $a[0]$, que es el mínimo por la [Proposición 7.2](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-raiz).

∎

Hay una asimetría que la cota no muestra. Con plazos al azar, el nuevo casi siempre sube uno o dos niveles: en promedio, insertar cuesta una cantidad constante de comparaciones. Al extraer, en cambio, el que va a la raíz es una hoja, de los más grandes, y casi siempre baja hasta el fondo. La práctica de esta sección lo mide.

`disminuir_llave` es `subir` aplicado a la posición del elemento que cambió, así que también cuesta $O(\log n)$. Pero exige saber **dónde** está ese elemento en el arreglo, y eso obliga a llevar un diccionario de elemento a posición que se actualiza en cada intercambio. El algoritmo de Dijkstra del capítulo 9 la necesita; muchas implementaciones la evitan insertando el elemento otra vez con su prioridad nueva e ignorando la copia vieja cuando sale: es el **borrado perezoso** (*lazy deletion*).

> **Laboratorio interactivo: Montículo doble vista: mira el árbol y el arreglo a la vez mientras insertas y extraes**
>
> Diez pedidos ya esperan, con los minutos que faltan para su plazo. Inserta uno de 9 minutos y avanza con «Siguiente paso»: cada comparación se pinta de azul en las dos vistas, y cada intercambio de naranja. Después extrae el más urgente y mira el último elemento viajar a la raíz y hundirse. Compara los contadores con la altura: ¿alguna inserción hizo más comparaciones que ⌊log₂ n⌋? ¿Alguna extracción más que el doble?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/07-monticulos.html#07-lab-1

### Práctica (en la terminal): Un montículo a mano, con contador de comparaciones

Vas a programar el montículo, meterle 100.000 plazos al azar, sacarlos todos y comprobar que salen en orden y que ninguna operación pasa de su cota. Solo usa la biblioteca estándar. Entra a la carpeta del curso y activa el entorno (si no la tienes, créala como en el capítulo 1):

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

1. Guarda este programa como `monticulo.py`:

```
"""Un montículo mínimo hecho a mano, con contadores, comparado con heapq."""
import heapq
import math
import random

class Monticulo:
    def __init__(self):
        self.a = []
        self.comparaciones = 0

    def menor(self, i, j):
        self.comparaciones += 1
        return self.a[i] < self.a[j]

    def insertar(self, x):
        a = self.a
        a.append(x)
        i = len(a) - 1
        while i > 0:                      # subir
            p = (i - 1) // 2
            if not self.menor(i, p):
                break
            a[i], a[p] = a[p], a[i]
            i = p

    def extraer(self):
        a = self.a
        minimo, ultimo = a[0], a.pop()
        if a:
            a[0] = ultimo
            i, n = 0, len(a)
            while True:                   # hundir
                izq, der, m = 2 * i + 1, 2 * i + 2, i
                if izq < n and self.menor(izq, m):
                    m = izq
                if der < n and self.menor(der, m):
                    m = der
                if m == i:
                    break
                a[i], a[m] = a[m], a[i]
                i = m
        return minimo

random.seed(2026)
plazos = [random.randint(1, 10_000) for _ in range(100_000)]   # minutos para el plazo de cada pedido

h = Monticulo()
peor_insertar = 0
for x in plazos:
    antes = h.comparaciones
    h.insertar(x)
    peor_insertar = max(peor_insertar, h.comparaciones - antes)
al_insertar = h.comparaciones

n = len(h.a)
peor_extraer, salida = 0, []
while h.a:
    antes = h.comparaciones
    salida.append(h.extraer())
    peor_extraer = max(peor_extraer, h.comparaciones - antes)

copia = plazos[:]
heapq.heapify(copia)
de_heapq = [heapq.heappop(copia) for _ in range(len(copia))]

altura = math.floor(math.log2(n))
print(f"n = {n}   altura = floor(log2 n) = {altura}")
print(f"Insertar: {al_insertar / n:.2f} comparaciones en promedio, {peor_insertar} en el peor caso (cota: {altura})")
print(f"Extraer:  {(h.comparaciones - al_insertar) / n:.2f} comparaciones en promedio, {peor_extraer} en el peor caso (cota: {2 * altura})")
print("Sale en orden:", salida == sorted(plazos), "| igual que heapq:", salida == de_heapq)
```

2. Córrelo (tarda unos segundos):

```
# Windows (PowerShell)
python monticulo.py

# macOS y Linux
python3 monticulo.py
```

3. Compara el promedio de cada operación con su peor caso y con la cota del teorema.

**Qué observar:** la altura es 16. Ninguna inserción pasa de 16 comparaciones y ninguna extracción de 32, como dice el teorema. Pero los promedios cuentan otra historia: insertar cuesta unas 2,3 comparaciones y extraer unas 28, muy cerca de las 32 del peor caso, por la asimetría de arriba. Los plazos salen en orden y en el mismo orden que con `heapq`: acabas de ordenar 100.000 números con un montículo, que es la idea de heapsort.

## Construir un montículo en tiempo lineal: la demostración

Al abrir el día, el área de reparto carga en el montículo los pedidos pendientes de la noche. Insertarlos uno por uno cuesta $O(n \log n)$, y en el peor caso lo cuesta de verdad: si los pedidos llegan del plazo más lejano al más cercano, cada uno es menor que todos los anteriores y sube hasta la raíz, así que el $i$-ésimo hace $\lfloor \log_2 i \rfloor$ intercambios. La mitad de ellos, los que tienen $i \ge n/2$, suben al menos $\log_2 n - 1$ niveles, y el total es al menos $\tfrac{n}{2}(\log_2 n - 1) = \Omega(n \log n)$.

En 1964, Robert Floyd publicó una forma mejor. Se ponen todos en el arreglo tal como vienen y se **hunden** los nodos internos, del último al primero:

```
def construir(a):
    n = len(a)
    for i in range(n // 2 - 1, -1, -1):
        hundir(a, i, n)
```

Las posiciones $\lfloor n/2 \rfloor$ a $n - 1$ son hojas (su hijo izquierdo, $2i + 1$, ya se pasa de $n - 1$), y una hoja sola ya es un montículo. El ciclo empieza por el último nodo interno y va hacia la raíz.

> **Imagínalo así.** Ordenar un campeonato de fútbol por eliminatorias es más barato que meter a los equipos uno por uno en una tabla de posiciones. En las eliminatorias, la mayoría de los equipos juega uno o dos partidos y queda fuera; solo unos pocos juegan muchos. Construir el montículo de abajo hacia arriba se parece: la mayoría de los nodos está cerca del fondo y se hunde poco, y solo los pocos de arriba pueden viajar lejos.

**Teorema 7.6** (construir en tiempo lineal)

`construir` convierte cualquier arreglo de $n$ elementos en un montículo con menos de $2n$ intercambios y menos de $4n$ comparaciones. Su tiempo es $\Theta(n)$.

La demostración tiene dos partes: que el resultado es un montículo y que el trabajo es lineal.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-construir).** **Corrección.** El invariante es: *al empezar la vuelta con índice $i$, cada nodo $j > i$ es la raíz de un subárbol que cumple la propiedad de montículo.*

- *Inicio:* $i = \lfloor n/2 \rfloor - 1$ y todo $j > i$ es una hoja, un montículo de un elemento.
- *Mantenimiento:* los hijos de $i$, $2i + 1$ y $2i + 2$, son mayores que $i$, así que por el invariante son raíces de montículos. Dentro del subárbol de $i$, el único par que puede estar roto es el de $i$ con sus hijos, que es la situación en que `hundir` funciona (la versión espejo del [Lema 7.4](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-subir), sin padre que vigilar porque $i$ es la raíz de su subárbol). Al terminar, el subárbol de $i$ es un montículo, y los nodos $j > i$ que no están en él no se tocaron.
- *Terminación:* el ciclo termina con $i = -1$, y entonces el nodo 0, la raíz, encabeza un montículo: el arreglo entero lo es.

**Costo.** Hundir un nodo de altura $k$ (la longitud del camino más largo hacia una hoja debajo de él) hace a lo sumo $k$ intercambios y $2k$ comparaciones. Sea $h = \lfloor \log_2 n \rfloor$ la altura del montículo. Un nodo de profundidad $d$ tiene altura a lo sumo $h - d$, y en la profundidad $d$ hay a lo sumo $2^d$ nodos. Los de profundidad $h$ son hojas y no cuestan nada. Entonces el total de intercambios es

$$
S \;\le\; \sum_{d=0}^{h-1} 2^d (h - d) \;=\; \sum_{k=1}^{h} k\, 2^{h-k} \;=\; 2^h \sum_{k=1}^{h} \frac{k}{2^k} \;<\; 2^h \sum_{k=1}^{\infty} \frac{k}{2^k} \;=\; 2 \cdot 2^h \;\le\; 2n,\tag{7.1}
$$

donde se cambió $k = h - d$, se usó la serie $\sum_{k \ge 1} k x^k = x/(1-x)^2$ en $x = 1/2$, que vale 2, y que $2^h \le n$ por la [Proposición 7.3](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-altura). Las comparaciones son a lo sumo el doble, $4n$. Como además el ciclo visita $\lfloor n/2 \rfloor$ nodos, el tiempo es $\Theta(n)$.

∎

La suma [(7.1)](https://aaramirez.github.io/algoritmos/07-monticulos.html#eq:c7-suma) es la razón de fondo: la mitad de los nodos son hojas y no se mueven, un cuarto tiene altura 1, un octavo altura 2: muchos nodos baratos y pocos caros. Insertar uno por uno hace lo contrario: los que suben más lejos son los de abajo, donde está la mitad del árbol.

La cota se afina: la suma de las alturas de los nodos es exactamente $n - \nu(n)$, con $\nu(n)$ la cantidad de unos de $n$ en binario. Con $n = 31 = 11111_2$ da 26, los intercambios del peor caso de la figura que sigue.

*Diagrama: **Dónde se gasta el trabajo, nivel por nivel.** Un montículo de 31 nodos (cinco niveles) construido con los plazos de mayor a menor, el peor caso de los dos métodos. Cada fila es un nivel, con cuántos nodos tiene. A la izquierda, de abajo hacia arriba: los 16 nodos del fondo no se mueven y los de arriba bajan hasta 4 niveles, pero son pocos; total 26 intercambios. A la derecha, uno por uno: los 16 del fondo suben 4 niveles cada uno; total 98 intercambios. Las barras son el trabajo de cada nivel.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-4))

> **Laboratorio interactivo: Construir de abajo hacia arriba frente a insertar uno por uno: cuenta los intercambios**
>
> Con los datos «de mayor a menor» y n = 15, avanza paso a paso el método de abajo hacia arriba: los nodos verdes ya son montículos, y el azul se está hundiendo. Después cambia al método «uno por uno» y repite. Los contadores muestran siempre el total de los dos. Mueve n hasta 31 y mira el gráfico de abajo: ¿qué curva se despega de la recta 2n? Cambia los datos a «al azar» y a «de menor a mayor»: ¿cuál de los dos métodos cambia más?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/07-monticulos.html#07-lab-2

En Python, `heapq.heapify(lista)` hace exactamente esta construcción, en el lugar y en tiempo lineal. Si tienes todos los datos de antemano, `heapify` le gana a insertar uno por uno con `heappush`.

## Heapsort

Un montículo entrega los elementos de menor a mayor, uno por extracción. Eso ya es un algoritmo de ordenamiento, y lo usó la práctica anterior. **Heapsort** lo hace sin memoria extra: J. W. J. Williams lo publicó en 1964 en *Communications of the ACM*, la revista de la asociación profesional ACM (*Association for Computing Machinery*), y ese mismo año Floyd le agregó la construcción lineal.

La idea es usar un montículo **máximo** dentro del mismo arreglo. Primero se construye. Después se repite: el máximo está en la posición 0; se intercambia con el último elemento del montículo, que pasa a ser el primero de la zona ordenada; el montículo se achica en uno, y se hunde la nueva raíz.

```
def heapsort(a):
    n = len(a)
    for i in range(n // 2 - 1, -1, -1):     # construir un montículo MÁXIMO
        hundir_max(a, i, n)
    for fin in range(n - 1, 0, -1):
        a[0], a[fin] = a[fin], a[0]          # el máximo pasa a su lugar definitivo
        hundir_max(a, 0, fin)                # el montículo ocupa a[0:fin]
```

Aquí `hundir_max` es `hundir` con las comparaciones al revés: baja mientras sea **menor** que el **mayor** de sus hijos.

*Diagrama: **Heapsort con la zona ordenada.** Siete plazos: 22, 60, 9, 41, 7, 48 y 15. A la izquierda, el montículo máximo que deja la construcción, con el 60 en la raíz. A la derecha, una fila por vuelta: el máximo se cambia con el último del montículo (azul), entra a la zona ordenada (verde) y la raya naranja se corre un lugar; después se hunde la raíz nueva. Tras seis vueltas el arreglo está ordenado, sin memoria extra.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-6))

**Teorema 7.7** (heapsort). Heapsort ordena un arreglo de $n$ elementos en el lugar, con $O(1)$ memoria extra y $O(n \log n)$ comparaciones en el peor caso.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-heapsort).** Invariante del segundo ciclo, al empezar la vuelta con `fin`: *$a[0..\text{fin}]$ es un montículo máximo, y $a[\text{fin}+1..n-1]$ contiene los $n - 1 - \text{fin}$ elementos más grandes, en orden creciente.* Al inicio, con $\text{fin} = n - 1$, la zona ordenada está vacía y el montículo es el arreglo entero, por el [Teorema 7.6](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-construir). En cada vuelta, $a[0]$ es el máximo del montículo y, por el invariante, es menor o igual que todo lo de la zona ordenada; al ponerlo en la posición `fin`, la zona ordenada crece en uno y sigue en orden. La raíz nueva puede romper el orden solo con sus hijos, y `hundir_max` lo repara. Al terminar, con $\text{fin} = 0$, todo salvo $a[0]$ está en la zona ordenada, y $a[0]$ es el menor: el arreglo está ordenado.

El costo es la construcción, $O(n)$, más $n - 1$ hundimientos de a lo sumo $2 \lfloor \log_2 n \rfloor$ comparaciones cada uno: $O(n \log n)$. Solo se usan unas pocas variables, sin importar $n$.

∎

Heapsort junta las garantías de los ordenamientos del capítulo 3: $O(n \log n)$ en el peor caso, como mergesort, y en el lugar, como quicksort. Aun así, rara vez es el más rápido. Salta de $i$ a $2i + 1$, lejos en la memoria, y desaprovecha la caché. Además no es **estable** (*stable*): dos pedidos con el mismo plazo pueden salir en el orden contrario al que tenían. Por eso su lugar en la práctica es el de **red de seguridad**: el **introsort** (*introspective sort*) que David Musser propuso en 1997, y que usan muchas bibliotecas de C++ para `std::sort`, empieza con quicksort y cambia a heapsort si la recursión se hunde demasiado, para no caer nunca en el peor caso cuadrático.

## Los k productos más vendidos y la mediana en línea con dos montículos

### Los k mejores

La portada de la tienda muestra los 10 productos más vendidos de la semana entre los 200 del catálogo, y el equipo de datos revisa cada fin de año los 10 pedidos más grandes entre cerca de cien mil. Es el mismo problema: elegir los $k$ mayores de $N$ valores. Hay tres formas:

1. **Ordenar todo** y quedarse con los $k$ primeros: $O(N \log N)$.
2. **Construir un montículo máximo** con todo y extraer $k$ veces: $O(N + k \log N)$.
3. **Recorrer los datos con un montículo mínimo de tamaño $k$**: se guardan los $k$ mejores vistos hasta ahora; cada valor nuevo se compara con el **peor** de ellos, que está en la raíz, y si lo supera lo reemplaza. Cuesta $O(N \log k)$ y solo $O(k)$ de memoria.

```
import heapq

def k_mejores(pares, k):
    h = []                                   # montículo MÍNIMO con los k mejores vistos
    for valor, nombre in pares:
        if len(h) < k:
            heapq.heappush(h, (valor, nombre))
        elif valor > h[0][0]:                # supera al peor de los k
            heapq.heapreplace(h, (valor, nombre))
    return sorted(h, reverse=True)
```

**Proposición 7.8** (los k mejores en un recorrido). Después de procesar los primeros $t$ valores, el montículo contiene los $\min(t, k)$ mayores entre esos $t$. En particular, al final contiene los $k$ mayores de todos.

**Demostración · [Proposición 7.8](https://aaramirez.github.io/algoritmos/07-monticulos.html#c7-kmejores).** Por inducción en $t$. Con $t \le k$ se guardan todos. Sea $t > k$ y supón que el montículo tiene los $k$ mayores de los primeros $t - 1$, con el menor de ellos, $m$, en la raíz. Si el valor $t$ no supera a $m$, los $k$ mayores de los primeros $t$ siguen siendo los mismos. Si lo supera, el nuevo conjunto de los $k$ mayores es el viejo sin $m$ y con el valor $t$, que es lo que hace `heapreplace`. (Con empates, cualquier elección entre empatados sirve.)

∎

La tercera forma gana cuando $k$ es mucho menor que $N$: con $k = 10$, son unas 3 comparaciones por valor que entra, y la mayoría ni entra, porque no supera a la raíz. Y gana cuando los datos **no caben en memoria** o llegan como un flujo, porque solo guarda $k$ cosas. Es lo que hace `heapq.nlargest(k, datos)` de Python.

### La mediana en línea

El equipo de datos sigue el **monto mediano** de los pedidos del día: la mitad vale menos y la otra mitad más. Resiste mejor que el promedio a un pedido enorme. Pero los pedidos llegan uno por uno, y ordenar todo cada vez costaría $O(n \log n)$ por pedido.

La solución usa **dos montículos**: uno **máximo**, `bajos`, con la mitad menor de los montos, y uno **mínimo**, `altos`, con la mitad mayor. Se mantienen dos invariantes:

- (M1) todo monto de `bajos` es menor o igual que todo monto de `altos`;
- (M2) `bajos` tiene la misma cantidad de elementos que `altos`, o uno más.

Con eso, la mediana está a la vista: si los tamaños son iguales, es el promedio de las dos raíces; si no, es la raíz de `bajos`. Para agregar un monto $x$: si $x$ es menor o igual que la raíz de `bajos`, va a `bajos`; si no, a `altos`. Eso preserva (M1). Después, si (M2) se rompió, se pasa la raíz del montículo que sobra al otro, lo que tampoco rompe (M1), porque la raíz de `bajos` es su máximo y la de `altos` su mínimo. Cada monto cuesta $O(\log n)$ y la mediana se lee en $O(1)$.

*Diagrama: **La mediana con dos montículos.** Llegan siete pedidos, con montos 173,70; 90,80; 48,90; 22,90; 67,90; 13,90 y 79,90 dólares (USD). A la izquierda, el montículo máximo `bajos` con la mitad menor (13,90; 22,90; 48,90; 67,90), con su máximo, 67,90, en la raíz. A la derecha, el montículo mínimo `altos` con la mitad mayor (79,90; 90,80; 173,70), con su mínimo, 79,90, en la raíz. Las dos raíces se miran en el centro: `bajos` tiene uno más, así que la mediana es su raíz, 67,90. El promedio de los siete es 71,14. Abajo, la mediana después de cada pedido.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/07-monticulos.html#07-diagrama-5))

Python solo trae montículos mínimos. El truco habitual para el montículo máximo es guardar los montos con el signo cambiado: el mínimo de $-x$ es el máximo de $x$.

### Práctica (en la terminal): Los más vendidos, los pedidos más grandes y la mediana de los montos

Vas a elegir los 10 productos más vendidos de la semana entre los 200 del catálogo, comparar tres formas de encontrar los 10 pedidos más grandes entre un millón (un volumen hipotético, unos diez años de la tienda) y seguir la mediana de los montos con dos montículos. Las ventas y los montos son inventados, con semilla. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior, y el módulo `catalogo.py` del capítulo 1.

1. Guarda este programa como `mas_vendidos.py`:

```
"""Los k mejores con un montículo de tamaño k, y la mediana en línea con dos montículos."""
import heapq
import random
import statistics
import timeit

from catalogo import catalogo

def k_mejores(pares, k):
    """pares: (valor, nombre). Devuelve los k de mayor valor, del mayor al menor."""
    h = []                                   # montículo MÍNIMO con los k mejores vistos
    for valor, nombre in pares:
        if len(h) < k:
            heapq.heappush(h, (valor, nombre))
        elif valor > h[0][0]:                # supera al peor de los k
            heapq.heapreplace(h, (valor, nombre))
    return sorted(h, reverse=True)

# 1. Los 10 más vendidos de la semana entre los 200 productos (ventas inventadas, con semilla).
rng = random.Random(7)
ventas = [(int(400 * rng.random() ** 3), nombre) for _, nombre, _, _ in catalogo()]
print("Los 10 más vendidos de la semana:")
for unidades, nombre in k_mejores(ventas, 10):
    print(f"  {unidades:4d}  {nombre}")

# 2. Los 10 pedidos más grandes entre un millón de montos (un volumen hipotético).
montos = [round(rng.lognormvariate(3.8, 0.9), 2) for _ in range(1_000_000)]
pares = [(m, i) for i, m in enumerate(montos)]
formas = {"ordenar todo": lambda: sorted(pares, reverse=True)[:10],
          "montículo de tamaño k": lambda: k_mejores(pares, 10),
          "heapq.nlargest": lambda: heapq.nlargest(10, pares)}
print("\n¿Coinciden las tres formas?", len({tuple(f()) for f in formas.values()}) == 1)
for nombre, f in formas.items():
    t = min(timeit.repeat(f, number=1, repeat=3))
    print(f"{nombre:>22}: {t * 1000:6.0f} ms")

# 3. La mediana en línea: bajos es un montículo MÁXIMO (con el signo cambiado), altos uno mínimo.
bajos, altos = [], []

def agregar(x):
    if not bajos or x <= -bajos[0]:
        heapq.heappush(bajos, -x)
    else:
        heapq.heappush(altos, x)
    if len(bajos) > len(altos) + 1:          # bajos tiene dos de más: su máximo pasa a altos
        heapq.heappush(altos, -heapq.heappop(bajos))
    elif len(altos) > len(bajos):            # altos tiene uno de más: su mínimo pasa a bajos
        heapq.heappush(bajos, -heapq.heappop(altos))

def mediana():
    if len(bajos) > len(altos):
        return -bajos[0]
    return (-bajos[0] + altos[0]) / 2

print()
dia = [173.70, 90.80, 48.90, 22.90, 67.90, 13.90, 79.90]
for x in dia:
    agregar(x)
    print(f"llega {x:7.2f}  ->  mediana {mediana():7.2f}   (bajos: {len(bajos)}, altos: {len(altos)})")
print("statistics.median:", statistics.median(dia), "| promedio:", round(statistics.mean(dia), 2))
```

2. Córrelo (tarda unos segundos):

```
# Windows (PowerShell)
python mas_vendidos.py

# macOS y Linux
python3 mas_vendidos.py
```

3. Mira la lista de los más vendidos y después compara los tiempos de las tres formas. Al final, sigue la mediana pedido por pedido, con el tamaño de cada montículo.

**Qué observar:** las tres formas dan los mismos 10 pedidos, pero ordenar el millón tarda unas diez veces más que el montículo de tamaño 10, y `heapq.nlargest`, que hace lo mismo con el ciclo escrito en C, es todavía más rápido. Ordenar paga $\log_2 N \approx 20$ por pedido; el montículo casi nunca paga nada. La mediana después de los siete pedidos es 67,90, la misma que da `statistics.median`, y el promedio es 71,14: el pedido de 173,70 tira del promedio hacia arriba, pero a la mediana casi no la mueve. Fíjate en el pedido de 13,90: entró a `bajos`, que quedó con dos de más, y su máximo pasó a `altos`. Los tiempos cambian de una computadora a otra; su proporción, no tanto.

## Más allá del binario: montículos d-arios, y los de Fibonacci en una línea (están en Algoritmos avanzados)

Nada obliga a que cada nodo tenga dos hijos. En un **montículo d-ario** (*d-ary heap*), cada nodo tiene hasta $d$ hijos, y en el arreglo los hijos de $i$ están en $di + 1, \dots, di + d$ y su padre en $\lfloor (i-1)/d \rfloor$. La altura baja a $\lfloor \log_d n \rfloor$ más o menos, así que **subir** se abarata: insertar y disminuir una llave cuestan $O(\log_d n)$. **Hundir** se encarece: en cada nivel hay que encontrar el menor de $d$ hijos, con $d - 1$ comparaciones, así que extraer cuesta $O(d \log_d n)$.

El equilibrio depende de qué operación domina. En el algoritmo de Dijkstra sobre un grafo con $V$ vértices y $E$ aristas, hay hasta $E$ disminuciones de llave pero solo $V$ extracciones; Donald Johnson mostró en 1977 que con $d \approx E/V$ el algoritmo cuesta $O(E \log_{E/V} V)$, casi lineal en grafos densos. Aun sin esa cuenta, los montículos de 4 hijos suelen ser más rápidos que los binarios en la práctica: los cuatro hermanos quedan juntos en la memoria y se leen de una vez desde la caché.

Los **montículos de Fibonacci** (*Fibonacci heaps*), de Michael Fredman y Robert Tarjan (1984), bajan el costo de disminuir una llave a $O(1)$ **amortizado** (*amortized*, como el arreglo dinámico del capítulo 4) y llevan Dijkstra a $O(E + V \log V)$; su análisis está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

Los montículos están en todas partes, casi siempre escondidos detrás de una cola de prioridad: `heapq` en Python, `PriorityQueue` en Java, `std::priority_queue` en C++ y `container/heap` en Go son montículos binarios en un arreglo. Los usan los **simuladores de eventos discretos** (*discrete-event simulators*), donde el próximo evento es el de menor hora; los temporizadores de los servidores; el algoritmo de Huffman del capítulo 11; el árbol generador de Prim del capítulo 10; la búsqueda **A\*** (*A-star*), un Dijkstra guiado por una estimación de lo que falta, y los planificadores de tareas.

> **En la práctica.** **El despacho de la mañana.** Al abrir, el sistema de reparto carga los pedidos pendientes de la noche con `heapify`, en tiempo lineal; cada preparador que queda libre pide `heappop`, y los pedidos nuevos entran con `heappush`. Cuando un cliente paga un envío exprés, su pedido se vuelve más urgente; el sistema inserta una copia con el plazo nuevo y descarta la vieja cuando sale (borrado perezoso). Cada noche, un montículo de 10 elementos elige «Los más vendidos» de la portada, y dos montículos siguen la mediana de los montos del día. Ninguna de esas tareas ordena todo.

## La idea clave

Una cola de prioridad pide poco: saber cuál es el mínimo, sacarlo y meter elementos nuevos. El montículo binario cumple eso y nada más: un árbol completo, guardado en un arreglo sin punteros, donde cada padre es menor o igual que sus hijos, y por eso el mínimo está en la raíz. Insertar sube el nuevo y extraer hunde el último, a lo sumo $\lfloor \log_2 n \rfloor$ niveles, y un invariante demuestra que el orden queda reparado. Construir de abajo hacia arriba cuesta menos de $2n$ intercambios, porque la mayoría de los nodos están cerca del fondo. Con eso se ordena en el lugar (heapsort), se eligen los $k$ mejores de un flujo con $O(k)$ memoria y se sigue la mediana con dos montículos. Un montículo no ordena todo: mantiene a la vista solo al mínimo, y por eso es tan barato.

## Pruébate

### Pruébate

- **Demuestra la corrección de `hundir`: ¿qué invariante usas y por qué hay que intercambiar con el menor de los hijos?**
  Respuesta: Invariante: la propiedad se cumple en todos los pares salvo quizá entre i y sus hijos, y el padre de i es menor o igual que los hijos de i. Si el menor hijo c es menor que a[i], se intercambian: c queda arriba, menor o igual que su hermano (por ser el menor) y mayor o igual que el padre de i (por la segunda parte del invariante); abajo, el valor viejo de a[i] solo puede romper el orden con los hijos de c, y el nuevo padre (el viejo a[c]) es menor o igual que esos hijos. Si se subiera el mayor, quedaría encima de su hermano menor y se rompería ese par.
- **En el arreglo [7, 9, 15, 12, 22, 60, 48, 41, 35, 30], ¿quiénes son los hijos de la posición 3 y quién es el padre de la posición 8?**
  Respuesta: Los hijos de 3 están en 7 y 8: 41 y 35. El padre de 8 está en ⌊(8 − 1)/2⌋ = 3: el 12.
- **¿Es [3, 5, 4, 9, 6, 2] un montículo mínimo? Si no, ¿qué par lo rompe?**
  Respuesta: No. El 2 está en la posición 5, cuyo padre es la posición 2, que guarda un 4: 4 > 2.
- **¿Por qué construir el montículo de abajo hacia arriba cuesta O(n) y no O(n log n), si cada hundimiento puede costar log n?**
  Respuesta: Porque solo los pocos nodos de arriba pueden bajar log n niveles. La mitad son hojas y no se mueven, un cuarto baja a lo sumo 1 nivel, un octavo a lo sumo 2: la suma de las alturas es menor que 2n.
- **Tienes un flujo de mil millones de ventas y quieres las 100 más grandes. ¿Qué haces y cuánta memoria usas?**
  Respuesta: Un montículo mínimo de tamaño 100: cada venta se compara con la raíz, el peor de los 100 guardados, y si la supera lo reemplaza. Tiempo O(N log 100) y memoria para 100 elementos.
- **¿Por qué heapsort casi nunca es el ordenamiento por omisión de las bibliotecas, si tiene O(n log n) garantizado y trabaja en el lugar?**
  Respuesta: Porque salta por el arreglo (de i a 2i + 1) y aprovecha mal la caché, así que en la práctica es más lento que quicksort o Timsort, y además no es estable. Se usa como respaldo, por ejemplo dentro de introsort.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «heapsort de abajo hacia arriba» (*bottom-up heapsort*) y cuántas comparaciones ahorra al hundir?
   Pista: busca «bottom-up heapsort Wegener» y fíjate en cómo baja hasta una hoja antes de comparar con el elemento que se hunde.
2. La documentación de `heapq` propone guardar tuplas con un contador. ¿Qué problema resuelve ese contador cuando dos tareas tienen la misma prioridad?
   Pista: lee la sección «Priority Queue Implementation Notes» de la documentación de Python.
3. Unir dos montículos binarios cuesta $O(n)$. ¿Cómo lo hacen en $O(\log n)$ los montículos zurdos (*leftist heaps*)?
   Pista: busca «leftist heap Crane 1972» y fíjate en qué distancia guarda cada nodo.
4. ¿Qué es una «cola calendario» (*calendar queue*) y por qué algunos simuladores de eventos la prefieren a un montículo?
   Pista: busca «calendar queue Brown 1988».
5. ¿Qué es un montículo de emparejamiento (*pairing heap*) y por qué se usa en la práctica aunque su análisis sea difícil?

## Para saber más

### Para saber más

- [heapq: Heap queue algorithm](https://docs.python.org/3/library/heapq.html) · la documentación de Python, con la teoría del montículo y las notas para colas de prioridad, en inglés
- [Open Data Structures: Heaps](https://opendatastructures.org/ods-python/10_Heaps.html) · el capítulo de montículos del libro abierto de Pat Morin, en inglés
- [Heap Visualization](https://www.cs.usfca.edu/~galles/visualization/Heap.html) · el visualizador de montículos de David Galles (Universidad de San Francisco), en inglés
- [Fibonacci heaps and their uses in improved network optimization algorithms](https://dl.acm.org/doi/10.1145/28869.28874) · el artículo de Fredman y Tarjan, en inglés
