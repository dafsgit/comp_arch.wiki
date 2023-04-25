# Descripción
En esta práctica se va a realizar la revisión del funcionamiento correcto del protocolo I2C en la Raspberry.

Para este fin se creará un programa en Python que establezca una comunicación entre la Raspberry y una pantalla OLED de 128x32 pixeles a través de los módulos que ya existen en los repositorios de Adafruit.

El programa que se realizará va a desplegar el logo del Tecnológico de Monterrey del lado izquierdo de la pantalla OLED y el nombre completo del alumno en el lado derecho.

# Metodología


```python
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```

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

# Resultados


# Conclusiones
Con esta práctica pude familiarizarme con Raspbian y trabajar por primera vez con una Raspberry. Me asombra que fue muy parecido a una computadora normal, ya que el sistema operativo es muy similar e igual de intuitivo. Gracias a esta experiencia, ahora es seguro que la imagen y el sistema operativo cargados en la Raspberry funcionan correctamente. Este trabajo fue sencillo pero fue interesante recordar los básicos de estos dos lenguajes tan usados. Me gustaría incorporar comandos y programas con más complejidad.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_