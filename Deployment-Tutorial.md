**Para correr el sistema favor de seguir las siguientes instrucciones:**

1. Clic derecho al proyecto general > Run as > Tomcat
2. Probar hacer un GET cualquiera (ejemplo: http://localhost:8080/ArqWeb/api/usuario/1).
   1.  fallará, esto debido a que en el [persistence.xml](https://github.com/AgussDiaz28/ArqWeb/blob/master/src/main/java/META-INF/persistence.xml) se especificó que se cree la base de datos al correr el servidor. La primer consulta siempre borra la base de datos (solo la primera).
3. Ejecutar el mainTest.java (Clic derecho > Run as > TestNG).
   1. Esto creada la base de datos.
4. A esta altura deberian haber pasado los 19 test. Una vez hecho esto, ejecutar el restTest.java.

**Para probar el microservicio:**

1. Primero hacer los pasos descriptos anteriormente.
2. En el paquete com.packt.microservices, clic derecho a UsuarioApplication > Run as > Spring Boot App
3. hacer un GET > http://localhost:8080/usuario/trabajosEnviados/1 (solo el usuario 1 es autor de trabajos segun los test realizados)