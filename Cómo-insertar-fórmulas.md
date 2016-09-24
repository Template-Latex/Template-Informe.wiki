Se pueden usar tanto la forma tradicional que ofrece LaTeX o puedes usar los comandos personalizados de este template.

+ **Insertar una fórmula en el documento**: Existen dos funciones para añadir fórmulas: **\insertequation** y **\insertequationcaptioned**, las cuales consideran la fórmula en sí (escrita en forma bruta, sin los $) y la leyenda para la segunda.
    - **\insertequation**<b>[</b>*Label* (opcional)<b>]</b><b>{</b>*Fórmula*<b>}</b>: Inserta una fórmula.
    - **\insertequationcaptioned**<b>[</b>*Label* (opcional)<b>]</b><b>{</b>*Fórmula*<b>}</b><b>{</b>*Leyenda*<b>}</b>: Inserta una fórmula con leyenda.
+ **Expresiones matemáticas**: Existen varias funciones para añadir expresiones matemáticas de forma sencilla:
    - **\pow**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Forma simplificada de añadir una potencia del tipo **a**^**b**.
    - **\lpow**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Forma simplificada de añadir una sub potencia del tipo **a**_**b**.
    - **\fracpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas parciales del estilo ∂**a**/∂**b**.
    - **\fracdpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas parciales al cuadrado al estilo ∂^2 **a**/∂**b**^2.
    - **\fracnpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b><b>{</b>*c*<b>}</b>: Crea una fracción de derivadas parciales a la n al estilo ∂^**c** **a**/∂**b**^2.
    - **\fracderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas del estilo d**a**/d**b**.
    - **\fracdderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas al cuadrado al estilo d^2 **a**/d**b**^2.
    - **\fracnderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b><b>{</b>*c*<b>}</b>: Crea una fracción de derivadas a la n al estilo d^**c** **a**/d**b**^2.
    - **\topequal**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una llave sobre el elemento **a** con valor **b**.
    - **\underequal**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una llave bajo el elemento **a** con valor **b**.
    - **\topsqual**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una llave rectangular sobre el elemento **a** con valor **b**.
    - **\undersqual**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una llave rectangular bajo el elemento **a** con valor **b**.
+ **Insertar títulos sin número, y títulos sin aparecer en el índice**: También pueden añadirse títulos sin que estos se numeren automáticamente, o títulos sin que estos aparezcan en el índice, para ello existen las siguientes funciones:
  - **\newtitleanum**<b>{</b>*Título*<b>}</b>: Inserta un título sin número.
  - **\newsubtitleanum**<b>{</b>*Título*<b>}</b>: Inserta un subtítulo sin número.
  - **\newtitleanumnoi**<b>{</b>*Título*<b>}</b>: Inserta un título sin número sin que aparezca en el índice.
  - **\newsubtitleanumnoi**<b>{</b>*Título*<b>}</b>: Inserta un subtítulo sin número sin que aparezca en el índice.