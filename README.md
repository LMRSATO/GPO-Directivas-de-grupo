<div align="center">

# Directivas de grupo (GPO) en Windows Server

### Un solo "reglamento" para controlar todos los ordenadores de una empresa

![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-1f3864?style=for-the-badge)
![GPO](https://img.shields.io/badge/GPO-4d97ff?style=for-the-badge)
![Hyper-V](https://img.shields.io/badge/Hyper--V-5E5E5E?style=for-the-badge)

![Ciclo](https://img.shields.io/badge/2º_ASIR-Digitech_FP-1f3864?style=flat-square)
![Módulo](https://img.shields.io/badge/Módulo-ASO-4d97ff?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square)

**[Ver guía técnica completa (PDF)](Guia_configuracion_GPO.pdf)**

</div>

---

## En pocas palabras

En una empresa puede haber decenas o cientos de ordenadores, y configurarlos uno por uno llevaría muchísimo tiempo. Para eso existe un **servidor**: un ordenador central que manda sobre los demás.

Las reglas que el servidor aplica a todos los equipos a la vez se llaman **directivas de grupo (GPO)**.

> **Ejemplo:** es como el reglamento de un colegio. El director lo escribe una sola vez y vale para todas las aulas, sin tener que explicárselo a cada alumno por separado.

---

## Qué hice

Monté una red de práctica con un **servidor** y un **ordenador de empleado**, los dos simulados dentro de mi propio ordenador. Después creé un reglamento (una GPO) que solo se aplica a un grupo concreto de usuarios.

| Regla | Qué nota el usuario |
|---|---|
| **Accesos directos automáticos** | Al entrar ya tiene en el escritorio el Bloc de notas, la herramienta de recortes y el escritorio remoto |
| **Panel de control bloqueado** | No puede cambiar la configuración del ordenador |
| **Consola y registro bloqueados** | No puede tocar las "tripas" del sistema |
| **Pendrives bloqueados** | No puede sacar ni meter información con un USB |
| **Discos ocultos** | No ve los discos internos del ordenador |
| **Mensaje de bienvenida** | Antes de entrar aparece un aviso escrito por la empresa |
| **Programa al iniciar sesión** | Se ejecuta algo automáticamente al entrar |
| **Instalación de programas bloqueada** | No puede instalar nada por su cuenta |
| **Configuración de red bloqueada** | No puede cambiar cómo se conecta a internet |
| **Carpeta compartida automática** | Le aparece sola una carpeta del servidor, como si fuera un disco más |
| **Límite de espacio** | Solo puede usar 500 MB, con un aviso a los 450 MB |

### Además

| Tarea | Explicación sencilla |
|---|---|
| **Delegar tareas** | Un grupo de usuarios puede cambiar contraseñas sin ser administrador. Es como darle a un encargado la llave de un solo armario, no la de todo el edificio |
| **Limitar una carpeta compartida** | Con la herramienta FSRM del servidor, la carpeta común no puede crecer más de lo permitido |

---

## Cómo comprobé que funciona

Después de cada regla entré en el ordenador del empleado con su usuario e intenté hacer justo lo prohibido: abrir el Panel de control, conectar un USB, instalar un programa...

![Resultado](https://img.shields.io/badge/Resultado-Todas_las_reglas_funcionan-2ea44f?style=for-the-badge)

En todos los casos el sistema lo bloqueó y mostró un aviso.

---

## Para qué sirve en la vida real

| Ventaja | Por qué |
|---|---|
| **Seguridad** | Evita que alguien instale virus o se lleve información en un pendrive |
| **Orden** | Todos los empleados trabajan con el mismo entorno |
| **Ahorro de tiempo** | Un cambio en el servidor llega a todos los ordenadores de una vez |

---

<div align="center">

**Lautaro Rojas** · Técnico en ASIR (en formación) · Málaga

[![Email](https://img.shields.io/badge/Escríbeme-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>
