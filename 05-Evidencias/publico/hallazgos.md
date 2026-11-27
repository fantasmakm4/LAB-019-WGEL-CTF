# Hallazgos públicos — LAB-019

- Servicios abiertos observados: SSH (22/tcp) y HTTP (80/tcp).
- La página de Apache contenía un comentario que apuntaba al usuario Jessie.
- Gobuster encontró `/sitemap/`.
- El listado accesible de `/sitemap/.ssh/` reveló el nombre de un archivo de clave SSH privada.
- La clave expuesta permitió acceso SSH como Jessie.
- Una regla de sudo permitió ejecutar `/bin/bash` como root.
- El acceso root se confirmó con `whoami`.

Los valores de las banderas, la clave privada y credenciales están omitidos.
