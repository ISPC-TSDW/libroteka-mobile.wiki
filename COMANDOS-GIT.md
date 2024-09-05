# Como crear las ramas features:
* Primero nos fijaremos en que rama estamos posicionados con el comando **git branch**.
* Segundo, si no estamos posicionados en la rama develop con el comando **git checkout develop** nos posicionaremos.
* Tercero, en la rama develop usaremos el siguiente comando **git checkout -b <nombreRama-feature/asignacion>** ej: _Ger-feature/login_.
* Cuarto, una vez realizado las asignaciones en rama feature realizaran el siguiente conjunto de instrucciones:
> * git status
> * git add .
> * git commit -m "US001-T001/login"
> * git checkout develop ---> _Nos posicionaremos en develop_
> * git pull origin develop -->**_MUY IMPORTANTE_** traer los cambios desde el remoto de github.
> * git merge ger-feature/login --> con este comando mergeamos los cambios realizados en la rama feature a develop
> * git push origin develop --> se pushea a develop

* Quinto, para subir la rama feature a Github hacemos lo siguiente:
> * git checkout <rama-feature>
> * git push -u <rama-feature>



