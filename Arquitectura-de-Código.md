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
## GameManager
GameManager es un singleton el cual se encarga de la gestion de escenas, gestion de las variables globales y de guardar la partida.
La gestion de escenas se realiza mediante una pila mediante las operaciones basicas de la pila, y la gestion del guardado de juego.
```
Class GameManager
{
  public:
    GameManager();
    ~GameManager();
    void run();
    bool saveGame();
    bool loadSaveGame(string id);
    void endGame();
    void pushScene(Scene* newScene);
    void changeScene(Scene* newScene);
    void popScene();
    Game *getGame();

  private:
    Game *game;
    bool exit;
    stack<Scene*> scenes;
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