# Introducción al DNS

## ¿Qué es DNS?

DNS (Domain Name System) es un sistema que permite traducir nombres de dominio a direcciones IP. Por ejemplo, en lugar de recordar `10.20.0.10`, podemos utilizar `dc1.hobbyhub.lan`.

## ¿Por qué es necesario?

En HobbyHub necesitamos DNS para que los equipos y servicios puedan encontrarse mediante nombres. Samba Active Directory también necesita registros DNS para localizar servicios como LDAP y Kerberos.

## DNS en HobbyHub

Utilizaremos **Samba Internal DNS**, integrado en Samba Active Directory Domain Controller.

| Característica | Valor |
|---|---|
| Nombre del servidor | DC1 |
| Hostname | dc1.hobbyhub.lan |
| Dominio | HOBBYHUB.LAN |
| Dirección IP | 10.20.0.10 |
| Máscara | 255.255.255.0 |
| Red | Gestión |
| Servicio DNS | Samba Internal DNS |

## Información oficial

- [Documentación oficial de Samba](https://www.samba.org/samba/docs/)
- [Documentación de Ubuntu Server](https://documentation.ubuntu.com/server/)
- [DNS en Windows Server - Microsoft](https://learn.microsoft.com/es-es/windows-server/networking/dns/dns-top)

## Conceptos importantes

- **Registro A:** relaciona un nombre con una dirección IPv4.
- **Registro PTR:** permite la resolución inversa de una dirección IP a un nombre.
- **Registro SRV:** permite localizar servicios concretos, como LDAP y Kerberos.
- **Reenviador DNS:** servidor externo al que se envían consultas que no pertenecen al dominio local.
