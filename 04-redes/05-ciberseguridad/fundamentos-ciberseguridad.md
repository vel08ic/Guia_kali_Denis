# Fundamentos de ciberseguridad

## 1. ¿Qué es la ciberseguridad?

La ciberseguridad es el conjunto de técnicas, herramientas y medidas utilizadas para proteger sistemas informáticos, redes, aplicaciones y datos frente a amenazas digitales.

Su objetivo es evitar accesos no autorizados, robos de información, modificaciones de datos y ataques contra los sistemas.

La ciberseguridad es fundamental tanto para usuarios particulares como para empresas y organizaciones.

## 2. Los tres pilares de la seguridad informática

La seguridad de la información se basa principalmente en tres principios conocidos como la tríada CIA.

### 2.1. Confidencialidad

Garantiza que la información solamente sea accesible para las personas autorizadas.

Ejemplos:
- Utilizar contraseñas seguras.
- Cifrar archivos importantes.
- Limitar el acceso a documentos privados.

### 2.2. Integridad

Garantiza que la información no sea modificada de forma no autorizada.

Ejemplos:
- Utilizar funciones hash para comprobar archivos.
- Controlar los permisos de escritura.
- Mantener registros de modificaciones.

### 2.3. Disponibilidad

Garantiza que los sistemas y datos estén disponibles cuando los usuarios autorizados los necesiten.

Ejemplos:
- Realizar copias de seguridad.
- Mantener los servidores actualizados.
- Disponer de sistemas de alimentación eléctrica de respaldo.

## 3. Amenazas informáticas

Una amenaza informática es cualquier circunstancia que puede provocar daños en un sistema o comprometer su seguridad.

Algunas de las amenazas más habituales son:

| Amenaza | Descripción |
|---|---|
| Malware | Software diseñado para realizar actividades maliciosas. |
| Virus | Programa malicioso que puede infectar otros archivos. |
| Troyano | Programa que aparenta ser legítimo, pero oculta funciones maliciosas. |
| Ransomware | Malware que cifra archivos o bloquea sistemas para exigir un rescate. |
| Phishing | Técnica que intenta engañar a los usuarios para obtener información. |
| Fuerza bruta | Intentos repetidos de adivinar credenciales. |
| DDoS | Ataque que intenta saturar un servicio mediante numerosas solicitudes. |
| Ingeniería social | Manipulación de personas para conseguir información o acceso. |

## 4. Vulnerabilidades y exploits

Una vulnerabilidad es un fallo o debilidad de un sistema que puede ser aprovechado para comprometer su seguridad.

Puede encontrarse en:

- Sistemas operativos.
- Aplicaciones.
- Servicios de red.
- Configuraciones incorrectas.
- Contraseñas débiles.
- Protocolos inseguros.

Un exploit es una técnica o código que aprovecha una vulnerabilidad para realizar una acción determinada.

Por ejemplo, una aplicación desactualizada puede contener una vulnerabilidad que permita ejecutar código no autorizado.

## 5. Tipos de atacantes

No todas las personas que trabajan con ciberseguridad tienen los mismos objetivos.

| Tipo | Características |
|---|---|
| White Hat | Profesionales que buscan vulnerabilidades con autorización para mejorar la seguridad. |
| Black Hat | Atacantes que utilizan sus conocimientos con fines maliciosos o ilegales. |
| Grey Hat | Personas que investigan sistemas sin autorización, aunque no siempre tengan intención de causar daños. |

Los profesionales de ciberseguridad deben trabajar siempre dentro de los límites legales y con autorización.

## 6. Seguridad ofensiva y defensiva

La ciberseguridad puede dividirse en dos grandes áreas.

### 6.1. Seguridad ofensiva

Consiste en evaluar la seguridad de los sistemas mediante técnicas de análisis y pruebas autorizadas.

Algunas actividades son:

- Pentesting.
- Auditorías de seguridad.
- Análisis de vulnerabilidades.
- Pruebas de aplicaciones web.

### 6.2. Seguridad defensiva

Se centra en proteger los sistemas, detectar amenazas y responder ante incidentes.

Algunas actividades son:

- Monitorización de redes.
- Configuración de firewalls.
- Análisis de registros.
- Detección de malware.
- Gestión de incidentes.

Ambas áreas se complementan para mejorar la seguridad de una organización.

## 7. Medidas básicas de protección

Existen diferentes medidas que ayudan a reducir los riesgos informáticos.

### 7.1. Contraseñas seguras

Las contraseñas deben ser largas, únicas y difíciles de adivinar.

Es recomendable utilizar un gestor de contraseñas y activar la autenticación multifactor cuando esté disponible.

### 7.2. Actualizaciones

Mantener actualizados los sistemas operativos y programas permite corregir vulnerabilidades conocidas.

En Kali Linux podemos actualizar los paquetes mediante:

```bash
sudo apt update
sudo apt full-upgrade
```

### 7.3. Copias de seguridad

Las copias de seguridad permiten recuperar información después de un fallo, un ataque o una pérdida accidental.

Es recomendable mantener varias copias y comprobar periódicamente que pueden restaurarse.

### 7.4. Firewall

Un firewall controla el tráfico de red que entra y sale de un sistema según unas reglas determinadas.

En Linux podemos utilizar herramientas como UFW para gestionar reglas de cortafuegos.

### 7.5. Principio de mínimo privilegio

Cada usuario y aplicación debe disponer únicamente de los permisos necesarios para realizar su función.

Esto reduce el impacto de posibles errores o compromisos de seguridad.

## 8. El papel de Kali Linux en la ciberseguridad

Kali Linux es una distribución basada en Debian diseñada para realizar tareas relacionadas con la seguridad informática.

Incluye herramientas destinadas a diferentes áreas:

| Área | Finalidad |
|---|---|
| Information Gathering | Recopilar información sobre sistemas autorizados. |
| Vulnerability Analysis | Identificar posibles vulnerabilidades. |
| Web Application Analysis | Evaluar la seguridad de aplicaciones web. |
| Password Attacks | Realizar pruebas autorizadas sobre contraseñas. |
| Sniffing & Spoofing | Analizar tráfico y determinados mecanismos de red. |
| Forensics | Investigar evidencias digitales. |
| Reporting Tools | Documentar resultados de auditorías. |

Kali Linux no hace que un sistema sea seguro por sí mismo. Es una plataforma que proporciona herramientas para analizar y evaluar la seguridad.

## 9. Ejemplo práctico: analizar la seguridad básica de un sistema

Imagina que eres el administrador de un equipo Linux y quieres realizar una primera revisión de seguridad.

Puedes comenzar con las siguientes comprobaciones:

**Paso 1. Consultar el usuario actual.**

```bash
whoami
```

**Paso 2. Consultar los usuarios conectados.**

```bash
who
```

**Paso 3. Comprobar los puertos en escucha.**

```bash
sudo ss -tulpn
```

**Paso 4. Comprobar las actualizaciones disponibles.**

```bash
sudo apt update
```

**Paso 5. Consultar los servicios activos.**

```bash
systemctl --type=service --state=running
```

Estas comprobaciones permiten obtener información inicial sobre el estado del sistema y su exposición.

## 10. Buenas prácticas de ciberseguridad

- Mantener los sistemas y aplicaciones actualizados.
- Utilizar contraseñas diferentes para cada servicio.
- Activar la autenticación multifactor.
- Realizar copias de seguridad periódicas.
- Evitar ejecutar archivos de procedencia desconocida.
- Revisar los permisos de usuarios y aplicaciones.
- Monitorizar los servicios y conexiones.
- Obtener autorización antes de realizar pruebas de seguridad.

## 11. Ejercicio práctico

Responde a las siguientes preguntas:

1. ¿Qué significa la tríada CIA?
2. ¿Cuál es la diferencia entre una amenaza y una vulnerabilidad?
3. ¿Qué es un exploit?
4. ¿Qué diferencia existe entre seguridad ofensiva y defensiva?
5. ¿Por qué es importante mantener actualizado un sistema operativo?
6. ¿Qué función tiene un firewall?
7. ¿Por qué es importante aplicar el principio de mínimo privilegio?
8. ¿Para qué se utiliza Kali Linux?

### Soluciones

1. Confidencialidad, integridad y disponibilidad.
2. Una amenaza puede causar daños; una vulnerabilidad es una debilidad que puede aprovecharse.
3. Es una técnica o código que aprovecha una vulnerabilidad.
4. La seguridad ofensiva evalúa sistemas mediante pruebas autorizadas; la defensiva protege, monitoriza y responde ante amenazas.
5. Porque permite corregir errores y vulnerabilidades conocidas.
6. Controla el tráfico de red según unas reglas.
7. Para reducir los permisos innecesarios y limitar el impacto de posibles incidentes.
8. Para realizar auditorías, pruebas de seguridad, análisis de redes y otras tareas relacionadas con la ciberseguridad.

## 12. Recursos adicionales

- [Documentación oficial de Kali Linux](https://www.kali.org/docs/)
- [INCIBE - Instituto Nacional de Ciberseguridad](https://www.incibe.es/)
- [OWASP](https://owasp.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
