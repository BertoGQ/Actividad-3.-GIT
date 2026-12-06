# GUÍA DE DOCKER EN DEBIAN
## Índice

[[#1. Introducción]]
[[#2. Requisitos previos]]
[[#3. Instalar Docker]]
[[#4. Comprobar que Docker funciona]]
[[#5. Comandos básicos]]
[[#6. Ejemplo práctico crear un servidor web]]
[[#7. Gestionar el servicio Docker]]
[[#8. Monitorización en tiempo real de los contenedores]]

---
## 1. Introducción

Docker es una plataforma que permite crear, ejecutar y gestionar aplicaciones mediante contenedores.

Un contenedor es un entorno aislado que incluye los elementos necesarios para ejecutar una aplicación, como sus bibliotecas, dependencias y configuraciones.

En esta guía aprenderemos a instalar Docker en Debian, comprobar su funcionamiento y utilizar sus comandos principales.

[[#Índice]]
## 2. Requisitos previos

Antes de instalar Docker, asumimos que tenemos:

- Un equipo con Debian instalado.
- Conexión a Internet.
- Permisos de administrador.
- Acceso a una terminal.
- Actualizamos el sistema:
```bash
sudo apt update && sudo apt full-upgrade -y
```

[[#Índice]]
## 3. Instalar Docker

Para instalar Docker utilizaremos el repositorio oficial de Docker.

### Paso 1. Instalar las dependencias necesarias

```bash
sudo apt install ca-certificates curl -y
```

### Paso 2. Crear el directorio de claves

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

### Paso 3. Descargar la clave GPG oficial de Docker

```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

Asignamos los permisos correspondientes:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Paso 4. Añadir el repositorio oficial

Ejecutamos el siguiente comando para configurar el repositorio de Docker:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Paso 5. Actualizar la lista de paquetes

```bash
sudo apt update
```

### Paso 6. Instalar Docker

Instalamos Docker Engine y sus componentes:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

[[#Índice]]
## 4. Comprobar que Docker funciona

Una vez finalizada la instalación, podemos comprobar la versión instalada:

```bash
docker --version
```

También podemos consultar el estado del servicio:

```bash
sudo systemctl status docker
```

Si Docker está funcionando correctamente, aparecerá el estado `active (running)`.

Para comprobar su funcionamiento ejecutamos:

```bash
sudo docker run hello-world
```

Docker descargará una imagen de prueba y ejecutará un contenedor que mostrará un mensaje de bienvenida.

[[#Índice]]

## 5. Comandos básicos

Comandos más importantes para gestionar imágenes y contenedores.

### Descargar una imagen

```bash
docker pull nginx
```

Descarga la imagen de Nginx desde Docker Hub.

### Mostrar las imágenes descargadas

```bash
docker images
```

Muestra todas las imágenes disponibles en nuestro equipo.

### Crear y ejecutar un contenedor

```bash
docker run -d -p 8080:80 --name servidor-web nginx
```

Este comando crea y ejecuta un contenedor con Nginx.

- `-d`: ejecuta el contenedor en segundo plano.
- `-p 8080:80`: conecta el puerto 8080 del equipo con el puerto 80 del contenedor.
- `--name`: establece el nombre del contenedor.
- `nginx`: indica la imagen que queremos utilizar.

### Consultar los contenedores activos

```bash
docker ps
```

Para mostrar también los contenedores detenidos:

```bash
docker ps -a
```

### Detener un contenedor

```bash
docker stop servidor-web
```

### Iniciar un contenedor detenido

```bash
docker start servidor-web
```

### Reiniciar un contenedor

```bash
docker restart servidor-web
```

### Eliminar un contenedor

```bash
docker rm servidor-web
```

Primero debemos detenerlo si está en ejecución.

### Eliminar una imagen

```bash
docker rmi nginx
```

La imagen no podrá eliminarse si todavía está siendo utilizada por algún contenedor.

### Consultar Logs del servicio

```bash
docker logs nginx
```
Con este comando consultaremos los Logs del servicio instalado en un contenedor.

[[#Índice]]

## 6. Ejemplo práctico: crear un servidor web

Vamos a poner en práctica lo aprendido creando un servidor web con Nginx.

**Paso 1.** Abrimos la terminal de Debian.

**Paso 2.** Descargamos la imagen de Nginx:

```bash
docker pull nginx
```

**Paso 3.** Creamos y ejecutamos el contenedor:

```bash
docker run -d -p 8080:80 --name servidor-web nginx
```

**Paso 4.** Comprobamos que está funcionando:

```bash
docker ps
```

**Paso 5.** Abrimos un navegador y escribimos la siguiente dirección:

```text
http://localhost:8080
```

Si todo funciona correctamente, aparecerá la página de bienvenida de Nginx.

**Paso 6.** Cuando terminemos la práctica, detenemos el contenedor:

```bash
docker stop servidor-web
```

**Paso 7.** Si queremos eliminarlo:

```bash
docker rm servidor-web
```

[[#Índice]]

## 7. Gestionar el servicio Docker

Docker funciona como un servicio del sistema que podemos administrar mediante `systemctl`.

Algunos comandos útiles son:

| Comando | Función |
|---|---|
| `sudo systemctl start docker` | Inicia Docker. |
| `sudo systemctl stop docker` | Detiene Docker. |
| `sudo systemctl restart docker` | Reinicia Docker. |
| `sudo systemctl enable docker` | Configura Docker para iniciarse automáticamente. |
| `sudo systemctl status docker` | Consulta su estado. |

[[#Índice]]

## 8. Monitorización en tiempo real de los contenedores

```bash 
sudo docker stats
```

![[docker_stats.png]]

* **CONTAINER ID:** Código único del contenedor.
* **NAME:** Nombre del contenedor
* **CPU %:** Porcentaje del consumo actual de procesador y por ejemplo puedes llegar a ver 335% de consumo en un contenedor, esto quiere decir que está usando 3,35 núcleos de CPU al 100%. En este momento qBitTorrent está consumiendo el 0.16% de 1 núcleo.
* **MEM USAGE / LIMIT:** Memoria usada por el contenedor y total de memoria instalada en el equipo.
* **MEM %:** Porcentaje de memoria total consumida por el contenedor.
* **NET I/O:** Uso de red del contenedor, I (input) descarga y O (output) subida.
* **BLOCK I/O:** Cantidad de datos escritos (I) o leídos (O) del disco duro.
* **PIDS:** Número total de hilos/procesos contabilizados en el sistema.

[[#Índice]]

## Información del proyecto

Esta documentación se ha elaborado utilizando Markdown.

El control de versiones se realiza mediante Git
y el repositorio remoto se encuentra alojado en GitHub.

## Próximas mejoras

*Como usaba Obsidian para hacer el Markdown el índice no funciona.
*Corregir también el enlace a la imagen de la sección 8.
*Revisar otros posibles problemas.

## Recomendaciones de seguridad

- No usar root para ejecutar los contenedores, usar un usuario sin privilegios.
- Usar imágenes oficiales y de fuentes reconocidas.
- Usar una red diferentes para cada contenedor.