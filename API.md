Aquí se expone la API de los diferentes objetos con parámetros y descripción de funcionalidad si es necesario
#### GameManager
- GameManager(): Constructora del juego sólo se llama una vez por ejecución.
- run(): Buble principal del juego. No toma parámetros
#### State
- tick(): es llamado por el GameManger cada tick del juego y se encarga de llamar el tick() de cada entidad de la escena
- addMsg(const Msg& msg): añade un mensaje a la cola de mensajes de la escena
#### Entity
- tick(): es llamado por la escena a la que pertenece cada tick del juego
- 