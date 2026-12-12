---
titulo: "Cuando no hay algoritmo rápido: búsqueda exhaustiva, *backtracking* y poda"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuando no hay algoritmo rápido: búsqueda exhaustiva, *backtracking* y poda

*La ruta de reparto más corta por los ocho barrios de Ciudad Ejemplo se encuentra probando los 5.040 órdenes posibles. Con veinte paradas, probarlos todos a mil millones por segundo tardaría casi dos años. Para muchos problemas no se conoce nada mucho mejor que buscar, y este capítulo enseña a buscar con método: generar las soluciones en orden, retroceder ante el primer choque y podar las ramas que no pueden ganar, con la demostración de que la poda no pierde la respuesta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html.

El material de Computación está en proceso de curado: puede tener errores.

## Búsqueda exhaustiva: generar todos los subconjuntos y todas las permutaciones

Cada capítulo anterior encontró un atajo: dividir, guardar subproblemas, elegir con avidez. Este trata de los problemas para los que nadie ha encontrado uno. El área de reparto de Tienda Ejemplo quiere la ruta más corta que sale del depósito de Puerto, pasa por los otros siete barrios de Ciudad Ejemplo y vuelve. No hay una regla voraz que la garantice, ni una recurrencia de tamaño polinomial que la calcule. Lo que sí se puede hacer es probar.

> **Imagínalo así.** Piensa en un candado de bicicleta de tres ruedas con los dígitos del 0 al 9. Si olvidaste la clave, puedes abrirlo seguro: pruebas 000, 001, 002 y así hasta 999. Son mil intentos y ninguno se repite ni se salta. Eso es la búsqueda exhaustiva: lenta, pero completa. Un candado de seis ruedas ya pide un millón de intentos, y uno de doce, un billón. El método no cambia; lo que lo hace imposible es cuánto crece el número de casos.

La **búsqueda exhaustiva** (*exhaustive search*), también llamada **fuerza bruta** (*brute force*), genera todas las soluciones candidatas, revisa cada una y se queda con las válidas o con la mejor. Casi todos los problemas difíciles piden elegir uno de dos tipos de objeto: un **subconjunto** (*subset*: qué productos entran a un combo, qué campañas se compran) o una **permutación** (*permutation*: en qué orden se visitan los barrios, en qué orden se atienden los pedidos). Generar cada tipo es un ejercicio de recursión del capítulo 2.

### Subconjuntos

La tienda quiere armar un combo de regalo de hasta 100 USD con cinco productos de su catálogo: el «Reloj de pared modelo C» (13,90 USD), el «Parlante modelo D» (79,90), la «Cafetera modelo A» (22,90), la «Olla modelo E» (67,90) y los «Bloques modelo B» (48,90). ¿Qué combinación queda más cerca de 100 sin pasarse?

Un subconjunto se arma con una decisión por producto: entra o no entra. Eso da un árbol binario de decisiones, y cada hoja es un subconjunto:

```
def subconjuntos(objetos):
    elegidos = []
    def decidir(i):                       # ya se decidió sobre objetos[0..i-1]
        if i == len(objetos):
            yield list(elegidos)
            return
        elegidos.append(objetos[i])       # el objeto i entra
        yield from decidir(i + 1)
        elegidos.pop()                    # el objeto i no entra
        yield from decidir(i + 1)
    yield from decidir(0)
```

Con cinco productos hay $2^5 = 32$ subconjuntos. Trece cuestan hasta 100 USD, y el mejor es el reloj con el parlante: **93,80 USD**. Es una mochila 0-1 como la del capítulo 12, con el precio como peso y como valor a la vez.

### Permutaciones

Una permutación se arma eligiendo el primer elemento entre los $n$, el segundo entre los $n - 1$ que quedan, y así hasta el último. El árbol tiene $n$ ramas en la raíz, $n - 1$ en el nivel siguiente, y $n!$ hojas:

```
def permutaciones(objetos):
    orden, usado = [], [False] * len(objetos)
    def elegir():
        if len(orden) == len(objetos):
            yield list(orden)
            return
        for i, x in enumerate(objetos):
            if not usado[i]:
                usado[i] = True; orden.append(x)
                yield from elegir()
                orden.pop(); usado[i] = False     # deshacer
    yield from elegir()
```

*Diagrama: **Los dos árboles de la búsqueda exhaustiva.** Arriba, el árbol de subconjuntos con tres productos: en cada nivel un producto entra («sí») o no entra («no»), y las 8 hojas son todos los combos con su precio. El mejor de hasta 100 USD, en verde, es la cafetera con la olla (90,80); el de los tres productos, en rosa, se pasa. Abajo, el árbol de permutaciones de tres paradas después de salir de Puerto: 3 opciones para la primera, 2 para la segunda y 1 para la tercera, 6 órdenes.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-1))

**Proposición 14.1** (tamaño de los árboles de búsqueda exhaustiva). Con $n$ objetos, el árbol de subconjuntos tiene $2^n$ hojas y $2^{n+1} - 1$ nodos. El árbol de permutaciones tiene $n!$ hojas y $\sum_{k=0}^{n} \frac{n!}{(n-k)!} < e \cdot n!$ nodos.

**Demostración · [Proposición 14.1](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#c14-arboles).** En el árbol de subconjuntos, el nivel $k$ tiene $2^k$ nodos, porque cada nodo del nivel anterior tiene dos hijos; la suma de $2^0$ a $2^n$ es $2^{n+1} - 1$. En el de permutaciones, un nodo del nivel $k$ es una secuencia de $k$ objetos distintos, y hay $n(n-1)\cdots(n-k+1) = n!/(n-k)!$ de ellas. Escribiendo $j = n - k$, la suma es $n! \sum_{j=0}^{n} 1/j!$, y la serie $\sum_{j \ge 0} 1/j!$ vale $e$.

∎

Cada hoja hay que revisarla, y revisar un subconjunto o un orden cuesta $O(n)$: la búsqueda exhaustiva tarda $\Theta(n\,2^n)$ sobre subconjuntos y $\Theta(n \cdot n!)$ sobre permutaciones. Las dos son exponenciales, pero no por igual. Con 30 objetos, $2^{30}$ es unos mil millones de subconjuntos, unos segundos en una computadora. $30!$ tiene 33 cifras. Por la fórmula de Stirling, $n! \approx \sqrt{2\pi n}\,(n/e)^n$, así que el factorial le gana a cualquier $c^n$. El conteo de subconjuntos y permutaciones está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/02-conteo.html).

En Python, el módulo `itertools` ya trae `combinations`, `permutations` y `product`. Pero conviene saber escribirlos: los algoritmos que siguen son estos mismos generadores con una pregunta más en cada nodo.

## *Backtracking*: las ocho reinas y el sudoku

### Las ocho reinas

En 1848 el compositor de problemas de ajedrez Max Bezzel preguntó de cuántas maneras se pueden poner ocho reinas en un tablero de ajedrez sin que ninguna ataque a otra. Una reina ataca a lo largo de su fila, de su columna y de sus dos diagonales. Franz Nauck publicó las primeras soluciones en 1850 y planteó la versión general, con $n$ reinas en un tablero de $n \times n$; hay 92 soluciones para el tablero de 8. Desde que Niklaus Wirth (1971) y Edsger Dijkstra (1972) lo usaron para enseñar a diseñar programas, es el ejemplo de manual del *backtracking*.

La búsqueda exhaustiva más ingenua prueba todas las maneras de poner 8 reinas en 64 casillas: $\binom{64}{8} = 4.426.165.368$ tableros. Una observación la reduce mucho: dos reinas en la misma fila se atacan, así que hay exactamente una por fila. Eso deja $8^8 = 16.777.216$ tableros, uno por cada elección de columna en cada fila. Y si además hay una por columna, quedan $8! = 40.320$ permutaciones. Todavía son muchas, y casi todas fallan por las diagonales.

> **Imagínalo así.** Armas un rompecabezas pieza por pieza. Si una pieza no encaja con las que ya pusiste, no terminas el rompecabezas entero para recién darte cuenta de que estaba mal: la sacas en ese momento y pruebas otra. Y si ninguna pieza encaja en ese hueco, el error estaba antes: deshaces la pieza anterior. Eso es retroceder.

El **backtracking** (*backtracking*, vuelta atrás) arma la solución una decisión a la vez y, después de cada decisión, revisa si la solución parcial ya viola alguna restricción. Si la viola, no sigue: descarta esa rama entera del árbol y prueba la opción siguiente. Si se agotan las opciones, **retrocede** (*backtracks*): deshace la última decisión y sigue con la alternativa siguiente un nivel más arriba. El nombre se atribuye a Derrick H. Lehmer, en los años cincuenta. Para las reinas, la decisión del nivel $r$ es la columna de la reina de la fila $r$:

```
def reinas(n):
    cols, diag1, diag2, soluciones = set(), set(), set(), []
    def colocar(fila, tablero):
        if fila == n:
            soluciones.append(list(tablero))
            return
        for c in range(n):
            if c in cols or fila - c in diag1 or fila + c in diag2:
                continue                                  # choque: se poda la rama
            cols.add(c); diag1.add(fila - c); diag2.add(fila + c); tablero.append(c)
            colocar(fila + 1, tablero)
            cols.remove(c); diag1.remove(fila - c); diag2.remove(fila + c)
            tablero.pop()                                 # retroceder
    colocar(0, [])
    return soluciones
```

Los conjuntos `diag1` y `diag2` guardan las diagonales ocupadas: en una diagonal que baja hacia la derecha, `fila - c` es constante; en una que sube, `fila + c`. Así la pregunta «¿choca?» cuesta $O(1)$.

*Diagrama: **El árbol del backtracking con 4 reinas.** Cada nodo es un tablero parcial, con una reina por fila ya decidida, y el número junto a cada tablero es el orden de visita. Con la primera reina en la columna 1, la segunda solo cabe en las columnas 3 y 4. Con la 3, la fila 3 queda sin casilla libre (en rosa): se retrocede. Con la 4, la tercera reina va en la columna 2, pero la fila 4 queda sin casilla libre y se retrocede dos niveles, hasta cambiar la primera reina. Con 2, 4, 1 y 3 aparece la primera solución, en verde, en el nodo 9.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-2))

¿Cuánto ahorra? Para 8 reinas, el backtracking visita **2.057 nodos** (contando el tablero vacío) y encuentra las 92 soluciones. Frente a los 16,7 millones de tableros con una reina por fila, es más de ocho mil veces menos. El ahorro viene de cortar temprano: una rama que choca en la fila 3 no genera ninguno de los $8^5$ tableros que colgarían de ella.

> **Laboratorio interactivo: Ocho reinas: mira el *backtracking* colocar, chocar y retroceder, con el número de nodos visitados**
>
> Pulsa «Un paso» varias veces: cada intento que choca se marca en rojo, con una línea hacia la reina que lo ataca, y las casillas atacadas por las reinas ya puestas se sombrean. Cuando una fila se queda sin columnas, la pila de reinas pierde la última. Pulsa «Hasta la siguiente solución» y lee cuántos nodos costó la primera. Baja a 4 reinas y compara con la figura. ¿Cuántos nodos visita el árbol entero con 8 y cuántos tableros habría sin poda?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-lab-1

Que el backtracking no pierda soluciones no es obvio: descarta ramas enteras sin mirarlas. Lo que lo justifica es una propiedad de las restricciones.

**Definición 14.2** (restricción hereditaria). Una restricción sobre soluciones parciales es **hereditaria** (*hereditary*) si, cuando una solución parcial la viola, toda extensión de esa solución parcial también la viola.

«Ninguna reina ataca a otra» es hereditaria: si dos reinas ya se atacan, agregar más reinas no las separa. «Que el combo cueste hasta 100 USD» también lo es, si los precios son positivos. En cambio, «que el combo cueste al menos 50» no lo es: un combo de 30 USD la viola, pero agregarle la olla la cumple.

**Proposición 14.3** (corrección del backtracking). Si todas las restricciones son hereditarias, el backtracking encuentra exactamente las mismas soluciones que la búsqueda exhaustiva sobre el mismo árbol.

**Demostración · [Proposición 14.3](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#c14-backtracking).** El backtracking recorre el mismo árbol que la búsqueda exhaustiva, con una diferencia: cuando una solución parcial viola una restricción, no visita el subárbol que cuelga de ella. Toda hoja de ese subárbol es una extensión de esa solución parcial y, por ser la restricción hereditaria, la viola: no es una solución. Así que las hojas descartadas no contienen ninguna solución, y las hojas no descartadas se visitan todas y se revisan igual que en la búsqueda exhaustiva. Termina porque el árbol es finito y cada nodo se visita a lo sumo una vez.

∎

El backtracking no cambia la clase de costo en el peor caso: sigue siendo exponencial. Lo que cambia es la base de la exponencial (el factor de ramificación efectivo, cuántos hijos tiene en promedio cada nodo que sí se abre), y en problemas con restricciones fuertes eso decide entre segundos y siglos. Con 12 reinas, la práctica de abajo visita 856.189 nodos de un árbol que, sin poda, tendría $12^{12} \approx 8{,}9 \cdot 10^{12}$ hojas.

### El sudoku

Un sudoku es una cuadrícula de 9 × 9 dividida en nueve cajas de 3 × 3, con algunas casillas llenas. Hay que llenar el resto con dígitos del 1 al 9 sin repetir ninguno en una fila, en una columna ni en una caja. El backtracking es el mismo esquema: la decisión es el dígito de la siguiente casilla vacía, y la restricción, que no se repita (es hereditaria).

Dos mejoras lo vuelven instantáneo en los sudokus de los periódicos:

- **Elegir la casilla más restringida** (*minimum remaining values*): en lugar de llenar en orden de lectura, llenar primero la casilla con menos dígitos posibles. Si tiene uno solo, no hay nada que adivinar; si tiene cero, la rama está muerta y se retrocede sin probar nada.
- **Propagar restricciones** (*constraint propagation*): al poner un dígito, borrarlo de las candidatas de su fila, su columna y su caja, y repetir mientras aparezcan casillas con una sola candidata. Peter Norvig mostró en un ensayo célebre que, con propagación y backtracking, un programa de una página resuelve los sudokus más difíciles en centésimas de segundo.

Donald Knuth lo planteó como un problema de **cobertura exacta** (*exact cover*) y lo resuelve con su «algoritmo X» y los **enlaces danzantes** (*dancing links*, 2000), listas doblemente enlazadas que deshacen cada elección en tiempo constante al retroceder. Hasta los números del sudoku salen de búsquedas: hay 6.670.903.752.021.072.936.960 cuadrículas completas (Felgenhauer y Jarvis, 2005), y en 2012 McGuire, Tugemann y Civario comprobaron por búsqueda exhaustiva, con millones de horas de cómputo, que ningún sudoku con 16 pistas tiene solución única: hacen falta al menos 17.

### Práctica (en la terminal): Búsqueda exhaustiva y backtracking, con el contador de nodos

Vas a generar los combos de cinco productos y a contar los nodos del backtracking de las $n$ reinas, de 4 a 12, junto a los tableros que habría sin poda. Solo usa la biblioteca estándar. Usa la carpeta `algoritmos` con su entorno virtual, la de los capítulos anteriores (si no la tienes, estos comandos la crean, como en el [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html)):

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

1. Guarda este programa como `reinas.py`:

```
"""Búsqueda exhaustiva frente a backtracking: el combo de la tienda y las n reinas."""
from itertools import combinations, permutations
from math import comb
import time

# 1. Búsqueda exhaustiva: todos los subconjuntos de cinco productos
productos = [("Reloj de pared modelo C", 13.90), ("Parlante modelo D", 79.90),
             ("Cafetera modelo A", 22.90), ("Olla modelo E", 67.90), ("Bloques modelo B", 48.90)]
subconjuntos = [c for k in range(len(productos) + 1) for c in combinations(productos, k)]
caben = [c for c in subconjuntos if sum(p for _, p in c) <= 100]
mejor = max(caben, key=lambda c: sum(p for _, p in c))
print(f"{len(subconjuntos)} subconjuntos, {len(caben)} cuestan hasta 100 USD")
print("Mejor combo:", [n for n, _ in mejor], f"= {sum(p for _, p in mejor):.2f} USD")
print("Ordenes de visita de 7 barrios:", sum(1 for _ in permutations("CMVDREB")))

# 2. Backtracking: las n reinas, una por fila
def reinas(n):
    cols, diag1, diag2 = set(), set(), set()
    nodos = soluciones = 0
    def colocar(fila):
        nonlocal nodos, soluciones
        nodos += 1
        if fila == n:
            soluciones += 1
            return
        for c in range(n):
            if c in cols or fila - c in diag1 or fila + c in diag2:
                continue                      # choque: esta rama se poda
            cols.add(c); diag1.add(fila - c); diag2.add(fila + c)
            colocar(fila + 1)
            cols.remove(c); diag1.remove(fila - c); diag2.remove(fila + c)   # retroceder
    colocar(0)
    return nodos, soluciones

print(f"\n{'n':>3} {'tableros C(n2,n)':>22} {'n^n':>16} {'nodos':>10} {'soluciones':>10} {'segundos':>9}")
for n in range(4, 13):
    t0 = time.perf_counter()
    nodos, sol = reinas(n)
    dt = time.perf_counter() - t0
    print(f"{n:>3} {comb(n * n, n):>22,} {n ** n:>16,} {nodos:>10,} {sol:>10,} {dt:>9.3f}")
```

2. Córrelo (tarda unos dos segundos):

```
# Windows
python reinas.py

# macOS y Linux
python3 reinas.py
```

**Qué observar:** el combo de 93,80 USD sale de revisar los 32 subconjuntos, y los órdenes de 7 barrios son 5.040, los que revisa la fuerza bruta en la sección de las rutas. En la tabla, la columna de nodos crece entre 2,8 y 5,1 veces por cada reina más: el backtracking sigue siendo exponencial. Pero con 8 reinas visita 2.057 nodos contra 16.777.216 tableros con una por fila, y con 12, 856.189 contra casi nueve billones. Las soluciones no crecen en orden: 6 reinas tienen 4 y 5 reinas tienen 10. Los segundos dependen de tu computadora; los nodos, no.

## Ramificación y poda para el agente viajero

El backtracking poda lo que **no es válido**. En un problema de optimización hay una segunda razón para podar: una rama puede ser válida y aun así no poder ganar. Si ya conoces una ruta de 26 km, una ruta parcial que lleva 25 km recorridos y todavía no visitó tres barrios no tiene futuro: cualquier manera de terminarla pasa de 26.

El problema es el del **agente viajero** (*traveling salesman problem*, TSP): dado un conjunto de ciudades y la distancia entre cada par, encontrar el recorrido más corto que pasa por todas una vez y vuelve al inicio. Sobre un grafo, es el ciclo de Hamilton más corto; los ciclos de Hamilton, y por qué Ciudad Ejemplo tiene 9, están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/09-caminos-y-circuitos.html).

La **ramificación y poda** (*branch and bound*) agrega al backtracking dos cosas:

1. La **mejor solución encontrada** hasta el momento, que se suele llamar la **incumbente** (*incumbent*). Empieza en infinito, o en una solución que se conoce de antemano.
2. Una **cota inferior** (*lower bound*) para cada nodo: un número que se calcula rápido y que nunca es mayor que el costo de ninguna solución completa del subárbol. Es una estimación optimista.

Cuando la cota de un nodo es mayor o igual que la mejor solución encontrada, el subárbol entero se poda. La idea es de Ailsa Land y Alison Doig (1960), para la **programación entera** (*integer programming*), la optimización lineal en la que las variables solo pueden tomar valores enteros; el nombre *branch and bound* apareció en 1963, en un artículo de John Little y otros tres autores sobre el agente viajero.

*Diagrama: **El mismo esqueleto para los tres métodos.** La función explorar recibe una solución parcial. Si está completa, se compara con la mejor guardada. Si no, para cada opción de la siguiente decisión se hacen dos preguntas. La primera, «¿choca con alguna restricción?», es la del backtracking (rosa). La segunda, «¿la cota optimista ya es mayor o igual que la mejor encontrada?», es la de la ramificación y poda (ámbar). Si las dos dicen que no, se toma la opción, se explora con una llamada recursiva y al volver se deshace. Sin las dos preguntas, el esquema es la búsqueda exhaustiva.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-3))

### Una cota para las rutas de Ciudad Ejemplo

La calidad de la poda depende de la cota. Para las rutas, una muy simple sale de mirar cada barrio por separado. Sea $m(v)$ la avenida más corta que toca al barrio $v$: Puerto y Los Cedros tienen una de 3 km; los otros seis, una de 2.

**Lema 14.4** (cota de las avenidas más cortas). Sea $P = (v_0, v_1, \dots, v_k)$ una ruta parcial que sale del depósito $v_0$, con costo $c(P)$, y sea $F$ el conjunto de barrios que todavía no visita. Todo recorrido completo que empieza con $P$ cuesta al menos

$$
\operatorname{cota}(P) = c(P) + m(v_k) + \sum_{u \in F} m(u).
$$

**Demostración · [Lema 14.4](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#c14-cota).** Recorre el ciclo completo en el sentido de la ruta. Cada barrio tiene exactamente una avenida de salida: la que lo lleva al siguiente. Las salidas de $v_0, \dots, v_{k-1}$ son las avenidas de $P$, que suman $c(P)$. Faltan las salidas de $v_k$ y de cada barrio de $F$, que son avenidas distintas entre sí y distintas de las de $P$. La salida de un barrio $x$ es una avenida que toca a $x$, así que mide al menos $m(x)$. Sumando, el ciclo cuesta al menos $c(P) + m(v_k) + \sum_{u \in F} m(u)$.

∎

**Teorema 14.5** (corrección de la ramificación y poda). Si cada nodo se poda solo cuando su cota es mayor o igual que el costo de la mejor solución encontrada, y las cotas cumplen el lema, la ramificación y poda termina con una solución óptima.

**Demostración · [Teorema 14.5](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#c14-byp).** Termina porque recorre un subárbol de un árbol finito. Sea $T^*$ un recorrido óptimo y sea $\text{mejor}$ el costo de la mejor solución encontrada, que solo baja y siempre es el costo de un recorrido real. Si $T^*$ se visita, al revisarlo queda $\text{mejor} \le c(T^*)$. Si no, $T^*$ está en un subárbol que se podó en un nodo $P$, y en ese momento $\text{mejor} \le \operatorname{cota}(P) \le c(T^*)$, por la regla de poda y por el lema. En los dos casos, al final $\text{mejor} \le c(T^*)$, y como $\text{mejor}$ es el costo de un recorrido y $T^*$ es óptimo, son iguales.

∎

Fíjate en que la poda con «mayor o igual» puede descartar otras soluciones óptimas: un empate no puede mejorar lo que ya se tiene. El teorema solo promete una.

Aplicado a la ciudad, la búsqueda baja siempre primero por la avenida más corta. La primera ruta completa que encuentra es P–C–M–V–D–E–R–B–P, de 26 km, la óptima. Desde ahí, todo el trabajo restante es **demostrar** que no hay nada mejor: cada rama se abre solo hasta que su cota llega a 26. En total visita **135 nodos**. La búsqueda exhaustiva revisa 5.040 órdenes, y el backtracking que solo sigue avenidas existentes, sin cota, abre 247 rutas parciales.

*Diagrama: **La ramificación y poda desde Puerto, como lista sangrada.** Cada fila es una ruta parcial con sus kilómetros recorridos y su cota, y la sangría es la profundidad en el árbol. La primera bajada encuentra la ruta de 26 km (verde), que pasa a ser la mejor. Después, P C M V R E B tiene cota 27 y P C M R E tiene cota 26: las dos se podan (ámbar). Las ramas P C V y P C D suman 36 nodos más, y las que empiezan por P M y P B gastan 47 y 28 nodos sin mejorar nada. Abajo, la regla de la cota.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-4))

La cota de las avenidas más cortas es débil: en la raíz vale 18 y la respuesta es 26. Las cotas buenas son la mitad del arte. La de Held y Karp (1970) usa un árbol generador mínimo, el del capítulo 10, sobre los barrios que faltan; la de los solucionadores modernos resuelve una **relajación lineal** (*linear relaxation*) del problema, una versión con variables fraccionarias que se resuelve en tiempo polinomial. Cuanto más cerca está la cota del óptimo, antes se poda.

## Las rutas de reparto de la tienda: un problema donde la búsqueda exhaustiva no escala

Con el depósito fijo en Puerto, una ruta por los ocho barrios es un orden de los otros siete: $7! = 5.040$ órdenes. Cada ciclo aparece dos veces, una en cada sentido, y la mayoría de los órdenes usa algún par de barrios sin avenida directa. La práctica de abajo los revisa todos y confirma los datos de la ciudad: hay **9 ciclos de Hamilton** distintos y el más corto, P–B–R–E–D–V–M–C–P, mide **26 km**. Con ocho barrios, la fuerza bruta tarda centésimas de segundo.

El problema real es otro. Un camión de reparto no visita ocho barrios, sino veinte, treinta o cuarenta direcciones por día. Las distancias entre ellas salen de los caminos mínimos del capítulo 9, así que el grafo es completo. Con $n$ paradas, contando el depósito, hay $(n-1)!/2$ recorridos distintos:

| Paradas | Recorridos | Fuerza bruta a $10^9$ rutas por segundo |
|---|---|---|
| 8 | 2.520 | 2,5 microsegundos |
| 12 | 19.958.400 | 0,02 segundos |
| 15 | $4{,}4 \cdot 10^{10}$ | 44 segundos |
| 20 | $6{,}1 \cdot 10^{16}$ | 1,9 años |
| 25 | $3{,}1 \cdot 10^{23}$ | 9,8 millones de años |

Y eso suponiendo mil millones de rutas por segundo, que es mucho. Una computadora mil veces más rápida corre la frontera solo de 20 a 22 paradas, porque pasar de 20 a 22 multiplica el trabajo por $20 \cdot 21 = 420$: dos paradas más se comen casi toda la ganancia. Ese es el sentido de «no escala».

*Diagrama: **Lo que tarda el agente viajero según el algoritmo.** Barras en escala logarítmica del tiempo, a mil millones de operaciones por segundo, para 10, 15, 20, 25 y 30 paradas. La fuerza bruta (rosa) cruza la línea de un año entre 15 y 20 paradas y la de la edad del universo antes de 30. La programación dinámica de Held y Karp (ámbar), de orden $n^2 2^n$, tarda 21 segundos con 25 paradas y 16 minutos con 30. Un algoritmo de orden $n^3$ (azul), que no existe para este problema, tardaría microsegundos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-6))

La ramificación y poda ayuda, pero no cambia el panorama: con 11 puntos al azar, la práctica la ve abrir unos 46 mil nodos contra 3,6 millones de órdenes, y su peor caso sigue siendo exponencial.

> **Laboratorio interactivo: Agente viajero: agrega ciudades y mira crecer el tiempo de la fuerza bruta frente a la ramificación y poda**
>
> Empieza con 7 paradas y mira la ruta óptima (ámbar) junto a la del vecino más cercano (punteada). Toca el mapa o pulsa «Agregar una parada» de a una, y mira la tabla de abajo: la fuerza bruta corre de verdad hasta 10 paradas y desde ahí se estima con el ritmo medido en tu navegador. Activa «Empezar la poda con la ruta del vecino más cercano»: ¿cuántos nodos ahorra? ¿Con cuántas paradas la fuerza bruta pasa de un segundo? ¿Por cuánto se multiplican los nodos con poda en cada parada nueva?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-lab-2

### Práctica (en la terminal): La ruta de reparto desde Puerto, por cuatro caminos

Vas a resolver la ruta de Ciudad Ejemplo con fuerza bruta, ramificación y poda, vecino más cercano y Held-Karp, y a medirlos con puntos al azar. Usa la carpeta `algoritmos` con el entorno activado.

1. Guarda este programa como `rutas.py`:

```
"""La ruta de reparto desde Puerto: fuerza bruta, ramificación y poda, vecino más cercano y Held-Karp."""
from itertools import permutations
import math
import random
import time

avenidas = {("C", "P"): 3, ("C", "M"): 2, ("C", "V"): 4, ("C", "D"): 5, ("P", "M"): 4,
            ("P", "B"): 6, ("M", "V"): 3, ("V", "D"): 2, ("V", "R"): 4, ("D", "E"): 3,
            ("R", "E"): 5, ("R", "B"): 2, ("E", "B"): 6, ("M", "R"): 7}
INF = math.inf
barrios = "PCMVDREB"                       # Puerto primero: ahí está el depósito
ciudad = [[0 if a == b else avenidas.get((a, b), avenidas.get((b, a), INF)) for b in barrios] for a in barrios]

def largo(d, ruta):
    return sum(d[ruta[i]][ruta[(i + 1) % len(ruta)]] for i in range(len(ruta)))

def fuerza_bruta(d):
    n, mejor, ruta_mejor, evaluadas = len(d), INF, None, 0
    for orden in permutations(range(1, n)):
        evaluadas += 1
        ruta = (0,) + orden
        costo = largo(d, ruta)
        if costo < mejor:
            mejor, ruta_mejor = costo, ruta
    return mejor, ruta_mejor, evaluadas

def ramificacion_y_poda(d, cota_inicial=INF):
    n = len(d)
    minimo = [min(d[v][u] for u in range(n) if u != v) for v in range(n)]
    mejor, ruta_mejor, nodos = cota_inicial, None, 0
    def explorar(ruta, costo, faltan):
        nonlocal mejor, ruta_mejor, nodos
        nodos += 1
        actual = ruta[-1]
        if not faltan:
            total = costo + d[actual][0]
            if total < mejor:
                mejor, ruta_mejor = total, list(ruta)
            return
        cota = costo + minimo[actual] + sum(minimo[v] for v in faltan)
        if cota >= mejor:
            return                                    # poda: esta rama no puede ganar
        for v in sorted(faltan, key=lambda v: d[actual][v]):
            if d[actual][v] < INF:
                ruta.append(v)
                explorar(ruta, costo + d[actual][v], faltan - {v})
                ruta.pop()
    explorar([0], 0, frozenset(range(1, n)))
    return mejor, ruta_mejor, nodos

def vecino_mas_cercano(d, inicio=0):
    ruta, faltan = [inicio], set(range(len(d))) - {inicio}
    while faltan:
        sig = min(faltan, key=lambda v: d[ruta[-1]][v])
        if d[ruta[-1]][sig] == INF:
            return INF, ruta                          # se atascó: no hay avenida
        ruta.append(sig)
        faltan.remove(sig)
    return largo(d, ruta), ruta

def held_karp(d):
    n = len(d)
    C = {(1 << k, k): d[0][k] for k in range(1, n)}  # C[S, k]: ir de 0 a k pasando por S
    for tam in range(2, n):
        for S in range(1, 1 << n):
            if S & 1 or bin(S).count("1") != tam:
                continue
            for k in range(1, n):
                if S >> k & 1:
                    C[S, k] = min(C[S ^ (1 << k), m] + d[m][k] for m in range(1, n) if (S ^ (1 << k)) >> m & 1)
    todos = (1 << n) - 2
    return min(C[todos, k] + d[k][0] for k in range(1, n))

nombre = lambda ruta: "-".join(barrios[i] for i in ruta) + "-P"
km, ruta, evaluadas = fuerza_bruta(ciudad)
print(f"Fuerza bruta: {evaluadas} ordenes, mejor {km} km: {nombre(ruta)}")
ciclos = sum(1 for o in permutations(range(1, 8)) if largo(ciudad, (0,) + o) < INF) // 2
print("Ciclos de Hamilton distintos:", ciclos)
km, ruta, nodos = ramificacion_y_poda(ciudad)
print(f"Ramificacion y poda: {nodos} nodos, mejor {km} km: {nombre(ruta)}")
for inicio in range(8):
    km, ruta = vecino_mas_cercano(ciudad, inicio)
    print(f"Vecino mas cercano desde {barrios[inicio]}: " + (f"{km} km" if km < INF else "se atasca en " + "-".join(barrios[i] for i in ruta)))

print(f"\n{'n':>3} {'fuerza bruta':>13} {'s':>7} {'nodos ByP':>10} {'s':>7} {'Held-Karp s':>12} {'vecino':>8} {'optimo':>8}")
random.seed(14)
for n in range(6, 12):
    pts = [(random.uniform(0, 10), random.uniform(0, 10)) for _ in range(n)]
    d = [[math.dist(p, q) for q in pts] for p in pts]
    t0 = time.perf_counter(); fb, _, ev = fuerza_bruta(d); t1 = time.perf_counter()
    bp, _, nd = ramificacion_y_poda(d); t2 = time.perf_counter()
    hk = held_karp(d); t3 = time.perf_counter()
    vc, _ = vecino_mas_cercano(d)
    assert abs(fb - bp) < 1e-9 and abs(fb - hk) < 1e-9
    print(f"{n:>3} {ev:>13,} {t1 - t0:>7.2f} {nd:>10,} {t2 - t1:>7.2f} {t3 - t2:>12.2f} {vc:>8.2f} {fb:>8.2f}")
```

2. Córrelo (tarda unos diez segundos; casi todo es la fuerza bruta con 11 puntos):

```
# Windows
python rutas.py

# macOS y Linux
python3 rutas.py
```

**Qué observar:** en la ciudad, la fuerza bruta revisa 5.040 órdenes y la ramificación y poda 135 nodos, y los dos llegan a 26 km por la misma ruta. Los 9 ciclos de Hamilton coinciden con los de Matemáticas discretas. El vecino más cercano encuentra los 26 km desde seis barrios, pero desde Mirador y desde Bellavista se atasca. En la tabla de puntos al azar, la columna de la fuerza bruta se multiplica por $n - 1$ en cada fila, y la de la ramificación y poda crece bastante más despacio. Held-Karp no se nota con tan pocos puntos. El vecino más cercano acierta con 6 y 7 puntos y con 9 se pasa en un 25 %. El `assert` comprueba que los tres métodos exactos dan el mismo óptimo.

## P, NP y la NP-completitud, en Teoría de la computación

¿Por qué nadie ha encontrado un atajo para el agente viajero, si sí lo hubo para los caminos mínimos? La respuesta no es de este curso. Las reducciones, las clases **P** (*polynomial time*: los problemas que se resuelven en tiempo polinomial) y **NP** (*nondeterministic polynomial time*: aquellos cuya respuesta, si es «sí», se verifica en tiempo polinomial) y la NP-completitud se estudian en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html), en el capítulo 11, «Tiempo, P y NP», y en el 12, «NP-completitud y el teorema de Cook-Levin».

Lo que importa aquí cabe en un párrafo. Para estos problemas, **verificar** una respuesta es fácil: dada una ruta, sumar sus kilómetros y comprobar que pasa por todos los barrios cuesta $O(n)$. Lo que nadie sabe hacer rápido es **encontrarla**. En 1972, Richard Karp mostró que el ciclo de Hamilton, la mochila y otros 19 problemas son equivalentes en un sentido preciso: un algoritmo polinomial para uno de ellos daría un algoritmo polinomial para todos. Por eso se los llama **NP-completos** (*NP-complete*), y a sus versiones de optimización, como el agente viajero y la mochila 0-1 del capítulo 12, **NP-difíciles** (*NP-hard*). Nadie ha demostrado que ese algoritmo no exista, pero muchísimos lo han buscado sin éxito, y encontrarlo resolvería la pregunta abierta más famosa de la computación. Cuando un problema nuevo resulta ser NP-difícil, la búsqueda exponencial no es pereza: es lo que hay.

## Qué hacer entonces: casos pequeños, heurísticas, aproximación y solucionadores

Que un problema sea NP-difícil no significa que no se pueda resolver, sino que hay que elegir qué se sacrifica: la rapidez garantizada, la optimalidad o la generalidad. Hay cuatro salidas.

**Casos pequeños.** Si $n$ es chico, lo exponencial es barato. Una ruta de ocho paradas se resuelve por fuerza bruta en milisegundos, y la ramificación y poda llega bastante más lejos. Para el agente viajero, la programación dinámica de Richard Bellman y, por separado, de Michael Held y Richard Karp (1962) cambia $(n-1)!$ por $O(n^2 2^n)$: el subproblema es «el camino más corto que sale del depósito, visita exactamente el conjunto $S$ y termina en $k$», y es la misma técnica del capítulo 12. Sigue siendo exponencial, pero 30 paradas pasan de imposibles a minutos. A veces lo pequeño no es $n$, sino otro número: la mochila del capítulo 12 tarda $\Theta(nW)$, que es manejable si el presupuesto $W$ es chico. Esa mirada, buscar algoritmos exponenciales solo en un parámetro, es la **complejidad parametrizada** (*parameterized complexity*), y está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

**Heurísticas.** Una **heurística** (*heuristic*) es un método que da una buena solución rápido, sin garantía de que sea la óptima ni de cuánto se aleja. La más simple para rutas es el **vecino más cercano** (*nearest neighbor*): desde donde estás, ir a la parada más cercana que falte. Es un algoritmo voraz del capítulo 11 sin demostración de intercambio, y por eso puede fallar. En la ciudad acierta desde seis barrios y se atasca desde dos; con muchas paradas al azar suele quedar alrededor de un 25 % por encima del óptimo.

*Diagrama: **Una ruta óptima y una heurística que se atasca.** A la izquierda, la mejor ruta de reparto desde el depósito de Puerto (el cuadrado), de 26 km, en ámbar: Puerto, Bellavista, San Rafael, Los Cedros, El Prado, La Vega, Mirador, Centro y de vuelta. Las avenidas punteadas no se usan. A la derecha, el vecino más cercano empezando en Bellavista: elige San Rafael (2 km), La Vega (4), El Prado (2) y Los Cedros (3). En Los Cedros, sus tres vecinos ya fueron visitados y todavía faltan Centro, Mirador y Puerto: la regla voraz se metió en un callejón.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-5))

Una heurística de construcción como esa se suele seguir de una **búsqueda local** (*local search*): tomar la ruta y mejorarla con cambios pequeños mientras se pueda. El cambio clásico es el **2-opt** (*2-opt*) de Georges Croes (1958): quitar dos tramos de la ruta y reconectarla al revés, si así queda más corta. En el plano, una ruta con dos tramos que se cruzan siempre mejora con un 2-opt. La heurística de Shen Lin y Brian Kernighan (1973) generaliza la idea; su versión moderna, LKH (*Lin-Kernighan-Helsgaun*, la implementación de Keld Helsgaun), se queda a menos del 1 % del óptimo incluso con millones de puntos. Las **metaheurísticas** (*metaheuristics*), como el **recocido simulado** (*simulated annealing*), la **búsqueda tabú** (*tabu search*) y los **algoritmos genéticos** (*genetic algorithms*), están en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

*Diagrama: **Un movimiento 2-opt.** Seis paradas en el plano, con el depósito en la parada 1 (el cuadrado). A la izquierda, la ruta 1-2-5-4-3-6-1 mide 31,2 km y sus tramos 2-5 y 3-6 (rosa) se cruzan. El 2-opt los quita y reconecta con 2-3 y 5-6 (verde): para que la ruta siga siendo un solo ciclo, el tramo del medio, 5-4-3, se recorre al revés. A la derecha, la ruta 1-2-3-4-5-6-1 no tiene cruces y mide 24,5 km. El ahorro es la diferencia entre los dos tramos que salen y los dos que entran, 14,9 − 8,2 = 6,7 km, y se calcula sin volver a sumar la ruta entera.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html#14-diagrama-7))

**Aproximación.** Un **algoritmo de aproximación** (*approximation algorithm*) es rápido **y** trae una garantía demostrada: su solución cuesta a lo sumo un factor fijo por encima de la óptima. Para el agente viajero con distancias que cumplen la desigualdad triangular, recorrer el árbol generador mínimo del capítulo 10 da una ruta de a lo sumo el doble del óptimo, y el algoritmo de Nicos Christofides (1976) baja la garantía a 1,5 veces. Las demostraciones y los límites de lo que se puede aproximar están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

**Solucionadores.** Para muchos problemas, lo más eficaz es no programar el algoritmo, sino escribir el problema en el lenguaje de un **solucionador** (*solver*) y dejar que él busque. Por dentro son ramificación y poda con décadas de ingeniería: relajaciones lineales, cortes, propagación de restricciones y aprendizaje de conflictos. Ejemplos del mercado:

- **Programación entera mixta** (*mixed-integer programming*): HiGHS y SCIP, abiertos, y Gurobi y CPLEX, comerciales.
- **Satisfacibilidad booleana** (*Boolean satisfiability*, SAT): Kissat, CaDiCaL y MiniSat.
- **Programación con restricciones** (*constraint programming*) y rutas: Google OR-Tools, con un módulo específico para rutas de vehículos.
- **Agente viajero exacto**: Concorde, de David Applegate, Robert Bixby, Vašek Chvátal y William Cook.

Cómo se modela un problema para un solucionador y cómo funciona la ramificación y acotamiento con planos de corte está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

> **En la práctica.** **Las rutas del área de reparto.** Cada mañana, el área de reparto de la tienda arma la ruta de cada camión con los pedidos `pagado` del día. Primero usaron el vecino más cercano: rutas al instante, pero con tramos cruzados y vueltas absurdas. La ramificación y poda exacta respondía al momento con 12 paradas y con 25 no terminaba antes de que salieran los camiones. Se quedaron con lo que hace casi toda empresa de reparto: un solucionador de rutas con un límite de unos segundos, que entrega la mejor ruta hallada y una cota de cuánto podría faltar. Las rutas de ocho paradas o menos las resuelve el método exacto: ahí lo exponencial es gratis.

> **Un caso real.** **El chip de 85.900 puntos.** El agente viajero no es solo de camiones. A fines de los años ochenta, en los Laboratorios Bell, apareció una instancia de 85.900 «ciudades» que venía del diseño de chips **VLSI** (*very large scale integration*, integración a muy gran escala): el orden en que una máquina debía recorrer los puntos de un chip. Gerd Reinelt la incluyó como `pla85900` en TSPLIB, la colección de problemas de prueba del agente viajero. Durante quince años, las heurísticas encontraron recorridos cada vez más cortos sin que nadie supiera si alguno era el óptimo. En 2005 y 2006, el equipo de Concorde, con Keld Helsgaun, autor de LKH, entre otros, lo resolvió y **demostró** que el recorrido de 142.382.641 unidades es el más corto posible. Fue ramificación y poda, con una relajación lineal reforzada con planos de corte para acotar cada nodo. Con eso quedó resuelta toda la colección de desafíos de TSPLIB. Ser NP-difícil habla del peor caso, no de las instancias que aparecen en la práctica.

## La idea clave

Cuando no hay algoritmo rápido, se busca, pero con método. La búsqueda exhaustiva recorre un árbol de decisiones con $2^n$ hojas para los subconjuntos o $n!$ para las permutaciones, y es correcta porque no se salta nada. El backtracking recorre el mismo árbol y abandona una rama en cuanto la solución parcial viola una restricción. Si la restricción es hereditaria, no pierde ninguna solución: las ocho reinas pasan de 16,7 millones de tableros a 2.057 nodos. La ramificación y poda agrega una cota optimista y la mejor solución encontrada, y descarta toda rama cuya cota no pueda mejorarla. Su corrección depende de que la cota nunca sobrestime, y con ella la ruta de 26 km de Ciudad Ejemplo se demuestra óptima en 135 nodos. Nada de eso quita lo exponencial: el agente viajero es NP-difícil, y con veinte paradas la fuerza bruta tarda años. Entonces se elige: casos pequeños, Held-Karp, heurísticas, aproximación con garantía o un solucionador. Cuando no hay atajo, se explora con método: retroceder ante el primer choque y podar lo que no puede mejorar la mejor solución.

## Pruébate

### Pruébate

- **¿Cuántos nodos tiene el árbol de subconjuntos de 5 productos y cuántas hojas?**
  Respuesta: 2⁶ − 1 = 63 nodos y 2⁵ = 32 hojas, una por cada combo posible, el vacío incluido.
- **¿Por qué «el combo cuesta al menos 50 USD» no sirve para podar con backtracking?**
  Respuesta: Porque no es hereditaria: un combo parcial de 30 USD la viola, pero si se le agrega un producto puede cumplirla. Podarlo perdería soluciones.
- **En las 4 reinas, ¿por qué el backtracking retrocede dos niveles después del tablero (1, 4, 2)?**
  Respuesta: La fila 4 no tiene casilla libre: se quita la reina de la fila 3, cuyas columnas 3 y 4 también chocan. Se quita entonces la de la fila 2, que ya estaba en su última columna, y la primera reina pasa a la columna 2.
- **Con la cota de las avenidas más cortas, ¿cuánto vale la cota de la ruta parcial P–B y por qué?**
  Respuesta: 6 + m(B) + m(C) + m(M) + m(V) + m(D) + m(R) + m(E) = 6 + 2 + 2 + 2 + 2 + 2 + 2 + 3 = 21.
- **¿Qué pasa con la ramificación y poda si la cota sobrestima, por ejemplo si se usa la cota más 5 km?**
  Respuesta: Puede podar la rama donde está la óptima y devolver una ruta peor: el lema ya no vale y la demostración del teorema se cae.
- **¿Por qué una computadora mil veces más rápida no resuelve el agente viajero por fuerza bruta?**
  Respuesta: Porque el número de rutas, (n − 1)!/2, se multiplica por n con cada parada nueva: pasar de 20 a 22 paradas ya multiplica el trabajo por 20 · 21 = 420, y en ese salto se va casi toda la ganancia.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona el algoritmo X de Knuth con *dancing links*, y cómo se escribe el sudoku como un problema de cobertura exacta con 324 columnas?
   Pista: busca «Knuth Dancing Links exact cover sudoku».
2. ¿Qué es el problema de rutas de vehículos con ventanas de tiempo (VRPTW) y en qué se diferencia del agente viajero?
   Pista: busca «vehicle routing problem with time windows».
3. ¿Qué aprende un solucionador SAT cuando encuentra un conflicto, y qué es el aprendizaje de cláusulas (CDCL)?
   Pista: busca «conflict-driven clause learning».
4. ¿Qué es la búsqueda de Monte Carlo en árboles (MCTS) y cómo elige qué ramas de un árbol de juego explorar sin recorrerlo entero?
   Pista: busca «Monte Carlo tree search UCT».
5. ¿Qué es la búsqueda en haz (*beam search*) y por qué se usa cuando ni la ramificación y poda alcanza?
   Pista: busca «beam search heuristic search».

## Para saber más

### Para saber más

- [Solving Every Sudoku Puzzle](https://norvig.com/sudoku.html) · el ensayo de Peter Norvig sobre propagación de restricciones y búsqueda, en inglés
- [The Traveling Salesman Problem](https://www.math.uwaterloo.ca/tsp/) · el sitio de William Cook sobre el agente viajero, con Concorde y el récord de pla85900, en inglés
- [Dancing Links](https://arxiv.org/abs/cs/0011047) · el artículo de Donald Knuth (2000) sobre el algoritmo X, en inglés
- [Traveling Salesperson Problem (OR-Tools)](https://developers.google.com/optimization/routing/tsp) · cómo se resuelve una ruta con el solucionador de Google, en inglés
