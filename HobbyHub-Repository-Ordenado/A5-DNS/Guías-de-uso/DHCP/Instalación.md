# Instalación del DHCP

## 1. Detalles de la máquina virtual

El servicio DHCP se instalará en el equipo destinado al Firewall.

| Característica | Configuración |
|---|---|
| Función | Firewall y servidor DHCP |
| Sistema operativo | Pendiente de decidir |
| Dirección IP | Pendiente de configurar |
| Servicio de firewall | UFW |
| Servicio DHCP | Servicio independiente |
| Ubicación | Servidor Firewall |

## 2. Decisiones de instalación

Hemos decidido que DHCP estará instalado junto al Firewall para centralizar la gestión de las direcciones IP.

El servicio DHCP será independiente de UFW, ya que UFW solamente permite gestionar las reglas de filtrado del tráfico de red.

Todavía no hemos elegido ni instalado el programa DHCP. Por este motivo, no incluimos comandos de instalación que todavía no se hayan probado.

## 3. Preparación pendiente

Cuando preparemos la máquina virtual del Firewall tendremos que:

1. Instalar y configurar el sistema operativo.
2. Configurar las interfaces de red.
3. Instalar un servicio DHCP independiente.
4. Definir los ámbitos y parámetros de las redes que necesiten asignación automática.
5. Permitir el tráfico DHCP necesario en el Firewall.
6. Realizar pruebas con un equipo cliente.

**Nota:** como el servidor DHCP estará conectado a varias redes, habrá que comprobar si es necesario configurar un agente DHCP relay para atender solicitudes que lleguen desde otras subredes.
