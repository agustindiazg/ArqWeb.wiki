# Trabajo Práctico Arquitectura Web TUDAI
## Sistema de CACIC


### **Contexto:**
El sistema de CACIC permite, a grandes rasgos, almacenar _Usuarios_ y _Trabajos_. Dichos Uusarios pueden ser _Autores_ o _Revisores_ de trabajos.

Estos trabajos se asignan como _trabajos de investigacion_, en caso del usuario ser un _autor_, o bien, como _trabajos a evaluar_, en caso del usuario ser un _revisor_.

Los trabajos se dividen en 3 categorias:
* Póster
* Artículo
* Resumen

Tanto los usuarios como los trabajos tienen declaradas _Palabras claves_. Estas palabras clave pueden ser definidas como tema de experto o no, en dicho caso serian palabras de tema general.

La coleccion de palabras clave declaradas en un trabajo definen los temas tratados en el trabajo, mientras que en los usuarios define los temas de los cuales se tiene conocimiento (y que a su vez define si el usuario es experto o no.


Un revisor solo puede ser candidato a evaluar aquellos trabajos en los que haya declarado conocimiento en todos los temas del trabajo, especificados en sus palabras claves. Para el caso de los pósters, basta que el evaluador tenga conocimiento en una de las palabras clave del póster. 

Cuando a un revisor se le asigna un trabajo a evaluar, esta es enviada a una "cola de trabajos pendientes" donde luego puede decidir si aceptar o rechazar, teniendo en cuenta que solo puede aceptar un máximo de 3 trabajos a evaluar.
