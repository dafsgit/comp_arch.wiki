_la forma en la que compiló cada uno de los programas y su sintaxis, haciendo hincapié en el llamado desde
la terminal, la versión empleada del compilador en cada uno de los casos y la respuesta del sistema_

# Descripción
En esta práctica se va a realizar la comprobación del funcionamiento correcto del sistema operativo de la Raspberry llamando a dos de los compiladores incluidos: gcc y python.

Se creará un programa en C y Python que despliegue los primeros 19 números de la serie Fibonacci para lograr el propósito de la práctica. Cabe resaltar que los programas serán llamados desde la terminal en Raspbian y ninguno de los dos pide alguna entrada al usuario.

# Metodología

Se expondrá el código y se analizarán cada uno de los programas mencionados anteriormente.

## Serie Fibonacci en lenguaje C
```
#include <stdio.h>

void fibonacci(int n) {
    int sig = 1;
    int curr = 0;
    int temp = 0;
    for (int x = 1; x <= n; x++) {
        printf("%d, ", curr);
        temp = curr;
        curr = sig;
        sig = sig + temp;
    }
    printf("%d", curr);
}
```

Lo primero que se hace es llamar a la librería `stdio.h`, que es básica para usar las funciones más comunes en lenguaje C.
Después se crea una función que realiza todo el cálculo de la serie Fibonacci. Esta función recibe la posición deseada hasta donde se quiere desplegar la serie; en este caso será 18, ya que los primeros 19 números abarcan las posiciones 0 a 18.

```
int main()
{
    printf("Los primeros 19 números de la serie Fibonacci son:\n");
    int n = 18;
    fibonacci(n);

    return 0;
}
```


## Serie Fibonacci en Python


# Resultados
Para que el programa funcione como es debido, las conexiones entre los pines del Arduino y los pines de la matriz de LEDs deben ir de la siguiente manera:

| Arduino | Matriz de LEDs 8x32 |
| :---: | :---: |
| 10 | CS |
| 11 | CLK |
| 12 | DIN |
| 5V | V<sub>cc</sub> |
| Gnd | Gnd |

Cabe resaltar que no se utilizó ningún otro elemento electrónico como resistencias o algún switch.

El programa fue ejecutado y los cinco comandos fueron introducidos en un vídeo, el cual se puede ver **[aquí](https://youtu.be/5OQtZ68zGeo)**.
El vídeo muestra el monitor serial, así como la respuesta del módulo a los comandos introducidos por el usuario.

# Conclusiones
Aprendí la teoría básica de cómo funcionan los módulos en la práctica pasada, donde la matriz de LEDs también cumplió el rol del módulo controlado por Arduino a través de comunicación serial UART con un fin específico.

Gracias a la experiencia, esta práctica se me hizo mucho más sencilla pero fue interesante incorporar más comandos con más complejidad. Probablemente exista una forma más eficiente de construir el flujo de acciones que hace el programa con los comandos, pero para este ejercicio se utilizaron banderas y estructuras _if_ en la mayor parte por su fácil entendimiento y modificación.

La lógica desarrollada fue de gran ayuda para despejar algunas dudas que surgieron mientras hice la práctica pasada, pero aún me gustaría adentrarme más al tema de la comunicación entre el microprocesador y los módulos seleccionados.

# Referencias
[1] Injosoft AB. (2023). _ASCII table according to Windows-1252_. Recuperado de: https://www.ascii-code.com/

[2] Roth, J. (s/f). _gistfile1.ino_. Recuperado de: https://gist.github.com/rothwerx/700f275d078b3483509f

[3] Villalpando, J.A. (s/f). _Circuitos con Arduino. Tutorial de iniciación a Arduino: Matriz de LED de 8x8 con MAX7219_. Recuperado de: http://kio4.com/arduino/15bmatriz8x8.htm




_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_