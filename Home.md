Welcome to the Evidencia-1 wiki!
# Acerca de
es un programa que simula un sistema de administración de citas para un consultorio clínico.
# Proyecto
## diagrama de flujo 
![Screenshot (222)](https://user-images.githubusercontent.com/86983691/126438457-38cc6d62-df63-4f23-b765-ccbee7f48792.png)
## clases
### User
esta es la clase que se encarga de leer y guardar el archivo de Usuario, loaduser: lo lee, mientras saveUser: lo guarda
### Paciente
esta es la clase que se encarga de ordenar el nombre de del paciente
### pacientecrear
esta es la clase que se encarga de leer y guardar el archivo de paciente, loadpaciente: lo lee, mientras savepaciente: lo guarda
### Doctor
esta es la clase que se encarga de ordenar el nombre y la especialidad de del Doctor
### doctorcrear
esta es la clase que se encarga de leer y guardar el archivo de doctor, loaddoctor: lo lee, mientras savedoctor: lo guarda
### Cita
esta es la clase que se encarga de ordenar el Motivo y la fecha y hora de de la Cita
### citacrear
esta es la clase que se encarga de leer y guardar el archivo de doctor, citaload: lo lee, mientras citasave: lo guarda
### Evidencia
esta es la clase principal del programa y controla todas las demas, obtiene informacion de ellas, les da informacion y les dice que hacer
# Guías
descargar el repositorio java, hazer un nombre del proyecto, selecciona la opcion Clean and Build, despues se descarga Launch4j.
Creamos la siguiente Estructura de archivos:
```cmd
<NombreApp>
| 
├───app (contiene todos los archivos de la aplicación.)
|   ├───bin/jre1.8.0_161 (contiene el JDK de Java)
|   └───lib (Librearías externas que usamos en nuestro proyecto.)
|
└───res (contiene todos los recursos.)
    └───Output (contiene el futuro instalador.)
```

Copia el archivo .JAR en la carpeta app
Ejecuta el programa Launch4j y aplica las siguientes configuraciones:
En la pestaña basic primero elegir la ruta donde se guardara el archivo exe. En este caso sera la carpeta app.
Abajo elegir el archivo jar a convertir.
Y el icono es opcional, lo recomendable es de tamaño 35 * 35 px.
En la pestaña JRE, ingresar la versión mínima del JDK de Java que utilizaste en la creación de tu programa JAR, para ver la versión ir a: C:\Program Files\Java. En este caso sera la carpeta bin\jre1.8.0_161.
Finalmente haga clic en el icono del engranaje y te pedira un nombre, es para guardar la información no es necesario para el programa, pero igual se debe poner. En este caso lo guardaremos en la carpeta res.
Finalmente junta el archivo .exe generado con los demás archivos que necesita para funcionar
