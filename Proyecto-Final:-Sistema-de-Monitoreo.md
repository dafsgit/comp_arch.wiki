# Descripción
Usando las prácticas que se hicieron durante el semestre, se diseñará e implementará un sistema de monitoreo con la Raspberry como computadora del sistema.

Se realizará la lectura de cinco variables físicas: temperatura, humedad, distancia, luz y flama. Las variables se mostrarán por 3 métodos: interfaz GUI, pantalla OLED y matriz de LEDs. Los 5 sensores y 2 displays se comunican con alguno de los protocolos analizados en la clase (I2C, UART, GPIO, etc). Los valores se publicarán en una base de datos provista por el servicio gratuito de Google Firebase y se mostrarán en una tabla.

# Metodología
Se expondrá el código ejecutado en la Raspberry y se analizará cada una de sus partes.

```python

```

# Resultados

## Diagrama de conexiones
Para que el programa funcione como es debido, se deben conectar los pines de la Raspberry a los sensores, lo cual se realizó de la siguiente manera:


## Secuencia de configuración
También se subió el programa [blabla] al Arduino por medio del IDE oficial con ayuda de una computadora. Después, el Arduino se conectó al puerto USB de la Raspberry con un adaptador y el programa fue ejecutado en la terminal de la Raspberry de la siguiente manera. Es importante mencionar que la terminal debe estar dentro de la carpeta que contiene el archivo de python.

```
$ python3 proyfin.py
```

## Guía de uso


# Conclusiones



_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_