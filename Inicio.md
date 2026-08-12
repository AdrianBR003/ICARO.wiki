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
