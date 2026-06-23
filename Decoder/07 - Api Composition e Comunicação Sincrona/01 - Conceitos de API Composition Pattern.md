O **API Composition Pattern** é um padrão arquitetural frequentemente utilizado em ambientes de microserviços para compor respostas de uma requisição a partir de múltiplas fontes ou serviços. Em vez de o cliente fazer chamadas diretas para cada microserviço, um componente intermediário—como um **API Gateway** ou um **serviço agregador**—orquestra essas chamadas, agrega os dados e retorna uma resposta única ao cliente.

### Principais Conceitos

- **Agregador de Serviços**:  
    Um componente responsável por realizar chamadas para vários microserviços, coletar os dados retornados e compor uma resposta unificada. Esse componente esconde a complexidade da arquitetura do cliente.
    
- **Desacoplamento**:  
    O cliente não precisa conhecer a estrutura interna dos microserviços. Ele interage com uma única API que consolida os dados necessários, promovendo uma maior independência entre as camadas da aplicação.
    
- **Orquestração vs. Coreografia**:  
    No API Composition Pattern, há uma **orquestração centralizada** onde um componente específico gerencia a comunicação entre os serviços. Isso difere da coreografia, onde os serviços interagem de forma mais distribuída e independente.
    
- **Paralelismo e Performance**:  
    Para minimizar a latência, as chamadas aos diferentes microserviços podem ser executadas em paralelo. No entanto, é importante gerenciar corretamente os timeouts e implementar estratégias de fallback caso algum serviço esteja indisponível.
    
- **Resiliência e Tratamento de Falhas**:  
    Como a resposta depende de múltiplos serviços, é crucial ter mecanismos para lidar com falhas—como circuit breakers, retries e timeouts—para garantir que a indisponibilidade de um serviço não comprometa toda a operação.
    

### Benefícios

- **Simplificação da Comunicação**:  
    O cliente interage com uma única API, sem precisar conhecer ou gerenciar várias chamadas a serviços distintos.
    
- **Flexibilidade e Evolução Independente**:  
    Cada microserviço pode evoluir independentemente, enquanto o agregador se encarrega de compor a resposta final.
    
- **Melhoria na Experiência do Cliente**:  
    Ao receber uma resposta única e completa, a experiência do usuário final é aprimorada, com menos chamadas e menos complexidade.
    

### Desafios

- **Latência Acumulada**:  
    Como a resposta depende de várias chamadas, a latência pode aumentar se não houver uma boa estratégia de paralelismo e otimização.
    
- **Complexidade no Agregador**:  
    A lógica de composição pode se tornar complexa, especialmente quando há muitos serviços envolvidos ou quando os dados precisam ser transformados antes de serem consolidados.
    
- **Gestão de Falhas**:  
    É necessário implementar estratégias robustas para lidar com falhas em qualquer um dos serviços chamados, garantindo a resiliência da aplicação.
    

### Exemplo Prático

Imagine um sistema de e-commerce onde uma requisição para visualizar os detalhes de um pedido precisa de informações de:

- Serviço de **Pedidos** (dados do pedido)
- Serviço de **Produtos** (informações sobre os produtos)
- Serviço de **Clientes** (dados do cliente)

Em vez do cliente fazer três requisições separadas, um serviço agregador realiza as chamadas a esses três serviços e compõe a resposta final, retornando uma visão completa do pedido.

---

Em resumo, o API Composition Pattern é uma abordagem que facilita a interação com uma arquitetura de microserviços, promovendo desacoplamento, simplificação das interfaces e melhor experiência para o cliente, ao mesmo tempo que impõe desafios em termos de desempenho e resiliência que devem ser cuidadosamente gerenciados.

https://chatgpt.com/c/67b1d794-24e4-8006-88d1-2db85618acf4


## Anotações da aula


**Prós:**

- Simplifica a comunicação para o cliente, centralizando as requisições.
- Desacopla o cliente dos microserviços internos.
- Facilita a agregação e transformação dos dados.
- Permite evolução independente dos microserviços.
- Melhora a experiência do usuário com respostas completas em uma única chamada.

**Contras:**

- Pode aumentar a latência se as chamadas não forem paralelizadas.
- Introduz complexidade no serviço agregador.
- Exige mecanismos robustos de tratamento de falhas (circuit breakers, retries, etc.).
- A falha de um serviço pode impactar a resposta agregada.
- Pode se tornar um gargalo se não for bem dimensionado.


**Maneiras de implementar**

- Próprio cliente fazer as requisições para os N serviços
- Utilizando API Gateway
- Criar um serviço compositor isolado responsável por fazer as requisições e disponibilizar para o cliente
- Serviço delegar para outro serviço