# Configuración inicial de Kali Linux

## 1. Introducción

Después de instalar Kali Linux, es recomendable realizar una serie de configuraciones para preparar el sistema antes de comenzar a trabajar.

En este capítulo veremos cómo actualizar el sistema, consultar información del equipo, configurar la red, gestionar usuarios y comprobar las herramientas instaladas.

## 2. Actualizar el sistema

Una de las primeras tareas después de instalar Kali Linux es actualizar los paquetes disponibles.

Kali Linux utiliza APT como gestor de paquetes, que permite instalar, actualizar y eliminar programas desde la terminal.

### 2.1. Actualizar la lista de paquetes

Ejecutamos:

```bash
sudo apt update
```

Este comando consulta los repositorios configurados y actualiza la información sobre los paquetes disponibles.

### 2.2. Actualizar los paquetes instalados

Ejecutamos:

```bash
sudo apt full-upgrade -y
```

Este comando actualiza los paquetes instalados y permite gestionar los cambios necesarios entre dependencias.

La opción `-y` acepta automáticamente las confirmaciones.

### 2.3. Eliminar paquetes innecesarios

Podemos ejecutar:

```bash
sudo apt autoremove
```

Este comando elimina paquetes que ya no son necesarios para el funcionamiento de otros programas.

**Recomendación:** antes de realizar actualizaciones importantes, es conveniente disponer de una copia de seguridad o una instantánea de la máquina virtual.

## 3. Consultar información del sistema

Es importante conocer las características del sistema operativo y del hardware.

Podemos utilizar los siguientes comandos:

### 3.1. Consultar la versión de Kali Linux

```bash
cat /etc/os-release
```

Muestra información sobre la distribución instalada.

### 3.2. Consultar el kernel

```bash
uname -r
```

Muestra la versión del kernel de Linux.

### 3.3. Consultar información completa

```bash
uname -a
```

Muestra información del kernel, arquitectura y nombre del equipo.

### 3.4. Consultar la memoria RAM

```bash
free -h
```

Permite consultar la memoria RAM utilizada, disponible y total.

### 3.5. Consultar el almacenamiento

```bash
df -h
```

Muestra el espacio utilizado y disponible en los sistemas de archivos.

## 4. Configuración de red

La conexión de red permite descargar actualizaciones, instalar herramientas y acceder a otros equipos.

### 4.1. Consultar las interfaces de red

```bash
ip addr
```

Muestra las interfaces de red y sus direcciones IP.

### 4.2. Consultar las rutas

```bash
ip route
```

Permite comprobar la puerta de enlace predeterminada y las rutas configuradas.

### 4.3. Comprobar la conexión

Podemos utilizar:

```bash
ping -c 4 8.8.8.8
```

Este comando envía cuatro paquetes ICMP para comprobar la conectividad con una dirección IP externa.

También podemos comprobar la resolución DNS:

```bash
ping -c 4 google.com
```

Si funciona el primer comando pero no el segundo, podría existir un problema de resolución DNS.

## 5. Gestión de usuarios y permisos

Linux permite gestionar diferentes usuarios y asignar permisos para controlar el acceso al sistema.

### 5.1. Consultar el usuario actual

```bash
whoami
```

Muestra el nombre del usuario que ha iniciado sesión.

### 5.2. Consultar los grupos

```bash
groups
```

Muestra los grupos a los que pertenece el usuario actual.

### 5.3. Crear un usuario

```bash
sudo adduser usuario
```

Crea un usuario nuevo y permite configurar su contraseña y otros datos.

### 5.4. Cambiar permisos

```bash
chmod 755 archivo.txt
```

Modifica los permisos de un archivo.

En este ejemplo:

- Propietario: lectura, escritura y ejecución.
- Grupo: lectura y ejecución.
- Otros usuarios: lectura y ejecución.

### 5.5. Consultar permisos

```bash
ls -l
```

Muestra los permisos, propietarios y grupos de los archivos.

## 6. Instalar herramientas básicas

Kali Linux incluye numerosas herramientas de administración y ciberseguridad.

Podemos instalar programas adicionales mediante APT.

Por ejemplo:

### 6.1. Instalar Git

```bash
sudo apt install git -y
```

Git permite gestionar versiones de proyectos y trabajar con repositorios.

### 6.2. Instalar curl

```bash
sudo apt install curl -y
```

Curl permite realizar peticiones a servidores mediante diferentes protocolos.

### 6.3. Instalar htop

```bash
sudo apt install htop -y
```

Htop permite consultar los procesos activos y el consumo de recursos del sistema.


## 7. Seguridad básica

Antes de comenzar a utilizar Kali Linux, debemos aplicar algunas medidas básicas de seguridad.

- Utilizar contraseñas seguras.
- Mantener el sistema actualizado.
- No ejecutar comandos que no comprendamos.
- Evitar utilizar la cuenta de administrador para tareas cotidianas.
- Realizar copias de seguridad.
- Descargar programas desde repositorios y fuentes oficiales.
- Utilizar las herramientas de ciberseguridad únicamente en sistemas propios o con autorización.

## 8. Comprobaciones finales

Una vez terminada la configuración, podemos realizar una pequeña comprobación del sistema.

| Comprobación | Comando |
|---|---|
| Usuario actual | `whoami` |
| Versión del sistema | `cat /etc/os-release` |
| Kernel | `uname -r` |
| Memoria RAM | `free -h` |
| Almacenamiento | `df -h` |
| Interfaces de red | `ip addr` |
| Rutas de red | `ip route` |
| Conectividad | `ping -c 4 8.8.8.8` |

## 9. Conclusión

La configuración inicial permite preparar Kali Linux para trabajar de forma más cómoda y segura.

Actualizar el sistema, conocer sus características, comprobar la conexión de red y gestionar correctamente los usuarios son tareas fundamentales para cualquier administrador de sistemas.

Estos conocimientos también servirán como base para los siguientes capítulos de esta guía.

## 10. Referencias

- Documentación oficial de Kali Linux: https://www.kali.org/docs/
- Gestión de paquetes: https://www.kali.org/docs/general-use/kali-linux-sources-list-repositories/
- Documentación de Debian: https://www.debian.org/doc/
