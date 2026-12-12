---
titulo: "Búsqueda en cadenas"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Búsqueda en cadenas

*Buscar «acero» en las descripciones del catálogo parece trivial: comparar letra por letra en cada posición. Pero en el peor caso eso cuesta n × m comparaciones, y hay algoritmos que nunca retroceden en el texto o que saltan letras sin mirarlas. Este capítulo arma cuatro buscadores, demuestra por qué KMP es lineal y muestra qué usan la herramienta de búsqueda de la terminal y Python cuando escribes una búsqueda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: buscar una palabra en las descripciones del catálogo

Cada producto de la tienda tiene una descripción: «Cafetera modelo A de acero inoxidable para doce tazas», «Olla modelo E de acero con tapa de vidrio». El equipo del buscador quiere encontrar todos los productos cuya descripción contiene «acero». Es la misma operación que haces con Ctrl+F en un navegador, con `grep` (el programa de la terminal de Linux y macOS que muestra las líneas de un archivo que contienen un patrón) o con `"acero" in texto` en Python.

> **Imagínalo así.** Imagina que tienes una regla de cartón con una ventanita del ancho de la palabra «acero». La pones al principio de una línea de texto y comparas lo que se ve por la ventanita con la palabra. Si no coincide, corres la regla un lugar y vuelves a mirar. Así se hace a mano, y así lo hace el algoritmo más sencillo. La pregunta del capítulo es cuánto se puede correr la regla de una vez sin saltarse ninguna aparición, aprovechando lo que ya viste por la ventanita.

Con precisión: el **texto** (*text*) es una cadena $T[1..n]$ y el **patrón** (*pattern*) es una cadena $P[1..m]$, con $m \le n$, sobre un alfabeto $\Sigma$. Un **desplazamiento válido** (*valid shift*) es un $s$ con $0 \le s \le n - m$ tal que $T[s+1..s+m] = P[1..m]$: el patrón aparece en el texto empezando en la posición $s+1$. El **problema de la búsqueda de cadenas** (*string matching*) pide todos los desplazamientos válidos.

La medida de costo de este capítulo es el número de **comparaciones de caracteres**, el equivalente del contador de comparaciones del capítulo 1. Es lo que cuenta el laboratorio de la carrera y lo que domina el tiempo real cuando el texto es grande.

Una aclaración antes de seguir. El buscador de la tienda no recorre las descripciones de sus 200 productos cada vez que alguien escribe, y menos lo haría si el catálogo creciera a cientos de miles: arma antes un **índice invertido** (*inverted index*), una tabla hash del capítulo 5 que lleva cada palabra a la lista de productos que la contienen. Los algoritmos de este capítulo sirven cuando no hay índice o cuando lo que se busca no es una palabra entera: un trozo de palabra («inox»), un código dentro de un registro, una secuencia de ADN o una línea en un archivo de registro (*log*) de varios gigabytes.

## Fuerza bruta y su peor caso

El algoritmo de **fuerza bruta** (*naive* o *brute-force string matching*) es la regla de cartón: prueba cada desplazamiento $s = 0, 1, \dots, n-m$ y compara el patrón con el texto letra por letra, de izquierda a derecha, hasta la primera diferencia.

```
def fuerza_bruta(T, P):
    n, m = len(T), len(P)
    posiciones = []
    for s in range(n - m + 1):
        j = 0
        while j < m and T[s + j] == P[j]:
            j += 1
        if j == m:
            posiciones.append(s)
    return posiciones
```

Hay $n - m + 1$ desplazamientos y cada uno compara hasta $m$ letras: el tiempo es $O((n - m + 1)\,m)$. La cota se alcanza. Con el texto $T = \texttt{a}^{n}$ (mil letras a) y el patrón $P = \texttt{a}^{m-1}\texttt{b}$ (nueve a y una b), cada desplazamiento compara las nueve a, que coinciden, y falla en la b: $991 \times 10 = 9.910$ comparaciones para no encontrar nada. Si $m = n/2$, eso es $\Theta(n^2)$.

*Diagrama: **La fuerza bruta corre la ventana de a un lugar.** Arriba, el texto «olla de acero» y el patrón «acero» en cuatro desplazamientos: las casillas verdes coinciden, la roja es la primera diferencia y el resto ni se mira. Abajo, el peor caso: con un texto de solo letras a y el patrón «aaab», cada desplazamiento compara tres a que coinciden antes de fallar en la b, y al correrse un lugar vuelve a comparar dos de ellas. Esas comparaciones repetidas (en ámbar) son lo que KMP evita.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-diagrama-1))

En textos reales la fuerza bruta no es tan mala. En español, la primera letra del patrón coincide con la del texto pocas veces, así que la mayoría de los desplazamientos falla en la primera o segunda comparación y el costo se acerca a $n$. Lo que la condena es el peor caso, que aparece en datos con mucha repetición: secuencias de ADN, archivos binarios, columnas de ceros. Y el defecto de fondo es que **olvida**: después de comparar nueve a, corre la ventana un lugar y vuelve a compararlas, aunque ya sabe que están ahí.

## Rabin-Karp: el *hash* rodante y los falsos positivos

Michael Rabin y Richard Karp propusieron en 1987 una idea distinta: en lugar de comparar letra por letra, comparar **números**. Se convierte el patrón en un número, cada ventana del texto en otro, y solo cuando los números coinciden se comparan las letras.

Para verlo con dígitos, piensa en los códigos de producto de la tienda sin el prefijo `SKU-`. El texto es la lista de códigos de un pedido pegados uno tras otro, `0001700088000400006100017`, y el patrón es `00061`, la olla. Cada ventana de cinco dígitos es un número en base 10. Para que esos números no crezcan sin límite se toman **módulo** un número primo $q$; aquí $q = 13$:

$$
h(P) = 00061 \bmod 13 = 9.
$$

La gracia está en que el número de la ventana siguiente se obtiene del anterior en tiempo constante: se quita el dígito que sale por la izquierda, se corre todo un lugar y se agrega el que entra por la derecha. Es el **hash rodante** (*rolling hash*). Con base $d$ (10 para dígitos, 256 para bytes), si $t_s$ es el valor de la ventana que empieza en $s$:

$$
t_{s+1} = \Big( d\,\big(t_s - T[s+1]\, d^{m-1}\big) + T[s+m+1] \Big) \bmod q.
$$

El valor $d^{m-1} \bmod q$ se calcula una sola vez. Cada ventana cuesta entonces unas pocas operaciones aritméticas, sin importar $m$.

*Diagrama: **El hash rodante sobre los códigos de un pedido.** Arriba, el texto de 25 dígitos y la ventana de cinco que se desliza. Cada ventana tiene su valor módulo 13; el del patrón 00061 es 9. Hay cuatro ventanas con valor 9: tres son **falsos positivos** (17000, 00880 y 04000, en ámbar), que se descartan al comparar letra por letra, y una es la aparición verdadera (00061, en verde). Abajo, la cuenta para pasar de una ventana a la siguiente: quitar el dígito que sale, multiplicar por 10 y sumar el que entra, todo módulo 13.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-diagrama-2))

Dos ventanas con el mismo número no son necesariamente iguales: 17000, 00880 y 04000 también dan 9 módulo 13. Esos **falsos positivos** (*spurious hits*) obligan a verificar letra por letra cada coincidencia de números. Con $q = 13$ hay muchos; en la práctica $q$ es un primo grande, del orden de $2^{31}$ o mayor, y son rarísimos.

Rabin y Karp eligen $q$ **al azar**, y eso permite acotar la probabilidad de un falso positivo sin suponer nada sobre el texto.

**Proposición 13.1** (falsos positivos de Rabin-Karp). Sea $N \ge 2$ y sea $q$ un primo elegido al azar, con distribución uniforme, entre los primos menores o iguales que $N$. Si una ventana $W$ es distinta del patrón $P$, la probabilidad de que $W \equiv P \pmod q$ es a lo sumo $m \log_2 d \,/\, \pi(N)$, donde $\pi(N)$ es la cantidad de primos menores o iguales que $N$.

**Demostración · [Proposición 13.1](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#c13-rk).** Lee $W$ y $P$ como números en base $d$; los dos son menores que $d^m$. Que $W \equiv P \pmod q$ significa que $q$ divide a $x = |W - P|$, y $x$ es un entero entre 1 y $d^m$ porque $W \ne P$. Todo primo es al menos 2, así que un entero $x$ con $k$ factores primos distintos cumple $x \ge 2^k$; como $x < d^m$, tiene $k < m \log_2 d$ factores primos distintos. De los $\pi(N)$ primos posibles para $q$, a lo sumo $m \log_2 d$ dividen a $x$, y la probabilidad de elegir uno de ellos es a lo sumo $m \log_2 d / \pi(N)$.

∎

Por el teorema de los números primos, $\pi(N) \approx N / \ln N$, así que con $N$ grande la probabilidad es minúscula. El tiempo esperado de Rabin-Karp es $O(n + m)$ más el costo de verificar las apariciones verdaderas. El peor caso sigue siendo $O(nm)$: si el patrón aparece en todas las posiciones (buscar `aaa` en `aaaa…`), hay que verificar todas.

La fuerza de Rabin-Karp no está en buscar un patrón, sino **muchos a la vez**: si se buscan mil palabras prohibidas del mismo largo, se guardan sus mil valores en una tabla hash y cada ventana del texto se consulta en tiempo constante esperado. La misma idea detecta plagio: se calculan los valores de todas las ventanas de, digamos, 50 caracteres de dos documentos y se buscan los que coinciden.

## Knuth-Morris-Pratt: la función de prefijos para no retroceder nunca

Volvamos al defecto de la fuerza bruta: olvida lo que comparó. Si el patrón es `ababaca` y en el texto ya coincidieron `ababa`, cinco letras, y la sexta falla, ¿cuánto se puede correr la ventana? La fuerza bruta corre un lugar y empieza de cero. Pero las cinco letras del texto que acabamos de ver son conocidas: son `ababa`. Correr un lugar pondría `a` del patrón frente a `b` del texto, que falla seguro. Correr dos pone `aba` del patrón frente a `aba` del texto: esas tres letras ya coinciden, y se puede seguir comparando desde la cuarta **sin volver a mirar el texto**.

Esa cuenta solo depende del patrón, así que se puede hacer antes de mirar el texto. Donald Knuth, Vaughan Pratt y, por su cuenta, James Morris la publicaron juntos en 1977. El algoritmo **KMP** (*Knuth-Morris-Pratt*) guarda, para cada prefijo del patrón, cuánto de él se puede reusar.

**Definición 13.2** (borde y función de prefijos). Un **borde** (*border*) de una cadena $x$ es una cadena que es a la vez prefijo propio y sufijo propio de $x$ (propio: distinto de $x$). La **función de prefijos** (*prefix function*, también llamada función de fallo) del patrón es

$$
\pi(q) = \text{largo del borde más largo de } P[1..q], \qquad 1 \le q \le m.
$$

Para `ababaca`:

| $q$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $P[1..q]$ | a | ab | aba | abab | ababa | ababac | ababaca |
| $\pi(q)$ | 0 | 0 | 1 | 2 | 3 | 0 | 1 |

El 3 de la columna 5 es la cuenta de arriba: `ababa` tiene el borde `aba`, de largo 3. Si coincidieron 5 letras y la sexta falla, el patrón se corre hasta que su prefijo de largo $\pi(5) = 3$ quede bajo las últimas tres letras vistas, y se sigue comparando $P[4]$ con la misma letra del texto que falló.

*Diagrama: **KMP reusa el borde.** Arriba, el texto ababababaca y el patrón ababaca: coinciden cinco letras (verde y morado) y la sexta falla (rojo), c contra b. El prefijo que coincidió, ababa, tiene el borde aba, que es a la vez su comienzo y su final (subrayado morado). En el medio, el patrón corrido 5 − π(5) = 2 lugares: su prefijo aba queda bajo el aba que ya se vio, y la comparación sigue en la misma letra 6 del texto contra P[4]. El puntero del texto (la flecha azul) nunca vuelve atrás. Abajo, la tabla de la función de prefijos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-diagrama-3))

El algoritmo mantiene $q$, el número de letras del patrón que coinciden con las últimas letras leídas del texto:

```
def kmp(T, P):
    pi = funcion_de_prefijos(P)        # pi[q-1] = largo del borde más largo de P[:q]
    q, posiciones = 0, []
    for i, letra in enumerate(T):
        while True:                    # una comparación por vuelta
            if P[q] == letra:
                q += 1
                break
            if q == 0:
                break
            q = pi[q - 1]              # usar el borde: correr el patrón sin retroceder en T
        if q == len(P):
            posiciones.append(i - len(P) + 1)
            q = pi[q - 1]              # seguir buscando apariciones que se solapan
    return posiciones
```

La función de prefijos se calcula con el mismo algoritmo, haciendo que el patrón se busque a sí mismo:

```
def funcion_de_prefijos(P):
    pi, k = [0] * len(P), 0
    for q in range(1, len(P)):
        while k > 0 and P[k] != P[q]:
            k = pi[k - 1]
        if P[k] == P[q]:
            k += 1
        pi[q] = k
    return pi
```

La corrección descansa en un lema: los bordes de una cadena se obtienen iterando $\pi$. Escribe $\pi^{(1)}(q) = \pi(q)$, $\pi^{(2)}(q) = \pi(\pi(q))$, y así hasta llegar a 0.

**Lema 13.3** (los bordes son las iteraciones de π). Los largos de todos los bordes de $P[1..q]$ son exactamente $\pi(q), \pi^{(2)}(q), \pi^{(3)}(q), \dots$ hasta llegar a 0.

**Demostración · [Lema 13.3](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#c13-iterar).** Primero, cada iteración es un borde. Un borde de un borde de $x$ es un borde de $x$: si $u$ es prefijo y sufijo de $v$, y $v$ es prefijo y sufijo de $x$, entonces $u$ es prefijo de $x$ (prefijo de un prefijo) y sufijo de $x$ (sufijo de un sufijo). Por inducción, $\pi^{(k)}(q)$ es el largo de un borde de $P[1..q]$.

Ahora, no se salta ninguno. Supón que $P[1..q]$ tiene un borde de largo $\ell$ que no está en la lista. La lista es estrictamente decreciente y empieza en $\pi(q)$, el mayor borde, así que $\ell < \pi(q)$ y hay un $k$ con $\pi^{(k+1)}(q) < \ell < \pi^{(k)}(q)$. Llama $r = \pi^{(k)}(q)$. Las cadenas $P[1..\ell]$ y $P[1..r]$ son las dos sufijos de $P[1..q]$, y la primera es más corta, así que $P[1..\ell]$ es sufijo de $P[1..r]$; también es prefijo de $P[1..r]$. Entonces es un borde de $P[1..r]$ más largo que $\pi(r) = \pi^{(k+1)}(q)$, lo que contradice la definición de $\pi(r)$.

∎

Con el lema, el ciclo interno de KMP prueba, del más largo al más corto, todos los bordes de lo que coincidía, y se queda con el más largo que se puede extender con la letra nueva. Así mantiene la invariante: **después de leer $T[i]$, $q$ es el largo del prefijo más largo de $P$ que es sufijo de $T[1..i]$**. Cuando $q = m$, hay una aparición. Lo sorprendente es el tiempo.

**Teorema 13.4** (KMP es lineal). La búsqueda de KMP hace a lo sumo $2n$ comparaciones de caracteres, y el cálculo de la función de prefijos cuesta $O(m)$. El tiempo total es $\Theta(n + m)$.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#c13-kmp).** **Idea:** $q$ funciona como una alcancía. Sube a lo sumo 1 por letra del texto, y cada comparación fallida con $q > 0$ lo baja al menos en 1; no puede bajar más de lo que subió.

Cada vuelta del ciclo interno hace una comparación, que termina de una de tres maneras. (a) Coincide: $q$ sube en 1 y se pasa a la letra siguiente. (b) Falla con $q = 0$: se pasa a la letra siguiente. (c) Falla con $q > 0$: $q$ pasa a $\pi(q) < q$, así que baja al menos en 1, y se vuelve a comparar la misma letra. Las vueltas de tipo (a) y (b) terminan el trabajo con una letra, así que hay exactamente $n$ de ellas. Las de tipo (c) bajan $q$; como $q$ empieza en 0, nunca es negativo y solo sube en las de tipo (a), que son a lo sumo $n$, la suma de sus bajadas no supera $n$, y hay a lo sumo $n$ vueltas de tipo (c). En total, a lo sumo $2n$ comparaciones. El mismo argumento, con $k$ en lugar de $q$ y las $m - 1$ letras del patrón, da $O(m)$ para la función de prefijos.

∎

Es un **análisis amortizado** (*amortized analysis*), el mismo tipo de argumento que el del arreglo dinámico del capítulo 4: una vuelta del `while` puede ser cara, pero en total no pueden ser más que las letras leídas. El análisis amortizado a fondo está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html). En el peor caso de la fuerza bruta, el texto de mil a y el patrón `aaaaaaaaab`, KMP hace 1.991 comparaciones contra 9.910.

KMP tiene una consecuencia práctica que vale tanto como su velocidad: **no retrocede nunca en el texto**. Lee cada letra una vez, en orden, y no necesita guardar las anteriores. Por eso sirve para buscar en un flujo que llega por la red o en un archivo que no cabe en memoria. Visto desde la teoría, KMP construye un **autómata finito** (*finite automaton*), una máquina con un número fijo de estados que lee una letra a la vez y cambia de estado según la letra, que reconoce el patrón; los autómatas y las expresiones regulares están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

> **Laboratorio interactivo: KMP paso a paso: escribe un patrón, mira su función de prefijos y mira el texto avanzar sin retroceder**
>
> Empieza con el patrón ababaca y pulsa «Un paso»: la casilla azul del texto solo se mueve a la derecha, y cuando hay una diferencia, el patrón salta usando la tabla π de arriba. Activa «Comparar con fuerza bruta» para ver las dos cuentas lado a lado. Prueba el patrón aaab con el texto «Peor caso»: ¿cuántas comparaciones hace cada uno?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-lab-1

## Boyer-Moore: comparar de derecha a izquierda y saltar

KMP lee todas las letras del texto. Robert Boyer y J Strother Moore publicaron en 1977 un algoritmo que, en textos comunes, **no lee la mayoría**. Tiene dos ideas.

La primera es comparar el patrón contra la ventana **de derecha a izquierda**. Si buscas «acero» y la letra del texto bajo la última letra del patrón es una «z», que no aparece en «acero», ninguna alineación que ponga esa z dentro de la ventana puede funcionar: el patrón se corre entero más allá de ella, cinco lugares, después de una sola comparación.

> **Imagínalo así.** Buscas en un estante de libros ordenados al azar uno cuyo título termina en «-ción» y tiene cinco letras más. Si miras el título de un libro y la última letra es una z, no hace falta leer el resto: ningún libro que empiece en las cinco posiciones anteriores puede servir en ese lugar. Mirar el final primero te deja descartar de un vistazo.

La segunda idea son dos reglas para decidir cuánto correr el patrón cuando hay una diferencia; se aplica la que corre más.

- La **regla del mal carácter** (*bad character rule*): la letra del texto que no coincidió, $c$, se alinea con la aparición de $c$ más a la derecha en el patrón (a la izquierda de la posición que falló). Si $c$ no está en el patrón, el patrón pasa entero por encima de ella.
- La **regla del buen sufijo** (*good suffix rule*): las letras que sí coincidieron, un sufijo $u$ del patrón, se alinean con otra aparición de $u$ en el patrón, o con el prefijo más largo del patrón que sea sufijo de $u$. Es una idea emparentada con los bordes de KMP, vista desde la derecha.

Las dos tablas se calculan con el patrón, en tiempo $O(m + |\Sigma|)$.

*Diagrama: **Los saltos de Boyer-Moore, en la versión de Horspool.** Se busca acero en «cafetera de acero». En cada fila se compara primero la letra del texto que queda bajo la o final del patrón. Con s = 0 es una t, que no está en acero: el patrón salta 5 lugares sin mirar nada más. Con s = 5 es una d: salta otros 5. Con s = 10 es una e, que en acero está a 2 lugares del final: salta 2 para alinearlas. Con s = 12 coinciden las cinco letras, comparadas de derecha a izquierda. Son 8 comparaciones en un texto de 17 letras; las letras grises nunca se miran. Abajo, la tabla del mal carácter de acero.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-diagrama-4))

El rendimiento depende del texto. En el peor caso, el Boyer-Moore original es $O(nm)$ cuando hay muchas apariciones; con la **regla de Galil** (1979), que recuerda qué parte ya coincidió después de una aparición completa, pasa a $O(n + m)$. En textos naturales con un alfabeto grande, el caso típico es **sublineal**: cerca de $n/m$ comparaciones, porque casi todos los saltos son de $m$ lugares. Cuanto más largo el patrón, más rápido. En la descripción de 159 letras del laboratorio, buscar «cafetera» cuesta 171 comparaciones con fuerza bruta, 164 con KMP y 45 con Boyer-Moore.

Nigel Horspool propuso en 1980 una simplificación que se usa mucho: quedarse solo con la regla del mal carácter, y aplicarla siempre con la letra del texto que está bajo la **última** posición del patrón, coincida o no. Es más corta de programar y, en textos naturales, casi igual de rápida:

```
def horspool(T, P):
    n, m = len(T), len(P)
    salto = {letra: m - 1 - i for i, letra in enumerate(P[:-1])}   # tabla del mal carácter
    s, posiciones = 0, []
    while s <= n - m:
        j = m - 1
        while j >= 0 and T[s + j] == P[j]:
            j -= 1
        if j < 0:
            posiciones.append(s)
        s += salto.get(T[s + m - 1], m)    # si la letra no está en el patrón, salta m
    return posiciones
```

Ninguno de los cuatro algoritmos gana siempre:

| Algoritmo | Preproceso | Peor caso | Caso típico | Lo que lo distingue |
|---|---|---|---|---|
| Fuerza bruta | nada | $O(nm)$ | cerca de $n$ | simple, sin memoria extra |
| Rabin-Karp | $O(m)$ | $O(nm)$ | $O(n+m)$ esperado | muchos patrones a la vez |
| KMP | $O(m)$ | $O(n+m)$ | $O(n+m)$ | nunca retrocede en el texto |
| Boyer-Moore (con Galil) | $O(m+\lvert\Sigma\rvert)$ | $O(n+m)$ | cerca de $n/m$ | salta letras sin leerlas |

> **Laboratorio interactivo: Carrera de buscadores: fuerza bruta, KMP y Boyer-Moore sobre el mismo texto, con el contador de comparaciones**
>
> Elige un texto y escribe un patrón; pulsa «Correr» y mira las tres barras avanzar, con las letras que cada uno mira marcadas en el texto. Empieza con «Descripciones del catálogo» y el patrón acero; después prueba «Peor caso» con aaaaab, y «ADN» con un patrón de 3 y de 12 letras. ¿Cuándo gana KMP y cuándo Boyer-Moore? ¿Qué pasa con Boyer-Moore cuando el patrón se alarga?
>
> Cada franja es el texto completo: se marca cada letra que el algoritmo compara (más oscura si la compara varias veces). Las tres avanzan una comparación por cuadro.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-lab-2

### Práctica (en la terminal): Tres buscadores contra `str.find` en el catálogo de la tienda

Vas a generar un texto de un millón de caracteres con descripciones de productos, contar las comparaciones de fuerza bruta, KMP y Horspool, y medir el tiempo contra el `find` de Python. Entra a la carpeta del curso y activa el entorno (si no la tienes, estos comandos la crean, como en el [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html)):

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

1. Guarda este programa como `buscadores.py`:

```
"""Fuerza bruta, KMP y Horspool con contador de comparaciones, contra str.find."""
import random
import time

def fuerza_bruta(T, P):
    comps, pos = 0, []
    for s in range(len(T) - len(P) + 1):
        j = 0
        while j < len(P):
            comps += 1
            if T[s + j] != P[j]:
                break
            j += 1
        if j == len(P):
            pos.append(s)
    return pos, comps

def kmp(T, P):
    pi, k = [0] * len(P), 0
    for q in range(1, len(P)):
        while k > 0 and P[k] != P[q]:
            k = pi[k - 1]
        if P[k] == P[q]:
            k += 1
        pi[q] = k
    q, comps, pos = 0, 0, []
    for i, letra in enumerate(T):
        while True:
            comps += 1
            if P[q] == letra:
                q += 1
                break
            if q == 0:
                break
            q = pi[q - 1]
        if q == len(P):
            pos.append(i - len(P) + 1)
            q = pi[q - 1]
    return pos, comps

def horspool(T, P):
    m = len(P)
    salto = {c: m - 1 - i for i, c in enumerate(P[:-1])}
    s, comps, pos = 0, 0, []
    while s <= len(T) - m:
        j = m - 1
        while j >= 0:
            comps += 1
            if T[s + j] != P[j]:
                break
            j -= 1
        if j < 0:
            pos.append(s)
        s += salto.get(T[s + m - 1], m)
    return pos, comps

random.seed(7)
productos = ["cafetera", "olla", "parlante", "reloj de pared", "bloques", "lampara", "cuaderno"]
materiales = ["de acero inoxidable", "de aluminio", "de madera", "de vidrio templado", "de plastico reciclado"]
lineas = [f"{random.choice(productos)} modelo {random.choice('ABCDE')} {random.choice(materiales)}; "
          for _ in range(30000)]
catalogo = "".join(lineas)[:1_000_000]

casos = [("catalogo", catalogo, "inoxidable"), ("catalogo", catalogo, "vidrio"),
         ("peor caso", "a" * 200_000, "a" * 19 + "b"),
         ("peor para Horspool", "a" * 200_000, "b" + "a" * 19)]
for nombre, T, P in casos:
    print(f"\n{nombre}: n = {len(T):,}  patron = {P!r} (m = {len(P)})")
    for f in (fuerza_bruta, kmp, horspool):
        t0 = time.perf_counter()
        pos, comps = f(T, P)
        dt = time.perf_counter() - t0
        print(f"  {f.__name__:12} {len(pos):6} apariciones  {comps:>11,} comparaciones  {comps / len(T):5.2f} por letra  {dt:6.3f} s")
    t0 = time.perf_counter()
    cuenta = T.count(P)
    print(f"  {'str.count':12} {cuenta:6} apariciones  {'':>11}                          {time.perf_counter() - t0:6.3f} s")
```

2. Córrelo (tarda unos segundos):

```
# Windows
python buscadores.py

# macOS y Linux
python3 buscadores.py
```

**Qué observar:** en el catálogo, la fuerza bruta hace poco más de una comparación por letra, KMP algo parecido, y Horspool, con «inoxidable», menos de 0,2 por letra: salta casi diez letras cada vez. Con «vidrio», que es más corto, salta menos. En los peores casos todo cambia. Con `aaa…ab`, la fuerza bruta hace 20 comparaciones por letra, KMP 2 y Horspool 1. Con el patrón al revés, `baaa…a`, Horspool hace 20 por letra y los otros dos, 1: le falta la regla del buen sufijo, que es la que le da a Boyer-Moore su tiempo lineal garantizado. `str.count` es decenas o cientos de veces más rápido que los tres: está escrito en C y usa una mezcla de Boyer-Moore y Horspool (y, desde Python 3.10, el algoritmo de dos vías para patrones largos). Los tiempos dependen de tu computadora; las comparaciones, no.

## Lo que usan `grep` y los editores

Mike Haertel, el autor original de GNU `grep` (la versión de `grep` del proyecto GNU, la que traen casi todas las distribuciones de Linux), explicó en 2010 por qué su programa era tan rápido en un mensaje que se volvió famoso: «GNU grep es rápido porque **evita mirar cada byte** de la entrada». Usa Boyer-Moore, con el ciclo interno desenrollado de modo que en promedio ejecuta menos de tres instrucciones de máquina por cada byte que sí mira. Y hace algo más: no parte el archivo en líneas antes de buscar, porque encontrar los saltos de línea obligaría a mirar cada byte. Busca en un bloque grande y, solo cuando encuentra el patrón, retrocede y avanza para encontrar la línea que lo contiene.

Otras herramientas del mercado, como ejemplos:

- La función `strstr` de la biblioteca de C de GNU (glibc) y, para patrones largos (desde Python 3.10), el `find` de CPython (el intérprete de referencia de Python, escrito en C) usan el **algoritmo de dos vías** (*Two-Way*) de Maxime Crochemore y Dominique Perrin (1991), que combina ideas de KMP y Boyer-Moore: tiempo lineal en el peor caso y memoria constante.
- El buscador de VS Code recorre los archivos del proyecto con `ripgrep`, que busca primero el byte más raro del patrón con instrucciones vectoriales del procesador (**SIMD**, *single instruction, multiple data*: una sola instrucción que compara 16 o 32 bytes a la vez) y solo entonces verifica el resto.
- Cuando se buscan **muchos patrones a la vez**, como en un antivirus o en un filtro de palabras, se usa el **autómata de Aho-Corasick** (1975), que generaliza KMP a un conjunto de patrones. Ese y los **arreglos de sufijos** (*suffix arrays*), que indexan un texto para buscar cualquier patrón en tiempo proporcional a $m$, están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).
- Cuando lo que se busca es una **expresión regular** (*regular expression*), un patrón con comodines y alternativas como `grep -E "olla|cafetera"` («olla» o «cafetera»), el programa la convierte en un autómata finito. Cómo y por qué funciona eso está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html).

*Diagrama: **Comparaciones por letra del texto en tres situaciones.** Barras de las comparaciones que hace cada algoritmo, divididas por el largo del texto. A la izquierda, el peor caso de la fuerza bruta (mil letras a y el patrón aaaaaaaaab): la fuerza bruta hace casi 10 por letra, KMP 2 y Boyer-Moore menos de 1. En el centro, el texto de solo a con el patrón aaaa: todas las posiciones son apariciones y Boyer-Moore pierde su ventaja. A la derecha, una descripción del catálogo con el patrón cafetera: la fuerza bruta y KMP rondan 1 y Boyer-Moore baja a 0,3.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html#13-diagrama-5))

> **En la práctica.** **El buscador de la tienda.** El equipo del buscador probó los tres algoritmos sobre las descripciones del catálogo antes de decidir. Para la búsqueda de todos los días se quedaron con el índice invertido, que responde sin recorrer nada. Pero les quedaron dos usos para lo de este capítulo. El primero es la búsqueda «contiene» del panel interno, donde el personal pega un trozo de código o de texto: ahí basta el `find` del lenguaje, que ya trae una versión de Boyer-Moore. El segundo es el filtro de palabras prohibidas de las reseñas, cientos de patrones contra cada reseña nueva: ahí la herramienta correcta es un autómata de Aho-Corasick o un Rabin-Karp con una tabla hash de valores, no cientos de búsquedas sueltas.

## La idea clave

Buscar un patrón de $m$ letras en un texto de $n$ con fuerza bruta cuesta $O(nm)$ en el peor caso, porque cada vez que la ventana se corre olvida lo que ya comparó. Rabin-Karp compara números en lugar de letras con un hash rodante y verifica solo las coincidencias; con un primo al azar los falsos positivos son raros, y brilla buscando muchos patrones. KMP precalcula la función de prefijos, los bordes de cada prefijo del patrón, y con ella nunca retrocede en el texto: a lo sumo $2n$ comparaciones, demostrado con un argumento amortizado. Boyer-Moore compara de derecha a izquierda y salta con las reglas del mal carácter y del buen sufijo; en texto natural lee una fracción de las letras, y por eso lo usa `grep`. Lo que ya se comparó dice dónde no puede estar el patrón: aprovecharlo es la diferencia entre O(nm) y O(n + m).

## Pruébate

### Pruébate

- **¿Cuántas comparaciones hace la fuerza bruta con el texto de 20 letras a y el patrón aab?**
  Respuesta: 18 desplazamientos, y en cada uno compara a, a y falla en la b: 54 comparaciones, sin ninguna aparición.
- **Calcula la función de prefijos de «abcabd».**
  Respuesta: 0, 0, 0, 1, 2, 0. El prefijo abcab tiene el borde ab; abcabd no tiene ningún borde, porque ningún prefijo termina en d.
- **¿Por qué Rabin-Karp necesita comparar letra por letra cuando los valores coinciden?**
  Respuesta: Porque dos ventanas distintas pueden tener el mismo valor módulo q (un falso positivo), como 17000 y 00061 módulo 13.
- **¿Por qué KMP sirve para buscar en un flujo de datos que llega por la red y Boyer-Moore no tanto?**
  Respuesta: Porque KMP lee el texto una sola vez, de izquierda a derecha, sin volver atrás, y no necesita guardar letras pasadas. Boyer-Moore compara cada ventana de derecha a izquierda, así que necesita tener a mano las m letras de la ventana y saltar hacia adelante.
- **Con Horspool y el patrón «acero», ¿cuánto salta el patrón si bajo su última letra queda una c? ¿Y una x?**
  Respuesta: La c está en la posición 2 de acero, a 3 lugares del final: salta 3. La x no está en el patrón: salta 5, el largo completo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función Z de una cadena y cómo resuelve la búsqueda de patrones con la misma idea de los bordes?
   Pista: busca «Z-algorithm string matching Gusfield».
2. ¿Qué es el algoritmo de Sunday (*Quick Search*) y en qué se diferencia de Horspool al elegir la letra que decide el salto?
   Pista: busca «Sunday 1990 quick search algorithm».
3. ¿Cómo funciona el algoritmo de dos vías de Crochemore y Perrin, y qué es la «factorización crítica» del patrón?
   Pista: busca «two-way string matching critical factorization».
4. ¿Qué es el *content-defined chunking* y cómo usa rsync una huella rodante para decidir dónde cortar un archivo en bloques?
   Pista: busca «Rabin fingerprint content-defined chunking rsync».
5. ¿Cómo busca BLAST secuencias parecidas de ADN en bases de datos enormes, si no puede usar la distancia de edición contra cada secuencia?
   Pista: busca «BLAST seed and extend heuristic».

## Para saber más

### Para saber más

- [why GNU grep is fast](https://lists.freebsd.org/pipermail/freebsd-current/2010-August/019310.html) · el mensaje de Mike Haertel (2010) sobre Boyer-Moore en grep, en inglés
- [String searching (Boyer y Moore)](https://www.cs.utexas.edu/~moore/best-ideas/string-searching/) · J Strother Moore explica su algoritmo con un ejemplo animado, en inglés
- [Notas del algoritmo de dos vías en CPython](https://github.com/python/cpython/blob/main/Objects/stringlib/stringlib_find_two_way_notes.txt) · cómo busca subcadenas el find de Python, en inglés
- [ripgrep is faster than {grep, ag, git grep, ucg, pt, sift}](https://blog.burntsushi.net/ripgrep/) · el autor de ripgrep explica sus trucos de búsqueda literal, en inglés
