# Informe técnico — LAB-019 Wgel CTF

## Ficha

| Campo | Valor |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Wgel CTF |
| Dificultad | Fácil |
| Objetivo usado en el laboratorio | 10.65.129.9 |
| Estado | Completado |

## Resumen ejecutivo

La enumeración de los servicios mostró SSH y un servidor Apache. La inspección de la web reveló una referencia al usuario Jessie. La enumeración de directorios descubrió `/sitemap/` y un listado accesible en `/sitemap/.ssh/` que exponía el archivo de clave privada `id_rsa`. Con la clave se obtuvo una sesión SSH como Jessie. La configuración de sudo permitió ejecutar `/bin/bash` como root; el acceso se confirmó con `whoami`.

## Servicios observados

| Puerto | Servicio | Versión identificada |
|---|---|---|
| 22/tcp | SSH | OpenSSH 7.2p2 Ubuntu 4ubuntu2.8 |
| 80/tcp | HTTP | Apache httpd 2.4.18 (Ubuntu) |

## Impacto

La exposición de una clave privada en una ruta web permitió el acceso al sistema como un usuario local. Una regla de sudo con privilegios excesivos permitió escalar a root.

## Evidencias y privacidad

Se confirmaron las banderas de usuario y root durante la práctica. Sus valores, la clave privada y cualquier credencial se omiten de este repositorio público.

## Recomendaciones

1. Retirar la clave expuesta y rotarla; considerar comprometida cualquier clave privada publicada.
2. Desactivar el listado de directorios y revisar los archivos servidos por el sitio.
3. Limitar las reglas de sudo a comandos y argumentos estrictamente necesarios.
4. Auditar permisos de archivos, configuración web y registros de acceso.

## Archivos relacionados

- [Reconocimiento](../02-Reconocimiento/RECONOCIMIENTO.md)
- [Explotación y escalada](../03-Explotacion/EXPLOTACION-Y-ESCALADA.md)
- [Secuencia de comandos](../06-Comandos/COMANDOS.md)
