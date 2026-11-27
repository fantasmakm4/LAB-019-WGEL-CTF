# Reconocimiento — LAB-019

## Objetivo

Host del laboratorio: `10.65.129.9`.

## Escaneo de servicios

Nmap detectó dos puertos TCP abiertos:

- `22/tcp`: SSH, OpenSSH 7.2p2 Ubuntu 4ubuntu2.8.
- `80/tcp`: HTTP, Apache httpd 2.4.18 (Ubuntu).

La salida resumida se conserva en [nmap-inicial.txt](nmap-inicial.txt).

## Enumeración web

La página por defecto de Apache contenía un comentario que mencionaba a Jessie y sugería actualizar el sitio. La búsqueda de contenido web con Gobuster encontró `/sitemap/`. Al revisar esa ruta se encontró un directorio `.ssh` con listado habilitado y el archivo `id_rsa`.

## Observación de seguridad

Una clave SSH privada no debe formar parte del contenido público del servidor web. La copia de la clave no se incluye en este repositorio.
