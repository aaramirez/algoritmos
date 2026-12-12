---
titulo: "Programación dinámica"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Programación dinámica

*Fibonacci calculado a la ingenua hace 2,7 millones de llamadas para un número que se obtiene en 31 sumas. La diferencia es una sola idea: no resolver dos veces el mismo subproblema. Este capítulo la convierte en método, con la mochila del presupuesto de publicidad de la tienda, el corrector del buscador y las demostraciones de que cada recurrencia es correcta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Fibonacci ingenuo frente a memoizado: el árbol que se poda

Los números de Fibonacci son la sucesión 0, 1, 1, 2, 3, 5, 8, 13…, donde cada uno es la suma de los dos anteriores: $F_0 = 0$, $F_1 = 1$ y $F_n = F_{n-1} + F_{n-2}$. La definición ya es un programa recursivo, y se traduce al pie de la letra:

```
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

Es correcto y es desastroso. Para calcular `fib(30)`, que vale 832.040, este programa hace **2.692.537 llamadas**. La razón se ve en el árbol de llamadas: `fib(30)` llama a `fib(29)` y a `fib(28)`; `fib(29)` vuelve a llamar a `fib(28)`, que se calcula entero otra vez, y así hacia abajo. `fib(2)` se calcula 514.229 veces.

> **Imagínalo así.** Imagina que en la tienda alguien pregunta cuántos pedidos hubo en octubre, y para responder sumas a mano los de cada día. Al rato preguntan por octubre y noviembre, y vuelves a sumar octubre desde el primer día. Lo sensato es anotar el total de octubre en una libreta la primera vez y consultarla después. Eso es todo lo que hace la programación dinámica: una libreta de respuestas ya calculadas.

**Teorema 12.1** (llamadas de Fibonacci ingenuo). Sea $C(n)$ el número de llamadas que hace `fib(n)`, contando la primera. Entonces $C(n) = 2F_{n+1} - 1$ para todo $n \ge 0$.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-llamadas).** Por inducción fuerte. Para $n = 0$ y $n = 1$ hay una sola llamada, y $2F_1 - 1 = 2F_2 - 1 = 1$. Para $n \ge 2$, la llamada `fib(n)` hace ella misma una llamada y desata las de `fib(n-1)` y `fib(n-2)`:

$$
C(n) = 1 + C(n-1) + C(n-2) = 1 + (2F_n - 1) + (2F_{n-1} - 1) = 2(F_n + F_{n-1}) - 1 = 2F_{n+1} - 1.
$$

∎

Como $F_n$ crece como $\varphi^n/\sqrt5$, con $\varphi = (1+\sqrt5)/2 \approx 1{,}618$ (la fórmula de Binet de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html)), el costo es $\Theta(\varphi^n)$: exponencial. Cada vez que $n$ sube en 1, el trabajo se multiplica por 1,6.

El arreglo cabe en dos líneas. Antes de calcular, se mira si la respuesta ya está guardada; después de calcular, se guarda:

```
memo = {}
def fib(n):
    if n < 2:
        return n
    if n not in memo:
        memo[n] = fib(n - 1) + fib(n - 2)
    return memo[n]
```

Esa técnica se llama **memoización** (*memoization*): recordar el resultado de una llamada para no repetirla. La palabra viene de *memo*, nota, y la acuñó Donald Michie en 1968. Ahora `fib(30)` hace **59 llamadas**: 31 que calculan algo (de `fib(0)` a `fib(30)`, una vez cada una) y 28 que vuelven de inmediato: 27 encuentran la respuesta en la libreta y una es `fib(1)`, un caso base que se pide dos veces. El árbol de 2,7 millones de nodos se poda hasta quedar en una espina con una hoja a cada lado.

*Diagrama: **El árbol de llamadas de fib(5), sin y con libreta.** A la izquierda, la versión ingenua: 15 llamadas, y los subárboles repetidos tienen el mismo color (fib(3) aparece dos veces y fib(2), tres). A la derecha, la memoizada: cada valor se calcula una sola vez por la rama izquierda, y las llamadas de la derecha (en verde) encuentran la respuesta guardada y no bajan más. Quedan 9 llamadas. Con n = 30 la diferencia es de 2.692.537 a 59.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-1))

> **Laboratorio interactivo: Memoización: el árbol de llamadas de Fibonacci con y sin caché, con el contador de llamadas**
>
> Elige n y pulsa «Reproducir» para ver el árbol crecer llamada por llamada. Cambia a «Con caché» y repite: las hojas verdes son respuestas leídas de la libreta. Sube n hasta 30: el árbol solo se dibuja hasta n = 8, pero el contador sigue. ¿Cuánto crece el número de llamadas cuando n sube en 1, con y sin caché?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-lab-3

En Python no hace falta escribir el diccionario: el decorador `functools.cache` (desde Python 3.9; antes, `functools.lru_cache`) memoiza cualquier función cuyos argumentos se puedan usar como llave de un diccionario.

## Los dos ingredientes: subestructura óptima y subproblemas superpuestos

La **programación dinámica** (*dynamic programming*) es el método que generaliza la libreta de Fibonacci. El nombre lo puso Richard Bellman a comienzos de los años cincuenta, en la corporación RAND: «programación» en el sentido de planificar (como en «programar la producción») y «dinámica» porque sonaba bien y no asustaba a un secretario de Defensa que desconfiaba de la «investigación matemática». No tiene que ver con programar computadoras.

Un problema se puede resolver con programación dinámica cuando tiene dos propiedades.

**Definición 12.2** (subestructura óptima). Un problema de optimización tiene **subestructura óptima** (*optimal substructure*) si toda solución óptima del problema está formada por soluciones óptimas de subproblemas más pequeños del mismo tipo.

**Definición 12.3** (subproblemas superpuestos). Un algoritmo recursivo tiene **subproblemas superpuestos** (*overlapping subproblems*) si, durante su ejecución, el mismo subproblema aparece muchas veces. Dicho de otro modo: el número de subproblemas **distintos** es pequeño (polinomial) aunque el árbol de llamadas sea enorme.

La primera propiedad permite escribir una **recurrencia** (*recurrence*): una fórmula que da la respuesta de un problema a partir de las respuestas de sus subproblemas. La segunda hace que valga la pena guardar esas respuestas. Si falta la segunda, guardar no ahorra nada: es divide y vencerás, como mergesort en el capítulo 2, donde las dos mitades no comparten nada.

La técnica de demostración que se repite en todo el capítulo es el argumento de **cortar y pegar** (*cut and paste*). Supón que una solución óptima usa, para un subproblema, una solución que no es óptima. Córtala y pega en su lugar una mejor: la solución completa mejora, lo que contradice que fuera óptima. En cada problema hay que comprobar que el pegado sea legal: que la pieza nueva no choque con el resto de la solución.

Esa comprobación no es un trámite. El camino **más corto** entre dos barrios de Ciudad Ejemplo tiene subestructura óptima: si el camino mínimo de Puerto a Los Cedros pasa por El Prado, su tramo de Puerto a El Prado es un camino mínimo (es la relajación del capítulo 9). El camino simple **más largo**, el que no repite barrios, no la tiene: el tramo más largo de Puerto a El Prado puede pasar por Los Cedros, y entonces no se puede pegar con un tramo de El Prado a Los Cedros sin repetir un barrio. Los subproblemas no son independientes, y para el camino simple más largo no se conoce ningún algoritmo eficiente: es de la familia del capítulo 14.

*Diagrama: **Los subproblemas forman un grafo.** Arriba, Fibonacci: cada subproblema F(k) apunta a los dos de los que depende, y el grafo de subproblemas tiene solo n + 1 nodos aunque el árbol de llamadas tenga millones. Abajo, las dos maneras de recorrerlo: de arriba hacia abajo (la recursión con libreta pide F(5) y baja por demanda, en azul) y de abajo hacia arriba (la tabla se llena de F(0) a F(5), en verde, cada F(k) después de los dos que necesita). Las dos visitan cada nodo una vez.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-2))

## De arriba hacia abajo y de abajo hacia arriba

Hay dos maneras de organizar el cálculo.

- **De arriba hacia abajo** (*top-down*): se escribe la recursión tal como sale de la recurrencia y se le agrega la libreta. Solo se calculan los subproblemas que de verdad se piden.
- **De abajo hacia arriba** (*bottom-up*), o **tabulación** (*tabulation*): se ordena los subproblemas de menor a mayor y se llena una tabla en ese orden, de modo que cuando se necesita una celda, las celdas de las que depende ya están llenas.

```
def fib(n):
    tabla = [0, 1] + [0] * (n - 1)
    for k in range(2, n + 1):
        tabla[k] = tabla[k - 1] + tabla[k - 2]
    return tabla[n]
```

Los subproblemas y sus dependencias forman un **grafo dirigido acíclico** (*directed acyclic graph*, DAG): un nodo por subproblema y una arista de cada uno a los que necesita. El orden en que se llena la tabla es un **orden topológico** (*topological order*) de ese grafo recorrido al revés, el del capítulo 8: una fila de nodos en la que cada arista va hacia adelante; al revés, primero quedan los que no dependen de nadie. La versión de arriba hacia abajo hace ese recorrido con una **búsqueda en profundidad** (*depth-first search*, DFS), que sigue cada dependencia hasta el fondo antes de pasar a la siguiente: la memoización es una DFS que no vuelve a entrar a un nodo ya terminado.

De ahí sale la regla para medir el costo de cualquier programación dinámica:

$$
\text{tiempo} = (\text{número de subproblemas}) \times (\text{trabajo por subproblema, sin contar las llamadas}).
$$

Fibonacci tiene $n+1$ subproblemas y cada uno hace una suma: $\Theta(n)$. La mochila de la sección siguiente tiene $(n+1)(W+1)$ subproblemas y cada uno compara dos números: $\Theta(nW)$.

¿Cuál conviene? La tabla de abajo hacia arriba evita la pila de llamadas (Python corta la recursión a las 1.000 llamadas anidadas, salvo que se cambie con `sys.setrecursionlimit`) y suele ser más rápida por las constantes. También permite ahorrar memoria: Fibonacci solo necesita las dos últimas celdas, y la mochila, la fila anterior. La de arriba hacia abajo gana cuando muchos subproblemas no hacen falta, porque nunca los toca, y se escribe directo desde la recurrencia.

## Cortar varillas y la mochila 0-1: repartir el presupuesto de publicidad

### Cortar varillas

El ejemplo de entrada del libro de Cormen, Leiserson, Rivest y Stein es el **corte de varillas** (*rod cutting*). Una empresa compra varillas de acero de largo $n$ y las vende en trozos; un trozo de largo $i$ se vende a $p_i$. ¿Cómo cortar una varilla de largo $n$ para ganar lo más posible? Con los precios del libro:

| largo $i$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| precio $p_i$ | 1 | 5 | 8 | 9 | 10 | 17 | 17 | 20 | 24 | 30 |

Una varilla de largo $n$ se puede cortar de $2^{n-1}$ maneras (en cada una de las $n-1$ marcas se corta o no), así que probarlas todas es exponencial. Pero el primer trozo, de largo $i$, deja una varilla de largo $n - i$ que hay que cortar de la mejor manera posible. Si $r_n$ es la mejor ganancia,

$$
r_0 = 0, \qquad r_n = \max_{1 \le i \le n} \left( p_i + r_{n-i} \right).
$$

Los subproblemas son $r_0, r_1, \dots, r_n$, y cada uno revisa a lo sumo $n$ opciones: $\Theta(n^2)$. La tabla da $r_4 = 10$ (dos trozos de 2, que venden 5 + 5) y $r_{10} = 30$ (no cortar).

### La mochila 0-1

La tienda tiene **10 mil USD** de presupuesto de publicidad para el mes y cinco campañas posibles. Cada una tiene un costo y un aumento de ventas esperado, los dos en miles de USD. Cada campaña se compra entera o no se compra.

| Campaña | Costo $c_i$ | Ventas extra $v_i$ | $v_i / c_i$ |
|---|---|---|---|
| 1 · Anuncios en buscadores | 6 | 13 | 2,17 |
| 2 · Redes sociales | 5 | 10 | 2,00 |
| 3 · Video | 5 | 9 | 1,80 |
| 4 · Correo a clientes | 3 | 5 | 1,67 |
| 5 · Cupones en la app | 2 | 3 | 1,50 |

Es la **mochila 0-1** (*0-1 knapsack*): elegir un subconjunto de objetos, cada uno con peso y valor, que quepa en una capacidad $W$ y tenga el mayor valor total. En la mochila fraccionaria del capítulo 11 se podía tomar una parte de un objeto, y el algoritmo voraz que ordena por $v_i/c_i$ era óptimo. Aquí ese voraz falla: toma buscadores (6, la mejor razón), no le caben redes ni video, toma correo y llega a **18** con 9 mil gastados. La mejor elección es redes sociales más video: 10 mil de costo y **19** de ventas extra.

**Teorema 12.4** (recurrencia de la mochila 0-1). Sea $K(i, w)$ el mayor valor que se puede obtener con los objetos $1, \dots, i$ y capacidad $w$. Entonces $K(0, w) = 0$ para todo $w$, y para $i \ge 1$:

$$
K(i, w) = \begin{cases} K(i-1, w) & \text{si } c_i > w, \\ \max\big(K(i-1, w),\ v_i + K(i-1, w - c_i)\big) & \text{si } c_i \le w. \end{cases}
$$

**Demostración · [Teorema 12.4](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-mochila).** **Idea:** el objeto $i$ entra o no entra; en cada caso, lo que queda tiene que ser óptimo, por cortar y pegar.

Por inducción en $i$. Con $i = 0$ no hay objetos y el valor es 0. Sea $i \ge 1$ y sea $S \subseteq \{1, \dots, i\}$ una solución óptima con capacidad $w$, de valor $K(i, w)$.

*Caso $i \notin S$.* Entonces $S$ es una solución factible del subproblema $(i-1, w)$, y su valor no puede superar el óptimo de ese subproblema: $K(i,w) \le K(i-1, w)$.

*Caso $i \in S$.* Entonces $c_i \le w$, y $S' = S \setminus \{i\}$ usa objetos de $\{1, \dots, i-1\}$ con peso a lo sumo $w - c_i$: es factible para $(i-1, w - c_i)$. Afirmamos que es óptima allí. Si hubiera una $T \subseteq \{1, \dots, i-1\}$ con peso a lo sumo $w - c_i$ y valor mayor que el de $S'$, entonces $T \cup \{i\}$ pesaría a lo sumo $w$ (el pegado es legal: $T$ no contiene a $i$) y valdría más que $S$, lo que contradice la optimalidad de $S$. Así que $K(i, w) = v_i + K(i-1, w - c_i)$.

En los dos casos, $K(i,w)$ es a lo sumo el máximo de la fórmula. Y es al menos ese máximo, porque cada término de la fórmula es el valor de una solución factible: la óptima de $(i-1, w)$, o la óptima de $(i-1, w-c_i)$ más el objeto $i$. Por hipótesis de inducción, $K(i-1, \cdot)$ es el valor óptimo con $i-1$ objetos, así que la igualdad vale.

∎

La tabla tiene $(n+1)(W+1) = 6 \times 11 = 66$ celdas, de las que 55 se calculan (la fila 0 es el caso base), cada una en tiempo constante, y la respuesta está en la esquina $K(5, 10)$. La celda más interesante es $K(3, 10)$: con las tres primeras campañas y 10 mil, o no se compra video y queda $K(2, 10) = 13$, o se compra (cuesta 5) y queda $9 + K(2, 5) = 9 + 10 = 19$. Gana comprarlo.

*Diagrama: **La tabla de la mochila del presupuesto.** Una fila por campaña (más la fila 0, sin campañas) y una columna por cada presupuesto de 0 a 10 mil. Cada celda mira dos celdas de la fila de arriba: la que está justo encima (no comprar la campaña, flecha gris) y la que está c_i columnas a la izquierda (comprarla y sumar su valor, flecha azul). La celda K(3, 10) = 19 sale de la diagonal: 9 + K(2, 5). El camino ámbar, de la esquina hacia arriba, reconstruye la elección: video y redes sociales.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-3))

> **Laboratorio interactivo: Tabla de la mochila: mira llenarse celda por celda y la flecha que dice de dónde sale cada valor**
>
> Pulsa «Un paso» y lee abajo la cuenta de cada celda, con sus dos candidatas iluminadas en la fila de arriba; «Reproducir» la llena entera y «Reconstruir» sigue las flechas desde la esquina. Mueve el presupuesto de 4 a 15 mil: ¿con qué presupuestos se equivoca el voraz que ordena por ventas/costo? ¿Cuántas celdas se calculan y cuántas comparaciones cuesta cada una?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-lab-1

$\Theta(nW)$ parece polinomial y no lo es en el sentido estricto. El tamaño de la entrada no es $W$, sino los **bits** que hacen falta para escribir $W$, unos $\log_2 W$. Si el presupuesto se da en centavos en lugar de miles, $W$ se multiplica por 100.000 y la tabla también. Por eso se dice que el algoritmo es **pseudopolinomial** (*pseudo-polynomial*). La mochila 0-1 es **NP-difícil** (*NP-hard*): un algoritmo polinomial para ella daría uno para cada problema de una familia enorme, la NP, que incluye cientos de problemas sin algoritmo eficiente conocido. No se conoce uno polinomial en $n$ y $\log W$, y el capítulo 14 cuenta qué significa eso.

### Práctica (en la terminal): La mochila del presupuesto y Fibonacci con contador, en Python

Vas a medir las llamadas de Fibonacci con y sin `functools.cache` y a resolver la mochila del presupuesto con su reconstrucción. Solo usa la biblioteca estándar. Crea la carpeta del curso con un entorno virtual (si ya la tienes de otro capítulo, basta con entrar y activarlo):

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

1. Guarda este programa como `dinamica.py`:

```
"""Programación dinámica: Fibonacci con contador y la mochila del presupuesto de la tienda."""
from functools import cache

llamadas = 0

def fib_ingenuo(n):
    global llamadas
    llamadas += 1
    return n if n < 2 else fib_ingenuo(n - 1) + fib_ingenuo(n - 2)

@cache
def fib_memo(n):
    global llamadas
    llamadas += 1                  # solo cuenta las llamadas que no estaban guardadas
    return n if n < 2 else fib_memo(n - 1) + fib_memo(n - 2)

for n in (10, 20, 25, 30):
    llamadas = 0
    valor = fib_ingenuo(n)
    ingenuo = llamadas
    llamadas = 0
    fib_memo.cache_clear()
    fib_memo(n)
    print(f"fib({n}) = {valor:>7}: {ingenuo:>9} llamadas sin libreta, {llamadas:>3} calculadas con libreta")

campanas = [("Anuncios en buscadores", 6, 13), ("Redes sociales", 5, 10),
            ("Video", 5, 9), ("Correo a clientes", 3, 5), ("Cupones en la app", 2, 3)]

def mochila(objetos, W):
    n = len(objetos)
    K = [[0] * (W + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        _, c, v = objetos[i - 1]
        for w in range(W + 1):
            K[i][w] = K[i - 1][w]                          # no comprar la campaña i
            if c <= w and v + K[i - 1][w - c] > K[i][w]:
                K[i][w] = v + K[i - 1][w - c]              # comprarla
    elegidas, w = [], W                                    # reconstruir desde la esquina
    for i in range(n, 0, -1):
        if K[i][w] != K[i - 1][w]:
            elegidas.append(objetos[i - 1][0])
            w -= objetos[i - 1][1]
    return K, K[n][W], elegidas[::-1]

W = 10                                                 # presupuesto en miles de USD
K, valor, elegidas = mochila(campanas, W)
for fila in K:
    print(" ".join(f"{x:3}" for x in fila))
print(f"Mejor valor con {W} mil:", valor, "->", elegidas)
```

2. Córrelo:

```
# Windows
python dinamica.py

# macOS y Linux
python3 dinamica.py
```

3. Cambia el presupuesto a 12 y después a 15 en la línea `W = 10` y vuelve a correrlo.

**Qué observar:** sin libreta, `fib(30)` hace 2.692.537 llamadas y se nota la pausa; con `functools.cache`, solo 31 llamadas calculan algo (las otras 28 las responde la caché sin entrar a la función, por eso no se cuentan). La tabla de la mochila es la del diagrama y termina en 19, con redes sociales y video. Con 12 mil el óptimo pasa a 23 (buscadores y redes sociales): la elección cambia por completo, y la tabla lo recalcula en 78 celdas (65 calculadas, más la fila 0).

## Subsecuencia común más larga y distancia de edición: el corrector del buscador

En el buscador de la tienda alguien escribe «cafetrea». No hay ningún producto con ese nombre, pero sí la «Cafetera modelo A». Para sugerir «¿Quisiste decir cafetera?», el buscador necesita medir qué tan parecidas son dos palabras.

### Subsecuencia común más larga

Una **subsecuencia** (*subsequence*) de una cadena se obtiene borrando algunas letras sin cambiar el orden de las que quedan: «cfe» es subsecuencia de «cafetera». La **subsecuencia común más larga** (*longest common subsequence*, LCS) de dos cadenas es la más larga que es subsecuencia de las dos. Para «cafetrea» y «cafetera» mide 7: por ejemplo, «cafetea».

Sean $X = x_1 \dots x_m$ e $Y = y_1 \dots y_n$, y escribamos $X_i$ para el prefijo $x_1 \dots x_i$. Sea $L(i, j)$ el largo de la LCS de $X_i$ e $Y_j$.

**Teorema 12.5** (subestructura óptima de la LCS). $L(i, 0) = L(0, j) = 0$, y para $i, j \ge 1$:

$$
L(i, j) = \begin{cases} L(i-1, j-1) + 1 & \text{si } x_i = y_j, \\ \max\big(L(i-1, j),\ L(i, j-1)\big) & \text{si } x_i \ne y_j. \end{cases}
$$

**Demostración · [Teorema 12.5](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-lcs).** Con un prefijo vacío, la única subsecuencia común es la vacía. Sean $i, j \ge 1$ y $Z = z_1 \dots z_k$ una LCS de $X_i$ e $Y_j$.

*Caso $x_i = y_j$.* Primero, $z_k = x_i$: si no, agregar $x_i$ al final de $Z$ daría una subsecuencia común de largo $k+1$. Entonces $Z_{k-1}$ es subsecuencia común de $X_{i-1}$ e $Y_{j-1}$, y es la más larga: si hubiera una $W$ de largo mayor que $k-1$, la cadena $W x_i$ sería común a $X_i$ e $Y_j$ y mediría más que $k$ (cortar y pegar). Así que $L(i,j) = L(i-1,j-1) + 1$.

*Caso $x_i \ne y_j$.* La última letra de $Z$ no puede ser a la vez la última de $X_i$ y la de $Y_j$. Si $z_k \ne x_i$, entonces $Z$ es subsecuencia común de $X_{i-1}$ e $Y_j$, y $k \le L(i-1, j)$. Si $z_k \ne y_j$, del mismo modo $k \le L(i, j-1)$. Así que $L(i,j) \le \max(L(i-1,j), L(i,j-1))$. La desigualdad contraria es inmediata: una subsecuencia común de $X_{i-1}$ e $Y_j$, o de $X_i$ e $Y_{j-1}$, también lo es de $X_i$ e $Y_j$.

∎

La tabla tiene $(m+1)(n+1)$ celdas y cada una cuesta $O(1)$: el tiempo es $\Theta(mn)$. La LCS es la base de las herramientas que comparan archivos. El `diff` de Unix nació del algoritmo de James Hunt y Douglas McIlroy (1976), y el `git diff` de hoy usa por omisión el de Eugene Myers (1986), que encuentra el mismo resultado en tiempo $O((m+n)D)$, donde $D$ es el número de diferencias.

### Distancia de edición

La **distancia de edición** (*edit distance*), o distancia de Levenshtein por Vladimir Levenshtein, que la definió en 1965, es el menor número de operaciones de una letra que convierten una cadena en otra. Las operaciones son tres: **insertar** una letra, **borrar** una y **cambiar** una por otra. «relog» está a distancia 1 de «reloj» (un cambio) y «cafetrea» está a distancia 2 de «cafetera» (cambiar la r por e y la e por r).

Sea $D(i, j)$ la distancia de edición entre $X_i$ e $Y_j$. Escribe $[x_i \ne y_j]$ para el número que vale 1 si las letras son distintas y 0 si son iguales.

**Teorema 12.6** (recurrencia de la distancia de edición). $D(i, 0) = i$, $D(0, j) = j$, y para $i, j \ge 1$:

$$
D(i, j) = \min \begin{cases} D(i-1, j) + 1 & \text{(borrar } x_i\text{)} \\ D(i, j-1) + 1 & \text{(insertar } y_j\text{)} \\ D(i-1, j-1) + [x_i \ne y_j] & \text{(cambiar o conservar)} \end{cases}
$$

**Demostración · [Teorema 12.6](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-edicion).** **Idea:** toda edición se puede dibujar como un **alineamiento**, dos filas donde cada columna empareja una letra de $X$ con una de $Y$, o una letra con un hueco; se mira la última columna.

Cada secuencia de operaciones que lleva $X_i$ a $Y_j$ se puede reordenar, sin cambiar su costo, como un alineamiento: una columna $(x, -)$ es un borrado, una $(-, y)$ es una inserción, una $(x, y)$ con $x \ne y$ es un cambio y una $(x, x)$ no cuesta. Al revés, cada alineamiento da una edición del mismo costo. Así que $D(i, j)$ es el costo mínimo de un alineamiento de $X_i$ con $Y_j$.

Si $i = 0$, la única forma es insertar las $j$ letras; si $j = 0$, borrar las $i$. Para $i, j \ge 1$, la última columna de un alineamiento óptimo es una de tres: $(x_i, -)$, $(-, y_j)$ o $(x_i, y_j)$. Al quitarla quedan, respectivamente, un alineamiento de $X_{i-1}$ con $Y_j$, de $X_i$ con $Y_{j-1}$ o de $X_{i-1}$ con $Y_{j-1}$, y ese resto tiene que ser óptimo: si no, se cambia por uno más barato y el alineamiento completo baja de costo (cortar y pegar; el pegado es legal porque la última columna no comparte letras con el resto). Su costo total es entonces uno de los tres términos de la fórmula, así que $D(i,j)$ es al menos el mínimo. Y es a lo sumo el mínimo, porque cada término es el costo de un alineamiento que se puede construir: el óptimo del subproblema más la columna correspondiente.

∎

*Diagrama: **La tabla de la distancia de edición entre «cafetrea» y «cafetera».** Las filas son las letras de lo que escribió el cliente y las columnas, las de la palabra del catálogo. Cada celda toma el mínimo de tres vecinas: la de arriba más 1 (borrar), la de la izquierda más 1 (insertar) y la diagonal más 0 si las letras coinciden o más 1 si no (cambiar). El camino resaltado baja por la diagonal: cinco letras iguales, dos cambios (r→e y e→r) y una a igual. La esquina vale 2.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-4))

La distancia se calcula en la misma tabla de $\Theta(mn)$ que la LCS, y las dos están emparentadas: si solo se permiten inserciones y borrados (sin cambios), la distancia es $m + n - 2\,L(m, n)$. Para «cafetrea» y «cafetera» da $8 + 8 - 14 = 2$.

Para la palabra escrita, el corrector de un buscador busca las palabras del vocabulario a distancia 1 o 2 y sugiere la más frecuente. La distancia suele llevar costos distintos por operación (cambiar letras vecinas del teclado cuesta menos) o la transposición de dos letras como una sola operación, la variante de Damerau. La misma tabla, con puntajes en vez de costos, compara cadenas de ADN: es el algoritmo de Needleman y Wunsch (1970), y su versión local, el de Smith y Waterman (1981).

> **Laboratorio interactivo: Distancia de edición: escribe dos palabras y mira la tabla y la secuencia de cambios que las une**
>
> Empieza con «cafetrea» y «cafetera» y pulsa «Reproducir»: cada celda muestra de cuál de sus tres vecinas viene, y al final el camino resaltado dice qué operaciones hacen falta. Prueba «relog» y «reloj», «olla» y «hola», o dos palabras que no se parezcan. ¿Cuánto vale la esquina cuando una palabra es prefijo de la otra?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-lab-2

## Subsecuencia creciente más larga en O(n log n)

Las ventas semanales de un producto durante doce semanas fueron 12, 9, 15, 11, 18, 14, 20, 10, 16, 22, 19 y 25. El equipo de ventas quiere la **racha creciente** más larga, aunque no sea en semanas seguidas: la **subsecuencia creciente más larga** (*longest increasing subsequence*, LIS). Aquí mide 6, por ejemplo 9, 11, 14, 16, 19, 25.

La programación dinámica directa define $\ell(j)$ como el largo de la subsecuencia creciente más larga que **termina** en el elemento $j$:

$$
\ell(j) = 1 + \max\{\ell(i) : i < j,\ a_i < a_j\}, \qquad \text{con } \max \varnothing = 0.
$$

Son $n$ subproblemas y cada uno revisa los anteriores: $\Theta(n^2)$. Se puede bajar a $\Theta(n \log n)$ cambiando la pregunta. En lugar de «¿cuál es la mejor que termina aquí?», se guarda, para cada largo $k$, el **menor final posible** de una subsecuencia creciente de largo $k$ vista hasta ahora. Llama a ese arreglo $T$, de colas.

**Lema 12.7** (las colas están ordenadas). Después de procesar cualquier prefijo de la secuencia, $T[1] < T[2] < \dots < T[L]$, donde $L$ es el largo de la LIS del prefijo.

**Demostración · [Lema 12.7](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-colas).** Toma una subsecuencia creciente de largo $k+1$ que termine en $T[k+1]$. Sus primeros $k$ elementos forman una subsecuencia creciente de largo $k$ cuyo último elemento es menor que $T[k+1]$. Como $T[k]$ es el menor final posible entre todas las de largo $k$, $T[k] \le$ ese elemento $< T[k+1]$.

∎

Gracias al lema, procesar un nuevo elemento $x$ es una búsqueda binaria en $T$ (la del capítulo 1): se busca la primera posición $k$ con $T[k] \ge x$. Si no hay ninguna, $x$ alarga la mejor subsecuencia y se agrega al final. Si la hay, se reemplaza $T[k]$ por $x$. Es correcto porque una subsecuencia de largo $k-1$ con final $T[k-1] < x$ se puede extender con $x$ a una de largo $k$ con final $x \le T[k]$, y ninguna posición distinta de $k$ cambia: para las anteriores, $x$ no es un final menor; para las posteriores, haría falta un final previo menor que $x$ en la posición $k$, y no lo hay. Cada elemento cuesta $O(\log n)$: en total, $\Theta(n \log n)$.

*Diagrama: **El arreglo de colas con las doce ventas.** Cada fila es una semana: su venta y cómo queda T después. Verde: una cola nueva al final (la racha más larga creció en 1). Ámbar: la venta reemplaza a la primera cola mayor o igual, que baja. T siempre queda ordenado, y su largo final, 6, es el de la LIS.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-6))

Con las ventas, $T$ termina en $[9, 10, 14, 16, 19, 25]$, pero no es la subsecuencia: el 10 llegó en la semana 8, después del 14. Para reconstruirla hay que guardar, para cada elemento, quién era su antecesor en el momento de insertarlo. Este algoritmo se conoce como el de las pilas de paciencia (*patience sorting*), porque es la estrategia voraz del solitario que se juega apilando cartas.

## Multiplicación de cadenas de matrices y el intervalo como subproblema

Hasta aquí los subproblemas eran **prefijos**: los primeros $i$ objetos, las primeras $i$ letras. Hay problemas donde el subproblema natural es un **intervalo** $[i, j]$, y el más conocido es multiplicar una cadena de matrices.

Multiplicar una matriz de $p \times q$ por otra de $q \times r$ cuesta $pqr$ multiplicaciones escalares. El producto de matrices es asociativo, así que $A_1 A_2 \cdots A_n$ da lo mismo con cualquier paréntesis, pero el costo cambia mucho. Con las seis matrices del ejemplo de Cormen y coautores, de dimensiones $30 \times 35$, $35 \times 15$, $15 \times 5$, $5 \times 10$, $10 \times 20$ y $20 \times 25$, multiplicar de izquierda a derecha cuesta 40.500, la peor manera cuesta 58.000 y la mejor, $((A_1(A_2A_3))((A_4A_5)A_6))$, cuesta **15.125**. El número de formas de poner paréntesis es un **número de Catalan** (*Catalan number*), la sucesión 1, 1, 2, 5, 14, 42… que cuenta árboles binarios, y crece como $4^n/n^{3/2}$: 42 para seis matrices, más de 1.700 millones para veinte.

Escribe las dimensiones como $p_0, p_1, \dots, p_n$, de modo que $A_i$ es de $p_{i-1} \times p_i$, y sea $m(i, j)$ el menor costo de calcular $A_i \cdots A_j$. La última multiplicación parte el intervalo en algún $k$: primero $A_i \cdots A_k$, después $A_{k+1} \cdots A_j$, y al final se multiplican los dos resultados, de $p_{i-1} \times p_k$ y $p_k \times p_j$.

**Teorema 12.8** (recurrencia de la cadena de matrices). $m(i, i) = 0$, y para $i < j$:

$$
m(i, j) = \min_{i \le k < j} \Big( m(i, k) + m(k+1, j) + p_{i-1}\, p_k\, p_j \Big).
$$

**Demostración · [Teorema 12.8](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#c12-cadena).** Toda forma de poner paréntesis a $A_i \cdots A_j$ con $i < j$ tiene una última multiplicación, que une el producto de $A_i \cdots A_k$ con el de $A_{k+1} \cdots A_j$ para algún $k$ entre $i$ y $j-1$, y cuesta $p_{i-1} p_k p_j$ sin importar cómo se calcularon las dos partes. El costo total es esa cantidad más el costo de cada parte. Si una parte no se calculara de la manera óptima, cambiarla por la óptima bajaría el total sin tocar la otra (las dos partes usan matrices distintas: el pegado es legal). Así que, fijado $k$, el mejor costo es $m(i,k) + m(k+1,j) + p_{i-1}p_kp_j$, y $m(i,j)$ es el menor de esos valores sobre todos los $k$.

∎

Hay $\Theta(n^2)$ intervalos y cada uno prueba hasta $n$ cortes: $\Theta(n^3)$ en total. El orden de llenado es lo nuevo: la celda $m(i, j)$ depende de intervalos más cortos, así que la tabla se llena **por diagonales**, primero los intervalos de largo 1, después los de largo 2, y así hasta el de largo $n$.

*Diagrama: **El intervalo como subproblema.** A la izquierda, la cadena A1…A6 y un corte en k = 3: la última multiplicación une A1A2A3 con A4A5A6 y cuesta 30 · 5 · 25 = 3.750. A la derecha, la tabla triangular m(i, j): la diagonal principal vale 0, y cada diagonal siguiente se llena con las anteriores. La celda m(1, 6) = 15.125 mira pares de celdas, uno en su fila y otro en su columna, uno por cada corte posible.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html#12-diagrama-5))

El mismo esquema de intervalos resuelve otros problemas: el **árbol binario de búsqueda óptimo** (*optimal binary search tree*), que ordena las llaves según cuánto se buscan, la triangulación de polígonos de costo mínimo y el algoritmo **CYK** (Cocke-Younger-Kasami, por sus tres autores), que decide si una frase pertenece a una **gramática libre de contexto** (*context-free grammar*), reglas que arman frases con piezas más chicas (las gramáticas están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html)).

## Reconstruir la solución, no solo su valor

Todas las tablas de este capítulo guardan **valores**: 19 mil de ventas extra, distancia 2, 15.125 multiplicaciones. Casi siempre lo que se necesita es la **solución**: qué campañas comprar, qué letras cambiar, dónde poner los paréntesis. Hay dos maneras de obtenerla.

1. **Guardar la decisión.** Junto a cada celda se guarda cuál de las opciones ganó: «tomé el objeto», «vine de la diagonal», «corté en $k = 3$». Después, desde la celda de la respuesta, se siguen esas flechas hasta un caso base. Es lo que hace la tabla `s[i][j]` de la cadena de matrices.
2. **Recalcular la decisión.** Si la tabla está completa, cada decisión se puede deducir comparando la celda con sus candidatas. En la mochila, si $K(i, w) \ne K(i-1, w)$, el objeto $i$ se tomó, y se sigue desde $K(i-1, w - c_i)$. Así reconstruye la práctica las campañas.

Seguir las flechas cuesta un paso por decisión: $O(n)$ en la mochila, $O(m+n)$ en la distancia de edición. Pero hay un costo escondido. Para reconstruir hace falta **toda** la tabla, mientras que el valor solo necesitaba la fila anterior. Para dos cadenas de un millón de letras, la tabla completa tiene $10^{12}$ celdas. El algoritmo de Hirschberg (1975) resuelve eso: obtiene el alineamiento en espacio lineal partiendo la tabla por la mitad con divide y vencerás, a cambio de duplicar el tiempo.

La programación dinámica también es el lenguaje de las decisiones que se toman por etapas: cuánto producir cada mes, cuándo reponer el inventario, qué ruta seguir en una red. Esa mirada, con el principio de optimalidad de Bellman aplicado a planificar, es de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html). La versión con azar y recompensas, la de los agentes que aprenden, está en [Aprendizaje por refuerzo](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html).

### Práctica (en la terminal): El corrector del buscador: distancia de edición con reconstrucción

Vas a calcular la distancia de edición con la tabla completa, reconstruir las operaciones y usarla para sugerir productos del catálogo. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior.

1. Guarda este programa como `corrector.py`:

```
"""Distancia de edición con reconstrucción, y un corrector mínimo para el buscador de la tienda."""

def edicion(x, y):
    m, n = len(x), len(y)
    D = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        D[i][0] = i
    for j in range(n + 1):
        D[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            D[i][j] = min(D[i - 1][j] + 1,                          # borrar x[i]
                          D[i][j - 1] + 1,                          # insertar y[j]
                          D[i - 1][j - 1] + (x[i - 1] != y[j - 1])) # cambiar o conservar
    pasos, i, j = [], m, n                                          # seguir las flechas hacia atrás
    while i > 0 or j > 0:
        if i > 0 and j > 0 and D[i][j] == D[i - 1][j - 1] + (x[i - 1] != y[j - 1]):
            if x[i - 1] != y[j - 1]:
                pasos.append(f"cambiar '{x[i - 1]}' por '{y[j - 1]}' en la posicion {i}")
            i, j = i - 1, j - 1
        elif i > 0 and D[i][j] == D[i - 1][j] + 1:
            pasos.append(f"borrar '{x[i - 1]}' de la posicion {i}")
            i -= 1
        else:
            pasos.append(f"insertar '{y[j - 1]}' en la posicion {j}")
            j -= 1
    return D[m][n], pasos[::-1]

for x, y in [("cafetrea", "cafetera"), ("relog", "reloj"), ("olla", "hola")]:
    d, pasos = edicion(x, y)
    print(f"{x} -> {y}: distancia {d}")
    for p in pasos:
        print("   ", p)

vocabulario = ["cafetera", "olla", "parlante", "reloj", "lampara", "cuaderno", "pelota", "bloques"]
for escrita in ["cafetrea", "parlnte", "relog", "pelotta", "cuadreno", "bicicleta"]:
    mejor = min(vocabulario, key=lambda p: edicion(escrita, p)[0])
    d = edicion(escrita, mejor)[0]
    print(f"'{escrita}': " + (f"quisiste decir '{mejor}'? (distancia {d})" if d <= 2 else "sin sugerencia"))
```

2. Córrelo:

```
# Windows
python corrector.py

# macOS y Linux
python3 corrector.py
```

**Qué observar:** «cafetrea» queda a distancia 2 de «cafetera», con dos cambios en las posiciones 6 y 7, el mismo camino del diagrama. «olla» y «hola» también están a distancia 2, con dos cambios en las dos primeras letras; borrar una l e insertar una h al principio cuesta lo mismo, y el programa se queda con el primer camino que encuentra. El corrector sugiere bien las cinco primeras y no sugiere nada para «bicicleta», que está lejos de todo el vocabulario: el umbral de 2 evita sugerencias absurdas. El corrector compara contra cada palabra del vocabulario, $\Theta(mn)$ por comparación: con cientos de miles de nombres ya es lento, y por eso los buscadores reales indexan las variantes.

> **Un caso real.** TeX, el sistema de composición tipográfica que Donald Knuth creó a fines de los años setenta, decide dónde cortar las líneas de un párrafo con programación dinámica. Un procesador de textos sencillo llena cada línea con todas las palabras que caben y pasa a la siguiente: es un algoritmo voraz, y a veces deja una línea muy apretada seguida de una casi vacía. El algoritmo de Knuth y Michael Plass (1981) asigna a cada línea posible una «maldad» según cuánto hay que estirar o encoger sus espacios, y busca el conjunto de cortes con la menor maldad total en todo el párrafo. Los subproblemas son «el mejor modo de componer el párrafo hasta este punto de corte», y cada uno se apoya en los anteriores. Por eso un cambio en la última línea puede mover un corte de la primera, y los párrafos de TeX se ven parejos.

## La idea clave

La programación dinámica sirve cuando un problema tiene subestructura óptima (su solución óptima está hecha de soluciones óptimas de subproblemas, cosa que se demuestra cortando y pegando) y subproblemas superpuestos (los mismos se repiten muchas veces). Se escribe una recurrencia, se demuestra correcta y se calcula cada subproblema una vez, de arriba hacia abajo con una libreta o de abajo hacia arriba con una tabla en orden topológico. El costo es el número de subproblemas por el trabajo de cada uno: Fibonacci baja de 2,7 millones de llamadas a 31 cálculos, y la mochila del presupuesto encuentra en 66 celdas los 19 mil que el voraz no ve. Al final se siguen las decisiones guardadas para reconstruir la solución, no solo su valor.

## Pruébate

### Pruébate

- **¿Por qué mergesort no se beneficia de la memoización y Fibonacci sí?**
  Respuesta: Porque en mergesort las dos mitades son subproblemas distintos que nunca se repiten; no hay subproblemas superpuestos. En Fibonacci, F(n−2) se pide desde F(n) y desde F(n−1), y así hacia abajo: hay solo n + 1 subproblemas distintos en un árbol exponencial.
- **En la mochila del presupuesto, ¿cuánto vale K(2, 5) y por qué K(3, 10) es 19?**
  Respuesta: K(2, 5) = 10: con buscadores y redes sociales y 5 mil, solo cabe redes sociales. K(3, 10) = máx(K(2, 10), 9 + K(2, 5)) = máx(13, 19) = 19: conviene comprar video.
- **¿Por qué el algoritmo de la mochila, de tiempo Θ(nW), no contradice que el problema sea NP-difícil?**
  Respuesta: Porque W no es el tamaño de la entrada: W se escribe con unos log₂ W bits, y nW es exponencial en ese tamaño. El algoritmo es pseudopolinomial.
- **¿Cuánto vale la distancia de edición entre «casa» y «cosas»?**
  Respuesta: 2: cambiar la a por o y agregar una s al final.
- **Con la secuencia 5, 2, 8, 6, 3, 6, 9, 7, ¿cómo queda el arreglo de colas T y cuánto mide la LIS?**
  Respuesta: T pasa por [5], [2], [2, 8], [2, 6], [2, 3], [2, 3, 6], [2, 3, 6, 9] y [2, 3, 6, 7]: la LIS mide 4, por ejemplo 2, 3, 6, 9.
- **¿En qué orden se llena la tabla de la cadena de matrices y por qué?**
  Respuesta: Por diagonales, de los intervalos más cortos a los más largos, porque m(i, j) depende de m(i, k) y m(k + 1, j), que son intervalos más cortos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Damerau-Levenshtein y por qué la versión «restringida» no es una métrica?
   Pista: busca «optimal string alignment distance triangle inequality».
2. ¿Cómo funciona el algoritmo de Myers que usa `git diff`, y qué es el «camino D» en su grafo de edición?
   Pista: busca «Myers 1986 An O(ND) difference algorithm».
3. ¿Qué es el algoritmo de Viterbi y por qué se dice que es programación dinámica sobre un modelo oculto de Markov?
   Pista: busca «Viterbi algorithm dynamic programming trellis».
4. ¿Qué es la alineación temporal dinámica (*dynamic time warping*) y para qué se usa con series de tiempo?
   Pista: busca «dynamic time warping Sakoe Chiba».
5. ¿Qué dice la desigualdad cuadrangular de Knuth y Yao, y cómo baja el árbol de búsqueda óptimo de O(n³) a O(n²)?
   Pista: busca «Knuth optimization optimal binary search tree quadrangle inequality».

## Para saber más

### Para saber más

- [Knuth–Plass line-breaking algorithm](https://en.wikipedia.org/wiki/Knuth%E2%80%93Plass_line-breaking_algorithm) · cómo corta TeX las líneas de un párrafo con programación dinámica, con la referencia al artículo de 1981, en inglés
- [An O(ND) difference algorithm and its variations](https://doi.org/10.1007/BF01840446) · el artículo de Eugene Myers (1986) detrás de git diff, en inglés
- [functools.cache](https://docs.python.org/3/library/functools.html#functools.cache) · la documentación oficial de la memoización en Python, en inglés
- [Dynamic Programming (MIT 6.006)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-15-dynamic-programming-part-1-srtbot-fib-dags-bowling/) · la primera clase de programación dinámica del curso abierto del MIT, en inglés
