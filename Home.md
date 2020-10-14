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

Ahora vamos a crear un rama llamada devel (en este caso no la subo a GitHub) -> después haremos otro donde subimos la rama y los archivos.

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
$ git checkout master
$ git merge <nombre de la rama>

```

![imagen](https://user-images.githubusercontent.com/71660964/95559545-3a632100-0a18-11eb-9aaf-742493795d02.png)

```sh
$ git branch -d <nombre de la rama>

```
_Tambien se puede borrar la rama, yo en este caso no lo voy a hacer._ (pero ahí dejo el código)

![imagen](https://user-images.githubusercontent.com/71660964/95559953-d68d2800-0a18-11eb-951d-bed521965dc2.png)


## Diferentes situaciones " git merge "
### Subiendo las ramas y archivos a GitHub
Ahora vamos a crear una rama devel2, subimos un archivo y la rama a GitHub
Primero miraremos dónde estamos posicionados.

```sh
$ git log --all --decorate --online --graph

```
Creamos la rama

```sh
$ git branch -d <nombre de la rama>

```

![imagen](https://user-images.githubusercontent.com/71660964/95610895-57701200-0a61-11eb-963d-2fd4433d2ca1.png)

La subimos a GitHub

```sh
$ git push origin devel2

```
![imagen](https://user-images.githubusercontent.com/71660964/95610945-68208800-0a61-11eb-9a67-9786022db801.png)



![imagen](https://user-images.githubusercontent.com/71660964/95610846-3e676100-0a61-11eb-978f-8a2390a6ccc5.png)

Añadimos el archivo3 a la rama devel2, realizamos el commit, y lo subimos a GitHub
Volvemos a mirar donde estamos posicionados.

```sh
$ git add <nombre archivo>
$ git commit -m "comentario"
$ git push origin devel2
$ git log --all --decorate --oneline --graph
```

![imagen](https://user-images.githubusercontent.com/71660964/95611361-04e32580-0a62-11eb-9fe9-0766f91ecc03.png)


![imagen](https://user-images.githubusercontent.com/71660964/95654623-8c33a600-0b01-11eb-8b68-54b6e5742cbf.png)

```sh
$ git checkout master
$ git merge <nombre de la rama>

```

![imagen](https://user-images.githubusercontent.com/71660964/95611852-b3876600-0a62-11eb-94a2-23b421271f41.png)
### Creamos ota rama y al realizar merge entramos en conflicto

La subimos a GitHub

![imagen](https://user-images.githubusercontent.com/71660964/95655142-88098780-0b05-11eb-9a70-2ab7307725cf.png)

Observamos donde esta el HEAD y nos posicionamos en la rama creada (devel3)

![imagen](https://user-images.githubusercontent.com/71660964/95655178-c4d57e80-0b05-11eb-83ee-31634f007813.png)

Aquí observamos los archivos 

![imagen](https://user-images.githubusercontent.com/71660964/95655542-7fff1700-0b08-11eb-8755-9f48a5735f31.png)
![imagen](https://user-images.githubusercontent.com/71660964/95655581-bb014a80-0b08-11eb-9b77-86c620e8f531.png)

Subimos el código a GitHub

![imagen](https://user-images.githubusercontent.com/71660964/95655624-0156a980-0b09-11eb-890c-856ba83aa2ae.png)



Miramos como estan las ramas y la situación

![imagen](https://user-images.githubusercontent.com/71660964/95655817-47f8d380-0b0a-11eb-9cd4-66c2eaff3514.png)

vemos los archivos , sólo quien los creó y la fecha /hora
![imagen](https://user-images.githubusercontent.com/71660964/95655809-30b9e600-0b0a-11eb-85bf-c8e58300b570.png)


![imagen](https://user-images.githubusercontent.com/71660964/95655931-0c123e00-0b0b-11eb-9666-dd8cf2f1b8a9.png)

en GitHub nos aparece un aviso, para revisar el archivo

![imagen](https://user-images.githubusercontent.com/71660964/95656002-8c38a380-0b0b-11eb-86e8-d6a08d2b2c31.png)

revisamos y hacemos un commit

![imagen](https://user-images.githubusercontent.com/71660964/95656033-c43fe680-0b0b-11eb-81fc-a6ba7151f058.png)

![imagen](https://user-images.githubusercontent.com/71660964/95656141-8d1e0500-0b0c-11eb-9ce2-308a13ff5fd7.png)

Ahora vamos a observar nuestro proyecto desde la terminal

```sh
$ git branch
$ git branch -v
$ git branch --merged

```
Con esto lo que vamos a ver son las ramas creadas en nuestro proyecto, las ramas creadas y nuestro último commit (para eso sirve el <-v>), y las ramas unidas a la master (<merged>)

![imagen](https://user-images.githubusercontent.com/71660964/95843889-867bd180-0d48-11eb-9c4c-125d54e7c112.png)
### Creamos un conflicto y lo solucionamos desde la terminal
ahora creamos una rama y nos posicionamos sobre ella. La nueva rama se llama devel4

```sh
$ git checkout -b <nombre_nueva_rama>

```
![imagen](https://user-images.githubusercontent.com/71660964/95845586-a613f980-0d4a-11eb-91e2-24edfc149380.png)

>
![imagen](https://user-images.githubusercontent.com/71660964/95970843-b5f61100-0e10-11eb-9a6f-d1636958683a.png)

Copiamos un archivo  y hacemos seguimiento y commit

![imagen](https://user-images.githubusercontent.com/71660964/95970918-cdcd9500-0e10-11eb-8451-abcc89accdc8.png)

con esta instrucción  vemos las ramas que todavía no estan unidas a master 
```sh
$ git branch --no-merged
```
![imagen](https://user-images.githubusercontent.com/71660964/95971052-fb1a4300-0e10-11eb-9488-280a78691f26.png)
Ahora borramos la nueva rama, como todavía no la fusionamos no nos sirve <-d> tenemos que utlilizar <-D>
```sh
$ git branch -d new_branch
$ git branch -D new_branch
```
![imagen](https://user-images.githubusercontent.com/71660964/95971353-6532e800-0e11-11eb-8d3e-ed87b7aae66e.png)

###  Inspeccionando cambios

```sh
$ git diff
```

```sh
$ git log --oneline
$ git dif 23f71bf bdf7dcd

```
ahora vemos la diferencia entre el mismo archivo . Uno está en master y otro en la rama devel4

![imagen](https://user-images.githubusercontent.com/71660964/95972503-d1621b80-0e12-11eb-95bb-7a6edc9b98b8.png)
También puedo ve un commit de esta manera
```sh
$ git show <número>

```
![imagen](https://user-images.githubusercontent.com/71660964/95972779-26059680-0e13-11eb-9476-db8d4282e081.png)

Ahora vamos a realizar otro cambio en master del archivo index.html para generar un conflicto

![imagen](https://user-images.githubusercontent.com/71660964/95973174-97dde000-0e13-11eb-93dc-ca20680c3e9b.png)
![imagen](https://user-images.githubusercontent.com/71660964/95973205-a0361b00-0e13-11eb-8dbb-bb644b50ed2a.png)
![imagen](https://user-images.githubusercontent.com/71660964/95973311-c3f96100-0e13-11eb-9854-b68d1fc4978a.png)
Aquí vemos el confilicto-> 
![imagen](https://user-images.githubusercontent.com/71660964/95973609-2f433300-0e14-11eb-9287-a707232e8cae.png)
Nos quedamos con el cambio de la rama-> 
![imagen](https://user-images.githubusercontent.com/71660964/95973685-471ab700-0e14-11eb-9282-99c3d13323a7.png)
Hacemos un commit y subimos a GitHub
![imagen](https://user-images.githubusercontent.com/71660964/95973927-919c3380-0e14-11eb-8864-f01b5f7488af.png)
![imagen](https://user-images.githubusercontent.com/71660964/95974083-c7d9b300-0e14-11eb-8c8a-8f23a0f3bdee.png)

Podemos ponernos sobre un commit de la rama master.
```sh
$ git checkout <numero>

```
![imagen](https://user-images.githubusercontent.com/71660964/95974366-2ef76780-0e15-11eb-8e5e-5a5173affd42.png)
```sh
$ git branch

```
![imagen](https://user-images.githubusercontent.com/71660964/95974506-59492500-0e15-11eb-96d4-69a9b9448fdc.png)
![imagen](https://user-images.githubusercontent.com/71660964/95974639-88f82d00-0e15-11eb-9d1d-1cf2e8e0c981.png)

Ahora vamos a crear una nueva rama de un commit anterior
```sh
$ git checkout <numero_commit>
$ git branch
$ git checkout -b old_version 
$ git branch
```
![imagen](https://user-images.githubusercontent.com/71660964/95974885-c6f55100-0e15-11eb-9360-4afad8d76463.png)
Hacemos un cambio en el index.htm en la rama creada anteriormente
![imagen](https://user-images.githubusercontent.com/71660964/95975617-ae396b00-0e16-11eb-8bcf-62b6746d81f6.png)

Nos quedamos con los cambios 
![imagen](https://user-images.githubusercontent.com/71660964/95975675-bf827780-0e16-11eb-8ffd-5625fa297086.png)
Decidimos revertir el cambio, ya que no nos convence -> 
```sh
$ git revert <número-commit>
```
![imagen](https://user-images.githubusercontent.com/71660964/95976177-7121a880-0e17-11eb-94e9-7d443a894270.png)
Confirmamos que cancelamos los cambios realizados
![imagen](https://user-images.githubusercontent.com/71660964/95976280-8c8cb380-0e17-11eb-8872-a4757323d814.png)

Ahora volvemos a un commit anterior, ya que los nuevos cambios no nos gustaron
```sh
$ git reset <numero_commit>
```
![imagen](https://user-images.githubusercontent.com/71660964/95976757-44ba5c00-0e18-11eb-8998-5c14f7489161.png)
![imagen](https://user-images.githubusercontent.com/71660964/95976822-569bff00-0e18-11eb-8018-9daa0e6237f3.png)
Vamos al status para ver como está todo en la actualidad y vemos el archivo index.html
![imagen](https://user-images.githubusercontent.com/71660964/95977021-9b279a80-0e18-11eb-9a42-52aaa01e4047.png)
Realizo el commit 
![imagen](https://user-images.githubusercontent.com/71660964/95977401-26a12b80-0e19-11eb-9580-1b071c729ee0.png)
Y bajo los cambio desde GitHub y subo los de mi pc
```sh
$ git pull origin master
$ git push origin master
```
![imagen](https://user-images.githubusercontent.com/71660964/95977495-3de01900-0e19-11eb-8a92-a21383477121.png)

_Ojo!! Al utilizar ....._

```sh
$ git revert
$ git resert
```
**reset -> No se debería utilizar en commits que se tengan compartidos de forma pública.**
 ### Así quedó el proyecto
```sh
$ git log --all --oneline --decorate --graph


```
![imagen](https://user-images.githubusercontent.com/71660964/95978553-a085e480-0e1a-11eb-80ba-8abfab02ac74.png)
![imagen](https://user-images.githubusercontent.com/71660964/95978910-1ee28680-0e1b-11eb-9a6c-3f7ba0e54916.png)
![imagen](https://user-images.githubusercontent.com/71660964/95978614-b3001e00-0e1a-11eb-974e-0fe37ede8c51.png)