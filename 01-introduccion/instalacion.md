# Instalación de Kali Linux

![Escritorio de Kali Linux](../images/instalacion/escritorio.jpg)

## 1. Introducción

Kali Linux puede instalarse de diferentes maneras dependiendo de las necesidades del usuario y del equipo disponible.

Las opciones más habituales son:

- **Máquina virtual:** ejecutar Kali dentro de otro sistema operativo mediante VirtualBox o VMware.
- **Instalación física:** instalar Kali directamente en el disco duro de un ordenador.
- **Live USB:** iniciar Kali desde una memoria USB sin necesidad de instalarlo permanentemente.

Para comenzar, se recomienda utilizar una máquina virtual. De esta manera, podemos practicar sin modificar el sistema operativo principal del ordenador.

## 2. Requisitos del sistema

Los requisitos dependen del tipo de instalación y de las herramientas que se quieran utilizar.

Para una instalación gráfica estándar, se recomienda disponer de:

| Componente | Recomendación |
|---|---|
| Procesador | CPU de 64 bits |
| Memoria RAM | 2 GB como mínimo recomendado |
| Almacenamiento | 20 GB como mínimo recomendado |
| Arquitectura | AMD64 (x86-64) |
| Conexión a Internet | Recomendada para descargar actualizaciones |

Si utilizamos una máquina virtual, también debemos reservar recursos suficientes para el sistema operativo anfitrión.

## 3. Descargar Kali Linux

La descarga debe realizarse siempre desde la página oficial para evitar imágenes modificadas o que puedan contener software malicioso.

Página oficial:

https://www.kali.org/get-kali/

### Tipos de imágenes disponibles

Kali Linux ofrece diferentes imágenes según el tipo de instalación:

- **Installer:** imagen recomendada para instalar Kali Linux en un disco duro o máquina virtual.
- **NetInstaller:** descarga los paquetes necesarios durante la instalación mediante Internet.
- **Live:** permite iniciar Kali desde un USB sin instalarlo en el disco.
- **Virtual Machines:** máquinas virtuales ya preparadas para VirtualBox y VMware.

Para una instalación desde cero, utilizaremos la imagen Installer.

## 4. Verificar la imagen descargada

Antes de instalar el sistema, es recomendable comprobar que la imagen ISO no está dañada ni ha sido modificada.

Para ello podemos utilizar el algoritmo SHA256.

En Linux, abrimos una terminal y ejecutamos:

```bash
sha256sum nombre_archivo.iso
```

El comando calculará la huella SHA256 del archivo.

Debemos comparar el resultado con el valor publicado en la página oficial de Kali Linux.

Si ambos valores coinciden, la imagen ha superado esta comprobación.

En Windows también podemos utilizar:

```powershell
certutil -hashfile nombre_archivo.iso SHA256
```

## 5. Instalación en VirtualBox

Una de las formas más sencillas de comenzar a utilizar Kali Linux es instalarlo en una máquina virtual mediante VirtualBox.

### 5.1. Crear una máquina virtual

1. Abrir VirtualBox.
2. Pulsar sobre **Nueva**.
3. Introducir el nombre de la máquina virtual, por ejemplo `Kali Linux`.
4. Seleccionar Linux como tipo de sistema operativo.
5. Seleccionar Debian de 64 bits como versión.
6. Seleccionar la imagen ISO de Kali Linux descargada.

### 5.2. Asignar recursos

Podemos utilizar la siguiente configuración inicial:

| Recurso | Configuración |
|---|---|
| Memoria RAM | 4096 MB |
| Procesadores | 2 |
| Disco virtual | 40 GB |
| Tipo de disco | VDI |
| Almacenamiento | Dinámico |

Estos valores son orientativos y pueden modificarse dependiendo del hardware disponible.

El almacenamiento dinámico permite que el archivo del disco virtual ocupe espacio según los datos que vayamos guardando, hasta alcanzar el límite establecido.

### 5.3. Iniciar la instalación

Una vez creada la máquina virtual:

1. Seleccionar la máquina virtual.
2. Pulsar en **Iniciar**.
3. En el menú de arranque, seleccionar **Graphical install**.
4. Esperar a que se cargue el instalador.

## 6. Configuración del instalador

Durante la instalación aparecerán diferentes apartados que tendremos que completar.

### 6.1. Idioma y ubicación

Seleccionamos:

- Idioma del sistema.
- Ubicación geográfica.
- Distribución del teclado.

Estas opciones determinarán el idioma y la configuración regional del sistema.

### 6.2. Configuración de red

El instalador detectará las interfaces de red disponibles.

Después podremos configurar:

- Nombre del equipo (hostname).
- Nombre de dominio, si corresponde.

Por ejemplo, podemos utilizar:

```text
Hostname: kali
```

### 6.3. Crear usuario

Debemos introducir los datos del usuario que utilizaremos para acceder al sistema.

Se solicitará:

- Nombre completo.
- Nombre de usuario.
- Contraseña.

Es recomendable utilizar una contraseña segura y diferente de las utilizadas en otros servicios.

### 6.4. Configuración del disco

El instalador mostrará diferentes opciones para organizar el almacenamiento.

Para una máquina virtual nueva podemos seleccionar:

**Guided - use entire disk**

Esta opción utiliza el disco virtual completo para instalar Kali Linux.

Después podremos seleccionar el esquema de particionado. Si estamos empezando, podemos mantener la opción de utilizar todos los archivos en una única partición.

**Importante:** esta opción elimina los datos existentes en el disco seleccionado. Hay que comprobar siempre que estamos seleccionando el disco virtual correcto y no el disco físico del ordenador.

### 6.5. Selección de software

Durante la instalación podremos seleccionar el entorno gráfico y los paquetes de software.

Para comenzar, se recomienda mantener las opciones predeterminadas.

El entorno gráfico habitual de Kali Linux es Xfce.

### 6.6. Instalar GRUB

GRUB es el gestor de arranque que permite iniciar el sistema operativo.

El instalador preguntará si queremos instalarlo.

Seleccionamos la opción de instalar GRUB y elegimos el disco virtual correspondiente.

### 6.7. Finalizar la instalación

Cuando termine el proceso:

1. Reiniciar la máquina virtual.
2. Retirar la imagen ISO si el instalador lo solicita.
3. Esperar a que aparezca la pantalla de inicio de sesión.
4. Introducir el usuario y la contraseña creados anteriormente.

Si todo ha funcionado correctamente, ya tendremos Kali Linux instalado.

## 7. Instalación física

También podemos instalar Kali Linux directamente en un ordenador.

El procedimiento es parecido al de una máquina virtual, pero necesitaremos preparar una memoria USB arrancable con la imagen ISO.

Los pasos generales son:

1. Descargar la imagen Installer desde la página oficial.
2. Preparar una memoria USB arrancable utilizando una herramienta como Rufus o Balena Etcher.
3. Realizar una copia de seguridad de los datos importantes.
4. Acceder a la BIOS/UEFI del ordenador.
5. Seleccionar la memoria USB como dispositivo de arranque.
6. Iniciar el instalador de Kali Linux.
7. Seguir los pasos de instalación.

**Precaución:** instalar Kali en un disco físico puede eliminar los datos existentes. Antes de continuar, debemos comprobar las particiones y realizar una copia de seguridad.

## 8. Problemas habituales

| Problema | Posible solución |
|---|---|
| La máquina virtual no arranca | Comprobar que la ISO está correctamente seleccionada. |
| No aparece Debian de 64 bits | Comprobar la virtualización en BIOS/UEFI y la configuración de VirtualBox. |
| No hay conexión a Internet | Revisar el adaptador de red de VirtualBox. |
| La instalación va muy lenta | Aumentar los recursos de la máquina virtual si el equipo lo permite. |
| No aparece el disco | Revisar la configuración del almacenamiento virtual. |

## 9. Conclusión

Kali Linux ofrece diferentes métodos de instalación para adaptarse a las necesidades de cada usuario.

Para comenzar a aprender y realizar prácticas, las máquinas virtuales son una opción especialmente recomendable, ya que permiten trabajar en un entorno aislado sin modificar el sistema operativo principal.

Antes de utilizar Kali Linux, es importante comprobar que la imagen descargada procede de una fuente oficial y comprender las opciones de particionado para evitar pérdidas de información.

## 10. Referencias

- Página oficial de descarga: https://www.kali.org/get-kali/
- Documentación de instalación: https://www.kali.org/docs/installation/hard-disk-install/
- Tipos de imágenes disponibles: https://www.kali.org/docs/introduction/what-image-to-download/
- Verificación de imágenes: https://www.kali.org/docs/introduction/download-official-kali-linux-images/
