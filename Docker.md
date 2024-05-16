Comandos mas utilizados para administrar imagenes docker

- docker image build => Construye una imagen desde un Dockerfile
- docker image history => Mostrar el historial de una imagen
- docker image inspect => Mostrar información detallada de una imagen
- docker image ls => Listar imagénes
- docker image prune => Elimina imágenes no utilizadas.
- docker image pull => Obtener una imagen desde un repositorio
- docker image push => Enviar una imagen a un repositorio
- docker image rm => Eliminar imágenes
- docker image tag => Crear una etiqueta en la imagen

Que es un dockerfile?
- es un archivo de texto que consta de todos los comandos para que el usuario pueda llamar a la CLI para crear una imagen
- Son archivos portátiles que pueden compartirse, almacenarse y actualizarse según sea necesario.
- Las imágenes se componene por N capas, el detalle de las capas se especifican en el archivo DockerFile

Capas - estructura base
1 FROM => Que sistema operativo voy utilizar
2 COPY => Agregamos archivos desde un directorio
3 RUN => Construimos la aplicación 
4 CMD => Especificamos el comando a ejecutar en el contenedor

5 MAINTAINER => Establecer autor de la imagen
6 EXPOSE => Informa los puertos por los que escucha el contenedor
7 ENV => Permite establecer variables de entorno
8 ADD => Permite copiar archivos al filesystem de la imagen
9 ENTRYPOINT => Permite iundicar que el contenedor se ejecutara como un ejecutable
10 WORKDIR => permite establecer el directorio de trabajo

CLI => Linea de comandos



