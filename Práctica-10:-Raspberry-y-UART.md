# Descripción
En esta práctica se verá una forma sencilla de utilizar el puerto UART de la Raspberry. Usaremos el adaptador USB para evitar tener problemas relacionados a las diferencias de voltaje entre terminales y pines de la Raspberry y otro microcontrolador.

Para ello, en esta actividad se programará un Arduino para que emita 7 mensajes diferentes a través de UART. Con ayuda de código en Python, la Raspberry recibirá los mensajes y se imprimirán en la terminal.

# Metodología
Se expondrá el código cargado en Arduino, así como el ejecutado en la Raspberry y se analizará cada una de sus partes.

## Código en Arduino (emisor)
```ino
void setup() {
  Serial.begin(9600);
}
```

Lo primero es inicializar el puerto serial con una velocidad de 9600 bps. Esto se hace en la función de configuración del programa.

```ino
void loop() {
  Serial.println("Hola,");
  delay(1000);
  Serial.println("mi");
  delay(1000);
  Serial.println("nombre");
  delay(1000);
  Serial.println("es");
  delay(1000);
  Serial.println("Dafne");
  delay(1000);
  Serial.println("Pena");
  delay(1000);
  Serial.println("Cortes");
  Serial.println();
  
  delay(3000);
}
```

Después, para mandar los 7 mensajes diferentes se usará la función `println` del puerto serial en el ciclo infinito, pues manda el texto indicado y lo termina con un salto de línea, lo que ayudará a diferenciar los mensajes. Entre cada mensaje se colocó un retardo de 1 segundo para que el programa se pueda apreciar de una mejor forma cuando lo lea la Raspberry. Al finalizar los 7 mensajes, el retardo es de 3 segundos para indicar el término del ciclo de mensajes.

## Código en Raspberry (receptor)
```python
import serial
s = serial.Serial('/dev/ttyACM0', 9600)
```

Aquí también se inicializa primero el puerto serial, indicando el puerto USB donde se conectará el Arduino y la misma velocidad que antes para que la práctica sea exitosa.

```python
while True:
	ln = s.readline().decode()
	print(ln, end='', flush=True)
```

Se utiliza un ciclo infinito construido con una estructura `while` donde se lee un mensaje terminado por un salto de línea con ayuda de la función `readline` del puerto serial. A la cadena obtenida se le aplica la función `decode` para convertir los caracteres no decodificados como `/r` o `/n`. Como el Arduino imprime los mensajes junto con un salto de línea, para imprimir los mensajes en la terminal de la Raspberry no hace falta colocar otro como lo hace por default la función `print` de Python, entonces se provee de un argumento extra indicando que se quiere que termine en carácter vacío en lugar de salto de línea.

# Resultados
Para que el programa funcione como es debido, primero se subió el programa que emite los 7 mensajes en el puerto serial UART al Arduino por medio del IDE oficial con ayuda de una computadora. Después el Arduino se conectó al puerto USB de la Raspberry con un adaptador y el programa fue ejecutado en la terminal de la Raspberry de la siguiente manera. Es importante mencionar que la terminal debe estar dentro de la carpeta que contiene el archivo de python.

```
$ python3 serialraspyard.py
```

Cabe resaltar que no se utilizó ningún otro elemento electrónico como resistencias, protoboard, entre otros; el dispositivo se conectó directamente.

Como se puede ver en el vídeo de [aquí](https://youtu.be/Z5IRDMzSqP8), el programa funcionó correctamente: la Raspberry pudo recibir y decodificar los mensajes enviados por el Arduino correctamente para desplegarlos en la terminal.

# Conclusiones
Con esta práctica pude ganar experiencia utilizando la Raspberry con otro dispositivo que ejecuta código, como es un microcontrolador. Creo que esta práctica remarcó la versatilidad y flexibilidad que puede tener la Raspberry para implementar distintas aplicaciones. Fue interesante desarrollar ambos programas porque fueron muy sencillos, pero el protocolo UART es bastante complejo, entonces se puede apreciar el trabajo que hacen las librerías detrás de cámaras y cómo nos ayudan.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_