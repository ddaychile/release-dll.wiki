# Cosas por hacer y bugs encontrados

- [BUG] Se pierde el seteo del comando id al volver a jugar luego de haber sido cambiado a observador debido a inactividad.

- [BUG] Cuando muere un jugador por un airstrike, el cuerpo debería reventar y no salir volando.

- [BUG] Cuando se bota un arma del mismo tipo que la que tiene descargada un jugador, al cambiar de armas volverá a tomar la cantidad de rondas que tenía la que se botó al suelo.

- [BUG] A veces aparece el jugador sin arma en la vista principal, pero en el servidor el resto lo ve con una. No puede disparar ni cambiar a otra arma, salvo que lo maten.

- Al recoger un arma que uno ya tiene, sólo restar la cantidad de cartuchos necesarios para llenar el inventario, el resto dejarlo en el arma botada.

- [Q2PRO] No carga la imagen de objetivos si el nombre contiene un punto, como por ejemplo el mapa "ch.doomtown".

- [BUG] Mapa `soviet7` no tiene bots axis.

- Verificar la función `WeightPlayer()` si se ejecuta siempre o sólo cuando se recoge un arma. Sería ideal que si el soldado bota todas sus armas quede más liviano y se mueva más rápido. Esto significa que la clase no determina su peso si no que la cantidad y el tipo de armas que lleva.

- Enviar comando para sacar screenshots o iniciar demo a los players que tienen seteado la variable `uf`.

# Completados

- ~~[BUG] Detección AFK se activa cuando se está en modo CTB, puede que no se esté actualizando el cálculo de los ángulos y la posición cuando se está en modo cooperativo. Con afk_time en cero no sucede, lo que indica que la comprobación funciona pero no se está actualizando el ángulo de visión ni la detección de movimiento.~~

- ~~Se deberá borrar cualquier entidad que esté ocupando espacio donde se regeneran los maletines CTB.~~

- ~~Cuando un jugador muere en el agua, el cuerpo queda con de pie y no se anima una muerte.~~

- ~~Bloquear el menu mientras se esta mostrando el MOTD.~~

- ~~Verificar cvar "fov", no debería poder modificarse en el limbo.~~

- ~~Drop_Flamed() debiera verificar la cantidad de cuchillos indicada por "knife_maxdrop"~~

- ~~Agregar nuevo comando de servidor `sv nextmap` para cambiar al siguiente mapa del maplist cuando el servidor está usando la cvar `sv_maplist`.~~

- ~~[BUG] Al cambiar de posición el maletín, se puede ver cómo se desplaza rápidamente. Buscar una forma de ocultarlo antes de cambiarle la posición, para que no se vea el traslado.~~

- ~~[BUG] En `inland1`, el maletín puede desaparecer del mapa si es que el jugador que lo portaba es aplastado por el tren. No vuelve a hacer respawn.~~

- ~~[BUG] En modo CTB, al parecer algunas muertes explosivas (reventar barriles en invade6) hacen que el maletín desaparezca y a veces queda un modelo de soldado de pie. Es como un cuerpo pero queda en una posición de pie, ya que revienta con granadas.~~

- ~~Hacer que las votaciones de dday sólo muestren mapas que tengan archivos `.ctb` si es que el modo CTB está activado.~~

- ~~Resetear los sacos al iniciar la cuenta regresiva. Se deberán eliminar los que se hayan puesto antes de iniciar y no quitar después de un freeze.~~

- ~~Agregar comandos de servidor que permitan modificar directamente los frags o puntos de un equipo. Se agregaron los comandos como `sv setkills <allied|axis> <value>` y `sv setpoints <allied|axis> <value>`.~~

- ~~Mover código de temperatura de MG42 (en ClientEndServerFrame() de p_client.c) a la función think del arma y activarlo según una cvar.~~

- ~~Revisar si `sv killplayer` mata cuando se está en modo torneo a la espera del conteo. NO LO HACE. Se deberá permitir que esta muerte se ejecute a pesar del modo torneo y durante el modo freeze.~~

- ~~Crear comando para servidor que permita congelar a los jugadores y que sólo pueda ser sacado luego de reiniciar la cuenta regresiva. Se llamará `sv freeze`.~~

- ~~Crear comando para servidor que permita detener un duelo, `sv resetcount`, sería como volverlos al modo antes de la cuenta, sin daño. Luego se reinicia como siempre con `sv startcount 20`. Se debe poner `countdownTimeLimit` a 0 para que deje de funcionar el daño.~~

- ~~Usar `STAT_TIMER2` en el hud para mostrar el tiempo restante en cualquier mapa, cuando queden menos de 100 segundos para finalizar. Actualmente se usa como "respawn timer" si propiedad `level.obj_timer` tiene un valor mayor que cero.~~

- ~~En el código existe el "Capture The Briefcase" (CTB), pero está implementado a medias y funciona sólo en modo "cooperativo" (poner `coop 1` y `deathmatch 0` y luego cambiar de mapa). Se propone extenderlo para que pueda ser jugado como nuevo modo, pero se deberán activar algunas funciones que no funcionan en modo cooperativo como el panel de puntajes. Además se deberá agregar un modelo del maletín ya que no existe uno. Los mapas debieran ser modificados con .ent para este modo, donde quedarán marcados las posiciones de las banderas y el maletín.~~

- ~~Al morir el soldado debería botar también todos sus cuchillos, si lleva más de 2. Se agregó nueva cvar `knife_maxdrop` para controlar la cantidad de chuchillos a botar.~~

- ~~[BUG] El mensaje de pie sangrante puede aparecer 2 veces si un jugador recibe dos veces un disparo, el segundo mensaje no debiera salir o no debería aplicarse la disminución del daño ya que al menos tendría 15 de vida y un balazo más debería causar una muerte instantánea. El mensaje no debería salir si el jugador tiene menos de 15 de vida y fue golpeado en el mismo lugar con un rifle de cerrojo, ya que en la primera instancia esa sería la cantidad que quedaría el jugador si recibe un balazo en el pie con un rifle.~~

- ~~[NOT-A-BUG] En observador, cuando se sigue a un jugador, el sonido de disparo no se escucha pero sí el de la recarga. Parece relacionado con Q2PRO, se cancelan los sonidos si se está dentro de una entidad.~~

- ~~[NOT-A-BUG] Al botar rifles que comparten municiones con otros (Mauser k98 y Mauser K98s por ejemplo), deberían dividirse los cartuchos de alguna forma para que al botar un rifle el otro no se quede sin cartuchos. SE DEBEN BOTAR CON `drop gun` PARA QUE NO BOTE LOS CARTUCHOS. El comando `drop weapon` BOTA CON TODOS LOS CARTUCHOS.~~

- ~~[BUG] Parece que las restricciones de clases dadas en los mapas no se estarían reseteando al cambiar de mapa y quedan fijas hasta resetear el mapa.~~

- ~~En modo torneo, debiera mostrarse un mensaje centrado que indique este estado. También podría indicarse cómo marcarse "listo" para que se inicie la cuenta regresiva.~~

- ~~No mostrar la serverimg si no está definida la cvar.~~

- ~~Ver cómo se puede implementar un "modo duelo" que se aplique al iniciar la cuenta regresiva y que mueva al spawn a cualquiera que esté fuera y no les permita salir hasta que se inicie el duelo. Esto requiere que el mapa tenga zonas "spawn_protect", ya que se deberá bloquear el avance hasta que termine la cuenta regresiva. Si no hay zonas "spawn_protect", al terminar la cuenta regresiva moverá a todos a un punto de spawn aleatorio.~~

- ~~Revisar lanzacohetes polaco que no deja lanzar en el aire, muestra un mensaje de advertencia. Se cambió la detección de movimiento a la dada por las teclas de usuario.~~

- ~~Agregar sonido de quiebre de huesos cuando se reciba un disparo de rifle en el pie. Esto ayudará a que sea más notorio el daño provocado, tal cual como sucede con los headshots. El nuevo sonido se ubicará en `misc/hitfeet.wav`.~~

- ~~[BUG] No se considera el ángulo dado en el mapa al hacer respawn a un jugador. Debería cambiarse la vista a la designada por el creador del mapa. El valor que proviene del mapa se encuentra en `ent->s.angles` pero por lo general viene en grados sexagesimales, habría que convertirlo al menos a coordenadas (x,y). Pero se debe descifrar cómo se puede cambiar la vista del usuario desde el código. Al final resultó que la función `EndObserverMode()` no estaba utilizando los ángulos dados por el punto de spawn (tal como lo hacía en `PutClientInServer()` para moverlo al punto del limbo), por lo que se corrigió `Find_Mission_Start_Point()` para que copiara bien los ángulos y luego éstos se aplicaron a los `delta_angles` para cambiar la vista.~~

- ~~Incrementa daño a 50 del Gewehr 43 italiano, M1 Garand y el SVT polaco para darle un poco más de utilidad.~~

- ~~Subametralladora rusa PPsh41 tiene desvío al disparar con la mira puesta y la Beretta 38/42 italiana se levanta mucho, se sugiere dejarlas derechas cuando la cvar `chile` está activada.~~

- ~~Agregar cvar `arty_confirm` para introducir un tiempo de espera configurable antes que el oficial reciba la confirmación del airstrike. La idea es que si lo matan mientras espera, el airstrike se cancele.~~

- ~~[BUG] Se corrigió la comprobación asociada a la cvar `arty_max`, que se encontraba sin uso real en el código, por lo que se agregó a `TeamS_t` el parámetro `arty_num` para llevar la cuenta de los airstrikes solicitados.~~

- ~~[BUG] Limitar a 1 solo airstrike por equipo en un momento. Es decir que si un oficial pide uno, si hay otro oficial no podrá solicitar otro. Deberá setearse `arty_time_restrict` al solicitar el airstrike y no al lanzar el avión.~~

- ~~[BUG] Revisar la detección de movimiento para que no aparezca el tiro impreciso. Se separó la revisión de movimiento principal de la que comprueba la mira del sniper para que esta última sólo considere el uso de las teclas de movimiento.~~

- ~~[BUG] Restricción de airstrikes debiera ser por equipo y no por jugador.~~

- ~~[BUG] El cálculo de movimiento en `ent->client->movement` depende de que el jugador apriete las teclas. Se cambió por un método que revisa cada 0.1 segundos si la entidad del jugador ha cambiado de posición.~~

- ~~[BUG] El airstrike se pierde si se mata al oficial. Se movieron las propiedades "arty_*" desde la estructura gclient_s a edict_t para evitar que se borren entre respawns.~~

- ~~El airstrike es muy lento desde que aparece el avión y permite que se pueda escapar sin mayores problemas. Se propone aumentar la velocidad del avión y la caída de las bombas. Se agregó con cvar "fast_arty", desactivada por defecto.~~

- ~~Reducir el sangrado reponiendo el bug que impedía que se contara el daño en el estómago en `ClientThink()` de `p_client.c`.~~

- ~~[BUG] Cuando quedas sangrando te puedes quedar quieto y no te morirás nunca. Pero se puede evitar y seguir moviéndose pulsando rápidamente la tecla W. Si se mezcla con saltos, eso permite seguir avanzando como si nada. Revisar cómo se calcula el movimiento `ent->client->movement` ya que si se pulsan rápido los botones de movimiento éste no marca como que se está moviendo el jugador, lo que hace que no se siga desangrando. Se propone cambiar el sangrado para que no se pueda detener mientras se queda quieto, pero se reduce su daño y se aumenta el tiempo en que se descuenta vida.~~

- ~~[BUG] En `SP_worldspawn()` de `g_spawn.c` se están fijando las cvars `knifefest` y `swords` a 0. Remover ya que por defecto están a 0 y esto las desactiva cada vez que se carga un mapa.~~

- ~~Hacer que el mensaje de las rachas aparezca en los logs del servidor.~~

- ~~[BUG] Evitar que el siguiente mapa esté vació luego de una votación, cambiar a dday2 por defecto.~~

- ~~[BUG] Drop_Shot() no bota la granada viva pero sí una granada nueva.~~

- ~~Hacer que se mueva la vista true sight cuando se dispara con infantería polaca~~

- ~~Poner el score individual en el id de la vista de observer~~

- ~~Revisar `extra_anims` para sacar animaciones del stance~~

- ~~Agregar scoreboard para stream (modo observador)~~

- ~~Protección de área de spawn de los mapas debiera proteger de cohetes y airstrikes~~

- ~~Permitir que se recoja la TNT y que se pueda botar tal como se hace con las granadas.~~

- ~~[BUG] `SelectRandomDDaySpawnPoint()` de `p_client.c` pareciera que está devolviendo NULL en algunas ocasiones y eso causa que el player aparezca en el punto del observador. Probar que ese bloque no devuelva NULL y pero que sólo devuelva si no es NULL.~~

- ~~[BUG] La cvar `knifefest` se resetea al cambiar de mapa, debiera persistir más tiempo, que se mantenga entre cambios de mapa.~~

- ~~Crear un nuevo punto de herida, dividiendo `LEG_WOUND` por la mitad y dejando la parte de arriba como herida de muslo `LEG_THIGH`. Ver `Damage_Loc()` en `g_combat.c`~~

- ~~[BUG] El scoreboard al finalizar el mapa se muestra separado cuando se cambia a las estadísticas (dos veces TAB). Se deberá verificar bien si se está en un estado en que el mapa haya terminado.~~

- ~~[BUG] La mira de los binoculares del oficial a veces se queda pegada si se intenta sacar muy rápido.~~

- ~~Revisar bolt de la snipa de los británicos, demora en pasar bala.~~

- ~~Que las armas duren 60 segundos en el suelo después de morir el soldado~~

- ~~[BUG] Cuando se recoge una pipa alemana siendo de infantería alemán y luego se bota y recoge de nuevo el rifle normal, éste aparecerá con más balas de las que permite (5) y seguirá sumando cada vez que se recoge luego de botarla.~~

- ~~[BUG] Si al jugador lo matan justo luego de encender una TNT y antes de lanzarla, al morir quedará una TNT nueva en el suelo y no la que ya se había encendido.~~

- ~~[BUG] Permitir que se caiga el arma nuevamente al recibir un disparo~~

- ~~Al quemarse un soldado no debiera poder usar sus armas, botarlas y poner los puños solamente. EXISTE UNA FUNCION LLAMADA `Drop_Flamed()` pero está comentada como sin uso.~~

- ~~[BUG] A veces no se anuncia cuando un bot muere desangrado~~

- ~~[BUG] Revisar límites de los sacos, hay variables globales que no creo que se estén borrando al iniciar el mapa~~

- ~~[BUG] Hacer que "sv listplayers" use el mismo índice que "rcon status": en q2pro se usa campo "number" de struct client_s al generar la lista.~~

- ~~Agregar comando de servidor "sv timeleft" para enviar a todos los clientes el tiempo restante.~~

- ~~Revisar que las LMG no se suban (en particular la japonesa y la británica)~~

- ~~[BUG] Pistolas propias no deben aparecer al usar `use pickup`.~~

- ~~[BUG] Team italiano se queda sin armas, salvo la Mauser98ks (la misma pipa nazi)~~