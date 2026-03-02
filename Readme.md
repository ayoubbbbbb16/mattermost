## Despliegue de Mattermost Server con Docker (Preview)

### 🛠️ Recursos y Herramientas Utilizadas
Para la realización de esta actividad y el correcto despliegue del servidor de mensajería, se han empleado los siguientes recursos tecnológicos:

* **Máquinas Virtuales:** Uso de un entorno virtualizado con Ubuntu Server como sistema operativo base.

* **Docker:** Motor de contenedores para automatizar y simplificar el despliegue de la aplicación.

* **Imagen Docker mattermost-preview:** Imagen oficial que incluye tanto la aplicación como la base de datos en un solo paquete para facilitar pruebas.

* **PostgreSQL:** Sistema de gestión de bases de datos.

* **Terminal de Linux:** Para la ejecución de comandos de sistema, gestión de permisos y control de Docker.

* **Navegador Web:** Para el acceso a la interfaz de administración y configuración final del sitio.

## 📋 Descripción de nuestro proyecto
En este proyecto, hemos seleccionado Mattermost como nuestra plataforma de comunicación de código abierto para el trabajo en equipo.

Lo que hemos hecho ha sido optar por la versión mattermost-preview, ya que nos permite encapsular tanto la aplicación como la base de datos PostgreSQL en un solo contenedor. Gracias a esta elección, hemos facilitado enormemente la gestión y la portabilidad del sistema, logrando un despliegue rápido y ágil, que es exactamente lo que necesitábamos para este entorno académico.

## 🚀 Guía de Instalación
### **1. Preparación del Sistema**
Antes de comenzar, es necesario asegurar que el servidor esté al día y que Docker tenga los permisos correctos.

```Bash
# Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# Instalar Docker
sudo apt install docker.io -y

# Iniciar y habilitar el servicio
sudo systemctl enable --now docker

# Darle permisos a tu usuario (para no usar sudo siempre)
sudo usermod -aG docker $USER
```
⚠️ **Importante:** Después del comando usermod, cierra tu sesión de terminal y vuelve a entrar para que el cambio de grupo surta efecto.

### **2. Despliegue del Contenedor**
Utilizaremos un volumen para asegurar que los datos no se borren si se detiene o reinicia el contenedor.

```Bash
# Crear carpeta para persistencia de datos
mkdir ~/mattermost

# Lanzar el contenedor de Mattermost
docker run --name mattermost-preview -d \
  --publish 8065:8065 \
  --restart always \
  -v ~/mattermost:/mm-data \
  mattermost/mattermost-preview
```

<img width="595" height="468" alt="image" src="https://github.com/user-attachments/assets/207786a4-28d7-49fa-b475-618dbcfb625f" />


### **3. Configuración Inicial**
Abre el navegador en tu PC y accede a: ``http://TU_IP_DEL_SERVER:8065``.

* **Cuenta Admin:** Crea tu usuario principal (Administrador).

* **Equipo:** Define el nombre de tu equipo de trabajo.

* **Site URL:** Ve a System Console > Environment > Web Server y asegúrate de que la "Site URL" sea la IP de tu servidor con el puerto 8065.

## ⚙️ Comandos de AdministraciónAcción
```Bash
Acción	                        Comando

Verificar si está corriendo	    docker ps

Ver (errores)                   logs docker logs -f mattermost-preview

Detener                         servidor	docker stop mattermost-preview

Iniciar                         servidor docker start mattermost-preview

Entrar a la Base de Datos       docker exec -it mattermost-preview sudo -u
                                postgres psql mattermost
```
## ⚖️ Comparativa: Docker vs. Instalación Manual
```Bash
Característica        Docker (Contenedores)             Instalación Manual (PPA)

Complejidad           Baja (Un solo comando)            Alta (Instalación pieza por pieza)

Aislamiento           Total (Caja aislada del sistema)  Nulo (Dependencias globales)

Mantenimiento         Muy sencillo                      Complejo y tedioso

Base de Datos         Integrada y pre-configurada       Requiere instalación y config. externa
```

## ⚙️ Configuración Final y Puesta en Marcha
Una vez el contenedor está en ejecución, el despliegue se completa a través de la interfaz web siguiendo estos pasos críticos:

### **1. Acceso y Registro Inicial**
Al acceder a la IP del servidor por el puerto ``8065``, el sistema presentará la pantalla de bienvenida.

<img width="593" height="641" alt="image" src="https://github.com/user-attachments/assets/6ba0c353-3a37-455e-9445-d819521d969b" />


* **Método de acceso:** Se recomienda seleccionar **"View in Browser"** para una configuración ágil sin necesidad de software cliente adicional.

* **Creación del Administrador:** Se debe definir la cuenta "maestra" del sistema.

* **Email:** Correo administrativo (ej. ``admin@ejemplo.com``).

* **Username:** Nombre de usuario (ej. ``admin_peponcio``).

* **Password:** Contraseña segura para el control total del servidor.

### **2. Ajustes de Red**
Para que los enlaces, notificaciones e imágenes se generen correctamente, es vital que el servidor conozca su propia dirección de red.

<img width="592" height="520" alt="image" src="https://github.com/user-attachments/assets/c9f8f981-c36b-432f-a68f-30068ae0eb66" />


1. Navegar a System Console (Menú superior izquierdo).

2. Acceder a Environment > Web Server.

3. En el campo Site URL, introducir la dirección estática: ``http://192.168.109.63:8065``.

4. Guardar los cambios en el botón Save.

### **3. Estructura de Trabajo: Equipos y Canales**
Mattermost organiza la comunicación mediante Equipos. Como prueba de concepto, se ha creado el equipo:

* **Nombre del Equipo:** ``peponcio``
* **Función:** Espacio de trabajo principal donde se centralizan los canales de comunicación y la colaboración.

## ✅ Pruebas de Funcionamiento
Para confirmar que el servidor es operativo, se realizaron las siguientes pruebas:

* **Uso de Markdown:** Mensajes con negritas y bloques de código.

* **Hilos:** Organización de respuestas para evitar saturar canales.

* **Reacciones:** Uso de emojis para feedback rápido.

* **Canales:** Creación de canales públicos y privados.

## 🔍 Monitorización en Tiempo Real
Para realizar un seguimiento de la actividad del servidor o depurar posibles errores de conexión, se utiliza el volcado de registros en vivo:

```Bash
# Ver los logs del servidor en tiempo real
docker logs -f mattermost-preview
```
Este comando permite observar cómo el servidor procesa las peticiones de los usuarios y si existe algún conflicto con la base de datos interna.

## 💬 Validación Final: Prueba de Uso Real
Para cerrar el proyecto, se ha realizado una comprobación funcional dentro de la interfaz de **Mattermost**, simulando una interacción real en el equipo **erjoay**. Esto demuestra que el servidor procesa correctamente el formato de texto y la colaboración:

<img width="600" height="586" alt="image" src="https://github.com/user-attachments/assets/d02f1f5d-81e8-4612-b2bd-fcb6d5ec7d08" />


### **1. Mensaje de Bienvenida y Propósito**
Se ha publicado el siguiente mensaje para validar el alcance del servidor:
``"¡Bienvenidos al servidor de erjoay! 🚀 He desplegado esta instancia usando Docker para centralizar nuestra comunicación técnica."``

### **2. Compartición de Código**
Se ha validado el resaltado de sintaxis enviando bloques de código técnico, fundamental para equipos de desarrollo:

Para los que necesiten revisar el estado del contenedor, usad este comando:

```Bash
docker ps -a --filter name=mattermost-preview
```

### **3. Interacción y Feedback**
* **Uso de Hilos:** Se han respondido mensajes específicos para mantener la limpieza del canal.

* **Reacciones:** Uso de emojis (✅, 🚀) para confirmar la recepción de instrucciones técnicas.
