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
...
...
...
- Paradigma: Vamos a utilizar una arquitectura basada en componentes y paso de mensajes
- [Jerarquía de clases]
- [API por Objetos]
- [Descriptión de Objetos](https://github.com/SeriousGamesStudio/Serious-Train-2-3D/wiki/Objetos)