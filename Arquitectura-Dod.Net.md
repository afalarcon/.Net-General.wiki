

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

