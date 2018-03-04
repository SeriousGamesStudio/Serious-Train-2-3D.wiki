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
Game es un singleton el cual está compuesto de Managers en los que delega cada una de las funciones de la aplicación. Posee el bucle principal de la aplicación.
## GameManager
GameManager es un singleton el cual se encarga de la gestion de escenas.
La gestion de escenas se realiza mediante una pila de escenas. Esta clase implementa mediante las operaciones basicas de la pila.
Además transmite el tick hasta la escena
## ResourceManager
ResourceManager es un singleton el cual se encarga de la gestion de recursos (assets), se encarga de dar una interfaz para la carga y manipulación de los recursos
## DataManager
DataManager es un singleton el cual se encarga de almacenar el estado del juego, así como de gestionar la carga y guardado de ficheros.
## PhysicsManager
Es un singleton que se encarga de gestionar todas las físicas del juego. Contiene todo el contexto del motor de físicas, así como proporciona una interfaz para los componentes que dependen de él.
## GraphicsManager
Es un singleton que se encarga de gestionar toda la carga gráfica del juego. Contiene todo el contexto del motor gráfico (OGRE con SDL)
## InputManager
Es un singleton que se encarga de gestionar todo input generado por el usuario. Proporciona una interfaz sencilla que permite a los componentes que así lo quieran subscribirse a eventos concretros y ser avisados cuando sea sea necesario

...
...
...
- Paradigma: Vamos a utilizar una arquitectura basada en componentes y paso de mensajes
- [Jerarquía de clases]
- [API por Objetos](<!--[if IE]><meta http-equiv="X-UA-Compatible" content="IE=5,IE=9" ><![endif]--> <!DOCTYPE html> <html> <head> <title>Arquitectura</title> <meta charset="utf-8"/> </head> <body><div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#000000&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile userAgent=\&quot;Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.186 Safari/537.36\&quot; version=\&quot;8.3.5\&quot; editor=\&quot;www.draw.io\&quot; type=\&quot;device\&quot;&gt;&lt;diagram id=\&quot;41d585fc-4431-7e6f-3fce-76b01d0da160\&quot; name=\&quot;Page-1\&quot;&gt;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&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div> <script type="text/javascript" src="https://www.draw.io/js/viewer.min.js"></script> </body> </html>)
- [Descriptión de Objetos](https://github.com/SeriousGamesStudio/Serious-Train-2-3D/wiki/Objetos)
