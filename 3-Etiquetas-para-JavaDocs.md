**LISTA DE ETIQUETAS DE JAVADOC**

| ETIQUETA|DESCRIPCION|SINTAXIS|
| -----| ------ |----|
| @autor|Lo que hace esta etiquta es poner el nombre del autor |@autor nombre-texto|
| @código|Esta etiqueta muestra el texto en la  fuente del código sin demostrar el texto como  está señalado en HTML o etiquetas javadoc agregadas.|{@code text}|
| @docRoot|La etiqueta presenta un ruta relativa al directorio raíz del documento creado desde cualquier pagina|{@docRoot}|
| @obsoleto|La etiqueta agrega un comentario indicando que esta API ya no debe emplear.|@deprecated deprecatedtext|
| @excepción|La etiqueta grega un subtítulo Throws a la documentación creada, con el nombre de la clase y el texto de representación.|@exception class-name descripción|
| @inheritDoc|Lo que la etiqueta hace es Heredae un comentario de la clase heredable o interfaz implementable más cercana.|Hereda un comentario de la superclase inmediata.|
| @Enlace|Inserta un enlace en línea con la etiqueta de texto visible que apunta a la documentación del paquete, la clase o el nombre de miembro especificados de una clase referenciada|{@link package.class # member label}|
| @linkplain|La etiqueta Idéntica a {@link}, excepto que la etiqueta del vínculo se muestra en texto sin formato que en fuente de código.|{@linkplain package.class # member label}|
| @param|La etiqueta agrega un parámetro con el nombre de parámetro descrito seguido de la descripción especificada a la sección "Parámetros".|@param descripción del nombre del parámetro|
| @regreso|La etiqueta agrega una sección "Devoluciones" del  texto de descripción.|@return descripción|
| @ver|La etiqueta agrega un encabezado "Ver también" con un enlace o entrada de texto que apunta a una referencia.|@ver referencia|
| @de serie|Lo que hace la etiqueta es  utiliza en el comentario del documento para un campo serializable predeterminado.|@serial campo-descripción | incluir | excluir|
| @serialData|La etiqueta lo que hace es documentar los datos escritos por los métodos writeObject () o writeExternal ().|@serialData descripción-datos|
| @serialField|La etiqueta documenta un componente ObjectStreamField.|@serialField nombre de campo tipo de campo descripción de campo|
| @desde|La etiqueta agrega un encabezado "Desde" con el texto desde especificado a la documentación generada.|@desde lanzamiento|
| @tiros|Las  siguientes etiquetas @throws y @exception son sinónimos.|@throws descripción del nombre de clase|                   
| @valor|La etiqueta  usa  el {@value} en el comentario del documento en un campo estático, muestra el valor de esa constante.|{@value package.class # field}|
| @versión|La etiqueta agrega un subtítulo "Versión" con el texto de la versión especificado a los documentos generados cuando se usa la opción -version.|@version versión-texto|
