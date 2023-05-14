# Descripción
En esta actividad se interactuará por primera vez con la librería PyQt en Python, la cual sirve para crear y manejar GUIs. Para ello, se creará una interfaz sencilla con ayuda de la aplicación Qt Designer, que ayuda a diseñar visualmente la interfaz y crea el código correspondiente. El código obtenido se convertirá en código de python y se llamará posteriormente para darle funcionalidad.

El programa permitirá la interacción con elementos gráficos tanto en la computadora personal como en la Raspberry; recibirá el nombre de un futuro archivo de texto, una línea y el número de veces que se desea imprimir esa línea en el archivo. Al dar clic en un botón, analizará el archivo creado con los valores actuales en las cajas de texto y plasmará el número de vocales y consonantes contenidos.

# Metodología
Se expondrá el código de python ejecutado en la computadora personal, así como en la Raspberry y se analizará cada una de sus partes.

## Código UI convertido a python
```
pyuic5 -x designer.ui -o designer.py
```



## Código de funcionalidad

```python
import os
from PyQt5 import QtGui, QtCore
from designer import *
```

```python
class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        self.pb_analize.clicked.connect(self.analize)
```

```python
    def analize(self):
        fn = self.le_name.text()
        fw = open(f'{fn}.txt', 'w')
        for i in range (0, int(self.le_lnNum.text())):
            fw.write(self.le_text.text() + '\n')
        fw.close()
```

```python
        fr = open(f'{fn}.txt', 'r')
        text = fr.read()
        fr.close()
```

```python
        vwls = 0
        for ltr in text:
            if ltr in "aeiouAEIOU":
                vwls = vwls + 1
        self.le_vowels.setText(str(vwls))

        cnsnnts = 0
        for ltr in text:
            if ltr in "bcdfghjklmnñpqrstvwxyzBCDFGHJKLMNÑPQRSTVWXYZ":
                cnsnnts = cnsnnts + 1
        self.le_consonants.setText(str(cnsnnts))
```

```python
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_MainWindow()
    window.show()
    app.exec_()
```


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