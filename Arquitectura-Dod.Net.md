

![image](https://github.com/afalarcon/.Net-General/assets/65568430/173b79f0-ba1f-479d-9adc-fafe9ee1c319)

### Diseño de la arquitectura
El diseño de arquitectura juega un rol muy importante en el ciclo de vida de la aplicación, esto puede garantizar el exito de los proyectos.

Durante el proceso de diseño de la Arquitectura se tratan y deciden temas importantes con la finalidad de crear un arquetipo o una plantilla básica de nuestra aplicación, deberiamos resolver las siguientes inquietudes.

- Qué tipo de aplicación se va a construir. (web, RIA, escritorio, etc.)
- Qué estructura lógica va a tener la aplicación (N-capas, Copmponentes. etc)
- Qué estructura física va a tener la aplicación (Cliente/Servidor, N-Tier, etc)
- Qué riesgos hay que afrontar y cómo hacerlo.(Seguridad, Rendimiento, Interoperabilidad, Mantenibilidad, etc)
- Qué tecnologías vamos a usar (ECF, WPF, Web Api, Dapper, Entity Framework,.Net Core, JWT, etc)

### Requisitos Previos
- Casos de uso o historias de usuario
- Requisitos funcionales y no funcionales
- restricciones tecnológias y de diseño en general
- Entorno de despliegue propuesto.

### Etapas del Proceso
1. Identificar los objetivos de la iteración
2. Seleccionar los casos de uso importantes
3. Realizar un esquema de la aplicación
4. Identificar los principales riesgos.
5. crear arquitecturas candidatas.

![image](https://github.com/afalarcon/.Net-General/assets/65568430/30f0fc00-3042-4504-ad75-a722236b05ce)

### Seleccionar los casos de uso arquitecturalmente importantes
- Lo importante que es el caso de uso dentro de la lógica de negocio.
- El desarrollo del caso de uso implica un desarrollo importanbte de la Arquitectura.
- El desarrollo del caso de uso implica tratar algún requisito de calidad.
- Lo que se adapte el caso de uso a los objetivos de la iteración

### Realizar un esquema de la aplicación
- Aplicaciones para dispositivos móviles
- Aplicaciones de escritorio.
- Servicios.
- Aplicaciones web, SPA, etc

### Identificar los principales riesgos y definir una solución
¿Como identificar los riesgos de la arquitectura?
Con el entendimiento de los requisitos no funcionales

### crear arquitecturas candidatas
 criterios
- ¿Que funcionalidad implementa?
- ¿ Que riesgos mitiga?
- ¿ Cumple las restricciones impuestas por el cliente?
- ¿ Que cuestiones deja al aire?


--------------------------------------------------------------------------
### Desacoplamiento entre componentes
 El desacoplamiento deberia realizarse entre todos los objetos ( con logica de ejecución y dependencias) pertenecientes a las diferentes capas, pues existen ciertas capas que se deben integrar a la aplicación de una forma desacoplada.

Desacoplamiento entre componentes
![image](https://github.com/afalarcon/.Net-General/assets/65568430/d074340a-720e-42b6-be43-dc3f26083068)

### Principales Técnicas

- Inversión de control (IoC)
- Inyección de dependencias (DI)
- Interfaces de Servicios Distribuidos Para consumo/acceso remoto a capas)

El uso correcto de las técnicas, gracias al desacoplamiento que aportan, potencia los siguientes puntos:

- Posibilidad de sustitución, en tiempo de ejecución, de capas/módulos actuales por otros diferentes ( con mismos interfaces y similar comportaminto), sin que impacte a la aplicación.
- Posibilidad de uso de STUBS/MOLES y MOCKS en pruebas unitarias.

![image](https://github.com/afalarcon/.Net-General/assets/65568430/93d8f416-081e-4ba8-ad69-656986e276d7)


### Patrón de Inversión de Control(IOC)
Consiste en delegar a un componente o fuente externa, la funcion de seleccionar un tipo de implementación concreta de las dependencias de nuestras clases. en definitiva, este patrón describe técnicas para soportar una arquitectura tipo "pug-in".

## Patrón Inyección de Dependencias (DI)
Tipicamente el "Contenedor Di" es proporcionado por un framework externo a la aplicación ( Como Unity, CastleWindsor, Spring.Net, etc) por lo cual en la aplicación tambien se utilizara inversion de control al ser el contenedor (almacenado en una biblioteca) quien invoque el código de la aplicación.

las técnicas de inyección de instancias de objetos son:
-Inyección de interfaz, inyección de construtor.
- Inyección de propiedad (setter) e inyección de llamada a método
![image](https://github.com/afalarcon/.Net-General/assets/65568430/4718d7c9-e021-4362-b23e-bcb6043935a2)

![image](https://github.com/afalarcon/.Net-General/assets/65568430/e213bd85-3cd3-4f3c-bf9d-b4c167eb2de9)

### Conceptos de Capas "Layers" & Niveles "Tiers"
Para entender mejor la separación 

![image](https://github.com/afalarcon/.Net-General/assets/65568430/3427722f-0651-4115-9bf8-9a18cc3adfc2)

### Consideraciones relativos a Pruebas

![image](https://github.com/afalarcon/.Net-General/assets/65568430/1b94e791-9b6a-4f2e-9430-9eab5182727b)

#### Principios de Diseño Solid

![image](https://github.com/afalarcon/.Net-General/assets/65568430/25a3a83a-f9c7-4c36-b227-26f41a681f68)

### Principio de Única Responsabilidad
![image](https://github.com/afalarcon/.Net-General/assets/65568430/bb88512d-73a7-4744-9504-b084938ea775)

#### Principio Abierto Cerrado
![image](https://github.com/afalarcon/.Net-General/assets/65568430/a48be8ef-18f4-4b99-bb16-0e83d761f384)

#### Principio de Sustitución de Liskov
![image](https://github.com/afalarcon/.Net-General/assets/65568430/d73946a2-9834-48c5-a856-020e583bad48)

#### Principio de Segregación de Interfaces
![image](https://github.com/afalarcon/.Net-General/assets/65568430/321858d5-3d92-4720-96e0-925fedd7be54)

#### Principio de Inversión de Dependencias

![image](https://github.com/afalarcon/.Net-General/assets/65568430/bf20f289-dfae-4ca3-b218-fcb07b3eed19)

### Otros principios claves de diseño
![image](https://github.com/afalarcon/.Net-General/assets/65568430/ebe0ddad-b8ed-4023-99c7-a81a3fc432fd)
![image](https://github.com/afalarcon/.Net-General/assets/65568430/08ed98af-c170-43d8-8951-c6a8afca0fe3)


## Principales Estilo de Arquitecturas

- n Niveles - arquitectura tradicional para aplicaciones empresariales.
- Web-Cola-Trabajo: es adecuada para dominios relativamente sencillos con algunas tareas que consumen muchos recursos.
- Microservicios: se compone de muchos servicios pequeños e independientes. cada servicio implementa una sola función empresarial . los servicios están acoplados de forma flexible y se comunican a través de contratos de Api.
Una arquitectura de microservicios es más compleja a la hora de compilar y administrar. -> Cultura DevOps
-CQRS => Segregación de responsabilidades de consultas y comandos, separa las operaciones de lectura y escritura en modelos independientes. Esto permite aislar las partes del sistema que actualizan los datos de las partes que leen los datos.
Se deberia tenerlo en cuenta para dominios colaborativos en los que muchos usuarios acceden a los mismos datos.

-Arquitectura basada e3n Eventos: Usa un modelo de publicación -suscripción (pub-sub), en el que los productorres publican eventos y los consumidores se suscriben a ellos. Los productores son independientes de los consumidores y estos, a su vez, son independientes entre si. Se deberia tenerlo en cuenta para aplicaciones que consumen y procesan un gran volumen de datos con una latencia muy baja.


### Definicion de Arquitectura Orientada al Dominio (DDD)

![image](https://github.com/afalarcon/.Net-General/assets/65568430/0bb11bab-9102-4f18-97d8-8b2a8c4c4d64)


#### Microservicio (DDD)

![image](https://github.com/afalarcon/.Net-General/assets/65568430/c2af7568-4aea-47bd-8c5c-9ce9407b29b7)

![image](https://github.com/afalarcon/.Net-General/assets/65568430/4ccddece-928a-4343-aa90-111a00aa87a0)

### Niveles en Microservicios de DDD
![image](https://github.com/afalarcon/.Net-General/assets/65568430/cf250984-309b-41c5-8d30-72440d098223)

-Nivel de Aplicación => van todas las cuestiones tecnicas captura de exceptiones tranformacion de objetos por DTO principal invocar los niveles inferiores
![image](https://github.com/afalarcon/.Net-General/assets/65568430/b828a067-34c2-4cd4-8b35-d5bd9b4e2014)

- Nivel de Modelo de Dominio
![image](https://github.com/afalarcon/.Net-General/assets/65568430/2c6d3f97-5709-4800-96eb-caf1ff6a558e)





