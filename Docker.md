## Comandos mas utilizados para administrar imagenes docker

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

### Capas - estructura base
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

## Comandos para administrar contenedores Docker desde la CLI Uso: docker container COMANDO

- docker container cp => Copiar archivos y carpetas entre el contenedor y el sistema local de archivos
- docker container create => Crea un nuevo contenedor
- docker container exec => Ejecutar un comando en un contenedor en ejecución
- docker container inspect => Muestra información detallada de los contenedores
- docker container kill => Eliminar contenedores en ejecución
- docker container logs => Obtiene los logs de un contenedor
- docker container ls => Listar los contenedores
- docker container pause => Pausa todos los procesos dentro de un contenedor
- docker container port => Lista la asignación de puertos
- docker container prune => Elimina todos los contenedores detenidos
- docker container rename => Renombrar un contenedor
- docker container restart => reiniciar un contenedor
- docker container rm => Eliminar un contenedor
- docker container run => Ejecutar un comando en un nuevo contenedor
- docker container start => inicia un contenedor detenido
- docker container stats => Muestra estadisticas en vivo del uso de recursos
- docker container stop => Detener un contenedor
- docker container top => Mostrar los procesos en ejecución de un contenedor

## Qué es un Volumen

Un Volumen es una carpeta en el sistema de ficheros del Docker Host y son capaces de sobrevivir al ciclo de vida normal del contenedor.
permite realizar backup y restar de una app.

Tipos de Volumenes
1 Data volumes
 - Anonymous data volumes
 - Named data volumes
2 Mounted volumes

## Comandos para administrar volú,emes Docker desde CLI
Uso: docker volume COMMANDO

- docker volume create => Permite crear un volumen
- docker volume inspect => Permite mostrar información detallada de los volumenes
- docker volume ls => Permite listar los volumenes
- docker volume prune => Permite eliminar todos los volúmenes no utilizados
- docker volume rm => Permite eliminar volúmenes.

## Redes Docker
Para poder comunicar los contenedores entre ellos se debe habiliar una red Docker

### Principales Tipos de Redes

1. Brigde => proporciona una red interna en el host a travéz de la cual los contenedores se pueden comunicar. Las direcciones IP asignadas en esta red no son accesibles desde fuera del hot. La red "bridge" es la red por defecto de Docker.
2. HOST => en esta red el contenedor comparte su namespace de red con el host, lo que se traduce en un mejor rendimiento ya que elimina la necesidad de NAT, pero esto tambien provoca conflictos de puertos. Por lo tanto, el contenedor tiene acceso a todas las interfaces de red del host.
3. OVERLAY => utiliza los túneles de red para la comunicación de contenedores en diferentes hosts. Esto permite que dos contenedores que etén en hosts diferentes se comporten como si se encontraran en el mismo host, ya que hacen túneles de subredes de un host a otro.

Este tipo de red es la utilizada en la orquestación de contenedores distribuidos en diferentes hosts.
4. NONE =>Es sencillamente que el contenedor no tiene interfaz de red, aunque si que tiene interfaz de loopback. Este modo se utiliza para contenedores que no utilizan la red, como pueden ser contenedores para pruebas que no necesiten comunicación externa o contenedores que pueden sejarse preparados para ser conectados a una red posteriormente.


### Comandos para administrar redes Docker desde la CLI uso: docker network COMANDO

- docker network  connect => Permite conectar un contenedor a una red
- docker network create => Permite crear una red
- docker network disconnect => Permite desconectar un contenedor de una red
- docker network inspect => Permite mostrar información detallada de las redes
- docker network ls => Permite listar las redes
- docker network prune => Permite eliminar las redes no utilizadas
- docker network rm => Permite remover una red.


## Registro Docker
 Registro Docker o "Docker Registry" es un repositorio de artefactos donde podemos almacenar imágenes de Docker.

Docker Inc. ofrece un servicio de Registry que solemos usar a diario: Docker Hub. Este servicio se ofrece como SaaS y tiene una capa de uso gratuita.

- Antes de desplegar una imagen al Registro o Docker Hub, es necesario diferenciar una construcción de otra. Sigueindo el concepto de versiones, Docker añade un nuevo concepto llamado eqiquetas (tags).

Por defecto la etiqueta de cada imagen al realizar el proceso de construccion es **latest**
 - 3.0 (Current)
  - docker pull mcr.microsoft.com/dotnet/core/aspnet:3.0
 - 2.1 (LTS)
  - docker pull mcr.microsoft.com/dotnet/core/aspnet:2.1

### Comandos para administrar el registro Docker desde la CLI uso => docker registry comando

- docker registry events => Permite listar los eventos del registro
- docker registry history => Permite visualizar el historial de imágenes del registro
- docker registry info => Premite mostrar información de un registro
- docker registry inspect => Permite inspeccionar imágenes del registro
- docker registry joblogs => permite mostrar información de la lista de trabajos del registro
- docker registry jobs => Permite listar los trabajos del registro
- docker registry ls => Permite listar las imágenes del registro
- docker registry rmi => Permite eliminar una imagen del registro



