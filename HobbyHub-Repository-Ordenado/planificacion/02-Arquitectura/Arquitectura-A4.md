# Arquitectura y Componentes del Sistema (A4)

Especificación técnica de la infraestructura de servidores, segmentación de red y stack tecnológico de **HobbyHub**.

## Diagrama de arquitectura de red

![Diagrama de arquitectura de red](../../assets/axoview.png)

---

## Tabla de componentes del sistema

| Componente de sistema | Tecnología o framework | Versión | Puerto | Descripción de uso o requisitos | Documentación oficial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hardware** | Máquina virtual `SERVER WEB` — VirtualBox<br>• Disco duro virtual: 1,00 TB (VDI)<br>• Memoria base (RAM): 6125 MB<br>• CPUs: 2 CPUs | — | — | Máquina virtual creada en VirtualBox donde se ejecutará el proyecto. Recursos asignados: 6125 MB de RAM, 2 CPUs y disco virtual de 1 TB en formato VDI. | [VirtualBox Docs](https://www.virtualbox.org/wiki/Documentation) |
| **Sistema operativo (DMZ)** | Ubuntu Server<br>• Edición: Ubuntu Server 26.04.1 LTS (Resolute Raccoon)<br>• Kernel Linux: 7.0 (amd64)<br>• Soporte: LTS hasta mayo de 2031<br>• **Red:** Red de DMZ | `26.04.1 LTS` | — | Sistema operativo libre instalado en la máquina virtual. En la Red de DMZ aloja el Servidor Web (Apache) y la Base de datos (MySQL). Es la zona expuesta a los usuarios (PC y Móvil). | [Ubuntu Server Docs](https://ubuntu.com/server/docs) |
| **Sistema operativo (Gestión)** | Ubuntu Server<br>• Edición: Ubuntu Server 26.04.1 LTS (Resolute Raccoon)<br>• Kernel Linux: 7.0 (amd64)<br>• Soporte: LTS hasta mayo de 2031<br>• **Red:** Red de Gestión | `26.04.1 LTS` | — | En la Red de Gestión aloja el servicio de directorio ADDS y el servicio DNS + DNS Internet. Se encarga de la gestión de usuarios/dominio y de la resolución de nombres. | [Ubuntu DNS Docs](https://help.ubuntu.com/server/docs/dns.html) |
| **Sistema operativo / Almacenamiento** | TrueNAS<br>• Sistema de almacenamiento en red (NAS)<br>• **Red:** Red de Backups | Última versión estable | — | En la Red de Backups aloja el servidor BackUp. Se utiliza para las copias de seguridad del proyecto (base de datos, código y archivos). Está separado de la DMZ y de la Red de Gestión por el Firewall. | [TrueNAS Docs](https://www.truenas.com/docs/) |
| **Seguridad / Firewall** | UFW + Firewall<br>• Uncomplicated Firewall sobre Ubuntu | `UFW` | — | Firewall central que conecta y separa las redes: Red de DMZ, Red de Backups y Red de Gestión. Filtra el tráfico entre PC/Móvil, los servidores y los backups, permitiendo solo lo necesario (ej. HTTP/HTTPS a la DMZ). | [UFW Community](https://help.ubuntu.com/community/UFW) |
| **Interfaz de usuario (Frontend)** | HTML + CSS<br>• HTML5 y CSS3 (sin frameworks) | `HTML5` / `CSS3` | — | Interfaz de la red social: registro, perfil, hobbies, comunidades, grupos, conexiones, conversaciones y mensajes, notificaciones e invitaciones, y llamadas. Diseño responsive servido desde Apache en la DMZ. | [MDN HTML](https://developer.mozilla.org/docs/Web/HTML) · [MDN CSS](https://developer.mozilla.org/docs/Web/CSS) |
| **Lógica de negocio (Backend)** | PHP<br>• PHP puro (sin framework)<br>• Ejecutado con Apache | `PHP 8.4` | `80` (vía Apache) | Lógica de negocio: registro, perfiles, hobbies, comunidades, grupos, conexiones, bloqueo, mejores amigos, conversaciones y mensajes, roles, notificaciones e invitaciones, y llamadas. | [PHP Docs](https://www.php.net/docs.php) |
| **Servidor web** | Apache HTTP Server<br>• **Red:** Red de DMZ (Ubuntu Server) | `Apache 2.4` | `80` (HTTP)<br>`443` (HTTPS) | Servidor web en la Red de DMZ que sirve las páginas HTML/CSS y ejecuta el código PHP. | [Apache Docs](https://httpd.apache.org/docs/) |
| **Base de datos** | MySQL<br>• Base de datos relacional<br>• **Red:** Red de DMZ (Ubuntu Server) | `MySQL 8.0` | `3306` | Base de datos en la Red de DMZ donde se guardan todas las tablas: Usuario, Perfil, Hobby, Comunidad, Grupo, Conexión, Conversación, Mensaje, Rol, Notificación e Invitación. | [MySQL Docs](https://dev.mysql.com/doc/) |
| **Gestor de base de datos** | phpMyAdmin<br>• Gestor web de MySQL | `phpMyAdmin 5.3` | `80` (vía Apache) | Herramienta para gestionar MySQL desde el navegador: crear tablas, consultar datos y hacer copias de seguridad. Se usa solo en desarrollo. | [phpMyAdmin Docs](https://www.phpmyadmin.net/docs/) |
| **Servicios de APIs** | REST<br>• API REST con PHP (formato JSON) | — | `80` (vía Apache) | El Frontend se comunica con el Backend (PHP) mediante peticiones HTTP REST y recibe respuestas en JSON (ej. mensajes de una conversación). | [PHP Docs](https://www.php.net/docs.php) |
