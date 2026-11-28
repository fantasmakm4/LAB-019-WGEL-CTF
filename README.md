![Portada LAB-019-WGEL-CTF](04-Imagenes/LAB-019-WGEL-CTF.png)

# LAB-019 — Wgel CTF

**Plataforma:** TryHackMe · **Dificultad:** Fácil · **Objetivo:** 10.65.129.9  
**Estado:** laboratorio completado

## Objetivo

Enumerar los servicios y rutas web, acceder al sistema mediante la clave SSH expuesta y comprobar la escalada de privilegios a root.

## Resumen

- Nmap identificó SSH (22/tcp) y HTTP (80/tcp).
- Gobuster encontró `/sitemap/`; su listado permitió localizar `/sitemap/.ssh/id_rsa`.
- La clave permitió iniciar sesión por SSH como `jessie`.
- La configuración de sudo permitió ejecutar `/bin/bash` como root.
- Se verificó el acceso root con `whoami`.

## Estructura

- `01-Informes/`: informe técnico.
- `02-Reconocimiento/`: enumeración y salida resumida de Nmap.
- `03-Explotacion/`: acceso inicial y escalada.
- `04-Imagenes/`: portada del laboratorio.
- `05-Evidencias/publico/`: hallazgos no sensibles.
- `05-Evidencias/privado/`: espacio local reservado para pruebas privadas; no subir su contenido.
- `06-Comandos/`: secuencia de comandos de referencia.

## Seguridad de la publicación

Este repositorio es público. No incluye la clave privada SSH ni los valores de las banderas. Las evidencias privadas permanecen fuera de GitHub. Revisa el contenido antes de añadir cualquier archivo nuevo.

## Recorrido

Consulta [el informe técnico](01-Informes/INFORME-TECNICO.md), [reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md), [explotación y escalada](03-Explotacion/EXPLOTACION-Y-ESCALADA.md) y [comandos](06-Comandos/COMANDOS.md).
