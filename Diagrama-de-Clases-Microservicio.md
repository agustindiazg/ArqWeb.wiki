[[https://github.com/Nico-Strella/spring-boot-practice/blob/master/microservicio%20clases.png|alt=DER]]


El microservicio esta hecho con el Framework Spring Boot de Java. Este Framework corre por encima del framework de Spring, lo que nos permite crear, configurar y correr de una manera rápida y sencilla aplicaciones web.

Todas las clases expuestas en el diagrama de arriba estan dentro de una clase "UsuarioApplication" que spring boot usa como contenedor y donde toda nuestra aplicación se ejecuta.

Para comunicarse con la API debe utilizarse el Endpoint:

http://localhost:8080/usuario/trabajosEnviados/{id}

donde {id} corresponde al id del autor al cual se quiere acceder a su lista de trabajos enviados.

## Estructura del microservicio:

El módulo cuenta con una clase _UsuarioController_ encargado de recibir la petición cuando se accede al Endpoint mencionado.
Este posee como atributo un _UsuarioService_ al cual le comunicara que desea acceder al servicio en cuestión.
La clase UsuarioService tiene como atributo una instancia de _UsuarioDAO_, encargado de comunicarse con la base de datos por medio del EntityManager.

Spring boot cuenta con un archivo [application.properties](https://github.com/Nico-Strella/spring-boot-practice/blob/master/geolocation/src/main/resources/application.properties) donde se especifica la base de datos a utilizar (MySQL) entre otras configuraciones referidas al mismo. Distinto al Sistema general donde esto se encuentra especificado en el [persistence.xml](https://github.com/AgussDiaz28/ArqWeb/blob/master/src/main/java/META-INF/persistence.xml), además que no hace falta especificar las entidades a persistir, puesto que spring boot sabe darse cuenta sólo por medio de anotaciones.
