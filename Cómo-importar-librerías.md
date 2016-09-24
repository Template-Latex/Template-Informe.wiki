Las librerías se cargan en la sección *%LIBRERÍAS INDEPENDIENTES* y *%LIBRERÍAS DEPENDIENTES*.

En las librerías independientes se cargan las librerías que, como bien dice su nombre, no dependen de la previa importación de otras, o que su importación no genera algún error. Las librerías utilizadas son:
+ **amsmath**: Fórmulas matemáticas.
+ **amssymb**: Símbolos matemáticos.
+ **amsthm**: Teoremas matemáticos.
+ **babel**: Soporte para idiomas.
+ **booktabs**: Permite manejar elementos visuales en tablas.
+ **cancel**: Cancelar términos en fórmulas.
+ **caption**: Leyendas (o títulos de objetos).
+ **chngcntr**: Agrega números de secciones a las leyendas *[dependiente]*.
+ **color**: Colores.
+ **datetime**: Fechas.
+ **enumerate**: Permite enumerar ítemes.
+ **epstopdf**: Convierte archivos .eps a pdf *[dependiente]*.
+ **fancyhdr**: Encabezados y pié de páginas.
+ **footmisc**: Elimina la barra vertical de las notas al pié de página.
+ **float**: Administrador de posiciones de objetos.
+ **geometry**: Dimensiones y geometría del documento.
+ **gensymb**: Simbología común.
+ **graphicx**: Propiedades extra para los gráficos.
+ **hyperref**: Permite añadir enlaces y referencias *[dependiente]*.
+ **mhchem**:	Fórmulas químicas [versión 4].
+ **mathtools**: Permite utilizar notaciones matemáticas avanzadas.
+ **multicol**: Múltiples columnas.
+ **multirow**: Añade nuevas opciones a las tablas *[dependiente]*.
+ **lipsum**: Permite crear textos dummy.
+ **longtable**: Permite utilizar tablas en varias hojas.
+ **listings**: Permite añadir código fuente.
+ **sectsty**: Cambia el estilo de los títulos.
+ **setspace**: Cambia el espacio entre líneas.
+ **subcaption**: Permite agrupar imágenes.
+ **tikz**: Permite dibujar.
+ **ulem**: Permite cachar, subrayar, etc.
+ **url**: Permite añadir enlaces.
+ **wasysym**: Contiene caracteres misceláneos.
+ **wrapfig**: Permite comprimir imágenes.

Para añadir nuevas librerías basta añadir la importación en cualquier parte del header del documento, pero es recomendable agregarla en el bloque de % LIBRERÍAS DEPENDIENTES para evitar posibles problemas a la hora de compilar.