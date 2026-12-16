# Incidencias durante la instalación del DHCP

## Estado de la instalación

Todavía no hemos instalado ni configurado el servicio DHCP en HobbyHub. Por este motivo, no se han producido incidencias reales durante su instalación.

## Aspectos que tendremos que comprobar

Cuando configuremos el servicio, tendremos que prestar atención a los siguientes posibles problemas:

| Posible incidencia | Comprobación o solución |
|---|---|
| El cliente no recibe una dirección IP. | Comprobar que el servicio DHCP está activo y que el cliente está conectado a la red correcta. |
| El rango DHCP se solapa con las IP estáticas. | Revisar los rangos y reservar las direcciones utilizadas por los servidores. |
| El cliente recibe una puerta de enlace incorrecta. | Revisar la configuración del ámbito DHCP. |
| El cliente no puede resolver nombres. | Comprobar que recibe la dirección del DNS interno `10.20.0.10`. |
| El Firewall bloquea las solicitudes DHCP. | Revisar las reglas necesarias para permitir el tráfico DHCP. |
| El servidor no atiende solicitudes de otras subredes. | Comprobar las interfaces y, si corresponde, configurar DHCP relay. |

## Conclusión

La ubicación del DHCP y el direccionamiento previsto ya están definidos. Cuando se instale el servicio, añadiremos aquí las incidencias reales que aparezcan y las soluciones aplicadas.
