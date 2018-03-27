# API
Aquí se expone la API de los diferentes objetos con parámetros y descripción de funcionalidad si es necesario
## Game
- **start**(): Inicia el juego. Devuelve false si ha habido un error.
- **stop**(): libera los recursos utilizados y termina la ejecución de la aplicación.
## GameManager
- **init**(): Inicializa todas la variables, así como la primera escena.
- **tick**(): Es llamado por Game. Transmite el tick de juego a la escena activa.
- **pushScene**(Scene*): cambia la escena actual a la pasada por parámetro, guardando la anterior.
- **popScene**(): destruye la escena actual.
- **changeScene**(Scene*): reemplaza la escena actual por la pasado por parámetro.

## InputManager
Se encarga de todas las funciones del input, es decir, de capturar el teclado y raton, se basa en la librería OIS, ya que tiene compatibilidad con la ventana de ogre, y su implementación es bastante sencilla.
### Funciones
#### initInputManager(void)
**Inicializa** todas las cosas necesarias para detectar ratón y teclado, **devuelve un booleano** si ha tenido **exito**. Solo se usa una vez, ya que es un singleton.
Forma de uso
```
// al iniciar el programa y siempre despues de iniciar el GraphicsManager
initInputManager();
```
- **update**(): Es llamado por Game. **Actualiza** la situacion del teclado y del ratón.
- **addKeyListener**(OIS::KeyListener *keyListener, const std::string& instanceName): **añade** un **listener de teclado**, en el cual puedes poner un nombre de la instancia.
- **addMouseListener**(OIS::MouseListener *mouseListener, const std::string& instanceName): **añade** un **listener de raton**, en el cual puedes poner un nombre de la instancia.
- **removeKeyListener**(OIS::KeyListener *keyListener): **elimina** un **listener de teclado**, usando su **valor**.
- **removeMouseListener**(OIS::MouseListener *mouseListener): **elimina** un **listener de raton**, usando su **valor**.
- **removeKeyListener**(const std::string& instanceName): **elimina** un listener de teclado, usando su **nombre**.
- **removeMouseListener**(const std::string& instanceName): **elimina** un listener de raton, usando su **nombre**.
- **removeAllListeners**(): **elimina todos** los **listeners**.
- **removeAllKeyListeners**(): **elimina todos** los **listeners** del **teclado**.
- **removeAllMouseListeners**(): **elimina todos** los **listeners** del **ratón**.
- **getMouse**(): **devuelve** la situacion del **ratón**.
- **getKeyboard**(): **devuelve** la situacion del **teclado**.

### OIS::KeyListener
Es una clase abstracta pura propia de OIS que es como se muestra aquí
```
class KeyListener
	{
	public:
		virtual ~KeyListener() {}
		virtual bool keyPressed(const KeyEvent &arg) = 0;
		virtual bool keyReleased(const KeyEvent &arg) = 0;
};
```
Es necesario declarar `keyPressed` y `keyReleased` para que al menos el listener compile.

### OIS::MouseListener
Es una clase abstracta pura propia de OIS que es como se muestra aquí
```
class MouseListener
	{
	public:
		virtual ~MouseListener() {}
		virtual bool mouseMoved( const MouseEvent &arg ) = 0;
		virtual bool mousePressed( const MouseEvent &arg, MouseButtonID id ) = 0;
		virtual bool mouseReleased( const MouseEvent &arg, MouseButtonID id ) = 0;
};
```
Es necesario declarar `mouseMoved`, `mousePressed` y  `mouseRealeased` para que al menos el listener compile.

## SoundManager
soniquetes y esas cosas

## Scene
- **tick**(): es llamado por el GameManger cada tick del juego y se encarga de llamar el tick() de cada entidad de la escena.
- **addListener**(MsgId, Component*): suscribe un componente a un tipo de mensaje.
- **removeListener**(MsgId, Component*): desuscribe un componente a un tipo de mensaje.
- **reciveMsg**(Msg_Base*): introduce el mensaje a la cola de mensajes.
- **whoIs**(EntityID || string): devuelve un puntero a la entidad identificada por alguno de los parámetros.
- **getNameOf**(EntityID): devuelve el nombre de la entidad con ese identificador.
- **getIdOf**(string): devuelve el identificador de la entidad con ese nombre.
- **getComponentOf**<T>(EntityId || string): devuelve el componente de tipo T de la entidad identificada por parámetro.
## Entity
- **tick**(): es llamado por la escena a la que pertenece cada tick del juego. Llama al Update and Late Update de cada componente que lo componga.
- **addComponent**(Component*): añade un componente al vector de componentes.
- **reciveMsg**(Msg_Base* msg): añade el mensaje a la cola de mensajes de la entidad.
- **getId**():devuelve el identificador de la entidad.
- **getName**(): devuelve el nombre de la entidad.
- **getScene**(): devuelve un puntero a la escena a la que pertenece.
## Component
- virtual **awake**(): Método llamado justo después de inicializarse el componente.
- virtual **start**(): Método llamado justo después de awake.
- virtual **update**(): Método llamado cada tick del juego.
- virtual **lateUpdate**(): Método llamado cada tick del juego. Después del Update.
- virtual **listen**(Msg_Base * msg): Método que se encarga de decidir que hacer por cada mensaje al que se haya suscrito el componente.
- **isEnable**(): devuelve si el componente está habilitado o no.
- **enable**(): habilita el componente.
- **disable**(): deshabilita el componente.
- **getEntity**(): devuelve un puntero a la entidad propietaria del componente.
- protected **sendMsg**(Msg_Base* msg):envía mensajes a los destinatarios apropiados.
### Cómo crear un nuevo componente
- En el fichero `Components.h` añades un nuevo enumerado en el enumerado `ComponentType`.
- En el mismo fichero incluyes el `.h` del componente que estás haciendo.
- Incluye `Components.h` en el `.cpp` del nuevo componente
- En la constructora por herencia de `Component` añades como segundo parámetro el enumerado que acabas de definir.
## ObjectsFactory
- **create**(ObjectType, vector<void*>): crea y devuelve un puntero a una entidad pasada por parámetro.
