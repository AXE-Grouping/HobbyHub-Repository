# Mapa de red de HobbyHub

## 1. Introducción

La infraestructura de HobbyHub estará dividida en tres redes internas y una conexión WAN.

El objetivo de esta separación es organizar los servidores según su función y controlar las comunicaciones entre ellos mediante el Firewall.

## 2. Esquema lógico

```text
                         INTERNET
                            |
                       [ ROUTER ]
                            |
                       [ FIREWALL ]
                            |
             +--------------+--------------+
             |              |              |
          GESTIÓN           DMZ          BACKUPS
             |              |              |
       10.20.0.0/24    10.30.0.0/24   10.40.0.0/24
             |              |              |
          [ DC1 ]        [ Apache ]      [ TrueNAS ]
        10.20.0.10      10.30.0.10     10.40.0.10
                            |
                         [ MySQL ]
                       10.30.0.20
```

## 3. Descripción de las redes

### Red de Gestión

Destinada a los servicios de administración de la infraestructura.

- DC1: servidor Ubuntu con Samba Active Directory DC.
- Samba Internal DNS: resolución de nombres del dominio.

Dirección de red: `10.20.0.0/24`.

### Red DMZ

Alojará los servicios necesarios para ejecutar HobbyHub.

- Apache: servidor web que ofrecerá la aplicación.
- MySQL: servidor que almacenará los datos de la aplicación.

Dirección de red: `10.30.0.0/24`.

El acceso desde Internet se dirigirá al servidor web mediante las reglas del Firewall. MySQL no estará expuesto directamente a Internet.

### Red de Backups

Destinada al almacenamiento de copias de seguridad.

- TrueNAS: servidor de almacenamiento y gestión de copias.

Dirección de red: `10.40.0.0/24`.

### WAN

Es la conexión que permite al Firewall comunicarse con el router y acceder a Internet.

Los dispositivos externos, como ordenadores y móviles, accederán a HobbyHub a través de esta conexión.

## 4. Función del Firewall

El Firewall será el punto de comunicación entre las diferentes redes.

Sus funciones principales serán:

- Controlar el tráfico entre las subredes.
- Permitir las conexiones necesarias hacia el servidor web.
- Evitar el acceso directo desde Internet a servicios internos.
- Proteger la base de datos y el almacenamiento de copias de seguridad.
- Alojar el servicio DHCP independiente.

## 5. Estado de implementación

El esquema representa la arquitectura prevista para HobbyHub. Actualmente, el servidor DC1 está configurado en la red de Gestión. Las demás redes y máquinas virtuales todavía están pendientes de implementación.
