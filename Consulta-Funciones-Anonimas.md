**Trabajo de Consulta**
1. Definición y Concepto de Funciones Anónimas
¿Qué son? 
Las funciones anónimas, también llamadas lambdas, son funciones definidas sin un nombre. Se usan para tareas pequeñas y específicas, muchas veces como parámetros de otras funciones. Esto permite definir el comportamiento deseado en el lugar exacto donde se necesita, sin necesidad de nombrarla o reutilizarla en otra parte del código.

Diferencias con funciones nombradas: Mientras que las funciones nombradas suelen declararse para ser reutilizadas, las funciones anónimas existen sólo para un propósito específico. Por eso, se usan principalmente en funciones de orden superior (como map o filter) y en código que se enfoca en la simplicidad y la claridad.

Cuándo es conveniente usarlas: Es común usar funciones anónimas cuando la lógica es breve y simple, o cuando no hace falta reutilizar la función en otros contextos. Por ejemplo, al procesar listas o ejecutar código en respuesta a eventos en aplicaciones.

2. Características de las Funciones Anónimas
Sintaxis en Scala, Java y Python:
En Scala, la sintaxis típica es (parametros) => expresion.
scala

val suma = (x: Int, y: Int) => x + y
En Java (a partir de Java 8), la sintaxis es (parametros) -> expresion.

java
(int x, int y) -> x + y
En Python, las funciones anónimas se crean usando lambda, con la forma lambda parametros: expresion.

python
suma = lambda x, y: x + y

Principales características:
Ausencia de nombre: No se les asigna un nombre, lo que hace más conciso el código.
Uso como argumentos: Son especialmente útiles para pasar lógica personalizada a funciones de orden superior.
Empleo en programación funcional: En este paradigma, se espera que las funciones se traten como valores, y las funciones anónimas ayudan a implementar este principio.
Implementación y Ejemplos Prácticos
Ejemplo en Scala:

val numeros = List(1, 2, 3, 4)
val doblados = numeros.map(x => x * 2)
println(doblados) // Salida: List(2, 4, 6, 8)

Ejemplo en Java:

java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class EjemploAnonimo {
    public static void main(String[] args) {
        List<Integer> numeros = Arrays.asList(1, 2, 3, 4);
        List<Integer> doblados = numeros.stream()
                                        .map(x -> x * 2)
                                        .collect(Collectors.toList());
        System.out.println(doblados); // Salida: [2, 4, 6, 8]
    }
}


Ejemplo en Python:

python
numeros = [1, 2, 3, 4]
doblados = list(map(lambda x: x * 2, numeros))
print(doblados)  # Salida: [2, 4, 6, 8]
4. Analisis Comparativo
![image](https://github.com/user-attachments/assets/29248796-775d-453e-b14d-3391c75aeac9)

5. Aplicaciones Prácticas
Procesamiento de listas y colecciones: Las funciones anónimas son prácticas para manipular listas, especialmente con métodos como map, filter, o reduce.
APIs y librerías: Son ampliamente usadas en APIs que requieren funciones personalizadas, por ejemplo, en Streams de Java o en funciones de listas en Python.
Casos en proyectos reales: En aplicaciones de tiempo real, como sistemas de recomendación, procesamiento de datos o interfaces gráficas, las funciones anónimas ayudan a escribir código más limpio y directo.