## SICARIO ## 
![Esta es una imagen](https://github.com/aigora/twQ103_2122-sicario/blob/master/logo.png)

¡Bienvenido a la Wiki de Sicario!

Aquí puedes encontrar toda la información necesaria para comenzar a utilizar correctamente el programa.


# ¿Qué es Sicario? # 
Es un proyecto realizado en lenguaje C. En este juego atrévete a resolver un asesinato a base de preguntas y respuestas, donde podrás ir descartando a los posibles sospechosos hasta por fin dar con el verdadero asesino y conseguir así la mayor puntuación

![Esta es una imagen](https://github.com/aigora/twQ103_2122-sicario/blob/master/menudeinicio.png)

# ¿Qué se puede hacer en Sicario? # 
En cuanto compilas, te aparece en pantalla el nombre del juego realizado con una función, `void banner()`, te hace elegir entre el numero de jugadores que van a participar. A continuación, se muestra ante ti una menú con 4 opciones, con un código 
```
switch(){
case:
break;
}
```
donde deberás elegir la opción que prefieras, de la a-b (que podrás escribir en mayúsculas o minúsculas). Las funciones son:

* 'A' donde eliges ver el tutorial 
Aquí te cuenta de forma resumida la historia que hay por detrás del juego para que te metas en el papel de detective. Al final, se te marcan unas pautas que debes de seguir para poder completar el juego.

* 'B' comenzar el juego
Comienza presentándole el juego, y continua con la ronda de preguntas que le llevaran a distintas pistas cada vez que acierte una (las cuales se recomienda apuntar). En la pregunta final, la decisiva, deberá elegir cuál cree que es el asesino, así llegando al final del programa y obteniendo el mayor número de puntos.

* 'C' la tabla de puntuaciones
Aquí puedes ver el nombre de cada jugador que ha pasado por el juego junto con la puntuación obtenida al final del programa.

* 'D' salir del programa
Aqui se presenta otra función `void banner1 ()` donde te imprime en pantalla la siguiente imagen.
![ESta es una imagen](https://github.com/aigora/twQ103_2122-sicario/blob/master/cerrando%20el%20programa.png)

# Pruebas # 
El juego se inicia con la historia inicial, con un ``void tutorial()``, una función donde se localiza el tutorial. Aquí te explica que debes ir apuntando las pistas que vayas consiguiendo en cada pregunta para poder resolver el asesinato. Estas preguntas son bastante sencillas, las cuales un detective debe de ser capaz de responderlas. Estas preguntas son hechas a través de un código ```int main(){}```

Las pistas obtenidas, te llevan a realizar un pequeño descarte en la pregunta final. En la pregunta final y decisiva se te presentan 5 sospechosos con distintos motivos del asesinato de merinu.

![ESta es una imagen](https://github.com/aigora/twQ103_2122-sicario/blob/master/opciones.png)

Una vez adivinado el asesino, obtendrás la mayor puntuación y esta debe de ser guardada en el fichero de *puntuaciones_sicario.txt*

### DISFRUTA DEL JUEGO ### 
![](saliendodelprograma)

***
