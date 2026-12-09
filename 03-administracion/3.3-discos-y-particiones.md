# Discos y particiones en Linux

## 1. Introducción

Linux permite administrar diferentes dispositivos de almacenamiento, como discos duros HDD, unidades SSD, memorias USB y discos virtuales.

La administración del almacenamiento permite consultar la capacidad disponible, identificar dispositivos, crear particiones y montar sistemas de archivos.

Es importante conocer estas operaciones para administrar correctamente un sistema Linux.

## 2. Identificación de discos y dispositivos

En Linux, los dispositivos de almacenamiento se representan mediante archivos dentro del directorio `/dev`.

Algunos ejemplos habituales son:

- `/dev/sda`: primer disco SATA o SCSI detectado.
- `/dev/sdb`: segundo disco detectado.
- `/dev/nvme0n1`: primera unidad NVMe.
- `/dev/sda1`: primera partición del disco `/dev/sda`.

Para consultar los dispositivos de almacenamiento:

```bash
lsblk
```

Para mostrar información más detallada:

```bash
sudo fdisk -l
```

## 3. Consultar el espacio de almacenamiento

Podemos utilizar diferentes comandos para conocer la capacidad de los discos.

### df

Muestra el espacio utilizado y disponible de los sistemas de archivos montados.

```bash
df -h
```

La opción `-h` muestra los tamaños en unidades fáciles de interpretar, como GB o MB.

### du

Permite consultar el espacio ocupado por archivos y directorios.

```bash
du -sh /home
```

Para consultar el tamaño de los directorios de la ubicación actual:

```bash
du -h --max-depth=1
```

## 4. ¿Qué es una partición?

Una partición es una división lógica de un dispositivo de almacenamiento.

Un disco puede contener varias particiones, cada una con su propio sistema de archivos o destinada a una función diferente.

Por ejemplo:

- Una partición para el sistema operativo.
- Una partición para los datos personales.
- Una partición para el área de intercambio (swap).

Las particiones permiten organizar el almacenamiento y separar diferentes tipos de información.

## 5. Consultar particiones con fdisk

`fdisk` es una herramienta que permite consultar y administrar tablas de particiones.

Para consultar las particiones disponibles:

```bash
sudo fdisk -l
```

Para abrir la herramienta sobre un disco concreto:

```bash
sudo fdisk /dev/sdb
```

Dentro de `fdisk` podemos utilizar diferentes opciones:

| Opción | Función |
|---|---|
| `m` | Muestra la ayuda. |
| `p` | Muestra la tabla de particiones. |
| `n` | Crea una partición. |
| `d` | Elimina una partición. |
| `w` | Guarda los cambios. |
| `q` | Sale sin guardar los cambios. |

**Advertencia:** modificar las particiones de un disco puede provocar la pérdida de datos. No realices estas operaciones sobre el disco principal sin una copia de seguridad.

## 6. Sistemas de archivos

Un sistema de archivos determina cómo se almacenan y organizan los datos en una partición.

Algunos sistemas de archivos habituales son:

| Sistema | Características |
|---|---|
| ext4 | Muy utilizado en Linux. |
| FAT32 | Compatible con numerosos dispositivos. |
| exFAT | Adecuado para memorias USB y archivos grandes. |
| NTFS | Habitual en sistemas Windows. |
| XFS | Sistema de archivos utilizado en determinados servidores Linux. |

## 7. Formatear una partición

Para utilizar una partición, normalmente debemos crear un sistema de archivos.

El comando `mkfs` permite hacerlo.

Por ejemplo, para crear un sistema ext4:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Para consultar el tipo de sistema de archivos de los dispositivos:

```bash
lsblk -f
```

**Importante:** formatear una partición elimina los datos que contiene. Comprueba cuidadosamente el dispositivo antes de ejecutar el comando.

## 8. Montar y desmontar dispositivos

En Linux, para acceder
