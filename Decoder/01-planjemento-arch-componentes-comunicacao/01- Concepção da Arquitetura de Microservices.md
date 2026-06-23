# Concepção da Arquitetura de Microservices

![](img/Pasted%20image%2020240924142446.png)


Inicie com **arquitetura monolítica** para projetos pequenos, com equipe reduzida, baixa complexidade e menor sobrecarga de infraestrutura. Use **microserviços** quando precisar de escalabilidade independente, sistemas complexos, equipes especializadas, alta disponibilidade ou diferentes tecnologias.

Uma alternativa é começar com um **monolito modular** e migrar para microserviços conforme o sistema cresce.

![](img/Pasted%20image%2020240924143311.png)


## Arquitetura Monolítica

**Diferenças**:

- Sistema único e integrado, onde todos os componentes estão juntos.
- Deployment como uma única unidade.

**Prós**:

- Simplicidade de desenvolvimento e deploy.
- Menor sobrecarga de infraestrutura.
- Ideal para equipes pequenas e projetos em fase inicial.

**Contras**:

- Difícil de escalar partes específicas.
- Manutenção complicada à medida que cresce.
- Alterações afetam todo o sistema.

## Arquitetura de Microserviços

**Diferenças**:

- Sistema dividido em serviços independentes, cada um com uma função específica.
- Deploy e escalabilidade de forma individual.

**Prós**:

- Escalabilidade independente de componentes.
- Maior flexibilidade para usar diferentes tecnologias.
- Melhor resiliência (falha em um serviço não afeta o sistema todo).

**Contras**:

- Maior complexidade de gerenciamento e comunicação entre serviços.
- Requer mais infraestrutura (orquestração, monitoramento).
- Coordenação entre equipes pode ser mais desafiadora.

![](img/Pasted%20image%2020240924143523.png)


## Granularidade dos microserviços

A granularidade dos microserviços deve ser definida com base em:

1. **Domínio de Negócio (DDD)**: Cada microserviço representa um **bounded context** com uma responsabilidade clara.
2. **Autonomia**: Os microserviços devem ser independentes e de alta coesão, com baixa dependência entre si.
3. **Escalabilidade**: Divida os serviços para escalar independentemente.
4. **Tamanho da Equipe**: Um microserviço deve ser gerenciável por uma equipe pequena.
5. **Comunicação mínima**: Evite microserviços pequenos demais que geram muita comunicação entre si, impactando a performance.


Ao definir a granularidade dos microserviços, é importante evitar dois extremos:

1. **Nanoservices**: Serviços muito pequenos, que fazem uma única tarefa trivial e dependem demais de outros, criando complexidade excessiva com muita comunicação entre eles, o que pode prejudicar a performance e aumentar a dificuldade de manutenção.    
2. **Macroservices**: Serviços grandes demais, que acumulam muitas responsabilidades, se aproximando de um monolito, dificultando a escalabilidade independente e perdendo os benefícios de separação e autonomia dos microserviços.

O equilíbrio está em manter **serviços coesos e independentes**, sem fragmentar demais ou consolidar muito.

## Microserviços da aplicação

![](img/Pasted%20image%2020240924144121.png)


## Banco de dados compartilhado ou por serviço

![](img/Pasted%20image%2020240924144204.png)

1. **Banco de dados por microserviço**: Cada microserviço tem seu próprio banco de dados, garantindo **independência total** e permitindo que cada serviço use o modelo de dados mais adequado. Isso melhora o isolamento e a escalabilidade, mas aumenta a complexidade de gerenciamento e a necessidade de **sincronização entre dados**. 

2.  **Banco de dados compartilhado**: Vários microserviços usam o mesmo banco, facilitando o **gerenciamento de dados** e evitando duplicação. No entanto, isso cria dependências entre serviços, reduz a **autonomia** e pode prejudicar a escalabilidade e a flexibilidade.
