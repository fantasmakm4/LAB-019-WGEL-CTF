# Hallazgos técnicos — LAB-019 Wgel CTF

## Reconocimiento

- Objetivo TryHackMe: 10.65.129.9.
- 22/tcp: OpenSSH 7.2p2 Ubuntu 4ubuntu2.8.
- 80/tcp: Apache httpd 2.4.18 (Ubuntu).

## Enumeración y acceso

- La portada web incluía una pista sobre Jessie.
- Gobuster encontró /sitemap/.
- El listado de /sitemap/.ssh/ expuso id_rsa.
- La clave permitió autenticación SSH como jessie.
- La clave privada no se incluye en esta publicación.

## Escalada y resultado

- sudo -l mostró autorización para ejecutar wget como root.
- Wget se utilizó para instalar una regla en /etc/sudoers.d/jessie.
- La regla permitió ejecutar /bin/bash como root.
- id verificó uid 0(root).
- Las banderas se comprobaron en ~/Documents/user_flag.txt y /root/root_flag.txt; sus valores se omiten.

## Recomendaciones

- Retirar y rotar claves privadas expuestas.
- Desactivar listados de directorios y revisar rutas web.
- Aplicar mínimo privilegio a sudo y retirar el permiso de escritura privilegiada mediante wget.
- Auditar cambios en sudoers y validar la sintaxis con visudo -c.
