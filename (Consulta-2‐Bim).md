# [Consulta] Sobre la implementación de los conceptos de Herencia y Polimorfismo lenguaje de programación Pythona2bim wiki!
## Herencia

Existen tres conceptos clave en la programación orientada a objetos: encapsulamiento, herencia y polimorfismo.

Cuando una subclase hereda de una superclase, adquiere todos sus atributos y métodos. A esto se le llama "extender una clase".

### Ejemplo

Para modelar instrumentos musicales en una banda, podemos tener clases como Guitarra, Batería y Bajo, que comparten atributos y métodos comunes. En lugar de duplicar estos elementos, es más eficiente crear una clase base Instrumento, de la cual heredan las otras clases.

Para heredar en Python, se coloca el nombre de la superclase entre paréntesis después del nombre de la subclase:
![image](https://github.com/user-attachments/assets/2a3432b2-438f-4348-a31b-44619c64325b)
![image](https://github.com/user-attachments/assets/06f29e01-1586-45f4-8d43-ac75e12c0f2a)

Si necesitamos agregar un nuevo parámetro, como tipo_cuerda en Guitarra, 
se puede sobreescribir el método _**init **_de la clase Instrumento. 
En algunos casos, podemos querer sobreescribir un método de la superclase 
pero ejecutar también el método original de la superclase usando la sintaxis 
_**SuperClase.metodo(self, args).**_
 Por ejemplo, para llamar al método init de Instrumento desde Guitarra, 
usaríamos _**Instrumento.__init__(self, precio).**_

## Herencia múltiple
En Python, a diferencia de lenguajes como Java o C#, se admite la herencia múltiple, lo que significa que una clase puede heredar de varias clases simultáneamente. Por ejemplo, podríamos tener una clase _**Cocodrilo**_ que herede tanto de Terrestre, con métodos como **_caminar()_** y atributos como _**velocidad_caminar**_, como de _**Acuatico**_, con métodos como **_nadar()_** y atributos como **_velocidad_nadar_**. Se enumeran las clases base separándolas por comas:

![image](https://github.com/user-attachments/assets/fb468432-9daa-4f4d-ae89-19ffaa76b4f6)

Si alguna de las clases base tiene métodos con el mismo nombre y número de parámetros, la implementación del método en la clase que aparece más a la derecha en la lista de herencia prevalecerá. Por ejemplo, si _**Terrestre**_ tiene un método _**desplazar()**_ y _**Acuatico**_ también tiene un método _**desplazar()**_, el método de _**Terrestre**_ se usará si _**Cocodrilo**_ llama a **_desplazar()_**, ya que _**Terrestre**_ está a la izquierda en la lista. Por lo tanto, el método _**desplazar()**_ de Terrestre se ejecutará y imprimirá “El animal anda”.

![image](https://github.com/user-attachments/assets/361f529b-7ebc-40ed-872b-a1b501e82562)

## Polimorfismo

El término polimorfismo, que proviene del griego poly morphos (varias formas), describe la capacidad de los objetos de diferentes clases para responder al mismo mensaje o método. En la programación orientada a objetos, esto se logra a través de la herencia: un objeto de una clase derivada puede ser tratado como un objeto de su clase base, permitiendo que se use en lugares que esperan un objeto de la clase base.

En Python, al ser un lenguaje de tipado dinámico, no hay restricciones estrictas sobre los tipos de los argumentos que se pasan a una función. La única condición es que el objeto debe comportarse como se espera (por ejemplo, debe tener el método que se va a invocar). Por lo tanto, el polimorfismo en Python no es tan crucial como en lenguajes de tipado estático como Java o C++.

El término polimorfismo también se usa a veces para referirse a la sobrecarga de métodos, que es la capacidad de un lenguaje para determinar qué método ejecutar cuando hay varios métodos con el mismo nombre pero diferentes parámetros. En Python, no existe sobrecarga de métodos en el sentido tradicional; el último método definido sobrescribirá los anteriores. Sin embargo, se pueden lograr comportamientos similares usando parámetros con valores por defecto, la sintaxis *args y **kwargs, o decoradores.
Así, podríamos referenciar objetos mediante el tipo superclase, pero que en
el momento de ejecutar sus métodos, se llamará realmente a los métodos de
la clase derivada. El concepto de polimorfismo se encuentra muy ligado al
enlace dinámico. Python por defecto ya usa el enlace dinámico, con lo que
no requiere ninguna notación especial para usar polimorfismo

## Bibliografia
González Duque, R. (2011). Python para todos.
Rodó, D. M. (2023). El lenguaje Python. Accessed: Jul, 7.

















