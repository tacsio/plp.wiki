### Estender linguagem OO2 com conceito de Módulo da linguagem Ruby.

Módulos são conjuntos de métodos e constantes que podem ser aplicados a classes, permitindo assim uma alternativa de herança múltipla por meio de uma forma controlada de adicionar funcionalidades às classes.

Em Ruby há formas distintas para adicionar funcionalidades de módulos:

Considere o seguinte módulo:
```ruby
module Foo
  def say_hello
    puts 'Hello World!'
  end
end
```

***

* **include**: na definição de uma classe, um include de módulo faz com que todas as instâncias tenham os métodos do módulo.

```ruby
class Bar
  include Foo
end
```

A classe Bar passa a ter os métodos de Foo como métodos de instância.

```ruby
Bar.say_hello
# NoMethodError: undefined method ‘say_hello’ for Bar:Class

Bar.new.say_hello
# Hello World!
```

***
* **extend**: adiciona métodos e constantes do módulo à classe destino.

```ruby
class Bar
  extend Foo
end
```
Bar passa a ter os métodos de Foo como métodos de classe.

```ruby
Bar.say_hello
# Hello World!

Bar.new.say_hello
# NoMethodError: undefined method ‘say_hello’ for #<Bar:0x1e708>
```