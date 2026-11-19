# 7. Más sobre cadenas de texto 

## 1. Operaciones básicas

Ya hemos visto en apartados anteriores que Python permite manejar cadenas de texto utilizando indistintamente comillas simples o dobles. Podemos crearlas con un texto predefinido en el programa, o pedirlas al usuario a través de la instrucción input:

```py
texto = "Hola"
texto2 = 'Buenas' 
texto3 = input("Dime tu nombre: ")
```

Además, también hemos visto las siguientes operaciones básicas:

* **Concatenación:** unimos cadenas con el operador `+`

```py
nombre = "May"
texto = "Hola, " + nombre  # Hola, May
```

* **Conversión a cadena:** convertimos cualquier dato a cadena con `str()`

```py
edad = 17
texto = "Tengo " + str(edad) + " años"
```

* **Repetir cadenas:** repetimos una cadena usando `*`:

```py
texto = "Hola" * 3  # HolaHolaHola
```

A estas operaciones básicas ya conocidas, podemos añadir la siguiente: 

* **Índices y longitud:** podemos acceder a un carácter concreto con corchetes `[]` y conocer la longitud de la cadena con `len()`:

```py
texto = "Hola"
print(texto[0])  # H
print(len(texto))  # 4
```

## 2. Operaciones avanzadas

* **Dividir cadenas:** usamos `split()` para separar una cadena en una lista de palabras, usando un delimitador:

```py
texto = "Uno,Dos,Tres"
partes = texto.split(",")  # ["Uno", "Dos", "Tres"]
```

* **Unir listas en cadenas:** Con `join()`, podemos unir elementos de una lista en una cadena, separándolos con un delimitador:

```py
partes = ["Uno", "Dos", "Tres"]
texto = ','.join(partes)  # Uno,Dos,Tres
```

* **Reemplazar texto:** replace() sustituye una parte de la cadena por otro texto:

```py
texto = "Java es el mejor lenguaje"
texto2 = texto.replace("Java", "Python")  # Python es el mejor lenguaje
```

* **Convertir mayúsculas/minúsculas:** Usamos `lower()` y `upper()` para convertir texto a minúsculas o mayúsculas:

```py
texto = "Hola, buenas"
texto_mayus = texto.upper()  # HOLA, BUENAS
```

* **Buscar en cadenas:** Con `find()`, encontramos la posición de una subcadena, y con `in` verificamos si una palabra está presente:

```py
texto = "Hola, buenas"
posicion = texto.find("buenas")  # 6
if "buenas" in texto:
    print("El texto contiene 'buenas'")
```

* **Subcadenas:** Para extraer una parte de la cadena, usamos el formato cadena[inicio:fin]:

```py
texto = "Hola, buenas tardes"
subcadena = texto[6:12]  # buenas
subcadena2 = texto[6:]   # buenas tardes
```

* **Comparar cadenas:** Usamos operadores de comparación (<, >, ==) para comparar alfabéticamente:

```py
texto1 = "Hola"
texto2 = "buenas"
if texto1 < texto2:
    print('"Hola" es menor que "buenas"')
```

* **Eliminar espacios:** `strip()` elimina espacios al inicio y al final de una cadena. También están `lstrip()` y `rstrip()` para limpiar solo a la izquierda o derecha:

```py
texto = "\tHola   "
texto_limpio = texto.strip()  # "Hola"
```

## 3. Es tu turno

**Ejercicio 1. Analizando palabras**

Crea un programa llamado `analizar_palabra.py` que permita analizar una palabra introducida por el usuario.

El programa debe:

1. Pedir una palabra.
2. Mostrar cuántos caracteres tiene.
3. Mostrar el primer carácter.
4. Mostrar el último carácter.
5. Mostrar la palabra repetida tres veces, separando cada repetición con un espacio.

**Ejemplo de ejecución:**

```text
Introduce una palabra: Python

Longitud: 6
Primer carácter: P
Último carácter: n
Repetida: Python Python Python
```

*Conceptos:* `input()`, `len()`, índices, concatenación y repetición.

**Ejercicio 2. Creando nombres de usuario**

En una aplicación informática, los usuarios deben tener un nombre de usuario de entre 5 y 12 caracteres.

Crea un programa llamado `nombre_usuario.py` que:

1. Pida al usuario su nombre y sus apellidos.
2. Elimine los posibles espacios que haya al principio y al final de los datos introducidos.
3. Convierta los datos a minúsculas.
4. Construya un nombre de usuario utilizando las tres primeras letras del nombre y las tres primeras letras del primer apellido.
5. Muestre el nombre de usuario generado y su longitud.

**Ejemplo de ejecución:**

```text
Introduce tu nombre:   Alejandro
Introduce tu primer apellido: García

Nombre de usuario: alegar
Longitud: 6 caracteres
```

*Conceptos:* `strip()`, `lower()`, subcadenas, concatenación y `len()`.

**Pista:** recuerda que puedes extraer los tres primeros caracteres utilizando un corte de cadena.

**Ejercicio 3. Gestionando participantes**

Estás organizando un torneo de videojuegos y necesitas registrar a sus participantes.

Crea un programa llamado `participantes.py` que:

1. Pida al usuario los nombres de cinco participantes, todos en una única línea y separados por comas.
2. Utilice `split()` para convertir la cadena en una lista.
3. Muestre la lista de participantes.
4. Muestre cuántos participantes hay registrados.
5. Muestre cada participante en una línea diferente utilizando un bucle `for`.

**Ejemplo de ejecución:**

```text
Introduce los participantes:
Lucía, Marcos, Pablo, Ana, Sergio

Lista de participantes:
['Lucía', ' Marcos', ' Pablo', ' Ana', ' Sergio']

Total de participantes: 5

Participantes registrados:
Lucía
Marcos
Pablo
Ana
Sergio
```

**Importante:** observa que en el ejemplo aparecen espacios delante de algunos nombres. Intenta eliminarlos para que todos los elementos de la lista queden correctamente almacenados.

*Conceptos:* `split()`, `strip()`, listas, `len()` y bucle `for`.

**Ejercicio 4. Generando un mensaje**

El equipo organizador del torneo quiere publicar los nombres de los participantes en su página web.

Partiendo de esta lista:

```python
participantes = ["Lucía", "Marcos", "Pablo", "Ana", "Sergio"]
```

Crea un programa llamado `mensaje_torneo.py` que genere una única cadena de texto con todos los participantes separados por el símbolo ` | `.

El resultado debe ser:

```text
Participantes del torneo:
Lucía | Marcos | Pablo | Ana | Sergio
```

**Reto adicional:** genera otro mensaje en el que los nombres aparezcan separados por comas y el último participante vaya precedido de la palabra «y».

*Conceptos:* `join()` y listas.

**Ejercicio 5. Corrigiendo mensajes**

En un chat de videojuegos se ha detectado que algunos mensajes contienen expresiones que no deberían aparecer.

Crea un programa llamado `corregir_mensaje.py` que:

1. Pida al usuario que introduzca un mensaje.
2. Sustituya todas las apariciones de la palabra `error` por la palabra `aviso`.
3. Muestre el mensaje original y el mensaje corregido.

**Ejemplo de ejecución:**

```text
Escribe un mensaje:
Se ha producido un error al guardar. Otro error en el sistema.

Mensaje original:
Se ha producido un error al guardar. Otro error en el sistema.

Mensaje corregido:
Se ha producido un aviso al guardar. Otro aviso en el sistema.
```

**Reto adicional:** haz que el programa también sustituya las apariciones de `ERROR` y `Error`, independientemente de cómo estén escritas.

*Conceptos:* `replace()` y cadenas de texto.

**Ejercicio 6. Buscando palabras en un mensaje**

Un sistema de moderación necesita comprobar si determinados términos aparecen en los mensajes de los usuarios.

Crea un programa llamado `buscar_palabra.py` que:

1. Pida al usuario que introduzca un mensaje.
2. Pida una palabra que quiera buscar.
3. Compruebe si la palabra aparece en el mensaje.
4. Si aparece, muestre la posición de la primera aparición y cuántas veces aparece.
5. Si no aparece, muestre un mensaje indicándolo.

La búsqueda debe ignorar las diferencias entre mayúsculas y minúsculas.

**Ejemplo de ejecución:**

```text
Introduce un mensaje:
Me gusta Python porque Python es muy versátil.

¿Qué palabra quieres buscar? python

La palabra 'python' aparece en el mensaje.
Primera aparición: posición 10
Número de apariciones: 2
```

**Pista:** puedes utilizar `lower()`, `find()` y `count()`.

*Conceptos:* `in`, `find()`, `count()` y `lower()`.

**Ejercicio 7. Descifrando un código**

En un sistema informático, algunos productos tienen códigos identificativos con el siguiente formato:

```text
TEC-2026-AB1234
```

El código está formado por tres partes:

- Las tres primeras letras identifican la categoría.
- Los cuatro números siguientes indican el año.
- Los últimos seis caracteres identifican el producto.

Crea un programa llamado `descifrar_codigo.py` que:

1. Pida al usuario un código identificativo.
2. Extraiga la categoría.
3. Extraiga el año.
4. Extraiga el identificador del producto.
5. Muestre cada parte por separado.

**Ejemplo de ejecución:**

```text
Introduce el código: TEC-2026-AB1234

Categoría: TEC
Año: 2026
Identificador: AB1234
```

**Reto adicional:** comprueba que el código tiene exactamente 15 caracteres y que contiene los guiones en las posiciones correspondientes. Si no cumple estas condiciones, muestra un mensaje de error.

*Conceptos:* índices, subcadenas, `len()`, condicionales y operadores lógicos.


**Ejercicio 8. Comparando nombres**

En una clasificación de un torneo se necesita comparar alfabéticamente los nombres de dos participantes.

Crea un programa llamado `comparar_nombres.py` que:

1. Pida dos nombres.
2. Elimine los posibles espacios al principio y al final.
3. Convierta ambos nombres a minúsculas.
4. Compare los nombres alfabéticamente.
5. Indique cuál aparecería primero en una ordenación alfabética o si son iguales.

**Ejemplo de ejecución:**

```text
Introduce el primer nombre: Marcos
Introduce el segundo nombre: Ana

Ana aparecería antes que Marcos en la lista.
```

**Prueba también:** introduce dos nombres iguales, pero escritos con mayúsculas y minúsculas diferentes.

*Conceptos:* `strip()`, `lower()` y operadores de comparación.

### Ejercicio 9. Detectando palíndromos

Un palíndromo es una palabra que se lee igual de izquierda a derecha que de derecha a izquierda.

Por ejemplo:

- radar
- oso
- reconocer
- salas

Crea un programa llamado `palindromo.py` que:

1. Pida una palabra al usuario.
2. La convierta a minúsculas.
3. Construya una nueva cadena con los caracteres de la palabra en orden inverso.
4. Compare la palabra original con la invertida.
5. Indique si es un palíndromo.

**Ejemplo de ejecución:**

```text
Introduce una palabra: Radar

La palabra radar es un palíndromo.
```

**Pista:** puedes recorrer la palabra con un bucle `for`. En cada repetición, añade el carácter al principio de la cadena invertida.

*Conceptos:* `lower()`, bucle `for`, concatenación y comparación de cadenas.

**Ejercicio 10. Reto final: analizador de textos**

Vas a crear un pequeño programa capaz de analizar un texto y obtener información sobre su contenido.

Crea un programa llamado `analizador_textos.py` que:

1. Pida al usuario que introduzca una frase.
2. Elimine los espacios sobrantes al principio y al final.
3. Muestre la frase completamente en mayúsculas y en minúsculas.
4. Muestre cuántos caracteres tiene la frase.
5. Divida la frase en palabras utilizando los espacios como separador.
6. Muestre cuántas palabras contiene.
7. Muestre cada palabra en una línea diferente.
8. Identifique y muestre la palabra más larga.
9. Pida al usuario una palabra y compruebe si aparece en el texto, sin distinguir entre mayúsculas y minúsculas.

**Ejemplo de ejecución:**

```text
Introduce una frase:
Python permite crear programas muy interesantes

--- ANÁLISIS DEL TEXTO ---

En mayúsculas:
PYTHON PERMITE CREAR PROGRAMAS MUY INTERESANTES

En minúsculas:
python permite crear programas muy interesantes

Número de caracteres: 49
Número de palabras: 7

Palabras encontradas:
Python
permite
crear
programas
muy
interesantes

Palabra más larga: interesantes

¿Qué palabra quieres buscar? PYTHON

La palabra aparece en el texto.
```

**Reto adicional:** muestra las palabras ordenadas alfabéticamente sin modificar la lista original.

*Conceptos:* `strip()`, `upper()`, `lower()`, `len()`, `split()`, listas, `for`, `if`, `in`, `max()` y comparación de cadenas.
