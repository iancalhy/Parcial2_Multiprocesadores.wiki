# **Introducción**
En esta actividad se pretende medir cual es la capacidad de operación de la RAM y el disco duro SSD en comparación con la memoria Caché mediante threads, para conocer cual de estos componentes tiene la mejor capacidad de lecto-escritura y cual es la operación matemática más lenta en comparación con la suma, y se analizaran los mejores tiempos que se obtienen. Esto se hará con un programa del número de Euler para observar el comportamiento de los threads en los distintos componentes.
# **Desarrollo**
Este es el programa con el que se harán las pruebas para la RAM:

![image](https://user-images.githubusercontent.com/69701568/200043937-e7661598-d887-4a6a-919e-e31b15467af1.png)
![image](https://user-images.githubusercontent.com/69701568/200044167-3f31e489-b50f-4c18-97d6-1b53c1d5a119.png)

Este es el programa con el que se harán las pruebas del caché:

![image](https://user-images.githubusercontent.com/69701568/200044320-bf51202e-175f-4137-b9d8-eace607c855a.png)

Este es el programa con el que se harán las pruebas del SSD:

![image](https://user-images.githubusercontent.com/69701568/200044896-d9166ba6-1ca4-4e86-ba3c-5b002eec28d5.png)
![image](https://user-images.githubusercontent.com/69701568/200045053-022e6d6b-840f-4747-ad1e-f08a7594c36f.png)


Se usa el programa con 6 threads ya paralelizados y 250000 pasos, y estos fueron los resultados obtenidos:

![image](https://user-images.githubusercontent.com/69701568/200045851-790332f3-96e5-4052-b3e2-bd5efaff6c2f.png)

# **Conclusión**
Se comprobó que la memoria caché es la que resuelve en menor tiempo el programa y el disco duro a pesar de ser un disco duro de estado sólido y la RAM respondió favorablemente ya que esta tiene buena frecuencia y capacidad. La memoria caché resuelve más rápido al estar en constante operación, y no tener otras operaciones en la cola así cómo el SSD o la RAM.