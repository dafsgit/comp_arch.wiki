# Descripción
En esta práctica se va a realizar la revisión del funcionamiento correcto del protocolo I2C en la Raspberry.

Para este fin se creará un programa en Python que establezca una comunicación entre la Raspberry y una pantalla OLED de 128x32 pixeles a través de los módulos que ya existen en los repositorios de Adafruit.

El programa que se realizará va a desplegar el logo del Tecnológico de Monterrey del lado izquierdo de la pantalla OLED y el nombre completo del alumno en el lado derecho.

# Metodología
Se expondrá el código y se analizará cada una de sus partes.

```python
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```

Lo primero es importar todas las librerías que se necesitan, entre las cuales estarán los protocolos ya existentes en Adafruit y las estructuras de imagen para poder mostrar lo necesario por la pantalla OLED de una manera más sencilla.

```python
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
width = disp.width
height = disp.height
image = Image.new('1', (width, height))
draw = ImageDraw.Draw(image)
font = ImageFont.load_default()
```

Después, se declaran los buses que se estarán usando para la comunicación I2C. La pantalla OLED se declara como dispositivo I2C y se vacía la pantalla. Se crea un elemento imagen para manejar fácilmente los gráficos más adelante.

```python
# Dibujar escudo del tec
draw.line((28,3,37,3), fill=255)
draw.line((24,4,41,4), fill=255)
draw.line((21,5,32,5), fill=255)
...
draw.line((37,61,41,61), fill=255)
draw.line((37,62,37,62), fill=255)
draw.line((37,62,37,62), fill=255)
```

Lo siguiente es dibujar el escudo del Tecnológico de Monterrey, el método que se ocupó fue dibujarlo sólo con líneas horizontales. Para formar el escudo se necesitaron aproximadamente 230 líneas. Como se puede ver en el código, para dibujar una línea se necesitan las coordenadas del punto inicial y el punto final, así como el relleno (0 equivale a que no se verá y 255 a que sí será visible).

```python
# Escribir nombre completo
draw.text((68, 4), 'Dafne', font=font, fill=255)
draw.text((68, 19), 'Vania', font=font, fill=255)
draw.text((68, 34), 'Peña', font=font, fill=255)
draw.text((68, 49), 'Cortés', font=font, fill=255)
#  Muestra Texto
disp.image(image)
disp.show()
```

Ya que el escudo está dibujado en la mitad izquierda de la pantalla OLED, sigue colocar el nombre completo de la alumna en la mitad derecha. Para ello se utiliza una función muy parecida a la de hacer líneas que se utilizó previamente. Se coloca la coordenada de la esquina superior izquierda para el recuadro de texto, después la cadena de caracteres que se mostrará, la fuente (que previamente se declaró como la default) y el nivel de relleno.

# Resultados
Para que el programa funcione como es debido, las conexiones entre los pines de la Raspberry y los pines de la pantalla OLED deben ir de la siguiente manera:

| Raspberry | Pantalla OLED |
| :---: | :---: |
| 1 (3V3) | V<sub>cc</sub> |
| 6 (GND) | GND |
| 5 (SCL1) | SCL |
| 3 (SDA1) | SDA |

Cabe resaltar que no se utilizó ningún otro elemento electrónico como resistencias, el dispositivo se conectó directamente.

![resultado en pantalla OLED 2](https://github.com/dafsgit/comp_arch/blob/main/img/i2cRasp_2.jpg)

El programa fue ejecutado en la terminal de la Raspberry de la siguiente manera. Es importante mencionar que la terminal debe estar dentro de la carpeta que contiene el archivo de python.
```
$ python i2crasp.py
```

Como se puede ver, el programa funcionó correctamente, desplegando el escudo de la universidad y el nombre completo de la alumna.

![resultado en pantalla OLED 1](https://github.com/dafsgit/comp_arch/blob/main/img/i2cRasp_1.jpg)

# Conclusiones
Con esta práctica pude ganar más experiencia con la Raspberry y también con python, pues nunca había programado hardware en este lenguaje. Instalar las librerías extra no fue un gran problema debido a que el profesor nos dio los comandos necesarios para que los programas funcionaran bien. Creo que con esta práctica vimos la versatilidad que puede tener la Raspberry. Fue bastante interesante manejar de manera tan sencilla una pantalla como esta, me gustaría incorporar cosas más dinámicas y programas con más complejidad.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_