# Configuración del DNS

## 1. Configuración de red

El servidor DC1 está conectado a la red interna de Gestión de VirtualBox.

La configuración de Netplan utilizada es:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 10.20.0.10/24
```

- `enp0s3`: adaptador NAT utilizado temporalmente para disponer de conexión a Internet durante la instalación.
- `enp0s8`: adaptador conectado a la red interna de Gestión, con IP estática `10.20.0.10`.

El adaptador NAT es temporal y se revisará cuando esté preparada la conexión a través del Firewall.

## 2. Configuración de Samba

El archivo principal es `/etc/samba/smb.conf`. Entre sus parámetros principales se encuentran:

```ini
[global]
dns forwarder = 1.1.1.1
interfaces = lo enp0s8
bind interfaces only = yes
netbios name = DC1
realm = HOBBYHUB.LAN
server role = active directory domain controller
workgroup = HOBBYHUB
idmap_ldb:use rfc2307 = yes
```

## 3. Comprobaciones del DNS

### Comprobar el registro A

```bash
host -t A dc1.hobbyhub.lan
```

Resultado obtenido:

```text
dc1.hobbyhub.lan has address 10.20.0.10
```

### Comprobar el registro SRV de LDAP

```bash
host -t SRV _ldap._tcp.hobbyhub.lan
```

### Comprobar el registro SRV de Kerberos

```bash
host -t SRV _kerberos._udp.hobbyhub.lan
```

### Comprobar la autenticación Kerberos

```bash
kinit administrator
```

Al introducir correctamente la contraseña se obtiene un ticket Kerberos.

## 4. Resultado

Las comprobaciones realizadas confirman que:

- El servidor DNS está funcionando.
- `dc1.hobbyhub.lan` resuelve a `10.20.0.10`.
- Los registros SRV de LDAP y Kerberos están disponibles.
- La autenticación Kerberos funciona correctamente.

Los registros DNS de Apache, MySQL y TrueNAS se añadirán cuando esos servidores estén instalados.
