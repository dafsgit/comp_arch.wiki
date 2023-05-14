# Descripción
En esta actividad se interactuará por primera vez con la librería PyQt en Python, la cual sirve para crear y manejar GUIs. Para ello, se creará una interfaz sencilla con ayuda de la aplicación Qt Designer, que ayuda a diseñar visualmente la interfaz y crea el código correspondiente. El código obtenido se convertirá en código de python y se llamará posteriormente para darle funcionalidad.

El programa permitirá la interacción con elementos gráficos tanto en la computadora personal como en la Raspberry; recibirá el nombre de un futuro archivo de texto, una línea y el número de veces que se desea imprimir esa línea en el archivo. Al dar clic en un botón, analizará el archivo creado con los valores actuales en las cajas de texto y plasmará el número de vocales y consonantes contenidos.

# Metodología
Se expondrá el código de python ejecutado en la computadora personal, así como en la Raspberry y se analizará cada una de sus partes.

## Código UI convertido a python


![Diseño hecho en Qt Designer](https://github.com/dafsgit/comp_arch/blob/main/img/qtdesign.PNG)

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
Para que el programa funcione como es debido, primero se descargó la librería PyQt5 en la computadora personal y en la Raspberry. Después se ejecutó el script de python que da funcionalidad a los elementos gráficos.

```
$ python3 guiprueba.py
```

Cabe resaltar que no se utilizó ningún otro elemento electrónico, ya que es una interfaz gráfica.

Como se puede ver en las siguientes imágenes, el programa funcionó correctamente: tanto en la computadora como en la Raspberry, el programa funcionó correctamente, dando resultados correctos en el análisis de vocales y consonantes.

# Conclusiones
Con esta práctica pude ganar experiencia utilizando 


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_