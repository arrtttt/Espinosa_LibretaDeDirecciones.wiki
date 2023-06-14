# **AdressBook**

Este repositorio cuenta con la adición de un proyecto universitario llamado "AdressBook", una aplicación de consola programada en Java destinada a almacenar contactos con varios de sus datos.

LA APLICACIÓN TIENE VARIAS MEJORAS PENDIENTES, COMO QUE NO SE TENGA QUE SALIR PARA GUARDAR LOS CAMBIOS, COSA QUE NO LOGRE DARLE SOLUCIÓN HASTA EL MOMENTO. 
CODIGO 100% DE MI INVENTIVA, 0% INTELIGENCIA ARTIFICIAL NI COPIAS DE OTROS CODIGOS.

![image](https://github.com/arrtttt/LibretaDeDirecciones/assets/100862795/79eef7bf-2cee-421d-a960-f70f9fdac5ad)

La aplicación funciona a través de entradas que el usuario da, y almacena los datos en un archivo con extensión .csv accesible desde Excel.

La aplicación cuenta con 5 funciones principales:

**Cargar datos desde un archivo:**
Esta opción permite al usuario ingresar el nombre de un archivo y el programa carga las lineas de texto para que, al salir del programa se guarden en el archivo donde el programa guarda sus registros.

**Agendar contacto:**
Esta opción es la principal del programa, permitiendo al usuario agendar un contacto, con los datos: nombre, apellido, calle, ciudad, estado, código postal, correo electrónico y teléfono.

**Eliminar un contacto:**
Se le pide al usuario un nombre, y el programa elimina el contacto con el nombre que se le dio.

**Buscar un contacto:**
Se le pide al usuario un nombre, y el programa busca al contacto con el nombre que se le dio.

**Mostrar registros:**
Muestra la lista completa de contactos guardados por el usuario, incluso de ejecuciones de la aplicación previas (gracias al archivo .csv) en orden alfabético.

Guardar y Salir:
El programa guarda los registros en el archivo .csv y cierra la ejecución actual del programa.

## **Estado del sistema**
El sistema completo funciona correctamente, hasta mi pensamiento crítico, he cubierto todos los posibles errores de ejecución.

## **Lista de clases:**
### **APP.java**
Es la clase que contiene el método **main**. Cuenta con una estructura selectiva Switch, para poder administrar la elección del usuario en cuando al menú se refiere. 
Al iniciar, se crea una **lista **de tipo DatosDeRegistro, que contiene los datos que el usuario va introduciendo, o los cargados de ejecuciones pasadas, esto mediante métodos de la clase LibroDeDirecciones manipulando dicha lista.

### **DatosDeRegistro.java**
Esta clase contiene los atributos y métodos (setters, y getters) de los objetos que se guardan en la lista. Se podría decir que de esta clase se instancian los objetos de registro.

### **LibroDeDirecciones.java**
Esta clase contiene TODOS los métodos para operar con la lista de la clase Main, y lo hace recibiendo en sus métodos como parámetro la lista en sí, como algunos datos extra necesarios.

**crear y eliminar archivo**(): métodos para crear o eliminar el archivo .csv por defecto en el que el programa guarda los registros. Cuentan con manejo de excepciones.

**guardarEnArchivo**(): método para que se pasen los objetos de la lista del método Main, en forma de teto adaptado para el archivo .csv. Cuenta con manejo de excepciones.

**registrar**(): es el método principal, cuenta con una instancia de la clase DatosDeRegisrtros.java, para luego solicitar una por una las propiedades al usuario. Cuenta con manejo de excepciones.

**cargarDatosDesdeArchivo**(): Instancia un objeto lector (Bufferer reader) para poder leer un archivo, para después pasar los datos del archivo en forma de texto a una instancia de la clase DatosDeRegistro.java y guardarla en la lista principal. Toma como parámetro la lista del método Main y el nombre del archivo que se quiere tomar para cargar los datos. Cuenta con manejo de excepciones.

**eliminarPersonaPorPropiedad**(): Pide como parámetro un String, que es el nombre que el usuario ingresa para poder comprarlo con las propiedades de los objetos en la lista del Main. 

**mostrarPropiedadesPorValor**():
Muestra todas las propiedades de los objetos en la lista del Main. Funciona igual que el método de eliminarPersonaPorPropiedad(), solo que en esta ocasión no borra nada de la lista. Cuenta con manejo de excepciones.

**mostrarDatosAZ**(): Muestra todas las propiedades de los todos objetos en la lista del Main, separando cada objeto y mostrandolos por orden alfabético según su propiedad 'nombre'. Utiliza el método obtenerLineasCSV para poder tener en una lista de String las propiedades de los objetos y asi usar los métodos de la clase de java Colections, en especifico el método sort();
Cuenta con manejo de excepciones.

**obtenerLineasCSV**(): Método usado para que otros métodos funcionen. Guarda las propiedades de los objetos de la lista en Main a una lista de String. Cuenta con manejo de excepciones.

### **Menu.java**
Contiene un único método para mostrar el Menú que aparece en consola al iniciar el programa. Su propósito es para reducir el código en el método Main, aunque esto está por mejorar.

# **JAVADOC**
**Los archivos y el JavaDoc en si se encuentran en una carpeta dentro del repositorio.**

# **Diagrama de clases UML**
![AdressBook](https://github.com/arrtttt/LibretaDeDirecciones/assets/100862795/22274f17-4511-43cc-bbca-cb8b0de3d98b)
