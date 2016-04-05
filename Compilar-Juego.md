Primero importar el proyecto desde GitHub en eclipse como proyecto general de GitHub. Y luego reabrir eclipse si falla, ya que, el proyecto si se descarga. XD

- Luego compilar con Maven y en goals: verify.
- Esto genera un .jar en el directorio "target" llamado mochadoom-1.6.1-SNAPSHOT.jar 
- Este jar se debe copiar en la ruta: .../src/main/config/
- Luego abrir una consola en dicho directorio y ejecutar el comando: java -jar mochadoom-1.6.1-SNAPSHOT.jar

Notas:
      En el directorio de config, existe un archivo llamado default.cfg, en el cual se pueden modificar algunas configuración como por ejemplo abrir el juego en pantalla completa, para ello, cambie el valor de "fullscreen" a "true".

05/04/2016