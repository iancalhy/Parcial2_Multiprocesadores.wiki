# **Introducción**
En esta actividad se pretende medir cual es la capacidad de la arquitectura del procesador con el que cuenta mi computadora, el cual es un Ryzen 7 4800 de cuarta generación, con las más recientes tecnologías y con un rendimiento óptimo en sus tareas.
Para esto usaremos el programa que se realizó en clase el cual calcula el área bajo la curva, la cuestión es que se irán incrementando el número de threads que usará el programa para obtener el resultado y así observar el comportamiento en una gráfica, hasta donde más aguante y tenga capacidad nuestro procesador, además de el máximo número de puntos posibles.
# **Desarrollo**
Se usó cómo referencia el programa desarrollado previamente en clase que calcula el área bajo la curva dados n puntos, en este caso se decidió establecer que sería a 1,000,000,000 puntos, dado que aumentando un 0 el programa ya no se puede correr.
Se hicieron varias corridas del programa para determinar los tiempos de respuesta y cuando se llegó a 885 fue que se detuvo el programa ya que más allá de esos threads el programa ya no contestaba. Las salidas se fueron almacenando en un archivo de texto separado por comas y se importo a un Excel para extraer la información y poder graficarla obteniendo el siguiente resultado:
![image](https://user-images.githubusercontent.com/69701568/199917722-85956748-03b7-454b-aef9-a88e77d5b54f.png)

Donde el menor tiempo de ejecución fue de 0.58 en los 790 threads.
# **Conclusión**
Es evidente que mientras más aumentemos los threads nuestros tiempos de respuesta mejorarán de forma considerable, se asume que es debido a la segmentación de procesos y que así el procesador trabaja de una forma más eficiente. Sería interesante realizar una comparación con otras computadoras con mejores y peores prestaciones.