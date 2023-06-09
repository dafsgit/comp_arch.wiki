# Descripción
Usando las prácticas que se hicieron durante el semestre, se diseñará e implementará un sistema de monitoreo con la Raspberry como computadora del sistema.

Se realizará la lectura de cinco variables físicas: temperatura, humedad, distancia, luz y presencia. Las variables se mostrarán por 3 métodos: interfaz GUI, pantalla OLED y matriz de LEDs. Los 5 sensores y 2 displays se comunican con alguno de los protocolos analizados en la clase (I2C, UART, GPIO, etc). Los valores se publicarán en una base de datos provista por el servicio gratuito de Google Firebase y se mostrarán en una tabla.

# Metodología
Se expondrá el código ejecutado en la Raspberry y se analizará cada una de sus partes.

## Código UI convertido a python
El diseño con los elementos gráficos de la interfaz fue hecho con la aplicación Qt Designer como se muestra en la imagen.

![Diseño hecho en Qt Designer](https://github.com/dafsgit/comp_arch/blob/main/img/guipf.PNG)

La aplicación crea el código UI correspondiente al diseño que se haya hecho, el cual se puede transformar en código de python que construya la misma interfaz gráfica. Para ello, se usa el siguiente comando:

```
pyuic5 -x gui.ui -o gui.py
```

Así, se tiene el código de python que al ejecutarlo sólo muestra la interfaz, pero los elementos no tienen ninguna funcionalidad todavía.

## Código de funcionalidad
El programa que se ejecutará en realidad va a implementar el diseño armado anteriormente y dar funcionalidad a los elementos gráficos.

```python
firebase = pyrebase.initialize_app(config)
auth = firebase.auth()
email = "?????????@???.??"
password = "????????"
try:
	signin = auth.sign_in_with_email_and_password(email, password)
	print("You're in")
except:
	print("Invalid credentials")
db = firebase.database()
```

Con los datos de enlace proporcionados por Firebase, se hace la configuración y autenticación inicial para poder tener una sesión o instancia abierta de la base de datos en tiempo real, y así poder enviar los datos.

```python
GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)
GPIO.cleanup()

th = 14
thInstance = dht11.DHT11(th)
t = 0
h = 0

lPin = 15
GPIO.setup(lPin, GPIO.IN)

echo = 23
trigger = 24
dInstance = DistanceSensor(echo, trigger)

fPin = 18
GPIO.setup(fPin, GPIO.IN)
```

Después se hace la configuración de pines de entrada y salida de la Raspberry. El pin 14 se utiliza para el sensor de temperatura y humedad, con el cual se invoca a una instancia de dicha clase en una librería ya existente. El pin 15 corresponde a la salida del sensor de luz digital, el cual se declara como una entrada. Los pines 23 y 24 fungen como echo y trigger del sensor ultrasónico, del cual también se invoca una instancia. El pin 18 se declara como entrada porque se conecta la salida del sensor de presencia.

```python
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
width = disp.width
height = disp.height
font = ImageFont.load_default()

s = serial.Serial('/dev/ttyACM0', 9600)
```

Las últimas configuraciones corresponden a la pantalla OLED y el puerto serial de la Raspberry. La pantalla OLED utiliza I2C, por lo que se abre una sesión de dicho protocolo llamando a los pines SCL y SDA. Luego se limpia la pantalla y se inicializa la fuente deseada para el texto. Se configura el baudrate del puerto serial porque se utilizará para comunicarse y mandar comandos a Arduino, quien maneja la matriz de LEDs con el mismo programa de [esta práctica](https://github.com/dafsgit/comp_arch/wiki/Pr%C3%A1ctica-6:-Dise%C3%B1o-modular-(parte-2)).

```python
class Ui_MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
	def sensorLoop(self):
		global t, h, thValues
		thValues = thInstance.read()
		if thValues.is_valid():
			t = thValues.temperature
			h = thValues.humidity
```

Se crea una continuación de la clase utilizada en el código de la interfaz y se declara una función llamada `sensorLoop`, la cual hará la actualización de los valores en los sensores y se estará ejecutando continuamente simulando un ciclo infinito.

Lo primero que hace esta función es adquirir el valor actual de temperatura y humedad detectados por el sensor digital DHT11 con la instancia previamente creada y funciones ya existentes en su librería.

```python
		global lPin
		if GPIO.input(lPin) == 0:
			lVal = True
			lStr = 'ON'
		else:
			lVal = False
			lStr = 'OFF'
```

Después lee el dato dado por el sensor digital de luz, el cual entrega LOW si hay luz y HIGH si no hay, por lo que se asignan valores booleanos y strings dependiendo del valor que tome.

```python
		d = float(format(dInstance.distance*100, '.2f'))

		global fPin
		if GPIO.input(fPin) == 0:
			fVal = True
			fStr = 'ON'
		else:
			fVal = False
			fStr = 'OFF'
```

La librería GPIOZERO tiene una función específica para leer la distancia en metros que se obtiene del sensor ultrasónico, la cual se convierte en centímetros con una simple multiplicación y se limita el valor a dos decimales. El sensor de presencia se lee igual que el de luz, sólo que entrega HIGH si hay alguien y LOW si no hay.

```python
		image = Image.new('1', (width, height))
		draw = ImageDraw.Draw(image)
		draw.text((10, 4), 'Temp (°C):', font=font, fill=255)
		draw.text((88, 4), f'{t}', font=font, fill=255)
		draw.text((10, 16), 'Hum (%):', font=font, fill=255)
		draw.text((88, 16), f'{h}', font=font, fill=255)
		draw.text((10, 28), 'Light:', font=font, fill=255)
		draw.text((88, 28), lStr, font=font, fill=255)
		draw.text((10, 40), 'Dist (cm):', font=font, fill=255)
		draw.text((88, 40), f'{d}', font=font, fill=255)
		draw.text((10, 52), 'Presence:', font=font, fill=255)
		draw.text((88, 52), fStr, font=font, fill=255)
		disp.image(image)
		disp.show()
```

Se mandan strings a la pantalla OLED con el nombre y valor de las cinco variables físicas actualizadas.

```python
		command1 = 'control!write!T' + str(int(t)) + ' H' + str(int(h)) + ' L' + lStr + ' D' + str(int(d)) + ' P' + fStr + '*'
		command2 = 'control!show!'
		s.write(command1.encode())
		s.write(command2.encode())
```

Para desplegar de manera muy sencilla la información en la matriz de LEDs, se le mandan los comandos `control!` y `write!` al Arduino seguidos del string a desplegar, el cual contiene la inicial de cada variable física seguida de su valor (número entero u ON/OFF). Los comandos que se mandan para mostrar el string son `control!` y `show!`.

```python
		window.lcd_tmp.display(t)
		window.pb_hmd.setValue(int(h))
		window.cb_lgt.setChecked(lVal)
		window.lcd_dst.display(d)
		window.cb_flm.setChecked(fVal)
```

La interfaz GUI también tiene que actualizarse, por lo que se despliegan los valores nuevos de las variables físicas en el elemento gráfico correspondiente: la temperatura y la distancia se muestran en displays LCD, la humedad en una barra de progreso, y la presencia de luz y presencia en check boxes.

```python
		dtTemp = {"Temperatura": f"{t}"}
		db.child("Sensores").update(dtTemp)
		dtHumi = {"Humedad": f"{h}"}
		db.child("Sensores").update(dtHumi)
		dtLght = {"Luz": lStr}
		db.child("Sensores").update(dtLght)
		dtDist = {"Distancia": f"{d}"}
		db.child("Sensores").update(dtDist)
		dtFlme = {"Presencia": fStr}
		db.child("Sensores").update(dtFlme)
```

La base de datos también actualiza los valores de cada variable en una forma parecida a un diccionario.

```python
		timeNow = datetime.datetime.now()
		window.lbl_time.setText("Última actualización: " + str(timeNow))
		print("Última actualización: " + str(timeNow))
```

La hora y fecha específica de la actualización se despliega tanto en la interfaz GUI como en la terminal.

```python
	def __init__(self, *args, **kwargs):
		QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
		self.setupUi(self)
	
		timer = QtCore.QTimer(self)
		timer.timeout.connect(self.sensorLoop)
		timer.start(5000)
```

La clase de la interfaz GUI también tiene una función de inicialización, donde se llama a todos los elementos gráficos y se configura un timer que vence cada 5 segundos (5000 ms); cuando el timer se acaba, manda a llamar a la función `sensorLoop`.

```python
if __name__ == "__main__":
	app = QtWidgets.QApplication([])
	window = Ui_MainWindow()
	window.show()
	app.exec_()
```

Por último, el `main` del programa manda a llamar a la interfaz GUI, la inicializa, la muestra y se encarga de que siga ejecutándose.

# Resultados

## Diagrama de conexiones
Para que el programa funcione como es debido, se deben conectar los pines de la Raspberry a los sensores, lo cual se realizó de la siguiente manera:

| Raspberry | DHT11 | HC-SR04 | Mod. Fotorresistencia | Mod. Infrarrojo |
| :---: | :---: | :---: | :---: | :---: |
| 3V3 | V<sub>cc</sub> | - | V<sub>cc</sub> | + |
| 5V | - | V<sub>cc</sub> | - | - |
| GND | GND | GND | GND | G |
| GPIO 14 | DATA | - | - | - |
| GPIO 15 | - | - | D0 | - |
| GPIO 18 | - | - | - | D0 |
| GPIO 23 | - | Echo | - | - |
| GPIO 24 | - | Trigger | - | - |

Las conexiones del Arduino con la matriz de LEDs 8x32 también se presentan a continuación:

| Arduino | Matriz de LEDs 8x32 |
| :---: | :---: |
| 10 | CS |
| 11 | CLK |
| 12 | DIN |
| 5V | V<sub>cc</sub> |
| GND | GND |

## Secuencia de configuración
Primero se sube el programa que maneja la matriz de LEDs al Arduino por medio del IDE oficial con ayuda de una computadora. Después se deben hacer las conexiones mencionadas previamente, incluyendo al Arduino con el puerto USB de la Raspberry. El código de funcionalidad tiene que ser ejecutado en la terminal de la Raspberry de la siguiente manera. Es importante mencionar que la terminal debe estar dentro de la carpeta que contiene el archivo de python.

```
$ python3 proyfin.py
```

## Guía de uso
Una vez activado el sistema no se necesita hacer nada más que observar los cambios en la pantalla OLED, la matriz de LEDs, la interfaz GUI y la base de datos. Se puede estimular el sistema cambiando la posición de algún objeto respecto al sensor ultrasónico de distancia, colocando un objeto por arriba del sensor de presencia, colocar un dedo encima del sensor de luz para bloquearlo por completo o poniendo un flash cerca de él.

Se puede observar en el [siguiente vídeo](https://youtu.be/PQYK5D5DkRU) que el sistema de monitoreo funciona correctamente. Los valores se actualizan en todos los actuadores y cambian de acuerdo a las lecturas de los sensores.

# Conclusiones
Me agradó bastante hacer un proyecto integrando todas las prácticas pasadas, aprendí cómo interconectar varios recursos con múltiples sensores, así como manejar una base de datos en tiempo real. Gracias a este proyecto adquirí más experiencia y confianza para armar circuitos que usan microcontroladores y microprocesadores.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_