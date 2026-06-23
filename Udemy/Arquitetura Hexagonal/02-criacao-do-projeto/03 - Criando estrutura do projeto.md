
**application** - É onde fica o core da aplicação. Ou seja, onde ficam as regras de negócio. Essa camada deve ficar totalmente isolada do mundo externo.

**application/core**
	- domain - Entidades.
	- usecase - Casos de uso.

**application/ports**
	- in - Portas / interfaces de entrada.
	- out - Portas / interfaces de saída.

adapters - É onde ficam as implementações das portas de entrada e saída da aplicação.
	- in - Adaptadores de entrada como por exemplo um controller, fila, script e etc.
		- controller - Controladores da aplicação.
		- consumer - Consumidores da aplicação. 
	- out - Adaptadores de saída como banco de dados, requisições para outros serviços, produzir msg em outras filas e etc.
		- client - Cliente para realizar requisições para serviços.
		- repository - Acesso ao banco de dados.

![Descrição da image%20m](img/Pasted%20image%2020240902220942.png)