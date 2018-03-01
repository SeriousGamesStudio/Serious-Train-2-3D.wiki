Aquí expondremos la arquitectura del proyecto cuando terminemos de definirla
```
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
## GameManager
GameManager es un singleton el cual se encarga de la gestion de escenas, gestion de las variables globales y de guardar la partida.
La gestion de escenas se realiza mediante una pila mediante las operaciones basicas de la pila, y la gestion del guardado de juego.
## ResourceManager
ResourceManager es un singleton el cual se encarga de la gestion de recursos, es simplemente un container donde se almacenan todos los recursos y los puedes obtener.
## DataManager
DataManager es un singleton el cual se encarga de las variables globales y de guardar y cargar el la partida.

...
...
...
- Paradigma: Vamos a utilizar una arquitectura basada en componentes y paso de mensajes
- [Jerarquía de clases]
- [API por Objetos]
- [Descriptión de Objetos](https://github.com/SeriousGamesStudio/Serious-Train-2-3D/wiki/Objetos)
