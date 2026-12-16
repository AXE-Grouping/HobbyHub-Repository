# Configuración del DHCP

## 1. Ubicación del servicio

El servicio DHCP estará instalado en el servidor Firewall de HobbyHub.

Este equipo tendrá conexión con las tres redes internas y se encargará de gestionar las asignaciones de direcciones IP.

## 2. Redes previstas

| Red | Dirección de red | Gateway |
|---|---|---|
| Gestión | 10.20.0.0/24 | 10.20.0.1 |
| DMZ | 10.30.0.0/24 | 10.30.0.1 |
| Backups | 10.40.0.0/24 | 10.40.0.1 |

## 3. Rangos DHCP previstos

Para evitar conflictos con las direcciones estáticas de los servidores, proponemos reservar un rango dinámico separado:

| Red | Rango DHCP propuesto |
|---|---|
| Gestión | 10.20.0.100 - 10.20.0.200 |
| DMZ | 10.30.0.100 - 10.30.0.200 |
| Backups | 10.40.0.100 - 10.40.0.200 |

Estos rangos son una propuesta y todavía no están activos.

Los servidores principales utilizarán direcciones estáticas, como DC1 (`10.20.0.10`), Apache (`10.30.0.10`), MySQL (`10.30.0.20`) y TrueNAS (`10.40.0.10`).

## 4. Parámetros que recibirá un cliente

| Parámetro | Gestión | DMZ | Backups |
|---|---|---|---|
| Máscara | 255.255.255.0 | 255.255.255.0 | 255.255.255.0 |
| Gateway | 10.20.0.1 | 10.30.0.1 | 10.40.0.1 |
| DNS | 10.20.0.10 | 10.20.0.10 | 10.20.0.10 |
| Dominio | hobbyhub.lan | hobbyhub.lan | hobbyhub.lan |

La comunicación con el DNS de Gestión tendrá que estar permitida mediante las reglas del Firewall.

## 5. Pruebas con un cliente

Cuando el servicio esté instalado, conectaremos un equipo cliente a una de las redes internas y comprobaremos que recibe correctamente su configuración.

En Ubuntu podremos utilizar:

```bash
ip address
```

También comprobaremos la puerta de enlace y el DNS recibidos.

**Estado:** los rangos y parámetros están propuestos, pero todavía no se han aplicado ni probado.
