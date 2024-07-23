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













