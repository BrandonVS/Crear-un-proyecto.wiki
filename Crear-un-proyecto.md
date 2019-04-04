## Crear un proyecto en GitHub:
1. Primero, en la entrada principal de GitHub hacemos click en Start a project.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%201.png)

2. Elejimos el nombre para nuestro proyecto, le añadimos una descripcion (opcional), elejimos la privacidad y por ultimo hacemos click en Create repository.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%202.png)

3. Damos click en README.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%203.png)

4. Por ultimo damos click en Commit new file.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%204.png)

## Añadir paginas al proyecto:
1. Damos click en wiki.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%205.png)

2. Hacemos click en Create the first page.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%206.png)

3. En esta interfase tendremos varias opciones. Las principales son:
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%207.png)
	1. Colocar el titulo de la página.
	2. Para elegir el tamaño de un titulo en la descripción tenemos 2 opciones, la primera es usando las opciones h1, h2 y h3, siendo h1 el tamaño de letra mas grande y h3 el mas pequeño. La segunda manera es escribiendo # al principio de la linea, un solo hashtag es el tamaño de fuente mas grande y tres el mas pequeño.
	3. Para añadir una imagen podemos usar el icono de imagen y escribimos el link de esta, de otra manera podemos utilizar el codigo ![imagen demo](Link de la imagen) como esta descrito en la imagen.
	4. Esta opcion nos permite comprobar como se verá publicamente esta pagina antes de terminarla.
	5. Una vez terminados todos los cambios hacemos click en esta opcion para terminar la pagina.
## Subir una imagen al proyecto de GitHub:
1. Creamos una carpeta en nuestro ordenador, le damos click derecho y elejimos la opcion Git Bash Here.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%208.png)

2. Copiamos el link del proyecto y lo pegamos en Git Bash mediante el codigo git clone (link del proyecto), de esta manera los archivos que estaban en el proyecto se crearan en la carpeta del computador.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%209.1.png)
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/paso%209.2.png)

3. Ahora escribimos cd (el nombre del proyecto) para conectar la carpeta con GitHub
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/cd.png)

4. Dentro de la carpeta que creamos encontraremos otra con el nombre de nuestro proyecto, al abrirla deberia contener el archivo un archivo README, de esta manera nos aseguramos de que la carpeta esta conectada al proyecto. Ahora creamos una nueva capeta y guardamos en ella todas las imagenes que queramos subir.

5. Si escribimos en Git Bash el comando git status podremos observar que nos aparece el nombre de la carpeta en rojo, esto significa que contiene archivos que no han sido subidos a GitHub.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/git%20status.png)

Para subirlos primero debemos iniciar sesion en Git Bash mediante los comandos: git config --global user.name "(Su usuario de GitHub)" y git config --global user.email (el email que uso para crear su cuenta en GitHub) respectivamente.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/git%20commit.png)

6. Ahora para subir la imagen escribimos git add . y luego git commit -a -m"(Cualquier mensaje)". Con estos comandos las imagenes estan añadidas al proyecto pero no las podremos ver en GitHub aun.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/git%20add.png)
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/git%20commit.png)
7. Para ver los archivos subidos en GitHub simplemente esccribimos el comando git push.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/git%20push.png)
Tras esto se no abrira una ventana en la cual debemos escribir nuestro nombre de usuario y contraseña de GitHub. Tras esto recargamos la pagina del proyecto de GitHub y comprovaremos que los nuevos archivos estan subidos en GitHub.
![](https://github.com/BrandonVS/Crear-un-proyecto/blob/master/Imagenes/final.png)