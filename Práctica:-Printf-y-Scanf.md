# Descripción
Por medio de la terminal en Raspbian, se enviarán mensajes al usuario para que a través del teclado pueda definir un valor de **n** para esta ecuación:

![suma de cuadrados](https://github.com/dafsgit/comp_arch/blob/main/img/sumsqrd.PNG)

El programa se escribirá en ARM y deberá entregar el resultado de la evaluación de la ecuación anterior para el número indicado por el usuario y en caso de exceder el valor límite de 32 bits, enviará un mensaje de error al usuario informándole que excedió el límite permitido por la arquitectura de enteros.
Este programa se apoyará de las funciones externas _printf_ y _scanf_, las cuales se llamarán dentro del código y se usarán para imprimir en la terminal, así como leer los datos escritos por el usuario, respectivamente.

# Metodología
El código está dividido en 3 partes: la declaración de variables, el `main` y el llamado a funciones externas. Se expondrá y analizará el código escrito en ese orden.

```gas
.data
.balign 4										@ First message
message1: .asciz "Escribe un numero: "
.balign 4
message2: .asciz "La suma de cuadrados con n = %d es %d\n"
.balign 4
message3: .asciz "N es muy grande, usa otro numero"
.balign 4										@ Format pattern for scanf
scan_pattern: .asciz "%d"
.balign 4										@ Where scanf will store the number read
number_read: .word 0
.balign 4
return: .word 0
```

Primero se crean las variables que se usarán a lo largo del programa: los mensajes para mostrar al usuario, el patrón para escanear que usa `scanf` y la variable donde se guardará el número obtenido de la entrada del usuario.
Cabe mencionar que la instrucción `balign` indica que todas las variables son guardadas en un formato de 4 bytes o múltiplo común.

```gas
.text    
.global main
main:
    ldr r1, =return 			@ r1 <- &return
    str lr, [r1] 			@ *r1 <- lr
    ldr r0, =message1 			@ r0 <- &message1
    bl printf 				@ call to printf
    ldr r0, =scan_pattern 		@ r0 <- &scan_pattern
    ldr r1, =number_read 		@ r1 <- &number_read
    bl scanf 				@ call to scanf
    ldr r1, =number_read 		@ r1 <- &number_read
    ldr r1, [r1] 			@ r1 <- *r1
    
    cmp r1, #1023 			@ compare r1 and 1023 (in reality, 1860 is the max)
    bgt error    			@ branch if r1 > 1023 to display an error message
 
    mov r2, #0 				@ r2 <- #0 (initialize sum)
    mov r4, #1 				@ r4 <- #1 (counter to check if n has been reached)
```

Después se llama a la función `main`, la cual se declara inmediatamente después. Lo que hace la función es cargar el valor de `lr` en memoria usando el valor de la variable `return` como dirección de memoria, guardar el primer mensaje en el registro `r0` para mostrarlo al usuario llamando a la función `printf` y poner el patrón de escaneo en `r0` para llamar a la función `scanf`, con la cual el número leído se colocará en `r1`. Este número es la **n** de la ecuación previa y se compara con el número máximo con el que se puede hacer una comparación. Es importante mencionar que es diferente del máximo que se puede calcular, que es 1860. Si el número introducido por el usuario es mayor, el programa brincará a una rutina llamada `error`. También se inicializa el registro `r4` para usarlo como contador de iteraciones y el `r3` que será el acumulador del resultado.

```gas
loop:
    cmp r4, r1 				@ compare r4 and r1 (n)
    bgt success 			@ branch to success if r4 > r1
    mul r3, r4, r4		 	@ r3 <- r4 * r4
    add r2, r2, r3		 	@ r2 <- r2 + r3
    add r4, r4, #1 			@ r4 <- r4 + 1
    b loop
    
success:
    ldr r0, =message2 			@ r0 <- &message2
    ldr r1, =number_read 		@ r1 <- &number_read
    ldr r1, [r1] 			@ r1 <- *r1
    bl printf 				@ call to printf
    b end
```

El programa entra a un _loop_ que compara el contador `r4` con el número **n** indicado por el usuario. Si las iteraciones son mayores, el programa termina saltando a la rutina `success`. Si no, se salta esa línea y multiplica el contador por sí mismo, colocando el resultado en `r3`. El resultado de la multiplicación se suma con el acumulador `r2`, después se incrementa el contador `r4` y el programa brinca de nuevo a repetir la rutina.
Cuando el programa termina y salta a la rutina `success`, el registro `r0` se carga con el segundo mensaje para hacerle saber el resultado al usuario llamando a la función `printf`. Después el programa salta a la rutina `end`.

```gas
error:
    ldr r0, =message3 			@ r0 <- &message3
    bl printf 				@ call to printf
    
end:
    bx lr 				@ return from main using lr
```

La rutina error carga `r0` con el tercer mensaje para hacerle saber al usuario que rebasó el límite para hacer el cálculo correcto de la sumatoria, el cual se imprime con la función `printf`. El programa sigue la secuencia y entra a la rutina `end`, donde regresa de la función `main` usando el registro `lr`.

```gas
.global printf
.global scanf
```

Con las últimas líneas, se declaran las funciones externas `printf` y `scanf` para que se les pueda llamar dentro del código y funcione.

# Resultados
El código se compiló por medio de la terminal de Raspbian con los siguientes comandos:

```
$ as -g -mfpu=vfpv2 -o n_squared_done.o n_squared_done.s
$ gcc -o n_squared_done n_squared_done.o
$ ./n_squared_done
```

Cabe resaltar que para que estos comandos funcionen y se pueda compilar el programa correctamente, la terminal debe estar dentro de la carpeta donde se encuentra el archivo.
Los resultados obtenidos fueron los siguientes:

![resultados de ejecución](https://github.com/dafsgit/comp_arch/blob/main/img/n_squared_done.png)

Como se puede observar en las imágenes, se introdujeron varios números como argumentos para verificar que el programa esté hecho correctamente. Se puede apreciar que, en todos los ejemplos, el programa da la respuesta correcta y que en los casos donde el número sobrepasa el límite, el mensaje que aparece es el adecuado.

# Conclusiones
Hacer esta práctica con un set de instrucciones tan limitado definitivamente le agrega complejidad al problema, pero es una mejora comparando con ensamblador, ya que este lenguaje sí tiene una instrucción para multiplicar. Con este tipo de lenguajes se puede jugar con la secuencia de instrucciones y las estructuras para conseguir diferentes resultados.

Lo importante de esta práctica fue manipular los registros de manera inteligente para usar correctamente las funciones printf y scanf, ya que era muy fácil entregar los datos que ocupan estas funciones de manera desordenada y así el programa no entregaría una respuesta correcta.


_<sub>Escrito por Dafne V. Peña Cortés (A01732610).</sub>_