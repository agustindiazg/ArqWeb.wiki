[[https://github.com/AgussDiaz28/ArqWeb/blob/master/componentes%20y%20estructura.png|alt=DER]]

El Sistema de CACIC se compone de una API REST programada en java. 


El Cliente hace una petición por protocolo HTTP al sistema y dependiendo el Endpoint esta es recibida por el controlador correspondiente; encargado de invocar el servicio requerido y el cual se comunicará con el DAO necesario para hacer la consulta a la base de datos.

