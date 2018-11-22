[[https://github.com/AgussDiaz28/ArqWeb/blob/master/diagrama%20de%20sistema.png|alt=DER]]


## Esqueleto del Sistema


El sistema, programado en el lenguaje de programación Java, cuenta con las siguientes librerias y configuraciones:

* **Jersey:**
  * Framework proveedor de la API JAX-RS de java para la creacion de Servicios Web REST, utiliza Jackson.
* **Jackson:**
  * Proveedor de JSON.
* **Hibernate:**
  * Herramienta de mapeo objeto-relacional (ORM) y proveedor de la API JPA de java, añade una capa de abstracción a la conexión con la base de datos,
* **MySQL:**
  * El driver JDBC (Java Database Conectivity) ha sido configurado para utilizar MySQL como sistema de gestión de base de datos.

En el archivo [persistence.xml](https://github.com/AgussDiaz28/ArqWeb/blob/master/src/main/java/META-INF/persistence.xml) se especifica el driver de la base de datos a utilizar (MySQL), asi como rutay credenciales de acceso. Además se declaran las entidades que luego hibernate se encargara de persistir.

El archivo [web.xml](https://github.com/AgussDiaz28/ArqWeb/blob/master/WebContent/WEB-INF/web.xml) tiene la configuración que le indica a Jersey donde se encuentran los controladores y cual es el Endpoint principal para comunicarse con la api, la cual es http://localhost:8080/ArqWeb/api/

El controlador mas importante, responsable de comunicarse con los servicios indispensables, es: UsuarioController.

Sus Endpoint y servicios más característicos son:

* **UsuarioController:**
  * **Path:** http://localhost:8080/ArqWeb/api/usuario/
  * **Servicios:**
    * **/:** devuelve todos los usuarios (autores y revisores).
    * **/{id}:** devuelve un usuario con id = _{id}_, donde "_{id}_" es un número entero.
    * **/trabajosEnviados/{id}:** devuelve los trabajos enviados por el usuario con id = _{id}_.
    * **/asignar/{idUsuario}/{idTrabajo}:** asigna al usuario con id = _{idUsuario}_ el trabajo con id = _{idTrabajo}_.
    * **/aceptar/{idUsuario}/{idTrabajo}:** el usuario con id = _{idUsuario}_ acepta el trabajo con id = _{idTrabajo}_ _(siempre y cuando a este se le haya asignado previamente el trabajo, es decir, debe existir en su "cola de trabajos pendientes" explicado en el [Resumen](https://github.com/AgussDiaz28/ArqWeb/wiki/Resumen))_.
    * **/trabajosRevisados/{id}:** devuelve todos los trabajos que estan siendo evaluados actualmente, es decir, aquellos que han sido aceptados luego de haber sido asignados.
    * **/trabajosRevisados/{id}/{fechaInicio}/{fechaFin}:** igual que el anterior pero con la condición extra de que la fecha de los trabajos este entre el rango especificado con_ {fechaInicio}_ y _{fechaFin}_.

Al poner en marcha el servidor, el sistema es desplegado por Tomcat como un servlet y asi es como el sistema se ejecuta.

## Flujo del sistema:

Cuando el cliente hace la consulta a la API a travez de alguno de los Endpoint especificados el flujo es el siguiente:

1. Jersey busca el controlador que maneje el Endpoint especificado
2. Una vez lo encuentra, el controlador llama al servicio que se encuentra en el DAO correspondiente
3. Mediante consultas JPQL (Java Persistence Query Language) Hibernate trae de la base de datos la información solicitada y hace el mapeo de las tablas de la base de datos con las entidades especificadas a través del EntityManager.
4. Una vez hecho esto, el DAO devuelve la entidad (o lista de entidades) al controlador quien, utilizando Jackson, devuelve un JSON que el cliente, finalmente, recibe.






