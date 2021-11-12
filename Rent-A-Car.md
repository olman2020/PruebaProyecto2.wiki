Instituto Tecnológico de Costa Rica   
Área Académica Ingeniería en Computadores  
CE2103 - Algoritmos y Estructuras de Datos II  
Segundo Semestre 2021  
Proyecto II

# Breve Descripción del Problema

El usuario quiere alquilar un automóvil, pero desea alquilar un automóvil con la menor capacidad del tanque de combustible. Se necesita desarrollar una aplicación para generar un gráfico con n vértices, y cada vértice corresponde a una ciudad, el valor del borde corresponde al consumo de combustible necesario para viajar de una ciudad a otra. El valor de n lo define el usuario antes de generar el gráfico. La comunicación entre ciudades y el valor del borde deben generarse de forma aleatoria, en cada ciudad se puede cargar el tanque de gasolina. El gráfico debe mostrarse en la pantalla con los valores de los bordes correspondientes. El usuario elige dos vértices y la aplicación debe determinar la capacidad mínima del tanque de combustible del automóvil que desea alquilar. Entre mayor sea la capacidad del tanque de combustible del vehículo, mayor será el costo de alquiler, y el usuario desea determinar la capacidad mínima del tanque de combustible requerida para el viaje seleccionado.

# Diagrama de clases
![](https://github.com/olman2020/PruebaProyecto2/blob/main/prueba/Img/Diagrama%20en%20blanco.png)

# Descripción de estructuras de datos desarrolladas
## Vector
La estructura predefinida en C ++ se denomina vector, que se utiliza para reconstruir el diccionario en el lado del socket que recibe, en el que se debe almacenar un código diferente correspondiente a cada símbolo. Cabe destacar que todos los valores almacenados en un vector deben ser del mismo tipo.
## Backtracking
El retroceso es una técnica de programación que implica la toma de decisiones posteriores con limitaciones específicas como objetivo. Cuando se enfrente a una situación en la que alguna decisión no cumpla con el límite dado, vuelva al estado seguro anterior y tome decisiones diferentes dentro de los parámetros dados, repita este proceso hasta lograr la meta.

El algoritmo de retroceso utilizado es una modificación del algoritmo de construcción del laberinto de retroceso en profundidad primero. Nuestra versión utiliza una matriz cuadrada impar. Representamos una pared redondeada en cada posición impar del índice de la matriz, utilizando un objeto MapTile con un identificador numérico específico. A continuación, siga el flujo del backtracker de profundidad, la diferencia es que las posiciones de los dos índices del índice actual se consideran vecinas. El algoritmo usa la pila para retroceder.

# Descripción algoritmos desarrollados

## Formación de grafos aleatorios

Se toma una lista de ciudades introducidas, y de manera aleatoria las selecciona y posiciona. Esto depende de cuantos vertices introduzca el ususario

## La mejor ruta

Una vez el grafo hecho y la ciudades son introducidas por el usuario, se compara la mejor ruta para llegar al destino

## Elección del carro

Después de ver las opciones el usuario puede elegir un auto que sea ideal para el viaje.

# Problemas encontrados

## Desventajas de QT
Generó un poco de confusión debido a que, dependiendo de los permisos con los que realicemos la instalación, las herramientas de Qt pueden o no ser agregadas al path por el instalador.

## Transferir datos de una ventana a otra
La conexión de ventanas no se logro, por lo tanto se hizo todo en una misma ventana.

## Transferir datos a la ventana desde otra clase
La modificacion de labels o cuadros de texto no se logro desde otra ventana que no fuera MainWindows, debiddo a esto el resultado no se muestra en la pantalla pero si como un print en la consola



