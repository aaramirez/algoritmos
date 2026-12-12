---
titulo: "Tabla de contenido"
curso: "Algoritmos y estructuras de datos"
url: https://aaramirez.github.io/algoritmos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
