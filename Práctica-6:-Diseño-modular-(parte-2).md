# Descripción
En esta práctica se va a realizar un programa para microprocesador (Arduino) que se comunique con el usuario para controlar un módulo, que será una matriz de leds de 8 x 32 elementos. La comunicación será por puerto serial UART a 9600 bps.

Es importante mencionar que después de enviar cada comando se debe
agregar el símbolo **`!`**. Esto indicará al microcontrolador del módulo que se ha terminado de enviar un mensaje. Para definir una acción en el módulo, se deben de enviar una secuencia de comandos en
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

```
#include <LedControl.h>

const byte NB_MAX7219 = 16;

const byte CS = 10;
const byte CLK = 11;
const byte DIN = 12;

LedControl lc = LedControl(DIN, CLK, CS, NB_MAX7219);

byte displayBuffer[8 * NB_MAX7219];
```

Es muy importante siempre incluir la librería con la que se está trabajando. En este caso se usó la librería `LedControl.h`, que se descargó previamente desde internet. Después se declaran constantes que ayudarán a la ejecución del programa; entre ellas se encuentran los pines a los que irán conectadas las terminales de la matriz de LEDs. La matriz tiene tres terminales importantes a parte de la alimentación: CS, CLK y DIN, que corresponden a _chip select_, _clock_ y _data in_. Estos pines se declaran en el código para tener una mejor noción y claridad de cómo se debe conectar físicamente para que el programa funcione correctamente.

Se declara la variable `lc`, del tipo `LedControl`, que es básicamente un objeto que representa a la matriz de LEDs y nos permitirá controlarla con funciones. Luego está un buffer temporal que se usará para guardar los caracteres que serán enviados a la matriz.

```
String myStr = "            aaaaaaaaaa    ";
String myHiddenStr = "            aaaaaaaaaa    ";
String opt = "";

int counter = 0;
int wrt = 0;
int written = 0;
int ctrl = 0;
int pause = 0;
int logo = 0;

unsigned long strtCtrl;
unsigned long endCtrl;
```

También son inicializadas las variables que se usarán para la lógica del ciclo infinito, que son la cadena de caracteres (_string_) que irá cambiando, la variable que contendrá la opción introducida por el usuario en la comunicación serial. Se declaran también 6 banderas que servirán para el seguimiento de acciones luego de que los comandos sean identificados, así como dos variables del tipo long que permitirán el cálculo de una diferencia de tiempo.

```
const byte alphabet[67][8] = {
  {B00000000,B00111000,B01000100,B01001100,B01010100,B01100100,B01000100,B00111000}, // 0
  {B00000000,B00010000,B00110000,B00010000,B00010000,B00010000,B00010000,B00111000}, // 1
  ...
  {B00000000,B00111000,B01000100,B01000100,B01111100,B01000100,B01000100,B01000100}, // A
  {B00000000,B01111000,B01000100,B01000100,B01111000,B01000100,B01000100,B01111000}, // B
  ...
  {B00000000,B00000000,B01111000,B00001100,B01111100,B11001100,B01110110,B00000000}, // a
  {B11100000,B01100000,B01100000,B01111100,B01100110,B01100110,B11011100,B00000000}, // b
  ...
  {B00000000,B00100000,B00110000,B00101000,B00100100,B00100011,B01000000,B10001000}, // #
  {B00000000,B00000100,B00001100,B00010100,B00100100,B11000100,B00000010,B00010001}, // $
  {B00000000,B00000100,B00001100,B00010100,B00100100,B00100011,B01000000,B10001000}, // %
  {B00000000,B00100000,B00110000,B00101000,B00100100,B11000100,B00000010,B00010001} // &
};
```

Este programa funciona con caracteres personalizados. Por esta razón, se tienen que declarar todos los caracteres (formato 8x8) por fila, de arriba hacia abajo y en binario para utilizarlos. Para efectos de esta práctica, se declararon los números, letras mayúsculas, minúsculas y cuatro símbolos. Para cumplir el requerimiento de la instrucción `logo!`, las filas en binario en realidad no corresponden a los símbolos comentados, pero con esos caracteres se mandará a llamar la animación.

![animation transition](https://github.com/dafsgit/comp_arch/blob/main/img/dMod1_1.PNG)

Se mostrará una animación de un gato que alterna movimientos de sus orejas. Al mapear los lugares de la matriz que se necesitan encender, se determinó que se ocuparán dos caracteres de 8x8 por cada gatito, que serán dos en total, entonces por eso se necesitan 4 símbolos para representar la animación completa.

El gatito negro se mandará a llamar con los símbolos “#$” y el gatito morado con “%&”. La declaración de estas animaciones se encuentra en color azul en el código expuesto anteriormente. Como se mencionó, cada valor binario corresponde a las filas del carácter de arriba hacia abajo.

```
void showdisplayBuffer()
{
  for (int n = 0; n < NB_MAX7219; n++) {
    for (int l = 0; l < 8; l++)
      lc.setRow(NB_MAX7219 - 1 - n, l, displayBuffer[8 * n + l]);
  }
}

void rotate90CW()
{
  byte tmpGrid[8];
  for (int n = 0; n < NB_MAX7219; n++) {
    memset ( tmpGrid, 0, sizeof(tmpGrid));
    for (byte r = 0; r < 8; r++)
      for (byte b = 0; b < 8; b++)
        if (bitRead(displayBuffer[8 * n + b], r)) bitSet(tmpGrid[7 - r], b);
    for (byte r = 0; r < 8; r++) displayBuffer[8 * n + r] = tmpGrid[r];
  }
}

void rotate90CCW()
{
  byte tmpGrid[8];
  for (int n = 0; n < NB_MAX7219; n++) {
    memset ( tmpGrid, 0, sizeof(tmpGrid));
    for (byte r = 0; r < 8; r++)
      for (byte b = 0; b < 8; b++)
        if (bitRead(displayBuffer[8 * n + 7 - b], r)) bitSet(tmpGrid[r], b);
    for (byte r = 0; r < 8; r++) displayBuffer[8 * n + r] = tmpGrid[r];
  }
}
```

En la parte de declaración también entran las funciones. La primera función se encarga de ir mostrando los caracteres que se encuentren en el _buffer_ con un ciclo _for_, éste a su vez contiene otro ciclo _for_ que recorre todas las filas del carácter actual y las enciende con el valor indicado en binario. La segunda y tercera función ayudan a rotar el contenido del _buffer_ según la orientación del _display_ y la animación que se requiera, rotan al sentido de las manecillas del reloj y al sentido contrario, respectivamente.

```
void pushChar(const char aChar, unsigned long scrollSpeed)
{
  byte currentPattern[8];
  byte tmpGrid[8];

  if ((aChar >= '0') && (aChar <= '9')) {
    for (int j = 0; j < 8; j++) currentPattern[j] = alphabet[aChar - '0'][j];
  } else if ((aChar >= 'A') && (aChar <= 'Z')) {
    for (int j = 0; j < 8; j++) currentPattern[j] = alphabet[aChar - 'A' + 10][j];
  } else if ((aChar >= 'a') && (aChar <= 'z')) {
    for (int j = 0; j < 8; j++) currentPattern[j] = alphabet[aChar - 'a' + 37][j];
  } else if ((aChar >= '#') && (aChar <= '&')) {
    for (int j = 0; j < 8; j++) currentPattern[j] = alphabet[aChar - '#' + 63][j];
  } else
    for (int j = 0; j < 8; j++) currentPattern[j] = alphabet[36][j];

  memset ( tmpGrid, 0, sizeof(tmpGrid));
  for (byte r = 0; r < 8; r++)
    for (byte b = 0; b < 8; b++)
      if (bitRead(currentPattern[b], r)) bitSet(tmpGrid[7 - r], b);
  for (byte r = 0; r < 8; r++) currentPattern[r] = tmpGrid[r];

  for (byte r = 0; r < 8; r++) {
    rotate90CW();
    for (int l = 1; l < 8 * NB_MAX7219; l++) displayBuffer[l - 1] = displayBuffer[l];
    displayBuffer[8 * NB_MAX7219 - 1] = currentPattern[r];
    rotate90CCW();
    showdisplayBuffer(); delay(scrollSpeed);
  }
}
```

La siguiente función empuja un carácter para que se muestre en el display. La forma en que funciona es primero analizando qué carácter se le está mandando y busca el correspondiente en el arreglo personalizado `alphabet` creado anteriormente, luego acomoda el carácter con un _grid_ temporal y rota ese resultado para luego colocarlo en el _buffer_, volverlo a rotar y finalmente mostrarlo. Utiliza un delay para moderar la velocidad de la operación.

```
void scrollTxt(const char * aString, unsigned long scrollSpeed, bool preloadDisplay)
{
  int strLength = strlen(aString);
  int currentChar = 0;

  memset (displayBuffer, 0, sizeof(displayBuffer));
  if (preloadDisplay) {
    // preload the display
    for (currentChar = 0; currentChar < NB_MAX7219; currentChar++) {
      if (currentChar < strLength) {
        if ((aString[currentChar] >= '0') && (aString[currentChar] <= '9')) {
          for (int j = 0; j < 8; j++) displayBuffer[8 * currentChar + j] = alphabet[aString[currentChar] - '0'][j];
        } else if ((aString[currentChar] >= 'A') && (aString[currentChar] <= 'Z')) {
          for (int j = 0; j < 8; j++) displayBuffer[8 * currentChar + j] = alphabet[aString[currentChar] - 'A' + 10][j];
        } else if ((aString[currentChar] >= 'a') && (aString[currentChar] <= 'z')) {
          for (int j = 0; j < 8; j++) displayBuffer[8 * currentChar + j] = alphabet[aString[currentChar] - 'a' + 37][j];
        } else if ((aString[currentChar] >= '#') && (aString[currentChar] <= '&')) {
          for (int j = 0; j < 8; j++) displayBuffer[8 * currentChar + j] = alphabet[aString[currentChar] - '#' + 63][j];
        } else
          for (int j = 0; j < 8; j++) displayBuffer[8 * currentChar + j] = alphabet[36][j];
      }
    }
    showdisplayBuffer(); delay(scrollSpeed * 4ul);
  }
  
  if(pause == 0){
    while (currentChar < strLength + NB_MAX7219) {
      byte currentPattern[8];
      byte tmpGrid[8];
      if ( currentChar < strLength) pushChar(aString[currentChar], scrollSpeed);
      //else pushChar(' ', scrollSpeed); // pad with spaces
      currentChar++;
    }
  }
  
}
```

La siguiente función es quien recibe todo el texto a mostrar de manera ciclada. Primero precarga el _buffer_ con los primeros contenidos del _string_ y lo muestra, para después empezar a rotar el texto restante, usando la función anterior, que empuja cada carácter. Cabe resaltar que rotar el texto sucede si la bandera `pause` no está activa, pues se enciende cuando se haya introducido el comando `pause!`.

```
void setup()
{
  Serial.begin(9600);
  for (int index = 0; index < NB_MAX7219; index++) { // NB_MAX7219 similar to lc.getDeviceCount()
    lc.shutdown(index, false);
    lc.setIntensity(index, 4); // (0~15)
    lc.clearDisplay(index);
  }
}
```

La segunda etapa del programa consiste en configurar el microprocesador, en este caso se utilizó Arduino. Se indica que la comunicación serial será a 9600 bps y por medio de un ciclo _for_, la matriz de LEDs se enciende, se coloca la intensidad deseada y se limpia para dejarla lista para usar.

```
void loop()
{
  if (Serial.available()) {
    
    if(wrt == 0){
      opt = Serial.readStringUntil('!');  
    }else{
      opt = Serial.readStringUntil('*');
      wrt = 0;
      written = 1;
    }
    
    opt.replace("\n", "");
```

La última etapa del programa es el ciclo infinito, que contiene toda la lógica. Por los valores en los que se inicializó el _string_ que se va a utilizar, el programa inicia con una serie de `'a'`, que hace de _placeholder_. Es lo que se muestra en la pantalla. Lo primero que hace el _loop_ es leer la opción disponible en el puerto serial, la cual debe terminar con `!` o `*` para ser válida. Depende de si la bandera `wrt` está activa, ésta se enciende sólo cuando la instrucción `write!` fue introducida previamente, entonces el _string_ se considera como datos y acaba en `*`. Si no es el caso, la entrada se considera como un comando y acaba en `!`. Para limpiar la entrada, se usa la función replace para quitar cualquier salto de línea.

```
    if(ctrl == 0){
      if(opt == "control"){
        Serial.println("");
        ctrl = 1;
        strtCtrl = millis();
        Serial.println("control!");
      } else if(opt == "pause"){
        Serial.println("pause!");
        pause = 0;
        Serial.println("OK!");    
      }
      
      if(written == 1){
        myHiddenStr = "            " + opt.substring(0,10) + "    ";
        Serial.println(myHiddenStr);
        written = 0;
        Serial.println("OK!");
      }
```

La bandera `ctrl` indica si se ha leído el comando `control!`. Si no está activa y la entrada es el comando mencionado, enciende la bandera; si la entrada es el comando `pause!`, quiere decir que el texto estaba pausado, entonces remueve la pausa apagando la bandera encargada de esta función. Después se verifica si los datos para guardar ya fueron escritos por el usuario (en caso de una instrucción `write!` previa) con la bandera `written`, si es verdad, se seleccionan sólo los primeros 10 caracteres y se guardan en memoria.

```
    } else {
      
      if(opt == "write"){
          wrt = 1;
          Serial.println("write!");
          ctrl = 0;
```

Por otro lado, si la bandera ctrl está activa, significa que se introdujo previamente el comando `control!` y lo que viene es otro comando. En caso de que la entrada sea `write!`, se enciende su respectiva bandera y se apaga la 
bandera `ctrl`, indicando que ya se introdujo el segundo comando.

```          
      } else if(opt == "blank"){
          Serial.println("blank!");
          myStr = "                      ";
          Serial.println("OK!");
          ctrl = 0;

          if(logo == 1){
            logo = 0;
          }
```

Si la entrada es `blank!`, el string que se envía al módulo es rellenado por espacios, dando la ilusión de que está vacío, pues ningún LED se encenderá. 

Si se introduce este comando, se inhabilita la bandera `logo` en caso de que estuviera activa y se apaga la bandera `ctrl`, indicando que ya se introdujo el segundo comando.

```          
      } else if(opt == "pause"){
          Serial.println("pause!");
          pause = 1;
          ctrl = 0;
```

Al igual que en el caso de `write!`, si la entrada es `pause!`, se enciende su respectiva bandera para dar seguimiento en otro lado del código y se apaga la bandera `ctrl`, indicando que ya se introdujo el segundo comando.

```          
      } else if(opt == "show"){
          Serial.println("show!");
          Serial.println(myHiddenStr);
          myStr = myHiddenStr;
          Serial.println("OK!");
          ctrl = 0;

          if(logo == 1){
            logo = 0;
          }
```

Cuando la entrada sea el comando `show!`, se muestra en el puerto serial el _string_ guardado en memoria y se le asigna ese valor también al _string_ que se le envía a la función que despliega el texto en el módulo.

Si se introduce este comando, se inhabilita la bandera `logo` en caso de que estuviera activa y se apaga la bandera `ctrl`, indicando que ya se introdujo el segundo comando.

```          
      } else if(opt == "logo"){
          Serial.println("logo!");
          ctrl = 0;
          logo = 1;
          Serial.println("OK!");
```

Como con `write!` y `pause!`, si la entrada es `logo!`, se enciende su respectiva bandera para dar seguimiento en otro lado del código y se apaga la bandera `ctrl`, indicando que ya se introdujo el segundo comando.

```          
      } else {
        endCtrl = millis();
        if((endCtrl - strtCtrl) >= 10000){
          ctrl = 0;
        }
      }
    }
```

Hay una última condición que se evalúa por si ninguno de los anteriores aplica. Corresponde a cuando el comando `control!` fue leído pero después no se introduce nada. Para que el programa no se quede en ese estado para siempre, hay una tolerancia de 10 segundos para introducir el segundo comando, si eso no sucede, la bandera `ctrl` se apaga y vuelve al estado inicial.

```
  } else {
    if(logo == 1 && pause == 0){
      if(counter == 0){
        myStr = "            #$";
        counter = 1;
      }else{
        myStr = "            %&";
        counter = 0;
      }
    }
  
    int strLen = myStr.length()+1;
    char sentence[strLen];
    myStr.toCharArray(sentence, strLen);
    
    scrollTxt(sentence, 2ul, true);
    //delay(50);
  }
  
}
```

Por el contrario, si no hay nada disponible para leer en el puerto serial, lo que se ejecuta es parte del seguimiento del comando `logo!`, pues si ese fue el último comando y no está activada la función de pausa, se cambia la animación del gato en cada ejecución del _loop_.

Por último y para desencadenar que el texto se muestre en la matriz, el _string_ se convierte en un arreglo de caracteres para fácil manejo y se llama a la función para mostrar y ciclar el texto en la matriz.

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