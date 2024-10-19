Comandos para añadir archivos a un repositorio Git

Nos posicionamos sobre el repositorio local:
```
`Dani@PORTATIL_DANI MINGW64 ~`
`$ cd c:\pruebaGit`
```

Comprobamos el estado del repositorio:
```
`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)`
`$ git status`
`On branch master`
`Your branch is up to date with 'origin/master'.`

`Untracked files:`
  `(use "git add <file>..." to include in what will be committed)`
        `Prueba.txt`

`nothing added to commit but untracked files present (use "git add" to track)`
```

Para agregar un archivo a un repositorio Git, debes usar el comando git add.
```
`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)`
`$ git add Prueba.txt`
```
Con esto se agrega automáticamente y provisionalmente nuestro archivo al repositorio.

Una vez que hayas agregado un archivo a un repositorio Git, debes confirmar los cambios.
Para confirmar los cambios en un repositorio Git, debes usar el comando git commit.
Se usa el comando `git commit` seguido de `-m` y un mensaje para este commit de confirmación `"Mensaje de confirmación"`
```
`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)`
`$ git commit -m "Mensaje de confirmación"`
`[master 2c62828] Mensaje de confirmación`
 `1 file changed, 0 insertions(+), 0 deletions(-)`
 `create mode 100644 Prueba.txt`
```

Una vez que hayas confirmado los cambios en un repositorio Git, puedes enviar los cambios a un repositorio remoto.
Para enviar los cambios a un repositorio remoto, debes usar el comando git push.
Se usa el comando `git push` seguido de `-u` seguido del nombre del repositorio por defecto `origin` y la rama en este caso es la rama principal que se llama `master`
```
`Dani@PORTATIL_DANI MINGW64 /c/pruebaGit (master)`
`$ git push -u origin master`
`Enumerating objects: 4, done.`
`Counting objects: 100% (4/4), done.`
`Delta compression using up to 8 threads`
`Compressing objects: 100% (2/2), done.`
`Writing objects: 100% (3/3), 290 bytes | 290.00 KiB/s, done.`
`Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)`
`To https://github.com/DaniCabreraDev/pruebaGit.git`
   `73d3f4f..2c62828  master -> master`
`branch 'master' set up to track 'origin/master'.`
```
Con esto ya tenemos nuestro repositorio actualizado.



