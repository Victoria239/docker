\# Taller Práctico de Docker



Este repositorio contiene el desarrollo del taller práctico de Docker.



\## Temas trabajados



\- Verificación de instalación de Docker y Docker Compose.

\- Ejecución del primer contenedor con hello-world.

\- Uso de contenedor interactivo con Ubuntu.

\- Consulta de contenedores activos y detenidos.

\- Ejecución de servidor web con Nginx.

\- Manejo del ciclo de vida de contenedores.

\- Uso de docker exec para entrar a un contenedor activo.

\- Ejecución de múltiples contenedores desde una misma imagen.

\- Uso de MariaDB sin volumen y pérdida de datos.

\- Uso de MariaDB con volumen para persistencia.

\- Construcción de una imagen propia con Dockerfile.



\## Imagen personalizada



La carpeta `mi-imagen` contiene:



\- `Dockerfile`

\- `index.html`



La imagen se construye con:



```bash

docker build -t mi-imagen:v1 .

