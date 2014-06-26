### Sample 1
```
{
	module Mordida {
		int dano = 20;
		
		proc morde(Pessoa p) {
			p.vida := p.vida - dano;
			write("It's super effective")
		}
	} ,
	
	classe Pessoa  {
		include Mordida;

		int vida = 1000,
		string nome = "";
 
		Pessoa(string nome){
			this.nome := nome
		},
 
		proc print() {
			write("-----------");
			write("nome: ");write(this.nome);
			write("vida: ");write(this.vida);
			write("-----------")
		}
 
	}; 
		
	{
		Pessoa suarez := new Pessoa("Luiz T-Rex Suarez"),
		Pessoa chielini := new Pessoa("Chielini");
		
		chielini.print();
		write("A Wild Suárez Appears!");
		write("Suárez used Bite!");
		suarez.morde(chielini);
		chielini.print()
		
	}
}
```