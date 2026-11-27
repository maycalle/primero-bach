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

***Ejemplo de ejecución:***

Precio final del primer producto: 90.0 €
Precio final del segundo producto: 60.0 €

**Reto adicional:** crea una función `mostrar_precio(precio)` que reciba el precio final y lo muestre con un mensaje informativo. Utiliza el resultado devuelto por `calcular_precio()` como argumento de esta nueva función.
   
**Ejercicio 3.** Escribe una función que reciba una muestra de números en una lista y devuelva su media.

    ```py
    media([4, 5, 6, 7, 8])  # Esto devolverá 6.0
    ```

¿Qué ocurre si la lista está vacía? Haz que la función devuelva 0 cuando reciba una lista vacía.

**Ejercicio 4.** Escribir una función que reciba un número entero positivo y devuelva su factorial.

    Pista: El factorial de un número n se calcula multiplicando todos los números enteros desde 1 hasta n. Por ejemplo, el factorial de 5 es 5 * 4 * 3 * 2 * 1 = 120.

    ```py
    factorial(5)  # Esto devolverá 120
    ```
   
**Ejercicio 5.** Crea una función que tome un número entero y retorne **True** si es par, y **False** si es impar.

    ```py
    es_par(4)  # Esto devolverá True
    es_par(7)  # Esto devolverá False
    ```
**Ejercicio 6. Gestión de una lista de la compra**. Crea un programa que tenga funciones para:

   - añadir_producto(lista, producto)
   - eliminar_producto(lista, producto)
   - mostrar_lista(lista)
   - vaciar_lista(lista)

    El programa debe mostrar un menú para que el usuario elija qué acción realizar.

**Ejercicio 7. Generador de contraseñas**. Crea las siguientes funciones:

   - generar_contraseña(longitud):genere una contraseña aleatoria usando letras y números.
   - es_segura(contraseña): devuelva True si tiene al menos 8 caracteres, una mayúscula, una minúscula y un número.

    En este ejercicio usamos el **módulo random**, que permite generar valores aleatorios en Python. En concreto, la función `random.choice(secuencia)` selecciona un elemento al azar de la secuencia que le indiquemos (por ejemplo, una lista o una cadena de texto). 

    Además, los métodos de cadenas como `isupper()`, `islower()` e `isdigit()` nos ayudan a comprobar el tipo de cada carácter:

    - `isupper()` → devuelve `True` si el carácter es una letra mayúscula.
    - `islower()` → devuelve `True` si el carácter es una letra minúscula.
    - `isdigit()` → devuelve `True` si el carácter es un dígito numérico (0–9).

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


