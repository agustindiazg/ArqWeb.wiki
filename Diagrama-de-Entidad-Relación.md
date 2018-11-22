[[https://github.com/AgussDiaz28/ArqWeb/blob/master/der.PNG|alt=DER]]

Diagrama que refleja como las entidades son persistidas en la base de datos mostrando sus atributos y como las entidades se relacionan entre sí.

Los Usuarios:
* pueden ser evaluadores y/o autores.
* pueden aceptar un máximo de 3 trabajos.
* poseen palabras clave que determinan los temas que conocen y que, a su vez, estos definen si su conocimiento es expero o general.
* los usuarios tienen asignado un lugar de trabajo. Un usuario no puede evaluar un trabajo del cual un compañero es autor.

Los trabajos:
* tienen definido que tipo de trabajo es (Póster, Artículo, Resumen).
* poseen palabras clave que determinan los temas o áreas a las que el trabajo pertenece.

Cada calificación registra que trabajo se calificó, quién lo hizo y que nota le puso.