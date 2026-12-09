# Permisos en Linux

## 1. Introducción

Linux utiliza un sistema de permisos para controlar qué usuarios pueden leer, modificar o ejecutar archivos y directorios.

Cada archivo y directorio tiene asociados tres tipos de permisos:

- **Lectura (r):** permite consultar el contenido.
- **Escritura (w):** permite modificar el contenido.
- **Ejecución (x):** permite ejecutar un archivo o acceder a un directorio.

Los permisos se aplican a tres categorías:

- **Propietario (u):** usuario propietario del archivo.
- **Grupo (g):** usuarios pertenecientes al grupo propietario.
- **Otros (o):** cualquier otro usuario del sistema.

## 2. Consultar permisos

Para consultar los permisos de archivos y directorios:

```bash
ls -l
```

Ejemplo de resultado:

```text
-rwxr-xr-- 1 denis informatica 1200 dic 9 archivo.sh
```

Interpretación:

| Parte | Significado |
|---|---|
| `-` | Es un archivo normal. |
| `rwx` | El propietario puede leer, escribir y ejecutar. |
| `r-x` | El grupo puede leer y ejecutar. |
| `r--` | Los demás usuarios solo pueden leer. |

El primer carácter indica el tipo de elemento:

- `-`: archivo normal.
- `d`: directorio.
- `l`: enlace simbólico.

## 3. Permisos en formato numérico

Linux también permite representar los permisos mediante números.

| Permiso | Valor |
|---|---:|
| Lectura (r) | 4 |
| Escritura (w) | 2 |
| Ejecución (x) | 1 |

Para calcular un permiso, se suman los valores correspondientes.

Ejemplos:

- `7` = 4 + 2 + 1 = lectura, escritura y ejecución.
- `6` = 4 + 2 = lectura y escritura.
- `5` = 4 + 1 = lectura y ejecución.
- `4` = lectura.
- `0` = ningún permiso.

Un permiso como `754` significa:

- Propietario: `7` → lectura, escritura y ejecución.
- Grupo: `5` → lectura y ejecución.
- Otros: `4` → solo lectura.

## 4. Modificar permisos con chmod

El comando `chmod` permite cambiar los permisos de archivos y directorios.

### Formato numérico

```bash
chmod 754 archivo
```

Este comando asigna:

- Propietario: lectura, escritura y ejecución.
- Grupo: lectura y ejecución.
- Otros: lectura.

Otros ejemplos:

```bash
chmod 644 documento.txt
chmod 600 privado.txt
chmod 755 script.sh
```

### Formato simbólico

También podemos modificar los permisos utilizando letras.

| Símbolo | Significado |
|---|---|
| `u` | Propietario. |
| `g` | Grupo. |
| `o` | Otros. |
| `a` | Todos. |
| `+` | Añadir permiso. |
| `-` | Quitar permiso. |
| `=` | Establecer permisos exactos. |

Ejemplos:

```bash
chmod u+x script.sh
chmod g-w documento.txt
chmod o+r documento.txt
chmod a+r archivo.txt
```

## 5. Cambiar propietario con chown

El comando `chown` permite cambiar el propietario de un archivo o directorio.

Cambiar el propietario:

```bash
sudo chown usuario archivo.txt
```

Cambiar propietario y grupo:

```bash
sudo chown usuario:grupo archivo.txt
```

Aplicar el cambio a un directorio y todo su contenido:

```bash
sudo chown -R usuario:grupo directorio/
```

La opción `-R` aplica el cambio de forma recursiva.

## 6. Cambiar grupo con chgrp

El comando `chgrp` permite modificar el grupo propietario de un archivo o directorio.

Ejemplo:

```bash
sudo chgrp informatica archivo.txt
```

También podemos aplicarlo a un directorio completo:

```bash
sudo chgrp -R informatica directorio/
```

## 7. Permisos en directorios

Los permisos de los directorios tienen un significado particular:

- **Lectura (r):** permite consultar los nombres de los elementos del directorio.
- **Escritura (w):** permite crear, eliminar y renombrar elementos, normalmente junto con el permiso de ejecución.
- **Ejecución (x):** permite acceder al directorio y atravesarlo.

Por eso, los permisos de un directorio no funcionan exactamente igual que los de un archivo.

## 8. Comandos principales

| Comando | Función |
|---|---|
| `ls -l` | Consulta los permisos. |
| `chmod` | Modifica los permisos. |
| `chown` | Cambia el propietario. |
| `chgrp` | Cambia el grupo propietario. |
| `umask` | Consulta o modifica la máscara de permisos predeterminada. |

## 9. Ejercicio práctico

Vamos a crear un directorio para un equipo de trabajo y configurar sus permisos.

**Objetivo:** practicar la administración de permisos y propietarios.

1. Crear un directorio llamado `proyecto`.
2. Crear un archivo llamado `documento.txt` dentro.
3. Consultar sus permisos.
4. Asignar al archivo el permiso `640`.
5. Crear un script llamado `inicio.sh`.
6. Asignar al script el permiso `755`.
7. Añadir permiso de escritura al grupo de `documento.txt`.
8. Consultar de nuevo los permisos.

### Solución

```bash
mkdir proyecto

touch proyecto/documento.txt

ls -l proyecto/

chmod 640 proyecto/documento.txt

touch proyecto/inicio.sh

chmod 755 proyecto/inicio.sh

chmod g+w proyecto/documento.txt

ls -l proyecto/
```

## 10. Buenas prácticas

- No conceder permisos innecesarios.
- Evitar utilizar `chmod 777` sin una justificación.
- Revisar los permisos de archivos sensibles.
- Utilizar grupos para administrar permisos de varios usuarios.
- Comprobar el propietario y grupo de los archivos.
- Tener cuidado al utilizar comandos recursivos con `-R`.

## 11. Referencias

- [Debian Wiki - File permissions](https://wiki.debian.org/Permissions)
- [Manual de chmod](https://manpages.debian.org/chmod)
- [Manual de chown](https://manpages.debian.org/chown)
