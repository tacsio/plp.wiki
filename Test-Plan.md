PLANO DE TESTES OO3:

1. Declaracao de Módulo com constantes e / ou procedimentos;  -- DONE

2. Uso de include <modulo> em classes;

 2.1 Acesso à constante de módulo incluído na classe;  
     - No contexto da declaração da classe -- DONE
     - No contexto de execução do programa -- DONE

 2.2 Acesso à constante de módulo incluído em superclasse; -- DONE

 2.3. Acesso à procedimento de módulo incluído na classe; -- DONE

 2.4 Acesso à procedimento de módulo incluído em superclasse; -- DONE

 2.5 Gerar cenário de conflito de constantes e procedimentos entre Classe e Módulo. 
Verificar se a ordem seguida de preferência.
    - De constante   -- DONE com Classe > Módulo. 	
    - De Procedimento -- DONE com Classe > Módulo > Superclasse.

 2.6 Gerar cenário de conflito em que mais de um módulo declare constantes e 
 procedimentos com mesmo id mas resultados distintos, usando include. -- DONE

3. Uso de extend <modulo> em classes;

 3.1 Acesso à consante de módulo estendido na classe; -- DONE

 3.2 Acesso à constante de módulo estendido em superclasse; -- DONE

 3.3. Acesso à procedimento de módulo estendido na classe; -- DONE

 3.4 Acesso à procedimento de módulo estendido em superclasse; -- DONE

 3.5 Gerar cenário de conflito de constantes e procedimentos entre Classe, Módulo e Superclasse.
Verificar se a ordem seguida de preferência é Classe > Módulo > Superclasse, usando extend.  -- DONE

 3.6 Gerar cenário de conflito em que mais de um módulo declare constantes e 
 procedimentos com mesmo id mas resultados distintos, usando extend. -- DONE.