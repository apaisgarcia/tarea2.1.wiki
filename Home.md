# Tarea 2 

##  Crear repositorios y ramas

Empezamos creando un nuevo repositorio.

![imagen](https://user-images.githubusercontent.com/71660964/95554474-8316dc00-0a10-11eb-91f5-2e1dbff0d71d.png)

Ahora que ya tenemos un nuevo repositorio, creo una carpeta en mi PC con 2 archivos para subir a master y así poder empezar la pŕactica:

Creamos una carpeta en el escritorio llama tarea2 con dos archivos

![imagen](https://user-images.githubusercontent.com/71660964/95555451-1ac8fa00-0a12-11eb-8a84-501f6ef097cb.png)

Ahora vamos a subir esos archivos a nuestro GitHub

```sh
$ git init
$ git add <nombre_archivo>
$ git commit -m "comentario"
$ git remote add origin <URL>
$ git push origin master
```
Explicación del código utilizado anteriormente:

* git init ->  iniciamos el repositorio
* git add -> añadimos un archivo a seguimiento
* git commit -m -> hacemos el commit y -m sirve para dejar un comentario
* git remote and origin -> le decimos donde deb estar ubicado el proyecto en nuestra carpeta de GitHub y añadimos origin
* git push origin master -> subimos el código a la rama master (la principal)


![imagen](https://user-images.githubusercontent.com/71660964/95556686-fa01a400-0a13-11eb-9789-c2831e0f19f6.png)
![imagen](https://user-images.githubusercontent.com/71660964/95556612-db031200-0a13-11eb-9780-9a89914c1b21.png)
![imagen](https://user-images.githubusercontent.com/71660964/95556507-b60e9f00-0a13-11eb-87a8-59949cbf9884.png)

Ahora vamos a ver la posición en la que nos encontramos, es decir, si estamos en master o otra rama.

Para ello utilizamos el siguiente código:
```sh
$ git log --oneline
```
Podemos observar : 

1. la dirección en la que estamos HEAD -> master 
2. el número de commit 
3. los comentarios de los commit realizados

![imagen](https://user-images.githubusercontent.com/71660964/95557284-e0149100-0a14-11eb-9d7c-89e81123de39.png)

Ahora vamos a crear un rama llamada devel

```sh
$ git branch devel
$ git log --oneline --decorate
```
![imagen](https://user-images.githubusercontent.com/71660964/95558103-0850bf80-0a16-11eb-94cf-1d63ea7e8dcf.png)

Ahora nos vamos a posicionar en la rama creada (devel)

```sh
$ git checkout <nombre de la rama>

```
Aprovechamos para crear un archivo llamado showing.md y hacerle seguimiento y  commit

![imagen](https://user-images.githubusercontent.com/71660964/95559080-7b0e6a80-0a17-11eb-9e88-25590422d55b.png)

Nos posicionamos en master y unimos la rama a master

```sh
$ git merge <nombre de la rama>

```

![imagen](https://user-images.githubusercontent.com/71660964/95559545-3a632100-0a18-11eb-9aaf-742493795d02.png)

```sh
$ git branch -d <nombre de la rama>

```
_Tambien se puede borrar la rama, yo en este caso no lo voy a hacer._ (pero ahí dejo el código)

![imagen](https://user-images.githubusercontent.com/71660964/95559953-d68d2800-0a18-11eb-951d-bed521965dc2.png)

A la hora de unir las ramas me pide que confirme que todo está bien y me sale un mensaje de Pull requests

![imagen](https://user-images.githubusercontent.com/71660964/95564478-2838b100-0a1f-11eb-9e43-f562ac21a569.png)

Reviso los cambios y añado, hago un merge desde la interfaz (Se comprueba que no exista conflicto entre la rama devel y master)

![imagen](https://user-images.githubusercontent.com/71660964/95564870-ad23ca80-0a1f-11eb-8ac5-051737689e06.png)

Aquí se pueden ver los cambios en la rama master

![imagen](https://user-images.githubusercontent.com/71660964/95565153-0db30780-0a20-11eb-83f8-83bf6d26f44c.png)

## Diferentes situaciones " git merge "


me quedé (pagina 16)
