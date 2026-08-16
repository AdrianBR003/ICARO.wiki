# Introducción 

Este manual se divide en dos bloques: "Modo Vista" y "Modo Administrador". Se recomienda leer ambos, pues son complementarios. El "Modo Vista" lo utilizaré para explicar la funcionalidad de cada parte genérica y luego el "Modo Administrador" servirá para explicar aquellas funcionalidades propias del administrador y cómo modifica las genéricas.

# Modo Vista 

En este modo sólo puedes visualizar los recursos genéricos, tales como cada una de las pestañas y su contenido. No se permite ni modificar el contenido disponible. 

##  Página de Inicio "Home"

### Barra de Navegación

<img width="805" height="250" alt="image" src="https://github.com/user-attachments/assets/6cc7bd8f-8b94-43d5-930f-824b1344d5bf" />

Aparece varias pestañas donde podremos explorar el resto de páginas de la web. 

### Pestaña Descriptiva y Carroussel de Noticias

<img width="687" height="360" alt="image" src="https://github.com/user-attachments/assets/650e3881-de02-4e00-b439-904a82b6a993" />

En la parte superior aparece la pestaña descriptiva del "Grupo de Investigación". En la parte inferior aparece un Carrousel de tarjetas de noticias destacadas, que el administrador puede seleccionar.  

## Página de Noticias "News" 

### Barra de Navegación

<img width="1091" height="231" alt="image" src="https://github.com/user-attachments/assets/d2ded089-cd82-4f94-9fd9-39204f160ba5" />

Podemos observar también la barra de navegación para ir a otras páginas de la web, y justo abajo tenemos el buscador de noticias. Los buscadores funcionan de forma muy parecida, por lo que voy a describir el funcionamiento general y luego se detallará en el apartado de 'Diseño de Código'

### Buscador 'News' 

<img width="1366" height="565" alt="image" src="https://github.com/user-attachments/assets/d498ba49-3c87-4c5b-bfe4-51ead42ac50a" />

Para explicar el funcionamiento del buscador, vamos a poner estas dos noticias de ejemplo. 

Al comenzar la búsqueda por las primeras letras del resultado, vemos que nos aparecen varias sugerencias y con un subrayado amarillo en lo coincidente: 

<img width="1346" height="226" alt="image" src="https://github.com/user-attachments/assets/391292a5-4076-4ed2-a014-c522817cee42" />

Si queremos quitar la búsqueda completamente, podemos pulsar el icono de 'X' de la barra, o eliminar lo escrito. Luego al pulsar en el resultado, nos llevará justo a este: 

<img width="723" height="404" alt="image" src="https://github.com/user-attachments/assets/e5d9c7f1-6d51-45ae-9e2a-8d75c3202639" />

En caso de que haya varias páginas de noticias, vemos que aparece una paginación y podemos pulsar para avanzar en busca de más resultados:

<img width="551" height="303" alt="image" src="https://github.com/user-attachments/assets/50ce3466-cfb2-4921-a13f-c8a5686662b0" />

Además, si la noticia no tiene ninguna imagen al publicarla, se adjunta una por defecto. 

##  Página de Proyectos 'Projects'

Esta página también cuenta con un buscador como el de 'News' por lo que voy a avanzar con el siguiente elemento de interés que son las tarjetas de 'Proyectos' 

<img width="1279" height="639" alt="{C6B7794F-EEED-4776-931F-8A7528979770}" src="https://github.com/user-attachments/assets/96824615-b7ff-4127-983f-f5067c911509" />

### Cards 'Proyectos' 

Los proyectos recopilan las investigaciones. Se han desarrollado con la idea de funcionar como una carpeta y para ver su contenido simplemente tendríamos que hacer click en cualquier parte de la tarjeta: 

* Tarjeta Proyecto Plegada 

<img width="1218" height="245" alt="{06C0356F-7ACA-449B-89BB-E107B69F45AC}" src="https://github.com/user-attachments/assets/2ac2de12-55b6-4972-bbeb-32fb69ceb43e" />

* Tarjeta Desplegada (con una investigación relacionada) 

<img width="1195" height="272" alt="{800A12C7-1D35-4240-A00A-40139770908E}" src="https://github.com/user-attachments/assets/235aab78-2303-41ab-a691-ebb6e7d445a1" />


Hay un detalle importante, y es que dependiendo de la **primera** etiqueta que tenga la investigación puesta, se pondrá en el despliegue de las investigaciones de la tarjeta del proyecto. Por ejemplo, si ponemos como etiqueta la investigación 'book' o 'journal'

<img width="1200" height="545" alt="{8EC6C87B-005E-43C8-9D2C-6D0819833D01}" src="https://github.com/user-attachments/assets/e97b0432-edf3-45b4-956f-88542f8f85c0" />

La pagina de 'Proyectos' también cuenta con un sistema de paginación, por lo que podemos pulsar en caso de que haya más resultados: 

<img width="215" height="61" alt="{ED996834-D76F-4728-8BAF-CB3240D0A4F4}" src="https://github.com/user-attachments/assets/b86cbd55-4924-4226-9ffd-388012add067" />

##  Página de Publicaciones 'Research'

En esta pagina podemos ver las investigaciones importadas de ORCID, o las creadas por nosotros mismos (se detalla en la vista de ADMIN). 

<img width="1250" height="805" alt="{18D06B15-ABFD-4940-BEC0-E16D4C33EA6C}" src="https://github.com/user-attachments/assets/616d17d6-8c2a-4c65-86fd-5ce7b0201991" />

### Barra de búsqueda con filtros 

<img width="1211" height="272" alt="{BF2AC2CE-967A-4EE9-92AC-5182DA2F01A2}" src="https://github.com/user-attachments/assets/2739c9f5-c459-4786-821c-551f634b00ab" />

Esta barra de búsqueda funciona como las otras, con la excepción de que como habrá muchas publicaciones de varios tipos, es necesario añadir una capa extra de filtraje para poder clasificar más fácilmente las publicaciones. 

Por ejemplo, si buscamos resultados con 'Rea' nos aparecen todas las publicaciones que lo contienen 

<img width="1202" height="268" alt="{2AAC2218-4BE1-4E18-BC6C-0AFC4A450E34}" src="https://github.com/user-attachments/assets/78509ab1-76fd-4f5b-a46f-f232c8f9f359" />

<img width="1106" height="860" alt="{DFB3320E-7CB0-4C8A-8DCF-479DF41B13E9}" src="https://github.com/user-attachments/assets/ceb07c7b-e12a-4dd5-b62f-126b36d54131" />

Podemos apreciar como cada publicación tiene unas etiquetas al lado de la fecha. La primera corresponde al 'Proyecto Vinculado' y el segundo es la 'etiqueta' que lleva la publicación. 

Si ahora filtramos por la etiqueta 'Book': 

<img width="1109" height="430" alt="{4AA2B186-50E9-4734-B06F-2CF4620E02EF}" src="https://github.com/user-attachments/assets/052807a4-ffdb-4fae-865e-38608c2f571e" />

Si filtramos por el proyecto 'Proyecto1Ejemplo':

<img width="1130" height="585" alt="{ED48DECE-FB8E-4DBC-BCDC-A73E9B691BBE}" src="https://github.com/user-attachments/assets/c8f35f14-a2b8-4b26-a352-2866e902d361" />

Y por ejemplo si queremos buscar por etiqueta y por Proyecto Vinculado:

<img width="1119" height="416" alt="{B2B60F3C-7FCA-4E13-BFC1-8BB26029644C}" src="https://github.com/user-attachments/assets/ef52be94-b0a5-4806-8afc-526ce1d7fd6c" />

Por ahora no está implementado que se puedan buscar varias etiquetas y proyectos a la vez para evitar aumentar la complejidad del código del buscador. Igualmente si se prevé que es una funcionalidad crucial se investigará como añadirla de forma eficiente. 

Podemos observar también que, en cualquier buscador, cuando no encuentra un resultado nos aparece un gift personalizado indicándonos que ocurre con el resultado: 

* No hay proyectos con los filtros actuales 

<img width="1126" height="543" alt="{2B6A1D0F-B534-4AB7-AD0F-19E34DE63B2D}" src="https://github.com/user-attachments/assets/eb7ee810-e91c-458e-8f46-942791a926c4" />

* No hay publicaciones 

<img width="1093" height="545" alt="{AEC9775B-58C4-4C76-BE9F-380B6285D8F4}" src="https://github.com/user-attachments/assets/7bdef5aa-a9a9-42c0-871c-3c1d71902fbc" />

## Página de Personal "People"

En esta pestaña aparece todo el personal del grupo de investigación. 

<img width="976" height="456" alt="{CD4758EB-982E-468C-BED2-5BF8066E3A2C}" src="https://github.com/user-attachments/assets/4b714303-119a-4eef-b305-97e0fbd41de3" />

Tenemos los mismos elementos que los vistos anteriormente, tanto la barra de navegación o búsqueda, las tarjetas de cada investigador y la paginación por si hay muchos resultados. 

Como se observa en la tarjeta de Antonio, podemos ver que apenas hay datos, y es que se muestran aquellos campos que no estén vacíos (se detalla en la vista de admin). En caso de que tengamos todos los campos completos, nos quedaría: 

<img width="301" height="225" alt="{AAA906FB-7451-432A-B4C0-0A2108DC00BD}" src="https://github.com/user-attachments/assets/b7fedc8a-f47a-41b6-97fd-5b1337af453c" />

Como en el resto de tarjetas con imagen asociada, en caso de que no se ponga ninguna, aparecerá una por defecto: 

<img width="392" height="158" alt="{418A8B8A-3335-4DF5-8AA8-99EB0CA3EB47}" src="https://github.com/user-attachments/assets/0e519a23-0204-49f0-ad45-4b8b00660532" />












