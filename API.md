Aquí se expone la API de los diferentes objetos con parámetros y descripción de funcionalidad si es necesario
#### Game
- **start**(): Inicia el juego. Devuelve false si ha habido un error.
- **stop**(): Termina libera los recursos utilizados y termina la ejecución de la aplicación.
#### GameManager
- **init**(): Inicializa todas la variables, así como la primera escena.
- **tick**(): Es llamado por Game. Transmite el tick de juego a la escena activa.
- **pushScene**(Scene*): cambia la escena actual a la pasado por parámetro, guardando la anterior-
- **popScene**(): destrue la escena actual.
- **changeScene**(Scene*): reemplaza la escena actual por la pasado por parámetro.
#### Scene
- **tick**(): es llamado por el GameManger cada tick del juego y se encarga de llamar el tick() de cada entidad de la escena.
- **addListener**(MsgId, Component*): suscribe un componente a un tipo de mensaje.
- **removeListener**(MsgId, Component): desuscribe un componente a un tipo de mensaje.
- **reciveMsg**(Msg&): introduce el mensaje a la cola de mensajes.
- **whoIs**(EntityID || string): devuelve un puntero a la entidad identificada por alguno de los parámetros.
- **getNameOf**(EntityID): devuelve el nombre de la entidad con ese identificador.
- **getIdOf**(string): devuelve el identificador de la entidad con ese nombre.
- **getComponentOf**<T>(EntityId || string): devuelve el componente de tipo T de la entidad identificada por parámetro.
#### Entity
- **tick**(): es llamado por la escena a la que pertenece cada tick del juego. Llama al Update and Late Update de cada componente que lo componga
- **addComponent**(Component*): añade un componente al vector de componentes.
- **reciveMsg**(Msg): añade el mensaje a la cola de mensajes de la entidad.
- **getId**():devuelve el identificador de la entidad.
- **getName**(): devuelve el nombre de la entidad.
- **getScene**(): devuelve un puntero a la escena a la que pertenece.
#### Component
- virtual **awake**(): Método llamado justo después de inicializarse el componente.
- virtual **start**(): Método llamado justo después de awake.
- virtual **update**(): Método llamado cada tick del juego.
- virtual **lateUpdate**(): Método llamado cada tick del juego. Después del Update.
- virtual **listen**(Msg): Método que se encarga de decidir que hacer por cada mensaje al que se haya suscrito el componente.
- **isEnable**(): devuelve si el componente está habilitado o no.
- **enable**(): habilita el componente.
- **disable**(): deshabilita el componente.
- **getEntity**(): devuelve un puntero a la entidad propietaria del componente.
- protected **sendMsg**(Ms):envía mensajes a los destinatarios apropiados.
##### ObjectsFactory
- **create**(ObjectType, vector<void*>): crea y devuelve un puntero a una entidad pasada por parámetro.
