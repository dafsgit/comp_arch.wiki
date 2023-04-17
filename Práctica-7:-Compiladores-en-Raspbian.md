# Descripción
En esta práctica se va a realizar la comprobación del funcionamiento correcto del sistema operativo de la Raspberry llamando a dos de los compiladores incluidos: gcc y python.

Se creará un programa en C y Python que despliegue los primeros 19 números de la serie Fibonacci para lograr el propósito de la práctica. Cabe resaltar que los programas serán llamados desde la terminal en Raspbian y ninguno de los dos pide alguna entrada al usuario.

# Metodología

Se expondrá el código y se analizarán cada uno de los programas mencionados anteriormente.

## Serie Fibonacci en lenguaje C

```
#include <stdio.h>

void fibonacci(int n) {
    int sig = 1;
    int curr = 0;
    int temp = 0;
    for (int x = 1; x <= n; x++) {
        printf("%d, ", curr);
        temp = curr;
        curr = sig;
        sig = sig + temp;
    }
    printf("%d", curr);
}
```

Lo primero que se hace es llamar a la librería `stdio.h`, que es básica para usar las funciones más comunes en lenguaje C.
Después se crea una función que realiza todo el cálculo de la serie Fibonacci. Esta función recibe la posición deseada hasta donde se quiere desplegar la serie; en este caso será 18, ya que los primeros 19 números abarcan las posiciones 0 a 18. Después se declaran 3 variables: una para el resultado actual, una para el siguiente y la última es una variable temporal. Las primeras dos variables contienen los dos primeros números de la serie de Fibonacci, 0 y 1 (actual y siguiente), que corresponden a las posiciones de los mismos valores. Así, el _for loop_ inicia en la posición 1, primero imprime el número actual, convierte el número siguiente al actual y calcula el siguiente con la suma de los valores anteriores del actual y el siguiente. Por último, la función imprime el resultado hasta la posición del argumento.

```
int main()
{
    printf("Los primeros 19 números de la serie Fibonacci son:\n");
    int n = 18;
    fibonacci(n);

    return 0;
}
```

En el main, lo único que se hace es imprimir un banner anunciando que se imprimirán los primeros 19 números de la serie Fibonacci, por lo que la última posición a imprimir es la 18 y ese dato se manda como argumento cuando se llama a la función `fibonacci`.

## Serie Fibonacci en Python

```
print("Los primeros 19 números de la serie Fibonacci son:")
n = 18

n_minus_two = 0
print(f"{n_minus_two}, ", end='', flush=True)
n_minus_one = 1
print(f"{n_minus_one}, ", end='', flush=True)
```

En Python se sigue casi el mismo algoritmo que en lenguaje C. Aquí lo primero que se hace es imprimir el banner anunciando que se imprimirán los primeros 19 números de la serie Fibonacci, se asigna la posición a parar como la 18 y se imprimen los primeros dos números de la serie, que corresponden con sus posiciones.

```
for num in range(2, n+1):
   temp = n_minus_one + n_minus_two
   if num < n:
       print(f"{temp}, ", end='', flush=True)
   else:
       print(f"{temp}", flush=True)
   n_minus_two = n_minus_one
   n_minus_one = temp
```

El _for loop_ imprime las posiciones desde la número 2 hasta la 18. Primero calcula el número de la posición actual, lo imprime con un determinado formato y luego recorre las variables para la siguiente iteración.

# Resultados
Para que el programa en lenguaje C funcione, tiene que compilarse con gcc por medio de la terminal en Raspbian. Los comandos para lograrlo son los siguientes:

```
$ gcc –o fibc fib.c
$ ./fibc
```

Cabe resaltar que estos comandos deben ejecutarse en una terminal dentro de la carpeta donde está el archivo `.c`. Lo que hace el primer comando es crear un archivo ejecutable llamado `fibc` a partir de compilar el archivo `.c`. El segundo comando ejecuta el archivo `fibc` para que se muestre el resultado del programa en la terminal, el cual se muestra a continuación:

![compilación del programa en c](https://github.com/dafsgit/comp_arch/blob/main/img/fibc.png)

Para que el programa en python funcione el proceso es más fácil, ya que los programas escritos en este lenguaje no se compilan, sino que se interpretan. Esto significa que sólo se tiene que llamar al intérprete Python que ya tiene Raspbian y darle el nombre del archivo para que muestre sus resultados.

```
$ python fib.py
```

![interpretación del programa en python](https://github.com/dafsgit/comp_arch/blob/main/img/fibpy.png)

Como se puede ver, ambos programas imprimen lo mismo: el banner diciendo de qué va el programa y los primeros 19 números de la serie Fibonacci.

Las versiones del compilador gcc y el intérprete python usadas fueron las siguientes:

![versiones de gcc y python](https://github.com/dafsgit/comp_arch/blob/main/img/gccpyver.png)

# Conclusiones
Con esta práctica pude familiarizarme con Raspbian y trabajar por primera vez con una Raspberry. Me asombra que fue muy parecido a una computadora normal, ya que el sistema operativo es muy similar e igual de intuitivo. Gracias a esta experiencia, ahora es seguro que la imagen y el sistema operativo cargados en la Raspberry funcionan correctamente. Este trabajo fue sencillo pero fue interesante recordar los básicos de estos dos lenguajes tan usados. Me gustaría incorporar comandos y programas con más complejidad.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_