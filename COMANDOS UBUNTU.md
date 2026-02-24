# **COMANDOS LINUX**

## -VIRTUALIZACION

 

Shell: es el amiente de trabajo en donde te permite interactuar con el sistema operativo. (lineal de comandos)

$(es el usuario)- root

\#(administrador/root)

ante de estos signos viene el prompt, en este te da información, como el usuario el lugar en donde estas, etc.





$ls /      (para listar o ver los archivos y carpeta).



$ls - l /      (significa formato largo, es decir nos da los archivos de carpeta con mayor información del contenido)               {con la diagonal es para las carpetas origen



$la - la /     (la "a" es de archivos ocultos, un archivo oculto en Linux inicia con ".")



$pwd       (para saber en que carpeta estamos trabando)



$ls -a          (para archivos ocultos en la carpeta en la que estamos)



$"comando"  --help  (nos da ayuda de los comandos más utilizados con opciones)



$man "comando"      (el manual del comando)



$q                  (para salir al prompt)



$clear              (limpiar pantalla)



lib o lib64 (carpeta para archivos de librerías)

opt (aplicaciones que no necesiten librerías)



$sudo           (para dar permisos de administrador)



etc (ARCHIVOS DE CONFIRACION)



#### **CREAR UN ARCHIVO**

\#touch   (para crear el archivo)

#### **CREAR DIRECTORIOS O CARPETAS**

\#mkdir "nombre del directorio"



*se puede crear una rama de un árbol en ese directorio, es decir un directorio donde dentro hayan directoriooos*



\#mkdir direcotior/otrodirectorio



\#tree         (para ver el árbol de los directorios) (para que jale el tree se hace: sudo apt update, sudo apt upgrade y sudo apt install tree)



\#mkdir -p      (crea todos los directorios de la ruta que pongas)



\#rm            (borrar archivos y/o directorios)



\#rmdir         (borra solo carpetas vacías)



\#rm -r directorio            (va a borrar todo lo que hay en un directorio)



\#mv            (para cambiar de posición un archivo o carpeta)



\#touch         (crea archivos vacíos)



**cambiar de nombre**

\#mv direcotrio/otrodirectorio directorio/cambioDeNombre               (se pone la ruta con el ultimo archivo al que se le quiere cambiar el nombre, y se vuelve a poner con el nombre

                                                                       y se vuelve a poner la ruta pero esta vez con el nombre en el que se cambia)

para mover un archivo seria algo asi:

\#mv anime/romance/accion anime/ciencia-ficción/  (aquí se mueve accion a ciencia ficción)



**COPIAR ARCHIVOS**

\#cp -r   (copiar archivos o directorio)

es lo mismo que mv, copeas con la ruta de origen y luego la ruta de donde o pegarass



\#echo "hola mundo" > archivo.txt  (con ">"crea un archivo y escribe lo de comillas, también borra y crea lo que tienes)



\#echo "hola mundo" >> archivo.txt  (con este agregas contenido y no se borra el contenido. y si no existe lo crea y agrega)



\#nano "archivo.txt"     (es un editor de texto)



**LINEAS DE ARCHIVOS**

\#head        (muestra las primeras 10 líneas del archivo)

\#head -5     (muestra las primeras 5 líneas)



\#tail        (muestra las ultimas 10 líneas del archivo)

\#tail -5     (muestra las ultimas 5)

\#tail -f     (muestra las nuevas líneas, crecimiento en líneas del archivo)



\#free        (muetra la capicidad de la ram que tiene disponible pero el bites)

\#free -h     (muestra la capacidad de la memoria ram que tiene disponible-en este si es mas fácil de leer)



\#df          (espacio en disco libre)

\#df -h       (memoria disponible fácil de leer)



\#uname       (que Linux tienes)

\#uname -a    (toda le info del kernel, distribución, arquitectura, etc -DEL LINUX)



\#lscpu       (Info del cpu)

\#lscpu       ()



\#top         (procesos que se ejecutan, información de ellos, a tiempo real)

\#htop        (lo mismo pero con colores xd)



\#ps          (procesos)

\#ps aux      (toda la información de los procesos, en ese momento)



\#ip a        (para ver la info de las interface de red)



*6553500(cantidad de puertos que puede tener una ip)*



\#if config   (es casi lo mismo que ip a, se instala)  "sudo apt install net-tolos"



\#ping        (verificar si el host al que apunto esta activo)



\#grep        (ayuda a buscar líneas de texto de un archivo)

\# |  (pipe)  (divide dos comandos el comando de la derecha manda su resultado al de la izquierda y hace lo que tiene que hacer con los resultados que dio el primer comando)

















 

