# Explotación y escalada — LAB-019 Wgel CTF

## Cadena completa

Nmap → Apache/Gobuster → /sitemap/.ssh/id_rsa → SSH como jessie → sudo wget escribe una regla sudoers → sudo /bin/bash → root.

## 1. Descubrimiento de la clave

La inspección inicial de la página web dejó una pista con el nombre Jessie. Gobuster encontró /sitemap/. El listado disponible en /sitemap/.ssh/ reveló id_rsa. La clave privada se descargó para utilizarla durante la práctica; no se publica ni se conserva en este repositorio.

## 2. Acceso como jessie

Se corrigieron los permisos locales de la clave con chmod 600 y se inició una sesión SSH en 10.65.129.9 como jessie. La identidad y los privilegios disponibles se revisaron con id y sudo -l.

## 3. Sudo/Wget a root

La regla sudo permitía ejecutar /usr/bin/wget como root. La explotación usó la función de Wget para guardar una descarga en una ruta elegida:

1. En /tmp del objetivo se preparó un archivo sudoers con una línea que autorizaba /bin/bash como root para jessie.
2. Python HTTP server sirvió ese archivo en 127.0.0.1:8000.
3. Desde la sesión SSH se ejecutó sudo /usr/bin/wget contra esa URL local y se indicó /etc/sudoers.d/jessie como destino.
4. La consulta sudo -l mostró que /bin/bash ya podía ejecutarse como root sin contraseña.
5. sudo /bin/bash abrió la shell root. id verificó uid 0.

La diferencia clave es que Bash no estaba autorizado directamente al principio; wget con privilegios permitió instalar la regla que concedió ese acceso.

## 4. Banderas

Se verificó la bandera de usuario en ~/Documents/user_flag.txt y la de root en /root/root_flag.txt. Sus valores se omiten del repositorio público.

## Mitigaciones

- Retirar y rotar la clave privada expuesta.
- Desactivar el listado de directorios y revisar rutas web no enlazadas desde la portada.
- Evitar conceder sudo a herramientas que permiten elegir una URL y un archivo de salida.
- Aplicar mínimo privilegio y revisar cambios en sudoers.
- Validar la sintaxis con visudo -c antes de desplegar reglas.
