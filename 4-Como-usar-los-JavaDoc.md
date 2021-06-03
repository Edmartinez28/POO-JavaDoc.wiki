# Como usar los JavaDoc

Sirven usando ciertas reglas especificas de escritura para poder crear los JavaDocs.

Estos están delimitados por los signos  /***……* */ como limites para la escritura de los comentarios de documentación. Estas documentaciones a partir de los comentarios funcionan gracias al JDK que genera el API a partir de los comentarios. 

*Para ello puede generar 4 tipos diferentes de archivo:*

* **Para clases:** contienen comentarios de clase, interfaz, campo, constructor y método.
* **Para paquetes:** Son descripciones de los paquetes  
* **Para descripción general:** hace una descripción sobre varios conjuntos de paquetes 
* **Para archivos sin procesar:** incluye datos multimedia, código de muestra, archivos de distinto tipo, etc.
 

Para hacer uso de esto debemos saber como escribirlos por lo que se sigue la siguiente estructura:
Los comentarios de documentación o JavDoc se deben escribir antes de comenzar una clase, método, constructor. *Para ello dentro de los comentarios se subdivide en dos partes:*

* **Primera Parte:** Es una descripción lo más breve posible pero que deje en claro sobre que trata o cómo funciona la clase, método, constructor, etc. La cual debe ir al inicio antes de la segunda parte.
* **Segunda Parte:** Es la que procede a la descripción, que son las etiquetas de bloque las cuales tienen funciones especificas para referenciar distintos componentes. Según convenciones de etiquetas se ha determinado un orden para las etiquetas:
 

Orden de etiquetas
Incluya etiquetas en el siguiente orden:

> **@author** (solo clases e interfaces, obligatorio)
>
> **@version** (solo clases e interfaces, obligatorio)
>
> **@param** (solo métodos y constructores)
>
> **@return** (solo métodos)
>
> **@exception** (@throws es un sinónimo)
>
> **@see**
>
> **@since**
>
> **@serial** (o @serialField o @serialData)
>
> **@deprecated**


***Esta es la estructura que se debe seguir para escribir los comentarios de documentación Java.***