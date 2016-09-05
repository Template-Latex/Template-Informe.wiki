Se pueden usar tanto la forma tradicional que ofrece LaTeX o puedes usar los comandos personalizados de este template.

+ **Insertar una fórmula**: Existen dos funciones para añadir fórmulas: **\insertequation** y **\insertequationcaptioned**, las cuales consideran la fórmula en sí (escrita en forma bruta, sin los $) y la leyenda para la segunda.
    - **\insertequation**<b>[</b>*Label* (opcional)<b>]</b><b>{</b>*Fórmula*<b>}</b>: Inserta una fórmula.
    - **\insertequationcaptioned**<b>[</b>*Label* (opcional)<b>]</b><b>{</b>*Fórmula*<b>}</b><b>{</b>*Leyenda*<b>}</b>: Inserta una fórmula con leyenda.
    - **\pow**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Forma simplificada de añadir una potencia del tipo a^b.
    - **\lpow**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Forma simplificada de añadir una sub potencia del tipo a_b.
    - **\fracpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas parciales del estilo ∂a/∂b.
    - **\fracdpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas parciales al cuadrado al estilo ∂^2 a/∂b^2.
    - **\fracnpartial**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b><b>{</b>*c*<b>}</b>: Crea una fracción de derivadas parciales a la n al estilo ∂^c a/∂b^2.
    - **\fracderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas del estilo da/db.
    - **\fracdderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b>: Crea una fracción de derivadas al cuadrado al estilo d^2 a/db^2.
    - **\fracnderivat**<b>{</b>*a*<b>}</b><b>{</b>*b*<b>}</b><b>{</b>*c*<b>}</b>: Crea una fracción de derivadas a la n al estilo d^c a/db^2.