### GIT COMANDOS Y ESTRUCTURA        x = NOMBRE

# AYUDAS
git help
clear (borrar todo)
git config --global core.abbrev (#N5 de digitos q quiero) para un repertorio GRANDE
git init  (iniciar git en nuestro repertorio)
touch (crear archivo.txt)
# Ingresar/ moverme
Cd (x):
cd (nombre)
cd ../ (retorceder)
cd ..

## Crear directorio
mkdir (x) (crea carpeta)
rmdir (x) (borra carpeta)

# Ver estado o informacion de Area de trabajo
git status 
git status -s

# Agg Archivos 
git add (nombre Archivo) # Si quiere agregar uno a uno 
o 
git add .   # Si quiere agreagar todos en un comit 

# Ver q hay en la carpeta/ Ocultos
ls
ls -a

# Ver informacion del manipulador
ll

# ENTRAR A VISUAL STUDIO
code . (abir visual estudio)

# REMOVER ARCHIVO
git rm --cached (archivo)

# HACER UN COMMIT
git commit -m (mensaje corto) -a

# SUBIR ARCHIVO A GIT HUB
git push -u origin master (cambia el nombre dependiendo de la rama)

# VER EL REPOSITORIO DESTINADO
git remote -v 

# COLOCAR DIRECCION DE UN REPOSITORIO
git remote add origin (enlance de Github)

# SALTARSE LA PREPARACION Y CREAR TODO EN UN COMMIT 
git commit -a


# 2 RESTORE : CHECKOUT : OTROS
# Eliminar archivo y recuperarlo
rm (nombre) Delete
git restore (nombre)

# CAMBIOS EN EL AREA DE TRABAJO Y ULTIMA VERSION SIN HABERSE SUBIDO
git checkout (nombre)  ME DA LA ULTIMA VERSION SI NO SE A SUBIDO, SI SE SUBIO NO ME VA DAR CAMBIOS

# CAMBIOS YA EN EL AREA DE PREPARACION
git reset --hard

# CAMBIAR NOMBRE DE ARCHIVO
git mv (ancient name)  (new name)

# GIT DIFF
git show (nombre)  (me va mostrar la informacion del commit)
git diff --staged  (me va mostrar la informacion del commit comparada al area de trabajo)
git diff (nombre) (nombre)      Comparacion de archivos
git diff --name-only (nombre) (nombre)        Va mostrar los archivos q cambiaron name
git diff --world-diff (name) (name)           Va mostras cambios pero a nivel lineas (contenido)

# VER LAS DIFERENCIAS ENTRE LOS COMMITS
git log (identificacion del commit) (forma extensa)
git log --oneline (forma simplificada)

# Modificar el ultimo commit
git --amend 

# UBICARME EN EL 3 COOMITS PARA MODIFICICARLO
git rebase -i head~3   PICK SE REMPALZA POR (EDIT) (# del commits q quiero modidificar)
git --amend (cambio el conetenido, Me va borrar los commits del tercer para arriba)
git rebase --continue (para q me devuelva mis 2 commits borrados y quede modificado el tercero)

# Desasher un commit
git reset --soft (refrencia)

# Para desasher en mayoria
git reset --soft head~ (en orden de arriba a abajo)


# RAMAS / BRANCH
git branch (me muestra la ramas creadas)
git branch (nombre de la rama)
git checkout (Restaurar archivos anteriores o ir al ultimo commit)
git switch (Moverme a la rama q voy a trabajar)

# INRESAR A LA RAMA DIRECTAMENTE Y ELIMINAR UNA RAMA
git switch (Nombre de la rama) Para salir y cambiar de rama
git switch -c (nombre la rama) acceso directo ya a la rama
git branch -d (nombre la rama) Borrar la rama

# MODIFICAR NOMBRE DE LA RAMA
git branch -m (nombre de la rama) (Nuevo nombre) SI ESTOY EN LA RAMA OFICIAL estoy en rama 1 quiero cambiar el name de la rama 2

git branch -m (nombre q quiero cambiar) ESTA ES ESTANDO EN LA RAMA

(RAMA PRINCIPAL) git merge (nombre de la rama funcional creada)
(SI ME EQUIVOQUE EN LA FUSION) git reset --hard (referencia/ ID)

# Traer cambios para cuando bajo un repertorio a mi area de trabajo 
git pull --rebase origin master

# PARA BORRAR UN ARCHIVO SUBIDO DEL SERVIDOR
1 git rm (nombre del archivo)
2 git commit -m "eliminar el archivo"
3. git push origin (master)


# PARA CLONAR UN REPERTORIO A MI AREA DE TRABAJO
1 creamos una carpeta para bajar el repertorio
2 git clone (enlace copiado de CODE del repertorio)

# ALIAS PARA GIT
1. git config --global alias.(log-mejorado) "comando" (nombre opcional del alias)


# A partir de ahora, cuando quiera comunicarme con GitHub desde esta carpeta, utiliza esta nueva dirección
git remote set-url origin (enlace del repertorio)

# TEMAS PARA APRENDE A OCUPAR
GIT STASH
GIT STASH POP
CHERRY-PICK
REBASE Y SQUASH