<h2>RU001 - Jugador/Enemigo transformación zombie</h2>  

Descripción: El jugador y los monstruos se convierten en zombies 
trancurrido un tiempo después de morir. El tiempo varía según
la dificultad seleccionada en el juego.
La probabilidad de resucitar como un determinado tipo de 
zombie varía también según la dificultad seleccionada. 
Fuente: Profesor.
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.  
Tipo de usuario asociado: Usuario de la aplicación.  

Requisitos de software asociado:  
[RS001 - Transformación Enemigo Zombie](https://github.com/njara/mochadoom/issues/2)

<h2>RU002 - Tipos Zombie</h2>  

Descripción: Deben haber 4 tipos de zombies:  
- Zombie Verde: Se mueve lento (más lento que el jugador). Si el  
el jugador o monstruo es dañado por este zombie, es envenenado  
 y el veneno produce daño leve periódicamente   
(qué tan rápido se verá a medida que se desarrolla el software).  
- Zombie Rojo: Se mueve rápido (más rápido que el jugador). Si el  
jugador o monstruo es dañado por este zombie, es envenenado  
 y el veneno produce daño moderado periódicamente.  
- Zombie Gris: No se mueve. Si el jugador o un monstruo es  
 dañado por este zombie, es envenedado y el veneno produce  
 daño periodicamente (más alto al producido por el veneno del   
Zombie Rojo).  
- Zombie Negro: Se mueve a la misma velocidad del jugador. Si  
el jugador o un monstruo es dañado por este zombie, muere.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

Requisitos de software asociado:  
[RS002 - Zombie](https://github.com/njara/mochadoom/issues/3)  
[RS003 - Color Zombie](https://github.com/njara/mochadoom/issues/4)  
[RS004 - Rapidez Zombie](https://github.com/njara/mochadoom/issues/5)  
[RS005 - Envenenamiento](https://github.com/njara/mochadoom/issues/6)

<h2>RU003 - Probabilidad de cada tipo de zombie</h2>  

Descripción: La probabilidad de resucitar como un tipo determinado de  
zombie varia de mayor a menor probabilidad en el siguiente   
orden: verde, rojo, gris y negro.  
Fuente: Profesor.
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación. 

Requisitos de software asociado:  
[RS001 - Transformación Enemigo Zombie](https://github.com/njara/mochadoom/issues/2)

<h2>RU004 - Antídoto</h2>  

Descripción: El envenenamiento se cura solo encontrando un medikit, pero no  
todos los medikits sirven para todos los tipos de envenenamiento.   
Para el veneno del zombie verde sirve cualquier medikit, para el del  
 zombie rojo sirve un medikit mediano o grande, y para el del   
zombie gris solo sirve el medikit grande.  
Fuente: Profesor.
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU005 - Apariencia Zombie</h2>  

Descripción: Los zombies tienen la misma aparencia que el monstruo/jugador  
original pero su color varía dependiendo el tipo de zombie que sea.  
pero el color varía.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Restriccion.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU006 - Daño del Zombie</h2>  

Descripción: El zombie no puede usar armas, sólo hace daño de contacto.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU007 - Inmunidad Ácido</h2>  

Descripción: El zombie no sufre daño en ríos de ácido.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU008 - Ruidos y explosiones</h2>  

Descripción: Los zombies son atraídos por ruidos y explosiones/luces.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU009 - Atraccion Zombie-Jugador y Zombie-Monstruo</h2>  

Descripción: Los zombies son atraídos por el jugador y los monstruos, cuando
alguno de estos entra en el campo de visión del zombie.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU010 - Número de Zombies</h2>  

Descripción: Al comenzar un nivel, existen zombies por defecto. La cantidad de
zombies esta determinada de la siguiente manera: se agregan X 
zombies cerca de cada monstruo ubicado en el mapa (estos
zombies serán del mismo tipo que el monstruo), y dicha cantidad X,
varía segun el nivel de dificultad seleccionado.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU011 - Horde Mode</h2>  

Descripción: Nuevo nivel de dificultad: "Horde Mode". Este modo de juego
tiene la característica de poseer muchos zombies verdes al iniciar el nivel 
en distintos lugares del mapa, donde por lo menos habrá 5 de ellos cerca del 
jugador al inicio del nivel.      
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU012 - Aguante del Jugador</h2>  

Descripción: El jugador podrá correr solo por tiempo limitado, luego de ese 
tiempo se cansa (camina lentamente y no puede correr durante
 un tiempo). El tiempo que puede correr y el tiempo que el 
jugador permanece cansado dependen de la dificultad en la que 
se está jugando.   
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  


<h2>RU013 - Cheatcodes</h2>  

Descripción: En el juego existe la capacidad de ingresar Cheatcodes. Se debe 
implementar nuevos Cheatcodes, tales como cambiar enemigos 
a zombies, poder correr sin cansarse, últimas armas (entre otros
que se pueden proponer más adelante). 
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU014 - Chearcode: Activar mapa</h2>  

Descripción: Posibilidad de ver mapa permanentemente en algun lugar 
de la pantalla, ya que por defecto para verlo se debe presionar la tecla 
Tab, y se ve en pantalla completa.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU015 - Cheatcode: Ver zombies y su tipo en el mapa</h2> 

Descripción: Posibilidad de ver zombies y su tipo en mapa.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU016 - Modo berserk</h2>  

Descripción:  Jugador inmune a daños de los zombies.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU017 - Uso alternativo en armas</h2>  

Descripción: Las armas deben tener un modo de uso alternativo que se
activa al presionar una tecla específica.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU018 - Modo alternativo Fist\Chainsaw</h2>  

Descripción: Golpea a la cabeza. Es más lento pero hace mucho más daño.   
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.

<h2>RU019 - Modo alternativo Pistol</h2>  

Descripción: Disparar bengalas (flares) que atraen a los zombies. Disparo más 
lento que la pistola normal.   
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU020 - Modo alternarivo Shotgun</h2>  

Descripción: Municiones más poderosas con efecto de zona. 
Recoil (el jugador es empujado hacia atrás por el impacto 
del disparo), el disparo es más lento que el disparo normal ya que 
es necesario recargar más veces.   
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.

<h2>RU021 - Modo alternativo Machine Gun</h2>  

Descripción: Dispara muy rápido, pero sobrecalienta y después de un tiempo 
comienza a dañar al jugador.  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.

<h2>RU022 - Modo alternativo Rocket Launcher</h2>  

Descripción: Puede acumular hasta 6 cohetes (manteniendo la tecla de disparo
alternativo presionada), y una vez que llegue a los 6 o a penas se 
suelte el boton, se lanzan los cohetes acumulados al mismo tiempo.   
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.

<h2>RU023 - Modo alternativo Plasma Gun</h2>  

Descripción: Funciona como un lanzallamas. Los zombies y monstruos tiene una 
probabilidad de prenderse y recibir daño continuo por el fuego (sprite 
de plasma se queda con ellos).
También existe la probabilidad, pero más pequeña que la anterior, de
que un monstruo o enemigo que este en llamas prenda a quienes a
otros que tenga cerca (ya sea zombie, monstruo, o incluso al mismo 
jugador).  
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.  

<h2>RU024 - Modo alternativo BFG</h2>  

Descripción: Dispara todas las municiones de una vez en todas las direcciones
Daña al jugador.    
Fuente: Profesor.  
Prioridad: Crítica.  
Estabilidad: Intransable.  
Fecha Actualización: 3/31/2016 13:22:00.  
Incremento: 0.  
Tipo: Funcional.   
Tipo de usuario asociado: Usuario de la aplicación.