# Introducción

Este proyecto se ha desarrollado gracias a la Beca Ícaro ofrecida por el grupo de investigación **Tratamiento de Señales en Sistemas de Telecomunicación**. Consiste en el desarrollo de una web donde los investigadores pueden publicar sus investigaciones, modificarlas y editarlas desde la web. 

<img width="1500" height="503" alt="image" src="https://github.com/user-attachments/assets/1db2d461-4258-48ad-8a8f-7131de6c0fc4" />

# Alcance
 
## Objetivo principal

El objetivo principal de la web era la posibilidad de recopilar las investigaciones y asociarlas a cada investigador, utilizando la API de la plataforma ORCID. El principal problema que se presentó, fue la limitación que proporcionaba la capa gratuita de esta API, la cual, no permite hacer peticiones ilimitadas y presenta redundancias en los datos de las investigaciones. 

Para resolver estos inconvenientes sin comprometer el rendimiento:
* **Consumo restringido**: Se aisló el uso de la API externa únicamente al panel de administración, evitando que los visitantes de la web consuman la cuota de peticiones de ORCID.
* **Filtrado y deduplicación automática**: Se implementó una lógica en el backend (Spring Boot) que procesa y limpia los textos antes de guardarlos en MongoDB para detectar duplicados. 
* **Control manual secundario**: Dado que la deduplicación basada en texto no es 100% infalible, la interfaz permite al administrador revisar, editar o eliminar registros manualmente para garantizar la calidad de la información.


## Objetivos Específicos

Para completar el ecosistema de la plataforma, se han cubierto las siguientes metas técnicas:

1. **Gestión Operativa de Contenidos (CRUD Completo)**:
   * Desarrollo de paneles interactivos para crear, modificar y eliminar **noticias, investigadores, proyectos de I+D y publicaciones científicas**.

2. **Búsqueda Avanzada y Filtrado Dinámico**:
   * Implementación de un buscador cliente/servidor que permite a los usuarios filtrar artículos y proyectos por **etiquetas, palabras clave en el título o proyectos asociados**.

3. **Autenticación e Identidad Stateless**:
   * Protección de los endpoints sensibles mediante **tokens JWT (JSON Web Tokens)** y contraseñas cifradas con **BCrypt** bajo Spring Security, garantizando que solo el rol de administración pueda realizar mutaciones de datos.

4. **Despliegue Contenerizado con Docker y Proxy Inverso**:
   * Empaquetado de todo el stack (**Astro, Spring Boot, MongoDB y Nginx**) en contenedores de Docker orquestados con `docker-compose`. 
   * Nginx actúa como proxy inverso gestionando las peticiones externas, los certificados **SSL/TLS** y el aislamiento de la base de datos dentro de una red privada.

5. **Tolerancia a Fallos y Estado de Salud (*Health Check*)**:
   * Integración de un sistema de *polling* desde el cliente que verifica periódicamente el estado del servidor. Si el backend cae o se interrumpe la red, la interfaz se adapta de forma progresiva sin bloquear la experiencia del usuario.

# Stack Tecnológico del Desarrollo

## Frontend 

* Astro 5.11

Se eligió principalmente por su sencillez de uso y excelente experiencia de desarrollo. A diferencia de alternativas más complejas que requieren configurar muchos archivos desde el principio, Astro permite estructurar las páginas mediante componentes simples y comprensibles. Esto facilita que la web sea muy ligera para el visitante y, al mismo tiempo, deja la puerta abierta a escalar o añadir nuevas funciones en el futuro sin tener que rehacer el proyecto desde cero.

* Tailwind CSS v4

Permite crear una interfaz bonita, uniforme y adaptada a móviles (diseño responsive) muy rápidamente. Al no tener que escribir largos archivos de estilos CSS por separado, el desarrollo visual es mucho más directo y fácil de ajustar sobre la marcha.

* Nanostores

Es una librería para compartir información entre distintas partes de la web en el navegador. Se utiliza para gestionar datos globales simples, como recordar si el usuario ha iniciado sesión como administrador o comprobar si el servidor responde correctamente. Ocupa poco espacio y no complica el código.

## Backend 

* Java 17 con Spring Boot 3.5.3

Organiza el trabajo en tres capas claras (Peticiones, Lógica de Negocio y Base de Datos), lo que ayuda a tener un código ordenado. Además, incluye herramientas preparadas para conectar con servicios externos, como la API de ORCID, gestionando posibles caídas o demoras de forma segura.

* Spring Security & JJWT (JSON Web Tokens)

Permite crear una seguridad basada en tokens. Cuando el administrador inicia sesión correctamente, recibe una "llave digital" (token JWT) que envía en cada acción para demostrar quién es. De este modo, el servidor no necesita guardar sesiones pesadas en memoria y las rutas de administración quedan totalmente protegidas.

## Bases de Datos

* MongoDB + Spring Data MongoDB

La información científica (artículos, proyectos o noticias) es muy variada: un artículo puede tener varios autores, etiquetas o enlaces a proyectos. MongoDB permite guardar y consultar estas estructuras complejas sin tener que diseñar complejas tablas relacionadas, haciendo que la lectura de datos sea rápida y muy fácil de adaptar si en el futuro cambian los datos que queremos guardar.

## Infraestructura y Virtualización

* Docker

Resuelve el típico problema de "en mi ordenador sí funciona pero en el servidor no". Permite empaquetar toda la plataforma para que se instale y arranque exactamente igual en cualquier ordenador o servidor con solo un comando (docker-compose up).

* Nginx (Proxy Inverso)

Funciona como la "puerta de entrada" principal a la web. Se encarga de dirigir al visitante al frontend de Astro o a la API de Spring Boot según lo que esté consultando, protegiendo la base de datos para que nunca quede expuesta directamente a Internet y gestionando la seguridad SSL/TLS.

# Notas para el *Despliegue*

1. Ejecutar el script 'generar_cert.py', hay que tener Python 3.7 o superior y la librería 'cryptography'. Ejecutar los siguientes comandos: 

```
pip install cryptography
```

```
py generar_cert.py
```


2. Ejecutar en el directorio del proyecto `docker-compose up -d`. En caso de que falle, comprobar que no haya volúmenes antiguos y volver a instalar las imágenes. 

3. Para el panel de administrador es necesario crear un usuario y contraseña e insertarlo a través de Mongo-Express. Seguir los siguientes pasos: 

 3.1 Entrar en Mongo-Express y crear la database 'icaro' y luego dentro de esta 'users'. 

 3.2 En users, crear este usuario de ejemplo, cuyo usuario es 'admin' y contraseña hasheada 'admin123' 

 3.3 Para crearlo, darle a 'New Document' y copiar y pegar el siguiente contenido:

```
{
    username: 'admin',
    passwordHash: '$2a$12$qZx.QHIyiW3uSYpNBQ.D2.bK5SntZU.qri5/uupAoXRQ0BEK/W71O',
    isAdmin: true
}
```

 3.3 Acceder al 'Iniciar Sesión' e introducir la contraseña

<img width="149" height="133" alt="image" src="https://github.com/user-attachments/assets/1d4897b6-5ceb-4683-a08e-383158c2dfce" />

4. Con todo esto ya debería de funcionar. Lo siguiente para saber cómo funciona la web sería leer la página de Consulta el [Manual de Usuario](https://github.com/AdrianBR003/ICARO/wiki/Manual-de-Usuario) para más información. 
