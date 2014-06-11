### Gramática da Linguagem

```ANTLR
Programa ::= "{" ListaDeclaracaoOO ";" Comando "}"

Comando ::= Atribuicao
		| ComDeclaracao
		| While
		| IfThenElse
		| IO
		| Comando ";" Comando
		| Skip
		| New
		| ChamadaMetodo

Skip ::=

ComDeclaracao :: = "{" DecVariavel ";" Comando"}"

While ::= "while" Expressao "do" "{" Comando"}"

IfThenElse ::= "if" Expressao "then" "{" Comando"}"
				| "if" Expressao "then" "{" Comando"}" "else" "{" Comando"}"

ChamadaMetodo ::= Expressao "." Id "(" ListaExpressao ")" | Expressao "." Id "("")" 

ListaExpressao ::= Expressao | Expressao "," ListaExpressao

New ::= LeftExpression ":=" "new" Id  "("  [ListaExpressao] ")"

Atribuicao ::= LeftExpression ":=" Expressao

IO ::= "write" "(" Expressao ")" | "read" "(" Id ")"

Expressao ::= Valor | ExpUnaria | ExpBinaria | LeftExpression | this

Valor ::= ValorConcreto

ValorConcreto ::= ValorInteiro | ValorBooleano | ValorString | ValorNull

ExpUnaria ::= "-" Expressao | "not" Expressao | "length" Expressao

ExpBinaria ::= Expressao "+" Expressao
				| Expressao "-" Expressao
				| Expressao "and" Expressao
				| Expressao "or" Expressao
				| Expressao "==" Expressao
				| Expressao "++" Expressao

LeftExpression ::= Id | AcessoAtributo

AcessoAtributo ::= LeftExpression.Id | this.Id

ListaDeclaracaoOO := DecClasse
                   	| DecClasse "," ListaDeclaracaoOO
                   	| DecModulo
                   	| DecModulo "," ListaDeclaracaoOO

DecClasse ::= "classe" Id ["extends"  Id] "{" DecVariavel ";" DecConstrutor "," DecProcedimento "}"
				| "classe" Id ["extends"  Id] "{" UsaModulo";" DecVariavel ";" DecConstrutor "," DecProcedimento "}"

DecConstrutor := Id "(" ListaDeclaracaoParametro ")" "{" Comando "}"

DecVariavel ::= Tipo Id "=" Expressao
				| DecVariavel "," DecVariavel
				| Tipo Id ":=" "new" Id

DecProcedimento ::= "proc" Id "(" ListaDeclaracaoParametro ")" "{" Comando "}"
					| DecProcedimento "," DecProcedimento

DecModulo ::= "module" Id "{" DecConstante ";" DecProcedimento "}"

UsaModulo ::= "include" ListaId [“;” UsaModulo]
			| "extends" ListaId [“;” UsaModulo]

ListaId ::= Id | Id "," ListaId					

DecConstante ::= TipoPrimitivo Id "=" Valor
			| TipoPrimitivo Id "=" Valor "," DecConstante

ListaDeclaracaoParametro ::= Tipo Id | Tipo Id "," ListaDeclaracaoParametro

Tipo ::= TipoClasse | TipoPrimitivo

TipoClasse ::= Id

TipoPrimitivo ::= "string" | "int" | "boolean"
```