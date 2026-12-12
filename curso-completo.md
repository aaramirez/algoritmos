# Algoritmos y estructuras de datos

> Ordenar, buscar, grafos y complejidad, con animaciones que se ejecutan paso a paso: análisis asintótico, divide y vencerás, tablas hash, árboles balanceados, montículos, recorridos y caminos mínimos, algoritmos voraces, programación dinámica y búsqueda en cadenas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/algoritmos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Medir y dividir

Cómo se sabe que un algoritmo es correcto y cuánto tarda, y la primera gran técnica: partir el problema en pedazos.

### 01. Qué es un algoritmo y cómo se mide

Corrección con invariantes, el modelo de costo y la notación O, Ω y Θ para comparar algoritmos sin cronómetro.

- Un algoritmo como receta precisa: entrada, salida y pasos sin ambigüedad
- Búsqueda lineal frente a búsqueda binaria en el catálogo de la tienda
- Demostrar que es correcto: invariantes de ciclo con inicio, mantenimiento y terminación
- El modelo RAM: contar operaciones en lugar de segundos
- Peor caso, mejor caso y caso medio
- Notación asintótica: O, Ω, Θ, o pequeña y ω, con sus definiciones formales
- Las clases de crecimiento: constante, logarítmica, lineal, n log n, cuadrática y exponencial
- Medir de verdad: cuándo la constante y la caché pesan más que la O (la caché por dentro está en Arquitectura del computador)

**Laboratorios**

- Adivina el número: la búsqueda binaria contra la lineal, con el contador de comparaciones
- Carrera de curvas: mueve n y mira cómo n², n log n y 2ⁿ se separan; superpón el tiempo medido en tu navegador
- Invariante en vivo: ejecuta la búsqueda binaria y mira la propiedad que se mantiene en cada vuelta

**La idea clave:** Un algoritmo se juzga por cómo crece su costo con el tamaño de la entrada, y se demuestra correcto con un invariante.

### 02. Recursión y divide y vencerás

Partir, resolver y combinar: mergesort, Karatsuba, el par de puntos más cercano y cómo se analizan con recurrencias.

- Recursión: caso base, llamada recursiva y la pila de llamadas
- El esquema de divide y vencerás: dividir, conquistar y combinar
- Mergesort y su recurrencia T(n) = 2T(n/2) + n
- Resolver recurrencias: árbol de recursión, sustitución y el teorema maestro aplicado (la demostración está en Matemáticas discretas)
- Multiplicar enteros grandes con Karatsuba; Strassen para matrices, en una sección
- El par de puntos más cercano en O(n log n)
- Selección del k-ésimo elemento en tiempo lineal: la mediana de medianas

**Laboratorios**

- Árbol de recursión de mergesort: mira las llamadas abrirse y combinarse, con el trabajo de cada nivel
- Teorema maestro interactivo: mueve a, b y f(n) y mira qué nivel del árbol domina el costo
- Puntos más cercanos: dibuja puntos y mira la franja central que evita comparar todos contra todos

**La idea clave:** Si el problema se parte en pedazos iguales y combinarlos es barato, el costo total lo dicta una recurrencia.

### 03. Ordenamiento

Inserción, mergesort, quicksort y heapsort, la cota inferior por comparaciones y los ordenamientos lineales.

- Por qué ordenar: buscar, agrupar y detectar duplicados en el catálogo
- Inserción, selección y burbuja: los cuadráticos y cuándo la inserción gana
- Quicksort: partición de Lomuto y de Hoare, peor caso y pivote aleatorio con tiempo esperado O(n log n)
- Estabilidad y ordenar en el lugar
- La cota inferior Ω(n log n) para ordenar por comparaciones: el árbol de decisión
- Ordenar sin comparar: conteo, radix y cubetas
- Lo que usan los lenguajes: Timsort, introsort y pdqsort

**Laboratorios**

- Ocho algoritmos en paralelo: elige datos al azar, casi ordenados o invertidos y mira cuál termina primero
- Quicksort con pivote malo: ordena una lista ya ordenada con el primer elemento como pivote y luego con uno al azar
- Árbol de decisión: ordena tres elementos y cuenta las hojas que obligan a log₂(n!) comparaciones

**La idea clave:** Ningún ordenamiento por comparaciones baja de n log n; para ir más rápido hay que saber algo más de las llaves.

## Parte 2 · Estructuras de datos

La forma en que se guardan los datos decide qué operaciones son baratas: listas, tablas hash, árboles y montículos.

### 04. Arreglos, listas, pilas y colas

Tipos abstractos de datos y sus implementaciones: arreglos dinámicos, listas enlazadas, pilas, colas y deques.

- Tipo abstracto frente a implementación: qué promete y cómo lo cumple
- El arreglo: acceso en tiempo constante y memoria contigua
- El arreglo dinámico: duplicar al llenarse y el costo amortizado constante (el análisis amortizado a fondo está en Algoritmos avanzados)
- Listas enlazadas simples y dobles, y el nodo centinela
- Pilas: deshacer, paréntesis balanceados y evaluar expresiones
- Colas y colas circulares: los pedidos de la tienda en orden de llegada
- Deques y la ventana deslizante

**Laboratorios**

- Arreglo o lista: inserta al principio, al final y en medio, y compara cuántos elementos se mueven y cuántos punteros cambian
- Lista enlazada: inserta y borra nodos, con y sin centinela, y mira los casos especiales que desaparecen
- Pila de paréntesis: escribe una expresión y mira la pila decidir si está balanceada

**La idea clave:** Elegir una estructura es elegir qué operación será barata y cuál será cara.

### 05. Tablas hash

Buscar en tiempo constante esperado: funciones hash, colisiones, encadenamiento, direccionamiento abierto y redimensionado.

- El diccionario: insertar, buscar y borrar por llave
- Funciones hash: división, multiplicación y hash de cadenas
- Colisiones inevitables: la paradoja del cumpleaños (la probabilidad está en Matemáticas discretas)
- Encadenamiento y su análisis con el factor de carga
- Direccionamiento abierto: sondeo lineal, cuadrático y doble hash; el agrupamiento
- Redimensionar y rehacer la tabla
- Conjuntos y diccionarios de Python por dentro (hashing universal, cuckoo y filtros de Bloom están en Algoritmos avanzados)

**Laboratorios**

- Tabla hash en vivo: inserta los productos de la tienda y mira las colisiones con encadenamiento y con sondeo lineal
- Mueve el factor de carga de 0,1 a 0,95 y mira crecer las comparaciones por búsqueda contra la fórmula

**La idea clave:** Una buena función hash reparte las llaves al azar, y la tabla cambia de tamaño antes de llenarse.

### 06. Árboles binarios de búsqueda y árboles balanceados

Recorridos, árboles binarios de búsqueda, rotaciones, árboles AVL y rojinegros, y el *trie* del autocompletado.

- Árboles con raíz: altura, profundidad y recorridos en preorden, inorden y postorden
- El árbol binario de búsqueda: buscar, insertar, borrar y el sucesor
- El problema: llaves en orden producen una lista con forma de árbol
- Rotaciones y árboles AVL
- Árboles rojinegros y por qué los usan las bibliotecas estándar
- Árboles B en una sección: muchos hijos por nodo para leer menos del disco (los índices de las bases de datos están en Bases de datos)
- *Tries*: el autocompletado del buscador de la tienda

**Laboratorios**

- Inserta llaves en orden y al azar y compara la altura del árbol sin balancear y del AVL
- Rotaciones paso a paso: provoca un desbalance y mira la rotación simple o doble que lo arregla
- Autocompletado: escribe letra por letra y mira el camino en el *trie* y las palabras que quedan

**La idea clave:** Un árbol balanceado garantiza altura logarítmica, y con ella búsquedas, inserciones y borrados en O(log n).

### 07. Montículos y colas de prioridad

El montículo binario en un arreglo, subir y hundir, heapsort, construir en tiempo lineal y los problemas de los k mejores.

- La cola de prioridad: siempre atender primero al más urgente
- El montículo binario guardado en un arreglo
- Subir y hundir: insertar y extraer en O(log n)
- Construir un montículo en tiempo lineal: la demostración
- Heapsort
- Los k productos más vendidos y la mediana en línea con dos montículos
- Más allá del binario: montículos d-arios, y los de Fibonacci en una línea (están en Algoritmos avanzados)

**Laboratorios**

- Montículo doble vista: mira el árbol y el arreglo a la vez mientras insertas y extraes
- Construir de abajo hacia arriba frente a insertar uno por uno: cuenta los intercambios

**La idea clave:** Un montículo no ordena todo: mantiene a la vista solo al mínimo, y por eso es tan barato.

## Parte 3 · Grafos

Redes de calles, de productos o de dependencias: recorrerlas, encontrar caminos mínimos y conectarlas al menor costo.

### 08. Representar y recorrer grafos

Listas y matrices de adyacencia, búsqueda en anchura y en profundidad, orden topológico y componentes fuertemente conexas.

- Grafos como modelo: la red de recomendaciones de la tienda (la teoría de grafos está en Matemáticas discretas)
- Lista de adyacencia frente a matriz de adyacencia
- Búsqueda en anchura (BFS): distancias en número de saltos
- Búsqueda en profundidad (DFS): tiempos de descubrimiento y de fin, y la clasificación de aristas
- Orden topológico de un grafo dirigido acíclico
- Componentes fuertemente conexas: los algoritmos de Kosaraju y de Tarjan
- Grafos bipartitos y detección de ciclos

**Laboratorios**

- BFS y DFS lado a lado: dibuja un grafo y mira las dos fronteras avanzar, con la cola y la pila a la vista
- Orden topológico: arma las dependencias de un pedido y mira el orden en que se pueden preparar
- Componentes fuertemente conexas: mira las dos pasadas de Kosaraju colorear el grafo

**La idea clave:** BFS y DFS recorren cualquier grafo en O(V + E), y casi todo algoritmo de grafos es uno de los dos con algo agregado.

### 09. Caminos mínimos

Dijkstra, Bellman-Ford, Floyd-Warshall y A*, con sus demostraciones de corrección y su costo.

- El problema: la ruta de reparto más corta
- Relajación y la propiedad de subestructura óptima
- Dijkstra con una cola de prioridad y su demostración de corrección
- Pesos negativos: Bellman-Ford y la detección de ciclos negativos
- Caminos mínimos en un grafo acíclico en tiempo lineal
- Todos los pares: Floyd-Warshall
- A*: Dijkstra con una brújula, y cuándo la heurística es admisible
- Dónde se usan: mapas, enrutadores y videojuegos (el enrutamiento de Internet está en Redes de computadoras)

**Laboratorios**

- Mapa de reparto: elige origen y destino y mira a Dijkstra expandir nodos, con las distancias tentativas
- Dijkstra frente a A*: el mismo mapa, con el número de nodos que explora cada uno
- Pon una arista negativa y mira a Dijkstra equivocarse y a Bellman-Ford acertar

**La idea clave:** Todos los algoritmos de caminos mínimos relajan aristas; difieren en el orden en que lo hacen.

### 10. Árboles generadores mínimos y unión-búsqueda

Conectar todo al menor costo con Kruskal y Prim, la propiedad del corte y la estructura de unión-búsqueda.

- El problema: tender la red de bodegas al menor costo
- La propiedad del corte y la del ciclo
- El algoritmo de Kruskal
- Unión-búsqueda con unión por rango y compresión de caminos (la cota de la inversa de Ackermann está en Algoritmos avanzados)
- El algoritmo de Prim con un montículo
- Borůvka, en una sección, y por qué se paraleliza bien
- Agrupamiento con un árbol generador: cortar las aristas más largas

**Laboratorios**

- Kruskal y Prim en el mismo grafo: mira crecer un bosque y un árbol hasta dar el mismo costo
- Kruskal con unión-búsqueda: mira cada arista preguntar si sus extremos ya están conectados y cuáles se rechazan por cerrar un ciclo

**La idea clave:** Agregar siempre la arista más barata que cruza un corte nunca es un error: esa es la propiedad del corte.

## Parte 4 · Diseñar algoritmos

Técnicas para inventar algoritmos nuevos, y qué hacer cuando ninguna técnica da un algoritmo rápido.

### 11. Algoritmos voraces

Elegir lo mejor de cada momento y demostrar que no se pierde nada: selección de actividades, códigos de Huffman y el argumento de intercambio.

- La idea voraz y cuándo falla: el cambio de monedas con monedas raras
- Selección de actividades: los turnos del almacén
- Demostrar un algoritmo voraz: el argumento de intercambio y el de mantenerse adelante
- Planificar tareas con plazos y minimizar el retraso
- Códigos de Huffman como algoritmo voraz (la codificación está en Teoría de la información)
- La mochila fraccionaria
- Matroides, en una sección: por qué lo voraz funciona donde funciona

**Laboratorios**

- Selección de actividades: arrastra intervalos y compara cuatro reglas voraces; solo una siempre gana
- Árbol de Huffman: escribe un texto y mira cómo se arma el árbol y cuántos bits ahorra

**La idea clave:** Un algoritmo voraz es correcto solo si se demuestra que la elección local puede extenderse a una solución óptima.

### 12. Programación dinámica

Subproblemas que se repiten: memoización, tablas, la mochila, la distancia de edición y la subsecuencia común más larga.

- Fibonacci ingenuo frente a memoizado: el árbol que se poda
- Los dos ingredientes: subestructura óptima y subproblemas superpuestos
- De arriba hacia abajo y de abajo hacia arriba
- Cortar varillas y la mochila 0-1: repartir el presupuesto de publicidad
- Subsecuencia común más larga y distancia de edición: el corrector del buscador
- Subsecuencia creciente más larga en O(n log n)
- Multiplicación de cadenas de matrices y el intervalo como subproblema
- Reconstruir la solución, no solo su valor (las aplicaciones en decisiones están en Investigación de operaciones)

**Laboratorios**

- Tabla de la mochila: mira llenarse celda por celda y la flecha que dice de dónde sale cada valor
- Distancia de edición: escribe dos palabras y mira la tabla y la secuencia de cambios que las une
- Memoización: el árbol de llamadas de Fibonacci con y sin caché, con el contador de llamadas

**La idea clave:** Si los subproblemas se repiten, resuélvelos una vez y guarda la respuesta: eso es programación dinámica.

### 13. Búsqueda en cadenas

Encontrar un patrón en un texto: fuerza bruta, Rabin-Karp con *hash* rodante, KMP y Boyer-Moore.

- El problema: buscar una palabra en las descripciones del catálogo
- Fuerza bruta y su peor caso
- Rabin-Karp: el *hash* rodante y los falsos positivos
- Knuth-Morris-Pratt: la función de prefijos para no retroceder nunca
- Boyer-Moore: comparar de derecha a izquierda y saltar
- Lo que usan `grep` y los editores (expresiones regulares y autómatas están en Teoría de la computación; arreglos de sufijos, en Algoritmos avanzados)

**Laboratorios**

- KMP paso a paso: escribe un patrón, mira su función de prefijos y mira el texto avanzar sin retroceder
- Carrera de buscadores: fuerza bruta, KMP y Boyer-Moore sobre el mismo texto, con el contador de comparaciones

**La idea clave:** Lo que ya se comparó dice dónde no puede estar el patrón: aprovecharlo es la diferencia entre O(nm) y O(n + m).

### 14. Cuando no hay algoritmo rápido: búsqueda exhaustiva, *backtracking* y poda

Generar todas las soluciones, retroceder ante el primer choque y podar las ramas que no pueden ganar.

- Búsqueda exhaustiva: generar todos los subconjuntos y todas las permutaciones
- *Backtracking*: las ocho reinas y el sudoku
- Ramificación y poda para el agente viajero
- Las rutas de reparto de la tienda: un problema donde la búsqueda exhaustiva no escala
- Las reducciones, P, NP y la NP-completitud están en Teoría de la computación, cap. 11 «Tiempo, P y NP» y cap. 12 «NP-completitud y el teorema de Cook-Levin»
- Qué hacer entonces: casos pequeños, heurísticas, aproximación y solucionadores (la aproximación está en Algoritmos avanzados; los solucionadores, en Investigación de operaciones)

**Laboratorios**

- Ocho reinas: mira el *backtracking* colocar, chocar y retroceder, con el número de nodos visitados
- Agente viajero: agrega ciudades y mira crecer el tiempo de la fuerza bruta frente a la ramificación y poda

**La idea clave:** Cuando no hay atajo, se explora con método: retroceder ante el primer choque y podar lo que no puede mejorar la mejor solución.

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

---

# Representar y recorrer grafos

*Las recomendaciones de Tienda Ejemplo, las tareas de preparar un pedido y las 14 avenidas de Ciudad Ejemplo son grafos. Casi todo lo que se les pregunta (a cuántos saltos está un barrio, en qué orden se prepara un pedido, qué productos forman un grupo cerrado) se responde con uno de dos recorridos. Este capítulo guarda un grafo en memoria, lo recorre en anchura y en profundidad en tiempo O(V + E) y demuestra por qué cada respuesta es correcta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Grafos como modelo: la red de recomendaciones de la tienda (la teoría de grafos está en Matemáticas discretas)

Debajo de cada producto, Tienda Ejemplo (`www.tienda.ejemplo.com`) muestra «Quienes compraron esto también compraron…». El equipo de recomendaciones lo arma con el historial de pedidos: si muchos clientes que compraron la cafetera compran después la licuadora, anota una flecha de la cafetera a la licuadora. Con nueve productos salen trece flechas, y las preguntas del equipo son preguntas de grafos: ¿a qué productos se llega desde la cafetera?, ¿cuáles se recomiendan en círculo?

> **Imagínalo así.** El plano del metro no respeta distancias ni curvas: muestra estaciones y cuál conecta con cuál. Para saber cuántas paradas faltan, o si se puede llegar sin salir del sistema, basta y sobra. Un grafo es eso: lo que queda de un problema cuando se borra todo salvo quién está conectado con quién.

Un **grafo** (*graph*) $G = (V, E)$ es un conjunto de **vértices** (*vertices*) y un conjunto de **aristas** (*edges*) que unen pares de vértices. En un **grafo dirigido** (*directed graph*) cada arista, llamada **arco** (*arc*), va de $u$ a $v$, y eso no dice nada de $v$ a $u$: las recomendaciones son dirigidas. Las avenidas de Ciudad Ejemplo forman un grafo **no dirigido** (*undirected*), porque se transitan en los dos sentidos, y **ponderado** (*weighted*): cada avenida tiene su largo en km.

*Diagrama: **El grafo de recomendaciones de la tienda.** Nueve productos y trece arcos: un arco X → Y dice «quien compra X también suele comprar Y». La cafetera, la licuadora y la sartén se recomiendan en círculo; lo mismo el parlante, los audífonos y el cargador; el reloj de pared y los bloques se recomiendan entre sí, y la olla recibe recomendaciones pero ninguna vuelve hacia atrás. Los recuadros punteados marcan esos cuatro grupos: al final del capítulo tendrán nombre, componentes fuertemente conexas, y un algoritmo que los encuentra.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-1))

Los **vecinos** (*neighbors*) de $u$ son los vértices a los que llega una arista desde $u$, y su número es el **grado** (*degree*); en un grafo dirigido se distingue el **grado de salida** (*out-degree*) del **de entrada** (*in-degree*). Un **camino** (*path*) es una sucesión de vértices, cada uno vecino del anterior, y un **ciclo** (*cycle*), un camino que vuelve al punto de partida. Si hay un camino de $u$ a $v$, $v$ es **alcanzable** (*reachable*) desde $u$.

Dentro de una fórmula, $V$ y $E$ también son el **número** de vértices y de aristas: se escribe $O(V + E)$, como en el libro de Cormen y coautores. Sin arcos repetidos, $E \le V(V-1)$. Un grafo con $E$ cerca de $V^2$ es **denso** (*dense*), y uno con $E$ del orden de $V$, **disperso** (*sparse*). Casi todos los grafos reales son dispersos: una esquina toca tres o cuatro calles.

La teoría (definiciones, grados, el lema del apretón de manos) está en [Matemáticas discretas, cap. 8](https://aaramirez.github.io/matematicas-discretas/08-grafos.html). Aquí la pregunta es cómo guardar un grafo en memoria y recorrerlo sin perderse ni pasar dos veces por el mismo lugar. El capítulo usa las recomendaciones y las 14 avenidas de la ciudad, que el área de reparto recorre desde el depósito de la tienda en Puerto y que vuelven en los capítulos 9 a 11.

## Lista de adyacencia frente a matriz de adyacencia

La **lista de adyacencia** (*adjacency list*) guarda, para cada vértice, la lista de sus vecinos. En Python es un diccionario de listas:

```
reco = {
    "CA": ["LI", "OL", "PA"],   # Cafetera
    "LI": ["SA", "OL"],         # Licuadora
    "SA": ["CA"],               # Sartén
    "OL": ["RE"],               # Olla
    "PA": ["AU", "RE"],         # Parlante
    "AU": ["CG"],               # Audífonos
    "CG": ["PA"],               # Cargador
    "RE": ["BL"],               # Reloj de pared
    "BL": ["RE"],               # Bloques
}
```

La **matriz de adyacencia** (*adjacency matrix*) numera los vértices de 0 a $V-1$ y guarda una tabla de $V \times V$ con un 1 en la fila $u$ y la columna $v$ si hay un arco de $u$ a $v$. En un grafo no dirigido es simétrica; en uno ponderado, la casilla guarda el peso, y la lista, pares (vecino, peso).

*Diagrama: **El grafo de recomendaciones guardado de dos maneras.** A la izquierda, la lista de adyacencia: cada producto con los productos a los que apunta, por ejemplo la cafetera (CA) con la licuadora, la olla y el parlante. A la derecha, la matriz de 9 × 9, con un 1 en la fila u y la columna v si hay un arco de u a v: trece unos y sesenta y ocho ceros. Abajo, el costo de cada operación: la lista ocupa V + E = 22 casillas y la matriz V² = 81; la matriz responde en un paso si hay un arco, y la lista recorre los vecinos de un vértice en O(grado) y todo el grafo en O(V + E), frente a O(V²) de la matriz.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-2))

El costo de recorrer todo el grafo con la lista sale del **lema del apretón de manos** (*handshaking lemma*): en un grafo no dirigido la suma de los grados es $2E$, porque cada arista se cuenta desde sus dos extremos, y en uno dirigido la suma de los grados de salida es $E$.

En un grafo disperso la diferencia es enorme: una red de un millón de esquinas ocupa unos pocos millones de casillas como lista y un billón ($10^{12}$) como matriz, casi todas ceros. La matriz gana cuando el grafo es denso o cuando el algoritmo pregunta muchas veces «¿hay arco de $u$ a $v$?», como el de Floyd-Warshall del capítulo 9. Una tercera opción guarda los vecinos en un `set`, la tabla hash del capítulo 5: responde esa pregunta en $O(1)$ esperado y ocupa $\Theta(V + E)$. NetworkX, la biblioteca de grafos más usada en Python, guarda un diccionario de diccionarios, y `scipy.sparse.csgraph`, una matriz dispersa (*sparse matrix*) que solo almacena las casillas distintas de cero.

## Búsqueda en anchura (BFS): distancias en número de saltos

El área de reparto quiere saber cuántas avenidas, como mínimo, separan el depósito de Puerto de cada barrio.

> **Imagínalo así.** Una piedra cae en un estanque. La onda llega primero a todo lo que está a un palmo, después a lo que está a dos palmos, y nunca toca un punto lejano antes que uno cercano. Un rumor hace lo mismo: el primer día lo saben los vecinos de quien lo contó; el segundo, los vecinos de los vecinos.

La **búsqueda en anchura** (*breadth-first search*, BFS) recorre el grafo así, por capas. Parte de un vértice **origen** (*source*) $s$ y usa una **cola** (*queue*), la del capítulo 4, donde sale primero el que entró primero:

```
from collections import deque

def bfs(ady, s):
    dist = {s: 0}
    padre = {s: None}
    cola = deque([s])
    while cola:
        u = cola.popleft()
        for v in ady[u]:
            if v not in dist:          # v no se había descubierto
                dist[v] = dist[u] + 1
                padre[v] = u
                cola.append(v)
    return dist, padre
```

Cada vértice tiene un color: **blanco** si no se descubrió (en el código, no está en `dist`); **gris** si está en la cola; **negro** si ya salió y se miraron sus vecinos. Las flechas de `padre` forman el **árbol de BFS** (*breadth-first tree*): siguiéndolas desde cualquier vértice se vuelve al origen.

*Diagrama: **BFS sobre la ciudad desde Puerto.** Puerto está a 0 saltos; Centro, Mirador y Bellavista, a 1; La Vega, El Prado, San Rafael y Los Cedros, a 2. En verde, el árbol de BFS: P–C, P–M, P–B, C–V, C–D, M–R y B–E. Punteadas, las avenidas que BFS mira pero no usa. A la derecha, la cola en cada paso: empieza con P; al sacar P entran C, M y B; al sacar C entran V y D; al sacar M entra R; al sacar B entra E; los de la capa 2 salen sin agregar a nadie y la cola se vacía. Abajo, las cinco avenidas que unen dos barrios de una misma capa: cada una cierra un ciclo impar.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-3))

Sea $\delta(s, v)$ la **distancia en saltos** (*shortest-path distance*): el menor número de aristas de un camino de $s$ a $v$, o $\infty$ si $v$ no es alcanzable. BFS promete que `dist[v]` es exactamente $\delta(s, v)$, y la demostración se apoya en una propiedad de la cola.

**Lema 8.1** (la cola de BFS está ordenada por capas). En todo momento, si la cola contiene $v_1, v_2, \dots, v_r$, con $v_1$ al frente, entonces $\text{dist}[v_1] \le \text{dist}[v_2] \le \dots \le \text{dist}[v_r] \le \text{dist}[v_1] + 1$.

**Demostración · [Lema 8.1](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-cola).** Por inducción en las operaciones sobre la cola. Al inicio solo está $s$. Si se saca $v_1$, la cadena de $v_2, \dots, v_r$ sigue en pie, y $\text{dist}[v_r] \le \text{dist}[v_1] + 1 \le \text{dist}[v_2] + 1$. Si se agrega $v$ mientras se procesa $u$, que acaba de salir del frente, entonces $\text{dist}[v] = \text{dist}[u] + 1$; como $u$ era el frente, $\text{dist}[v_r] \le \text{dist}[u] + 1 = \text{dist}[v] \le \text{dist}[v_1] + 1$.

∎

**Teorema 8.2** (corrección de BFS). Al terminar `bfs(ady, s)`, un vértice $v$ tiene `dist[v]` si y solo si es alcanzable desde $s$, y en ese caso $\text{dist}[v] = \delta(s, v)$. El camino que sigue `padre` desde $v$ es un camino mínimo.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-bfs).** **Idea:** si algún vértice quedara mal, se toma el más cercano al origen y se contradice el lema.

Por inducción, `dist[v]` es el largo de un camino real, el de `padre`, así que $\text{dist}[v] \ge \delta(s, v)$. Supón que algún vértice alcanzable termina sin `dist` o con $\text{dist}[v] > \delta(s, v)$, y elige el de $\delta(s, v)$ más chico. No es $s$, así que tiene un camino mínimo $s \leadsto u \to v$ con $\delta(s, u) = \delta(s, v) - 1$, y por la elección de $v$, $u$ quedó bien: entró a la cola con $\text{dist}[u] = \delta(s, u)$ y salió. Al salir, BFS miró la arista $(u, v)$. Si $v$ era blanco, recibió $\text{dist}[u] + 1 = \delta(s, v)$. Si no, ya estaba descubierto: o salió antes que $u$, y por el lema $\text{dist}[v] \le \text{dist}[u]$, o estaba en la cola, y $\text{dist}[v] \le \text{dist}[u] + 1$. Siempre $\text{dist}[v] \le \delta(s, v)$: contradicción. Los no alcanzables nunca se descubren, porque BFS solo sigue aristas. Y como cada `padre` está una capa más cerca, el camino de `padre` tiene $\text{dist}[v]$ aristas. $\blacksquare$

∎

**Teorema 8.3** (costo de BFS). Con listas de adyacencia, BFS cuesta $O(V + E)$; con matriz, $O(V^2)$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-costo).** Un vértice entra a la cola solo si es blanco y en ese momento deja de serlo: entra y sale a lo sumo una vez. Al salir $u$ se recorre su lista, con trabajo constante por entrada, y la suma de los largos de las listas es $E$ (dirigido) o $2E$ (no dirigido). Con la matriz, cada vértice lee su fila entera: $V \cdot V$. $\blacksquare$

∎

Desde Puerto, BFS dice que Los Cedros está a 2 saltos, por P–B–E, que suma 12 km. Pero el camino más corto **en km** es P–C–D–E, de 11 km y 3 avenidas: menos tramos no es menos km. Con pesos hace falta el algoritmo de Dijkstra, que es BFS con la cola de prioridad (*priority queue*) del capítulo 7 en lugar de una cola común: el capítulo 9.

Edward Moore publicó BFS en 1959 para salir de un laberinto por el camino más corto, y C. Y. Lee, en 1961, para trazar las conexiones de un circuito. Hoy está detrás del «contacto de 2.º grado» de las redes sociales y de los rastreadores web (*web crawlers*).

## Búsqueda en profundidad (DFS): tiempos de descubrimiento y de fin, y la clasificación de aristas

> **Imagínalo así.** En un laberinto sin mapa sirve el hilo de Ariadna: avanza siempre por un pasillo nuevo, desenrollando el hilo; en un callejón o en un lugar conocido, enrolla hasta la última bifurcación con un pasillo sin explorar. Así se recorre todo y se vuelve a la entrada. Charles Trémaux convirtió esa regla en método en el siglo XIX, y Édouard Lucas lo publicó en 1882.

La **búsqueda en profundidad** (*depth-first search*, DFS) es ese método: se mete por un camino tan hondo como puede y retrocede solo cuando no queda nada nuevo. En la versión recursiva, la pila de llamadas (*call stack*) del capítulo 2 hace de hilo:

```
def dfs(ady):
    d, f, t = {}, {}, 0
    def visitar(u):
        nonlocal t
        t += 1
        d[u] = t                       # u se descubre: pasa a gris
        for v in ady[u]:
            if v not in d:
                visitar(v)
        t += 1
        f[u] = t                       # u termina: pasa a negro
    for u in ady:
        if u not in d:
            visitar(u)
    return d, f
```

DFS lleva un reloj `t` y marca cada vértice dos veces: su **tiempo de descubrimiento** (*discovery time*) $d[u]$, al entrar, y su **tiempo de fin** (*finishing time*) $f[u]$, al salir. Entre los dos, $u$ está gris: en la pila de llamadas. El ciclo de afuera vuelve a empezar desde cada vértice que quedó blanco, así que DFS recorre todo el grafo y deja un **bosque de DFS** (*depth-first forest*). Cuesta $O(V + E)$, por el mismo argumento que BFS.

**Teorema 8.4** (teorema del paréntesis). En una DFS, para dos vértices cualesquiera $u$ y $v$ pasa exactamente una de tres cosas: los intervalos $[d[u], f[u]]$ y $[d[v], f[v]]$ están separados; el de $v$ está dentro del de $u$, y $v$ es descendiente de $u$; o al revés.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-parentesis).** Supón $d[u] < d[v]$. Si $d[v] < f[u]$, $v$ se descubrió con $u$ en la pila, así que `visitar(v)` corre dentro de `visitar(u)`: $v$ es descendiente de $u$, y la llamada anidada termina antes, $f[v] < f[u]$. Si $f[u] < d[v]$, los intervalos están separados, y ninguno desciende del otro porque al descubrirse $v$, $u$ ya no estaba en la pila. $\blacksquare$

∎

De este teorema sale el del **camino blanco** (*white-path theorem*): $v$ termina como descendiente de $u$ si y solo si, en el momento $d[u]$, hay un camino de $u$ a $v$ hecho solo de vértices blancos.

### La clasificación de aristas

Cada arco $(u, v)$ que DFS examina cae en una de cuatro clases, según el color de $v$ en ese momento:

- **De árbol** (*tree edge*): $v$ es blanco, y DFS baja por ella.
- **De retroceso** (*back edge*): $v$ es gris, un antepasado de $u$ en la pila. Cierra un ciclo.
- **De avance** (*forward edge*): $v$ es negro y $d[u] < d[v]$: un descendiente ya terminado, alcanzado por un atajo.
- **De cruce** (*cross edge*): $v$ es negro y $d[u] > d[v]$: un vértice de otra rama que terminó antes.

*Diagrama: **DFS sobre el grafo de recomendaciones, desde la cafetera.** Cada producto lleva su tiempo de descubrimiento y de fin: CA 1/18, LI 2/11, SA 3/4, OL 5/10, RE 6/9, BL 7/8, PA 12/17, AU 13/16 y CG 14/15. En verde, los arcos de árbol; en rosa punteado, los de retroceso SA → CA, BL → RE y CG → PA, que delatan ciclos; en morado, el de avance CA → OL; en ámbar punteado, el de cruce PA → RE. A la derecha, los intervalos [d, f] sobre una línea de tiempo de 1 a 18: se anidan como paréntesis.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-4))

En las recomendaciones, la DFS desde la cafetera baja por la licuadora hasta la sartén, cuyo arco vuelve a la cafetera, gris: retroceso, y el ciclo CA → LI → SA → CA. Cuando la cafetera mira por fin a la olla, la olla ya terminó en la rama de la licuadora: avance. Y el parlante apunta al reloj, que terminó en otra rama: cruce.

En un grafo **no dirigido** toda arista es de árbol o de retroceso: si $\{u, v\}$ fuera de avance o de cruce, $v$ habría terminado sin mirar su arista hacia $u$, y DFS no termina un vértice sin mirar todas sus aristas.

Python corta la recursión a las 1.000 llamadas anidadas, y un camino de unos pocos miles de vértices basta para desbordarla. En grafos grandes se usa una pila explícita con, para cada vértice, el índice del próximo vecino por mirar; así está escrito el laboratorio. Apilar todos los vecinos de una vez también recorre todo, pero no da los mismos tiempos de fin, y las secciones siguientes los necesitan.

> **Laboratorio interactivo: BFS y DFS lado a lado: dibuja un grafo y mira las dos fronteras avanzar, con la cola y la pila a la vista**
>
> Empieza con la ciudad y el origen en Puerto, y pulsa «Un paso» varias veces: BFS saca vértices del frente de la cola y escribe su distancia en saltos; DFS se mete por un camino y escribe d/f. Cambia a «Recomendaciones (dirigido)» y mira las aristas punteadas: las que no son de árbol. Después usa el lienzo vacío para dibujar tu propio grafo: ¿qué forma tiene que tener para que BFS y DFS descubran los vértices en el mismo orden? ¿Y para que la pila de DFS crezca tanto como el número de vértices?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-1

### Práctica (en la terminal): BFS y DFS en Python, y el costo lineal medido

Vas a recorrer la ciudad desde Puerto con BFS, clasificar los arcos de las recomendaciones con DFS y medir BFS en redes cada vez más grandes. Solo usa la biblioteca estándar. Crea la carpeta del curso con un entorno virtual (si ya la tienes de otro capítulo, basta con entrar y activarlo):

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

1. Guarda este programa como `recorridos.py`:

```
"""BFS y DFS sobre la ciudad y sobre el grafo de recomendaciones de la tienda."""
import time
from collections import deque

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]
ciudad = {b: [] for b in "CPMVDREB"}          # lista de adyacencia, no dirigida
for u, v, km in AVENIDAS:
    ciudad[u].append(v)
    ciudad[v].append(u)

reco = {"CA": ["LI", "OL", "PA"], "LI": ["SA", "OL"], "SA": ["CA"], "OL": ["RE"],
        "PA": ["AU", "RE"], "AU": ["CG"], "CG": ["PA"], "RE": ["BL"], "BL": ["RE"]}

def bfs(ady, s):
    dist, padre, cola = {s: 0}, {s: None}, deque([s])
    while cola:
        u = cola.popleft()
        for v in ady[u]:
            if v not in dist:                   # blanco: se descubre
                dist[v], padre[v] = dist[u] + 1, u
                cola.append(v)
    return dist, padre

def camino(padre, v):
    return [] if v is None else camino(padre, padre[v]) + [v]

def dfs(ady):
    d, f, clase, t = {}, {}, {}, 0
    def visitar(u):
        nonlocal t
        t += 1
        d[u] = t
        for v in ady[u]:
            if v not in d:
                clase[u, v] = "arbol"
                visitar(v)
            elif v not in f:
                clase[u, v] = "retroceso"       # v sigue en la pila: hay un ciclo
            elif d[u] < d[v]:
                clase[u, v] = "avance"
            else:
                clase[u, v] = "cruce"
        t += 1
        f[u] = t
    for u in ady:
        if u not in d:
            visitar(u)
    return d, f, clase

dist, padre = bfs(ciudad, "P")
print("BFS desde Puerto (saltos):", dist)
print("Camino a Los Cedros:", "-".join(camino(padre, "E")))

d, f, clase = dfs(reco)
print("DFS de las recomendaciones (d/f):", {u: f"{d[u]}/{f[u]}" for u in reco})
for tipo in ("retroceso", "avance", "cruce"):
    print(f"  arcos de {tipo}:", [f"{u}->{v}" for (u, v), c in clase.items() if c == tipo])

print("\n      V          E    tiempo BFS   ns por (V + E)")
for k in (100, 200, 400, 800):                  # cuadrícula de k x k esquinas
    red = [[] for _ in range(k * k)]
    for i in range(k * k):
        if i % k < k - 1:
            red[i].append(i + 1); red[i + 1].append(i)
        if i < k * k - k:
            red[i].append(i + k); red[i + k].append(i)
    V, E = k * k, sum(map(len, red)) // 2
    t = float("inf")
    for _ in range(3):                          # el mejor de tres intentos
        t0 = time.perf_counter()
        bfs(red, 0)
        t = min(t, time.perf_counter() - t0)
    print(f"{V:>7}  {E:>9}   {t * 1000:8.1f} ms   {t / (V + E) * 1e9:8.0f}")
```

2. Córrelo:

```
# Windows
python recorridos.py

# macOS y Linux
python3 recorridos.py
```

**Qué observar:** las distancias desde Puerto son las de la figura, y el camino a Los Cedros es P-B-E, el de menos tramos, no el de menos km. Los tiempos d/f de las recomendaciones son los del diagrama de la DFS, con tres arcos de retroceso, uno de avance y uno de cruce. En la tabla, $V$ y $E$ se multiplican por 4 en cada fila y el tiempo, por un factor parecido: los nanosegundos por vértice más arista se quedan en el mismo orden (en la máquina donde se probó, entre 250 y 900, según lo ocupada que estuviera). Un algoritmo cuadrático multiplicaría el tiempo por 16 en cada fila. Eso es $O(V + E)$ medido.

## Orden topológico de un grafo dirigido acíclico

Cuando se aprueba el pago de un pedido, el área de reparto tiene nueve tareas por delante, y algunas esperan a otras: no se empaca antes de recoger en bodega ni se avisa a la clienta antes de despachar. Con un arco de $a$ a $b$ si $a$ va antes que $b$, un **orden topológico** (*topological order*) es una lista de los vértices en la que todo arco apunta hacia adelante. Existe solo si el grafo es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG): en un ciclo, cada tarea tendría que ir antes que sí misma.

*Diagrama: **Las tareas de preparar un pedido.** Arriba, las nueve tareas y sus diez dependencias como grafo dirigido acíclico: el pago aprobado va antes de reservar inventario y de generar la factura; reservar va antes de recoger en bodega, y recoger antes de empacar; la factura va antes de imprimir la etiqueta; empacar, la etiqueta y asignar repartidor van antes de despachar; despachar y la factura van antes de notificar a la clienta. Abajo, el mismo grafo con las tareas en el orden que da el algoritmo de Kahn: PG, AR, RI, FA, RC, ET, EM, DE y NO. Todas las flechas van de izquierda a derecha.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-5))

El orden topológico como extensión lineal de un orden parcial, y el algoritmo de Arthur Kahn (1962), que saca una y otra vez una tarea que ya no espera a nadie, están en [Matemáticas discretas, cap. 7](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html). Aquí interesa la otra manera, que sale gratis de la DFS. Primero, DFS reconoce los ciclos.

**Lema 8.5** (ciclos y aristas de retroceso). Un grafo dirigido tiene un ciclo si y solo si una DFS sobre él encuentra una arista de retroceso.

**Demostración · [Lema 8.5](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-aciclico).** Si $(u, v)$ es de retroceso, el camino del árbol de $v$ a $u$ más el arco $(u, v)$ es un ciclo. Al revés, sea $v$ el primer vértice de un ciclo que DFS descubre y $u$ el que lo precede en el ciclo. En el momento $d[v]$ el resto del ciclo es blanco, así que hay un camino blanco de $v$ a $u$: por el teorema del camino blanco, $u$ termina como descendiente de $v$, y cuando DFS mire $(u, v)$, $v$ seguirá gris. $\blacksquare$

∎

**Teorema 8.6** (orden topológico por tiempos de fin). En un DAG, los vértices listados de mayor a menor tiempo de fin de una DFS forman un orden topológico.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-topo).** Basta ver que $f[v] < f[u]$ para cada arco $(u, v)$. Al examinarlo, $u$ es gris. $v$ no puede ser gris, porque el arco sería de retroceso y habría un ciclo. Si $v$ es blanco, se vuelve descendiente de $u$ y, por el teorema del paréntesis, $f[v] < f[u]$. Si es negro, ya terminó y $u$ todavía no. $\blacksquare$

∎

El algoritmo es la DFS más una línea: cada vértice, al terminar, va al final de una lista, que al final se invierte. Cuesta $O(V + E)$, igual que Kahn, y los dos detectan ciclos: la DFS por una arista de retroceso, Kahn porque la cola se vacía antes de sacar todos los vértices. Con el pedido, Kahn da PG, AR, RI, FA, RC, ET, EM, DE, NO, y la DFS, AR, PG, FA, ET, RI, RC, EM, DE, NO. Las dos son correctas: estas dependencias admiten 70 órdenes válidos.

> **Laboratorio interactivo: Orden topológico: arma las dependencias de un pedido y mira el orden en que se pueden preparar**
>
> Pulsa «Un paso» y sigue el algoritmo de Kahn: cada tarea muestra cuántas dependencias le faltan, y entra a la cola cuando llega a cero. Al terminar, la lectura compara el orden de Kahn con el de la DFS y cuenta todos los órdenes válidos. Después agrega «cobrar después de notificar» y mira qué tareas no salen nunca. Toca dos tareas para agregar o quitar una dependencia: ¿cuál quitarías para que el número de órdenes válidos crezca más?
>
> Toca una tarea y después otra para agregar la dependencia «la primera va antes que la segunda»; si ya existía, se quita.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-2

La programación dinámica del capítulo 12 llena su tabla en un orden topológico del grafo de subproblemas, y el capítulo 9 calcula caminos mínimos en un DAG en tiempo lineal siguiendo este orden. En Python, `graphlib.TopologicalSorter` (desde la versión 3.9) ordena y además entrega por tandas las tareas que pueden correr en paralelo.

## Componentes fuertemente conexas: los algoritmos de Kosaraju y de Tarjan

Dos vértices $u$ y $v$ de un grafo dirigido están **fuertemente conectados** (*strongly connected*) si cada uno es alcanzable desde el otro. Es una relación de equivalencia (*equivalence relation*; [Matemáticas discretas, cap. 6](https://aaramirez.github.io/matematicas-discretas/06-relaciones.html)), y sus clases son las **componentes fuertemente conexas** (*strongly connected components*, SCC): los grupos máximos de vértices que se alcanzan todos entre sí. Para la tienda, un grupo de productos que se recomiendan en círculo.

Si se contrae cada componente a un vértice queda el **grafo de componentes** (*component graph*), o condensación (*condensation*), que siempre es un DAG: si dos componentes se alcanzaran en los dos sentidos, serían una sola. Las recomendaciones tienen cuatro componentes, {CA, LI, SA}, {PA, AU, CG}, {OL} y {RE, BL}, unidas por cuatro arcos.

### Kosaraju: dos recorridos

Si se invierten todos los arcos, las componentes no cambian (los ciclos se recorren al revés, pero siguen siendo ciclos) y los arcos entre componentes cambian de sentido. El **grafo transpuesto** (*transpose graph*) $G^T$ tiene el arco $(v, u)$ por cada arco $(u, v)$ de $G$. El algoritmo de Kosaraju:

1. Haz una DFS de $G$ y anota los vértices en el orden en que terminan.
2. Construye $G^T$.
3. Haz una DFS de $G^T$ tomando las raíces de mayor a menor tiempo de fin. Cada árbol es una componente.

Para una componente $C$, sea $f(C)$ el mayor tiempo de fin de sus vértices en la primera DFS.

**Lema 8.7** (los arcos entre componentes bajan en tiempo de fin). Si $C \ne C'$ son componentes y hay un arco $(u, v)$ con $u \in C$ y $v \in C'$, entonces $f(C) > f(C')$.

**Demostración · [Lema 8.7](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-kosaraju).** Sea $x$ el primer vértice de $C \cup C'$ que se descubre. Si $x \in C$, en el momento $d[x]$ todo $C \cup C'$ es blanco y alcanzable desde $x$ (por el arco $(u, v)$ hacia $C'$): por el camino blanco, todo es descendiente de $x$, y $f[x] = f(C)$ supera a cualquier fin de $C'$. Si $x \in C'$, todo $C'$ termina a más tardar en $f[x] = f(C')$; desde $C'$ no se llega a $C$ (serían una sola componente), así que $C$ sigue blanco en ese momento y termina después. $\blacksquare$

∎

**Teorema 8.8** (corrección de Kosaraju). Cada árbol de la DFS del paso 3 es exactamente una componente fuertemente conexa, y el algoritmo cuesta $O(V + E)$.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#c8-kosaraju-ok).** **Idea:** la segunda DFS siempre empieza en una componente de la que no puede escaparse.

Por inducción en los árboles ya construidos. El siguiente empieza en el vértice $r$ de mayor fin entre los que quedan; sea $C$ su componente, con $f(C) = f[r]$. Todo $C$ es alcanzable desde $r$ en $G^T$ y ninguno de sus vértices quedó en un árbol anterior, así que todo $C$ cae en este árbol. Un arco de $G^T$ que sale de $C$ hacia $C'$ es un arco de $C'$ a $C$ en $G$, y por el lema $f(C') > f(C) = f[r]$: $C'$ ya quedó entera en un árbol anterior, y la DFS no entra. El costo son dos DFS y construir $G^T$. $\blacksquare$

∎

*Diagrama: **El algoritmo de Kosaraju sobre el grafo de recomendaciones.** A la izquierda, sus tres pasos: una DFS en G que deja el orden de fin SA, BL, RE, OL, LI, CG, AU, PA, CA; invertir los arcos; y una DFS en el grafo transpuesto que empieza por el último en terminar, la cafetera, y encuentra {CA, SA, LI}; luego, desde el parlante, {PA, CG, AU}; luego {OL} y {RE, BL}. A la derecha, el grafo de componentes: el grupo de cocina apunta a la olla y al de electrónica, y los dos apuntan a {RE, BL}. Es acíclico.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-6))

> **Laboratorio interactivo: Componentes fuertemente conexas: mira las dos pasadas de Kosaraju colorear el grafo**
>
> Pulsa «Un paso» y sigue la fase 1: cada producto muestra d/f y entra a la lista de fin al terminar. En la fase 3 el grafo aparece con los arcos invertidos y cada componente se pinta de un color. Después toca la olla y luego la cafetera para agregar el arco OL → CA: ¿cuántas componentes quedan y por qué la olla se une al grupo de cocina? Prueba también a quitar CG → PA.
>
> Toca un producto y después otro para agregar el arco «quien compra el primero también compra el segundo»; si ya existía, se quita.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-lab-3

S. Rao Kosaraju describió el algoritmo en 1978 sin publicarlo, y Micha Sharir lo publicó en 1981 para el análisis de flujo de datos (*data-flow analysis*) de los compiladores.

### Tarjan: un solo recorrido

Robert Tarjan lo había resuelto en 1972 con una sola DFS y sin $G^T$. Cada vértice recibe un **índice** (*index*), su orden de descubrimiento, y un valor $\text{low}[u]$: el menor índice alcanzable desde el subárbol de $u$ con a lo sumo un arco hacia un vértice que sigue en una pila auxiliar, donde los vértices entran al descubrirse. Si al terminar $u$ vale $\text{low}[u] = \text{índice}[u]$, nada debajo de $u$ sube más arriba: $u$ es la raíz de una componente, y se sacan de la pila los vértices hasta $u$.

En las recomendaciones, los índices van de CA = 0 a CG = 8. La sartén apunta a la cafetera, que está en la pila, y su low baja a 0, que se propaga a la licuadora. Se cierran, en orden, {RE, BL} (low 4, el índice del reloj), {OL}, {PA, AU, CG} y {CA, LI, SA}: Tarjan entrega las componentes en **orden topológico inverso** del grafo de componentes. Suele ser algo más rápido que Kosaraju, porque recorre el grafo una sola vez.

*Diagrama: **El algoritmo de Tarjan sobre el grafo de recomendaciones.** A la izquierda, cada producto con su índice de descubrimiento y su low, del color de su componente. Las flechas grises son el árbol de la DFS; las rosadas llegan a un vértice que sigue en la pila y bajan el low (de la sartén a la cafetera, de los bloques al reloj y del cargador al parlante), y las punteadas llegan a una componente ya cerrada, que no cuenta. A la derecha, la pila en los cuatro momentos en que un vértice termina con low igual a su índice: salen él y los que están encima, en color, y las componentes aparecen en orden topológico inverso.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html#08-diagrama-7))

### Práctica (en la terminal): Orden topológico con graphlib y componentes con Kosaraju y Tarjan

Vas a ordenar las tareas del pedido con Kahn, con la DFS y con `graphlib`, ver qué pasa cuando una dependencia cierra un ciclo y encontrar las componentes de las recomendaciones con los dos algoritmos. Usa la carpeta `algoritmos` con el entorno activado.

1. Guarda este programa como `dependencias.py`:

```
"""Orden topológico de las tareas de un pedido y componentes fuertemente conexas de las recomendaciones."""
from collections import deque
from graphlib import TopologicalSorter, CycleError

# tarea -> tareas que dependen de ella (arcos «va antes que»)
pedido = {"PG": ["RI", "FA"], "AR": ["DE"], "RI": ["RC"], "FA": ["ET", "NO"], "RC": ["EM"],
          "ET": ["DE"], "EM": ["DE"], "DE": ["NO"], "NO": []}
reco = {"CA": ["LI", "OL", "PA"], "LI": ["SA", "OL"], "SA": ["CA"], "OL": ["RE"],
        "PA": ["AU", "RE"], "AU": ["CG"], "CG": ["PA"], "RE": ["BL"], "BL": ["RE"]}

def kahn(ady):
    falta = {u: 0 for u in ady}                 # grado de entrada
    for u in ady:
        for v in ady[u]:
            falta[v] += 1
    cola = deque(u for u in ady if falta[u] == 0)
    orden = []
    while cola:
        u = cola.popleft()
        orden.append(u)
        for v in ady[u]:
            falta[v] -= 1
            if falta[v] == 0:
                cola.append(v)
    return orden if len(orden) == len(ady) else None   # None: hay un ciclo

def por_fin(ady, raices):
    """Vértices en orden de tiempo de fin creciente (DFS)."""
    visto, fin = set(), []
    def visitar(u):
        visto.add(u)
        for v in ady[u]:
            if v not in visto:
                visitar(v)
        fin.append(u)
    for u in raices:
        if u not in visto:
            visitar(u)
    return fin

def transpuesto(ady):
    t = {u: [] for u in ady}
    for u in ady:
        for v in ady[u]:
            t[v].append(u)
    return t

def kosaraju(ady):
    orden = por_fin(ady, ady)[::-1]
    t, asignado, componentes = transpuesto(ady), set(), []
    for r in orden:
        if r in asignado:
            continue
        grupo, pila = [], [r]                   # DFS iterativo en el transpuesto
        asignado.add(r)
        while pila:
            u = pila.pop()
            grupo.append(u)
            for v in t[u]:
                if v not in asignado:
                    asignado.add(v)
                    pila.append(v)
        componentes.append(grupo)
    return componentes

def tarjan(ady):
    indice, low, pila, en_pila, componentes = {}, {}, [], set(), []
    def visitar(u):
        indice[u] = low[u] = len(indice)
        pila.append(u); en_pila.add(u)
        for v in ady[u]:
            if v not in indice:
                visitar(v)
                low[u] = min(low[u], low[v])
            elif v in en_pila:
                low[u] = min(low[u], indice[v])
        if low[u] == indice[u]:                 # u es la raíz de una componente
            grupo = []
            while True:
                w = pila.pop(); en_pila.discard(w); grupo.append(w)
                if w == u:
                    break
            componentes.append(grupo)
    for u in ady:
        if u not in indice:
            visitar(u)
    return componentes, low

print("Kahn:          ", " ".join(kahn(pedido)))
print("DFS (fin dec.):", " ".join(por_fin(pedido, pedido)[::-1]))
antes = {u: [p for p in pedido if u in pedido[p]] for u in pedido}   # graphlib pide predecesores
print("graphlib:      ", " ".join(TopologicalSorter(antes).static_order()))

pedido["NO"].append("PG")                       # una dependencia imposible
print("\nCon NO -> PG, Kahn devuelve:", kahn(pedido))
try:
    list(TopologicalSorter({u: [p for p in pedido if u in pedido[p]] for u in pedido}).static_order())
except CycleError as e:
    print("graphlib encuentra el ciclo:", " -> ".join(e.args[1]))

print("\nKosaraju:", kosaraju(reco))
componentes, low = tarjan(reco)
print("Tarjan:  ", componentes)
print("low:     ", low)
```

2. Córrelo:

```
# Windows
python dependencias.py

# macOS y Linux
python3 dependencias.py
```

**Qué observar:** Kahn y `graphlib` dan el orden de la figura y la DFS, otro también válido. Con la dependencia NO -> PG, Kahn devuelve `None` porque la cola se vacía antes de tiempo, y `graphlib` lanza `CycleError` con el ciclo completo, PG -> RI -> RC -> EM -> DE -> NO -> PG. Kosaraju y Tarjan encuentran las mismas cuatro componentes en órdenes opuestos, y `low` es 0 en el grupo de cocina, 3 en la olla, 4 en el reloj y los bloques y 6 en el grupo de electrónica: cada componente comparte el índice de su raíz.

## Grafos bipartitos y detección de ciclos

Un grafo no dirigido es **bipartito** (*bipartite*) si sus vértices se pueden pintar con dos colores de modo que cada arista una colores distintos. El historial de compras de la tienda lo es por construcción: clientes de un lado, productos del otro, y cada arista une un cliente con un producto que compró; las recomendaciones salen de ahí. El teorema de Dénes König (1936), en [Matemáticas discretas, cap. 8](https://aaramirez.github.io/matematicas-discretas/08-grafos.html), dice que un grafo es bipartito si y solo si no tiene ciclos de largo impar.

La demostración de König ya es un algoritmo, y es BFS: se pinta cada vértice según la paridad de su capa. Por el teorema de BFS, los extremos de una arista están en la misma capa o en capas vecinas, así que el único problema posible es una arista **dentro** de una capa. Si aparece, los dos caminos de BFS hasta el antepasado común más esa arista forman un ciclo impar, y el grafo no es bipartito; si no, la pintura funciona. Cuesta $O(V + E)$, con una BFS por componente. En la ciudad, BFS desde Puerto pone a Centro y a Mirador en la capa 1, y la avenida C–M los une: con P forman el triángulo P–C–M. La figura de BFS tiene cinco avenidas así: C–M, V–D, V–R, D–E y R–E.

Detectar ciclos depende de si el grafo es dirigido:

- **No dirigido:** hay un ciclo si y solo si la DFS encuentra un vecino ya descubierto que no es su padre. Toma $O(V)$ aunque $E$ sea grande, porque un grafo sin ciclos tiene a lo sumo $V - 1$ aristas. Para agregar aristas de a una y preguntar cada vez, conviene la unión-búsqueda (*union-find*) del capítulo 10.
- **Dirigido:** hay un ciclo si y solo si la DFS encuentra un vértice **gris**. Uno negro no basta: el arco de cruce PA → RE llega a un vértice terminado y no cierra ningún ciclo. Por eso hacen falta tres colores. Kahn sirve igual: si sobran vértices, hay un ciclo.

| Pregunta | Recorrido |
|---|---|
| ¿Qué se alcanza desde $s$? | BFS o DFS |
| ¿A cuántos saltos está cada vértice? | BFS |
| ¿Hay un ciclo? | DFS (un gris, en dirigidos) |
| ¿En qué orden se resuelven las dependencias? | DFS por fin decreciente, o Kahn |
| ¿Cuáles son las componentes fuertemente conexas? | dos DFS (Kosaraju) o una (Tarjan) |
| ¿Es bipartito? | BFS con dos colores |

Todas cuestan $O(V + E)$. Nada de esto se programa desde cero en el trabajo diario: NetworkX trae `bfs_tree`, `topological_sort`, `strongly_connected_components` e `is_bipartite`, y `scipy.sparse.csgraph` hace lo mismo sobre matrices dispersas.

> **Un caso real.** En 2000, Andrei Broder y siete coautores de AltaVista, IBM y Compaq recorrieron con BFS un grafo de la Web de unos 200 millones de páginas y 1.500 millones de enlaces, y calcularon sus componentes fuertemente conexas. El artículo, «Graph structure in the Web», encontró la forma de **corbatín** (*bow-tie*): un núcleo fuertemente conexo de unos 56 millones de páginas; de un lado, páginas que llegan al núcleo pero no vuelven; del otro, páginas a las que se llega desde él pero que no regresan. Una consecuencia: entre dos páginas al azar hay un camino de enlaces solo en una de cada cuatro parejas, y un rastreador que sigue enlaces desde pocas semillas nunca verá parte de la Web.

## La idea clave

Un grafo se guarda como lista de adyacencia, $\Theta(V + E)$ y la opción para grafos dispersos, o como matriz, $\Theta(V^2)$ y una respuesta en un paso a «¿son vecinos?». Sobre la lista, BFS avanza por capas con una cola y da las distancias en saltos: desde Puerto, ningún barrio está a más de 2 tramos. DFS se hunde con una pila y deja tiempos de descubrimiento y de fin que se anidan como paréntesis; con ellos se clasifican las aristas, se detectan ciclos, se obtiene un orden topológico y, con una segunda pasada sobre el transpuesto, las componentes fuertemente conexas. BFS y DFS recorren cualquier grafo en O(V + E), y casi todo algoritmo de grafos es uno de los dos con algo agregado.

## Pruébate

### Pruébate

- **Un grafo no dirigido tiene 10.000 vértices y 30.000 aristas. ¿Cuántas casillas ocupa como lista y cuántas como matriz?**
  Respuesta: Como lista, V + 2E = 70.000, porque cada arista aparece en las listas de sus dos extremos. Como matriz, V² = 100.000.000, casi todas ceros.
- **¿Por qué BFS usa una cola y no una pila?**
  Respuesta: Porque la cola hace salir los vértices por capas (el lema de la cola): todos los de distancia k antes que cualquiera de distancia k + 1. Con una pila las capas se mezclan y las distancias dejan de ser mínimas.
- **En la DFS de las recomendaciones, ¿qué clase de arco es CA → OL y por qué?**
  Respuesta: De avance: cuando la cafetera lo mira, la olla ya es negra (terminó en el tiempo 10, en la rama de la licuadora) y d[CA] = 1 < d[OL] = 5.
- **Con los intervalos [1, 8] y [3, 5] de dos vértices u y v en una DFS, ¿qué se puede decir? ¿Y con [1, 4] y [3, 6]?**
  Respuesta: En el primer caso v es descendiente de u. El segundo par es imposible: por el teorema del paréntesis, dos intervalos están separados o uno dentro del otro.
- **Si se agrega el arco OL → CA a las recomendaciones, ¿cuántas componentes fuertemente conexas quedan?**
  Respuesta: Tres: {CA, LI, SA, OL}, {PA, AU, CG} y {RE, BL}. La olla ya era alcanzable desde la cafetera, y ahora la cafetera también lo es desde la olla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la búsqueda bidireccional y por qué explora muchos menos vértices que una BFS desde el origen?
   Pista: compara b^d con 2·b^(d/2) para un grafo donde cada vértice tiene b vecinos.
2. ¿Qué es la profundización iterativa (*iterative deepening*) y por qué la usan los programas que juegan ajedrez?
   Pista: busca «iterative deepening depth-first search Korf 1985».
3. ¿Qué son los puntos de articulación y los puentes de un grafo, y cómo los encuentra una DFS con valores low?
   Pista: busca «Hopcroft Tarjan articulation points bridges DFS».
4. ¿Qué es el problema 2-SAT y por qué se resuelve en tiempo lineal con componentes fuertemente conexas?
   Pista: busca «2-SAT implication graph strongly connected components Aspvall Plass Tarjan».
5. ¿Qué es el formato CSR (*compressed sparse row*) y por qué lo prefieren las bibliotecas que guardan grafos enormes?
   Pista: busca «compressed sparse row graph representation».

## Para saber más

### Para saber más

- [Algorithms, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/) · libro gratuito de la Universidad de Illinois; sus capítulos 5 y 6 tratan los recorridos, la DFS y las componentes fuertemente conexas, en inglés
- [Breadth-First Search (MIT 6.006)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-9-breadth-first-search/) · la clase de BFS del curso abierto del MIT, en inglés
- [Tarjan's strongly connected components algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) · el algoritmo de Tarjan (1972) con su pseudocódigo y la referencia al artículo original, en inglés
- [graphlib](https://docs.python.org/3/library/graphlib.html) · la documentación del orden topológico de la biblioteca estándar de Python, en inglés
- [Graph structure in the Web](https://doi.org/10.1016/S1389-1286%2800%2900083-9) · el artículo de Broder y coautores (2000) sobre la forma de corbatín de la Web, en inglés

---

# Caminos mínimos

*El depósito de Tienda Ejemplo está en Puerto, y cada mañana el área de reparto necesita la ruta más corta a cada barrio de Ciudad Ejemplo. Este capítulo resuelve ese problema de cinco maneras, Dijkstra, Bellman-Ford, el recorrido de un grafo acíclico, Floyd-Warshall y A*, demuestra por qué cada una es correcta y muestra que todas hacen lo mismo, relajar aristas, en distinto orden.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/09-caminos-minimos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: la ruta de reparto más corta

El depósito de Tienda Ejemplo está en **Puerto**, uno de los ocho barrios de Ciudad Ejemplo, la ciudad de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/08-grafos.html). Cada mañana salen de allí las camionetas con los pedidos, y el área de reparto quiere la ruta más corta a cada barrio por las 14 avenidas de la ciudad, cada una con su largo en kilómetros.

> **Imagínalo así.** Arma la ciudad con hilos: un nudo por barrio y, entre dos barrios, un hilo tan largo como la avenida que los une. Toma el nudo de Puerto y levántalo despacio. Los barrios se van despegando de la mesa, uno tras otro, y cada uno queda colgando de los hilos que quedaron tensos. La altura a la que cuelga cada nudo es su distancia a Puerto, y los hilos tensos son las rutas más cortas. Los algoritmos de este capítulo hacen ese experimento con números.

Un **grafo ponderado** (*weighted graph*) es un grafo $G = (V, E)$ con una función de peso $w: E \to \mathbb{R}$. Aquí los vértices son los barrios, las aristas son las avenidas y el peso es el largo. El **peso de un camino** (*path weight*) $p = v_0 v_1 \dots v_k$ es la suma de los pesos de sus aristas,

$$
w(p) = \sum_{i=1}^{k} w(v_{i-1}, v_i),
$$

y la **distancia** (*distance*) de $s$ a $v$, que se escribe $\delta(s, v)$, es el menor peso entre todos los caminos de $s$ a $v$, o $\infty$ si no hay ninguno. Un **camino mínimo** (*shortest path*) es un camino que alcanza esa distancia.

El problema del depósito es el de **un origen** (*single-source*): las distancias de $s$ a todos los vértices. El de **todos los pares** (*all-pairs*) pide la tabla completa. El de un solo par no es más fácil: no se conoce ningún algoritmo que lo resuelva, en el peor caso, más rápido que el de un origen.

En el capítulo 8, la **búsqueda en anchura** (*breadth-first search*, BFS) encontraba caminos con el menor número de **saltos**. Con kilómetros eso ya no sirve. Desde Puerto, Los Cedros está a dos saltos por Bellavista (P–B–E, 6 + 6 = 12 km), pero la ruta más corta da tres saltos: P–C–D–E, 3 + 5 + 3 = **11 km**. BFS es el caso particular en que todas las aristas pesan lo mismo.

*Diagrama: **Las distancias desde el depósito.** El grafo de Ciudad Ejemplo con el largo de cada avenida en su recuadro (el dibujo no está a escala). Junto a cada barrio, en azul, su distancia mínima desde Puerto: Centro 3, Mirador 4, Bellavista 6, La Vega 7, El Prado 8, San Rafael 8 y Los Cedros 11 km. Las líneas gruesas forman el árbol de caminos mínimos: cada barrio cuelga de su padre, el barrio desde el que se llega a él en la ruta más corta. La ruta a Los Cedros, P–C–D–E, va en morado. Las avenidas punteadas no están en ninguna ruta mínima desde Puerto.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-1))

Las siete rutas forman un **árbol de caminos mínimos** (*shortest-path tree*): basta guardar, para cada barrio, su **padre** (*predecessor*), el barrio anterior en la ruta, y la ruta se lee al revés siguiendo los padres. En la ciudad, el árbol tiene las aristas P–C, P–M, P–B, C–V, C–D, B–R y D–E.

Una advertencia: con pesos negativos, la distancia puede dejar de existir. Si un ciclo pesa menos que cero, cada vuelta abarata el camino y no hay mínimo. Mientras no haya un ciclo así alcanzable desde $s$, $\delta(s, v)$ se alcanza con un camino simple, de a lo sumo $|V| - 1$ aristas.

## Relajación y la propiedad de subestructura óptima

**Lema 9.1** (los tramos de un camino mínimo son mínimos). Si $p = v_0 v_1 \dots v_k$ es un camino mínimo de $v_0$ a $v_k$, entonces para todo $0 \le i \le j \le k$ el tramo $p_{ij} = v_i \dots v_j$ es un camino mínimo de $v_i$ a $v_j$.

**Demostración · [Lema 9.1](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-subcaminos).** Parte $p$ en tres tramos, $p_{0i}$, $p_{ij}$ y $p_{jk}$, así que $w(p) = w(p_{0i}) + w(p_{ij}) + w(p_{jk})$. Si hubiera un camino $q$ de $v_i$ a $v_j$ con $w(q) < w(p_{ij})$, el paseo (*walk*, un camino que puede repetir vértices) $p_{0i}\,q\,p_{jk}$ iría de $v_0$ a $v_k$ con peso $w(p_{0i}) + w(q) + w(p_{jk}) < w(p)$, y $p$ no sería mínimo.

∎

Es el argumento de cortar y pegar de la programación dinámica del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html), y es la **subestructura óptima** (*optimal substructure*) del problema: como P–C–D–E es la ruta más corta a Los Cedros, P–C–D es la más corta a El Prado y C–D–E, la más corta de Centro a Los Cedros. De ahí sale también la **desigualdad triangular** (*triangle inequality*): para toda arista $(u, v)$, $\delta(s, v) \le \delta(s, u) + w(u, v)$, porque ir a $u$ por la ruta más corta y seguir por la arista es una manera, quizá no la mejor, de llegar a $v$.

Todos los algoritmos del capítulo mantienen, para cada vértice $v$, una **estimación** $d[v]$ de su distancia: el largo del mejor camino de $s$ a $v$ encontrado hasta ahora. Empiezan con $d[s] = 0$ y $d[v] = \infty$ para los demás, y la mejoran con una sola operación, la **relajación** (*relaxation*) de una arista:

```
def relajar(u, v, w):
    if d[u] + w < d[v]:      # ¿llegar a v por u es mejor que lo que ya se conoce?
        d[v] = d[u] + w
        padre[v] = u
```

Relajar es preguntarle a una arista si la desigualdad triangular se cumple y, si no se cumple, arreglarla.

*Diagrama: **Relajar una arista, y el orden en que relaja cada algoritmo.** Arriba, la avenida Bellavista–San Rafael. Antes, San Rafael se conoce por Mirador, a 4 + 7 = 11 km. Al relajar B–R, 6 + 2 = 8 es menor que 11: $d[R]$ baja a 8 y su padre pasa de M a B. En el medio, el pseudocódigo: $d[v]$ solo baja y siempre es el largo de un camino que existe. Abajo, los cinco algoritmos del capítulo como cinco maneras de ordenar las relajaciones, con cuándo sirve cada uno y su costo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-2))

Dos propiedades de la relajación bastan para demostrar casi todo lo que sigue.

**Lema 9.2** (propiedad de cota superior). Si se empieza con $d[s] = 0$ y $d[v] = \infty$ para $v \ne s$, y ningún ciclo negativo se alcanza desde $s$, después de cualquier sucesión de relajaciones vale $d[v] \ge \delta(s, v)$ para todo $v$, y si $d[v]$ alcanza $\delta(s, v)$ ya no cambia más.

**Demostración · [Lema 9.2](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-cota).** Por inducción en el número de relajaciones. Al inicio vale: $d[s] = 0 = \delta(s,s)$, porque sin ciclos negativos alcanzables volver a $s$ no puede costar menos que 0, e $\infty$ es mayor o igual que cualquier cosa. Si una relajación cambia $d[v]$, el nuevo valor es $d[u] + w(u,v) \ge \delta(s,u) + w(u,v) \ge \delta(s,v)$, por la hipótesis y la desigualdad triangular. Como $d[v]$ nunca baja de $\delta(s,v)$ y una relajación solo lo cambia para bajarlo, al alcanzarlo se queda quieto.

∎

**Lema 9.3** (propiedad de relajación de caminos). Sea $p = v_0 v_1 \dots v_k$ un camino mínimo con $v_0 = s$. Si se relajan sus aristas en orden, $(v_0, v_1)$, después $(v_1, v_2)$, y así hasta $(v_{k-1}, v_k)$, aunque entre medio se relajen otras aristas cualesquiera, al final $d[v_k] = \delta(s, v_k)$.

**Demostración · [Lema 9.3](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-relajar-caminos).** Por inducción en $i$: después de relajar $(v_{i-1}, v_i)$, $d[v_i] = \delta(s, v_i)$. Para $i = 0$, $d[s] = 0 = \delta(s,s)$ desde el principio. Supón que $d[v_{i-1}] = \delta(s, v_{i-1})$ antes de relajar $(v_{i-1}, v_i)$; por la cota superior, sigue así. Al relajar, $d[v_i] \le \delta(s, v_{i-1}) + w(v_{i-1}, v_i) = \delta(s, v_i)$, donde la igualdad es el [Lema 9.1](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-subcaminos): el tramo de $p$ hasta $v_i$ es mínimo. Con la cota superior, $d[v_i] = \delta(s, v_i)$, y no vuelve a cambiar.

∎

No importa cuántas relajaciones inútiles se hagan: basta que las aristas de cada camino mínimo se relajen alguna vez en orden. Los algoritmos que siguen son estrategias para garantizarlo gastando lo menos posible.

## Dijkstra con una cola de prioridad y su demostración de corrección

El algoritmo que Edsger Dijkstra publicó en 1959 sirve cuando ningún peso es negativo. Divide los vértices en **definitivos**, cuya distancia ya se conoce, y **pendientes**. En cada paso toma el pendiente con menor $d$, lo declara definitivo y relaja las aristas que salen de él. Es un algoritmo voraz (*greedy*, capítulo 11): elige lo mejor del momento y nunca se arrepiente.

Para encontrar rápido al pendiente con menor $d$ se usa una **cola de prioridad** (*priority queue*), el montículo (*heap*) del [capítulo 7](https://aaramirez.github.io/algoritmos/07-monticulos.html):

```
import heapq

def dijkstra(ady, s):
    dist = {v: float("inf") for v in ady}
    dist[s], padre = 0, {s: None}
    monticulo, definitivos = [(0, s)], set()
    while monticulo:
        d, u = heapq.heappop(monticulo)      # el pendiente con menor distancia
        if u in definitivos:                 # una copia vieja de u: se ignora
            continue
        definitivos.add(u)
        for v, w in ady[u]:
            if d + w < dist[v]:              # relajar (u, v)
                dist[v], padre[v] = d + w, u
                heapq.heappush(monticulo, (dist[v], v))
    return dist, padre
```

El módulo `heapq` de Python no tiene la operación de disminuir una llave, así que cuando $d[v]$ baja se inserta una copia nueva de $v$ y la vieja se descarta cuando sale. Es el **borrado perezoso** (*lazy deletion*) que el capítulo 7 describe junto a `disminuir_llave`.

Desde Puerto, los barrios salen en el orden de su distancia, y dos estimaciones bajan en el camino: San Rafael, de 11 a 8, y Los Cedros, de 12 a 11.

*Diagrama: **Dijkstra desde Puerto, paso a paso.** Cada fila es una extracción del montículo: a la izquierda, el barrio que sale y su distancia; en el medio, las estimaciones de los ocho barrios después de relajar sus avenidas (azul si ya es definitiva, naranja si bajó en ese paso, ∞ si todavía no se alcanzó); a la derecha, lo que queda en el montículo. San Rafael baja de 11 a 8 en el paso 4 y Los Cedros de 12 a 11 en el paso 6. Las entradas tachadas son copias viejas que se ignoran al salir.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-3))

> **Laboratorio interactivo: Mapa de reparto: elige origen y destino y mira a Dijkstra expandir nodos, con las distancias tentativas**
>
> Pulsa «Un paso» y sigue el montículo y la tabla: cada paso saca un barrio o relaja una de sus avenidas, y la lectura de abajo explica la cuenta. Cuando sale el destino, aparece su ruta. Después elige otro origen o destino, o pon una avenida en obras y cambia su largo: ¿cuánto tiene que crecer C–D para que la ruta a Los Cedros cambie? ¿Cuántas relajaciones hay siempre al final, y por qué son 2E?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-1

**Teorema 9.4** (corrección de Dijkstra). Si todos los pesos son no negativos, cuando Dijkstra declara definitivo a un vértice $u$ vale $d[u] = \delta(s, u)$. En particular, al terminar, $d[v] = \delta(s, v)$ para todo $v$, y los padres forman un árbol de caminos mínimos.

**Idea:** si el primer vértice que sale con un valor equivocado tuviera un camino más corto, ese camino cruzaría la frontera por un vértice que ya tenía su distancia correcta y que es más barato, y ese vértice habría salido antes.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dijkstra).** Supón que no, y sea $u$ el primer vértice que sale con $d[u] \ne \delta(s, u)$; por la cota superior, $d[u] > \delta(s, u)$, así que $\delta(s,u) < \infty$ y hay un camino mínimo $p$ de $s$ a $u$. Además $u \ne s$, porque $s$ sale primero con $d[s] = 0$. En el momento en que $u$ sale, $s$ es definitivo y $u$ no, así que $p$ tiene una primera arista $(x, y)$ con $x$ definitivo e $y$ pendiente. Como $x$ salió antes que $u$, por la elección de $u$ tenía $d[x] = \delta(s, x)$, y al salir relajó $(x, y)$. Por la relajación de caminos, $d[y] = \delta(s, y)$.

Como $y$ está antes que $u$ en $p$ y **ningún peso es negativo**, $\delta(s, y) \le \delta(s, u)$. Entonces

$$
d[y] = \delta(s, y) \le \delta(s, u) < d[u].
$$

Pero $u$ salió del montículo cuando $y$ también estaba pendiente, así que $d[u] \le d[y]$. Las dos desigualdades se contradicen. Los padres forman un árbol porque cada vértice alcanzable distinto de $s$ tiene exactamente un padre, que salió antes que él, y siguiéndolos se llega a $s$ por un camino de peso $d[v] = \delta(s,v)$.

∎

La demostración usa que los pesos no son negativos en un solo lugar, $\delta(s, y) \le \delta(s, u)$, y esa línea es la que se rompe en la sección siguiente.

**Costo.** Cada vértice sale una vez como definitivo y cada arista se relaja una vez desde cada extremo. Con el montículo binario y borrado perezoso hay a lo sumo $|E| + 1$ inserciones y otras tantas extracciones, de $O(\log |E|) = O(\log |V|)$ cada una: en total, $O((|V| + |E|) \log |V|)$. La versión original buscaba el mínimo recorriendo un arreglo, en $O(|V|^2)$, que gana cuando el grafo es denso. Con los montículos de Fibonacci (*Fibonacci heaps*), que disminuyen una llave en $O(1)$ amortizado, baja a $O(|E| + |V| \log |V|)$; están en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

Si solo interesa un destino, Dijkstra puede parar en cuanto ese destino sale del montículo: su distancia ya es definitiva.

### Práctica (en la terminal): Dijkstra sobre Ciudad Ejemplo, comprobado con networkx

Vas a programar Dijkstra con `heapq`, calcular las rutas desde el depósito y compararlas con la biblioteca networkx. Después vas a cerrar una avenida y ver qué rutas cambian. Crea la carpeta del curso con un entorno virtual (si ya la tienes de otro capítulo, basta con entrar, activarlo e instalar networkx):

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\algoritmos
cd $HOME\algoritmos
python -m venv .venv
.venv\Scripts\activate
pip install networkx

# macOS y Linux
mkdir -p ~/algoritmos
cd ~/algoritmos
python3 -m venv .venv
source .venv/bin/activate
pip install networkx
```

1. Guarda este programa como `caminos.py`:

```
"""Caminos mínimos desde el depósito de Tienda Ejemplo, en Puerto (Ciudad Ejemplo).

Dijkstra con un montículo binario (heapq) y la comprobación con networkx.
Uso: python caminos.py
"""
import heapq

BARRIOS = {"P": "Puerto", "C": "Centro", "M": "Mirador", "V": "La Vega",
           "D": "El Prado", "R": "San Rafael", "E": "Los Cedros", "B": "Bellavista"}
AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]

def adyacencia(avenidas):
    ady = {v: [] for v in BARRIOS}
    for u, v, km in avenidas:
        ady[u].append((v, km))
        ady[v].append((u, km))             # las avenidas son de doble sentido
    return ady

def dijkstra(ady, s):
    """Devuelve (dist, padre, extracciones, relajaciones)."""
    dist = {v: float("inf") for v in ady}
    padre = {s: None}
    dist[s] = 0
    monticulo, definitivos = [(0, s)], set()
    extracciones = relajaciones = 0
    while monticulo:
        d, u = heapq.heappop(monticulo)
        if u in definitivos:               # copia vieja: u ya salió con una distancia menor
            continue
        definitivos.add(u)
        extracciones += 1
        for v, km in ady[u]:
            relajaciones += 1
            if d + km < dist[v]:           # relajar la arista u-v
                dist[v] = d + km
                padre[v] = u
                heapq.heappush(monticulo, (dist[v], v))
    return dist, padre, extracciones, relajaciones

def ruta(padre, v):
    camino = []
    while v is not None:
        camino.append(v)
        v = padre[v]
    return "-".join(reversed(camino))

if __name__ == "__main__":
    import networkx as nx
    dist, padre, ext, rel = dijkstra(adyacencia(AVENIDAS), "P")
    print("Desde el depósito en Puerto:")
    for v in sorted(dist, key=dist.get):
        print(f"  {BARRIOS[v]:<11} {dist[v]:>3} km   {ruta(padre, v)}")
    print(f"{ext} extracciones y {rel} relajaciones (2E = {2 * len(AVENIDAS)})")

    G = nx.Graph()
    G.add_weighted_edges_from(AVENIDAS, weight="km")
    print("networkx da las mismas distancias:", nx.single_source_dijkstra_path_length(G, "P", weight="km") == dist)

    # Una obra cierra la avenida Centro-El Prado: ¿qué rutas cambian?
    sin_cd = [a for a in AVENIDAS if {a[0], a[1]} != {"C", "D"}]
    dist2, padre2, _, _ = dijkstra(adyacencia(sin_cd), "P")
    for v in BARRIOS:
        if dist2[v] != dist[v]:
            print(f"Sin la avenida C-D, {BARRIOS[v]} pasa de {dist[v]} a {dist2[v]} km: {ruta(padre2, v)}")
```

2. Córrelo:

```
# Windows
python caminos.py

# macOS y Linux
python3 caminos.py
```

**Qué observar:** las distancias y las rutas son las de la figura, hay 8 extracciones y 28 relajaciones (el doble de las 14 avenidas) y networkx confirma los números. Al cerrar Centro–El Prado solo cambian El Prado, a 9 km por La Vega, y Los Cedros, a 12 por Bellavista: una obra en una avenida del árbol solo cambia las rutas del subárbol que cuelga de ella.

## Pesos negativos: Bellman-Ford y la detección de ciclos negativos

Los kilómetros nunca son negativos, pero los costos sí pueden serlo. Supón que el área de reparto mide cada tramo en costo neto (combustible menos lo que se cobra) y que el tramo de Mirador a Centro incluye recoger una devolución que la tienda cobra: su costo neto es de **−2**. El tramo tiene sentido, de Mirador hacia Centro, así que el grafo ahora es **dirigido** y sus aristas son **arcos** (*arcs*).

Con un arco negativo, Dijkstra falla. En el grafo de la figura, Centro sale con 3 antes que Mirador, que tiene 4. Cuando sale Mirador y relaja M→C, ofrece $4 - 2 = 2 < 3$, pero Centro ya es definitivo, y el error se arrastra a La Vega y a El Prado: un camino puede abaratarse **después** de pasar por un vértice más caro.

En un grafo no dirigido, una arista negativa ya es un ciclo negativo: se va y se vuelve por ella. Por eso los pesos negativos se estudian en grafos dirigidos.

El algoritmo de **Bellman-Ford** no elige un orden inteligente: relaja **todos** los arcos, en cualquier orden, y repite la ronda $|V| - 1$ veces. Después hace una ronda más de control.

```
def bellman_ford(vertices, arcos, s):
    dist = {v: float("inf") for v in vertices}
    dist[s] = 0
    for ronda in range(len(vertices) - 1):
        for u, v, w in arcos:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    hay_ciclo = any(dist[u] + w < dist[v] for u, v, w in arcos)   # ronda de control
    return dist, hay_ciclo
```

Lo encontraron por separado Shimbel (1955), Ford (1956), Bellman (1958) y Moore (1959).

**Teorema 9.5** (corrección de Bellman-Ford). Si desde $s$ no se alcanza ningún ciclo de peso negativo, después de $|V| - 1$ rondas vale $d[v] = \delta(s, v)$ para todo $v$ y la ronda de control no mejora nada. Si desde $s$ se alcanza un ciclo negativo, la ronda de control mejora algún $d[v]$.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-bellman-ford).** *Sin ciclos negativos.* Sea $v$ alcanzable y sea $p = v_0 \dots v_k$ un camino mínimo simple de $s$ a $v$, con $k \le |V| - 1$. La ronda $i$ relaja todos los arcos, entre ellos $(v_{i-1}, v_i)$: los arcos de $p$ se relajan en orden, uno por ronda, y por la relajación de caminos, tras la ronda $k$ vale $d[v] = \delta(s, v)$. Si $v$ no es alcanzable, $d[v]$ sigue en $\infty$ por la cota superior. Como entonces $d[v] = \delta(s,v)$ para todo $v$ y la desigualdad triangular vale, ninguna relajación de control mejora nada.

*Con un ciclo negativo.* Sea $c = v_0 v_1 \dots v_k$, con $v_k = v_0$, un ciclo alcanzable con $\sum_{i=1}^{k} w(v_{i-1}, v_i) < 0$; tras las $|V|-1$ rondas, sus $d[v_i]$ son finitos. Si la ronda de control no mejorara nada, valdría $d[v_i] \le d[v_{i-1}] + w(v_{i-1}, v_i)$ para cada $i$. Sumando las $k$ desigualdades, como cada vértice del ciclo aparece una vez a cada lado,

$$
\sum_{i=1}^{k} d[v_i] \le \sum_{i=1}^{k} d[v_{i-1}] + \sum_{i=1}^{k} w(v_{i-1}, v_i) \quad\Longrightarrow\quad 0 \le \sum_{i=1}^{k} w(v_{i-1}, v_i),
$$

lo que contradice que el ciclo es negativo.

∎

Hay $|V|$ rondas de $|E|$ relajaciones: el costo es $O(|V|\,|E|)$, mucho más que Dijkstra. Si una ronda completa no cambió nada, se puede parar. El orden de los arcos importa para la velocidad, no para la corrección.

*Diagrama: **Un arco negativo.** A la izquierda, el grafo dirigido con el tramo M→C de costo −2. Junto a cada vértice, lo que calcula Dijkstra y la distancia correcta: Dijkstra deja Centro en 3, La Vega en 7 y El Prado en 9, y lo correcto es 2, 6 y 8. A la derecha, Bellman-Ford con los arcos en el peor orden posible, del último al primero. Cada ronda alarga en un arco los caminos que ya son correctos (en naranja, lo que cambió): el camino P→M→C→V→D tiene cuatro arcos y queda listo en la ronda 4. La ronda de control, en verde, no cambia nada.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-4))

> **Laboratorio interactivo: Pon una arista negativa y mira a Dijkstra equivocarse y a Bellman-Ford acertar**
>
> Mueve el costo del tramo M→C y pulsa «Hasta el final»: la tabla de abajo compara a los dos algoritmos con la respuesta correcta. ¿Desde qué valor se equivoca Dijkstra, y por qué justo desde ahí? Después marca el tramo de vuelta C→M y deja el costo de M→C en −2: aparece un ciclo negativo; mira qué dice la ronda de control. Avanza con «Un paso de cada uno» para ver en qué ronda se estabiliza Bellman-Ford con estos arcos, que están en el orden favorable.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-3

Bellman-Ford tiene una virtud que Dijkstra no tiene: cada vértice puede hacer su parte solo con lo que le cuentan sus vecinos. Esa versión distribuida es la base del enrutamiento por **vector distancia** (*distance vector*) de la última sección.

## Caminos mínimos en un grafo acíclico en tiempo lineal

Si el grafo dirigido no tiene ciclos, es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG), y hay un orden que garantiza la relajación de caminos sin repetir nada: el **orden topológico** (*topological order*) del capítulo 8, en el que cada arco va de un vértice anterior a uno posterior. Se recorren los vértices en ese orden y se relajan los arcos que salen de cada uno, una sola vez.

```
def caminos_en_dag(orden_topologico, sucesores, s):
    dist = {v: float("inf") for v in orden_topologico}
    dist[s] = 0
    for u in orden_topologico:
        for v, w in sucesores[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    return dist
```

**Teorema 9.6** (caminos mínimos en un grafo acíclico). En un grafo dirigido acíclico, con pesos de cualquier signo, el algoritmo anterior termina con $d[v] = \delta(s, v)$ para todo $v$, en tiempo $\Theta(|V| + |E|)$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dag).** Sin ciclos no hay ciclos negativos, así que las distancias están bien definidas. Si $v$ es alcanzable, sea $p = v_0 \dots v_k$ un camino mínimo de $s$ a $v$. En el orden topológico, $v_0, v_1, \dots, v_k$ aparecen en ese orden, y el algoritmo relaja $(v_{i-1}, v_i)$ cuando procesa $v_{i-1}$: los arcos de $p$ se relajan en orden, y por la relajación de caminos $d[v] = \delta(s,v)$. Si no es alcanzable, sigue en $\infty$. El orden topológico cuesta $\Theta(|V| + |E|)$ con una búsqueda en profundidad (*depth-first search*, DFS), y el recorrido mira cada vértice y cada arco una vez.

∎

El mismo recorrido da el **camino más largo**, que en un grafo general es tan difícil como los problemas del capítulo 14 (cambiar los signos crea ciclos negativos). Sin ciclos basta usar `max` en lugar de `min`.

Así se calcula el **camino crítico** (*critical path*) de un proyecto. Las nueve tareas de un pedido, con las dependencias del capítulo 8, tienen cada una su duración. Una tarea empieza cuando terminan todas las que la preceden, así que su inicio más temprano es el camino más largo que llega a ella. Un solo recorrido en orden topológico da **28 minutos**, por pago, reservar, recoger, empacar, despachar y notificar: acortar la factura no adelanta nada; acortar la recogida en bodega, sí. Es el **método del camino crítico** (*Critical Path Method*, CPM) de planificación de proyectos, tema de [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

*Diagrama: **El camino crítico de un pedido.** Las nueve tareas como un grafo acíclico: cada arco sale de una tarea que tiene que terminar antes de que empiece la otra, y pesa lo que dura la tarea de la que sale. En cada recuadro, la duración y el minuto más temprano en que la tarea puede empezar, que es el camino más largo que llega a ella. El camino crítico, en rosa, suma 2 + 1 + 12 + 8 + 4 + 1 = 28 minutos. Abajo, el orden topológico con que se recorre.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-5))

Es también la programación dinámica del capítulo 12 vista de otro modo: llenar la tabla en orden topológico es calcular caminos mínimos, o máximos, en el grafo acíclico de los subproblemas.

## Todos los pares: Floyd-Warshall

Para recorridos con varias paradas, el área de reparto necesita la distancia entre **cada par** de barrios. Una opción es correr Dijkstra desde cada vértice, con costo $O(|V|(|V| + |E|)\log |V|)$. Otra, que admite pesos negativos y es muy corta de programar, es el algoritmo de **Floyd-Warshall**, que publicó Robert Floyd en 1962 sobre una idea de Stephen Warshall, del mismo año, para la clausura transitiva (*transitive closure*), saber quién alcanza a quién; Bernard Roy había llegado a lo mismo en 1959.

Numera los vértices $1, \dots, n$ y llama $d_k(i, j)$ al largo del camino mínimo de $i$ a $j$ cuyos vértices **intermedios** están todos en $\{1, \dots, k\}$. Con $k = 0$ no se permite ningún intermedio: $d_0(i, j)$ es $w(i, j)$ si hay arista, 0 si $i = j$ e $\infty$ si no. Con $k = n$ se permite todo, y $d_n(i, j) = \delta(i, j)$.

**Teorema 9.7** (recurrencia de Floyd-Warshall). Si el grafo no tiene ciclos negativos, para $k \ge 1$:

$$
d_k(i, j) = \min\big(d_{k-1}(i, j),\ d_{k-1}(i, k) + d_{k-1}(k, j)\big).
$$

**Demostración · [Teorema 9.7](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-floyd).** Sea $p$ un camino mínimo de $i$ a $j$ con intermedios en $\{1, \dots, k\}$; sin ciclos negativos, se puede tomar simple. Si $k$ no es un intermedio de $p$, todos sus intermedios están en $\{1, \dots, k-1\}$ y $w(p) = d_{k-1}(i,j)$. Si lo es, aparece una sola vez y parte a $p$ en un tramo de $i$ a $k$ y otro de $k$ a $j$, los dos con intermedios en $\{1, \dots, k-1\}$; por cortar y pegar, cada tramo es mínimo en su clase y $w(p) = d_{k-1}(i,k) + d_{k-1}(k,j)$. Así $d_k(i,j)$ es uno de los dos términos. Y es el menor, porque cada término es el peso de un paseo de $i$ a $j$ con intermedios en $\{1, \dots, k\}$, y sin ciclos negativos un paseo no pesa menos que el camino simple que contiene.

∎

El programa es la recurrencia con tres ciclos anidados, y el de afuera es $k$:

```
for k in vertices:                # permitir k como intermedio
    for i in vertices:
        for j in vertices:
            if D[i][k] + D[k][j] < D[i][j]:
                D[i][j] = D[i][k] + D[k][j]
```

Basta una sola matriz, que se reescribe en el lugar: durante la vuelta $k$, la fila y la columna de $k$ no cambian, porque $D[k][k] = 0$. El costo es $\Theta(|V|^3)$ en tiempo y $\Theta(|V|^2)$ en memoria, sin importar cuántas aristas haya. Y detecta ciclos negativos: hay uno si y solo si al final algún $D[i][i]$ es negativo.

*Diagrama: **Dos vueltas de Floyd-Warshall en Ciudad Ejemplo.** La matriz después de la vuelta k = C (izquierda) y de la vuelta k = V (derecha), en el orden P, C, M, V, D, R, E, B. En azul, la fila y la columna de k, que no cambian en su vuelta; en naranja, las casillas que bajan, con el valor viejo y el nuevo. Con Centro como intermedio aparecen cinco pares que seguían en ∞, como P–V = 3 + 4 = 7; con La Vega bajan tres que ya tenían valor, como C–R, de 9 a 8. La vuelta k = P, antes, había agregado B–C = 9 y B–M = 10.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-7))

En Ciudad Ejemplo, la tabla completa es esta (simétrica, porque las avenidas son de doble sentido); la fila de Puerto repite las distancias de Dijkstra:

| km | P | C | M | V | D | R | E | B |
|---|---|---|---|---|---|---|---|---|
| **P** Puerto | 0 | 3 | 4 | 7 | 8 | 8 | 11 | 6 |
| **C** Centro | 3 | 0 | 2 | 4 | 5 | 8 | 8 | 9 |
| **M** Mirador | 4 | 2 | 0 | 3 | 5 | 7 | 8 | 9 |
| **V** La Vega | 7 | 4 | 3 | 0 | 2 | 4 | 5 | 6 |
| **D** El Prado | 8 | 5 | 5 | 2 | 0 | 6 | 3 | 8 |
| **R** San Rafael | 8 | 8 | 7 | 4 | 6 | 0 | 5 | 2 |
| **E** Los Cedros | 11 | 8 | 8 | 5 | 3 | 5 | 0 | 6 |
| **B** Bellavista | 6 | 9 | 9 | 6 | 8 | 2 | 6 | 0 |

El par más alejado es Puerto y Los Cedros, a 11 km. El depósito quedó en uno de los extremos de la ciudad: desde La Vega, en cambio, ningún barrio está a más de 7 km.

### Práctica (en la terminal): Bellman-Ford con un tramo negativo y la tabla de todos los pares

Vas a correr Bellman-Ford sobre el grafo del tramo con devolución, con y sin ciclo negativo, y a calcular con Floyd-Warshall la tabla de distancias de la ciudad. Usa la carpeta `algoritmos` con el entorno activado y el `caminos.py` de la práctica anterior en la misma carpeta.

1. Guarda este programa como `todos_los_pares.py`:

```
"""Bellman-Ford con un tramo negativo y Floyd-Warshall para todos los pares de barrios.

Usa caminos.py (la práctica anterior). Uso: python todos_los_pares.py
"""
from caminos import AVENIDAS, BARRIOS, adyacencia, dijkstra

INF = float("inf")

def bellman_ford(vertices, arcos, s):
    """Devuelve (dist, rondas hechas, hay ciclo negativo alcanzable)."""
    dist = {v: INF for v in vertices}
    dist[s] = 0
    for ronda in range(1, len(vertices)):          # V - 1 rondas como máximo
        cambio = False
        for u, v, w in arcos:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                cambio = True
        if not cambio:                             # nada cambió: ya son las definitivas
            break
    ciclo = any(dist[u] + w < dist[v] for u, v, w in arcos)   # la ronda de control
    return dist, ronda, ciclo

# Un tramo con bono por recoger una devolución: M -> C cuesta -2 (orden de arcos desfavorable)
arcos = [("V", "D", 2), ("C", "V", 4), ("M", "C", -2), ("P", "M", 4), ("P", "C", 3)]
print("Bellman-Ford:", bellman_ford("PCMVD", arcos, "P"))
print("Con la vuelta C -> M de costo 1:", bellman_ford("PCMVD", arcos + [("C", "M", 1)], "P"))

def floyd_warshall(vertices, avenidas):
    D = {(i, j): 0 if i == j else INF for i in vertices for j in vertices}
    for u, v, km in avenidas:
        D[u, v] = D[v, u] = km
    for k in vertices:                             # permitir k como barrio intermedio
        for i in vertices:
            for j in vertices:
                if D[i, k] + D[k, j] < D[i, j]:
                    D[i, j] = D[i, k] + D[k, j]
    return D

orden = "PCMVDREB"
D = floyd_warshall(orden, AVENIDAS)
print("\n    " + " ".join(f"{j:>3}" for j in orden))
for i in orden:
    print(f"{i:>3} " + " ".join(f"{D[i, j]:>3}" for j in orden))
ady = adyacencia(AVENIDAS)
iguales = all(dijkstra(ady, s)[0][t] == D[s, t] for s in orden for t in orden)
print("Coincide con correr Dijkstra desde cada barrio:", iguales)
mas_lejos = max(D, key=D.get)
print(f"El par más alejado: {BARRIOS[mas_lejos[0]]} y {BARRIOS[mas_lejos[1]]}, a {D[mas_lejos]} km")
```

2. Córrelo:

```
# Windows
python todos_los_pares.py

# macOS y Linux
python3 todos_los_pares.py
```

**Qué observar:** con los arcos en el peor orden, Bellman-Ford usa las 4 rondas de la figura y entrega Centro 2, La Vega 6 y El Prado 8. Con el tramo de vuelta, el ciclo M→C→M cuesta −1 y la ronda de control lo delata (`True`); las distancias que imprime no significan nada. La matriz de Floyd-Warshall es la tabla de arriba, coincide con las 8 corridas de Dijkstra, y el par más alejado es Puerto y Los Cedros, a 11 km.

## A*: Dijkstra con una brújula, y cuándo la heurística es admisible

Dijkstra no sabe adónde va: se expande como una mancha de aceite, y si el destino está al este gasta lo mismo explorando el oeste. Cuando se busca la ruta a **un** destino y se sabe algo de la geometría, se puede hacer mejor.

> **Imagínalo así.** Si buscas una dirección en una ciudad que no conoces y ves a lo lejos la torre que está al lado, no recorres todas las calles a la misma distancia de donde estás: prefieres las que te acercan a la torre. No estás seguro de que lleguen (puede haber un río en medio), pero es una buena apuesta. A* es Dijkstra con esa brújula.

El algoritmo **A*** («A estrella», *A-star*) es de Peter Hart, Nils Nilsson y Bertram Raphael (1968), que lo crearon en el Stanford Research Institute (SRI) para que el robot Shakey planificara sus movimientos. Agrega una **heurística** (*heuristic*) $h(v)$, una estimación de lo que falta de $v$ al destino $t$, y ordena el montículo por

$$
f(v) = g(v) + h(v),
$$

donde $g(v)$ es el $d[v]$ de Dijkstra, lo ya recorrido. Todo lo demás es igual. Con $h = 0$, A* **es** Dijkstra.

**Definición 9.8** (heurística admisible y consistente). Una heurística $h$ para el destino $t$ es **admisible** (*admissible*) si nunca sobrestima: $h(v) \le \delta(v, t)$ para todo $v$. Es **consistente** (*consistent*), o monótona, si $h(t) = 0$ y $h(u) \le w(u, v) + h(v)$ para toda arista $(u, v)$: una desigualdad triangular entre la estimación y las aristas.

Toda heurística consistente es admisible: siguiendo un camino mínimo $v = v_0, \dots, v_k = t$ y sumando las desigualdades, $h(v) \le w(v_0, v_1) + \dots + w(v_{k-1}, v_k) + h(t) = \delta(v, t)$. En un mapa de calles, la distancia en línea recta es consistente, porque ninguna calle es más corta que la recta. En una cuadrícula donde solo se avanza en horizontal o en vertical, lo es la **distancia Manhattan** (*Manhattan distance*) $|\Delta x| + |\Delta y|$.

**Teorema 9.9** (A* con heurística consistente). Si los pesos son no negativos y $h$ es consistente, A* devuelve un camino mínimo hasta $t$, y nunca necesita volver a abrir un vértice que ya expandió.

**Idea:** A* es Dijkstra en un grafo con los pesos corregidos por la heurística, y esos pesos no son negativos.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-astar).** Define los **pesos reducidos** $w_h(u, v) = w(u, v) - h(u) + h(v)$. Por la consistencia, $w_h(u, v) \ge 0$. En cualquier camino $p$ de $s$ a $v$ la suma es telescópica: $w_h(p) = w(p) - h(s) + h(v)$. Entre todos los caminos de $s$ a un mismo $v$, los pesos reducidos difieren de los originales en la misma constante $h(v) - h(s)$, así que los caminos mínimos son los mismos, y Dijkstra con $w_h$ mantiene $d_h[v] = d[v] - h(s) + h(v)$. Ordenar por $d_h[v]$ es ordenar por $d[v] + h(v) = f(v)$, porque $h(s)$ es la misma para todos. Entonces A* hace exactamente lo que hace Dijkstra en el grafo con pesos $w_h \ge 0$, y por el [Teorema 9.4](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#c9-dijkstra) cada vértice sale con su distancia correcta y sale una sola vez. En particular, $t$.

∎

Una heurística que sobrestima, en cambio, puede hacer que A* se apure y devuelva una ruta más larga que la óptima. Entre $h = 0$ (Dijkstra, sin brújula) y la heurística perfecta $h(v) = \delta(v, t)$, que solo expande la ruta, está todo el arte: cuanto más se acerca $h$ a la distancia real, sin pasarse, menos expande A*.

*Diagrama: **Dijkstra frente a A* en una cuadrícula.** El mismo mapa de 16 por 9 casillas, con una manzana larga en el medio, el origen O a la izquierda y el destino D a la derecha. Dijkstra, a la izquierda, expande 112 casillas: una mancha que crece igual hacia todos lados. A*, con la distancia Manhattan, expande 44, estiradas hacia D y hacia el hueco de abajo. Las dos rutas, en morado, miden 17 cuadras.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-diagrama-6))

> **Laboratorio interactivo: Dijkstra frente a A*: el mismo mapa, con el número de nodos que explora cada uno**
>
> Pulsa «Reproducir» y mira las dos fronteras crecer en el mismo mapa: el contador de cada lado dice cuántas casillas expandió. Toca el mapa para poner o quitar manzanas, o cambia el selector para mover O o D. Después elige la heurística «Manhattan × 3», que sobrestima, y pulsa «Destino bajo la manzana»: ¿cuántas casillas se ahorra A* y qué precio paga? Con h = 0, ¿en qué se diferencia de Dijkstra?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/09-caminos-minimos.html#09-lab-2

## Dónde se usan: mapas, enrutadores y videojuegos (el enrutamiento de Internet está en Redes de computadoras)

**Mapas.** En la red vial de un país, con millones de esquinas, un Dijkstra por consulta es demasiado lento. Los navegadores combinan A*, la **búsqueda bidireccional** (*bidirectional search*), que avanza desde los dos extremos, y atajos precalculados, las **jerarquías de contracción** (*contraction hierarchies*), con las que cada consulta explora unos pocos cientos de vértices. Así trabaja OSRM (*Open Source Routing Machine*), el motor de rutas libre de OpenStreetMap.

**Enrutadores.** En los protocolos de **estado de enlace** (*link state*), como OSPF (*Open Shortest Path First*) e IS-IS (*Intermediate System to Intermediate System*, de sistema intermedio a sistema intermedio), cada router recibe el mapa completo de la red y corre Dijkstra. En los de **vector distancia**, como RIP (*Routing Information Protocol*), cada router solo sabe lo que le dicen sus vecinos, y el cálculo es un Bellman-Ford distribuido. OSPF y RIP están definidos en los [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) y [2453](https://www.rfc-editor.org/rfc/rfc2453) (*Request for Comments*, la serie de normas de Internet). Todo eso está en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html).

**Videojuegos y bibliotecas.** Los personajes de un videojuego usan A* sobre una cuadrícula o sobre una **malla de navegación** (*navigation mesh*), polígonos que cubren el suelo transitable. En Python, networkx trae `dijkstra_path`, `bellman_ford_path`, `floyd_warshall` y `astar_path`, y `scipy.sparse.csgraph.shortest_path` los ofrece sobre matrices dispersas.

> **Un caso real.** Dijkstra contó en una entrevista de 2001 que diseñó su algoritmo en 1956, en unos veinte minutos, en la terraza de un café de Ámsterdam, sin lápiz ni papel. Necesitaba un problema que cualquiera entendiera para mostrar la computadora ARMAC, y eligió la ruta más corta entre ciudades de los Países Bajos, sobre un mapa de 64 ciudades. Lo publicó en 1959, en una nota de tres páginas que resolvía también el árbol generador mínimo del capítulo 10. Según él, no tener lápiz lo obligó a evitar toda complicación evitable.

> **En la práctica.** **El área de reparto de la tienda.** Corre Dijkstra desde el depósito cada mañana y cada vez que una obra cierra una avenida, y guarda la tabla de todos los pares para armar recorridos con varias entregas. Pero pasar una vez por cada barrio y volver es otro problema, el del agente viajero: en Ciudad Ejemplo, el mejor recorrido por las avenidas, C–P–B–R–E–D–V–M–C, mide 26 km, y no se conoce un algoritmo eficiente para hallarlo (capítulo 14).

## La idea clave

Una distancia en un grafo ponderado se calcula con estimaciones que empiezan en infinito y solo bajan al **relajar** una arista: si llegar a $v$ por $u$ es mejor, se anota. Si las aristas de cada camino mínimo se relajan alguna vez en orden, las estimaciones llegan a la distancia exacta, y los algoritmos difieren en ese orden. **Dijkstra** relaja desde el vértice pendiente más cercano, sin pesos negativos, en $O((V + E)\log V)$ con un montículo. **Bellman-Ford** relaja todo $V - 1$ veces, en $O(VE)$, y delata los ciclos negativos con una ronda más. En un **grafo acíclico** basta el orden topológico, en tiempo lineal, y sirve para el camino crítico. **Floyd-Warshall** agrega un intermedio por vez y da todos los pares en $\Theta(V^3)$. **A*** suma una estimación consistente de lo que falta y explora menos sin perder la ruta óptima. Todos los algoritmos de caminos mínimos relajan aristas; difieren en el orden en que lo hacen.

## Pruébate

### Pruébate

- **En el Dijkstra desde Puerto, ¿cuántas veces entra San Rafael al montículo y con qué valores?**
  Respuesta: Dos: con 11, cuando sale Mirador (4 + 7), y con 8, cuando sale Bellavista (6 + 2). La copia de 11 sale después de Los Cedros y se descarta porque San Rafael ya es definitivo.
- **¿Qué línea de la demostración de Dijkstra usa que los pesos no son negativos?**
  Respuesta: La que dice que $\delta(s, y) \le \delta(s, u)$ porque $y$ está antes que $u$ en un camino mínimo. Con un arco negativo después de $y$, el camino puede abaratarse más adelante y esa desigualdad falla.
- **Si a todos los pesos se les suma la misma constante para que ninguno sea negativo, ¿se puede usar Dijkstra?**
  Respuesta: No: un camino de $k$ aristas sube $k$ veces la constante, así que se castigan los caminos con más aristas y el mínimo puede cambiar. En el grafo del tramo M→C con −2, sumar 2 a todo hace que P→C (5) le gane a P→M→C (6 + 0 = 6), cuando en realidad P→M→C es mejor (2 < 3).
- **¿Por qué Bellman-Ford hace $|V| - 1$ rondas y no menos?**
  Respuesta: Porque un camino mínimo simple puede tener hasta $|V| - 1$ arcos, y en el peor orden de los arcos cada ronda solo garantiza un arco más. Si una ronda no cambia nada, se puede parar antes.
- **En Floyd-Warshall, ¿por qué el ciclo de $k$ tiene que ser el de afuera?**
  Respuesta: Porque $d_k$ se calcula a partir de $d_{k-1}$ completa: antes de permitir el intermedio $k$, todas las distancias con intermedios en $\{1, \dots, k-1\}$ tienen que estar listas. Con $k$ adentro, se combinarían caminos que todavía no son mínimos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se detecta una oportunidad de arbitraje entre monedas con Bellman-Ford, y por qué hace falta tomar el logaritmo de los tipos de cambio?
   Pista: busca «currency arbitrage negative cycle Bellman-Ford logarithm».
2. ¿Qué hace el algoritmo de Johnson para calcular todos los pares con pesos negativos usando Dijkstra, y qué papel cumple Bellman-Ford en él?
   Pista: busca «Johnson's algorithm reweighting potential».
3. ¿Qué es la técnica ALT (A*, *landmarks* y desigualdad triangular) y cómo elige sus puntos de referencia?
   Pista: busca «Goldberg Harrelson 2005 computing the shortest path A* meets graph theory».
4. ¿Qué es el problema de la cuenta al infinito (*count to infinity*) en RIP y cómo lo mitiga el horizonte dividido (*split horizon*)?
5. ¿Qué es el algoritmo de Thorup (1999) y en qué modelo calcula caminos mínimos desde un origen en tiempo lineal?
   Pista: busca «Thorup undirected single-source shortest paths linear time».

## Para saber más

### Para saber más

- [A note on two problems in connexion with graphs](https://doi.org/10.1007/BF01386390) · el artículo original de Dijkstra, de 1959, en inglés
- [Introduction to the A* Algorithm](https://www.redblobgames.com/pathfinding/a-star/introduction.html) · la explicación interactiva de Red Blob Games, de BFS a Dijkstra y A* en cuadrículas, en inglés
- [Shortest Paths, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/08-sssp.pdf) · el capítulo de caminos mínimos desde un origen de su libro gratuito, con Dijkstra, Bellman-Ford y grafos acíclicos, en inglés
- [Shortest Paths en networkx](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html) · la documentación de los algoritmos de caminos mínimos de la biblioteca, en inglés

---

# Árboles generadores mínimos y unión-búsqueda

*Tienda Ejemplo tiene el depósito de Puerto y siete bodegas de barrio en Ciudad Ejemplo, y quiere unirlos con lanzaderas diarias por las avenidas, gastando lo menos posible. De los 56 km de avenidas le bastan 19. Este capítulo demuestra por qué, con la propiedad del corte, y construye la red con tres algoritmos voraces: Kruskal, con la estructura de unión-búsqueda; Prim, con un montículo, y Borůvka, que se reparte entre muchos procesadores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/10-arboles-generadores.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: tender la red de bodegas al menor costo

El depósito de Tienda Ejemplo está en Puerto, y desde allí salen los repartos del capítulo 9. Para entregar más rápido, la tienda abrió una **bodega de barrio** en cada uno de los otros siete barrios de Ciudad Ejemplo. Cada mañana la mercancía tiene que llegar a todas, y para eso el área de reparto contrata **lanzaderas**: una camioneta que va y viene por una avenida entre las bodegas de sus extremos. Cada una cuesta según los km de su avenida, y la mercancía puede hacer transbordo en cualquier bodega.

La pregunta es qué avenidas cubrir. Con las 14 se gastan 56 km, y sobra mucho: si de Centro se llega a Mirador y de Mirador a La Vega, una lanzadera directa de Centro a La Vega es un lujo. Lo que se necesita es que desde Puerto se llegue a todas las bodegas, por el camino que sea, con el menor total de kilómetros.

> **Imagínalo así.** Piensa en unir con mangueras ocho tanques de agua. No importa por cuántos tanques pase el agua para llegar a uno, solo que llegue, y cada metro de manguera cuesta. Nunca vale la pena cerrar un circuito: si el agua ya llega de A a C pasando por B, una manguera de A a C no agrega nada. Y hay una regla de bolsillo: si divides los tanques en dos bandos, la manguera más corta entre los dos bandos siempre sirve.

En el lenguaje del capítulo 8, la ciudad es un **grafo no dirigido con pesos** (*weighted undirected graph*) $G = (V, E)$: 8 vértices, 14 aristas y un peso $w(e) > 0$ por arista, los km. Un subconjunto de aristas que conecta todos los vértices y no tiene ciclos es un **árbol generador** (*spanning tree*): tiene exactamente $|V| - 1$ aristas, 7 en la ciudad. Un **árbol generador mínimo** (*minimum spanning tree*, AGM o MST) es uno de peso total mínimo. Como los pesos son positivos, la red más barata que conecta todo es siempre un árbol: si tuviera un ciclo, quitar una arista del ciclo la dejaría conectada y más barata. La teoría de los árboles está en [Matemáticas discretas, cap. 10](https://aaramirez.github.io/matematicas-discretas/10-arboles.html).

La ciudad tiene 1.122 árboles generadores, y probarlos todos no es un método: un grafo completo (*complete graph*, con una arista entre cada par de vértices) de $n$ vértices tiene $n^{n-2}$ (la fórmula de Cayley), más de $10^{40}$ con 30 vértices. Los algoritmos de este capítulo encuentran el mínimo en tiempo $O(E \log V)$, y en la ciudad dan **19 km**: C–M, V–D, R–B, C–P, M–V, D–E y V–R, la misma red de fibra mínima de Matemáticas discretas con otro nombre.

*Diagrama: **Árbol generador mínimo frente a árbol de caminos mínimos.** Los dos usan 7 de las 14 avenidas y llegan al depósito de Puerto y a las siete bodegas de barrio. A la izquierda, en verde, el árbol generador mínimo: 19 km de lanzaderas en total. A la derecha, en azul, el árbol de caminos mínimos desde el depósito de Puerto que calculó Dijkstra en el capítulo 9: 27 km. Junto a cada barrio, la distancia desde Puerto siguiendo las lanzaderas del árbol: en el mínimo, Bellavista queda a 14 km; en el de caminos mínimos, a 6.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-1))

Son dos problemas distintos que se confunden con facilidad. El árbol de caminos mínimos minimiza la distancia **de cada bodega al depósito**; el árbol generador mínimo, la **suma** de las avenidas, sin preocuparse de cuánto viaja cada paquete. El mínimo ahorra 8 km de lanzaderas, pero lleva la mercancía de Bellavista por un rodeo de 14 km.

## La propiedad del corte y la del ciclo

Todos los algoritmos del capítulo son **voraces** (*greedy*): agregan la arista que parece mejor en ese momento y nunca se arrepienten. Que esa elección local no arruine la solución global hay que demostrarlo (el capítulo 11 trata eso), y aquí basta un teorema.

Un **corte** (*cut*) de $G$ es una partición de los vértices en dos grupos, $S$ y $V \setminus S$. Una arista **cruza** el corte si tiene un extremo en cada grupo. Un corte **respeta** un conjunto de aristas $A$ si ninguna arista de $A$ lo cruza. Y una arista que cruza el corte es **ligera** (*light edge*) si ninguna otra arista que lo cruza pesa menos.

**Teorema 10.1** (propiedad del corte). Sea $A$ un conjunto de aristas contenido en algún árbol generador mínimo de $G$. Sea $(S, V \setminus S)$ un corte que respeta $A$ y sea $e$ una arista ligera que lo cruza. Entonces $A \cup \{e\}$ también está contenido en algún árbol generador mínimo.

**Demostración · [Teorema 10.1](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-corte).** **Idea:** un intercambio. Si el árbol mínimo que contiene a $A$ no usa $e$, se le cambia por $e$ una arista suya que cruza el mismo corte, y el peso no sube.

Sea $T$ un árbol generador mínimo con $A \subseteq T$. Si $e \in T$, no hay nada que probar. Si no, sea $e = uv$ con $u \in S$ y $v \notin S$. En $T$ hay un único camino de $u$ a $v$; empieza en $S$ y termina fuera, así que alguna arista $f$ de ese camino cruza el corte. Como el corte respeta $A$, $f \notin A$. Sea $T' = T - f + e$. Quitar $f$ parte a $T$ en dos pedazos, uno con $u$ y otro con $v$ (porque $f$ estaba en su único camino), y $e$ los vuelve a unir: $T'$ es conexo, tiene $|V| - 1$ aristas y es un árbol generador. Como $e$ es ligera, $w(e) \le w(f)$, así que $w(T') = w(T) - w(f) + w(e)$ es a lo sumo $w(T)$. Entonces $T'$ también es mínimo, y contiene a $A \cup \{e\}$ porque $f \notin A$. $\blacksquare$

∎

Con $A = \varnothing$ dice algo fácil de recordar: **la arista más liviana de cualquier corte está en algún árbol mínimo**, y si es la única más liviana, está en todos. La versión con $A$ es la que usan los algoritmos: si lo elegido es parte de una solución óptima, agregar una arista ligera de un corte que no lo atraviesa la mantiene así. Esa arista se llama **segura** (*safe edge*).

La segunda propiedad mira los ciclos en lugar de los cortes, y sirve para descartar.

**Teorema 10.2** (propiedad del ciclo). Sea $C$ un ciclo de $G$ y sea $e$ una arista de $C$ estrictamente más pesada que todas las demás aristas de $C$. Entonces ningún árbol generador mínimo contiene a $e$.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-ciclo).** Supón que un árbol mínimo $T$ contiene a $e = uv$. Quitar $e$ parte a $T$ en dos pedazos, con $u$ de un lado y $v$ del otro: es un corte. El resto del ciclo, $C - e$, es un camino de $u$ a $v$, así que alguna de sus aristas, $f$, cruza ese corte. Entonces $T - e + f$ es un árbol generador de peso $w(T) - w(e) + w(f)$, menor que $w(T)$ porque $w(f) < w(e)$. Eso contradice que $T$ sea mínimo. $\blacksquare$

∎

*Diagrama: **Las dos propiedades en la ciudad.** A la izquierda, el corte que pone a Puerto, Centro y Mirador de un lado (zona azul) y a los otros cinco barrios del otro. Lo cruzan cinco avenidas, en ámbar: C–V de 4 km, C–D de 5, P–B de 6, M–V de 3 y M–R de 7. La más liviana, M–V, en verde, es la única de 3 km del corte, así que está en todo árbol mínimo. A la derecha, el ciclo Centro – Mirador – La Vega, con avenidas de 2, 3 y 4 km: la más pesada, C–V, punteada en rosa, no está en ningún árbol mínimo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-2))

Las dos propiedades son espejos: el corte dice qué arista **entra** con seguridad; el ciclo, cuál **sale**. Si todos los pesos fueran distintos, el árbol mínimo sería único (un buen ejercicio con el corte). En la ciudad hay empates, pero ninguno obliga a elegir: el árbol de 19 km es único, y el siguiente pesa 20.

## El algoritmo de Kruskal

Joseph Kruskal publicó en 1956 la idea más directa: recorrer las aristas de la más liviana a la más pesada y quedarse con cada una que no cierre un ciclo con las ya elegidas.

```
def kruskal(V, aristas):
    A = []                                       # el bosque que se va formando
    for (u, v, w) in sorted(aristas, key=peso):  # de la más liviana a la más pesada
        if u y v están en árboles distintos de A:
            A.append((u, v, w))                  # la arista une dos árboles
    return A
```

Durante la ejecución, $A$ es un **bosque** (*forest*): varios árboles que se van uniendo, desde un árbol por barrio hasta uno solo.

En la ciudad entran las tres avenidas de 2 km y las tres de 3, y quedan dos árboles, $\{C, M, P, V, D, E\}$ y $\{R, B\}$. C–V se rechaza, porque Centro y La Vega ya están unidos por Mirador; P–M también. V–R une los dos árboles y completa las 7 aristas: 19 km. Las cinco avenidas más largas ni se miran.

*Diagrama: **Kruskal sobre la ciudad.** Arriba, tres momentos del bosque, con un color por árbol. ① Entran las tres avenidas de 2 km y quedan cinco árboles: {C, M}, {V, D}, {R, B} y los barrios solos P y E. ② Entran las tres de 3 km y quedan dos; C–V y P–M, de 4 km, se rechazan (punteadas en rosa) porque sus extremos ya están en el mismo árbol. ③ V–R une los dos árboles: 7 aristas y 19 km. Abajo, las 14 avenidas en el orden en que Kruskal las recorre: siete entran, dos se rechazan y las últimas cinco no se examinan.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-3))

**Teorema 10.3** (corrección y costo de Kruskal). Si $G$ es conexo, Kruskal devuelve un árbol generador mínimo. Con las aristas ordenadas por un algoritmo de comparación y una estructura de unión-búsqueda para la pregunta «¿están en árboles distintos?», tarda $O(E \log V)$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-kruskal).** **Corrección.** El invariante (*invariant*), lo que vale antes de cada vuelta, es: *antes de cada vuelta, $A$ está contenido en algún árbol generador mínimo*. Al inicio $A = \varnothing$ y vale. Supón que vale y que la vuelta acepta $e = uv$, con $u$ y $v$ en árboles distintos de $A$. Sea $S$ el conjunto de vértices del árbol de $u$. El corte $(S, V \setminus S)$ respeta $A$, porque cada arista de $A$ tiene sus dos extremos dentro de un mismo árbol, y $e$ lo cruza. Además $e$ es ligera: si una arista $f$ más liviana cruzara el corte, se habría examinado antes que $e$; si entonces se aceptó, está en $A$ y no cruza el corte; si se rechazó, sus extremos ya estaban en un mismo árbol, y siguen estándolo ahora, así que tampoco cruza. Por la propiedad del corte, $A \cup \{e\}$ está contenido en un árbol mínimo. Las aristas rechazadas no cambian $A$.

Al terminar, $A$ no tiene ciclos (nunca se agregó una arista entre dos vértices de un mismo árbol) y es conexo: si quedaran dos árboles, como $G$ es conexo alguna arista los uniría, y al examinarla se habría aceptado. Así que $A$ es un árbol generador contenido en un árbol mínimo, es decir, es un árbol mínimo.

**Costo.** Ordenar las $E$ aristas cuesta $O(E \log E)$, y como $E \le V^2$, $\log E \le 2 \log V$: es $O(E \log V)$. Después hay a lo sumo $2E$ preguntas de «¿en qué árbol está?» y $V - 1$ uniones, que con la estructura de la próxima sección cuestan $O(E\,\alpha(V))$ en total, menos que el ordenamiento. $\blacksquare$

∎

El cuello de botella de Kruskal es el ordenamiento: si los pesos son enteros pequeños y se ordenan por conteo (*counting sort*, capítulo 3), cuesta casi $O(E)$. Lo que queda es contestar muchas veces, y rápido, si dos vértices ya están conectados.

## Unión-búsqueda con unión por rango y compresión de caminos (la cota de la inversa de Ackermann está en Algoritmos avanzados)

La pregunta de Kruskal es un caso de un problema general: mantener **conjuntos disjuntos** (*disjoint sets*) que se van fusionando. La estructura de **unión-búsqueda** (*union-find*) ofrece tres operaciones:

- `crear(x)`: un conjunto nuevo $\{x\}$;
- `find(x)`: el **representante** del conjunto que contiene a $x$, un elemento cualquiera del conjunto, el mismo para todos sus miembros, que sirve de nombre;
- `union(x, y)`: fusiona los conjuntos de $x$ y de $y$.

En Kruskal, los conjuntos son los árboles del bosque, y la pregunta «¿están en árboles distintos?» es `find(u) != find(v)`.

> **Imagínalo así.** Piensa en una cadena de mando. Cada soldado conoce solo a su superior directo; para saber a qué ejército pertenece, pregunta hacia arriba hasta llegar a un general. Dos soldados están en el mismo ejército si llegan al mismo general, y para unir dos ejércitos basta que un general pase a obedecer al otro. El peligro es que la cadena se vuelva larguísima.

La representación de Bernard Galler y Michael Fischer (1964) es un **bosque** en el que cada elemento apunta a su **padre**, y la raíz, que se apunta a sí misma, es el representante. `find(x)` sube hasta la raíz; `union(x, y)` cuelga una raíz de la otra. Sin más cuidado, las uniones pueden formar una fila, $1 \to 2 \to \cdots \to n$, y entonces $n$ consultas desde el fondo cuestan $\Theta(n^2)$. Hay dos remedios, y se usan juntos.

**Unión por rango** (*union by rank*). Cada raíz guarda su **rango** (*rank*), que empieza en 0 y acota la altura de su árbol. Al unir, la raíz de menor rango cuelga de la de mayor; si empatan, una cuelga de la otra y la de arriba sube su rango en 1.

**Teorema 10.4** (la unión por rango mantiene los árboles bajos). Con unión por rango (y sin compresión), toda raíz de rango $r$ tiene al menos $2^r$ elementos en su árbol, y la altura del árbol es a lo sumo $r$. En consecuencia, con $n$ elementos ningún árbol tiene altura mayor que $\lfloor \log_2 n \rfloor$, y `find` cuesta $O(\log n)$.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-rango).** Por inducción en el número de uniones. Al inicio, cada raíz tiene rango 0, un elemento ($2^0$) y altura 0. Supón que vale antes de unir las raíces $a$ y $b$, de rangos $r_a \ge r_b$, y que $b$ pasa a colgar de $a$.

*Si $r_a > r_b$*, el rango de $a$ no cambia, su árbol solo gana elementos, y la altura nueva es a lo sumo $\max(r_a, r_b + 1) = r_a$, porque los vértices del árbol de $b$ bajan un nivel.

*Si $r_a = r_b = r$*, el rango de $a$ pasa a $r + 1$. El árbol nuevo tiene al menos $2^r + 2^r = 2^{r+1}$ elementos, y su altura es a lo sumo $\max(r, r + 1) = r + 1$.

En los dos casos la afirmación sigue valiendo, y las raíces que no participan no cambian. Como un árbol no puede tener más de $n$ elementos, $2^r \le n$, así que $r \le \log_2 n$, y la altura también. $\blacksquare$

∎

**Compresión de caminos** (*path compression*). Cuando `find(x)` llega a la raíz, ya conoce la respuesta para todo el camino; en una segunda pasada hace que todos apunten directo a la raíz. La compresión no cambia los rangos, que pasan a ser solo cotas de la altura.

```
def find(x):
    raiz = x
    while padre[raiz] != raiz:          # primera pasada: subir hasta la raíz
        raiz = padre[raiz]
    while padre[x] != raiz:             # segunda pasada: comprimir el camino
        padre[x], x = raiz, padre[x]
    return raiz

def union(x, y):
    a, b = find(x), find(y)
    if a == b:
        return False                    # ya estaban en el mismo conjunto
    if rango[a] < rango[b]:
        a, b = b, a
    padre[b] = a                        # la raíz de menor rango cuelga de la de mayor
    if rango[a] == rango[b]:
        rango[a] += 1
    return True
```

*Diagrama: **El bosque de unión-búsqueda de Kruskal en la ciudad.** Cada flecha va de un barrio a su padre, y las raíces (en azul) llevan su rango. ① Después de aceptar M–V: Centro es la raíz de rango 2, con Puerto, Mirador y La Vega debajo, y El Prado cuelga de La Vega; San Rafael es raíz de rango 1, con Bellavista, y Los Cedros está solo. Llega D–E: `find(D)` sube por el camino rosa, D → V → C. ② La compresión deja a El Prado apuntando directo a Centro, y Los Cedros, de rango 0, cuelga de Centro, de rango 2, sin que la altura crezca. Abajo, las reglas de `find` y de `union`.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-4))

Con las dos mejoras juntas, Robert Tarjan demostró en 1975 que $m$ operaciones sobre $n$ elementos cuestan $O(m\,\alpha(n))$, donde $\alpha$ es la **inversa de la función de Ackermann** (*inverse Ackermann function*), que no pasa de 4 para ningún $n$ que quepa en el universo; Michael Fredman y Michael Saks (1989) probaron que no se puede hacer mejor. La demostración, con análisis amortizado (*amortized analysis*), está en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html).

> **Laboratorio interactivo: Kruskal con unión-búsqueda: mira cada arista preguntar si sus extremos ya están conectados y cuáles se rechazan por cerrar un ciclo**
>
> Pulsa «Siguiente arista» y mira los dos paneles a la vez: a la izquierda, la avenida que Kruskal examina; a la derecha, el bosque de unión-búsqueda, con el camino que recorre cada `find` resaltado y el rango sobre cada raíz. Lee abajo los punteros seguidos y la altura del bosque. Después apaga «Unión por rango», «Compresión de caminos» o las dos y repite: ¿cuánto crece la altura? La tabla final hace la misma cuenta con 2.000 elementos, al azar y en el peor caso.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-lab-2

En la ciudad las mejoras apenas se notan: Kruskal sigue 7 punteros en total y el bosque termina con altura 2. Con una fila de 2.000 elementos, la tabla del laboratorio muestra la diferencia: millones de punteros sin mejoras, unos pocos miles con cualquiera de las dos.

La unión-búsqueda sirve para mucho más: detectar ciclos en un grafo que llega arista por arista, contar **componentes conexas** (*connected components*) sin recorrer el grafo, o juntar las cuentas de un mismo cliente cuando dos registros comparten un correo. En Python está en `networkx.utils.UnionFind` y, desde SciPy 1.6, en `DisjointSet` de `scipy.cluster.hierarchy`.

## El algoritmo de Prim con un montículo

Kruskal hace crecer muchos árboles a la vez. El otro enfoque clásico hace crecer **uno solo**, desde un vértice, agregando en cada paso la arista más liviana que sale del árbol. Lo publicó Robert Prim en 1957, en Bell Labs; Vojtěch Jarník lo había descrito en 1930 y Edsger Dijkstra lo redescubrió en 1959.

Su corrección es la propiedad del corte con $S$ igual a los vértices que ya están en el árbol: ese corte respeta las aristas elegidas, y la más liviana que lo cruza es segura. Por inducción, tras $V - 1$ pasos el árbol es mínimo.

Las candidatas viven en un **montículo** (*heap*) de mínimos, el del capítulo 7, ordenado por peso. En la versión **perezosa** (*lazy*), cuando un vértice entra al árbol, sus aristas hacia afuera entran al montículo; al sacar la mínima, si sus dos extremos ya están en el árbol, se descarta.

```
def prim(G, s):
    en_arbol = {s}
    arbol = []
    H = montículo con las aristas (w, s, v) que salen de s
    while len(en_arbol) < |V|:
        (w, u, v) = extraer_min(H)       # la más liviana de las candidatas guardadas
        if v in en_arbol:
            continue                     # copia vieja: ya no cruza el corte
        en_arbol.add(v)
        arbol.append((u, v, w))
        for (w2, v, x) in aristas de v:
            if x not in en_arbol:
                insertar(H, (w2, v, x))
    return arbol
```

En la ciudad, desde el depósito de Puerto, el montículo arranca con C–P (3), P–M (4) y P–B (6). Sale C–P y entra Centro, con sus aristas. Siguen C–M, M–V, V–D y D–E. Luego salen C–V y P–M, de 4 km, con sus dos extremos ya dentro: se descartan. V–R y R–B completan el árbol: nueve extracciones, siete aristas y los mismos 19 km de Kruskal.

*Diagrama: **Prim desde el depósito de Puerto.** A la izquierda, el mapa con el árbol que crece: los números del 1 al 7 dicen en qué orden entra cada avenida, y las punteadas rosas, C–V y P–M, salieron del montículo cuando sus dos extremos ya estaban en el árbol. A la derecha, las nueve extracciones del montículo en orden, con lo que pasa en cada una: siete hacen entrar un barrio nuevo y dos se descartan. El total es el mismo de Kruskal, 19 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-5))

**Teorema 10.5** (costo de Prim con un montículo binario). La versión perezosa de Prim con un montículo binario tarda $O(E \log V)$ y usa $O(E)$ de memoria extra.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-prim).** Cada arista $uv$ entra al montículo a lo sumo dos veces, una cuando entra $u$ y otra cuando entra $v$, así que hay a lo sumo $2E$ inserciones y $2E$ extracciones, y el montículo nunca tiene más de $2E$ elementos. Cada operación cuesta $O(\log E)$ (capítulo 7), y $\log E \le 2 \log V$. El resto del trabajo, revisar las aristas de cada vértice que entra, es $O(V + E)$. En total, $O(E \log V)$. $\blacksquare$

∎

La versión **ansiosa** (*eager*) guarda un solo valor por vértice, la arista más liviana que lo une al árbol, y lo baja con disminuir llave; con montículos de Fibonacci (*Fibonacci heaps*; Fredman y Tarjan, 1984) cuesta $O(E + V \log V)$. Y en un grafo completo, la versión original, con un arreglo de $V$ distancias que se recorre entero en cada paso, cuesta $O(V^2)$: lineal en el tamaño del grafo.

Si Prim te recuerda a Dijkstra (capítulo 9), es porque tienen el mismo esqueleto. La única diferencia es la llave: Dijkstra ordena por la distancia total desde el origen, $d(u) + w(uv)$; Prim, solo por el peso de la arista, $w(uv)$. Por eso uno da el árbol de caminos mínimos de 27 km y el otro, el árbol mínimo de 19.

> **Laboratorio interactivo: Kruskal y Prim en el mismo grafo: mira crecer un bosque y un árbol hasta dar el mismo costo**
>
> Pulsa «Un paso de cada uno» o «Reproducir». A la izquierda, Kruskal recorre las avenidas en orden y colorea cada árbol de su bosque; a la derecha, Prim crece desde el barrio elegido, con sus candidatas del montículo en ámbar. Cambia el barrio de inicio de Prim: ¿cambia el orden?, ¿cambia el árbol? Después elige «Todas iguales» y «Al azar» y mira si los dos siguen eligiendo las mismas aristas.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-lab-1

### Práctica (en la terminal): Kruskal con unión-búsqueda y Prim con `heapq`, sobre la ciudad

Vas a programar los dos algoritmos con la biblioteca estándar, comprobar que dan las mismas 7 avenidas y comparar el árbol mínimo con el árbol de caminos mínimos desde Puerto. Entra a la carpeta del curso y activa el entorno (si no la tienes, créala como en el capítulo 1):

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

1. Guarda este programa como `agm.py`:

```
"""Árbol generador mínimo de Ciudad Ejemplo con Kruskal (unión-búsqueda) y con Prim (heapq).

El depósito de Puerto y siete bodegas de barrio de Tienda Ejemplo, y las 14 avenidas, en km.
Uso: python agm.py
"""
import heapq

AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4),
            ("P", "B", 6), ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3),
            ("R", "E", 5), ("R", "B", 2), ("E", "B", 6), ("M", "R", 7)]
BARRIOS = "CPMVDREB"

class UnionBusqueda:
    """Bosque de unión-búsqueda con unión por rango y compresión de caminos."""
    def __init__(self, elementos):
        self.padre = {x: x for x in elementos}
        self.rango = {x: 0 for x in elementos}
        self.punteros = 0                       # punteros que sigue find, en total

    def find(self, x):
        raiz = x
        while self.padre[raiz] != raiz:
            raiz = self.padre[raiz]
            self.punteros += 1
        while self.padre[x] != raiz:            # compresión: todo el camino apunta a la raíz
            self.padre[x], x = raiz, self.padre[x]
        return raiz

    def union(self, x, y):
        a, b = self.find(x), self.find(y)
        if a == b:
            return False                        # ya estaban conectados
        if self.rango[a] < self.rango[b]:
            a, b = b, a
        self.padre[b] = a                       # la raíz de menor rango cuelga de la de mayor
        if self.rango[a] == self.rango[b]:
            self.rango[a] += 1
        return True

def kruskal(barrios, avenidas):
    uf, arbol = UnionBusqueda(barrios), []
    for u, v, km in sorted(avenidas, key=lambda a: a[2]):
        if uf.union(u, v):
            arbol.append((u, v, km))
            print(f"  Kruskal: {u}-{v} {km} km entra")
            if len(arbol) == len(barrios) - 1:
                break
        else:
            print(f"  Kruskal: {u}-{v} {km} km cerraria un ciclo")
    return arbol, uf.punteros

def prim(barrios, avenidas, inicio):
    vecinos = {b: [] for b in barrios}
    for u, v, km in avenidas:
        vecinos[u].append((km, u, v))
        vecinos[v].append((km, v, u))
    dentro, arbol = {inicio}, []
    monticulo = list(vecinos[inicio])
    heapq.heapify(monticulo)
    while len(dentro) < len(barrios):
        km, u, v = heapq.heappop(monticulo)     # la arista más corta que sale del árbol
        if v in dentro:
            continue                            # copia vieja: sus dos extremos ya están
        dentro.add(v)
        arbol.append((u, v, km))
        for arista in vecinos[v]:
            if arista[2] not in dentro:
                heapq.heappush(monticulo, arista)
    return arbol

def distancias_en_arbol(arbol, origen):
    vecinos = {}
    for u, v, km in arbol:
        vecinos.setdefault(u, []).append((v, km))
        vecinos.setdefault(v, []).append((u, km))
    dist, pila = {origen: 0}, [origen]
    while pila:
        u = pila.pop()
        for v, km in vecinos[u]:
            if v not in dist:
                dist[v] = dist[u] + km
                pila.append(v)
    return dist

if __name__ == "__main__":
    arbol_k, punteros = kruskal(BARRIOS, AVENIDAS)
    print("Kruskal:", sum(a[2] for a in arbol_k), "km;", punteros, "punteros seguidos por find")
    arbol_p = prim(BARRIOS, AVENIDAS, "P")
    print("Prim desde Puerto:", [f"{u}-{v}" for u, v, _ in arbol_p], sum(a[2] for a in arbol_p), "km")
    mismo = {frozenset(a[:2]) for a in arbol_k} == {frozenset(a[:2]) for a in arbol_p}
    print("Las mismas aristas:", mismo)

    caminos_minimos = [("P", "C", 3), ("P", "M", 4), ("P", "B", 6), ("C", "V", 4),
                       ("C", "D", 5), ("B", "R", 2), ("D", "E", 3)]   # el árbol de Dijkstra del capítulo 9
    for nombre, arbol in [("AGM", arbol_k), ("caminos minimos", caminos_minimos)]:
        d = distancias_en_arbol(arbol, "P")
        print(f"{nombre:>15}: {sum(a[2] for a in arbol)} km de lanzaderas; desde Puerto:",
              " ".join(f"{b}={d[b]}" for b in BARRIOS if b != "P"))
```

2. Córrelo:

```
# Windows
python agm.py

# macOS y Linux
python3 agm.py
```

3. Cambia `"P"` por `"E"` en la llamada a `prim` y vuelve a correrlo.

**Qué observar:** Kruskal rechaza C–V y P–M, acepta V–R y se detiene sin mirar las cinco más largas; `find` sigue 7 punteros en total. Prim desde Puerto agrega P–C, C–M, M–V, V–D, D–E, V–R y R–B: otro orden, las mismas aristas, 19 km. Desde Los Cedros cambia el orden y no el árbol. Las dos últimas líneas son la primera figura: 8 km menos de lanzaderas, pero Bellavista a 14 km del depósito en lugar de 6.

## Borůvka, en una sección, y por qué se paraleliza bien

El algoritmo más antiguo es de Otakar Borůvka, que lo publicó en 1926 para diseñar la red eléctrica de Moravia, en la actual República Checa; Georges Sollin lo redescubrió en 1965. Funciona por **rondas**: en cada ronda, **cada** árbol del bosque elige, al mismo tiempo que los demás, la arista más liviana que sale de él, y todas las elegidas se agregan juntas, hasta que queda un solo árbol.

En la ciudad bastan dos rondas. En la primera, cada barrio elige su avenida más corta, y las cinco elegidas dejan tres árboles: $\{C, M, P\}$, $\{V, D, E\}$ y $\{R, B\}$. En la segunda, los dos primeros eligen M–V y el tercero, V–R. Queda un árbol, otra vez de 19 km.

*Diagrama: **Borůvka sobre la ciudad, en dos rondas.** A la izquierda, la ronda 1: cada barrio lanza una flecha por su avenida más corta (las dobles son avenidas que eligieron sus dos extremos). Las cinco avenidas elegidas forman tres árboles, en azul, morado y ámbar. A la derecha, la ronda 2: cada árbol elige su salida más corta. El azul y el morado eligen la misma, M–V de 3 km, y el ámbar elige V–R de 4 km. Queda un solo árbol, el mismo de 19 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-6))

Cada arista elegida es la más liviana del corte que separa su árbol del resto: es segura. Un cuidado: como todas se agregan a la vez, los empates pueden fabricar un ciclo (en un triángulo de aristas iguales, cada vértice podría elegir una distinta). Se evita desempatando siempre igual, por ejemplo por el número de la arista.

**Teorema 10.6** (rondas de Borůvka). Borůvka termina en a lo sumo $\lfloor \log_2 V \rfloor$ rondas, y cada ronda cuesta $O(V + E)$. En total, $O(E \log V)$ en un grafo conexo.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-boruvka).** Sea $k > 1$ el número de árboles al empezar una ronda. Cada árbol elige una arista hacia otro árbol, así que cada árbol nuevo contiene al menos dos de los viejos, y quedan a lo sumo $\lfloor k/2 \rfloor$. Empezando con $V$ árboles de un vértice, después de $i$ rondas quedan a lo sumo $V/2^i$, y el algoritmo termina cuando queda 1: a lo sumo $\lfloor \log_2 V \rfloor$ rondas. En cada ronda se recorre una vez cada arista para encontrar la mínima de cada árbol y se reetiquetan los vértices con su árbol nuevo (con un recorrido, o con unión-búsqueda): $O(V + E)$. Como el grafo es conexo, $V - 1 \le E$, y el total es $O(E \log V)$. $\blacksquare$

∎

Su ventaja aparece con muchos procesadores. Kruskal es secuencial: cada arista espera a que se decidan las más livianas. Prim también: el árbol crece de a un vértice. En Borůvka cada árbol busca su arista mínima **sin mirar a los demás**, así que mil procesadores atienden mil árboles a la vez, y solo hay $\log_2 V$ rondas, unas 30 para mil millones de vértices. Por eso es la base de los algoritmos de árbol mínimo para tarjetas gráficas y grafos repartidos entre muchas máquinas, y del algoritmo distribuido de Gallager, Humblet y Spira (1983). Y como cada ronda achica el grafo a la mitad, es pieza del algoritmo aleatorizado (*randomized*) de Karger, Klein y Tarjan (1995), de tiempo lineal esperado (en [Algoritmos avanzados](https://aaramirez.github.io/algoritmos-avanzados/temario.html)).

## Agrupamiento con un árbol generador: cortar las aristas más largas

El área de reparto quiere dividir la ciudad en **zonas**, cada una con su equipo de motociclistas, lo más separadas posible entre sí. Es un problema de **agrupamiento** (*clustering*), y Kruskal lo resuelve si se **detiene antes**: cuando quedan $k$ árboles, esos son las zonas. Equivale a borrarle al árbol mínimo sus $k - 1$ aristas más largas. Es el **agrupamiento de enlace simple** (*single-linkage clustering*); su relación con el árbol mínimo la señalaron John Gower y Gavin Ross en 1969. Lo que optimiza es el **espaciado** (*spacing*): la menor distancia entre dos barrios de zonas distintas, aquí la avenida más corta que une dos zonas.

**Teorema 10.7** (Kruskal detenido maximiza el espaciado). Sea $\mathcal{C}$ la división en $k$ zonas que deja Kruskal al detenerse con $k$ árboles, y sea $d^*$ el peso de la próxima arista que habría aceptado. Entonces el espaciado de $\mathcal{C}$ es $d^*$, y ninguna división en $k$ zonas tiene un espaciado mayor.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#c10-espaciado).** Primero, el espaciado de $\mathcal{C}$ es $d^*$. Toda arista entre dos zonas de $\mathcal{C}$ pesa al menos $d^*$: las más livianas que $d^*$ ya se examinaron, y si una de ellas uniera dos zonas se habría aceptado. Y la arista que Kruskal aceptaría a continuación une dos zonas y pesa exactamente $d^*$.

Ahora sea $\mathcal{C}'$ otra división en $k$ zonas. Como las dos tienen $k$ zonas y son distintas, hay dos vértices $p$ y $q$ que están en la misma zona de $\mathcal{C}$ y en zonas distintas de $\mathcal{C}'$. En la zona de $\mathcal{C}$ que los contiene, el bosque de Kruskal tiene un camino de $p$ a $q$, y todas sus aristas pesan a lo sumo $d^*$, porque se aceptaron antes que la arista de peso $d^*$. Ese camino empieza en la zona de $p$ en $\mathcal{C}'$ y termina en otra, así que alguna de sus aristas une dos zonas distintas de $\mathcal{C}'$. Entonces el espaciado de $\mathcal{C}'$ es a lo sumo el peso de esa arista, que es a lo sumo $d^*$. $\blacksquare$

∎

En la ciudad, con $k = 2$ se borra V–R, la arista más larga del árbol: quedan {San Rafael, Bellavista} y los otros seis barrios, con espaciado 4 km. Con $k = 5$ se borran también las tres de 3 km, con espaciado 3. Para $k = 3$ y $k = 4$ hay empates de 3 km, y la división no es única.

*Diagrama: **Zonas de reparto con Kruskal detenido.** El árbol mínimo de 19 km sobre el mapa de la ciudad; cada color es una zona, y las aristas del árbol que se cortan van punteadas. A la izquierda, con k = 2 se corta V–R, la más larga: San Rafael y Bellavista forman una zona aparte, y la avenida más corta entre las dos zonas mide 4 km. A la derecha, con k = 5 se cortan también las tres de 3 km, C–P, M–V y D–E: quedan {Puerto}, {Centro, Mirador}, {La Vega, El Prado}, {Los Cedros} y {San Rafael, Bellavista}, con espaciado 3 km.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html#10-diagrama-7))

El método tiene un defecto conocido, el **efecto cadena** (*chaining*): dos grupos unidos por una fila de puntos intermedios terminan en la misma zona, y un punto aislado puede quedarse con una zona para él solo. Otros criterios, como el enlace completo, el de Ward o el de *k*-medias (*k-means*), están en [Aprendizaje estadístico](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

### Práctica (en la terminal): Zonas de reparto con Kruskal detenido

Vas a dividir en zonas, primero, los ocho barrios y, después, 300 direcciones de entrega inventadas alrededor de cuatro centros, y a dibujar el resultado. Usa la carpeta `algoritmos` con el entorno activado y el archivo `agm.py` de la práctica anterior. Si no instalaste matplotlib en el capítulo 1, instálalo:

```
pip install numpy matplotlib
```

1. Guarda este programa como `zonas.py`, en la misma carpeta que `agm.py`:

```
"""Zonas de reparto: agrupar con Kruskal detenido antes de tiempo (agrupamiento de enlace simple).

Primero los 8 barrios de Ciudad Ejemplo; después 300 direcciones de entrega inventadas.
Uso: python zonas.py   (escribe zonas.png)
"""
import math
import random
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from agm import AVENIDAS, BARRIOS, UnionBusqueda

def zonas(puntos, aristas, k):
    """Kruskal que se detiene cuando quedan k grupos. Devuelve los grupos, el espaciado y las aristas usadas."""
    uf, grupos, usadas = UnionBusqueda(puntos), len(puntos), []
    aristas = sorted(aristas, key=lambda a: a[2])
    for u, v, d in aristas:
        if grupos == k:
            break
        if uf.union(u, v):
            grupos -= 1
            usadas.append((u, v))
    espaciado = min(d for u, v, d in aristas if uf.find(u) != uf.find(v))
    por_raiz = {}
    for p in puntos:
        por_raiz.setdefault(uf.find(p), []).append(p)
    return list(por_raiz.values()), espaciado, usadas

for k in (2, 5):
    grupos, esp, _ = zonas(BARRIOS, AVENIDAS, k)
    print(f"Ciudad en {k} zonas:", [''.join(sorted(g)) for g in grupos], f"espaciado {esp} km")

rng = random.Random(10)
centros = [(2, 2), (8, 3), (5, 8), (9, 9)]
puntos = [(cx + rng.gauss(0, 0.9), cy + rng.gauss(0, 0.9)) for cx, cy in centros for _ in range(75)]
ids = range(len(puntos))
aristas = [(i, j, math.dist(puntos[i], puntos[j])) for i in ids for j in ids if i < j]
print(len(puntos), "direcciones y", len(aristas), "aristas posibles")
for k in (2, 3, 4, 5):
    grupos, esp, usadas = zonas(ids, aristas, k)
    print(f"  {k} zonas: tamaños {sorted(len(g) for g in grupos)}, espaciado {esp:.2f} km")

grupos, esp, usadas = zonas(ids, aristas, 4)
for u, v in usadas:
    plt.plot([puntos[u][0], puntos[v][0]], [puntos[u][1], puntos[v][1]], color="0.75", lw=0.8)
for g in grupos:
    plt.scatter([puntos[i][0] for i in g], [puntos[i][1] for i in g], s=12)
plt.title(f"4 zonas de reparto: espaciado {esp:.2f} km")
plt.axis("equal")
plt.savefig("zonas.png", dpi=120)
print("Dibujo guardado en zonas.png")
```

2. Córrelo y abre `zonas.png`:

```
# Windows
python zonas.py

# macOS y Linux
python3 zonas.py
```

**Qué observar:** la ciudad en 2 zonas separa a San Rafael y Bellavista (espaciado 4 km), y en 5 deja {C, M}, {V, D}, {R, B}, Puerto y Los Cedros (espaciado 3). Con las 300 direcciones, 2 y 3 zonas salen razonables, pero 4 zonas dan tamaños 1, 75, 75 y 149: una dirección aislada se queda con una zona y los dos grupos de arriba siguen unidos. Es el efecto cadena. El espaciado sí es el máximo posible, como promete el teorema; lo que falla es que el espaciado no era lo que convenía medir.

> **Un caso real.** En 2004, Pedro Felzenszwalb y Daniel Huttenlocher publicaron «Efficient Graph-Based Image Segmentation», un método para partir una foto en regiones que sigue siendo una referencia. Cada píxel es un vértice, cada par de píxeles vecinos es una arista, y su peso es cuánto difieren sus colores. El algoritmo es Kruskal con unión-búsqueda: recorre las aristas de la más liviana a la más pesada y une las regiones de sus extremos, salvo cuando la diferencia en el borde es grande comparada con la variación dentro de cada región. Con unos cuatro millones de aristas por foto de un megapíxel, el costo casi lineal de la unión-búsqueda es lo que lo hace práctico. Está en scikit-image, en `skimage.segmentation`, con el nombre `felzenszwalb`.

> **En la práctica.** **Las lanzaderas de la tienda.** El área de reparto no programa su árbol mínimo: usa `minimum_spanning_tree` de networkx, que acepta `algorithm="kruskal"` (el de omisión), `"prim"` o `"boruvka"`, o `minimum_spanning_tree` de `scipy.sparse.csgraph`. Los 19 km también le sirven de cota: una ruta que salga del depósito de Puerto, pase por las siete bodegas de barrio y vuelva, sin su último tramo, las conecta todas, así que mide al menos 19 km (la mejor mide 26: es el agente viajero del capítulo 14). Y en sus redes Ethernet, el protocolo de árbol generador (*Spanning Tree Protocol*, STP) apaga enlaces redundantes para que las tramas (*frames*) no circulen en ciclos; ojo, que elige un árbol de caminos mínimos hacia un conmutador raíz (*root bridge*), no un árbol mínimo (en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html)).

## La idea clave

Conectar todos los vértices al menor costo total es encontrar un árbol generador mínimo, y lo justifica todo la **propiedad del corte**: si lo elegido es parte de un árbol óptimo, la arista más liviana de un corte que no lo atraviesa también lo es; su espejo, la propiedad del ciclo, dice que la más pesada de un ciclo sobra. Kruskal recorre las aristas en orden y descarta las que cierran ciclos, preguntándole a la **unión-búsqueda**, que con unión por rango y compresión de caminos contesta en tiempo casi constante; Prim hace crecer un solo árbol con un montículo, como Dijkstra con otra llave; Borůvka une todos los árboles a la vez en $\log_2 V$ rondas. Los tres cuestan $O(E \log V)$ y en Ciudad Ejemplo dan las mismas 7 avenidas: 19 km en lugar de 56. Detener Kruskal antes da las zonas más separadas posibles. Agregar siempre la arista más barata que cruza un corte nunca es un error: esa es la propiedad del corte.

## Pruébate

### Pruébate

- **¿Por qué la red de lanzaderas más barata no puede tener un ciclo?**
  Respuesta: Porque los pesos son positivos: quitar una avenida del ciclo deja todo conectado y baja el costo.
- **En el corte que pone a San Rafael y Bellavista de un lado y al resto del otro, ¿qué avenidas cruzan y cuál entra al árbol?**
  Respuesta: Cruzan V–R (4), R–E (5), P–B (6), E–B (6) y M–R (7). La más liviana, V–R, es la única de 4 km, así que está en todo árbol mínimo.
- **¿Por qué Kruskal se detiene sin examinar las cinco avenidas más largas?**
  Respuesta: Porque con V–R ya tiene $V - 1 = 7$ aristas sin ciclos: un árbol generador. Cualquier arista más cerraría un ciclo.
- **Con unión por rango, ¿cuántos elementos tiene como mínimo un árbol cuya raíz tiene rango 5? ¿Y qué altura máxima puede tener un bosque de 1.000 elementos?**
  Respuesta: Al menos $2^5 = 32$ elementos. La altura es a lo sumo $\lfloor \log_2 1000 \rfloor = 9$.
- **¿En qué se diferencian Prim y Dijkstra, si los dos sacan candidatos de un montículo?**
  Respuesta: En la llave: Dijkstra usa la distancia total desde el origen, $d(u) + w(uv)$; Prim, solo $w(uv)$. Desde Puerto, uno da 27 km de árbol y el otro 19.
- **Para 2 zonas de reparto, ¿qué avenida se borra del árbol mínimo y cuánto vale el espaciado?**
  Respuesta: V–R, la más larga del árbol. Quedan {San Rafael, Bellavista} y el resto, con espaciado 4 km.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un árbol de Steiner, en qué se diferencia de un árbol generador mínimo y por qué encontrarlo es NP-difícil?
   Pista: busca «Steiner tree problem Steiner points NP-hard».
2. ¿Por qué el árbol generador mínimo euclidiano de $n$ puntos del plano está contenido en su triangulación de Delaunay, y qué costo permite eso?
   Pista: busca «Euclidean minimum spanning tree Delaunay triangulation O(n log n)».
3. ¿Qué es un árbol generador de cuello de botella mínimo y por qué todo árbol generador mínimo lo es?
   Pista: busca «minimum bottleneck spanning tree».
4. ¿Cómo se usa la unión-búsqueda para estimar el umbral de percolación de una rejilla?
   Pista: busca «percolation threshold union-find Monte Carlo» o el algoritmo de Hoshen y Kopelman.
5. ¿Cómo se mantiene actualizado un árbol generador mínimo cuando las aristas aparecen, desaparecen o cambian de peso?
   Pista: busca «dynamic minimum spanning tree Holm de Lichtenberg Thorup».

## Para saber más

### Para saber más

- [Minimum Spanning Trees, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/07-mst.pdf) · el capítulo de su libro gratuito, con Borůvka, Jarník y Kruskal y la propiedad del corte, en inglés
- [Minimum Spanning Trees (Algorithms, 4.ª ed.)](https://algs4.cs.princeton.edu/43mst/) · Sedgewick y Wayne, con código de Prim perezoso y ansioso y de Kruskal, en inglés
- [Union-Find (Algorithms, 4.ª ed.)](https://algs4.cs.princeton.edu/15uf/) · las variantes de unión-búsqueda, de la ingenua a la de rango y compresión, con mediciones, en inglés
- [Efficient Graph-Based Image Segmentation](https://cs.brown.edu/people/pfelzens/segment/) · la página de Felzenszwalb con el artículo de 2004 y su código, en inglés
- [El árbol generador mínimo en networkx](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.tree.mst.minimum_spanning_tree.html) · la documentación oficial, con Kruskal, Prim y Borůvka, en inglés

---

# Algoritmos voraces

*Dar el vuelto con la moneda más grande, preparar primero el lote que vence antes, unir los dos símbolos más raros: un algoritmo voraz elige lo mejor del momento y no se arrepiente nunca. A veces eso basta para llegar al óptimo y a veces es un desastre. Este capítulo enseña a distinguir los dos casos con los turnos del andén de la tienda, los códigos de Huffman y dos maneras de demostrar que la elección local no pierde nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html.

El material de Computación está en proceso de curado: puede tener errores.

## La idea voraz y cuándo falla: el cambio de monedas con monedas raras

Tienda Ejemplo cobra en dólares, y la caja de retiro de su depósito en Puerto tiene monedas de 25, 10, 5 y 1 centavo. Para dar 67 centavos de vuelto, quien atiende toma la moneda más grande que no se pasa del monto, la entrega y repite con lo que falta. 25, otra de 25, 10, 5, 1 y 1: seis monedas, y no hay forma de hacerlo con menos.

> **Imagínalo así.** Piensa en alguien que sube una montaña con niebla y solo ve un metro a su alrededor. Su regla: dar siempre el paso que más sube. Si la montaña tiene una sola cima, llega a ella sin mapa. Si tiene varias, puede quedarse en una loma baja, convencido de que está arriba, porque desde ahí todos los pasos bajan. Un algoritmo voraz camina así: cada decisión es la mejor que se ve en ese momento, y nunca se deshace.

Un **algoritmo voraz** (*greedy algorithm*), también llamado goloso, construye la solución por pasos: en cada uno toma la opción que parece mejor según una regla local, sin mirar las consecuencias y sin volver atrás. La **programación dinámica** (*dynamic programming*) del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html), que guarda la respuesta de cada subproblema para no calcularla dos veces, resuelve todos los subproblemas antes de decidir; el voraz decide primero y resuelve después el único subproblema que queda.

Eso lo hace rápido, pero no siempre acierta. Si se acaban las monedas de 5 y la caja queda con 25, 10 y 1, la regla da 30 centavos con 25 y cinco de 1: seis monedas, cuando tres de 10 bastaban. Con monedas de 1, 3 y 4, da 6 como 4 + 1 + 1 en lugar de 3 + 3. Y con las fichas de recarga del metro de Ciudad Ejemplo, de 3 y 5 créditos, ni siquiera puede pagar 9: toma una de 5 y quedan 4, imposibles de formar, cuando tres fichas de 3 lo pagan.

*Diagrama: **La misma regla con tres juegos de monedas.** Cada recuadro aplica «la moneda más grande que quepa». Arriba, con 25, 10, 5 y 1, da 67 centavos en 6 monedas, lo mejor posible (verde). En el medio, sin la de 5, da 30 con 25 y cinco de 1 (rojo), cuando tres de 10 bastaban. Abajo, con fichas de 3 y 5, toma 5 para pagar 9 y se queda con 4 sin salida.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-1))

Un sistema de monedas en el que el voraz siempre usa el menor número de monedas se llama **canónico** (*canonical coin system*). El de 25, 10, 5 y 1 lo es. Con monedas cualesquiera, el cambio se resuelve con programación dinámica en tiempo $O(nk)$ para un monto $n$ y $k$ tipos de moneda, y la práctica la usa para cazar los montos donde el voraz falla.

Un voraz es correcto cuando se cumplen dos cosas:

- **la propiedad de la elección voraz** (*greedy-choice property*): existe una solución óptima que empieza con la elección de la regla;
- **la subestructura óptima** (*optimal substructure*), la del capítulo 12: lo que queda es un subproblema del mismo tipo, y su solución óptima, junto con la elección, es óptima para el problema completo.

La segunda suele ser fácil; demostrar la primera es el trabajo de las secciones siguientes.

## Selección de actividades: los turnos del almacén

El depósito de la tienda en Puerto tiene un solo andén de carga. Los camiones de reparto y los proveedores piden turnos para usarlo, cada uno con hora de inicio y de fin, y dos turnos que se superponen no caben. El área de reparto quiere aceptar **la mayor cantidad posible**. Un día cualquiera llegan 14 solicitudes, entre las 8:00 y las 20:00.

Es el problema de **selección de actividades** (*activity selection*), o planificación de intervalos (*interval scheduling*). Cada actividad $i$ es un intervalo semiabierto $[s_i, f_i)$, y dos actividades son **compatibles** si sus intervalos no se cortan. Se busca un conjunto de actividades compatibles de tamaño máximo. Probar los $2^{14} = 16.384$ subconjuntos es exponencial: hace falta una regla.

Una regla voraz elige una actividad, descarta las que chocan con ella y repite. Cuatro criterios razonables:

1. **Empieza antes**, para no dejar el andén vacío.
2. **Dura menos**, para ocuparlo lo menos posible.
3. **Menos choques** con las que quedan, para descartar poco.
4. **Termina antes**, para liberarlo cuanto antes.

Con las 14 solicitudes, «empieza antes» acepta 4 turnos, «dura menos» 6, y «menos choques» y «termina antes» 7, el máximo. Pero acertar un día no prueba nada: las tres primeras tienen contraejemplos pequeños.

*Diagrama: **Tres reglas voraces y su contraejemplo.** Cada recuadro es un juego de turnos sobre una línea de tiempo. Las barras rojas son las que elige la regla del recuadro; las verdes, las que elige «termina antes»; las de fondo rojo y borde verde, las que eligen las dos. «Empieza antes» toma el turno largo y logra 1 cuando caben 3. «Dura menos» toma el turno corto del medio, que choca con los otros dos, y logra 1 cuando caben 2. «Menos choques» empieza por un turno que no está en ninguna solución óptima y logra 3 cuando caben 4.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-2))

La cuarta regla no tiene contraejemplo, y la sección siguiente lo demuestra. El algoritmo ordena por hora de fin y recorre la lista una vez, aceptando cada actividad que empieza después de que terminó la última aceptada:

```
def seleccionar(actividades):
    """actividades: lista de (inicio, fin). Devuelve un subconjunto compatible de tamaño máximo."""
    elegidas, libre_desde = [], float("-inf")
    for s, f in sorted(actividades, key=lambda a: a[1]):    # por hora de fin
        if s >= libre_desde:
            elegidas.append((s, f))
            libre_desde = f
    return elegidas
```

Ordenar cuesta $O(n \log n)$ y el recorrido, $O(n)$: basta comparar con la última aceptada. Con las 14 solicitudes, el andén queda con los turnos de 8:30 a 10:00, 10:00 a 11:30, 12:00 a 13:00, 13:30 a 14:30, 14:30 a 15:30, 15:30 a 17:30 y 18:00 a 19:30.

> **Laboratorio interactivo: Selección de actividades: arrastra intervalos y compara cuatro reglas voraces; solo una siempre gana**
>
> Elige una regla y pulsa «Un paso» para verla aceptar un turno (verde) y descartar los que chocan con él (gris); la tabla dice cuántos turnos logra cada regla y cuál es el óptimo. Carga los tres contraejemplos del selector. Después arrastra las barras para armar tu propio día: ¿puedes hacer perder a «termina antes»?
>
> Arrastra una barra para moverla; arrastra su borde derecho para alargarla o acortarla. Cada cuadro es media hora.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-lab-1

## Demostrar un algoritmo voraz: el argumento de intercambio y el de mantenerse adelante

Hay dos maneras clásicas de demostrar que un voraz es óptimo, comparándolo con una solución óptima cualquiera:

- **Mantenerse adelante** (*greedy stays ahead*): paso a paso, el voraz va al menos tan bien como la óptima según alguna medida, así que al final no puede quedar atrás.
- **El argumento de intercambio** (*exchange argument*): se cambia una pieza de la óptima por la elección voraz sin empeorarla, y repitiendo, la óptima se transforma en la voraz.

Ordena las actividades por fin, de modo que $f_1 \le f_2 \le \dots \le f_n$, y sea $G = \{g_1, \dots, g_k\}$ lo que elige el voraz, en el orden en que lo elige.

**Lema 11.1** (el voraz se mantiene adelante). Sea $O = \{o_1, \dots, o_m\}$ cualquier conjunto de actividades compatibles, ordenado por fin. Para todo $r \le \min(k, m)$, la $r$-ésima actividad voraz termina antes o a la vez que la $r$-ésima de $O$: $f(g_r) \le f(o_r)$.

**Demostración · [Lema 11.1](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-adelante).** Por inducción en $r$. Para $r = 1$, el voraz elige la actividad que termina antes de todas, así que $f(g_1) \le f(o_1)$.

Sea $r > 1$ y supón que $f(g_{r-1}) \le f(o_{r-1})$. Como las actividades de $O$ son compatibles, $o_r$ empieza después de que termina $o_{r-1}$: $s(o_r) \ge f(o_{r-1}) \ge f(g_{r-1})$. Entonces $o_r$ es compatible con todo lo que el voraz eligió hasta $g_{r-1}$, y estaba disponible cuando el voraz eligió su $r$-ésima actividad. El voraz tomó la disponible que termina antes, así que $f(g_r) \le f(o_r)$.

∎

**Teorema 11.2** («termina antes» es óptima). El conjunto que elige la regla «termina antes» tiene el mayor tamaño posible entre todos los conjuntos de actividades compatibles.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-actividades).** **Mantenerse adelante.** Sea $O$ un conjunto óptimo, de tamaño $m$, y supón que el voraz eligió menos: $k < m$. Por el lema, $f(g_k) \le f(o_k)$, y como $o_{k+1}$ empieza después de que termina $o_k$, también empieza después de que termina $g_k$. Entonces, cuando el voraz eligió $g_k$, la actividad $o_{k+1}$ seguía disponible, y el voraz no se habría detenido ahí. Contradicción: $k = m$.

**Intercambio.** Sea $a_1$ la actividad que termina antes de todas. Hay una solución óptima que la contiene: si $O$ es óptima y no contiene a $a_1$, sea $o_1$ su primera actividad. Como $f(a_1) \le f(o_1) \le s(o_2)$, el conjunto $O' = (O \setminus \{o_1\}) \cup \{a_1\}$ sigue siendo compatible y tiene el mismo tamaño: también es óptimo. Esa es la propiedad de la elección voraz. Las actividades de $O'$ distintas de $a_1$ son una solución del subproblema que queda, el de las actividades que empiezan después de $f(a_1)$, y tienen que ser óptimas allí: si hubiera una solución mejor del subproblema, junto con $a_1$ mejoraría a $O'$. Es la subestructura óptima. El voraz hace exactamente eso: toma $a_1$ y resuelve el subproblema con la misma regla. Por inducción en el número de actividades, su resultado es óptimo.

∎

*Diagrama: **Las dos demostraciones, en una línea de tiempo.** Arriba, mantenerse adelante: la fila verde es la solución voraz G y la gris, una óptima O. Las líneas punteadas comparan los finales: g₁ termina antes que o₁, g₂ antes que o₂, y así, de modo que la siguiente actividad de O siempre le queda libre al voraz. Abajo, el intercambio: en O se cambia o₁ (rojo) por a₁, la que termina antes de todas (verde), que no choca con o₂; la solución nueva O′ tiene el mismo tamaño.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-3))

La receta sirve para cualquier voraz: tomar una óptima, encontrar su primera diferencia con la voraz, mostrar que esa pieza se cambia sin empeorar y concluir por inducción. Las reglas que fallan fallan en el cambio: con «dura menos», la actividad más corta puede romper dos de la óptima a la vez. Si la demostración no sale, el contraejemplo suele estar ahí.

## Planificar tareas con plazos y minimizar el retraso

El depósito tiene un solo equipo que arma los pedidos de cada ruta, un lote a la vez. Hoy hay cinco lotes, cada uno con su duración y su **plazo** (*deadline*), la hora en que sale el camión de esa ruta:

| Lote | A | B | C | D | E |
|---|---|---|---|---|---|
| Duración | 4 h | 1 h | 2 h | 1 h | 2 h |
| Plazo | 12:00 | 10:00 | 16:00 | 13:00 | 18:00 |

El trabajo suma 10 horas, de 8:00 a 18:00; solo se decide el orden. Si el lote $j$ termina a la hora $f_j$ y su plazo es $d_j$, su **retraso** (*lateness*) es $\max(0, f_j - d_j)$, y el área de reparto quiere **minimizar el mayor retraso** (*maximum lateness*). Tres reglas voraces razonables:

- **Más corto primero** (*shortest processing time*): B, D, C, E, A. El lote A, con plazo a las 12:00, termina a las 18:00: **6 horas** de retraso.
- **Menos holgura**, el menor margen entre duración y plazo: A tiene holgura 0 y va primero, y B termina a las 13:00 con plazo a las 10:00: **3 horas**.
- **Plazo más cercano primero** (*earliest deadline first*, EDF), sin mirar las duraciones: B, A, D, C, E, con un peor retraso de **1 hora**. Ningún orden de los 120 posibles lo mejora.

*Diagrama: **Cinco lotes en tres órdenes.** Arriba, los lotes con su duración y su plazo. Abajo, tres diagramas de Gantt de 8:00 a 18:00, uno por regla: cada bloque es un lote, verde si termina a tiempo y rojo si termina tarde, y la línea con ▲ marca su plazo. Plazo más cercano: peor retraso de 1 hora. Más corto primero: A queda al final, 6 horas tarde. Menor holgura: A va primero y empuja a B 3 horas más allá de su plazo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-4))

Sorprende que la regla correcta ignore las duraciones. La propuso James R. Jackson en 1955 para las líneas de producción, y se la conoce como **regla de Jackson** o EDD (*earliest due date*). Su demostración es un intercambio con una pieza nueva: dos lotes $i$ y $j$ están **invertidos** si $d_i < d_j$ y aun así $j$ va antes que $i$ en el orden.

**Teorema 11.3** (el plazo más cercano primero minimiza el mayor retraso). Ordenar las tareas por plazo, sin tiempos muertos entre ellas, da el menor retraso máximo posible.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-edf).** **Idea:** se arreglan las inversiones de una solución óptima de a una, sin empeorarla, hasta llegar a la del voraz.

Hay una solución óptima sin tiempos muertos: correr las tareas hacia la izquierda no retrasa ninguna. Y todos los órdenes sin tiempos muertos ni inversiones tienen el mismo retraso máximo: solo difieren en el orden de tareas con el mismo plazo, que van seguidas, y la última de ellas termina a la misma hora.

Sea $O$ una solución óptima sin tiempos muertos. Si tiene alguna inversión, tiene una entre dos tareas **seguidas**: recorriendo $O$ de izquierda a derecha, en algún punto el plazo tiene que bajar. Sean $j$ e $i$ esas dos tareas, con $j$ justo antes de $i$ y $d_i < d_j$, e intercámbialas. Las demás tareas no se mueven. La tarea $i$ termina más temprano que antes, así que su retraso no sube. La tarea $j$ termina ahora a la hora $f$ en que antes terminaba $i$, y su retraso nuevo es $\max(0, f - d_j) \le \max(0, f - d_i)$, que era el retraso de $i$ en $O$. Ninguna tarea quedó con un retraso mayor que el máximo de $O$, así que el orden nuevo también es óptimo, y tiene una inversión menos. Repitiendo, se llega a un orden óptimo sin inversiones, cuyo retraso máximo es el del voraz.

∎

El costo es el de ordenar: $\Theta(n \log n)$. Las reglas que fallaron optimizan otra cosa: «más corto primero» minimiza la **suma** de las horas de término (la regla de Wayne Smith, 1956): 23 horas con los cinco lotes, contra 30 del orden por plazo. Si cambia el objetivo, cambia la regla correcta.

C. L. Liu y James Layland demostraron en 1973 que, con tareas periódicas interrumpibles, EDF cumple todos los plazos mientras la carga del procesador no pase del 100 %, y Linux usa EDF en su política `SCHED_DEADLINE` desde 2014. Los planificadores por dentro están en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

### Práctica (en la terminal): El vuelto, los turnos del andén y los lotes con plazo, en Python

Vas a comparar cada regla voraz con la respuesta exacta: programación dinámica para el vuelto, fuerza bruta para los turnos y las 120 permutaciones para los lotes. Solo usa la biblioteca estándar. Entra a la carpeta del curso y activa el entorno (si no la tienes, estos comandos la crean, como en el [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html)):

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

1. Guarda este programa como `voraces.py`:

```
"""Algoritmos voraces: el vuelto, los turnos del andén y los lotes con plazo.

Compara cada regla voraz con la respuesta exacta, calculada a la fuerza o con programación dinámica.
Uso: python voraces.py
"""
from itertools import combinations, permutations

def vuelto_voraz(monedas, x):
    """Siempre la moneda más grande que cabe. Devuelve la lista de monedas, o None si se atasca."""
    usadas = []
    for m in sorted(monedas, reverse=True):
        while x >= m:
            usadas.append(m)
            x -= m
    return usadas if x == 0 else None

def vuelto_optimo(monedas, x):
    """El menor número de monedas, con programación dinámica (capítulo 12)."""
    mejor = [[]] + [None] * x
    for v in range(1, x + 1):
        for m in monedas:
            r = mejor[v - m] if m <= v else None
            if r is not None and (mejor[v] is None or len(r) + 1 < len(mejor[v])):
                mejor[v] = r + [m]
    return mejor[x]

print("EL VUELTO")
for monedas in [(1, 5, 10, 25), (1, 10, 25), (1, 3, 4), (3, 5)]:
    fallas = []
    for x in range(1, 100):
        v, o = vuelto_voraz(monedas, x), vuelto_optimo(monedas, x)
        if o is not None and (v is None or len(v) > len(o)):
            fallas.append(x)
    primero = fallas[0] if fallas else "-"
    print(f"  monedas {monedas}: el voraz falla en {len(fallas)} montos de 1 a 99; el primero es {primero}")
print("  30 sin la moneda de 5:", vuelto_voraz((1, 10, 25), 30), "contra", vuelto_optimo((1, 10, 25), 30))

# Las 14 solicitudes de turno del andén de carga: (inicio, fin) en medias horas desde las 8:00.
TURNOS = [(0, 9), (1, 4), (3, 6), (4, 7), (6, 9), (8, 10), (9, 14), (11, 13),
          (12, 17), (13, 15), (15, 19), (18, 21), (16, 24), (20, 23)]

def hora(u):
    return f"{8 + u // 2}:{30 * (u % 2):02d}"

def choca(a, b):
    return a[0] < b[1] and b[0] < a[1]

REGLAS = {
    "empieza antes": lambda t, quedan: t[0],
    "dura menos": lambda t, quedan: t[1] - t[0],
    "menos choques": lambda t, quedan: sum(choca(t, o) for o in quedan if o != t),
    "termina antes": lambda t, quedan: t[1],
}

def seleccionar(turnos, regla):
    quedan, elegidos = list(turnos), []
    while quedan:
        mejor = min(quedan, key=lambda t: (regla(t, quedan), t[0]))
        elegidos.append(mejor)
        quedan = [t for t in quedan if t != mejor and not choca(t, mejor)]
    return elegidos

def optimo_a_la_fuerza(turnos):
    for k in range(len(turnos), 0, -1):
        for grupo in combinations(turnos, k):
            if all(not choca(a, b) for a, b in combinations(grupo, 2)):
                return list(grupo)
    return []

print("\nLOS TURNOS DEL ANDÉN")
print("  óptimo a la fuerza:", len(optimo_a_la_fuerza(TURNOS)), "turnos")
for nombre, regla in REGLAS.items():
    elegidos = seleccionar(TURNOS, regla)
    print(f"  {nombre:14} {len(elegidos)} turnos:", ", ".join(hora(a) + "-" + hora(b) for a, b in sorted(elegidos)))

# Los cinco lotes del día: duración y plazo, en horas desde las 8:00.
LOTES = {"A": (4, 4), "B": (1, 2), "C": (2, 8), "D": (1, 5), "E": (2, 10)}

def mayor_retraso(orden):
    t, peor = 0, 0
    for lote in orden:
        duracion, plazo = LOTES[lote]
        t += duracion
        peor = max(peor, t - plazo)
    return peor

print("\nLOS LOTES CON PLAZO")
ordenes = {
    "plazo más cercano": sorted(LOTES, key=lambda k: LOTES[k][1]),
    "más corto primero": sorted(LOTES, key=lambda k: LOTES[k]),
    "menos holgura": sorted(LOTES, key=lambda k: LOTES[k][1] - LOTES[k][0]),
}
for nombre, orden in ordenes.items():
    print(f"  {nombre:18} {''.join(orden)}: mayor retraso {mayor_retraso(orden)} h")
mejor = min(permutations(LOTES), key=mayor_retraso)
print(f"  óptimo entre las 120 permutaciones: {mayor_retraso(mejor)} h")
```

2. Córrelo:

```
# Windows
python voraces.py

# macOS y Linux
python3 voraces.py
```

3. Agrega a la lista del primer ciclo el sistema `(1, 7, 10)`, vuelve a correrlo y busca su primer contraejemplo.

**Qué observar:** con 25, 10, 5 y 1 el voraz no falla en ningún monto de 1 a 99; sin la moneda de 5 falla en 30 montos, desde el 30, y con fichas de 3 y 5 en 56, casi siempre porque se atasca. En el andén, la fuerza bruta confirma los 7 turnos que «termina antes» encuentra en una pasada. En los lotes, el plazo más cercano empata con lo mejor de las 120 permutaciones: 1 hora. Con `(1, 7, 10)` el voraz falla por primera vez en 14: 10 + 1 + 1 + 1 + 1 contra 7 + 7.

## Códigos de Huffman como algoritmo voraz

La tienda registra cada visita a su web en un archivo de eventos, con la categoría visitada. Con seis categorías, un **código de largo fijo** (*fixed-length code*) necesita 3 bits por evento. Pero por cada 100 eventos, 45 son de Electrónica, 16 de Juguetes, 13 de Hogar, 12 de Cocina, 9 de Deportes y 5 de Papelería. ¿No convendría darle a Electrónica un código más corto, aunque Papelería reciba uno más largo?

> **Imagínalo así.** El código Morse ya lo hace: la E, la letra más frecuente del inglés, es un solo punto, y la Q, que es rara, es raya-raya-punto-raya. El código de Huffman hace lo mismo, pero con una garantía: los largos que elige son los mejores posibles.

Con largos variables hay que saber dónde termina cada código. Para eso se usa un **código de prefijo** (*prefix code*): ningún código es el comienzo de otro, así que al leer de izquierda a derecha, en cuanto los bits forman un código, ese es el símbolo. Un código de prefijo es un árbol binario: cada símbolo es una hoja y su código es el camino desde la raíz, 0 a la izquierda y 1 a la derecha, de largo igual a la profundidad $d(c)$ de la hoja. Si $f(c)$ es la frecuencia del símbolo $c$, el total de bits del árbol $T$ es

$$
B(T) = \sum_{c} f(c)\, d(c).
$$

En 1951, David Huffman, estudiante de posgrado en el MIT (*Massachusetts Institute of Technology*, Instituto Tecnológico de Massachusetts), eligió en el curso de Robert Fano un trabajo en lugar del examen final: encontrar el código de prefijo de costo mínimo. El método de Fano y Claude Shannon, de arriba hacia abajo, no siempre era óptimo. Huffman construyó el árbol de abajo hacia arriba y lo publicó en 1952. Es un voraz:

1. Cada símbolo empieza como un árbol de una sola hoja, con su frecuencia como peso.
2. Mientras quede más de un árbol, sacar los **dos más livianos** y unirlos bajo una raíz nueva cuyo peso es la suma.
3. El árbol que queda es el código.

Con un **montículo** (*heap*, la cola de prioridad del [capítulo 7](https://aaramirez.github.io/algoritmos/07-monticulos.html), que entrega siempre el elemento menor), cada paso saca dos árboles e inserta uno en $O(\log n)$, y hay $n - 1$ uniones: $O(n \log n)$ en total.

```
import heapq

def huffman(frecuencias):
    """frecuencias: {símbolo: veces}. Devuelve {símbolo: código}."""
    monticulo = [(f, i, s) for i, (s, f) in enumerate(frecuencias.items())]
    heapq.heapify(monticulo)
    n = len(monticulo)
    while len(monticulo) > 1:
        f1, _, a = heapq.heappop(monticulo)           # los dos más livianos
        f2, _, b = heapq.heappop(monticulo)
        heapq.heappush(monticulo, (f1 + f2, n, (a, b)))
        n += 1                                         # n desempata: nunca se comparan árboles
    codigos = {}
    def recorrer(arbol, prefijo):
        if isinstance(arbol, tuple):
            recorrer(arbol[0], prefijo + "0")
            recorrer(arbol[1], prefijo + "1")
        else:
            codigos[arbol] = prefijo or "0"
    recorrer(monticulo[0][2], "")
    return codigos
```

Con las categorías, las uniones son 5 con 9, 12 con 13, 14 con 16, 25 con 30 y 45 con 55. Electrónica recibe el código `0`; Cocina, Hogar y Juguetes, 3 bits, y Deportes y Papelería, 4. El costo es $45 \cdot 1 + (16 + 13 + 12) \cdot 3 + (9 + 5) \cdot 4 = 224$ bits por cada 100 eventos, contra 300 del código fijo: un 25 % menos.

*Diagrama: **El árbol de Huffman de las seis categorías.** Las hojas verdes llevan la categoría, su frecuencia por cada 100 eventos y su código. Los círculos azules son las raíces que se fueron creando, con su peso, y el número del círculo pequeño, de ① a ⑤, dice en qué orden se unieron, el de la lista de arriba. Cada rama izquierda es un 0 y cada derecha, un 1. A la derecha, la cuenta: 224 bits contra 300 del código fijo, y la **entropía** (*entropy*), el mínimo teórico de bits que permiten esas frecuencias, unos 222.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-5))

¿Por qué los dos más livianos? Hay un lema para cada propiedad de un voraz correcto. Se puede suponer que el árbol es **lleno** (*full binary tree*): todo nodo interno tiene dos hijos, porque si uno tuviera un solo hijo, subirlo acortaría códigos.

**Lema 11.4** (elección voraz de Huffman). Sean $x$ e $y$ los dos símbolos de menor frecuencia. Hay un árbol óptimo en el que $x$ e $y$ son hermanos y están a la mayor profundidad.

**Demostración · [Lema 11.4](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman-eleccion).** Sea $T$ un árbol óptimo y sean $a$ y $b$ dos hojas hermanas a la mayor profundidad de $T$ (existen porque $T$ es lleno), con $f(a) \le f(b)$. Como $x$ e $y$ son los menos frecuentes, $f(x) \le f(a)$ y $f(y) \le f(b)$. Intercambia en $T$ las hojas $x$ y $a$. El costo cambia en

$$
f(x)\,d(a) + f(a)\,d(x) - f(x)\,d(x) - f(a)\,d(a) = -\big(f(a) - f(x)\big)\big(d(a) - d(x)\big) \le 0,
$$

porque los dos factores son mayores o iguales a cero: $a$ es más frecuente que $x$ y está más abajo. Intercambiar después $y$ con $b$ tampoco sube el costo, por la misma cuenta. El árbol que resulta cuesta a lo sumo lo que $T$, así que es óptimo, y tiene a $x$ e $y$ como hermanos en el nivel más profundo. (Si $x$ o $y$ ya ocupaban el lugar de $a$ o $b$, el intercambio correspondiente no hace nada.)

∎

**Lema 11.5** (subestructura óptima de Huffman). Sea $C'$ el alfabeto que resulta de quitar $x$ e $y$ y agregar un símbolo nuevo $z$ con $f(z) = f(x) + f(y)$. Si $T'$ es un árbol óptimo para $C'$, el árbol $T$ que se obtiene al colgar $x$ e $y$ de la hoja $z$ es óptimo para el alfabeto original.

**Demostración · [Lema 11.5](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman-sub).** En $T$, $x$ e $y$ están un nivel más abajo que $z$ en $T'$, así que $B(T) = B(T') + f(x) + f(y)$. Supón que hay un árbol $T_2$ para el alfabeto original con $B(T_2) < B(T)$. Por el lema anterior, se puede suponer que en $T_2$ los símbolos $x$ e $y$ son hermanos. Si se reemplazan por una sola hoja $z$, sale un árbol $T_2'$ para $C'$ con $B(T_2') = B(T_2) - f(x) - f(y) < B(T) - f(x) - f(y) = B(T')$, lo que contradice que $T'$ fuera óptimo.

∎

**Teorema 11.6** (Huffman es óptimo). El algoritmo de Huffman produce un código de prefijo de costo mínimo.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-huffman).** Por inducción en el número de símbolos. Con uno o dos símbolos no hay nada que decidir. Con más, la primera unión del algoritmo junta a $x$ e $y$ en un símbolo $z$ y sigue con el alfabeto $C'$, que tiene un símbolo menos. Por hipótesis de inducción, el resto del algoritmo construye un árbol óptimo $T'$ para $C'$, y por el segundo lema, colgar $x$ e $y$ de $z$ da un árbol óptimo para el alfabeto completo. El primer lema es el que garantiza que esa primera unión no cerró el camino al óptimo.

∎

Huffman es óptimo **entre los códigos de prefijo que dan a cada símbolo un número entero de bits**. Su promedio queda a menos de un bit por símbolo de la entropía, el límite de Shannon, y la **codificación aritmética** (*arithmetic coding*), que codifica el mensaje entero como un solo número, se acerca más. Esa parte está en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

> **Laboratorio interactivo: Árbol de Huffman: escribe un texto y mira cómo se arma el árbol y cuántos bits ahorra**
>
> Pulsa «Unir los dos más livianos»: los dos árboles de menor peso se juntan bajo una raíz nueva, resaltada. Al terminar, la tabla da el código de cada letra y el total contra un código fijo y un byte por letra. Prueba «aaaaaaaabbbcd» y después «abcdefgh»: ¿cuándo ahorra Huffman frente al código fijo y cuándo nada? Con «aaaaaaab», ¿por qué no baja de 1 bit por letra?
>
> Se usa en la página: https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-lab-2

### Práctica (en la terminal): El código de Huffman de los nombres del catálogo

Vas a construir el código de Huffman de las seis categorías y el de los nombres de los 200 productos de la tienda, y a compararlo con un byte por letra y con `zlib`, el módulo de compresión de la biblioteca estándar. Usa la carpeta `algoritmos` con el entorno activado, como en la práctica anterior, y el módulo `catalogo.py` del [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html).

1. Guarda este programa como `huffman.py`:

```
"""El código de Huffman de los nombres del catálogo de Tienda Ejemplo, contra un byte por letra y contra zlib.

Uso: python huffman.py
"""
import heapq
import zlib
from collections import Counter
from catalogo import catalogo

def huffman(frecuencias):
    """Devuelve {símbolo: código}. Cada árbol del montículo es (peso, desempate, símbolo o (izq, der))."""
    monticulo = [(f, i, s) for i, (s, f) in enumerate(frecuencias.items())]
    heapq.heapify(monticulo)
    contador = len(monticulo)
    while len(monticulo) > 1:
        f1, _, a = heapq.heappop(monticulo)        # los dos árboles más livianos
        f2, _, b = heapq.heappop(monticulo)
        heapq.heappush(monticulo, (f1 + f2, contador, (a, b)))
        contador += 1
    codigos = {}

    def recorrer(arbol, prefijo):
        if isinstance(arbol, tuple):
            recorrer(arbol[0], prefijo + "0")
            recorrer(arbol[1], prefijo + "1")
        else:
            codigos[arbol] = prefijo or "0"
    recorrer(monticulo[0][2], "")
    return codigos

categorias = {"Electrónica": 45, "Juguetes": 16, "Hogar": 13, "Cocina": 12, "Deportes": 9, "Papelería": 5}
codigos = huffman(categorias)
for c in categorias:
    print(f"{c:12} {categorias[c]:3}  {codigos[c]}")
print("Bits por cada 100 eventos:", sum(categorias[c] * len(codigos[c]) for c in categorias), "contra 300 con 3 bits fijos\n")

texto = "\n".join(nombre for _, nombre, _, _ in catalogo()).encode("utf-8")
frec = Counter(texto)
codigos = huffman(frec)
bits = sum(frec[b] * len(codigos[b]) for b in frec)
print(f"Nombres del catálogo: {len(texto)} bytes, {len(frec)} bytes distintos")
for b, n in frec.most_common(5):
    print(f"   {chr(b)!r:6} aparece {n:4} veces: código {codigos[b]}")
print(f"Un byte por letra: {8 * len(texto):6} bits")
print(f"Huffman:           {bits:6} bits ({bits / len(texto):.2f} por byte)")
print(f"zlib (DEFLATE):    {8 * len(zlib.compress(texto, 9)):6} bits")
```

2. Córrelo:

```
# Windows
python huffman.py

# macOS y Linux
python3 huffman.py
```

**Qué observar:** las categorías reciben los códigos de la figura y suman 224 bits. Los nombres del catálogo ocupan 3.792 bytes, con 45 distintos; la o, el espacio y la e reciben 3 bits, y el total baja de 30.336 a 16.442 bits, unos 4,3 por byte. `zlib` llega a unos 5.200 bits porque antes de Huffman busca repeticiones, como «modelo A», que Huffman, byte por byte, no ve. Si cambias el orden del diccionario de categorías, los códigos pueden cambiar en los empates, pero el total no.

## La mochila fraccionaria

Como se verá en el capítulo 12, la tienda reparte 10 mil USD de publicidad entre cinco campañas que se compran enteras o no se compran. Supón ahora que se pueden comprar **por partes**: media campaña de video es la mitad de los días de pauta, cuesta la mitad y vende la mitad. Es la **mochila fraccionaria** (*fractional knapsack*): de cada objeto $i$, de costo $c_i$ y valor $v_i$, se toma una cantidad $a_i$ entre 0 y $c_i$, que aporta $v_i \cdot a_i / c_i$, sin pasar del presupuesto $W$.

| Campaña | Costo (miles de USD) | Ventas extra (miles de USD) | Por cada mil |
|---|---|---|---|
| Anuncios en buscadores | 6 | 13 | 2,17 |
| Redes sociales | 5 | 10 | 2,00 |
| Video | 5 | 9 | 1,80 |
| Correo a clientes | 3 | 5 | 1,67 |
| Cupones en la app | 2 | 3 | 1,50 |

El voraz gasta el presupuesto en orden de **valor por unidad de costo**, $r_i = v_i / c_i$. Con 10 mil: buscadores entera (6 mil, 13 de ventas extra) y 4 de los 5 mil de redes sociales (8). Total: **21**.

**Teorema 11.7** (el voraz es óptimo en la mochila fraccionaria). Gastar el presupuesto en orden decreciente de $v_i / c_i$ da el mayor valor posible.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-fraccionaria).** Numera los objetos de modo que $r_1 \ge r_2 \ge \dots \ge r_n$ y sea $a^*$ la solución voraz. El valor de una solución $a$ es $\sum_i r_i a_i$. Toma cualquier solución factible $a$ distinta de $a^*$ y sea $i$ el primer índice donde difieren. El voraz gastó en $i$ todo lo que podía, dados los gastos anteriores, que coinciden, así que $a_i < a^*_i$. Si hay algún $j > i$ con $a_j > 0$, pasa $\delta = \min(a^*_i - a_i,\ a_j)$ de $j$ a $i$: el gasto total no cambia y el valor cambia en $\delta(r_i - r_j) \ge 0$. Si no hay ninguno, a $a$ le sobra presupuesto (gasta lo mismo que $a^*$ antes de $i$, menos en $i$ y nada después), y agregar $a^*_i - a_i$ al objeto $i$ solo sube el valor. Cada movida iguala $a_i$ con $a^*_i$ o deja $a_j$ en cero, así que en un número finito de movidas $a$ se convierte en $a^*$ sin haber perdido valor. Ninguna solución vale más que la voraz.

∎

El costo es el de ordenar las razones, $O(n \log n)$. Se puede bajar a $O(n)$ buscando el **objeto crítico**, el que parte el presupuesto, con la mediana de medianas del [capítulo 2](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html) adaptada a pesos.

*Diagrama: **La mochila fraccionaria y la 0-1 con el mismo presupuesto.** Arriba, las cinco campañas ordenadas por ventas extra por cada mil USD. Cada barra mide 10 mil USD. En la fraccionaria, el voraz llena la barra en orden de razón: buscadores entera y 4 de los 5 mil de redes sociales, 21, el óptimo. En la 0-1 no se puede partir: el voraz compra buscadores, ya no le cabe ninguna de 5 mil, completa con correo y llega a 18 (rojo). El óptimo, redes sociales y video, vale 19.* ([ver el diagrama](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#11-diagrama-6))

La diferencia está en el intercambio: en la fraccionaria se mueve $\delta$ en cantidades tan pequeñas como haga falta; en la 0-1, sacar buscadores para meter redes sociales libera 6 mil y ocupa 5, la elección voraz cierra el camino al óptimo y hace falta la programación dinámica del [capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html).

## Matroides, en una sección: por qué lo voraz funciona donde funciona

Cada voraz tuvo hasta aquí su propia demostración. ¿Hay una razón común? En parte.

**Definición 11.8** (matroide). Un **matroide** (*matroid*) es un par $(E, \mathcal{I})$, donde $E$ es un conjunto finito y $\mathcal{I}$ es una familia de subconjuntos de $E$, llamados **independientes**, que cumple tres condiciones. El conjunto vacío es independiente. Todo subconjunto de un independiente es independiente: es la **herencia** (*hereditary property*). Y si $A$ y $B$ son independientes y $|A| < |B|$, hay algún $x \in B \setminus A$ tal que $A \cup \{x\}$ es independiente: es el **intercambio** (*exchange property*).

Hassler Whitney los definió en 1935, buscando lo común entre los vectores linealmente independientes y las aristas sin ciclos de un grafo. Este último es el **matroide gráfico** (*graphic matroid*): los independientes son los bosques. El intercambio vale porque un bosque con más aristas tiene menos componentes, así que alguna de sus aristas une dos componentes del bosque más chico sin cerrar un ciclo.

Sobre un matroide con pesos corre el voraz genérico: ordenar de mayor a menor peso y agregar cada elemento si el conjunto sigue siendo independiente.

**Teorema 11.9** (teorema de Rado y Edmonds). Si $(E, \mathcal{I})$ es un matroide y cada elemento tiene un peso positivo, el voraz genérico encuentra un independiente de peso máximo. Y al revés: si una familia con la propiedad de herencia no es un matroide, hay pesos para los que el voraz falla.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html#c11-rado).** Se demuestra la primera parte, que es otro mantenerse adelante. Por el intercambio, todos los independientes maximales tienen el mismo tamaño $r$: si uno fuera más chico que otro, se le podría agregar un elemento del otro. Con pesos positivos, el óptimo $O$ es maximal, igual que la solución voraz $G$. Ordena los dos de mayor a menor peso: $g_1, \dots, g_r$ y $o_1, \dots, o_r$. Supón que en algún lugar $w(g_k) < w(o_k)$ y toma el primero. Como $\{o_1, \dots, o_k\}$ tiene más elementos que $\{g_1, \dots, g_{k-1}\}$, por el intercambio hay un $o_j$, con $j \le k$, que no está entre los primeros $k-1$ del voraz y se les puede agregar sin perder la independencia. Su peso es $w(o_j) \ge w(o_k) > w(g_k)$, así que el voraz lo examinó antes que a $g_k$, cuando lo que llevaba elegido era una parte de $\{g_1, \dots, g_{k-1}\}$. Por herencia, agregarlo era legal en ese momento, y el voraz lo habría tomado. Contradicción: $w(g_k) \ge w(o_k)$ para todo $k$, y $G$ pesa al menos lo que $O$.

∎

Richard Rado lo publicó en 1957, y Jack Edmonds, con la equivalencia completa, en 1971. Kruskal, en el [capítulo 10](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html), es el voraz genérico sobre el matroide gráfico, con los pesos de menor a mayor porque busca el mínimo. El teorema habla de máximos con pesos positivos, pero alcanza: con $M$ mayor que todo peso, los pesos $w' = M - w$ son positivos, el voraz devuelve un árbol generador (un independiente maximal), y como todos tienen el mismo número de aristas, el de mayor peso $w'$ es el de menor peso $w$. Por eso el árbol generador mínimo de Ciudad Ejemplo, los 19 km de la red de fibra, sale sin probar ninguno de los 1.122 árboles generadores de la ciudad. La demostración con la propiedad del corte está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/10-arboles.html).

Pero no todo voraz correcto viene de un matroide. La selección de actividades no lo es: $\{[0, 20)\}$ y $\{[1, 5), [5, 9)\}$ son compatibles, el segundo es más grande, y ninguno de sus intervalos cabe junto al primero. Si cada turno tuviera un peso y se buscara el peso máximo, no se conoce una regla voraz correcta: esa versión se resuelve con programación dinámica en $O(n \log n)$, con las técnicas del capítulo 12. Huffman y la regla de Jackson tampoco son matroides; para ellos queda el intercambio, caso por caso.

> **Un caso real.** Cada vez que un navegador baja una página comprimida con `gzip`, se abre un `.zip` o se dibuja una imagen **PNG** (*Portable Network Graphics*, gráficos de red portátiles), hay un código de Huffman en juego. El formato **DEFLATE** (en inglés, «desinflar»), que Phil Katz diseñó para PKZIP y Peter Deutsch describió en el **RFC** 1951 (*Request for Comments*, la serie de documentos que publica las normas de Internet), primero reemplaza las repeticiones por referencias a lo que ya apareció y después codifica el resultado con Huffman, con códigos de 15 bits como máximo. Las fotos **JPEG** (*Joint Photographic Experts Group*, el comité que definió el formato) y el audio **MP3** (*MPEG-1 Audio Layer III*) también terminan con Huffman, y **HTTP/2** (*Hypertext Transfer Protocol*, versión 2, el protocolo con que el navegador pide las páginas) comprime las cabeceras con un código de Huffman fijo ([RFC 7541](https://www.rfc-editor.org/rfc/rfc7541)).

## La idea clave

Un algoritmo voraz elige en cada paso lo mejor del momento, sin volver atrás. Es rápido y a veces se equivoca, como con monedas de 25, 10 y 1. Es correcto cuando la elección local puede extenderse a una solución óptima y lo que queda es un subproblema del mismo tipo. Eso se demuestra **manteniéndose adelante**, como «termina antes» en el andén, o con un **intercambio**, como el plazo más cercano en los lotes, los dos más livianos de Huffman o la mejor razón de la mochila fraccionaria. Los matroides explican a Kruskal, pero no todos los casos: un voraz es correcto solo si se demuestra.

## Pruébate

### Pruébate

- **¿Qué dos propiedades hacen falta para que un algoritmo voraz sea correcto?**
  Respuesta: La propiedad de la elección voraz (hay una solución óptima que empieza con la elección de la regla) y la subestructura óptima (lo que queda es un subproblema del mismo tipo, y su solución óptima, junto con la elección, es óptima).
- **Con monedas de 1, 3 y 4, ¿cómo da el voraz 6 centavos y cuál es la mejor manera?**
  Respuesta: El voraz da 4 + 1 + 1, tres monedas; lo mejor es 3 + 3, dos monedas.
- **Da un ejemplo de tres actividades donde la regla «dura menos» pierde.**
  Respuesta: [0, 6), [6, 12) y [5, 7): la más corta es [5, 7), que choca con las otras dos, así que la regla elige 1 actividad cuando caben 2.
- **En la demostración de la regla de Jackson, ¿por qué intercambiar dos lotes seguidos invertidos no sube el retraso máximo?**
  Respuesta: Porque el lote de plazo más cercano termina antes que antes, y el otro termina a la hora en que antes terminaba el primero, pero con un plazo más tardío: su retraso nuevo es a lo sumo el que tenía el primero.
- **Con frecuencias 1, 1, 2 y 4, ¿qué largos de código da Huffman y cuántos bits en total?**
  Respuesta: Se unen 1 con 1 (peso 2), 2 con 2 (peso 4) y 4 con 4. Los largos son 3, 3, 2 y 1, y el total es 1·3 + 1·3 + 2·2 + 4·1 = 14 bits.
- **¿Por qué el voraz por razón valor/costo es óptimo en la mochila fraccionaria y no en la 0-1?**
  Respuesta: En la fraccionaria se puede pasar una cantidad tan pequeña como haga falta de un objeto de menor razón a uno de mayor razón sin pasarse del presupuesto. En la 0-1 los objetos son indivisibles y el intercambio puede no caber.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se decide, en tiempo polinomial, si un sistema de monedas es canónico?
   Pista: busca «Pearson 2005 polynomial-time algorithm for the change-making problem».
2. ¿Qué algoritmo minimiza el número de tareas que terminan tarde, y por qué no basta con ordenar por plazo?
   Pista: busca «Moore-Hodgson algorithm number of late jobs».
3. ¿Qué son los códigos de Huffman canónicos y por qué DEFLATE solo necesita guardar el largo de cada código?
   Pista: busca «canonical Huffman code [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951) code lengths».
4. ¿Cómo funciona el Huffman adaptativo, que actualiza el árbol mientras lee el texto sin conocer las frecuencias de antemano?
   Pista: busca «adaptive Huffman coding Vitter algorithm FGK».
5. ¿Por qué el voraz que maximiza una función submodular garantiza al menos el 63 % del óptimo, y qué tiene que ver el número $1 - 1/e$?
   Pista: busca «Nemhauser Wolsey Fisher 1978 greedy submodular maximization».

## Para saber más

### Para saber más

- [Greedy Algorithms, de Jeff Erickson](https://jeffe.cs.illinois.edu/teaching/algorithms/book/04-greedy.pdf) · el capítulo de algoritmos voraces de su libro gratuito, con planificación de intervalos, Huffman y argumentos de intercambio, en inglés
- [RFC 1951: DEFLATE Compressed Data Format Specification](https://www.rfc-editor.org/rfc/rfc1951) · cómo usan los códigos de Huffman gzip, zip y PNG, en inglés
- [Deadline Task Scheduling](https://docs.kernel.org/scheduler/sched-deadline.html) · la documentación de SCHED_DEADLINE, la planificación EDF del núcleo de Linux, en inglés
- [heapq](https://docs.python.org/3/library/heapq.html) · el montículo de la biblioteca estándar de Python, el que usa la implementación de Huffman, en inglés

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
