---
titulo: "Tablas hash"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/algoritmos/05-tablas-hash.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tablas hash

*Cada vez que alguien abre la ficha de un producto, la tienda tiene que encontrarlo por su código de producto. La búsqueda binaria lo hace en 8 comparaciones; una tabla hash, en una o dos, sin importar si el catálogo tiene 200 productos o veinte millones. Este capítulo explica el truco, convertir la llave en una dirección, y demuestra cuánto cuesta cuando dos llaves quieren la misma: con el factor de carga como única perilla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/05-tablas-hash.html.

El material de Computación está en proceso de curado: puede tener errores.

## El diccionario: insertar, buscar y borrar por llave

El capítulo 1 buscó productos en el catálogo de Tienda Ejemplo, ordenado por SKU (*stock keeping unit*, el código único de cada producto), con la búsqueda binaria: 8 comparaciones como máximo para 200 productos. Es muy poco, pero el servidor hace esa búsqueda miles de veces por segundo, y no solo con productos: clientes por correo, pedidos por número, sesiones por identificador, carritos por cliente. Todas son la misma operación, **dame el dato asociado a esta llave**, y todas se pueden hacer en tiempo constante.

El tipo abstracto se llama **diccionario** (*dictionary*), también **mapa** (*map*) o arreglo asociativo (*associative array*), porque se indexa con la llave como un arreglo con su posición. Guarda pares (llave, valor), sin llaves repetidas, y ofrece tres operaciones:

- `insertar(k, v)`: asocia el valor $v$ a la llave $k$ (si $k$ ya estaba, reemplaza su valor);
- `buscar(k)`: devuelve el valor asociado a $k$, o dice que no está;
- `borrar(k)`: quita la llave y su valor.

A diferencia del árbol de búsqueda del capítulo 6, el diccionario no promete nada sobre el **orden**: no sabe cuál es la llave siguiente ni puede recorrerlas de menor a mayor. A cambio, es más rápido.

Hay un caso en que el diccionario es trivial. Los SKU de la tienda van de `SKU-00001` a `SKU-00200`: si se guarda cada producto en la posición de su número en un arreglo de 201 casillas, buscar `SKU-00017` es leer la casilla 17. Es una **tabla de acceso directo** (*direct-address table*), y hace todo en $O(1)$. Su problema es el tamaño: necesita una casilla por cada llave **posible**, no por cada llave usada. Los correos de los clientes son cadenas de hasta 254 caracteres; el conjunto de todas las cadenas posibles, el **universo** (*universe*) $U$ de las llaves, es astronómico, y la tienda tiene unos pocos miles de clientes.

> **Imagínalo así.** En un guardarropa de teatro no te piden el abrigo por tu nombre ni buscan entre todos los abrigos: te dan una ficha con un número y el abrigo va al gancho de ese número. Una tabla hash hace lo mismo, pero calcula el número a partir de la llave, sin ficha: con tu nombre se obtiene siempre el mismo gancho. Como hay muchos más nombres que ganchos, a veces dos personas reciben el mismo, y hay que decidir qué hacer entonces.

Una **tabla hash** (*hash table*), o tabla de dispersión, usa un arreglo de solo $m$ casillas, llamadas **cubetas** (*buckets*), con $m$ del orden de la cantidad de llaves guardadas, y una **función hash** (*hash function*)

$$
h : U \to \{0, 1, \dots, m - 1\}
$$

que convierte cada llave en una cubeta. La llave $k$ se guarda en la cubeta $h(k)$, y para buscarla se calcula $h(k)$ y se mira ahí. Como $|U|$ es mucho mayor que $m$, el principio del palomar (*pigeonhole principle*: si hay más palomas que nidos, algún nido recibe dos) del capítulo 3 de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html) garantiza que habrá llaves distintas con la misma cubeta: una **colisión** (*collision*).

*Diagrama: **De la tabla de acceso directo a la tabla hash.** A la izquierda, el universo de llaves posibles, enorme, con unas pocas llaves usadas (puntos azules). En el medio, la tabla de acceso directo: una casilla por cada llave posible, casi todas vacías. A la derecha, la tabla hash: solo m cubetas, y la función h lleva cada llave usada a una de ellas. Dos llaves que caen en la misma cubeta (flechas naranjas) son una colisión.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-1))

## Funciones hash: división, multiplicación y hash de cadenas

Una buena función hash tiene tres cualidades: es **determinista** (la misma llave da siempre la misma cubeta, o no se la podría encontrar), es **rápida** (se calcula en cada operación) y **reparte** las llaves de manera pareja. La tercera se formaliza con un supuesto que usan todos los análisis del capítulo:

**Definición 5.1** (hashing uniforme simple). Se supone **hashing uniforme simple** (*simple uniform hashing*) cuando cada llave cae en cada una de las $m$ cubetas con probabilidad $1/m$, independientemente de dónde cayeron las demás.

Ninguna función fija cumple esto para todos los conjuntos de llaves: para cualquier $h$, un adversario puede elegir $n$ llaves que caigan todas en la misma cubeta. El supuesto describe llaves que no conspiran contra la función. Para llaves numéricas hay dos métodos clásicos.

**El método de la división.** $h(k) = k \bmod m$. Es una sola operación, pero $m$ importa. Si $m = 2^p$, el resto es simplemente los $p$ bits más bajos de $k$, y la función ignora todo lo demás. En la tienda, con $m = 16$, los SKU 40, 72, 88 y 136 caen los cuatro en la cubeta 8, porque los cuatro son múltiplos de 8 que no son múltiplos de 16. La recomendación clásica es un $m$ **primo** que no esté cerca de una potencia de 2: con $m = 13$, esos cuatro SKU van a las cubetas 1, 7, 10 y 6.

**El método de la multiplicación.** Se elige una constante $0 < A < 1$ y

$$
h(k) = \big\lfloor m \cdot \operatorname{frac}(kA) \big\rfloor,
$$

donde $\operatorname{frac}(x) = x - \lfloor x \rfloor$ es la parte fraccionaria. Aquí $m$ puede ser una potencia de 2, lo que permite calcularla con una multiplicación entera y un corrimiento de bits. Donald Knuth sugiere $A = (\sqrt{5} - 1)/2 \approx 0{,}6180$, el inverso de la razón áurea, que reparte especialmente bien las llaves consecutivas; con esa constante se le llama **hashing de Fibonacci** (*Fibonacci hashing*).

**Cadenas.** La mayoría de las llaves reales son texto. Una idea ingenua es sumar los códigos de sus caracteres, pero entonces «amor» y «roma», y cualquier par de anagramas, chocan siempre. Lo habitual es tratar la cadena $s_0 s_1 \cdots s_{L-1}$ como un número en una base $b$:

$$
h(s) = \left( \sum_{i=0}^{L-1} s_i \, b^{\,L-1-i} \right) \bmod m,
$$

que se calcula sin números enormes con la regla de Horner (*Horner's rule*: evaluar el polinomio de adentro hacia afuera, multiplicando por $b$ y sumando un coeficiente por vez): `v = (v * b + ord(c)) % m` para cada carácter. Java usa esta fórmula con $b = 31$ en `String.hashCode`, con aritmética de 32 bits. Las bibliotecas modernas usan funciones diseñadas para mezclar mejor y más rápido, todas no criptográficas: FNV (por sus autores, Fowler, Noll y Vo), MurmurHash, xxHash y, cuando hay riesgo de ataques, **SipHash**, que lleva una clave secreta (se verá en la última sección).

*Diagrama: **La misma función con dos tamaños de tabla.** Ocho SKU de la muestra del catálogo y su cubeta con el método de la división. Con m = 16 (izquierda), cuatro de los ocho caen en la cubeta 8: 40, 72, 88 y 136 terminan igual en binario (…1000), y la división por una potencia de 2 solo mira esos bits. Con m = 13 (derecha), primo, se reparten en siete cubetas distintas, con una sola colisión (136 y 175 en la 6). Abajo, el método de la multiplicación con A ≈ 0,618 y m = 16: aunque m sea potencia de 2, mezcla todos los dígitos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-2))

Ojo: una función hash para tablas **no** es una función hash criptográfica como SHA-256 (*Secure Hash Algorithm*, con salida de 256 bits), la que protege contraseñas y firmas digitales. Las segundas están diseñadas para que nadie pueda encontrar dos entradas con la misma salida, y son mucho más lentas; las primeras solo necesitan repartir bien. Las criptográficas están en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

## Colisiones inevitables: la paradoja del cumpleaños (la probabilidad está en Matemáticas discretas)

¿Basta una tabla mucho más grande que la cantidad de llaves para evitar colisiones? No. Es la **paradoja del cumpleaños** (*birthday paradox*): en un grupo de 23 personas, la probabilidad de que dos cumplan años el mismo día ya pasa del 50 %, aunque el año tenga 365 días. El capítulo 14 de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html) demuestra que, si se reparten $n$ llaves al azar en $m$ cubetas,

$$
P(\text{ninguna colisión}) = \prod_{i=0}^{n-1}\left(1 - \frac{i}{m}\right) \le e^{-n(n-1)/(2m)},
$$

y que el número esperado de pares que chocan es $\binom{n}{2}/m$. Las colisiones aparecen alrededor de $n \approx \sqrt{m}$ llaves, no de $n \approx m$.

Para la tienda: con los 200 productos en una tabla de 1.000 cubetas se esperan $\binom{200}{2}/1.000 = 19.900/1.000 \approx 19{,}9$ pares en colisión, y la probabilidad de no tener ninguna es menor que $e^{-19{,}9} \approx 2 \cdot 10^{-9}$. Para tener al menos un 50 % de chance de cero colisiones con 200 llaves harían falta unas 28.800 cubetas: 144 veces más que productos. No vale la pena: las colisiones se aceptan, y lo que se necesita es **resolverlas** bien.

Cuando el conjunto de llaves no cambia (las palabras reservadas de un lenguaje, por ejemplo), se puede construir una función sin ninguna colisión: el **hashing perfecto** (*perfect hashing*). Está, con el **hashing universal** (*universal hashing*: elegir la función al azar de una familia, para que ningún conjunto de llaves sea malo en promedio), en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

## Encadenamiento y su análisis con el factor de carga

En el **encadenamiento** (*chaining*, o *separate chaining*), cada cubeta guarda una lista enlazada, como las del capítulo 4, con todas las llaves que cayeron ahí. Insertar es agregar a la lista de $h(k)$; buscar es recorrer esa lista; borrar es quitar el nodo.

```
class TablaEncadenada:
    def __init__(self, m):
        self.cubetas = [[] for _ in range(m)]

    def buscar(self, k):
        for llave, valor in self.cubetas[hash(k) % len(self.cubetas)]:
            if llave == k:
                return valor
        return None

    def insertar(self, k, v):
        lista = self.cubetas[hash(k) % len(self.cubetas)]
        for i, (llave, _) in enumerate(lista):
            if llave == k:
                lista[i] = (k, v)       # ya estaba: se reemplaza el valor
                return
        lista.append((k, v))
```

El costo de buscar es calcular $h(k)$ más recorrer una lista. En el peor caso, todas las llaves caen en la misma cubeta y la tabla se degenera en una lista: $\Theta(n)$. El caso que importa es el medio, y depende de un solo número.

**Definición 5.2** (factor de carga). El **factor de carga** (*load factor*) de una tabla con $n$ llaves y $m$ cubetas es $\alpha = n/m$: el promedio de llaves por cubeta.

Con encadenamiento, $\alpha$ puede ser mayor que 1. Lo que se cuenta es cuántas **llaves se comparan** con la buscada; a eso se suma el costo constante de calcular $h(k)$.

**Teorema 5.3** (búsqueda fallida con encadenamiento). Con hashing uniforme simple, una búsqueda de una llave que no está compara, en promedio, $\alpha$ llaves. Su tiempo esperado es $\Theta(1 + \alpha)$.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#c5-fallida-enc).** Sea $n_j$ la longitud de la lista de la cubeta $j$, con $n_0 + n_1 + \dots + n_{m-1} = n$. La llave buscada $k$ no está, así que se compara con toda la lista de $h(k)$. Por el supuesto, $h(k) = j$ con probabilidad $1/m$ para cada $j$, así que el número esperado de comparaciones es

$$
\sum_{j=0}^{m-1} \frac{1}{m}\, n_j = \frac{n}{m} = \alpha.
$$

Sumando el cálculo de $h(k)$, que es $\Theta(1)$, el tiempo es $\Theta(1 + \alpha)$.

∎

La búsqueda exitosa pide más cuidado: la llave buscada es una de las que están, y las listas largas tienen más.

**Teorema 5.4** (búsqueda exitosa con encadenamiento). Con hashing uniforme simple, si las llaves se agregan al final de su lista y se busca una de las $n$ llaves guardadas, elegida al azar, el número esperado de comparaciones es

$$
1 + \frac{n-1}{2m} = 1 + \frac{\alpha}{2} - \frac{\alpha}{2n}.\tag{5.1}
$$

**Demostración · [Teorema 5.4](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#c5-exitosa-enc).** Sean $x_1, \dots, x_n$ las llaves en el orden en que se insertaron. Como cada una se agrega al final de su lista, buscar $x_i$ compara con $x_i$ misma y con las que llegaron antes a su misma cubeta. Sea $X_{ji}$ la variable indicadora de « $h(x_j) = h(x_i)$ ». Para $j \ne i$, por el supuesto, $E[X_{ji}] = 1/m$. Promediando sobre la llave buscada y usando la linealidad de la esperanza:

$$
E\left[\frac{1}{n}\sum_{i=1}^{n}\Big(1 + \sum_{j<i} X_{ji}\Big)\right] = 1 + \frac{1}{n}\sum_{i=1}^{n}\frac{i-1}{m} = 1 + \frac{1}{nm}\cdot\frac{n(n-1)}{2} = 1 + \frac{n-1}{2m}.
$$

Reescribiendo con $\alpha = n/m$ se obtiene [(5.1)](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#eq:c5-exitosa).

∎

**Corolario 5.5**. Si la cantidad de cubetas crece en proporción a la de llaves, $m = \Theta(n)$, entonces $\alpha = O(1)$ y buscar, insertar y borrar cuestan $O(1)$ en promedio.

Ese es el resultado central del capítulo. Con $\alpha = 1$, una búsqueda fallida compara una llave en promedio y una exitosa 1,5, haya 200 productos o veinte millones: importa la proporción entre llaves y cubetas.

*Diagrama: **Encadenamiento con m = 13 y doce productos.** Cada fila es una cubeta, con su lista. Cinco cubetas tienen dos llaves, dos tienen una y seis están vacías: el factor de carga es 12/13 ≈ 0,92. Buscar SKU-00199 calcula h = 199 mod 13 = 4 y recorre la lista de la cubeta 4: compara con 17 y después con 199, dos comparaciones. Buscar un SKU que no está, como el 14 (cubeta 1), recorre la lista entera de la cubeta 1: dos comparaciones y la respuesta «no está».* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-3))

Un detalle: el promedio esconde la cubeta más llena. Con $n = m$ llaves al azar, la lista más larga mide, con alta probabilidad, unas $\Theta(\log n / \log \log n)$ llaves: crece, pero muy despacio. Con un millón de llaves, es del orden de 10.

## Direccionamiento abierto: sondeo lineal, cuadrático y doble hash; el agrupamiento

En el **direccionamiento abierto** (*open addressing*), las llaves van **dentro del arreglo**, sin listas, a lo sumo una por casilla. Si la casilla $h(k)$ está ocupada, se prueba otra, y otra, siguiendo una **secuencia de sondeo** (*probe sequence*) $h(k, 0), h(k, 1), h(k, 2), \dots$ que depende de la llave. Para insertar, se avanza hasta la primera casilla libre. Para buscar, se recorre la misma secuencia hasta encontrar la llave o una casilla **vacía**, que prueba que la llave no está: si estuviera, al insertarla se habría detenido ahí. Como todo está en el arreglo, $\alpha \le 1$ siempre, y la tabla puede llenarse.

Hay tres secuencias clásicas, con una función auxiliar $h'$:

- **Sondeo lineal** (*linear probing*): $h(k, i) = (h'(k) + i) \bmod m$. Prueba la casilla siguiente, y la siguiente.
- **Sondeo cuadrático** (*quadratic probing*): $h(k, i) = (h'(k) + c_1 i + c_2 i^2) \bmod m$. Salta cada vez más lejos. Con $m$ potencia de 2 y $c_1 = c_2 = 1/2$, los saltos son los números triangulares $0, 1, 3, 6, 10, \dots$ y la secuencia visita todas las casillas.
- **Doble hash** (*double hashing*): $h(k, i) = (h_1(k) + i\,h_2(k)) \bmod m$. El salto depende de la llave a través de una segunda función. Para visitar todas las casillas, $h_2(k)$ y $m$ no pueden tener factores comunes: por ejemplo, $m$ primo y $h_2(k) = 1 + (k \bmod (m - 1))$.

*Diagrama: **Tres secuencias de sondeo y el agrupamiento.** Tres filas de 13 casillas con las mismas siete llaves ya guardadas (gris). En cada fila llega SKU-00134, con h′(134) = 134 mod 13 = 4, y las flechas y los números ①②③ muestran, en orden, las casillas que prueba hasta encontrar una libre (verde). Sondeo lineal: 4, 5, 6, 7 y 8, y queda pegada al racimo, que crece. Sondeo cuadrático: 4, 5, 7 y 10, salta fuera del racimo. Doble hash, con h₂(134) = 1 + (134 mod 12) = 3 como salto: 4, 7 y 10. Abajo, el agrupamiento primario: con sondeo lineal, una llave que cae en cualquier casilla de un racimo de largo L termina al final de él, así que el racimo crece con probabilidad (L + 1)/m y no 1/m.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-4))

El sondeo lineal tiene un defecto conocido: el **agrupamiento primario** (*primary clustering*). Las casillas ocupadas forman **racimos** (*clusters*) seguidos, y una llave que cae en cualquier casilla de un racimo de largo $L$ termina en la primera libre después de él, alargándolo. Un racimo largo atrae llaves en proporción a su largo: los ricos se hacen más ricos. El sondeo cuadrático rompe los racimos, pero dos llaves con el mismo $h'(k)$ siguen la misma secuencia completa (**agrupamiento secundario**, *secondary clustering*). El doble hash da secuencias distintas a llaves distintas y se acerca al ideal.

**Borrar** es delicado. No se puede vaciar la casilla de la llave borrada: una llave insertada después que saltó por encima de ella quedaría inalcanzable, porque su búsqueda se detendría en la casilla vacía. Se deja una **lápida** (*tombstone*), una marca que dice «aquí hubo algo»: la búsqueda la salta y la inserción puede reusarla. Las lápidas se acumulan y alargan las búsquedas, así que de vez en cuando se reconstruye la tabla.

> **Laboratorio interactivo: Tabla hash en vivo: inserta los productos de la tienda y mira las colisiones con encadenamiento y con sondeo lineal**
>
> Doce productos del catálogo llegan uno por uno a dos tablas de 13 casillas. Pulsa «Insertar el siguiente producto» y lee la cuenta de h: a la izquierda, las colisiones alargan una lista; a la derecha, empujan la llave a la casilla siguiente. Inserta todos y busca SKU-00199 y SKU-00014. Después borra SKU-00136 y busca SKU-00175: ¿por qué hace falta la lápida? Por último, cambia m a 16 y mira qué pasa con la cubeta 8, y prueba el método de la multiplicación con el mismo m.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-lab-1

### Cuánto cuesta, con la tabla casi llena

El análisis del direccionamiento abierto usa un supuesto más fuerte que el del encadenamiento: el **hashing uniforme** (*uniform hashing*), según el cual la secuencia de sondeo de cada llave es una permutación de $\{0, \dots, m-1\}$ elegida al azar entre las $m!$ posibles. El doble hash se comporta casi así; el sondeo lineal, no.

**Teorema 5.6** (búsqueda fallida con direccionamiento abierto). Con hashing uniforme y factor de carga $\alpha = n/m < 1$, una búsqueda fallida examina, en promedio, a lo sumo $\dfrac{1}{1 - \alpha}$ casillas. Insertar una llave nueva cuesta lo mismo.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#c5-fallida-abierto).** Sea $X$ el número de casillas examinadas. La búsqueda examina una casilla más cada vez que la anterior estaba ocupada. La primera casilla está ocupada con probabilidad $n/m$. Si lo estaba, la segunda es una de las $m - 1$ restantes, todas igual de probables, de las que $n - 1$ están ocupadas, y así. Entonces, para $i \ge 1$,

$$
P(X \ge i) = \frac{n}{m}\cdot\frac{n-1}{m-1}\cdots\frac{n-i+2}{m-i+2} \le \left(\frac{n}{m}\right)^{i-1} = \alpha^{\,i-1},
$$

porque $(n-j)/(m-j) \le n/m$ cuando $n \le m$. Como $X$ toma valores enteros positivos, $E[X] = \sum_{i \ge 1} P(X \ge i)$, y

$$
E[X] \le \sum_{i=1}^{\infty} \alpha^{\,i-1} = \frac{1}{1-\alpha}.
$$

Insertar una llave nueva hace exactamente el recorrido de una búsqueda fallida, más la escritura.

∎

Una lectura intuitiva: con la tabla a la mitad, cada casilla probada está libre con probabilidad 1/2, como tirar una moneda hasta que salga cara, y en promedio se necesitan 2 intentos. Con la tabla al 90 %, 10 intentos.

**Teorema 5.7** (búsqueda exitosa con direccionamiento abierto). Con hashing uniforme y $\alpha < 1$, buscar una llave guardada, elegida al azar, examina en promedio a lo sumo $\dfrac{1}{\alpha}\ln\dfrac{1}{1-\alpha}$ casillas.

**Demostración · [Teorema 5.7](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#c5-exitosa-abierto).** Buscar una llave recorre la misma secuencia que se recorrió al insertarla. Si fue la llave número $i + 1$ en llegar, cuando había $i$ llaves y el factor de carga era $i/m$, su inserción examinó en promedio a lo sumo $1/(1 - i/m) = m/(m - i)$ casillas, por el [Teorema 5.6](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#c5-fallida-abierto). Promediando sobre las $n$ llaves:

$$
\frac{1}{n}\sum_{i=0}^{n-1}\frac{m}{m-i} = \frac{m}{n}\sum_{k=m-n+1}^{m}\frac{1}{k} \le \frac{1}{\alpha}\int_{m-n}^{m}\frac{dx}{x} = \frac{1}{\alpha}\ln\frac{m}{m-n} = \frac{1}{\alpha}\ln\frac{1}{1-\alpha}.
$$

La desigualdad acota cada $1/k$ por el área bajo $1/x$ entre $k - 1$ y $k$, porque $1/x$ es decreciente.

∎

Con $\alpha = 0{,}5$ son 1,39 casillas; con $\alpha = 0{,}9$, 2,56. Las búsquedas exitosas se degradan mucho más despacio que las fallidas, porque la mayoría de las llaves se insertó cuando la tabla todavía estaba vacía.

Para el sondeo lineal, que no cumple el supuesto, Knuth hizo en 1963 el análisis exacto (fue, según él, el primer algoritmo no trivial que analizó a fondo). Para tablas grandes, las búsquedas exitosas y fallidas examinan en promedio

$$
\frac{1}{2}\left(1 + \frac{1}{1-\alpha}\right) \qquad \text{y} \qquad \frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)
$$

casillas. Con $\alpha = 0{,}5$ son 1,5 y 2,5, casi lo mismo que el ideal. Con $\alpha = 0{,}9$ son 5,5 y **50,5**: el cuadrado del denominador es el agrupamiento. Por eso las tablas con sondeo lineal se mantienen por debajo de un 70 u 80 % de carga.

Aun así, el sondeo lineal es el preferido de muchas implementaciones modernas. La razón no está en el modelo RAM del capítulo 1 (*RAM model*, en el que todo acceso a memoria cuesta lo mismo) sino en la memoria real: las casillas seguidas están en la misma línea de caché (*cache line*, el bloque de memoria, típicamente de 64 bytes, que el procesador trae de una sola vez), y examinar 3 casillas contiguas cuesta menos que saltar a 2 lugares lejanos. Con una carga moderada, la localidad le gana al agrupamiento.

### Práctica (en la terminal): Dos tablas hash a mano, contra las fórmulas

Vas a construir una tabla con encadenamiento y otra con sondeo lineal para los 200 SKU del catálogo, con cuatro factores de carga, y medir cuántas comparaciones hace cada búsqueda. Después vas a repetir con un catálogo hipotético de 20.000 SKU, cien veces el de la tienda. Solo usa la biblioteca estándar. Entra a la carpeta del curso y activa el entorno; necesitas el módulo `catalogo.py` del capítulo 1:

```
# Windows (PowerShell)
cd $HOME\algoritmos
.venv\Scripts\activate

# macOS y Linux
cd ~/algoritmos
source .venv/bin/activate
```

1. Guarda este programa como `tabla_hash.py`. Usa como función hash `zlib.crc32`, de la biblioteca estándar: calcula el CRC-32 (*Cyclic Redundancy Check*, código de redundancia cíclica), una suma de verificación (*checksum*) pensada para detectar errores en datos transmitidos o guardados, que, a diferencia de `hash()`, da el mismo número en cada ejecución:

```
"""Dos tablas hash hechas a mano (encadenamiento y sondeo lineal) con los SKU del catálogo."""
import zlib

from catalogo import catalogo

def h(sku, m):
    return zlib.crc32(sku.encode()) % m       # una función hash determinista de la biblioteca estándar

def con_encadenamiento(llaves, m):
    T = [[] for _ in range(m)]
    for k in llaves:
        T[h(k, m)].append(k)
    return T

def con_sondeo_lineal(llaves, m):
    T = [None] * m
    for k in llaves:
        i = h(k, m)
        while T[i] is not None:
            i = (i + 1) % m
        T[i] = k
    return T

def comparaciones_enc(T, k, m):
    lista = T[h(k, m)]
    return lista.index(k) + 1 if k in lista else len(lista)

def casillas_lin(T, k, m):
    i, c = h(k, m), 1
    while T[i] is not None and T[i] != k:
        i, c = (i + 1) % m, c + 1
    return c

def medir(llaves, ausentes, alfas):
    n = len(llaves)
    for a in alfas:
        m = round(n / a)
        E, L = con_encadenamiento(llaves, m), con_sondeo_lineal(llaves, m)
        e_ok = sum(comparaciones_enc(E, k, m) for k in llaves) / n
        e_no = sum(comparaciones_enc(E, k, m) for k in ausentes) / len(ausentes)
        l_ok = sum(casillas_lin(L, k, m) for k in llaves) / n
        l_no = sum(casillas_lin(L, k, m) for k in ausentes) / len(ausentes)
        print(f"{n:6d} {m:6d} {a:5.2f} | {e_ok:5.2f} ({1 + a / 2:4.2f}) {e_no:5.2f} ({a:4.2f}) {max(map(len, E)):3d}"
              f" | {l_ok:5.2f} ({(1 + 1 / (1 - a)) / 2:5.2f}) {l_no:6.2f} ({(1 + 1 / (1 - a) ** 2) / 2:6.2f})")

print("     n      m  alfa | encadenamiento: exitosa, fallida, cadena max | sondeo lineal: exitosa, fallida")
skus = [p[0] for p in catalogo()]
medir(skus, [f"SKU-{i:05d}" for i in range(201, 20201)], (0.25, 0.5, 0.75, 0.9))
grande = [f"SKU-{i:05d}" for i in range(1, 20001)]               # si el catálogo creciera a 20.000
medir(grande, [f"SKU-{i:05d}" for i in range(20001, 40001)], (0.25, 0.5, 0.75, 0.9))
print("Entre paréntesis, lo que predicen las fórmulas del capítulo.")
```

2. Córrelo (tarda unos segundos):

```
# Windows (PowerShell)
python tabla_hash.py

# macOS y Linux
python3 tabla_hash.py
```

3. Lee cada fila: el tamaño de la tabla, el factor de carga y, para cada método, lo medido con la fórmula al lado.

**Qué observar:** con encadenamiento, lo medido coincide con las fórmulas al centésimo en el catálogo de 20.000 y a unas pocas centésimas en el de 200: a α = 0,9, una búsqueda exitosa compara 1,45 llaves en el grande (1,48 en el chico) y una fallida 0,9, y la lista más larga tiene apenas 5 llaves entre 200 y 8 entre 20.000. Con sondeo lineal, a α = 0,5 todo sigue barato (2,5 casillas para una fallida), pero a α = 0,9 la búsqueda fallida examina unas 49 casillas en la tabla grande, cerca de las 50,5 de la fórmula de Knuth. En la tabla de 200, el sondeo lineal mide menos que la fórmula a carga alta (unas 23 en vez de 50,5): la fórmula describe tablas grandes, y con 222 casillas los racimos no alcanzan a crecer tanto.

> **Laboratorio interactivo: Mueve el factor de carga de 0,1 a 0,95 y mira crecer las comparaciones por búsqueda contra la fórmula**
>
> Elige un método y mueve α. A la izquierda, una tabla chica de 401 cubetas pintada según su ocupación; en sondeo lineal, el racimo más largo sale en naranja. A la derecha, las fórmulas del capítulo como curvas y lo medido en una tabla de 4.001 como puntos. Lleva α a 0,9 con los tres métodos: ¿cuál se despega antes? ¿Qué le pasa al racimo más largo del sondeo lineal entre 0,7 y 0,9?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-lab-2

## Redimensionar y rehacer la tabla

Como $n$ crece a medida que la tienda agrega productos, una tabla de tamaño fijo se va llenando y $\alpha$ sube. La solución es la del arreglo dinámico del capítulo 4: cuando $\alpha$ pasa de un **umbral** (*threshold*), se pide una tabla más grande, típicamente del doble, y se mueven todas las llaves.

A diferencia del arreglo dinámico, las llaves no se copian a la misma posición, porque $h(k)$ depende de $m$. Cada llave se **rehace** (*rehash*): se calcula su cubeta en la tabla nueva y se inserta otra vez. Las lápidas no se copian, así que redimensionar también limpia la tabla.

¿No es carísimo? Un redimensionado cuesta $\Theta(n)$, pero ocurre pocas veces. Si la tabla empieza con 8 casillas y se duplica cada vez que la ocupación pasa de 2/3, cada redimensionado mueve las llaves que ya están: 5, 10, 21, 42, 85, … Cada término es al menos el doble del anterior, así que la suma no llega al doble del último, y el último es menor que $n$: al insertar $n$ llaves se mueven menos de $2n$ en total (con $n = 86$, se mueven $5 + 10 + 21 + 42 + 85 = 163 < 172$). Repartido entre las $n$ inserciones, es un costo constante por inserción: $O(1)$ **amortizado** (*amortized*). El razonamiento es el mismo del capítulo 4; el análisis amortizado a fondo, con sus métodos, está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

*Diagrama: **El costo de cada inserción cuando la tabla se duplica.** El eje horizontal son las inserciones 1 a 64, y cada barra es el trabajo de una: casi todas cuestan 1, pero las que cruzan el umbral de carga (2/3 de la tabla, como en Python) mueven las 5, 10, 21 o 42 llaves que ya estaban, suman la nueva y forman picos de 6, 11, 22 y 43. Arriba, el tamaño de la tabla en escalones: 8, 16, 32, 64, 128. La línea punteada es el costo promedio acumulado, que nunca pasa de 2,81: los picos son caros, pero escasos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-5))

Tres decisiones de diseño completan el cuadro:

- **El umbral.** Java usa $\alpha = 0{,}75$ con encadenamiento; el diccionario de Python, $2/3$ con direccionamiento abierto. Más bajo gasta memoria; más alto, tiempo.
- **Achicar.** Si se borran muchas llaves, la tabla puede achicarse a la mitad cuando $\alpha$ baja de $1/4$, no de $1/2$: si el umbral para achicar fuera el mismo que para crecer, una secuencia de inserciones y borrados en el borde la haría redimensionar en cada operación.
- **Los picos.** Un redimensionado de golpe congela la tabla durante $\Theta(n)$. Los sistemas que no pueden permitirse esa pausa rehacen **de a poco**: Redis, la base de datos en memoria, mantiene la tabla vieja y la nueva a la vez y mueve unas pocas cubetas en cada operación, hasta que la vieja queda vacía.

### Práctica (en la terminal): Cuándo crece un diccionario de Python y qué hash reciben las llaves

Vas a meter los 200 precios del catálogo en un diccionario de Python y ver en qué inserciones cambia de tamaño en memoria; después vas a comprobar que el hash de una cadena cambia de una ejecución a otra, y cómo fijarlo. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior.

1. Guarda este programa como `crece_dict.py`:

```
"""Cuándo cambia de tamaño un diccionario de Python, y qué hash reciben las llaves."""
import sys

from catalogo import catalogo

precios = {}
antes = sys.getsizeof(precios)
for sku, nombre, categoria, precio in catalogo():
    precios[sku] = precio
    ahora = sys.getsizeof(precios)
    if ahora != antes:
        print(f"Al insertar la llave {len(precios):3d}: {antes:5d} -> {ahora:5d} bytes")
        antes = ahora

print("\nhash de un entero:", hash(17), "| de 2**61 - 1:", hash(2**61 - 1), "| de -1:", hash(-1))
print("hash de 'SKU-00017':", hash("SKU-00017"))
print("Algoritmo para cadenas:", sys.hash_info.algorithm)
```

2. Córrelo dos veces y compara las dos salidas:

```
# Windows (PowerShell)
python crece_dict.py
python crece_dict.py

# macOS y Linux
python3 crece_dict.py
python3 crece_dict.py
```

3. Ahora fija la semilla del hash de cadenas y pide el hash del mismo SKU dos veces:

```
# Windows (PowerShell)
$env:PYTHONHASHSEED = "0"
python -c "print(hash('SKU-00017'))"
python -c "print(hash('SKU-00017'))"
Remove-Item Env:PYTHONHASHSEED

# macOS y Linux
PYTHONHASHSEED=0 python3 -c "print(hash('SKU-00017'))"
PYTHONHASHSEED=0 python3 -c "print(hash('SKU-00017'))"
```

**Qué observar:** la primera línea, en la llave 1, no es un redimensionado: el diccionario vacío todavía no tiene tabla propia y la reserva, de 8 casillas, al recibir la primera llave. Después, el diccionario cambia de tamaño al insertar la llave 6, 11, 22, 43, 86 y 171 (en Python 3.12; otras versiones pueden variar un poco). Son los puntos en que el número de llaves pasa de 2/3 de la tabla: 5 de 8, 10 de 16, 21 de 32, 42 de 64, 85 de 128 y 170 de 256. Los bytes casi se duplican en cada salto. El hash de un entero es el propio número, salvo que llegue a $2^{61} - 1$ o más (se reduce módulo ese primo, así que $2^{61} - 1$ da 0) y salvo el −1, que da −2. El hash de `'SKU-00017'` cambia de una ejecución a otra, porque el algoritmo de cadenas, SipHash, lleva una clave secreta que Python sortea al arrancar; con `PYTHONHASHSEED=0` la clave queda fija y el número se repite. Eso solo cambia dónde queda cada llave por dentro.

## Conjuntos y diccionarios de Python por dentro (hashing universal, cuckoo y filtros de Bloom están en Algoritmos avanzados)

El `dict` de Python es probablemente la tabla hash más usada del mundo: los atributos de cada objeto, las variables globales de cada módulo y los argumentos con nombre viven en diccionarios. Su diseño reúne casi todo lo del capítulo:

- **Direccionamiento abierto** con una tabla cuyo tamaño es una potencia de 2, que crece cuando la ocupación llega a 2/3.
- **Una secuencia de sondeo que mezcla todos los bits.** Como $m = 2^p$, la cubeta inicial son los $p$ bits bajos del hash, que es el defecto del método de la división. Para compensarlo, la secuencia es $j \leftarrow (5j + 1 + \textit{perturb}) \bmod 2^p$, con $\textit{perturb}$ igual al hash completo al principio y desplazado 5 bits a la derecha en cada paso. Así, las llaves que coinciden en los bits bajos se separan pronto. Sin la perturbación, $5j + 1 \bmod 2^p$ ya recorre todas las casillas.
- **Una disposición compacta** (*compact dict*), desde Python 3.6. La tabla de sondeo no guarda las llaves: guarda **índices** pequeños (de 1 byte en tablas chicas) hacia un segundo arreglo de **entradas** $(\text{hash}, \text{llave}, \text{valor})$, que se llena en el orden de inserción. La tabla de índices puede tener huecos sin desperdiciar mucha memoria, y recorrer el diccionario es recorrer las entradas en orden. Por eso, desde Python 3.7, el lenguaje **garantiza** que un `dict` recuerda el orden de inserción.
- **El hash se guarda** junto a cada llave. Al comparar, Python mira primero si los hash coinciden, que es comparar dos enteros, y solo entonces compara las llaves, que pueden ser cadenas largas.

*Diagrama: **El diccionario compacto de Python.** Tres productos insertados en orden: SKU-00017, SKU-00040 y SKU-00061. A la izquierda, la tabla de índices de 8 casillas, casi toda vacía, con los números 0, 1 y 2 en las casillas que eligió el sondeo (SKU-00040 también pedía la casilla 3, ya ocupada, y la perturbación la llevó a la 7). A la derecha, el arreglo de entradas, sin huecos, con el hash, la llave y el precio de cada producto en el orden en que llegaron. Una búsqueda calcula el hash, sondea la tabla de índices, salta a la entrada y compara primero el hash guardado y después la llave. Recorrer el diccionario es leer las entradas de arriba abajo: por eso conserva el orden de inserción.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-6))

Para que un objeto sirva de llave, Python le pide dos métodos coherentes entre sí: `__hash__` y `__eq__`, con la regla de que **dos objetos iguales deben tener el mismo hash**. Si se rompe, el diccionario busca en la cubeta equivocada y no encuentra lo que está. Por eso las listas no sirven como llave: si una cambiara después de insertarse, su hash cambiaría y quedaría perdida en una cubeta que ya no le corresponde. Las tuplas de cosas inmutables sí sirven.

El `set` tiene su propia implementación, parecida pero no igual: crece al 60 % de ocupación y, antes de saltar con la perturbación, prueba hasta 9 casillas seguidas, para aprovechar la caché como el sondeo lineal.

### El ataque que cambió las tablas hash

En 2003, Scott Crosby y Dan Wallach mostraron que un atacante que conoce la función hash de un servidor puede mandarle llaves elegidas para que caigan todas en la misma cubeta: cada inserción cuesta $\Theta(n)$ y el servidor se ahoga con poco tráfico. En diciembre de 2011, Alexander Klink y Julian Wälde lo demostraron contra los servidores web de casi todos los lenguajes populares: una sola petición con miles de parámetros elegidos mantenía ocupado un procesador durante minutos. Se le llamó **inundación de hash** (*hash flooding*).

La respuesta fue sacar la función hash del alcance del atacante. Python activó en la versión 3.3 la aleatorización del hash de cadenas y adoptó en 3.4 SipHash, una función con una clave secreta sorteada al arrancar el proceso, diseñada por Jean-Philippe Aumasson y Daniel J. Bernstein (PEP 456; un PEP, *Python Enhancement Proposal*, es el documento con que se propone y discute un cambio al lenguaje). Desde la 3.11 usa la variante SipHash-1-3, más rápida. Rust y otros lenguajes también la usan. Java tomó otro camino: desde Java 8, una cubeta de `HashMap` con 8 o más llaves se convierte en un árbol rojinegro (si la tabla ya tiene al menos 64 cubetas), el del capítulo 6, y el peor caso de una cubeta baja de $\Theta(n)$ a $O(\log n)$.

*Diagrama: **La inundación de hash, paso a paso.** Tres participantes: el atacante, el servidor web y la tabla hash donde el servidor guarda los parámetros de cada petición; el tiempo corre hacia abajo. Arriba, sin clave secreta: ① el atacante conoce la función y calcula de antemano miles de llaves con el mismo hash; ② las manda en una sola petición; ③ el servidor guarda cada parámetro; ④ todos caen en la misma cubeta, y cada uno se compara con los anteriores; ⑤ son n(n − 1)/2 comparaciones: con n = 50.000, por ejemplo, unos 1.250 millones. Abajo, con SipHash: ⑥ el servidor sortea una clave secreta al arrancar; ⑦ llegan las mismas llaves; ⑧ como el atacante no conoce la clave, se reparten como cualquier otras. La barra de la derecha resume el costo de cada fase: cuadrático con la función conocida, lineal con la clave secreta.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/05-tablas-hash.html#05-diagrama-7))

La idea de fondo de SipHash, elegir la función al azar de una familia (una función por cada clave posible), es el hashing universal de Carter y Wegman (1979). Junto con el **hashing cuckoo** (con búsqueda en el peor caso de dos casillas) y los **filtros de Bloom** (que responden «seguro que no está» o «quizá está» con muy poca memoria), está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

> **Un caso real.** Los catálogos de las tiendas en línea suelen vivir en tres capas, y las tres son tablas hash. En la base de datos, el índice por SKU puede ser un árbol B (capítulo 6) o un índice hash. Delante de la base, un almacén en memoria como Redis o Memcached (dos almacenes de llave y valor de código abierto que guardan todo en la RAM) guarda las fichas más pedidas en una tabla hash enorme, repartida entre varias máquinas con otra función hash que decide a qué máquina va cada llave. Y dentro de cada servidor de la aplicación, el código guarda en un diccionario lo que acaba de leer. Cuando una tienda agrega servidores de caché, la función que reparte llaves entre máquinas tiene que cambiar sin que casi todas las llaves cambien de máquina, y para eso se usa el **hashing consistente** (*consistent hashing*), que se ve en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

## La idea clave

Una tabla hash convierte la llave en una dirección con una función $h$ y guarda la llave ahí. Como hay muchas más llaves posibles que cubetas, las colisiones son inevitables y, por la paradoja del cumpleaños, aparecen muy pronto: con $\sqrt{m}$ llaves. Con encadenamiento, cada cubeta guarda una lista, y bajo hashing uniforme una búsqueda fallida compara $\alpha$ llaves y una exitosa $1 + \alpha/2$ en promedio. Con direccionamiento abierto, todo va en el arreglo y las búsquedas fallidas cuestan a lo sumo $1/(1 - \alpha)$, o mucho más con sondeo lineal cuando la tabla se llena, por el agrupamiento. En los dos casos, todo depende del factor de carga, y la tabla se rehace al doble de tamaño antes de llenarse, con costo amortizado constante.

## Pruébate

### Pruébate

- **¿Por qué no conviene usar m = 16 con el método de la división para los SKU?**
  Respuesta: Porque k mod 16 son solo los 4 bits más bajos de k, y la función ignora el resto. Los SKU 40, 72, 88 y 136 terminan en …1000 en binario y caen los cuatro en la cubeta 8. Un m primo, lejos de una potencia de 2, usa todos los dígitos.
- **Una tabla con encadenamiento tiene 1.000 llaves y 500 cubetas. ¿Cuántas llaves compara en promedio una búsqueda fallida y cuántas una exitosa?**
  Respuesta: α = 2. Fallida: 2 llaves. Exitosa: 1 + (n − 1)/(2m) = 1 + 999/1.000 ≈ 2,0.
- **Con direccionamiento abierto y hashing uniforme, ¿hasta qué factor de carga una inserción examina en promedio 4 casillas o menos?**
  Respuesta: 1/(1 − α) ≤ 4 cuando α ≤ 0,75.
- **En una tabla con sondeo lineal se borró una llave vaciando su casilla. ¿Qué puede salir mal?**
  Respuesta: Una llave que se insertó después y pasó por esa casilla (porque estaba ocupada) quedó más adelante. Al buscarla, la búsqueda se detiene en la casilla vacía y responde «no está», aunque está. Por eso se deja una lápida.
- **¿Por qué redimensionar al doble cuesta O(1) amortizado por inserción, si un redimensionado cuesta Θ(n)?**
  Respuesta: Porque los redimensionados son cada vez más espaciados: para llegar a n llaves se mueven 5 + 10 + 21 + 42 + … llaves, cada término al menos el doble del anterior, y la suma no llega a 2n, que repartidas entre las n inserciones dan una constante.
- **¿Por qué una lista de Python no puede ser llave de un diccionario y una tupla sí?**
  Respuesta: Porque la lista puede cambiar después de insertarse, y su hash cambiaría: quedaría en una cubeta que ya no le corresponde y no se la encontraría. Una tupla de objetos inmutables no cambia, así que su hash es fijo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *Robin Hood hashing* y cómo reduce la varianza de las búsquedas con sondeo lineal?
   Pista: busca «Robin Hood hashing Celis 1986 backward shift deletion».
2. ¿Cómo funcionan las tablas «suizas» (*SwissTable*) de Google, y por qué usan instrucciones SIMD para revisar 16 casillas de una vez?
   Pista: busca «Abseil SwissTable design».
3. ¿Qué es la construcción de *Merkle-Damgård*, sobre la que se arman SHA-256 y otras funciones criptográficas, y por qué la expone a los ataques de extensión de longitud?
   Pista: busca «Merkle-Damgård length extension attack».
4. ¿Qué es el «efecto avalancha» de una función hash y cómo se mide?
   Pista: busca «avalanche effect hash function strict avalanche criterion».
5. ¿Por qué el *CRC-32* detecta siempre los errores en ráfaga (*burst errors*, varios bits seguidos dañados) de hasta 32 bits, y qué tiene que ver con la división de polinomios?
   Pista: busca «CRC burst error detection polynomial division».

## Para saber más

### Para saber más

- [PEP 456: Secure and interchangeable hash algorithm](https://peps.python.org/pep-0456/) · por qué Python adoptó SipHash para las cadenas, en inglés
- [Denial of Service via Algorithmic Complexity Attacks](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf) · el artículo de Crosby y Wallach (2003) sobre los ataques a tablas hash, en inglés
- [Open Data Structures: Hash Tables](https://opendatastructures.org/ods-python/5_Hash_Tables.html) · el capítulo de tablas hash del libro abierto de Pat Morin, en inglés
- [Open Hashing](https://www.cs.usfca.edu/~galles/visualization/OpenHash.html) · el visualizador de encadenamiento de David Galles (Universidad de San Francisco), en inglés
- [Closed Hashing](https://www.cs.usfca.edu/~galles/visualization/ClosedHash.html) · el visualizador de direccionamiento abierto, con sondeo lineal, cuadrático y doble hash, del mismo autor, en inglés
