---
titulo: "Qué es un algoritmo y cómo se mide"
curso: "Algoritmos y estructuras de datos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un algoritmo y cómo se mide

*Tienda Ejemplo tiene 200 productos y un buscador que debe encontrar cualquiera en un instante. Este capítulo define qué es un algoritmo, demuestra que la búsqueda binaria es correcta con un invariante y presenta el lenguaje con que se compara un algoritmo con otro sin cronómetro: el modelo RAM y las notaciones O, Ω y Θ.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un algoritmo como receta precisa: entrada, salida y pasos sin ambigüedad

Tienda Ejemplo (`www.tienda.ejemplo.com`) es la tienda en línea que recorre el curso. Vende hogar, cocina, electrónica, papelería, deportes y juguetes a diez ciudades de Latinoamérica, y su catálogo tiene **200 productos**, identificados por un código de inventario de `SKU-00001` a `SKU-00200`. Un **SKU** (*Stock Keeping Unit*, unidad de mantenimiento de inventario) es el código único con que la tienda distingue un producto de otro: `SKU-00017` es el «Reloj de pared modelo C», que cuesta 13,90 USD.

Cada vez que alguien abre la ficha de un producto, el sistema recibe un SKU y tiene que devolver su nombre y su precio. Es un problema pequeño, pero ya tiene todo lo que importa en este curso: una entrada, una salida y una manera de ir de una a otra.

> **Imagínalo así.** Una receta de cocina dice qué ingredientes necesitas, qué plato sale y qué hacer en cada paso. Una buena receta no dice «cocina un rato»: dice «hierve 8 minutos». Y no depende de quién cocine: dos personas que la siguen al pie de la letra obtienen el mismo plato. Un algoritmo es una receta escrita con ese cuidado, tan precisa que la puede seguir una máquina que no entiende nada.

Un **algoritmo** (*algorithm*) es un procedimiento que recibe una **entrada** (*input*), sigue una secuencia finita de pasos bien definidos y produce una **salida** (*output*). Donald Knuth, en el primer tomo de *The Art of Computer Programming* (1968), le pide cinco propiedades: que **termine** después de un número finito de pasos (finitud), que cada paso esté **definido sin ambigüedad**, que tenga cero o más entradas, una o más salidas, y que cada paso sea lo bastante **elemental** para hacerse con lápiz y papel en un tiempo finito (efectividad).

Conviene separar dos palabras que se usan como sinónimos. Un **problema** (*problem*) es la relación que se pide entre entradas y salidas: «dado un catálogo y un SKU, devolver la posición del SKU en el catálogo, o −1 si no está». Una **instancia** (*instance*) es un caso concreto: este catálogo de 200 productos y el SKU `SKU-00136`. Un algoritmo **resuelve** un problema si da la salida correcta para **todas** sus instancias, no solo para las que se probaron.

*Diagrama: **Problema, instancia y algoritmo.** Arriba, el problema de la búsqueda escrito como contrato: qué recibe (una lista de SKU y un SKU buscado) y qué promete devolver (la posición o −1). En el medio, una instancia concreta: el catálogo de Tienda Ejemplo y `SKU-00136`. Abajo, dos algoritmos distintos que cumplen el mismo contrato, la búsqueda lineal y la binaria, con su salida, 135, y cuántas comparaciones gasta cada uno: 136 y 6. A la derecha, las cinco propiedades de Knuth.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-1))

La palabra viene de Muhammad ibn Musa al-Juarismi, un matemático de Bagdad del siglo IX, cuyo tratado sobre la numeración india se tradujo al latín como *Algoritmi de numero Indorum*. Pero los algoritmos son más viejos: el de Euclides para el máximo común divisor, del libro VII de los *Elementos* (hacia el 300 a. C.), se sigue enseñando y programando hoy (está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)).

En este curso los algoritmos se escriben en Python o en un **pseudocódigo** (*pseudocode*) muy parecido, sin detalles de un lenguaje concreto. Lo que importa es que cada paso sea preciso.

## Búsqueda lineal frente a búsqueda binaria en el catálogo de la tienda

La manera más directa de buscar un SKU es mirar los productos uno por uno, desde el primero, hasta encontrarlo o llegar al final. Es la **búsqueda lineal** (*linear search*), también llamada secuencial:

```
def lineal(skus, x):
    for i in range(len(skus)):
        if skus[i] == x:
            return i
    return -1
```

Funciona con cualquier lista, ordenada o no. Su costo depende de dónde esté el SKU: `SKU-00017` se encuentra en la comparación 17; `SKU-00175`, en la 175, y un SKU que no existe obliga a mirar los 200.

Pero el catálogo de la tienda está **ordenado** por SKU, y eso cambia todo. Si miras el producto del medio, el de la posición 100 (`SKU-00101`), y el que buscas es mayor, ya sabes que no está en la primera mitad ni en el medio: descartaste 101 productos con una sola comparación. Repitiendo la idea sobre la mitad que queda se obtiene la **búsqueda binaria** (*binary search*):

```
def binaria(skus, x):
    lo, hi = 0, len(skus)            # el SKU, si está, está en skus[lo:hi]
    while lo < hi:
        mid = (lo + hi) // 2
        if skus[mid] < x:
            lo = mid + 1
        elif skus[mid] > x:
            hi = mid
        else:
            return mid
    return -1
```

Los índices `lo` y `hi` delimitan la zona donde todavía puede estar el SKU, con `lo` incluido y `hi` excluido: es un **intervalo semiabierto** (*half-open interval*), $[lo, hi)$, la misma convención de los cortes de Python (`skus[lo:hi]`). Cada vuelta compara `x` con el elemento del medio y se queda con una mitad.

*Diagrama: **La búsqueda binaria de `SKU-00136` en el catálogo, vuelta por vuelta.** Cada fila es una vuelta del ciclo: la barra gris es el catálogo completo (posiciones 0 a 199), la parte azul es el intervalo $[lo, hi)$ que queda y el triángulo marca `mid`. ① Se compara con `SKU-00101` (posición 100): es menor, así que `lo` pasa a 101. ② `SKU-00151` es mayor: `hi` baja a 150. ③ a ⑤ siguen partiendo. ⑥ En la posición 135 está `SKU-00136`: se encontró en 6 comparaciones. La búsqueda lineal habría hecho 136.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-2))

> **Laboratorio interactivo: Adivina el número: la búsqueda binaria contra la lineal, con el contador de comparaciones**
>
> La máquina eligió un SKU entre `SKU-00001` y `SKU-00200`. Escribe un número y te dirá si el SKU es mayor o menor. Al lado, la búsqueda lineal y la binaria buscan el mismo SKU, y sus contadores muestran cuántas comparaciones gastan. Juega varias veces y después usa los botones de «Que juegue la máquina» para ver a las dos avanzar una comparación por paso.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-lab-1

Si jugaste con cuidado, nunca necesitaste más de 8 intentos. No es suerte: 8 es exactamente el peor caso de la búsqueda binaria con 200 elementos, y la sección de casos lo demuestra. La lineal, en cambio, puede necesitar 200.

## Demostrar que es correcto: invariantes de ciclo con inicio, mantenimiento y terminación

La búsqueda binaria parece obvia, y sin embargo es famosa por lo fácil que es programarla mal. Knuth cuenta en el tercer tomo de su obra que la primera búsqueda binaria se publicó en 1946 y que la primera **sin errores** no apareció hasta 1962. Probar el programa con unos cuantos SKU no alcanza: un error en un borde (la lista vacía, el primer elemento, un SKU que no está) puede pasar todas las pruebas. Hace falta una demostración.

La herramienta para demostrar que un ciclo es correcto es el **invariante de ciclo** (*loop invariant*): una afirmación sobre las variables que es verdadera antes de cada vuelta. Para usarlo se prueban tres cosas, igual que en una demostración por inducción ([Matemáticas discretas, cap. 1](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html)):

1. **Inicio** (*initialization*): el invariante vale antes de la primera vuelta.
2. **Mantenimiento** (*maintenance*): si vale antes de una vuelta, vale después.
3. **Terminación** (*termination*): el ciclo termina, y al terminar el invariante, junto con la condición de salida, dice que el resultado es correcto.

La idea viene de los trabajos de Robert Floyd (1967) y Tony Hoare (1969) sobre cómo darle significado matemático a un programa. Para la terminación se usa una **función de cota** o **variante** (*variant*): un número natural que baja estrictamente en cada vuelta. Como no hay una cadena infinita decreciente de naturales, el ciclo no puede dar vueltas para siempre.

*Diagrama: **El invariante de la búsqueda binaria.** La lista ordenada queda partida en tres zonas: a la izquierda de `lo`, elementos que ya se sabe que son menores que $x$ (verde); desde `hi` a la derecha, elementos mayores que $x$ (rosa); en el medio, la zona de candidatos, $[lo, hi)$, donde todavía puede estar. Abajo, las tres pruebas: al inicio las zonas verde y rosa están vacías; cada vuelta agranda una de las dos sin romper la regla; al final la zona de candidatos queda vacía, y si $x$ no apareció, no está.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-3))

**Teorema 1.1** (corrección de la búsqueda binaria). Sea $A[0..n-1]$ una lista ordenada de forma no decreciente y sea $x$ una llave. La función `binaria(A, x)` termina, y devuelve un índice $m$ con $A[m] = x$ si $x$ aparece en $A$, o $-1$ si no aparece.

La idea de la demostración: el invariante dice que todo lo que queda fuera de $[lo, hi)$ ya se descartó con razón, y el tamaño de esa zona, $hi - lo$, baja en cada vuelta.

**Demostración · [Teorema 1.1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#a1-binaria).** Sea el invariante

$$
I:\quad 0 \le lo \le hi \le n,\qquad A[i] < x \text{ para todo } i < lo,\qquad A[i] > x \text{ para todo } i \ge hi.
$$

**Inicio.** Con $lo = 0$ y $hi = n$ no hay índices $i < 0$ ni $i \ge n$ en la lista: las dos afirmaciones sobre $A$ son vacías y valen.

**Mantenimiento.** Supongamos que $I$ vale y que $lo < hi$. Entonces $m = \lfloor (lo + hi)/2 \rfloor$ cumple $lo \le m < hi$. Hay tres casos. - Si $A[m] < x$, por el orden $A[i] \le A[m] < x$ para todo $i \le m$, y el programa hace $lo \leftarrow m + 1$: todos los índices menores que el nuevo $lo$ tienen $A[i] < x$. Además $m + 1 \le hi$. La parte de $hi$ no cambia, así que $I$ sigue valiendo. - Si $A[m] > x$, por el mismo argumento $A[i] \ge A[m] > x$ para todo $i \ge m$, y el programa hace $hi \leftarrow m$, con $lo \le m$: $I$ sigue valiendo. - Si $A[m] = x$, el programa devuelve $m$, que es una respuesta correcta.

**Terminación.** Sea $v = hi - lo$, un natural por $I$. En el primer caso el nuevo valor es $hi - m - 1 < hi - lo$ porque $m \ge lo$; en el segundo, $m - lo < hi - lo$ porque $m < hi$. La variante baja estrictamente en cada vuelta que no devuelve, así que el ciclo termina. Si termina sin devolver, es porque $lo \ge hi$, y con $I$, $lo = hi$. Entonces todo índice $i$ cumple $i < lo$ o $i \ge hi$, y en los dos casos $A[i] \ne x$: $x$ no aparece y devolver $-1$ es correcto. $\blacksquare$

∎

Fíjate en cuánto pesa cada detalle. Si el programa hiciera `lo = mid` en lugar de `lo = mid + 1`, el mantenimiento seguiría valiendo, pero la variante no bajaría cuando $hi = lo + 1$: el ciclo se quedaría girando para siempre. El laboratorio deja provocar ese error.

> **Laboratorio interactivo: Invariante en vivo: ejecuta la búsqueda binaria y mira la propiedad que se mantiene en cada vuelta**
>
> Elige un precio para buscar en la lista ordenada y avanza vuelta por vuelta. Las zonas verde y rosa de la lista son las del invariante, y los dos indicadores de abajo se comprueban en cada paso. Mira también la variante $hi - lo$. Después activa el error `lo = mid` y busca un precio que no esté: verás la variante quedarse quieta.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-lab-3

## El modelo RAM: contar operaciones en lugar de segundos

¿Cuánto tarda la búsqueda binaria? En segundos, depende: del procesador, del lenguaje, de qué más esté corriendo en la máquina. Para comparar algoritmos y no computadoras hace falta una medida que no dependa de nada de eso. La solución es contar **operaciones** en un modelo de computadora idealizado.

El modelo estándar es la **máquina de acceso aleatorio** o **modelo RAM** (*Random Access Machine*), formalizado por Stephen Cook y Robert Reckhow en 1973. Supone una memoria de celdas numeradas, cada una con una **palabra** (*word*), y un procesador que ejecuta instrucciones de una en una. Cada operación elemental cuesta una unidad de tiempo:

- aritmética con enteros y números reales de una palabra: sumar, restar, multiplicar, dividir, tomar la parte entera;
- comparar dos palabras;
- leer o escribir cualquier celda, conociendo su dirección (de ahí lo de «acceso aleatorio»: leer la celda 7 cuesta lo mismo que leer la celda 7 millones);
- saltar a otra instrucción o llamar a una función.

*Diagrama: **El modelo RAM.** A la izquierda, un procesador con unos pocos registros (*registers*), sus celdas de trabajo internas, que ejecuta una instrucción por vez. A la derecha, la memoria: celdas numeradas, cada una con una palabra. La flecha muestra que cualquier celda se lee o se escribe en un paso, sin recorrer las anteriores. Abajo, la tabla de costos: cada operación elemental cuesta 1, y lo que no está en la tabla (ordenar una lista, copiarla, buscar en ella) no es elemental: se cuenta como las operaciones que hace por dentro.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-4))

El modelo tiene una regla de juego limpio: una palabra tiene $\Theta(\log n)$ bits, lo justo para guardar un índice de la entrada. Sin esa regla, se podría meter toda la entrada en un número enorme y «ordenarla» en una operación. Y tiene una consecuencia importante para el lector que programa en Python: una línea de código no es una operación. `x in lista` recorre la lista; `lista.sort()` la ordena; `lista.insert(0, x)` mueve todos los elementos. Cada una cuesta lo que hace por dentro.

Con el modelo, el costo de un algoritmo es una función $T(n)$ del **tamaño de la entrada** (*input size*) $n$, aquí el número de productos. En la búsqueda lineal, cada vuelta hace una comparación del SKU, un incremento y un salto. Si el SKU está en la posición $k$ (contando desde 1), el costo es $T = a\,k + b$, con $a$ el costo de una vuelta y $b$ el de preparar y devolver. Contar cada constante exacta es tedioso y depende de la máquina; por eso, en adelante, se cuenta una sola operación representativa, la **comparación de llaves** (*key comparison*), y el resto se agrupa en las constantes.

## Peor caso, mejor caso y caso medio

Para un mismo $n$ hay muchas entradas, y el costo cambia de una a otra. Buscar `SKU-00001` cuesta 1 comparación; buscar `SKU-00200`, 200. Para resumir esa variedad en una función de $n$ hay tres maneras:

- **Peor caso** (*worst case*): el máximo costo entre todas las entradas de tamaño $n$. Es una garantía: el algoritmo nunca tarda más.
- **Mejor caso** (*best case*): el mínimo. Casi nunca dice algo útil, salvo para mostrar que un algoritmo no puede ser más rápido que eso.
- **Caso medio** (*average case*): el costo esperado cuando las entradas siguen una distribución de probabilidad. Es el más realista, pero solo si la distribución supuesta se parece a la real.

Para la búsqueda lineal: el mejor caso es 1, el peor es $n$ (el último producto o uno que no existe) y, si el SKU está y todas las posiciones son igual de probables, el caso medio es

$$
\frac{1}{n}\sum_{k=1}^{n} k = \frac{1}{n}\cdot\frac{n(n+1)}{2} = \frac{n+1}{2}.
$$

Con el catálogo de 200, son 100,5 comparaciones en promedio. Para la búsqueda binaria hace falta un poco más de trabajo.

**Teorema 1.2** (costo de la búsqueda binaria). Con una lista de $n \ge 1$ elementos, la búsqueda binaria hace a lo sumo $\lfloor \log_2 n \rfloor + 1$ vueltas, cada una con una comparación de tres vías (menor, mayor o igual). La cota se alcanza: buscar una llave menor que todas hace exactamente esa cantidad.

**Demostración · [Teorema 1.2](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#a1-binaria-costo).** Sea $s = hi - lo$ el tamaño de la zona de candidatos y $m = \lfloor (lo + hi)/2 \rfloor$. Si la vuelta no devuelve, la nueva zona es $[lo, m)$, de tamaño $m - lo = \lfloor s/2 \rfloor$, o $[m+1, hi)$, de tamaño $s - \lfloor s/2 \rfloor - 1 = \lceil s/2 \rceil - 1 \le \lfloor s/2 \rfloor$. En los dos casos el tamaño nuevo es a lo sumo $\lfloor s/2 \rfloor$.

Por inducción, después de $k$ vueltas el tamaño es a lo sumo $\lfloor n/2^k \rfloor$ (se usa que $\lfloor \lfloor n/2^k \rfloor / 2 \rfloor = \lfloor n/2^{k+1} \rfloor$). La vuelta $k+1$ solo se hace si el tamaño es al menos 1, es decir, si $2^k \le n$, o sea $k \le \log_2 n$. Entonces la última vuelta posible tiene número $k + 1$ con $k = \lfloor \log_2 n \rfloor$.

Si la llave es menor que todos los elementos, cada vuelta toma la zona izquierda, de tamaño exactamente $\lfloor s/2 \rfloor$: tras $k$ vueltas queda $\lfloor n/2^k \rfloor$, que es positivo mientras $2^k \le n$. Se hacen exactamente $\lfloor \log_2 n \rfloor + 1$ vueltas. $\blacksquare$

∎

Para $n = 200$, $\lfloor \log_2 200 \rfloor + 1 = 7 + 1 = 8$. Si la tienda creciera a un millón de productos, la búsqueda lineal necesitaría hasta un millón de comparaciones y la binaria, 20. Ese es el poder de descartar la mitad en cada paso, y la razón de que valga la pena mantener el catálogo ordenado.

### Práctica (en la terminal): Prepara la carpeta del curso y cuenta comparaciones en el catálogo

Vas a crear la carpeta `algoritmos`, con un entorno virtual (*virtual environment*) de Python, una instalación aparte que no toca la del sistema, y el archivo `catalogo.py` con los 200 productos de Tienda Ejemplo, que usan las prácticas de todo el curso. Después vas a contar las comparaciones de las dos búsquedas y a medir su tiempo. Necesitas Python 3.10 o más reciente.

```
# Windows (PowerShell)
mkdir $HOME\algoritmos
cd $HOME\algoritmos
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib

# macOS y Linux
mkdir -p ~/algoritmos
cd ~/algoritmos
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
```

1. Guarda este módulo como `catalogo.py`. Los precios salen de una semilla, así que son los mismos del curso [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/01-el-trabajo-de-los-datos.html):

```
"""El catálogo de Tienda Ejemplo para el curso «Algoritmos y estructuras de datos».

Son los 200 productos de la tienda (SKU-00001 a SKU-00200), los mismos del curso Ingeniería de datos:
salen de la misma semilla, así que los precios coinciden. Todo es inventado.
Uso: from catalogo import catalogo, MUESTRA
"""
import random

CATEGORIAS = {"Hogar": (8, 90), "Cocina": (5, 70), "Electrónica": (15, 400),
              "Papelería": (2, 25), "Deportes": (10, 150), "Juguetes": (6, 80)}
ARTICULOS = {"Hogar": ["Lámpara de mesa", "Cojín", "Cortina", "Espejo", "Reloj de pared", "Alfombra"],
             "Cocina": ["Sartén", "Olla", "Juego de cuchillos", "Tabla de picar", "Cafetera", "Licuadora"],
             "Electrónica": ["Audífonos", "Parlante", "Cargador", "Teclado", "Mouse", "Cámara web"],
             "Papelería": ["Cuaderno", "Set de lápices", "Agenda", "Marcadores", "Carpeta", "Calculadora"],
             "Deportes": ["Balón", "Mat de yoga", "Botella", "Mancuernas", "Cuerda", "Mochila"],
             "Juguetes": ["Rompecabezas", "Bloques", "Peluche", "Juego de mesa", "Pelota", "Muñeco"]}

# La muestra de 8 productos que se ordena y se busca en los capítulos (en orden de SKU).
MUESTRA = ["SKU-00017", "SKU-00040", "SKU-00061", "SKU-00072",
           "SKU-00088", "SKU-00102", "SKU-00136", "SKU-00175"]

def catalogo(semilla=42):
    """Devuelve la lista de productos (sku, nombre, categoria, precio), ordenada por SKU."""
    rng = random.Random(semilla)
    productos, n = [], 1
    for cat, (lo, hi) in CATEGORIAS.items():
        for k in range(200 // len(CATEGORIAS) + (2 if cat == "Hogar" else 0)):
            nombre = f"{ARTICULOS[cat][k % 6]} modelo {chr(65 + k // 6)}"
            precio = round(round(lo * (hi / lo) ** rng.random()) - 0.10, 2)
            productos.append((f"SKU-{n:05d}", nombre, cat, max(precio, 1.90)))
            n += 1
    return productos

if __name__ == "__main__":
    productos = catalogo()
    print(len(productos), "productos; los primeros tres:")
    for p in productos[:3]:
        print(" ", p)
    por_sku = dict((p[0], p) for p in productos)
    print("La muestra:")
    for sku in MUESTRA:
        print(" ", por_sku[sku])
```

2. Guarda este programa como `busqueda.py`:

```
"""Búsqueda lineal frente a búsqueda binaria en el catálogo de Tienda Ejemplo.

Cuenta comparaciones (el costo del modelo RAM) y mide el tiempo con timeit.
Uso: python busqueda.py
"""
import bisect
import timeit
from catalogo import catalogo

def lineal(skus, x):
    """Devuelve (posición o -1, comparaciones)."""
    for i, s in enumerate(skus):
        if s == x:
            return i, i + 1
    return -1, len(skus)

def binaria(skus, x):
    """skus ordenada. Invariante: si x está, está en skus[lo:hi]."""
    lo, hi, comps = 0, len(skus), 0
    while lo < hi:
        mid = (lo + hi) // 2
        comps += 1
        if skus[mid] < x:
            lo = mid + 1
        elif skus[mid] > x:
            hi = mid
        else:
            return mid, comps
    return -1, comps

miles = lambda n: f"{n:_}".replace("_", ".")
skus = [p[0] for p in catalogo()]
print("Catálogo:", len(skus), "productos")
for x in ["SKU-00017", "SKU-00136", "SKU-00999"]:
    print(f"  {x}: lineal {lineal(skus, x)[1]:3} comparaciones, binaria {binaria(skus, x)[1]}")
peor_lin = max(lineal(skus, x)[1] for x in skus)
peor_bin = max(binaria(skus, x)[1] for x in skus + ["SKU-00000", "SKU-99999"])
medio_lin = sum(lineal(skus, x)[1] for x in skus) / len(skus)
print(f"Peor caso: lineal {peor_lin}, binaria {peor_bin}. Caso medio de la lineal: {medio_lin}")

print("\n        n    lineal  binaria  ⌊log2 n⌋+1   tiempo lineal   tiempo binaria")
for n in [1_000, 10_000, 100_000, 1_000_000]:
    grande = [f"SKU-{i:07d}" for i in range(1, n + 1)]
    falta = "SKU-0000000"                       # menor que todos: no está
    t_lin = min(timeit.repeat(lambda: falta in grande, number=5, repeat=3)) / 5
    t_bin = min(timeit.repeat(lambda: bisect.bisect_left(grande, falta), number=20000, repeat=3)) / 20000
    print(f"{miles(n):>9}  {miles(lineal(grande, falta)[1]):>8}  {binaria(grande, falta)[1]:>7}  {n.bit_length():>10}"
          f"   {t_lin * 1e6:10.1f} µs   {t_bin * 1e6:10.3f} µs")
```

3. Corre los dos programas:

```
# Windows (PowerShell)
python catalogo.py
python busqueda.py

# macOS y Linux
python3 catalogo.py
python3 busqueda.py
```

**Qué observar:** `catalogo.py` muestra el «Reloj de pared modelo C» (`SKU-00017`) a 13,9 USD y los otros siete productos de la muestra. En `busqueda.py`, `SKU-00136` cuesta 136 comparaciones a la lineal y 6 a la binaria, como en la figura; el peor caso es 200 contra 8 y el caso medio de la lineal, 100,5. En la tabla, la columna de la lineal crece como $n$ y la de la binaria coincide con $\lfloor \log_2 n \rfloor + 1$: 10, 14, 17 y 20. Los tiempos dependen de tu máquina, pero el de la lineal se multiplica por unos 10 en cada fila y el de `bisect` casi no cambia.

## Notación asintótica: O, Ω, Θ, o pequeña y ω, con sus definiciones formales

Decir «la búsqueda lineal cuesta $a\,n + b$» es exacto pero incómodo: $a$ y $b$ dependen de la máquina, y lo que importa es la forma del crecimiento. La **notación asintótica** (*asymptotic notation*) guarda la forma y descarta dos cosas: las constantes que multiplican y lo que pasa con $n$ pequeños. La introdujeron Paul Bachmann (1894) y Edmund Landau (1909) en teoría de números, y Knuth fijó en 1976 su uso en computación, con la Ω y la Θ que siguen.

En lo que sigue, $f$ y $g$ son funciones de los naturales en los reales, positivas a partir de algún $n$.

**Definición 1.3** (las cinco notaciones)

- $f(n) = O(g(n))$, **O grande** (*big O*), si existen $c > 0$ y $n_0$ tales que $0 \le f(n) \le c\,g(n)$ para todo $n \ge n_0$. Es una cota superior.
- $f(n) = \Omega(g(n))$, **omega grande** (*big Omega*), si existen $c > 0$ y $n_0$ tales que $0 \le c\,g(n) \le f(n)$ para todo $n \ge n_0$. Es una cota inferior.
- $f(n) = \Theta(g(n))$, **theta** (*big Theta*), si existen $c_1, c_2 > 0$ y $n_0$ tales que $c_1 g(n) \le f(n) \le c_2 g(n)$ para todo $n \ge n_0$. Es una cota ajustada: $f$ y $g$ crecen al mismo ritmo.
- $f(n) = o(g(n))$, **o pequeña** (*little o*), si para **todo** $c > 0$ existe $n_0$ tal que $0 \le f(n) < c\,g(n)$ para todo $n \ge n_0$. $f$ crece estrictamente más despacio.
- $f(n) = \omega(g(n))$, **omega pequeña** (*little omega*), si para todo $c > 0$ existe $n_0$ tal que $0 \le c\,g(n) < f(n)$ para todo $n \ge n_0$. $f$ crece estrictamente más rápido.

La diferencia entre $O$ y $o$ está en el cuantificador: en $O$ basta **una** constante; en $o$, la desigualdad vale para **todas**, por pequeñas que sean. Así, $2n = O(n)$ pero $2n \ne o(n)$; en cambio $n = o(n^2)$.

*Diagrama: **Qué dice $f(n) = \Theta(g(n))$.** La curva $f(n) = 3n^2 + 10n + 5$ (morada) queda atrapada entre $c_1 g(n) = 3n^2$ (azul, abajo) y $c_2 g(n) = 18n^2$ (azul, arriba) a partir de $n_0 = 1$, la línea punteada. Antes de $n_0$ puede pasar cualquier cosa; la notación solo habla de lo que ocurre de ahí en adelante. A la derecha, las cinco notaciones como comparaciones entre ritmos de crecimiento: $O$ es como $\le$, $\Omega$ como $\ge$, $\Theta$ como $=$, $o$ como $<$ y $\omega$ como $>$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-5))

**Ejemplo 1.4**. $T(n) = 3n^2 + 10n + 5 = \Theta(n^2)$. Para $n \ge 1$ vale $n \le n^2$ y $1 \le n^2$, así que

$$
3n^2 \;\le\; 3n^2 + 10n + 5 \;\le\; 3n^2 + 10n^2 + 5n^2 = 18n^2.
$$

Sirven $c_1 = 3$, $c_2 = 18$ y $n_0 = 1$. En cambio $T(n) \ne O(n)$: si existiera $c$ con $3n^2 \le T(n) \le c\,n$ para $n$ grande, sería $3n \le c$ para todo $n$ grande, lo que es falso.

El signo $=$ en $f(n) = O(g(n))$ es un abuso de notación: $O(g(n))$ es en realidad un **conjunto** de funciones, y lo correcto sería $f \in O(g)$. La costumbre se mantiene porque es cómoda, pero tiene una consecuencia: la igualdad no es simétrica. $n = O(n^2)$ es cierto y $n^2 = O(n)$, falso.

En la práctica, muchas comparaciones se resuelven con límites.

**Proposición 1.5** (criterio del límite). Si existe $L = \lim_{n\to\infty} f(n)/g(n)$ (finito o infinito), entonces: si $0 < L < \infty$, $f = \Theta(g)$; si $L = 0$, $f = o(g)$; si $L = \infty$, $f = \omega(g)$.

**Demostración · [Proposición 1.5](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#a1-limites).** Si $0 < L < \infty$, por la definición de límite con $\varepsilon = L/2$ hay un $n_0$ a partir del cual $L/2 \le f(n)/g(n) \le 3L/2$; multiplicando por $g(n) > 0$ se obtiene $\Theta$ con $c_1 = L/2$ y $c_2 = 3L/2$. Si $L = 0$, para cada $c > 0$ hay un $n_0$ a partir del cual $f(n)/g(n) < c$, que es la definición de $o$. Si $L = \infty$, para cada $c > 0$ hay un $n_0$ a partir del cual $f(n)/g(n) > c$, que es la de $\omega$. $\blacksquare$

∎

Dos consecuencias que se usan todo el tiempo. Primera, **la base del logaritmo no importa**: como $\log_a n = \log_b n / \log_b a$, el cociente es la constante $1/\log_b a$ y $\log_a n = \Theta(\log_b n)$. Por eso se escribe $O(\log n)$ sin base. Segunda, para cualquier $k$ y cualquier $\varepsilon > 0$, $\log^k n = o(n^\varepsilon)$ y $n^k = o(2^n)$: los logaritmos pierden contra cualquier potencia, y las potencias, contra cualquier exponencial (se ve aplicando la regla de L'Hôpital $k$ veces al cociente).

Con esta notación, la búsqueda lineal es $\Theta(n)$ en el peor caso y la binaria, $\Theta(\log n)$. Decir «la búsqueda lineal es $O(n^2)$» también es cierto, pero no sirve: una cota superior holgada no informa. Cuando se pueda, se da la cota ajustada.

## Las clases de crecimiento: constante, logarítmica, lineal, n log n, cuadrática y exponencial

Casi todos los algoritmos del curso caen en una de seis familias. Conviene conocerlas por su nombre y por un ejemplo de la tienda:

| Clase | Nombre | Ejemplo en la tienda |
|---|---|---|
| $\Theta(1)$ | constante | leer el precio del producto en la posición $i$ |
| $\Theta(\log n)$ | logarítmica | búsqueda binaria de un SKU |
| $\Theta(n)$ | lineal | sumar el valor del inventario; búsqueda lineal |
| $\Theta(n \log n)$ | casi lineal | ordenar el catálogo por precio (capítulos 2 y 3) |
| $\Theta(n^2)$ | cuadrática | comparar cada producto con todos para hallar duplicados |
| $\Theta(2^n)$ | exponencial | probar todos los subconjuntos de productos para un combo (capítulo 14) |

Los números muestran por qué la clase importa más que cualquier constante. Suponiendo $10^9$ operaciones por segundo, un orden de magnitud razonable para una computadora actual:

| $n$ | $\log_2 n$ | $n \log_2 n$ | $n^2$ | $2^n$ |
|---|---|---|---|---|
| 10 | 3,3 | 33 | 100 | 1.024 |
| 200 | 7,6 | 1.529 | 40.000 | $1{,}6 \times 10^{60}$ |
| 1.000.000 | 19,9 | $2 \times 10^7$ (0,02 s) | $10^{12}$ (17 minutos) | un número de 301.030 cifras |

Con 200 productos, el algoritmo exponencial ya necesitaría más operaciones que átomos hay en la Tierra (unos $10^{50}$). Con un millón, el cuadrático tarda 17 minutos y el $n \log n$, dos centésimas de segundo.

*Diagrama: **Seis clases de crecimiento.** A la izquierda, las curvas de $1$, $\log_2 n$, $n$, $n\log_2 n$, $n^2$ y $2^n$ para $n$ de 1 a 16, en escala normal: la exponencial se dispara enseguida. A la derecha, las mismas funciones en escala logarítmica para $n$ hasta un millón, con una franja que marca un segundo de trabajo a $10^9$ operaciones por segundo: la exponencial la cruza antes de $n = 30$; la cuadrática, cerca de $n = 31.600$; $n\log n$ y las demás no la alcanzan.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-diagrama-6))

> **Laboratorio interactivo: Carrera de curvas: mueve n y mira cómo n², n log n y 2ⁿ se separan; superpón el tiempo medido en tu navegador**
>
> Mueve $n$ y mira la cuenta de operaciones de cada clase; cambia a escala logarítmica para ver todas a la vez. Después pulsa «Medir en mi navegador»: tu navegador corre de verdad un algoritmo de cada clase para varios $n$, y sus tiempos se dibujan como puntos sobre la curva que predice el análisis.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#01-lab-2

## Medir de verdad: cuándo la constante y la caché pesan más que la O (la caché por dentro está en Arquitectura del computador)

La notación asintótica descarta constantes a propósito, y a veces esas constantes deciden. Un algoritmo que hace $100\,n$ operaciones es $\Theta(n)$ y uno que hace $n^2$ es $\Theta(n^2)$, pero para $n < 100$ el cuadrático hace menos trabajo. Por eso las bibliotecas de ordenamiento cambian a un algoritmo cuadrático, la inserción, cuando el trozo a ordenar es pequeño (capítulo 3), y por eso Python multiplica enteros con el método de la escuela hasta que pasan de cierto tamaño (capítulo 2).

La otra gran diferencia entre el modelo y la realidad es la memoria. El modelo RAM supone que leer cualquier celda cuesta lo mismo. En un procesador real, leer un dato que está en la **memoria caché** (*cache*), una memoria pequeña y rápida pegada al procesador, cuesta del orden de un nanosegundo; traerlo de la memoria principal cuesta del orden de cien. Y la caché no trae un dato suelto, sino una **línea de caché** (*cache line*) entera, típicamente de 64 bytes con los vecinos: recorrer un arreglo en orden aprovecha cada línea que se trae; saltar al azar la desperdicia. Cómo está construida la caché y por qué funciona así es tema de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/temario.html).

### Práctica (en la terminal): Mismas operaciones, distinto tiempo: la caché en acción

Vas a sumar los mismos números de dos maneras: leyéndolos en orden y en un orden al azar. Las dos hacen $n$ lecturas y $n$ sumas, así que para el modelo RAM cuestan lo mismo. Entra a `algoritmos` y activa el entorno, como en la práctica anterior.

1. Guarda este programa como `cache.py`:

```
"""La misma cantidad de operaciones, distinto tiempo: recorrer la memoria en orden o saltando.

Suma n números leyéndolos en orden y en un orden al azar. Las dos sumas hacen n lecturas y n sumas:
el modelo RAM dice que cuestan lo mismo. Uso: python cache.py
"""
import time
import numpy as np

rng = np.random.default_rng(42)
print("         n   en orden   al azar   al azar / en orden")
for n in [10_000, 100_000, 1_000_000, 10_000_000, 30_000_000]:
    a = rng.random(n)
    en_orden = np.arange(n)
    al_azar = rng.permutation(n)
    tiempos = []
    for indices in (en_orden, al_azar):
        mejor = float("inf")
        for _ in range(5):
            t0 = time.perf_counter()
            a[indices].sum()                      # n lecturas y n sumas, en uno u otro orden
            mejor = min(mejor, time.perf_counter() - t0)
        tiempos.append(mejor / n * 1e9)           # nanosegundos por elemento
    print(f"{n:>10_}".replace("_", ".") + f"   {tiempos[0]:5.2f} ns   {tiempos[1]:5.2f} ns   {tiempos[1] / tiempos[0]:8.1f}")
```

2. Córrelo (usa alrededor de 1 GB de memoria en la última fila; si tu equipo tiene poca, borra el `30_000_000`):

```
# Windows (PowerShell)
python cache.py

# macOS y Linux
python3 cache.py
```

**Qué observar:** con 10.000 números las dos columnas son casi iguales: todo cabe en la caché. A medida que $n$ crece, el orden al azar se vuelve más lento por elemento, y con decenas de millones suele tardar entre 3 y 5 veces más (en la máquina donde se probó, 3,9 veces). El número exacto depende del procesador. Los dos recorridos son $\Theta(n)$ y hacen exactamente las mismas operaciones: la diferencia es una constante que el modelo RAM no ve, y que en la práctica puede pesar más que pasar de $n$ a $n \log n$.

La lección no es que el análisis asintótico falle, sino que responde a una pregunta precisa: cómo crece el costo cuando $n$ crece. Para elegir entre dos algoritmos de la misma clase, o para $n$ pequeños, hay que medir. El buen hábito es el de la práctica: analizar primero, medir después, y explicar la diferencia cuando la haya.

> **Un caso real.** En 2006, Joshua Bloch, entonces en Google, contó que la búsqueda binaria de la biblioteca estándar de Java, `Arrays.binarySearch`, tenía un error que había pasado nueve años sin detectarse. La línea `int mid = (low + high) / 2;` es correcta en el papel, pero con listas de más de unos mil millones de elementos la suma `low + high` desborda (*overflow*) el máximo de un entero de 32 bits y se vuelve negativa. El mismo error estaba en el ordenamiento por mezcla (*mergesort*, capítulo 2) de la biblioteca y en el libro *Programming Pearls* de Jon Bentley, de donde salió el código. La corrección es calcular `low + (high - low) / 2`. En Python no pasa, porque sus enteros no tienen tamaño fijo, pero en C, C++, Java o Go sí. La demostración del [Teorema 1.1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html#a1-binaria) trabaja con números matemáticos; el programa, con enteros de máquina, y la prueba solo vale si el modelo coincide con la máquina.

> **En la práctica.** **El equipo del buscador de la tienda.** Cuando el catálogo pasó de unas decenas a 200 productos, el equipo del buscador midió la búsqueda lineal y decidió no cambiar nada: 200 comparaciones tardan microsegundos. Lo que sí cambió fue la regla de trabajo: toda búsqueda nueva se analiza antes de programarse («¿cuántas comparaciones hace en el peor caso si el catálogo llega a un millón?») y se mide después con datos reales. En bases de datos, la búsqueda binaria vive dentro de los índices (en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)); en Python, en el módulo `bisect`; en C++, en `std::lower_bound`, y en `git bisect`, que busca qué versión guardada del historial (*commit*) introdujo un error partiendo el historial por la mitad.

## La idea clave

Un algoritmo es una receta precisa que resuelve **todas** las instancias de un problema, y se juzga por dos preguntas. ¿Es correcto? Se demuestra con un **invariante de ciclo**: vale al inicio, se mantiene en cada vuelta y, junto con la condición de salida, implica el resultado; una variante que baja garantiza que termina. ¿Cuánto tarda? Se cuenta en el **modelo RAM**, en el peor caso, y se expresa con la notación asintótica, que guarda la forma del crecimiento y descarta las constantes. La búsqueda binaria, $\Theta(\log n)$, encuentra un SKU entre 200 en 8 comparaciones y entre un millón en 20; la lineal, $\Theta(n)$, necesita hasta 200 y un millón. Y cuando dos algoritmos están en la misma clase, o $n$ es pequeño, deciden las constantes y la caché: hay que medir.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un problema y una instancia?**
  Respuesta: El problema es la relación pedida entre entradas y salidas para todos los casos («dado un catálogo y un SKU, devolver su posición»); una instancia es un caso concreto (este catálogo y `SKU-00136`). Un algoritmo resuelve el problema si acierta en todas las instancias.
- **¿Por qué la búsqueda binaria necesita que la lista esté ordenada?**
  Respuesta: Porque descarta la mitad izquierda cuando el elemento del medio es menor que $x$, y eso solo es válido si todo lo que está a su izquierda es aún menor. En la demostración, es el paso de mantenimiento el que usa el orden.
- **¿Qué tres cosas se prueban con un invariante de ciclo, y para qué sirve la variante?**
  Respuesta: Que vale al inicio, que se mantiene en cada vuelta y que al terminar implica el resultado. La variante, un natural que baja estrictamente en cada vuelta, garantiza que el ciclo termina.
- **¿Cuántas comparaciones hace como máximo la búsqueda binaria con 1.000 elementos? ¿Y con 1.024?**
  Respuesta: $\lfloor \log_2 1000 \rfloor + 1 = 9 + 1 = 10$ y $\lfloor \log_2 1024 \rfloor + 1 = 10 + 1 = 11$.
- **¿Es cierto que $5n + 3 = O(n^2)$? ¿Y que $5n + 3 = \Theta(n^2)$?**
  Respuesta: La primera sí (para $n \ge 1$, $5n + 3 \le 8n^2$); la segunda no, porque $(5n+3)/n^2 \to 0$: es $o(n^2)$, no $\Theta(n^2)$.
- **Si dos recorridos de un arreglo hacen las mismas operaciones, ¿por qué uno puede ser cuatro veces más lento?**
  Respuesta: Porque el modelo RAM cuenta operaciones, no dónde están los datos: el recorrido en orden aprovecha las líneas de caché que trae la memoria, y el recorrido al azar las desperdicia y espera a la memoria principal en casi cada lectura.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda por interpolación y en qué condiciones hace $O(\log \log n)$ comparaciones en promedio?
   Pista: busca «interpolation search average case log log n».
2. ¿Qué es la búsqueda exponencial (*galloping search*) y por qué conviene cuando no se sabe el tamaño de la lista?
   Pista: busca «exponential search Bentley Yao 1976».
3. ¿Qué diferencia hay entre el modelo RAM y el modelo de memoria externa de Aggarwal y Vitter, y qué costo cuenta cada uno?
4. ¿Qué significa que un algoritmo sea *cache-oblivious* y quién propuso la idea?
   Pista: busca «cache-oblivious algorithms Frigo Leiserson 1999».
5. ¿Qué es la lógica de Hoare y qué significa la tripla $\{P\}\,C\,\{Q\}$?
   Pista: busca «Hoare logic triple precondition postcondition».

## Para saber más

### Para saber más

- [Algorithms, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/) · libro gratuito de la Universidad de Illinois, con capítulos sobre recursión, invariantes y análisis, en inglés
- [MIT 6.006, Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) · el curso del MIT con videos y apuntes, en inglés
- [Nearly All Binary Searches and Mergesorts are Broken](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) · el artículo de Joshua Bloch sobre el error de la búsqueda binaria de Java, en inglés
- [El módulo bisect de Python](https://docs.python.org/3/library/bisect.html) · la búsqueda binaria de la biblioteca estándar, en inglés
