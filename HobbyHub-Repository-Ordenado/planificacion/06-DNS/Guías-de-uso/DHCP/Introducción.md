# Introducción al DHCP

## ¿Qué es DHCP?

DHCP (Dynamic Host Configuration Protocol) es un protocolo que permite asignar automáticamente direcciones IP y otros parámetros de red a los dispositivos que se conectan a una red.

Entre los datos que puede proporcionar se encuentran:

- Dirección IP.
- Máscara de red.
- Puerta de enlace.
- Servidor DNS.
- Tiempo de concesión de la dirección IP.

## ¿Por qué es necesario?

DHCP facilita la administración de una red porque evita tener que configurar manualmente cada dispositivo.

En HobbyHub utilizaremos DHCP para centralizar la asignación de direcciones IP desde el servidor destinado al Firewall.

## DHCP en HobbyHub

El servicio DHCP estará instalado en el mismo equipo que realizará las funciones de Firewall, pero será un servicio independiente. No se instalará en el controlador de dominio Samba.

UFW se utilizará para gestionar las reglas del cortafuegos, pero no proporciona DHCP por sí mismo.

## Información oficial

- [RFC 2131 - DHCP](https://datatracker.ietf.org/doc/html/rfc2131)
- [Documentación de Ubuntu Server](https://documentation.ubuntu.com/server/)

## Conceptos importantes

- **Ámbito DHCP:** conjunto de direcciones IP que puede asignar el servidor.
- **Concesión:** tiempo durante el que un dispositivo puede utilizar una dirección IP.
- **Gateway:** dirección del dispositivo que permite salir de una red hacia otras redes.
- **DNS:** servidor encargado de resolver nombres de dominio.

## Estado actual

La ubicación del servicio DHCP ya está decidida, pero todavía no se ha instalado ni configurado. Las pruebas con clientes quedan pendientes.
