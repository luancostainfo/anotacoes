# 01 - Visão geral sobre o curso

Objetivo: Construir projeto do zero utilizando arquitetura hexagonal.


## Ovewview

Criado por Alistar Cockburn.

Também conhecida como portas e adaptadores.

Objetivo: Isolar totalmente a lógica da aplicação (regras de negócio) do mundo externo (banco de dados, interfaces web, comunicação com outras APIs, mobile, mensageria, frameworks, bibliotecas e etc).

Esse isolamento é feito através de portas e adaptadores.

Portas são as interfaces e os adaptadores são as implementações. 

![Descrição da image%20m](img/Pasted%20image%2020240902213804.png)

No core temos as regras de negócio da aplicação. Essa camada não acessa e não é acessada por nenhuma outra camada.

Do lado esquerdo temos as portas e adaptadores para entrada do sistema.

Do lado direito temos as portas e adaptadores para saída do sistema.

 
![Descrição da image%20m](img/Pasted%20image%2020240902214125.png)

![Descrição da image%20m](img/Pasted%20image%2020240902214214.png)