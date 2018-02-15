# Estándares de programación

- Capitaliza los nombres de clase
- Las variables van en minúscula
- El nombre de variable ha de ser inferior a 20 chars y representativo
- Si el nombre de variable consta de varias palabras utiliza `camelCase`
- Para poder identificar de forma facil y sencilla en las clases los atributos que tiene y esas cosas, se usa el siguiente canon de codificacion:
  - 
- Ninguna variable empieza por un número
- Las variables privadas llevan ‘_’ (guión bajo) como prefijo
- Queda prohibido el uso de &quot;magic numbers&quot;. Se debe reemplazar cada constante por su respectivo #define que identifique lo que representa en código.
- Siempre se debe usar indentación en cada bloque de código.
- Cada #define deberá ser escrito en letras mayúsculas sin excepción. Si la definición consiste en más de una palabra, estas deberán separarse por guiones bajos.
- Los nombres de las definiciones que previene la re-inclusión de archivos deberá ser escrita en mayúsculas y deberá de coincidir con el nombre asignado al archivo (.h)
Para el archivo hotDriver.h
```
#ifndef _HOT_DRIVER_H_
#define _HOT_DRIVER_H
...
...
#endif
```
- No uses break, si tienes que terminar un bucle antes de tiempo utiliza una condición de parada.(Con excepción de que realmente sepas lo que haces)
- Comenta los método en la cabecera del mismo y encima del propio. Por ejemplo.
```
//Funcion que devuelve el valor 0
int fun(){
...
return 0;
}
```

# Normas de creación de código

- **Don’t push master**. Trabaja siempre en la rama propia del feature del cual te estás encargando, el master por definición es la última versión estable del juego, sólo se ‘pushea’ mediante ‘merges’.
- **Don’t merge with master** Los merges son un proceso complicado del cual pueden surgir muchos problemas. Si has terminado el desarrollo de tu rama notifícalo al lead programmer, él se encargará de decidir cómo se hace. Pero sí puedes hacer merge entre tus ramas, tú (o tu equipo) debe ser responsable de que la versión resultante sea funcional.
- **Comenta tu código**. En serio, es gratis y así todos podremos entender tu fantástico trabajo.
- **Sigue los estándares de programación**. Un código uniforme
ayuda a que se entienda mejor, haciendo que el trabajo sea más
fácil para todos.
- **No seas cutre** Los apaños son sólo eso, apaños, no son soluciones, y por lo tanto nunca tienen que estar en una versión final.
- Si no sabes algo, aprende. Si no sabes cómo hacer algo investiga cómo hacerlo, mira en internet, pregunta, llora, reza, pero sácalo hacia adelante.