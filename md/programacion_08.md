# 8. Funciones en Python

Las funciones son uno de los pilares de la programación. Nos permiten escribir código más eficiente y organizado, dividiendo grandes problemas en partes más pequeñas y manejables. 

En este apartado aprenderemos cómo **definir funciones**, **pasarles parámetros** y hacer que **devuelvan valores** que podemos usar más adelante.

## 1. ¿Qué es una Función?

Una **función** es un bloque de código que realiza una tarea específica y al que podemos llamar desde distintas partes de un programa.

Por ejemplo, si en un programa necesitamos mostrar un saludo varias veces, podemos escribir las instrucciones correspondientes cada vez o crear una función que se encargue de hacerlo.

**Ventajas de usar funciones**

* **Reutilización:** podemos ejecutar el mismo código tantas veces como necesitemos sin tener que repetirlo.
* **Organización:** permiten dividir un problema grande en tareas más pequeñas y fáciles de entender.
* **Mantenimiento:** facilitan la localización y corrección de errores, ya que cada función realiza una tarea concreta.

## 2. Definición de una función

En Python, se define una función usando la palabra clave `def`. Su sintaxis es la siguiente:

```py
def nombre_funcion(parámetros):
    # Instrucciones que realiza la función
    return valor_de_retorno
```

* **def:** palabra reservada que indica que vamos a definir una función.
* **nombre_funcion:** nombre que elegimos para identificarla.
* **():** paréntesis que pueden contener los parámetros que recibe la función.
* **parámetros:** variables que la función necesita para realizar su tarea (opcional).
* **return:** devuelve un resultado (opcional, pero útil).

Es importante respetar la indentación: las instrucciones que forman parte de la función deben estar desplazadas hacia la derecha.

### 2.1 Ejemplo básico

```py
def saludar():
    print("¡Hola, bienvenido!")
```

Al definir una función, Python no la ejecuta automáticamente. Para ejecutarla hay que llamar a la función escribiendo su nombre seguido de paréntesis: 

```py
saludar()  # Esto imprimirá "¡Hola, bienvenido!"
```

## 3. Funciones con parámetros

Las funciones pueden recibir parámetros que les permiten realizar tareas más complejas con diferentes datos.

```py
def sumar(a, b):
    resultado = a + b
    return resultado
```

Para llamar a esta función, escribimos su nombre y entre paréntesis indicamos el valor de dichos parámetros:

```py
print(sumar(3, 5))  # Esto imprimirá 8
```

En este caso, a y b son los **parámetros** de la función, y 3 y 5 son los **argumentos** que pasamos al llamarla.

> **Nota:** Es importante distinguir entre parámetros y argumentos. Los
> *parámetros* son las variables que se declaran en la definición de la
> función, mientras que los *argumentos* son los valores que se pasan a la
> función cuando es llamada.

### 3.1 Pasar un número indeterminado de argumentos

Es posible pasar un número variable de argumentos a una función, lo que es útil cuando no se sabe cuántos argumentos se recibirán.

Para hacer esto, se antepone un asterisco (*) al nombre del parámetro. Los argumentos se almacenan en una tupla.

```py
def menu(*platos):
    print('Hoy tenemos: ', end='')
    for plato in platos:
        print(plato, end=', ')
    return
```

Al llamar a la función con varios argumentos: 

```py
menu('pasta', 'pizza', 'ensalada') 
# Se imprimirá: "Hoy tenemos: pasta, pizza, ensalada" 
```

### 3.1 Parámetros por defecto

Puedes asignar valores por defecto a los parámetros. Si no se pasa un valor al llamarla, tomará el valor por defecto.

```py
def saludar(nombre="invitado"):
    print(f"¡Hola, {nombre}!")
```

Al llamar a la función:

```py
saludar()           # Imprime: ¡Hola, invitado!
saludar("Lucía")    # Imprime: ¡Hola, Lucía!
```

**Reto:** Define una función que reciba un número y lo multiplique por 5. Si no se pasa ningún argumento, que el número sea 10 por defecto.

### 4. Funciones que devuelven valores

Las funciones pueden devolver valores usando la palabra clave `return`. Esto es útil cuando necesitamos procesar el valor devuelto en otro punto del programa. Sin `return`, la función solo ejecuta su tarea y no podrías reutilizar el resultado que obtiene.

Por ejemplo, la siguiente función realiza la multiplicación de dos números:

```py
def multiplicar(a, b):
    return a * b
```

Al llamar a la función:

```py
resultado = multiplicar(4, 6)
print(resultado)  # Esto imprimirá 24
```

Puedes guardar el resultado en una variable y usarlo en cualquier otra parte del programa. 

**Contraejemplo: función que no devuelve valor**

```py
def multiplicar(a, b):
    print(a * b)  # Esto solo imprimirá el valor pero no lo devolverá

resultado = multiplicar(4, 6)  # El resultado no puede almacenarse ni usarse
print(resultado)  # Esto imprimirá "None", porque no se ha usado `return`
```

## 5. Ámbito de las variables

El ámbito (o *"scope"*) se refiere a desde dónde es accesible una variable. Hay dos tipos:

* **Local:** son las variables definidas dentro de una función, y solo existen dentro de esa función.
* **Global:** son las variables definidas fuera de las funciones, y son accesibles desde cualquier parte del código.

**Ejemplo de ámbito local:**

```py
def prueba():
    x = 10  # x es local
    print(x)

prueba()  # Imprime 10
# print(x)  # Esto daría un error, porque x no existe fuera de la función
```

**Ejemplo de ámbito global:**

```py
x = 10  # Variable global

def prueba():
    print(x)  # Puede acceder a la variable global

prueba()  # Imprime 10
```

## 6. Es tu turno

**Ejercicio 1. Personalizando saludos**. Crea un programa llamado `saludos.py` que:

- Defina una función `saludar(nombre)` que reciba el nombre de una persona.
- La función debe mostrar por pantalla el mensaje: `¡Hola, nombre! Bienvenido/a`.
- Llama a la función al menos tres veces, utilizando nombres diferentes.

**Reto adicional:**  modifica la función para que, si no se proporciona ningún nombre, utilice el valor "invitado" por defecto. Comprueba que funciona tanto llamándola con un nombre como sin argumentos.

**Ejercicio 2. Calculando descuentos**. Una tienda online necesita calcular el precio final de sus productos después de aplicar un descuento. Crea un programa llamado `descuentos.py` que:

- Defina una función `calcular_precio(precio, descuento=10)` que reciba el precio original y el porcentaje de descuento.
- La función debe calcular y devolver el precio final, sin mostrarlo por pantalla.
- Llama a la función para calcular:
  - Un producto de 100 € aplicando el descuento por defecto.
  - Un producto de 80 € aplicando un descuento del 25 %.
- Guarda los resultados en variables y muéstralos por pantalla.

**Reto adicional:** crea una función `mostrar_precio(precio)` que reciba el precio final y lo muestre con un mensaje informativo. Utiliza el resultado devuelto por `calcular_precio()` como argumento de esta nueva función.
   
**Ejercicio 3. Calculando la media de una clase.** Un profesor quiere calcular la nota media de un alumno a partir de sus calificaciones. Crea un programa llamado `media_notas.py` que:

- Defina una función `calcular_media(notas)` que reciba una lista de números.
- La función debe calcular y devolver la media de las notas.
- Si la lista está vacía, debe devolver 0 para evitar una división entre cero.

Llama a la función con diferentes listas de notas y muestra los resultados.

    ```py
    media([4, 5, 6, 7, 8])  # Esto devolverá 6.0
    ```

***Ejemplo de uso:***

```txt
notas = [7, 8, 6, 9, 10]
media = calcular_media(notas)
print("Nota media:", media)

Resultado:
Nota media: 8.0
```

**Reto adicional:** crea una función es_aprobado(media) que reciba una nota media y devuelva True si es igual o superior a 5, y False en caso contrario. Utiliza ambas funciones para indicar si el alumno ha aprobado.

**Ejercicio 4. Calculando factoriales**. En matemáticas, el factorial de un número entero no negativo se representa mediante el símbolo !. El factorial de un número se calcula multiplicando todos los números enteros positivos desde 1 hasta ese número. Por ejemplo, el factorial de 5 es 5 * 4 * 3 * 2 * 1 = 120. Además, por definición, el factorial de 0 es 1.

Crea un programa llamado `factorial.py` que:

- Defina una función `calcular_factorial`(numero)` que reciba un número entero no negativo.
- La función debe calcular el factorial utilizando un bucle y devolver el resultado.
- Comprueba el funcionamiento con diferentes números, incluyendo 0 y 1.

**Reto adicional:** crea una función que solicite un número al usuario y utilice `calcular_factorial()` para mostrar su factorial.

**Ejercicio 5. Clasificando números**. Vamos a crear un pequeño programa que analice números y nos indique algunas de sus características. Crea un programa llamado `clasificar_numeros.py` que incluya las siguientes funciones:

- `es_par(numero)`: devuelve `True` si el número es par y `False` si es impar.
- `es_positivo(numero)`: devuelve `True` si el número es positivo y `False` en caso contrario.
- `clasificar_numero(numero)`: utiliza las dos funciones anteriores para mostrar información sobre el número recibido.

La función `clasificar_numero()` debe indicar si el número es:

- Cero.
- Positivo y par.
- Positivo e impar.
- Negativo y par.
- Negativo e impar.

**Ejemplo de ejecución:**

Introduce un número: 8
El número 8 es positivo y par.

Otro ejemplo:
Introduce un número: -5
El número -5 es negativo e impar.

> **Importante:** la función `clasificar_numero()` debe utilizar `es_par()` y `es_positivo()`. No repitas dentro de ella las operaciones que ya realizan esas funciones.

**Ejercicio 6. Gestión de una lista de la compra**. Vamos a desarrollar un pequeño programa para gestionar los productos que necesitamos comprar. Crea un programa llamado `lista_compra.py` que permita realizar diferentes operaciones mediante un menú.

- añadir_producto(lista, producto): añade un producto a la lista
- eliminar_producto(lista, producto): elimina el producto indicado si existe. Si no está en la lista, debe mostrar un mensaje informativo.
- mostrar_lista(lista): muestra todos los productos de la lista. Si está vacía, debe indicarlo.
- vaciar_lista(lista): elimina todos los productos de la lista.

El programa principal debe mostrar un menú con las siguientes opciones:

```txt
--- LISTA DE LA COMPRA ---

1. Añadir producto
2. Eliminar producto
3. Mostrar lista
4. Vaciar lista
5. Salir
```

- El usuario podrá seleccionar una opción y el programa ejecutará la función correspondiente.
- El menú debe repetirse hasta que el usuario elija la opción de salir.

**Reto adicional:** evita que se añada un producto que ya esté en la lista.

**Ejercicio 7. Generador de contraseñas**. Vamos a crear una pequeña herramienta que permita generar contraseñas aleatorias y comprobar si cumplen unos requisitos básicos de seguridad. El programa tendrá dos funciones principales:

**A. Generar una contraseña**

Crea una función `generar_contraseña(longitud)` que:

- Reciba la longitud deseada para la contraseña.
- Genere una contraseña aleatoria utilizando letras mayúsculas, minúsculas y números.
- Devuelva la contraseña generada.

Para elegir caracteres aleatorios utilizaremos el **módulo random**. En concreto, `random.choice(secuencia)` selecciona un elemento al azar de una secuencia, como una lista o una cadena de texto.

```py
import random
caracteres = "ABCDEFabcdef0123456789"
letra = random.choice(caracteres) # letra contiene uno de los caracteres seleccionados al azar.
```

**B. Comprobar la seguridad de una contraseña**

Crea una función `es_segura(contraseña)` que reciba una contraseña y devuelva:

- `True` si cumple todos los requisitos.
- `False` si no los cumple.

Para considerar que una contraseña es segura en este ejercicio, debe cumplir estas tres condiciones:

- Tener al menos 8 caracteres.
- Contener al menos una letra mayúscula.
- Contener al menos una letra minúscula.
- Contener al menos un número.

Para comprobar los caracteres puedes utilizar estos métodos de las cadenas:

- `isupper()`: devuelve `True` si el carácter es una letra mayúscula.
- `islower()`: devuelve `True` si el carácter es una letra minúscula.
- `isdigit()`: devuelve `True` si el carácter es un dígito numérico (0-9)

**Reto adicional:** modifica `generar_contraseña()` para garantizar que todas las contraseñas generadas tengan al menos una mayúscula, una minúscula y un número, siempre que la longitud solicitada sea igual o superior a 3.

**Ejercicio 8. El juego del ahorcado**. En este ejercicio, vamos a programar una versión sencilla del juego en Python, usando funciones para organizar el código. No será necesario dibujar el ahorcado; basta con contar los intentos restantes y mostrar el progreso de la palabra.

- El programa elegirá una palabra al azar de una lista de palabras y el jugador deberá adivinarla introduciendo letras.
- Cada vez que el jugador acierte una letra, se mostrará su posición en la palabra.
- El juego termina cuando el jugador adivina todas las letras, o se queda sin intentos.

Funciones que debes crear:

- `elegir_palabra(lista_palabras)`: recibe una lista de palabras y devuelve una palabra elegida al azar de la lista.
- `mostrar_progreso(palabra, letras_acertadas)`: muestra la palabra oculta, reemplazando las letras no adivinadas por guiones bajos _. Por ejemplo, si la palabra es "python" y las letras acertadas son ['p', 'o'], mostrará: p _ _ _ o _
- `pedir_letra()`: pide al usuario que introduzca una letra. Valida que solo sea una letra y que no se haya introducido antes (opcional). Devuelve la letra en minúscula.
- `jugar(lista_palabras)`: es la función principal del juego. Pasos que debe realizar:
    - Elegir una palabra al azar con `elegir_palabra(lista_palabras)`.
    - Inicializar una lista vacía letras_acertadas y un número máximo de intentos (por ejemplo, 6).
    - Mientras el jugador tenga intentos y queden letras por adivinar:
      - Mostrar el progreso con `mostrar_progreso(palabra, letras_acertadas)`.
      - Pedir una letra con `pedir_letra()`.
      - Si la letra está en la palabra, añadirla a letras_acertadas.
      - Si no, restar un intento y avisar al jugador.
    - Cuando termine el juego, mostrar un mensaje de *“¡Has ganado!”* o *“Has perdido. La palabra era…”*.

**Pistas:** 
- Usa `random.choice(lista_palabras)` para elegir la palabra.
- Conviene usar `palabra.lower()` para evitar problemas con mayúsculas.
- Puedes guardar las letras acertadas y también las falladas para informar al jugador.
- Recuerda que puedes usar bucles para recorrer la palabra y mostrar su progreso.


