# Instalación

### Requisitos
- Java 17 o superior.
- Un IDE para ejecutar el proyecto.

### Descargar el proyecto CleanStream
1. Acceder al repositorio: https://github.com/xesgan/cleanstream.git.
2. En la pestaña **Código** pulsar **Descargar Zip**.
3. Una vez descargado, extraer el proyecto y abrirlo con un IDE.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/db89ab31-5f68-4a5e-ac0d-d1d5e4352bac)
> El video muestra como descargar el proyecto desde Github.

### Descargar el componente MediaPolling
1. Acceder al repositorio: https://github.com/xesgan/MediaPolling.git
2. En la pestaña **Código** pulsar **Descargar Zip**.
3. Una vez descargado, extraer el proyecto, abrirlo con un IDE.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/6bda1545-ace4-4dfc-8ebd-4b4bf01c4109)
> El video muestra como descargar el componente desde Github.

### Añadir el componente MediaPolling al proyecto CleanStream
1. Abrir el componente con el IDE.
2. Click derecho sobre el proyecto --> Clean and Build.
3. Abrir el proyecto CleanStream con el IDE.
4. Instalar la dependencia RoigMediaPollingComponent-0.1.0.jar.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/0673fef6-aeb2-428b-9797-55520da7a3f5)
> El video muestra como instalar el archivo .jar en el proyecto CleanStream.

***

# Manual de uso

## Iniciar Sesión 

1. Introducir _email_ y _contraseña_. 
2. Pulsar **Login**  para acceder a la aplicación o de lo contrario pulsar **Cancelar**.
3. Opciones:
* > Show password: Permite ver la contraseña.
* > Remember me: Recordar las credenciales para auto-login.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/ce9c27bc-7793-438d-b78f-87ebd68b1453)
> Acceso mediante email y contraseña.

## Menú de opciones
1. File
* > Logout: Volvemos a la pantalla "Login"
* > Exit: Cerramos la aplicación por completo.
<img width="246" height="95" alt="Captura de pantalla 2026-03-08 205249" src="https://github.com/user-attachments/assets/63d937ca-641b-44ea-9516-1f3f82890034" />

2. Edit
* > Preferences: Permite configurar los parámetros necesarios para realizar descargas.
<img width="327" height="95" alt="Captura de pantalla 2026-03-08 205254" src="https://github.com/user-attachments/assets/c4c582a2-c2aa-4801-b56e-851790f11f21" />

3. Help
* > About: Muestra información dela persona encargada de desarrollar la aplicación.
<img width="320" height="95" alt="Captura de pantalla 2026-03-08 205259" src="https://github.com/user-attachments/assets/884729ab-3a7f-4cb1-9840-418db11c0a52" />

<br>

## Información de la aplicación
1. Help --> About
* > Nombre de la aplicación
* > Versión
* > Desarrollador
* > Recursos utilizados
<img width="406" height="353" alt="image" src="https://github.com/user-attachments/assets/96de3d47-1583-42d4-b5ee-ace5585e5715" />


## Descargar archivos

> [!IMPORTANT]
> Antes de descargar, asegúrate de configurar correctamente las preferencias:
> 
> 1. Edit → Preferences
> 2. Preferences → Binaries (campos obligatorios):
>    - yt-dlp: Indicar la ruta del archivo yt-dlp.exe
> 3. Preferences → Routes (campos obligatorios):
>    - Downloads: carpeta de destino
>    - Scan Files: carpeta a escanear
> 4. Preferences → Options (opcionales):
>    - Open when done
>    - Limit Speed
>    - Create .m3u
> 5. Save → Back para volver a la ventana principal

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/42b2f20c-48f3-4a58-b778-ab8a09fee5f0)
> Panel preferences.

### Realización de la descarga

1. Al pulsar el botón paste se copiará la URL directamente.
2. Seleccionar el formato:
* > Video: Permite establecer la calidad (1080, 720, 480).
* > Audio.
3. Iniciar la descarga pulsando el botón **Download**.
4. Si se desea cancelar la descarga, pulsar el botón **Stop**
5. Para abrir el archivo, pulsar el botón **Open Last**

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/aa39d8a0-c44a-4fb3-876a-572439020fc8)
> Realizar descarga.

## Información de la descarga

### Visualización de los datos
Al seleccionar un elemento de la lista, se mostrará la información del archivo descargado en la tabla.
- Información disponible:
* > Nombre
* > Carpeta de destino
* > Tamaño
* > MIME
* > Extensión

- Opciones extra:
* > Filtrar por tipo de extensión (Todos/mp4/mp3)
* > Seleccionar elementos descargados de la última semana.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/9b1f9db0-a5d1-4c6c-91e7-dc25b41100bd)
> Ver información del archivo descargado.

### Eliminar archivo
Seleccionar un elemento de la lista y pulsar el botón **Delete**.
Esta acción eliminará el archivo físicamente y ya no será mostrado en la lista.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/2b20e56a-8354-45f8-a175-76429e6037a0)
> Eliminar archivo.

### Subir archivo a la API
Seleccionar un elemento de la lista y pulsar el botón **Upload**.
Esta acción subirá automáticamente el archivo a la API y mostrará la etiqueta de ubicación **LOCAL+CLOUD**.

[![Ver demo](preview.png)](https://github.com/user-attachments/assets/f89e9824-6f0a-4ba7-926d-fc6d56c8365e)
> Subir archivo a la API.





