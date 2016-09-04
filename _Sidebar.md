####Instrucciones instalacion ambiente desarrollo en Windows
--------------------------

Bajar e instalar java jdk   
Bajar e instalar eclipse  
En eclipse: help > Eclipse Market Place   
Buscar plugin maven,instalar  
Ademas es necesario instalar maven en si mismo  
Bajar maven para windows e instalar en C:\Program Files\apache-maven
Es posible que el comando mvn en la consola no este andando (comando no existe) , en ese caso correr estos :  
``setx PATH "%PATH%; C:\Program Files\apache-maven\bin" /M``  
``setX M2_HOME "C:\Program Files\apache-maven"``  

####Para Bajar el tempate de microservicios: 
#####Instalar gihub para windows 
Crear carpeta c:\<usuario>\workspace\SocialFocusBackend  
``cd c:\<usuario>\workspace\SocialFocusBackend``  
``git clone https://github.com/mariano-dim/SocialFocusBackend``  
Ya deberian estar todos los archivos en la carpeta.  

####Importar proyecto en Eclipse: 

Ir a File, Open projects from file system, elegir carpeta del template c:\<usuario>\workspace\SocialFocusBackend, Finish.  
Click derecho en la carpeta del proyecto, Maven (Run as tambien puede serivce) , clean install, y en la ventana que se abre, los goals o objetivos no pueden estar vacios.  
Llenar con clean install
Darle boton finalizar/compilar
Va a empezar a descargar dependencias y compilar el proyecto.  
Si no hay errores deberian tener el .jar en la carpeta de proyecto.  

####Ejecutar microservicio
Abrir cmd  
``java archivo.jar``  
o...  
``java.exe archivo.jar``  
o  
``c:\program files\java\jdk\bin\java.exe archivo.jar``  

En este momento ya deberian tener el server montado en su maquina y pueden acceder a las URLs que paso Mariano (la otra en github)


