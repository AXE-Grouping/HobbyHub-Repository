# HobbyHub

<div align="center">
  <img src="./assets/imagotipo.png" alt="HobbyHub Logo" width="280" />
  <br />
  <img src="https://img.shields.io/badge/Proyecto-HobbyHub-4F46E5?style=for-the-badge&logo=github" alt="HobbyHub" />
  <img src="https://img.shields.io/badge/Curso-SMX2-16a34a?style=for-the-badge" alt="SMX2" />
</div>

---

## 🗂️ Índice de Actividades y Documentación del Repositorio

Toda la documentación del proyecto está organizada de forma modular. Cada carpeta cuenta con su propio `README.md` y todos los documentos PDF han sido convertidos a formato Markdown (`.md`) para su lectura directa en GitHub:

| Actividad / Bloque | Carpeta / Archivo | Contenido principal |
| :--- | :--- | :--- |
| **A1 — Memoria y Planteamiento del Proyecto** | [`docs/01-Proyecto/`](./docs/01-Proyecto/README.md) | [`HobbyHub.md`](./docs/01-Proyecto/HobbyHub.md) · Idea, justificación, objetivos, guía de estilo visual, paleta de colores y tipografía. |
| **A2 — Diseño UI/UX y Wireframes** | [`docs/05-Diseño-UI-UX/`](./docs/05-Diseño-UI-UX/README.md) | [`wireframe.md`](./docs/05-Diseño-UI-UX/wireframe.md) · Auditoría de regla de 3 clics, mapa de navegabilidad y 15 pantallas de wireframe. |
| **A3 — Requisitos y Funcionalidades** | [`docs/04-Funcionalidades/`](./docs/04-Funcionalidades/README.md) | [`funcionalidades.md`](./docs/04-Funcionalidades/funcionalidades.md) · Matriz de 18 requisitos funcionales (`ID0`–`ID17`) y calendario quincenal. |
| **A4 — Arquitectura del Sistema y Red** | [`docs/02-Arquitectura/`](./docs/02-Arquitectura/README.md) | [`Arquitectura-A4.md`](./docs/02-Arquitectura/Arquitectura-A4.md) · Hardware VirtualBox, Ubuntu Server, TrueNAS, UFW, Apache, PHP y MySQL. |
| **A5 — Infraestructura DNS y DHCP** | [`A5-DNS/`](./A5-DNS/README.md) | [`Tecnologías-a-utilizar.md`](./A5-DNS/Tecnologías-a-utilizar.md) · Configuración lógica ([`Mapa de red`](./A5-DNS/Configuración-lógica/Mapa-de-red.md), [`IPs`](./A5-DNS/Configuración-lógica/Direccionamiento-IP.md), [`DNS`](./A5-DNS/Configuración-lógica/Dominios-DNS.md)) y guías de [`DNS`](./A5-DNS/Guías-de-uso/DNS/Introducción.md) y [`DHCP`](./A5-DNS/Guías-de-uso/DHCP/Introducción.md). |
| **A6 — Backend y Base de Datos** | [`docs/03-Backend-BD/`](./docs/03-Backend-BD/README.md) | [`backend.md`](./docs/03-Backend-BD/backend.md) · Modelo relacional MySQL, diccionario de 19 tablas, claves foráneas y simulación SQL. |
| **Recursos Gráficos** | [`assets/`](./assets/) | [`imagotipo.png`](./assets/imagotipo.png), [`isotipo.png`](./assets/isotipo.png) y [`axoview.png`](./assets/axoview.png). |

---

## IDEA

La idea original era poder crear un espacio en línea donde personas diferentes, de distintos orígenes y contextos, pudieran conectar a través de aficiones e intereses compartidos, formar grupos y comunidades y, con el tiempo, entablar amistades cercanas.

## JUSTIFICACIÓN DE LA IDEA

La razón que nos llevó a todos a un acuerdo unánime fue poder crear una vía sencilla para que las personas a las que les cuesta abrirse o conocer gente nueva puedan conectar con quienes ya tienen cosas en común, ya que la incomodidad de no compartir intereses supone un gran obstáculo. Esta forma de conocer gente permitiría un comienzo casi sin fricciones y entrar directamente en un tema que ambas partes dominan, lo cual resulta mucho más cómodo para ambos.

### ¿Cómo?

Para poder llevar a cabo algo así desde cero, lo cual es una tarea considerable, hemos diseñado un mapa de las diferentes máquinas virtuales (VMs) que tendríamos que ejecutar en nuestro ordenador para poder alojarlo. Utilizando sistemas operativos tanto Windows como Linux, podremos ejecutar una base de datos (BBDD) y también un servidor web activo (IIS).

### Objetivos

El objetivo principal es facilitar el encuentro entre personas con intereses mutuos, promoviendo la socialización y amistades duraderas forjadas por la afinidad y la pasión compartida por las aficiones. De esta manera, los usuarios pueden conocer a otras personas con mentalidad similar y ambos pueden beneficiarse socialmente de ello.

## Público objetivo

Este proyecto está dirigido a los jóvenes y adultos jóvenes, ya que es un público colectivo que participa activamente en nuevas formas de socialización y vinculación con otras personas, por lo que nuestra idea encaja perfectamente con ellos. El sitio web resultará muy útil para quienes buscan ampliar su círculo social o completar un grupo de amigos encontrando personas con gustos y aficiones similares en un entorno digital.

## Módulos

Los módulos que consideramos necesarios para el desarrollo del proyecto son los siguientes:

- **Seguridad:** Para poder garantizar la privacidad y seguridad de la información de los usuarios, y poder proteger la privacidad y el anonimato en línea.

- **Aplicaciones Web:** Para aplicar los principios aprendidos a lo largo del curso y desarrollar mejor nuestra idea hasta convertirla en un sitio web completo y funcional.

- **Servicios de Red:** Utilizaríamos este módulo para aprender los protocolos de red adecuados que permitan interconectar nuestras máquinas virtuales para el funcionamiento de nuestra idea.

- **Sistemas Operativos:** Este módulo se utilizaría para configurar los servidores y las medidas de seguridad junto con las copias de seguridad y el enrutamiento, con el fin de obtener un servicio que funcione correctamente y que podamos probar y mostrar en la presentación de fin de curso.

## Materiales

- **Físicos:** Necesitamos un ordenador de sobremesa capaz de ejecutar todas nuestras máquinas virtuales con cierto margen de rendimiento; esto es para asegurar que el servicio se mantenga fluido y estable incluso bajo una carga más pesada.

- **Lógicos:** Necesitaremos poder documentar esto en nuestra página de GitHub, para poder demostrarlo con un progreso y un diseño bien redactados.

## Recursos

- Utilizamos **miro.com** para hacer nuestro *mockup* y *wireframe* para el diseño final.
- Luego pasamos a **meta.ai** para obtener ayuda a la hora de plasmar nuestras ideas en imágenes para el logotipo.
- También utilizamos **MySQL** en varias clases para aprender los conceptos básicos de SQL y gestión de bases de datos.

---

<div align="center">
  <h2>📘 Resumen del proyecto</h2>
</div>

## 👥 Equipo

- Xavi
- Eric
- Asier

### Clase

- SMX2

---

<details open>
<summary><strong>1. Introducción</strong></summary>

Para introducir este proyecto, hemos contemplado hasta dónde hemos llegado en su planteamiento, hasta dónde planeamos llevarlo y el contexto de cómo podemos presentarlo como un proyecto académico.

</details>

<details>
<summary><strong>2. Briefing de ideas</strong></summary>

Durante la lluvia de ideas sobre los posibles proyectos candidatos, las opciones fueron: una sonda biomonitora para agricultura que sube datos a una aplicación con IA con una interfaz que, una vez que proporcionas el nombre de la planta, te da consejos sobre cómo cultivarla. 

La segunda idea era un sitio web con IA que, al introducir un nombre completo, te devuelve toda la información relativa a ese nombre en internet para poder saber qué cosas hay en línea sobre ti. 

Y finalmente, la idea que acordamos llevar a cabo.

</details>

<details>
<summary><strong>3. Arquitectura del software</strong></summary>

Para utilizar mejor los módulos definidos previamente.

</details>

<details>
<summary><strong>4. Tecnologías a utilizar</strong></summary>

Esperamos implementar tecnología de comunicación inalámbrica y virtualización para poder utilizar nuestras máquinas virtuales para enrutar el servicio hacia el lado del cliente.

- **Docker:** Se utilizará para el servicio de llamadas de voz proporcionado.
- **LiveKit:** Se utilizará como estándar para SFU, que es el servicio empleado para alojar las llamadas de voz, usando el servicio RCT

#### Plan con LiveKit + PHP.
**LiveKit + PHP**:
1. Alojar LiveKit en un VPS que podría ser un binario + Redis + coturn.
2. Debemos tener la tabla `voice_channels` en MySQL.
3. El backend en PHP genera tokens y verifica quién puede entrar.
4. El frontend usa `livekit-client` JS para mostrar quién habla, silenciar, etc.
</details>

<details>
<summary><strong>5. Red y Arquitectura física</strong></summary>

Arquitectura - Aquí está nuestro plan de [Arquitectura (A4)](./docs/02-Arquitectura/Arquitectura-A4.md) 

| Componente de sistema | Tecnología o framework | Versión | Puerto | Descripción de uso o requisitos | Enlace a documentación o información adicional |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hardware** | Máquina virtual SERVER WEB - VirtualBox<br>• Disco duro virtual: 1,00 TB<br>• Tipo: VDI<br>• Memoria base (RAM): 6125 MB<br>• Número de CPUs: 2 CPUs<br>• Adaptadores Red | No | No | Máquina virtual creada en VirtualBox donde se ejecutará el proyecto. Recursos asignados: 6125 MB de RAM, 2 CPUs y disco virtual de 1 TB en formato VDI. | https://virtualbox.org |
| **Sistema operativo** | Ubuntu Server<br>• Edición: Ubuntu Server 26.04.1 LTS (Resolute Raccoon)<br>• Tipo: Libre / Open Source (Canonical)<br>• Kernel Linux: 7.0<br>• Arquitectura: 64 bits (amd64)<br>• Soporte: LTS - hasta mayo de 2031<br>• RED: Red de DMZ | 26.04.1 LTS (Resolute Raccoon) | No | Sistema operativo libre instalado en la máquina virtual. En la Red de DMZ aloja el Servidor Web (Apache) y la Base de datos (MySQL) del proyecto. Es la zona expuesta a los usuarios (PC y Móvil). | https://ubuntu.com |
| **Sistema operativo** | Ubuntu Server<br>• Edición: Ubuntu Server 26.04.1 LTS (Resolute Raccoon)<br>• Tipo: Libre / Open Source (Canonical)<br>• Kernel Linux: 7.0<br>• Arquitectura: 64 bits (amd64)<br>• Soporte: LTS - hasta mayo de 2031<br>• RED: Red de Gestión | 26.04.1 LTS (Resolute Raccoon) | No | Sistema operativo libre (Ubuntu Server) que se utilizará para ADDS + DNS. En la Red de Gestión aloja el servicio de directorio ADDS y el servicio DNS + DNS Internet. Se encarga de la gestión de usuarios / dominio y de la resolución de nombres. | https://ubuntu.com<br>https://ubuntu.com |
| **Sistema operativo / Almacenamiento** | TrueNAS<br>• Sistema de almacenamiento en red (NAS)<br>• RED: Red de Backups | TrueNAS (última versión estable) | No | En la Red de Backups aloja el servidor BackUp. Se utiliza para las copias de seguridad del proyecto (base de datos, código y archivos). Está separado de la DMZ y de la Red de Gestión por el Firewall. | https://truenas.com |
| **Seguridad / Firewall** | UFW + Firewall<br>• Firewall: UFW (Uncomplicated Firewall) sobre Ubuntu | UFW | No | Firewall central que conecta y separa las redes: Red de DMZ, Red de Backups y Red de Gestión. Filtra el tráfico entre PC / Móvil, los servidores y los backups, y solo deja pasar lo necesario (ej. HTTP/HTTPS a la DMZ). | https://ubuntu.com |
| **Interfaz de usuario (Frontend)** | HTML + CSS<br>• Lenguaje de marcado: HTML5<br>• Hojas de estilo: CSS3<br>• Sin frameworks | HTML5<br>CSS3 | No | Interfaz de la red social: registro, perfil, hobbies, comunidades, grupos, conexiones, conversaciones y mensajes, notificaciones e invitaciones, y llamadas. HTML estructura y CSS da el diseño responsive. Se sirve desde Apache en la DMZ. | https://mozilla.org<br>https://mozilla.org |
| **Lógica de negocio (Backend)** | PHP<br>• Lenguaje: PHP (PHP puro, sin framework)<br>• Se ejecuta con Apache | PHP 8.4 | 80 (a través de Apache) | Lógica de negocio: registro, perfiles, hobbies, comunidades, grupos, conexiones, bloqueo, mejores amigos, conversaciones y mensajes, roles, notificaciones e invitaciones, y llamadas. PHP recibe peticiones del Frontend, aplica la lógica, consulta/guarda en MySQL y devuelve HTML. | https://php.net |
| **Servidor web** | Apache<br>• Apache HTTP Server<br>• RED: Red de DMZ (Ubuntu Server) | Apache 2.4 | 80 (HTTP)<br>443 (HTTPS) | Servidor web en la Red de DMZ (Ubuntu Server) que sirve las páginas HTML/CSS y ejecuta el código PHP. Recibe las peticiones del navegador, las pasa a PHP y devuelve la respuesta. | https://apache.org |
| **Base de datos** | MySQL<br>• Base de datos relacional<br>• RED: Red de DMZ (Ubuntu Server) | MySQL 8.0 | 3306 | Base de datos en la Red de DMZ (Ubuntu Server) donde se guardan todas las tablas: Usuario, Perfil, Hobby, Comunidad, Grupo, Conexión, Conversación, Mensaje, Rol, Notificación e Invitación. PHP se conecta a MySQL para leer y guardar datos. | https://mysql.com |
| **Sistema gestor de base de datos** | phpMyAdmin<br>• Gestor web de MySQL | phpMyAdmin 5.3 | 80 (a través de Apache) | Herramienta para gestionar MySQL desde el navegador: crear tablas, consultar datos y hacer copias de seguridad. Se usa solo en desarrollo. | https://phpmyadmin.net |
| **Servicios de APIs** | REST<br>• API REST con PHP<br>• Formato: JSON | No | No | El Frontend se comunica con el Backend (PHP) mediante peticiones HTTP REST. PHP devuelve datos en JSON (ej. mensajes de una conversación). No tiene puerto propio: usa el 80 de Apache / PHP. | https://php.net |

y sus [funcionalidades](./docs/04-Funcionalidades/funcionalidades.md).

| ID | Prioridad | Objetivo | Funcionalidad | Fecha Entrega | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ID0** | Alta | Registrar usuarios | Crear una cuenta e iniciar sesión para guardar la información de cada usuario. | 11/12/26 | Pendiente |
| **ID1** | Alta | Gestionar perfiles | Permitir modificar el perfil, incluyendo nombre público, descripción y foto. | 25/12/26 | Pendiente |
| **ID2** | Media | Gestionar hobbies | Permitir seleccionar y añadir hobbies al perfil del usuario. | 08/01/27 | Pendiente |
| **ID3** | Alta | Crear comunidades | Permitir crear comunidades sobre diferentes temas o intereses. | 22/01/27 | Pendiente |
| **ID4** | Alta | Gestionar miembros de comunidades | Permitir unirse, salir y consultar los miembros de una comunidad. | 05/02/27 | Pendiente |
| **ID5** | Media | Crear grupos | Permitir crear grupos para reunir a usuarios con intereses comunes. | 19/02/27 | Pendiente |
| **ID6** | Media | Gestionar miembros de grupos | Permitir unirse, salir y consultar los miembros de un grupo. | 05/03/27 | Pendiente |
| **ID7** | Alta | Conectar usuarios | Permitir enviar y aceptar solicitudes de amistad para conectar con otros usuarios. | 19/03/27 | Pendiente |
| **ID8** | Media | Bloquear usuarios | Permitir bloquear a otros usuarios para evitar que contacten contigo. | 02/04/27 | Pendiente |
| **ID9** | Baja | Gestionar mejores amigos | Permitir añadir usuarios a una lista de mejores amigos. | 16/04/27 | Pendiente |
| **ID10** | Alta | Crear conversaciones | Permitir crear conversaciones privadas entre dos usuarios o conversaciones grupales. | 30/04/27 | Pendiente |
| **ID11** | Alta | Enviar y recibir mensajes | Permitir enviar y recibir mensajes de texto en conversaciones privadas y grupales. | 14/05/27 | Pendiente |
| **ID12** | Media | Gestionar roles | Permitir asignar roles como administrador o moderador dentro de comunidades y grupos. | 28/05/27 | Pendiente |
| **ID13** | Media | Recibir notificaciones | Avisar a los usuarios sobre mensajes, solicitudes, invitaciones y otras actividades. | 11/06/27 | Pendiente |
| **ID14** | Media | Invitar a comunidades | Permitir invitar a otros usuarios a unirse a una comunidad. | 25/06/27 | Pendiente |
| **ID15** | Media | Invitar a grupos | Permitir invitar a otros usuarios a unirse a un grupo. | 09/07/27 | Pendiente |
| **ID16** | Alta | Realizar llamadas privadas | Permitir realizar llamadas de voz o vídeo entre dos amigos. | 23/07/27 | Pendiente |
| **ID17** | Alta | Realizar llamadas grupales | Permitir realizar llamadas de voz o vídeo con varios usuarios dentro de un grupo. | 06/08/27 | Pendiente |

   <details>
    <summary><strong>a) Diagrama de arquitectura de red</strong></summary>

   ![axoview diagrama](./assets/axoview.png)

   </details>

</details>

---

<div align="center">
  <sub>HobbyHub — SMX2</sub>
</div>
