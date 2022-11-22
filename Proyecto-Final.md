# **Introducción**
Para el proyecto final de esta materia se volverán a correr los programas realizados a lo largo del curso, ahora en un ambiente virtualizado en la nube, usando una máquina virtual en la nube. En este caso será usando los servicios de google cloud, donde primero creamos nuestra máquina virtual y posteriormente se procede a subir los programas que desarrollamos a lo largo del semestre para observar si el equipo de computo personal es más veloz o no que una máquina virtual.
Estas son las especificaciones de la maquina virtual de google que corre Ubuntu 22

![image](https://user-images.githubusercontent.com/69701568/203243953-959ac8e3-109e-4cae-a44f-d992d0778af5.png)

Se espera un rendimiento bueno, no mayor al del equipo personal del cual estas son las características:

![image](https://user-images.githubusercontent.com/69701568/203244297-f663bd07-0ca2-40fe-a6ee-5c76f5e92fa7.png)

# **Desarrollo**
Primero se visitó el sitio web de google cloud y se inició la prueba gratuita que el sistema ofrece.
Segundo se configuró la instancia virtual con los siguientes parametros:

![image](https://user-images.githubusercontent.com/69701568/203266941-1f180dd9-2721-4f0b-9a26-08bb98f3561b.png)

Posteriormente nos conectamos a la maquina virtual a través de una consola segura SSH:

![image](https://user-images.githubusercontent.com/69701568/203267749-fb40a122-bf39-4b9d-8168-875be0646154.png)

Se instaló el compilador gcc y se subieron los archivos a través de la opción que nos da la plataforma:

![image](https://user-images.githubusercontent.com/69701568/203267989-36076882-853f-4c58-a777-3aaebe367dbd.png)

Una vez que ya se subieron los archivos que contienen los códigos se compilan junto con OpenMP:

![image](https://user-images.githubusercontent.com/69701568/203268397-b3562079-7401-49d3-b1af-0ef0ea7b00e4.png)

Y se ejecutan usando ./a.out

# **Resultados**
Luego de correr la siguientes actividades estos son los resultados:

## Actividad 1.3
Para la actividad 1.3 obtenemos:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203246172-a77e39d2-a3bb-43bc-b4c1-34950f2736b5.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203247646-cc7ffa12-395f-49f4-883b-b56618a67bc1.png)

Tuvo mejor tiempo de ejecución la maquina virtual.

## Actividad 1.4
Para la actividad 1.4 se usaron 10000000 de pasos para que la maquina virtual lo pudiera ejecutar y estas son las gráficas obtenidas:

PCIan: (tiempo mínimo = 0.01)

![image](https://user-images.githubusercontent.com/69701568/203252676-5acabb3e-0856-47dc-aa9c-db4c0418570d.png)

Máquina Virtual: (tiempo mínimo = 0.043128)

![image](https://user-images.githubusercontent.com/69701568/203252391-2af314e0-98eb-4b3e-bc41-e193f698bc8e.png)

El equipo personal obtuvo un mejor rendimiento y la gráfica lo refleja.

## Actividad 1.5
Para el programa de la memoria RAM obtenemos lo siguiente:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203254623-073e85c3-ca5c-4da8-a2b8-fcf39ff2a30e.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203254878-b6fb26bc-93b8-49dc-a928-be3427629813.png)

En términos de memoria RAM obtenemos un mejor desempeño del equipo personal al tener significativamente más RAM.

Para el programa del disco duro:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203255150-f542a735-02bc-41d6-b324-619a77da6344.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203255495-bdb5ce33-8974-4d8b-92ca-8f76e62e1fff.png)

Se infiere que la capacidad del disco duro virtual no se asemeja a la de un disco duro estado sólido.

Para la caché:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203255654-7c55797f-c8b5-4cba-acf6-0412b8a61f23.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203255820-6b6d58c2-f085-4392-89f5-b9cc55603df0.png)

En este único caso la caché obtuvo mejores tiempos, esto puede deberse a que la computadora ejecuta más programas en la caché y la maquina virtual se encuentra más libre.

## Actividad 2.1
Para la actividad 2.1 estos son los resultados:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203259034-5b66eb0a-eb44-4a0f-9ce3-d8e4787b9800.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203260637-3cc209ee-8a7c-463b-834d-d849b795ea82.png)

Por muy pocos segundos gana la máquina virtual, la calidad de fotos es muy similar.

## Actividad 2.2
Para la actividad 2.2 estos son los resultados con un solo hilo:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203263443-62367d9e-9183-4734-93b8-90ffd461dbaa.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203263669-3608b302-3817-4b7b-8d14-1ebf91b7b866.png)

Podemos observar que en este caso la máquina virtual obtiene mejores tiempos.

Para más hilos:

PCIan:

![image](https://user-images.githubusercontent.com/69701568/203264744-3f0f2461-2abd-426b-9621-f80c32eb1a8a.png)

Máquina Virtual:

![image](https://user-images.githubusercontent.com/69701568/203264940-ce978f6e-7399-4170-9c1b-2851a4bb1a05.png)

Sorprendentemente el tiempo se incrementó en el equipo personal notoriamente, pero en la máquina virtual no fue así.

#**Conclusión**
En conclusión, podemos ver que las maquinas virtuales en la nube son una buena opción para realizar ciertos procesos, en el procesamiento de imagen fue mejor, en otros programas de operaciones de euler y área bajo la curva demostró no ser tan rápido, donde la computadora personal sí, esto se debe principalmente a la velocidad de procesamiento con la que se cuenta y las prestaciones de la RAM y el SSD de la computadora personal. Sin embargo, si se realiza una inversión en la plataforma de google cloud se puede tener una máquina virtual con mayores prestaciones, en este caso se usó una de prestaciones medianas. Sería interesante corroborar cuando se incrementen las prestaciones qué tanto se mejora.

