# Acceso inicial y escalada — LAB-019

## 1. Descubrimiento de la clave

La enumeración web encontró el directorio `/sitemap/.ssh/` y el archivo `id_rsa`. La clave se descargó para usarla durante la sesión SSH. No se conserva ni publica aquí.

## 2. Acceso SSH como Jessie

En la máquina de práctica se ajustaron los permisos de la clave descargada y se abrió la sesión SSH como `jessie`. La secuencia de referencia aparece en [COMANDOS.md](../06-Comandos/COMANDOS.md).

## 3. Escalada de privilegios

La revisión de sudo mostró que Jessie podía ejecutar `/bin/bash` como root sin contraseña. Se inició esa shell y `whoami` confirmó el contexto root.

## 4. Banderas

Durante el laboratorio se verificaron la bandera de usuario y la de root. Los valores se han omitido de la publicación pública; las rutas observadas fueron `~/Documents/user_flag.txt` y `/root/root_flag.txt`.

## Mitigaciones

- Eliminar la clave privada del directorio web, rotarla y revisar si fue reutilizada.
- Desactivar el listado de directorios y auditar el contenido publicado.
- Retirar la regla amplia de sudo para `/bin/bash`; aplicar mínimo privilegio.
