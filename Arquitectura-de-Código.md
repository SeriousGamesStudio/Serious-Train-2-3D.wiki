Aquí expondremos la arquitectura del proyecto cuando terminemos de definirla
```
esto es una guarrada
graph TD
Main.cpp-->|Crea instancia unica de|GameManager
subgraph GameManager
GameManager
PS(Scene Stack)-->GameManager
VG(Variables Globales)-->GameManager
MEsc(Mapa De escenas)-->GameManager
end
```
# Definicion de Clases
## Game
Game es un singleton el cual es simplemente un container para almacenar GameManager, DataManager y ResourceManager.
Solo tiene 2 metodos para correr el juego y para pararlo
```
Class Game
{
  public:
//constructora y destructora
    Game();
    ~Game();

//iniciar juego
    bool start();

//detener juego
    bool stop();

//obtener GameManager
    GameManager& getDataManager();
//obtener dataManager
    DataManager& getDataManager();
//obtener resourceManager
    ResourceManager& getResourceManager();
  private:
    GameManager gameManager;
    DataManager dataManager;
    ResourceManager ResourceManager;
}
```
## GameManager
GameManager es un singleton el cual se encarga de la gestion de escenas, gestion de las variables globales y de guardar la partida.
La gestion de escenas se realiza mediante una pila mediante las operaciones basicas de la pila, y la gestion del guardado de juego.
```
Class GameManager
{
  public:
//Constructora y destructora
    GameManager(Game* g);
    ~GameManager();

//Bucle Principal de juego
    void run();

//Guardar el Juego
    bool saveGame();

//Cargar el Juego
    bool loadSaveGame(string id);

//Finalizar el bucle de juego
    void endGame();

//Gestion de la pila de escenas
    void pushScene(Scene* newScene);
    void changeScene(Scene* newScene);
    void popScene();

  private:
//puntero a juego
    Game *game;

//booleano de salida del bucle de juego
    bool exit;

//pila de escenas
    stack<Scene*> scenes;

//variables globales
    GlobalVariables variablesGlobales;
}
```
## ResourceManager
ResourceManager es un singleton el cual se encarga de la gestion de recursos, es simplemente un container donde se almacenan todos los recursos y los puedes obtener.
```
Class ResourceManager
{
  public:
//Constructora y destructora
    GameManager(Game* g);
    ~GameManager();

//Bucle Principal de juego
    void run();

//Guardar el Juego
    bool saveGame();

//Cargar el Juego
    bool loadSaveGame(string id);

//Finalizar el bucle de juego
    void endGame();

//Gestion de la pila de escenas
    void pushScene(Scene* newScene);
    void changeScene(Scene* newScene);
    void popScene();

  private:
//puntero a juego
    Game *game;

//booleano de salida del bucle de juego
    bool exit;

//pila de escenas
    stack<Scene*> scenes;

//variables globales
    GlobalVariables variablesGlobales;
}
```
...
...
...
- Paradigma: Vamos a utilizar una arquitectura basada en componentes y paso de mensajes
- [Jerarquía de clases]
- [API por Objetos]
- [Descriptión de Objetos](https://github.com/SeriousGamesStudio/Serious-Train-2-3D/wiki/Objetos)