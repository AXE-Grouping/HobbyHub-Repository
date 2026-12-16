# Direccionamiento IP de HobbyHub

## 1. Introducción

Para organizar la infraestructura de red de HobbyHub hemos decidido utilizar direcciones IP privadas de la familia `10.x.x.x`.

La red estará dividida en tres subredes internas: Gestión, DMZ y Backups. Además, el Firewall tendrá una conexión WAN para comunicarse con Internet.

Todas las redes internas utilizarán una máscara `/24`, equivalente a `255.255.255.0`.

## 2. Tabla de direccionamiento IP

| Zona | Equipo | Dirección IP | Máscara |
|---|---|---|---|
| Gestión | Firewall (Gateway) | 10.20.0.1 | /24 |
| Gestión | DC1 (Samba AD + DNS) | 10.20.0.10 | /24 |
| DMZ | Firewall (Gateway) | 10.30.0.1 | /24 |
| DMZ | Servidor Apache | 10.30.0.10 | /24 |
| DMZ | Servidor MySQL | 10.30.0.20 | /24 |
| Backups | Firewall (Gateway) | 10.40.0.1 | /24 |
| Backups | TrueNAS | 10.40.0.10 | /24 |
| WAN | Firewall | DHCP del router | Según el router |

## 3. Puertas de enlace

Cada red interna tendrá como puerta de enlace la interfaz correspondiente del Firewall:

- Gestión: `10.20.0.1`
- DMZ: `10.30.0.1`
- Backups: `10.40.0.1`

El Firewall controlará las comunicaciones entre las diferentes redes y el acceso a Internet.

## 4. Direcciones estáticas y dinámicas

Los servidores principales utilizarán direcciones IP estáticas para evitar que sus direcciones cambien.

El servicio DHCP se instalará en el servidor Firewall y gestionará los rangos dinámicos previstos:

| Red | Rango DHCP propuesto |
|---|---|
| Gestión | 10.20.0.100 - 10.20.0.200 |
| DMZ | 10.30.0.100 - 10.30.0.200 |
| Backups | 10.40.0.100 - 10.40.0.200 |

Estos rangos están planificados, pero todavía no se han configurado.

## 5. Consideraciones

- Los dispositivos externos, como ordenadores y móviles, accederán a HobbyHub a través de Internet.
- No se ha creado una subred interna independiente para esos dispositivos.
- MySQL no estará expuesto directamente a Internet.
- El acceso entre redes estará controlado por el Firewall.
- El DNS interno estará ubicado en `10.20.0.10`.

**Nota:** la dirección `10.20.0.10` de DC1 ya está configurada. Las demás direcciones forman parte del direccionamiento previsto para cuando se implementen los restantes equipos.
