# Mini-Compiler

Minicompilador en Java para un lenguaje sencillo con variables enteras y cadenas, expresiones, condicionales y bucles. Lo desarrollé como práctica universitaria a partir de una base de código proporcionada por el profesor.

## Evolución del proyecto

1. **Análisis léxico.** Implementé un autómata finito que convierte el código fuente en tokens. Esta primera etapa me sirvió para distinguir palabras reservadas de identificadores y tratar comentarios, literales y operadores.
2. **Análisis sintáctico.** Implementé un analizador descendente recursivo que comprueba la gramática. Separé las reglas de las expresiones por niveles para representar la precedencia de los operadores.
3. **Ejecución.** Conecté el analizador con el motor de ejecución de la práctica. El programa muestra los tokens, las instrucciones generadas y el resultado. Los ejemplos incluyen el factorial, la búsqueda de primos y operaciones lógicas.

## Cómo probarlo

Desde la raíz del repositorio, con un JDK y sin dependencias externas:

```sh
cd MiniCompilador
javac -encoding UTF-8 -d out tal/*.java
java -cp out tal.Main test/factorial.txt
```

La última línea debe ser `OK: 3628800`.

El código fuente está en [tal](MiniCompilador/tal) y los ejemplos en [test](MiniCompilador/test). El archivo `test/tokens.txt` sirve para observar el análisis léxico y provoca un error al pasar al análisis sintáctico.
