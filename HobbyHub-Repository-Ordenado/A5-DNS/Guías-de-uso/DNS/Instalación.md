# Instalación del DNS

## 1. Detalles de la máquina virtual

| Característica | Configuración |
|---|---|
| Sistema operativo | Ubuntu Server 24.04 |
| Nombre del equipo | DC1 |
| Hostname | dc1.hobbyhub.lan |
| Dominio | HOBBYHUB.LAN |
| Grupo de trabajo | HOBBYHUB |
| Dirección IP | 10.20.0.10 |
| Máscara | 255.255.255.0 |
| Red | Gestión |
| Servicio DNS | Samba Internal DNS |

## 2. Pasos de instalación

### Paso 1. Actualizar el sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### Paso 2. Instalar los paquetes necesarios

```bash
sudo apt install -y samba krb5-user winbind libpam-winbind libnss-winbind dnsutils smbclient
```

### Paso 3. Desactivar los servicios independientes de Samba

```bash
sudo systemctl disable --now smbd nmbd winbind
```

### Paso 4. Crear el dominio

```bash
sudo samba-tool domain provision \
--server-role=dc \
--use-rfc2307 \
--dns-backend=SAMBA_INTERNAL \
--realm=HOBBYHUB.LAN \
--domain=HOBBYHUB \
--host-ip=10.20.0.10 \
--adminpass='<CONTRASEÑA>'
```

Este proceso crea el dominio `HOBBYHUB.LAN` y configura Samba como controlador de dominio con DNS interno.

### Paso 5. Configurar Kerberos

```bash
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
```

### Paso 6. Activar Samba AD DC

```bash
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
sudo samba-tool user setexpiry Administrator --noexpiry
```

### Paso 7. Configurar el DNS local

En `/etc/resolv.conf`:

```text
nameserver 10.20.0.10
search hobbyhub.lan
```

En nuestra instalación también marcamos el archivo como inmutable:

```bash
sudo chattr +i /etc/resolv.conf
```

### Paso 8. Configurar el reenviador DNS

En `/etc/samba/smb.conf` establecimos:

```ini
dns forwarder = 1.1.1.1
```

Esto permite resolver nombres externos que no pertenecen al dominio interno.

**Nota:** no se debe publicar la contraseña del administrador. En esta documentación se utiliza `<CONTRASEÑA>` como marcador.
