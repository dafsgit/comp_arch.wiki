# Descripción
En esta práctica se verá una forma sencilla de utilizar los _pines entrada y salida de propósito general_ de la Raspberry (GPIO). Algunos pines serán configurados como salida y se les enviarán datos. Por el contrario, algunos pines serán entradas y se leerá el valor que contengan.

Para ello, se programará en Python un contador ascendente y descendente de 0 a 15 con un display de 7 segmentos de cátodo común. Como es un sólo display, los números se representarán en hexadecimal, por lo que el display mostrará la cuenta de 0 a F. De acuerdo a la aplicación deseada, al menos 7 pines de propósito general serán configurados como salida digital. Sólo un pin se declarará como entrada, y su función será definir si la cuenta es ascendente o descendente. La transición entre cada dígito será de un segundo.

# Metodología
Se expondrá el código y se analizará cada una de sus partes.

```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
```

Primero se importa la librería que tiene las funciones para configurar los pines GPIO de la Raspberry, así como la librería time. También se indica que se ocupará el modo BCM para llamar a los pines de la Raspberry (número de GPIO, no número de pin físico) y se apagan las advertencias que puedan salir.

```python
a = 14
b = 15
c = 18
d = 23
e = 24
f = 25
g = 8
s = 7

GPIO.setup(a, GPIO.OUT)
GPIO.setup(b, GPIO.OUT)
GPIO.setup(c, GPIO.OUT)
GPIO.setup(d, GPIO.OUT)
GPIO.setup(e, GPIO.OUT)
GPIO.setup(f, GPIO.OUT)
GPIO.setup(g, GPIO.OUT)
GPIO.setup(s, GPIO.IN)
```

Después se asigna el número BCM de pin GPIO a cada nombre de los 7 segmentos del display, la letra `s` no es un segmento del display, sino el pin donde irá conectado un botón que controla el sentido de la cuenta. Se configuran todos los pines GPIO asignados a los segmentos del display (`a` a `g`) como salidas, y el pin donde irá el botón como entrada.

```python
i = 0
while True:
	if i == 0:
		GPIO.output(a,1)
		GPIO.output(b,1)
		GPIO.output(c,1)
		GPIO.output(d,1)
		GPIO.output(e,1)
		GPIO.output(f,1)
		GPIO.output(g,0)
	[...]
	elif i == 15:
		GPIO.output(a,1)
		GPIO.output(b,0)
		GPIO.output(c,0)
		GPIO.output(d,0)
		GPIO.output(e,1)
		GPIO.output(f,1)
		GPIO.output(g,1)
```

Se inicializa el contador `i` en cero. Luego viene el código del ciclo infinito, que contiene una estructura _if-elif_ bastante grande. Son 16 casos que decodifican el contador (0 a 15) a la secuencia que se mostrará en el display (0 a F). Cada segmento del display es como un LED, entonces en cada caso se indica cuáles de esos 7 segmentos deben estar prendidos según cómo queremos que se vea el dígito.

```python
	sentido = GPIO.input(s)
	if sentido == 0:
		if i == 15:
			i = 0
		else:
			i = i + 1
	else:
		if i == 0:
			i = 15
		else:
			i = i - 1
	
	time.sleep(1)
```

Aún dentro del ciclo infinito, el valor del botón es leído. Con una estructura _if-else_ se determina que si el botón no está presionado (cero lógico), la cuenta es ascendente y cuando llegue a 15 regresará a 0. Por otro lado, mientras el botón esté presionado (uno lógico), la cuenta es descendente y cuando llegue a 0 regresará a 15 para empezar de nuevo.

# Resultados
Para que el programa funcione como es debido, las conexiones entre los pines de la Raspberry, los pines del display de 7 segmentos de cátodo común y el botón de indicación de sentido deben ir de la siguiente manera:

| Raspberry | Display 7S | Otros |
| :---: | :---: | :---: |
| 1 (3V3) | - | V<sub>cc</sub> |
| 14 (GND) | GND | GND |
| 8 (GPIO14) | a | - |
| 10 (GPIO15) | b | - |
| 12 (GPIO18) | c | - |
| 16 (GPIO23) | d | - |
| 18 (GPIO24) | e | - |
| 22 (GPIO25) | f | - |
| 24 (GPIO8) | g | - |
| 26 (GPIO7) | - | Botón |

Cabe resaltar que no se utilizó ningún otro elemento electrónico como resistencias para el display de 7 segmentos, el dispositivo se conectó directamente. Donde sí hubo una resistencia fue en la conexión del botón a GND.

El programa fue ejecutado en la terminal de la Raspberry de la siguiente manera. Es importante mencionar que la terminal debe estar dentro de la carpeta que contiene el archivo de python.

```
$ python3 gpiorasp.py
```

Como se puede ver en el vídeo de [aquí](https://youtu.be/oLO6kIxr6yQ), el programa funcionó correctamente desplegando la cuenta y, acorde al valor del botón, el sentido cambia.

# Conclusiones
Con esta práctica pude ganar mucha más experiencia con los pines de la Raspberry, me estoy familiarizando más con sus terminales, puertos y pines, entonces puedo imaginarme más aplicaciones. Programar hardware con python es muy fácil y conveniente. Creo que con esta práctica volvimos a ver la versatilidad que puede tener la Raspberry. Me gustó mucho esta práctica porque es más dinámica y compleja que la anterior.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_