## Estender linguagem OO2 com conceito de MÓDULO da linguagem RUBY.

Módulos são conjuntos de métodos e constantes que podem ser aplicados a classes, permitindo assim uma alternativa de herança múltipla por meio de uma forma controlada de adicionar funcionalidades às classes.

Em Ruby há formas distintas para adicionar funcionalidades de módulos:

* **extend**: adiciona métodos e consantes do módulo à classe destino.

```ruby
  ClasseA.extend(Mod1)
```
ClasseA passa a ter os métodos de Mod1 como métodos de classe / abstratos.

```ruby
obj1.extend(Mod1)
```
obj1 recebe os métodos de Mod1 como métodos de instância, mas outras instâncias dest objeto não terão estes métodos. 

***

* **include**: na definição de uma classe, um include de módulo faz com que todas as instâncias tenham os métodos do módulo.
```ruby
Class Klazz
  Include Mod
end
```