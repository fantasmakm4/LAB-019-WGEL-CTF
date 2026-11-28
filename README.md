![Portada técnica de LAB-019 Wgel CTF](04-Imagenes/LAB-019-WGEL-CTF.png)

# TryHackMe Wgel CTF — LAB-019

> Artículo técnico de FANTASMA para eJPT: reconocimiento, enumeración web, acceso SSH, escalada a root con sudo/Wget y recomendaciones de seguridad.

## Ficha del laboratorio

| Campo | Detalle |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Wgel CTF |
| Laboratorio | LAB-019 |
| Dificultad | Fácil |
| IP utilizada | 10.65.129.9 |
| Usuario inicial | jessie |
| Puertos abiertos | 22/tcp SSH · 80/tcp HTTP |
| Resultado | Acceso como jessie y root verificado |

## Descripción

Este laboratorio documenta una cadena completa de pruebas sobre una máquina Linux: primero se identifican los servicios, después se enumera la aplicación web hasta encontrar una clave privada SSH publicada por error y, una vez dentro como jessie, se aprovecha una regla de sudo para wget. Wget permite escribir una nueva regla en sudoers; esa autorización habilita una shell Bash como root.

La ruta enseña dos fallos distintos que se encadenan: exposición de material de autenticación en un directorio web y concesión de privilegios excesivos a una herramienta capaz de escribir archivos. El informe describe qué observó cada paso, qué resultado produjo y qué controles habrían evitado la escalada.

## Recorrido técnico

| Fase | Qué se encontró | Qué permitió |
|---|---|---|
| 1. Reconocimiento | Nmap mostró 22/tcp (OpenSSH 7.2p2 Ubuntu) y 80/tcp (Apache 2.4.18 Ubuntu). | Acotar la superficie a SSH y web. |
| 2. Enumeración web | La página de Apache daba una pista sobre Jessie. Gobuster localizó /sitemap/ y el listado expuso /sitemap/.ssh/id_rsa. | Descargar la clave privada publicada. |
| 3. Acceso SSH | Se ajustaron los permisos de la clave a 600 y se inició sesión como jessie. | Obtener acceso local y leer la bandera de usuario. |
| 4. Revisión de sudo | sudo -l mostró que wget podía ejecutarse con privilegios de root. | Identificar una capacidad de escritura privilegiada. |
| 5. Escalada | Se creó una regla sudoers temporal y se sirvió desde el propio objetivo con Python HTTP server. La ejecución privilegiada de wget escribió esa regla en /etc/sudoers.d/. | Autorizar /bin/bash como root. |
| 6. Verificación | sudo /bin/bash abrió la shell privilegiada; id confirmó uid 0. | Completar la máquina y comprobar la bandera de root. |

## Servicios y versiones

| Puerto | Servicio | Versión observada |
|---|---|---|
| 22/tcp | SSH | OpenSSH 7.2p2 Ubuntu 4ubuntu2.8 |
| 80/tcp | HTTP | Apache httpd 2.4.18 (Ubuntu) |

## Hallazgos de seguridad

### Clave privada publicada en la web

El listado de directorios de /sitemap/.ssh/ hizo visible id_rsa. Una clave privada servida por HTTP puede permitir iniciar sesión como su titular. La clave debe retirarse y rotarse, porque borrar el archivo no revoca copias previas.

### Permiso sudo sobre wget

La autorización para ejecutar wget como root permite escribir archivos con propiedad privilegiada si se controla el origen y el destino. En el laboratorio, esa capacidad permitió añadir una regla en /etc/sudoers.d/ que autorizaba /bin/bash.

## Recomendaciones

- Retirar la clave del sitio, revocarla y generar un par nuevo.
- Desactivar el listado automático de directorios y revisar todo el contenido del document root.
- Eliminar la regla sudo para wget o limitarla a un caso de uso que no permita elegir origen ni destino.
- Aplicar el principio de mínimo privilegio a sudoers.
- Validar cambios en sudoers con visudo -c y vigilar modificaciones en /etc/sudoers.d/.
- Mantener contraseñas, claves privadas y banderas fuera de repositorios públicos.

## Estructura del repositorio

- [Informe técnico](01-Informes/INFORME-TECNICO.md): metodología, resultados, impacto y mitigaciones.
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md): puertos, versiones y enumeración web.
- [Salida resumida de Nmap](02-Reconocimiento/nmap-inicial.txt).
- [Explotación y escalada](03-Explotacion/EXPLOTACION-Y-ESCALADA.md): clave SSH y abuso de sudo/Wget.
- [Comandos explicados](06-Comandos/COMANDOS.md): secuencia reproducible del laboratorio.

## Publicación segura

Este repositorio es público. No contiene la clave privada, contraseñas ni valores de las banderas. Las ubicaciones de las banderas se documentan para orientar la verificación, pero sus valores se mantienen fuera de GitHub. Practica únicamente en la instancia autorizada de TryHackMe.
