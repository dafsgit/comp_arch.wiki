# Descripción
En esta práctica se va a realizar un programa para microprocesador (Arduino) que se comunique con el usuario para controlar un módulo, que será una matriz de leds de 8 x 32 elementos. La comunicación será por puerto serial UART a 9600 bps.

Es importante mencionar que después de enviar cada comando se debe
agregar el símbolo **`!`**. Esto indicará al microcontrolador del módulo que se a terminado de enviar un mensaje. Para definir una acción en el módulo, se deben de enviar una secuencia de comandos en
un orden especifico y al finalizar cada secuencia en forma correcta, el módulo envía el mensaje **`OK!`**.

Los comandos que el usuario podrá colocar serán cinco:

- **`control!`**: _Despierta_ al módulo, es decir, le indica al módulo que debe esperar por un siguiente comando. Todas las secuencias de comandos empiezan con esta palabra.

- **`write!`**: Escribe en memoria, se guardan sólo los diez primeros elementos de la cadena recibida. La cadena de caracteres que el usuario debe introducir termina con un `*`. Este es un ejemplo de la secuencia de comandos correcta para el uso del comando:

          → control!
          → write!
          → abcdefghijklmnopqrs*
          ← OK!

- **`blank!`**: Limpia la pantalla.

          → control!
          → blank!
          ← OK!

- **`pause!`**: Detiene el movimiento de los elementos mostrados en pantalla. El primer comando manda la orden y la pantalla debe mantener el mismo frame hasta que se envíe el comando por segunda vez.

          → control!
          → pause!
          → pause!
          ← OK!

- **`show!`**: Muestra en la pantalla el mensaje guardado en memoria.

          → control!
          → show!
          ← OK!

- **`logo!`**: Despliega una animación en pantalla.

          → control!
          → logo!
          ← OK!


# Metodología
En general, el código se diseñó basándose en el ejemplo `maq4.ino` que el profesor nos proporcionó.

Antes de entrar a lo que hace cada una de las líneas del código, cabe resaltar que hay tres etapas en el programa: la declaración de variables y funciones, el setup/configuración y el loop/ciclo infinito.

Se expondrá el código y se analizará el programa en orden de acuerdo con las etapas antes mencionadas.


# Resultados
Para que el programa funcione como es debido, las conexiones entre los pines del Arduino y los pines de la matriz de LEDs deben ir de la siguiente manera:

Cabe resaltar que no se utilizó ningún otro elemento electrónico como resistencias o algún switch.
El programa fue ejecutado y los dos comandos fueron introducidos en un vídeo, el cual se puede ver **[aquí](https://youtu.be/2e19kmk5Ap0)**.

# Conclusiones


# Referencias
[1] Injosoft AB. (2023). ASCII table according to Windows-1252. Recuperado de: https://www.ascii-code.com/

[2] Roth, J. (s/f). gistfile1.ino. Recuperado de: https://gist.github.com/rothwerx/700f275d078b3483509f

[3] Villalpando, J.A. (s/f). Circuitos con Arduino. Tutorial de iniciación a Arduino: Matriz de LED de 8x8 con MAX7219. Recuperado de: http://kio4.com/arduino/15bmatriz8x8.htm




_Escrito por Dafne V. Peña Cortés (A01732610)._