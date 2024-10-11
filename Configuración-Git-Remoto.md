Comandos para configurar repositorio remoto y conexión de Git a GitHub:

1. Abrimos Git Bash

2. Nos posicionamos dentro con cd en la carpeta que contendrá el repositorio

`Dani@PORTATIL_DANI MINGW64 ~
$ cd c:/pruebaGit
`

3. Inicializamos el repositorio

`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit
$ git init
Initialized empty Git repository in C:/pruebaGit/.git/
`

4. Configuramos el usuario

`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)
$ git config user.name "DaniCabreraDev"
`

5. Configuramos el email

`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)
$ git config user.email "danicabreradev@gmail.com"
`

6. Añadimos el repositorio remoto de GitHub

`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)
$ git remote add origin "https://github.com/DaniCabreraDev/pruebaGit.git"
`

Y ya tenemos conectado nuestro repositorio local al repositorio remoto de GitHub