# Tecnologías a utilizar

Para desarrollar la infraestructura de red de HobbyHub utilizaremos diferentes tecnologías y servicios que permitirán gestionar los equipos, resolver nombres de dominio, asignar direcciones IP y controlar las conexiones entre las distintas redes.

## Tecnologías principales

| Tecnología | Utilidad |
|---|---|
| Ubuntu Server 24.04 | Sistema operativo utilizado en los servidores. |
| Samba Active Directory DC | Gestión de usuarios, equipos y dominio. |
| Samba Internal DNS | Resolución de nombres dentro del dominio. |
| DHCP | Asignación automática de direcciones IP. |
| UFW | Gestión de reglas de firewall. |
| VirtualBox | Creación y administración de máquinas virtuales. |
| Netplan | Configuración de interfaces de red en Ubuntu. |
| Kerberos | Sistema de autenticación utilizado por Active Directory. |
| SSH | Administración remota de los servidores. |
| TrueNAS | Almacenamiento y gestión de copias de seguridad. |
| Apache | Servidor web de HobbyHub. |
| MySQL | Sistema de gestión de bases de datos. |

## Distribución de los servicios

- **Red de Gestión:** Ubuntu Server con Samba AD DC y Samba Internal DNS.
- **Red DMZ:** servidor web Apache y base de datos MySQL.
- **Red de Backups:** servidor TrueNAS.
- **WAN:** conexión del Firewall con Internet.

El equipo destinado al Firewall también alojará un servicio DHCP independiente. UFW permite gestionar reglas de filtrado, pero no proporciona DHCP por sí mismo.

## Documentación oficial

- [Ubuntu Server](https://documentation.ubuntu.com/server/)
- [Samba](https://www.samba.org/samba/docs/)
- [UFW](https://help.ubuntu.com/community/UFW)
- [VirtualBox](https://www.virtualbox.org/manual/)
- [Apache](https://httpd.apache.org/docs/)
- [MySQL](https://dev.mysql.com/doc/)
- [TrueNAS](https://www.truenas.com/docs/)
- [RFC 2131 - DHCP](https://datatracker.ietf.org/doc/html/rfc2131)
