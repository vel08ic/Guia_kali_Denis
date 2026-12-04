# 01. Introducción a Kali Linux

![Escritorio de Kali Linux](../images/instalacion/escritorio1.jpg)

## 1. ¿Qué es Kali Linux?

Kali Linux es una distribución de Linux basada en Debian, desarrollada y mantenida por Offensive Security.

Está especializada en ciberseguridad, auditorías de seguridad informática, análisis de redes y pruebas de penetración (Pentesting).

A diferencia de otras distribuciones como Ubuntu o Linux Mint, Kali Linux incorpora una gran colección de herramientas destinadas al análisis y evaluación de la seguridad de sistemas informáticos.

### 1.1. Características principales

- Basado en Debian.
- Código abierto.
- Gratuito.
- Diseñado para profesionales y estudiantes de ciberseguridad.
- Incluye numerosas herramientas de auditoría.
- Permite trabajar desde terminal o entorno gráfico.
- Compatible con máquinas virtuales.

### 1.2. ¿Para qué se utiliza?

Kali Linux se utiliza principalmente para:

| Área | Descripción |
|---|---|
| Pentesting | Evaluar la seguridad de sistemas informáticos. |
| Auditoría de redes | Analizar redes y detectar posibles problemas de seguridad. |
| Análisis de vulnerabilidades | Identificar debilidades en sistemas y aplicaciones. |
| Análisis forense | Examinar evidencias digitales. |
| Auditoría WiFi | Evaluar la seguridad de redes inalámbricas. |
| Seguridad web | Analizar aplicaciones y servidores web. |

---

## 2. Diferencias entre Kali Linux y otras distribuciones

Aunque todas utilizan el núcleo Linux, no todas están diseñadas para el mismo propósito.

| Distribución | Orientación |
|---|---|
| Kali Linux | Ciberseguridad y auditorías. |
| Ubuntu | Uso general y administración. |
| Debian | Estabilidad y servidores. |
| Linux Mint | Escritorio y facilidad de uso. |
| Arch Linux | Personalización y aprendizaje avanzado. |

Kali Linux no está pensado principalmente como sistema operativo de uso diario, sino como un entorno especializado en seguridad informática.

---

## 3. Entorno de trabajo

Kali Linux permite trabajar mediante diferentes interfaces.

### 3.1. Terminal

La terminal permite ejecutar comandos directamente en el sistema.

Es una de las herramientas más importantes para administrar Linux y utilizar herramientas de ciberseguridad.

Ejemplo:

```bash
whoami
```

Este comando muestra el usuario que está ejecutando la sesión.

### 3.2. Entorno gráfico

Kali Linux utiliza Xfce como entorno de escritorio predeterminado en su instalación estándar.

Desde él podemos gestionar archivos, ejecutar aplicaciones y acceder a las herramientas instaladas.

---

## 4. Arquitectura y componentes

Kali Linux utiliza diferentes componentes:

| Componente | Función |
|---|---|
| Kernel | Gestiona el hardware y los recursos del sistema. |
| Shell | Interpreta y ejecuta comandos. |
| Sistema de archivos | Organiza los archivos y directorios. |
| Gestor de paquetes | Permite instalar y actualizar software. |
| Entorno gráfico | Proporciona una interfaz visual. |

---

## 5. Comprobar la información del sistema

Podemos utilizar varios comandos para conocer las características de nuestra instalación.

### 5.1. Consultar la distribución

```bash
cat /etc/os-release
```

Muestra información sobre la distribución instalada.

### 5.2. Consultar la versión del kernel

```bash
uname -r
```

Muestra la versión del núcleo Linux.

### 5.3. Consultar toda la información del sistema

```bash
uname -a
```

Muestra información del kernel, arquitectura y nombre del equipo.

### 5.4. Consultar la arquitectura

```bash
uname -m
```

Permite conocer la arquitectura del sistema.

Ejemplos:

- `x86_64`: arquitectura de 64 bits.
- `aarch64`: arquitectura ARM de 64 bits.

---

## 6. Ventajas y desventajas

### Ventajas

- Gran cantidad de herramientas de ciberseguridad.
- Gratuito y de código abierto.
- Amplia documentación y comunidad.
- Compatible con máquinas virtuales.
- Permite realizar auditorías de seguridad.

### Desventajas

- Algunas herramientas requieren conocimientos técnicos.
- No está especialmente orientado a usuarios principiantes.
- Algunas operaciones requieren privilegios administrativos.
- No todas las herramientas son necesarias para un uso cotidiano.

---

## 7. Buenas prácticas

Al trabajar con Kali Linux es importante seguir ciertas recomendaciones:

1. Mantener el sistema actualizado.
2. No ejecutar comandos sin comprender su función.
3. Utilizar máquinas virtuales para realizar pruebas.
4. No realizar auditorías sin autorización.
5. Evitar trabajar habitualmente como usuario root.
6. Realizar copias de seguridad de los datos importantes.

---

## 8. Resumen

Kali Linux es una distribución especializada en ciberseguridad basada en Debian.

Sus principales usos son las auditorías de seguridad, el análisis de redes, las pruebas de penetración y el análisis forense.

Para trabajar correctamente con Kali Linux es importante conocer los fundamentos de Linux, la terminal, las redes y la administración de sistemas.

---

## 9. Referencias

- [Página oficial de Kali Linux](https://www.kali.org/)
- [Documentación oficial de Kali Linux](https://www.kali.org/docs/)
- [Kali Linux Tools](https://www.kali.org/tools/)
