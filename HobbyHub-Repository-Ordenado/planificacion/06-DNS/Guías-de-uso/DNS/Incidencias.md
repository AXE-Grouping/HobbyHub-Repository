# Incidencias durante la instalación del DNS

Durante la instalación y configuración de Samba AD DC y Samba Internal DNS aparecieron algunos problemas que tuvimos que solucionar.

## 1. Problemas de resolución DNS

**Problema:** Ubuntu no podía resolver nombres externos durante la instalación de los paquetes.

**Solución:** configuramos temporalmente servidores DNS externos para poder descargar los paquetes. Después de configurar Samba, dejamos el DNS local apuntando a `10.20.0.10`.

## 2. Bucle en el reenviador DNS

**Problema:** el reenviador DNS llegó a apuntar a la propia dirección del servidor, lo que podía provocar un bucle de consultas.

**Solución:** corregimos `dns forwarder` y utilizamos `1.1.1.1`.

## 3. Error durante la provisión del dominio

**Problema:** la creación del dominio no se completaba correctamente y aparecieron problemas relacionados con los archivos internos de Samba.

**Solución:** revisamos la configuración, limpiamos los archivos de una provisión incompleta y repetimos el proceso con los parámetros correctos.

## 4. Servicio Samba AD DC

**Problema:** al intentar activar el servicio se utilizó un nombre incorrecto.

**Solución:** utilizamos el nombre correcto:

```bash
sudo systemctl enable --now samba-ad-dc
```

## 5. Puerto DNS ocupado

**Problema:** el puerto 53 estaba ocupado por un servicio anterior de la máquina virtual.

**Solución:** desactivamos el servicio que ocupaba el puerto para permitir que Samba Internal DNS pudiera utilizarlo.

## 6. Comprobación final

Después de solucionar los problemas realizamos las consultas DNS y la prueba de autenticación Kerberos. Los resultados fueron correctos y el servicio DNS de DC1 quedó funcionando.
