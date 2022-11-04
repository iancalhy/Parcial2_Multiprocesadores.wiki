# **Introducción**
Actualmente nos encontramos estudiando el procesamiento de imágenes usando hilos para poder hacer modificaciones en una imagen bmp, usamos esta imagen
ya que así podemos usar el mapa de bits de la imagen y realizar el procesamiento. Además usaremos la herramienta malloc, esta herramienta es capaz de brindarnos espacios de la memoria para alojar información.

# **Desarrollo**
Primero que nada realizamos la conversión a grises al igual que la actividad pasada:
Primero añadimos los archivos de las imágenes:

![image](https://user-images.githubusercontent.com/69701568/200058127-3e25f82f-e88b-4c0c-9f13-fc9d8bea93fd.png)

Posteriormente con el código brindado por el profesor se procede a copiar la cabecera en las nuevas imágenes:

![image](https://user-images.githubusercontent.com/69701568/200058542-0f5ac034-27e9-4e9a-82c1-369bfdd1dabd.png)

Con Malloc dedicamos memoria:

![image](https://user-images.githubusercontent.com/69701568/200058650-17a6b2a5-850a-4d5f-a85d-8e55fd2e7f5b.png)

Posteriormente procedemos a convertir a escala de grises la imagen:

![image](https://user-images.githubusercontent.com/69701568/200059015-3e83b9ab-53bc-47f0-b0b9-283c74004465.png)

Posteriormente declaramos la matriz
