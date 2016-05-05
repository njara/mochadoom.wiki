Primero importar el proyecto en eclipse:
- import...
- Git>Projects from Git, presionamos Next
- Clone URI, presionamos Next
- en URI: copiamos la url; https://github.com/njara/mochadoom.git,
- en Authentication, poner user y password de su cuenta de GitHub, presionamos Next.
- luego de la carga aparece master en la pantalla, presionamos Next.
- Luego, presionamos Next otra vez.
- Tras la descarga de los archivos, se debe seleccionar la opción "Import as general project" y presionamos Next.
- Luego dejamos el nombre por default "mochadoom" y presionamos Finish.
- Para que eclipse lo considere como projecto java, hacer click derecho al proyecto, Configure > Convert to Maven project.
- Congratulations ya importaste el proyecto desde GitHub.

Luego de clonar el proyecto desde GitHub, veremos los pasos para compilarlo y ejecutarlo.

-Click derecho en pom.xml
- Seleccionar Run as> Maven Build...
- En la ventana emergente en la opcion Goals: colocar "verify" sin las comillas y presionar Run
- Esto genera un .jar en el directorio "target" llamado mochadoom-1.6.1-SNAPSHOT.jar (Para acceder al directorio, click derecho en el proyecto>Show in>System Explorer).
- Este jar se debe copiar en la ruta: .../src/main/config/
- Luego abrir una consola en dicho directorio y ejecutar el comando: java -jar mochadoom-1.6.1-SNAPSHOT.jar

Notas:
      En el directorio de config, existe un archivo llamado default.cfg, en el cual se pueden modificar algunas configuración como por ejemplo abrir el juego en pantalla completa, para ello, cambie el valor de "fullscreen" a "true".

By Njara and PGomez
05/04/2016