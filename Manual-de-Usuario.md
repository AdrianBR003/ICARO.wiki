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


# Modo Administrador

Este modo nos incluya algunos elementos que se encontraban ocultos y que nos permitirá algunas partes del contenido de la web. Voy a seguir la misma estructura que en el anterior modo, aunque antes voy a explicar como entrar en este modo 'administrador' 

## Introducción Modo Administrador

1. El primer paso es pulsar en el botón de 'Iniciar Sesión' en la esquina superior derecha

<img width="245" height="130" alt="{53B90F46-FDC5-4C6A-A535-CE08F791C7B8}" src="https://github.com/user-attachments/assets/f704933a-ff70-41d9-83c2-1f4f9a238dbb" />

2. Nos llevará a este portal de administración donde deberemos de insertar el usuario y contraseña guardados en la DB 

<img width="445" height="501" alt="{FB72D7F0-7830-424D-B701-6CD7D1F0C595}" src="https://github.com/user-attachments/assets/607d01f1-0d2a-4b93-9375-2c9c061259a3" />

Por defecto si hemos seguido los pasos de la introducción serán 'admin' y 'admin1234' y nos llevará al portal de administración

## Portal de Administración

<img width="1602" height="556" alt="{248CA566-DA22-45AE-AF54-7DB716C89CD8}" src="https://github.com/user-attachments/assets/7703824b-e0f1-4504-b74a-be7855a45dc8" />

### Panel de Control


Este panel de control cuenta con los siguientes elementos: 

* En la columna izquierda tenemos la pestaña actual de 'Dashboard'. El otro panel de 'Importar' nos servirá para interactuar con la API de Orcid
* En el Panel de Control tenemos varias pestañas. La pestaña 'Backend Status' nos informa del estado de la API y el consumo de memoria, además de que podemos pararlo y reiniciarlo por si ocurre algún fallo sin utilizar Docker
* La pestaña justo debajo 'Metricas de Contenido' nos informa del número de investigadores, noticias y publicaciones. 
* La pestaña de la derecha 'Live logs' nos muestra los logs en tiempo real del backend, podemos descargarlo si pulsamos en el botón de 'Guardar'. 
* La pestaña inferior 'Auditoria de Cambios' registra todos los accesos al modo administrador. Se queda guardado en el backend, en concreto en: `/app/logs/audit/admin-audit.log`

A continuación voy a detallar la pestaña de 'Importar (ORCID)' con la que interactuaremos con la API de ORCID para introducir investigaciones e investigadores. 

### Importar (ORCID) 

Esta fase de importar datos con la API de ORCID consta de 3 pasos: Buscar - Verificación Datos - Confirmar 

* Paso 1 - Buscar 

<img width="848" height="358" alt="{EEBA50C5-E167-4310-B1A0-50B07B9980A5}" src="https://github.com/user-attachments/assets/abefa6e5-58c9-4c45-a5b3-ca88635e36a4" />

Aquí deberemos de buscar al investigador mediante su ID de ORCID. Vamos a poner uno de ejemplo para seguir con la guía. 

- Extraemos el ID de ORCID: 0000-0002-3873-6078

<img width="955" height="354" alt="{82693DBC-7A2B-4D89-9CAC-0CBEEFA44314}" src="https://github.com/user-attachments/assets/fa1a8239-3dee-41e2-aa2e-bfe5a82de919" />

- Lo introducimos en el campo de búsqueda y nos devolverá los resultados de la API de ORCID (/summary)

<img width="736" height="589" alt="{6D69F726-9B20-4142-AAB9-80399C26380D}" src="https://github.com/user-attachments/assets/80d6a2e7-8b96-43bc-9898-d34696db981a" />

* Paso 2 - Verificar Datos

 
<img width="1032" height="928" alt="{F750E5BB-4A10-449C-A61D-F37B0A6E9220}" src="https://github.com/user-attachments/assets/9fe4aa0c-6925-4c3b-83ce-2ada1102ef0b" />

Podemos ver como nos muestra los campos del investigador (los que ha logrado introducir mediante la API). Aquí podemos modificarlo por si vemos alguno incorrecto, o añadir los campos vacíos

Es importante destacar la siguiente opción que nos marca sobre las publicaciones: 

<img width="914" height="268" alt="{8FD1DCB2-D4CB-4515-BA28-624E04C00087}" src="https://github.com/user-attachments/assets/0ccc904d-043c-4198-9d88-751ae2f56480" />

Si marcamos esta opción, comenzará a comparar los títulos de cada publicación (work) con los ya contenidos en la base de datos. ¿Por qué se compara por el título y no por la ID? Básicamente porque la API de ORCID asocia una ID por cada work, pero esta ID cambia dependiendo de a quién le pertenezca el proyecto, por ello, una misma publicación puede tener ID diferentes en distintos investigadores, y quizás hay algún parámetro mejor para utilizarlo o alguna otra característica que se pueda aprovechar, pero para evitar demasiadas peticiones utilizando el path `/summary` y no aumentar la complejidad del código, se ha escogido esta opción, la cual compara los títulos y aquellos idénticos los identifica como se observará en el siguiente paso. 

Por tanto, en caso de que queramos introducir las publicaciones de este investigador lo dejamos marcado, y en caso de que no lo desmarcamos. 

En caso de que hayan muchas publicaciones es normal observar esta pestaña durante unos segundos o incluso unos pocos minutos 

<img width="596" height="494" alt="{D0487552-D5D4-4D1B-801D-292A55FC172F}" src="https://github.com/user-attachments/assets/9581b732-d8f6-463b-a387-744b641071f6" />

* Paso 3 - Confirmar Datos 

<img width="1051" height="806" alt="{0D607F94-9E8A-4B8A-A2ED-88359FF7AF70}" src="https://github.com/user-attachments/assets/aa84bd21-444b-4197-a732-5e9ba9c74755" />

Aquí podemos ver el perfil del investigador con la imagen por defecto (la podremos añadir en la pestaña de People) y lo más importante la parte de las publicaciones verificadas

<img width="688" height="560" alt="{71A178A5-589A-430B-A637-0427EB38DE0E}" src="https://github.com/user-attachments/assets/754ddb63-5469-4da8-8f7d-e46987c262a0" />

Podemos observar como ha encontrado una que es idéntica a la que tenemos en nuestra base de datos, por lo que la ha desmarcado y la señala como duplicado. Igualmente como puede ocurrir algún error, podemos marcar y desmarcar las publicaciones que se van a añadir manualmente. 

Para introducir las publicaciones, basta con pulsar 'Finalizar Importación'. Tras esto, nos llevará a la pestaña del Panel de Administración y abajo a la izquierda podremos volver a la web o cerrar sesión: 

<img width="204" height="92" alt="{253E9C94-139B-4BC9-9CAA-B15DB41AF1E3}" src="https://github.com/user-attachments/assets/9e6bb338-53ab-42d4-a7b7-ab1bcb91bb32" />


##  Página de Inicio 'Home'

Esta pestaña no contiene ningún bloque modificable por ahora desde la web, aunque a futuro se podría implementar la modificación del cuadro de texto del grupo de investigación o la imagen, pero por ahora lo único implementado es el Carrousel de Investigaciones Recientes, el cual si no tiene ninguna noticia aparecerá como: 

![alt text]({A9109D4E-52D5-48A7-B95A-E5C5871B02AE}.png)

Podremos añadir las noticias en la página de 'News' al editar una noticia ya creada (vease en la página de 'News')

Además, podemos ver como ha cambiado el botón de "Iniciar Sesión" a "Ir al Panel (admin)" 

![alt text]({E01E21EA-D2A7-4256-A890-40AB6D051EC3}.png)


##  Página de Noticias 'News'

![alt text]({AF7E28C1-408D-400F-A85D-6C03EFE6CA20}.png)

Podemos ver como ahora nos aparece un nuevo botón de 'Añadir Noticia' y como por cada tarjeta aparece tanto un lápiz para editar la tarjeta, como una papelera para eliminar la tarjeta. Vamos a explicar cada uno de estos elementos, que en las siguientes tarjetas y pages serán muy similares: 

* Añadir Noticia

![alt text]({C3A69E1D-7ED1-4DC5-8507-B192825C7A65}.png)

Vemos como nos aparecen varios campos, y algunos tienen el símbolo (*) lo cual significa que es obligatorio añadirlos. Algunos elementos incluye el campo de ID, el cual nos sirve para evitar duplicados, y en este caso podemos generarlo, ponerlo nosotros y por tanto, verificar si hay alguno existente. Se recomienda siempre darle a verificar para que pase la comprobación: 

![alt text]({18A97847-7A2E-4878-9206-7FD1A59AB371}.png)

Luego introducmos el resto de campos: 

![alt text]({AD173B41-1A53-43EB-BF6C-0869BE7FA773}.png)

Y por últimos en el campo de la imagen, nos dejará insertar una imagen desde nuestro equipo: 

![alt text]({70D66B18-AD8B-4155-9A93-8B9DDB487B6C}.png)

Por último pulsamos en 'Crear Noticia' y podremos ver como se ha creado correctamente: 

![alt text]({233DD997-A831-4F7E-8075-0619D465FB17}.png)

* Editar Noticia

Ahora si queremos destacarla para que aparezca en el carrousel de la página de 'Home' deberemos de darle al botón de Editar (lápiz): 

![alt text]({2638B79F-ABE3-4957-809E-95D88FF6C824}.png)

Podremos ver como ahora no nos deja modifiar la ID, pero sí el resto de campos y como nos deja destacar la imagen en la chechbox: 

![alt text]({252DFAA0-1358-4D3E-A3CD-A3E9CC983EEF}.png)

Y así quedaría en el carrousel de 'Home': 

![alt text]({EC920C08-461E-45BE-B778-60D4F76F0DEF}.png)

##  Página de Proyectos 'Projects'

En esta pestaña tenemos los mismos elementos: Añadir Proyecto, Editar Proyecto y Eliminar Proyecto. 

* Añadir Proyecto

![alt text]({84EA4E3C-0462-4094-9397-AD2DB23E00F3}.png)

Insertando algunos campos:

![alt text]({5A24ABF0-AAB5-4E89-AC81-5A0AC9C6299D}.png)

Consideraciones a tener en cuenta: 

1. Los participantes deben de separarse por comas para que salgan separados en la tarjeta: 

Antonio Jesus, Andres Gómez, ... 

2. El campo de 'Etiquetas' actualmente no está activo, por lo que por ahora podemos dejarlo vacío. 

3. Se pueden añadir aquí los IDs de los trabajos relacionados, pero se recomienda hacerlo al revés, y relacionar en la siguiente pestaña de "Research" las publicaciones a los proyectos. 

Quedaría así: 

![alt text]({8A64150F-D738-4623-B1D2-43A2FBDBB978}.png)

* Editar Proyecto

![alt text]({9542C91A-42F4-404E-B0AA-4840F3B3D720}.png)

* Eliminar Proyecto 

![alt text]({1ECAAD77-6A2F-4701-8F37-BC60A9058C03}.png)

Eliminar el proyecto no borrará las publicaciones asociadas. 


##  Página de Publicaciones 'Research'

* Añadir Publicación

![alt text]({FC8A6E01-F1CD-483A-A77B-72FDC2AA8753}.png)

Consideraciones a tener en cuenta: 

1. Aquí las etiquetas sí funcionan, de hecho, estas etiquetas se pondrán en la parte de 'Tags' de los filtros. 
2. Participantes funciona igual que en Proyectos 
3. Al pulsar en Proyecto Vinculado nos aparecen los proyectos creados, por lo que es más fácil vincularlo desde aquí: 

![alt text]({970CC5F8-E3C9-40A1-ACE8-1E8605B2B81E}.png)

4. Estas publicaciones se añaden manualmente a partir de importar los datos desde ORCID 

* Editar Publicación 

![alt text]({13A5E524-FCF1-4B0C-8ED9-7FFA06E465AF}.png)

* Eliminar Publicación 

![alt text]({EC375B07-46BB-4EBC-8E23-B4312A685FF5}.png)

##  Página de Personal 'People'

![alt text]({5253F96F-B978-4D1F-AC39-0DF57068CC4B}.png)

Podemos ver los mismos 3 elementos: Añadir, Editar y Eliminar 

* Añadir Investigador 

![alt text]({EA06F1EB-9E83-4BB3-9AD2-F93100056B1A}.png)

* Editar Investigador 

![alt text]({FA1FE34A-1EBD-44C8-9E7C-61F08C750C12}.png)

* Eliminar Investigador 

![alt text]({3192C3C1-010A-4CF1-9E86-7A271EE559E4}.png)

