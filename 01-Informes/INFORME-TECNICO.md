# Informe técnico — TryHackMe Wgel CTF (LAB-019)

## Resumen del artículo

**FANTASMA para eJPT** · Reconocimiento · Enumeración web · Acceso SSH · Escalada a root · Recomendaciones de seguridad

## Ficha

| Campo | Valor |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Wgel CTF |
| Dificultad | Fácil |
| Objetivo | 10.65.129.9 |
| Usuario obtenido | jessie |
| Sistema observado | Ubuntu |
| Estado | Completado; uid 0 verificado |

## Objetivo y alcance

El objetivo fue enumerar los servicios de la máquina asignada, localizar una vía de acceso remota y comprobar si la configuración local permitía escalar privilegios. Todas las pruebas descritas corresponden al laboratorio autorizado de TryHackMe.

## Resumen ejecutivo

Nmap identificó SSH en 22/tcp y HTTP en 80/tcp. La página web contenía una pista sobre el usuario Jessie. La enumeración con Gobuster descubrió /sitemap/; al revisar su contenido se encontró un listado de /sitemap/.ssh/ que exponía id_rsa. La clave permitió conectarse por SSH como jessie.

La revisión de sudo mostró que jessie podía ejecutar wget con privilegios de root. Se utilizó esa capacidad para copiar a /etc/sudoers.d/ una regla preparada en el objetivo que autorizaba /bin/bash como root. Después, sudo /bin/bash abrió la shell privilegiada y la salida de id confirmó uid 0.

## Reconocimiento de servicios

| Puerto | Estado | Servicio |
|---|---|---|
| 22/tcp | Abierto | OpenSSH 7.2p2 Ubuntu 4ubuntu2.8 |
| 80/tcp | Abierto | Apache httpd 2.4.18 (Ubuntu) |

La salida resumida está en [nmap-inicial.txt](../02-Reconocimiento/nmap-inicial.txt).

## Enumeración web

La portada de Apache contenía un comentario que mencionaba a Jessie y sugería actualizar el sitio. La enumeración de rutas con Gobuster descubrió /sitemap/. Dentro se encontró el directorio oculto .ssh; su listado permitió recuperar la ruta /sitemap/.ssh/id_rsa.

La aplicación no necesitó explotación de código web: la combinación de una ruta accesible y el listado de directorios publicó material de autenticación. La clave privada no se conserva en el repositorio.

## Acceso inicial por SSH

La clave descargada se guardó localmente, se ajustaron sus permisos para que SSH la aceptara y se abrió una sesión como jessie en 10.65.129.9. La sesión permitió revisar identidad, permisos y las reglas de sudo.

Durante la máquina se verificó la bandera de usuario en ~/Documents/user_flag.txt. Su valor no se incluye en esta publicación.

## Escalada de privilegios mediante sudo/Wget

La regla inicial permitía ejecutar /usr/bin/wget como root. Como wget acepta una URL y una ruta de salida, su uso privilegiado podía escribir un archivo controlado en una ubicación protegida.

La cadena observada fue:

1. Crear en /tmp/sudoers_jessie una regla que autorizara /bin/bash como root para jessie.
2. Servir el archivo desde el objetivo con Python HTTP server en 127.0.0.1:8000.
3. Ejecutar wget mediante sudo y guardar la respuesta en /etc/sudoers.d/jessie.
4. Volver a consultar sudo -l y ejecutar sudo /bin/bash.
5. Confirmar el resultado con id; la identidad final fue uid 0(root).

La vía no consistió en que sudo autorizara Bash desde el inicio. La autorización inicial sobre wget permitió instalar la regla que después habilitó Bash.

## Impacto

- Una clave privada SSH accesible desde la web permitió obtener una sesión local.
- Una regla sudo demasiado amplia para wget permitió modificar una configuración de autorización de root.
- La escalada acabó en control total del sistema.

## Evidencias y privacidad

Las banderas de usuario y root se verificaron durante el laboratorio. Sus valores y la clave privada se omiten del repositorio público. La ubicación de la bandera de root observada fue /root/root_flag.txt.

## Recomendaciones

1. Retirar la clave privada del servidor web, revocarla y reemplazarla.
2. Desactivar el listado de directorios en Apache y revisar rutas ocultas dentro del document root.
3. Eliminar permisos sudo sobre wget cuando no sean necesarios.
4. Si wget debe ejecutarse con privilegios, restringir la operación, el destino y el origen para impedir escritura arbitraria.
5. Revisar sudoers con visudo -c y monitorizar cambios en /etc/sudoers.d/.
6. Proteger credenciales y artefactos de los laboratorios para que no terminen en repositorios públicos.

## Documentos relacionados

- [Reconocimiento](../02-Reconocimiento/RECONOCIMIENTO.md)
- [Explotación y escalada](../03-Explotacion/EXPLOTACION-Y-ESCALADA.md)
- [Comandos de referencia](../06-Comandos/COMANDOS.md)
