# Descripción
En esta práctica se verá una forma sencilla de utilizar los _pines entrada y salida de propósito general_ de la Raspberry (GPIO). Algunos pines serán configurados como salida y se les enviarán datos. Por el contrario, algunos pines serán entradas y se leerá el valor que contengan.

Para ello, se programará en Python un contador ascendente y descendente de 0 a 15 con un display de 7 segmentos de cátodo común. Como es un sólo display, los números se representarán en hexadecimal, por lo que el display mostrará la cuenta de 0 a F. De acuerdo a la aplicación deseada, al menos 7 pines de propósito general serán configurados como salida digital. Sólo un pin se declarará como entrada, y su función será definir si la cuenta es ascendente o descendente. La transición entre cada dígito será de un segundo.

# Metodología
Se expondrá el código y se analizará cada una de sus partes.

```python

```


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
Con esta práctica pude ganar más experiencia con la Raspberry y también con python, pues nunca había programado hardware en este lenguaje. Instalar las librerías extra no fue un gran problema debido a que el profesor nos dio los comandos necesarios para que los programas funcionaran bien. Creo que con esta práctica vimos la versatilidad que puede tener la Raspberry. Fue bastante interesante manejar de manera tan sencilla una pantalla como esta, me gustaría incorporar cosas más dinámicas y programas con más complejidad.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_