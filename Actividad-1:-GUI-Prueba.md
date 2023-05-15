# Descripción
En esta actividad se interactuará por primera vez con la librería PyQt en Python, la cual sirve para crear y manejar GUIs. Para ello, se creará una interfaz sencilla con ayuda de la aplicación Qt Designer, que ayuda a diseñar visualmente la interfaz y crea el código correspondiente. El código obtenido se convertirá en código de python y se llamará posteriormente para darle funcionalidad.

El programa permitirá la interacción con elementos gráficos tanto en la computadora personal como en la Raspberry; recibirá el nombre de un futuro archivo de texto, una línea y el número de veces que se desea imprimir esa línea en el archivo. Al dar clic en un botón, analizará el archivo creado con los valores actuales en las cajas de texto y plasmará el número de vocales y consonantes contenidos.

# Metodología
Se expondrá el código de python ejecutado en la computadora personal, así como en la Raspberry y se analizará cada una de sus partes.

## Código UI convertido a python
El diseño con los elementos gráficos de la interfaz fue hecho con la aplicación Qt Designer como se muestra en la imagen.

![Diseño hecho en Qt Designer](https://github.com/dafsgit/comp_arch/blob/main/img/qtdesign.PNG)

La aplicación crea el código UI correspondiente al diseño que se haya hecho, el cual se puede transformar en código de python que construya la misma interfaz gráfica. Para ello, se usa el siguiente comando:

```
pyuic5 -x designer.ui -o designer.py
```

Así, se tiene el código de python que al ejecutarlo sólo muestra la interfaz, pero los elementos no tienen ninguna funcionalidad todavía.

## Código de funcionalidad
El programa que se ejecutará en realidad va a implementar el diseño armado anteriormente y dar funcionalidad a los elementos gráficos.

```python
import os
from PyQt5 import QtGui, QtCore
from designer import *
```

Lo primero es importar la librería PyQt en su versión más reciente para poder manejar la GUI, así como el programa traducido del código UI salido de Qt Designer. Así nos aseguramos que todos los elementos se reconozcan en el programa.

```python
class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        self.pb_analize.clicked.connect(self.analize)
```

Se crea una continuación de la clase utilizada en el código de la interfaz y se llama a la función que hace que todos los elementos y la ventana aparezcan en la pantalla. Después se conecta el botón de "Analizar" a la función llamada `analize`.

```python
    def analize(self):
        fn = self.le_name.text()
        fw = open(f'{fn}.txt', 'w')
        for i in range (0, int(self.le_lnNum.text())):
            fw.write(self.le_text.text() + '\n')
        fw.close()
```

La función conectada al botón adquiere el nombre que el usuario desea ponerle al archivo de texto, lo abre en modo escritura y escribe el texto escrito por el usuario el número de veces indicado en líneas diferentes. Al terminar, cierra el archivo creado.

```python
        fr = open(f'{fn}.txt', 'r')
        text = fr.read()
        fr.close()
```

Se abre de nuevo el archivo en modo lectura y asigna su contenido a una variable de tipo string. Al terminar lo cierra de nuevo.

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

El programa hace el mismo procedimiento para contar las vocales y consonantes. Se inicia un contador, recorre todo el string del contenido del archivo y lo incrementa si la letra se encuentra en el grupo que se desea identificar. Al final de cada procedimiento se muestra el texto en los elementos gráficos que indican el número de vocales y consonantes.

```python
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_MainWindow()
    window.show()
    app.exec_()
```

Por último, el `main` del programa se encarga de inicializar la aplicación, mostrarla y ejecutarla.

# Resultados
Para que el programa funcione como es debido, primero se descargó la librería PyQt5 en la computadora personal y en la Raspberry. Después se ejecutó el script de python que da funcionalidad a los elementos gráficos.

```
$ python3 guiprueba.py
```

Cabe resaltar que no se utilizó ningún otro elemento electrónico, ya que es una interfaz gráfica.

Como se puede ver en las siguientes imágenes, el programa funciona correctamente en la Raspberry, dando resultados correctos en el análisis de vocales y consonantes.

![prueba 1](https://github.com/dafsgit/comp_arch/blob/main/img/guiPrueba1.png)
![prueba 2](https://github.com/dafsgit/comp_arch/blob/main/img/guiPrueba2.png)
![prueba 3](https://github.com/dafsgit/comp_arch/blob/main/img/guiPrueba3.png)

# Conclusiones
Con esta práctica pude ganar experiencia utilizando interfaces gráficas en python, lo cual fue nuevo para mí. Me parece un complemento muy conveniente para todos los programas que hemos hecho anteriormente porque es amigable para el usuario y da la posibilidad de interactuar con él con eventos en la pantalla en lugar de dispositivos de hardware, los cuales no siempre están disponibles o son compatibles.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_