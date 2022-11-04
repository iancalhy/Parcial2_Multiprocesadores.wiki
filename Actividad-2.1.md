# **Introducción**
Actualmente nos encontramos estudiando el procesamiento de imágenes usando hilos para poder hacer modificaciones en una imagen bmp, usamos esta imagen ya que así podemos usar el mapa de bits de la imagen y realizar el procesamiento. Además usaremos la herramienta malloc, esta herramienta es capaz de brindarnos espacios de la memoria para alojar información.
# **Desarrollo**
Primero hay que declarar los archivos de las imágenes:

![image](https://user-images.githubusercontent.com/69701568/200048070-056b2f48-a41f-40c1-bb17-eafb4127d5b9.png)

Posteriormente debemos de copiar la cabecera en las nuevas imágenes:

![image](https://user-images.githubusercontent.com/69701568/200048920-13c4b8ef-1ed4-4c2c-9a58-1b1ff9c257db.png)

Ahora con malloc reservamos memoria:

![image](https://user-images.githubusercontent.com/69701568/200049154-8d3c2ae8-1235-43b9-ab88-41b295c2fbe2.png)

Se procede a paralelizar los procesos y a realizar la conversión a grises:

![image](https://user-images.githubusercontent.com/69701568/200049671-d9bc606d-7472-458d-9593-640e99c7ae53.png)

Para rotar horizontalmente usamos las siguientes instrucciones, recorreremos a la
inversa e iremos escribiendo en la nueva imagen:

![image](https://user-images.githubusercontent.com/69701568/200050061-50454684-26db-4be9-814e-fed394d9db3a.png)

Para la rotación vertical usamos dos ciclos para ir escribiendo tanto la parte vertical cómo la horizontal y así lograr la rotación simétrica.

![image](https://user-images.githubusercontent.com/69701568/200050334-ff2e85d3-d9be-4a92-a06a-5b6c0264a0d4.png)

Al final se cierra el archivo y se libera la memoria que se dedicó.

Estos fueron los resultados:

![image](https://user-images.githubusercontent.com/69701568/200050549-5062d8b2-3658-4069-8d6d-ee7b94033e04.png)

![image](https://user-images.githubusercontent.com/69701568/200050624-6bdd6b6b-755f-4b8c-87c3-58f9298394d3.png)
![image](https://user-images.githubusercontent.com/69701568/200050686-30754ee3-1039-42c1-bd66-f8f003eaf7f8.png)

# **Conclusión**
En este caso observé que no son necesarios tantos hilos ya que se puede corromper la imagen, lo óptimo es trabajar con pocos y así se preserva la calidad
de la imagen y aunque son pocos hilos no tarda tanto, aun así se puede hacer más eficiente el proceso.

