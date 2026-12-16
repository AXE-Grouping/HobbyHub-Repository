# Dominios DNS de HobbyHub

## 1. Introducción

Para identificar los equipos y servicios de la infraestructura utilizaremos un dominio interno llamado `HOBBYHUB.LAN`.

Gracias a DNS podremos acceder a los servidores mediante nombres en lugar de tener que recordar sus direcciones IP.

## 2. Dominio principal

| Parámetro | Valor |
|---|---|
| Dominio | HOBBYHUB.LAN |
| Nombre NetBIOS | HOBBYHUB |
| Controlador de dominio | DC1 |
| Servidor DNS | 10.20.0.10 |

El dominio estará gestionado por Samba Active Directory DC y utilizará Samba Internal DNS.

## 3. Registros DNS previstos

| Nombre DNS | Dirección IP | Función |
|---|---|---|
| dc1.hobbyhub.lan | 10.20.0.10 | Controlador de dominio y DNS |
| web.hobbyhub.lan | 10.30.0.10 | Servidor web Apache |
| mysql.hobbyhub.lan | 10.30.0.20 | Servidor de base de datos |
| nas.hobbyhub.lan | 10.40.0.10 | Servidor TrueNAS |

## 4. Estado de los registros

- `dc1.hobbyhub.lan`: creado y comprobado correctamente.
- `web.hobbyhub.lan`: pendiente de crear.
- `mysql.hobbyhub.lan`: pendiente de crear.
- `nas.hobbyhub.lan`: pendiente de crear.

Los registros pendientes se añadirán cuando los respectivos servidores estén instalados y conectados a sus redes.

## 5. DNS utilizado por los equipos

El DNS interno principal será `10.20.0.10`.

Los equipos que necesiten resolver nombres del dominio HobbyHub deberán poder comunicarse con este servidor a través de las reglas del Firewall.

El servidor DNS también utilizará un reenviador externo (`1.1.1.1`) para resolver nombres que no pertenezcan al dominio interno.

## 6. Consideraciones

El dominio `HOBBYHUB.LAN` se utilizará para la infraestructura interna y la administración de los servidores.

Para el acceso público a la aplicación desde Internet será necesario configurar un dominio público y su correspondiente resolución DNS cuando se publique HobbyHub.
