Quando falamos de **microserviços** e **orquestração/coreografia**, um dos riscos mais comuns ao crescer a arquitetura é cair no chamado **“Death Star Architecture”** 🕸️ — ou **arquitetura estrela da morte**.

👉 Em resumo: é quando **cada microserviço fala diretamente com muitos outros**.  
O resultado: um **emaranhado de dependências** difícil de escalar, entender e manter.

![https://media.licdn.com/dms/image/v2/C5612AQFjrAXsGrJtOg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1558433564515?e=1762992000&t=hTJN322obFoMTmaO5cz-efiyhFmx3aSlTQUigljimm0&v=beta](https://media.licdn.com/dms/image/v2/C5612AQFjrAXsGrJtOg/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1558433564515?e=1762992000&t=hTJN322obFoMTmaO5cz-efiyhFmx3aSlTQUigljimm0&v=beta)

![https://media.licdn.com/dms/image/v2/C4D12AQHtx92xVN6URg/article-cover_image-shrink_600_2000/article-cover_image-shrink_600_2000/0/1558446292091?e=2147483647&t=mMfmdvvLAmpLQ-xmARu2TGCJGFgwRWqBrfzcUnGvteg&v=beta](https://media.licdn.com/dms/image/v2/C4D12AQHtx92xVN6URg/article-cover_image-shrink_600_2000/article-cover_image-shrink_600_2000/0/1558446292091?e=2147483647&t=mMfmdvvLAmpLQ-xmARu2TGCJGFgwRWqBrfzcUnGvteg&v=beta)

![https://miro.medium.com/v2/resize%3Afit%3A1200/1%2Av4gvHyzHZo2-5aeA9xdJiA.jpeg](https://miro.medium.com/v2/resize%3Afit%3A1200/1%2Av4gvHyzHZo2-5aeA9xdJiA.jpeg)

5

---

## 💀 O que é o “Death Star Architecture”

Em arquiteturas ingênuas de microserviços:

- Cada serviço precisa de dados ou funcionalidades de vários outros;
    
- Cada um expõe uma API REST e consome várias outras;
    
- Com o tempo, as dependências se multiplicam exponencialmente;
    
- O sistema se torna **frágil**, **difícil de evoluir**, e **com forte acoplamento acidental**.
    

📌 Problemas comuns:

- ❌ Latência alta (muitas chamadas em cascata);
    
- ❌ Falhas em cadeia;
    
- ❌ Dificuldade em versionar APIs;
    
- ❌ Segurança e controle complexos;
    
- ❌ Dificuldade de observabilidade.
    

---

## 🧭 Estratégias de API para evitar o “Death Star”

### 1. 🧱 **API Gateway bem definido**

Em vez de permitir que qualquer serviço fale com qualquer outro diretamente, **centralize o acesso externo** (e parte do roteamento interno) em um **gateway**.

👉 Benefícios:

- Ponto único para autenticação/autorização;
    
- Agregação de chamadas;
    
- Rate limiting, caching, roteamento e logging;
    
- Simplifica o consumo para clientes externos.
    

📌 Ferramentas comuns:

- Spring Cloud Gateway
    
- Kong
    
- NGINX
    
- Amazon API Gateway
    

---

### 2. 🪄 **BFF (Backend for Frontend)**

Crie **camadas intermediárias** específicas para cada tipo de cliente (web, mobile, etc.).  
O BFF consome vários microserviços e **expõe uma API simplificada** para o cliente final.

👉 Benefícios:

- Evita que o front precise orquestrar múltiplas chamadas;
    
- Permite personalizar respostas por tipo de cliente;
    
- Reduz o acoplamento entre o front-end e os microserviços internos.
    

📌 Exemplo:

- Web → BFF Web → microserviços internos
    
- Mobile → BFF Mobile → microserviços internos
    

---

### 3. 🪐 **API Composition / Aggregation**

Para evitar que um serviço A tenha que chamar B, C e D, você pode criar **serviços de composição**, responsáveis por **orquestrar** essas chamadas e **expor uma resposta única**.

👉 Benefícios:

- Menos chamadas ponto a ponto;
    
- Menos latência;
    
- Melhor governança do fluxo de dados.
    

📌 Exemplo:

- Serviço de Relatórios consome dados de 3 outros serviços, mas o cliente chama apenas **um endpoint**.
    

---

### 4. 📨 **Event-Driven (Coreografia)**

Quando possível, substitua chamadas síncronas (REST → REST) por **eventos assíncronos**.  
Em vez de “perguntar” a outro serviço, um serviço pode **ouvir eventos** e **reagir**.

👉 Benefícios:

- Reduz dependências diretas;
    
- Tolerância a falhas melhora;
    
- Fluxos desacoplados.
    

📌 Ferramentas comuns:

- Apache Kafka
    
- RabbitMQ
    
- Amazon SNS / Amazon SQS
    

---

### 5. 🧭 **Domain-driven design (DDD) bem aplicado**

Um dos maiores erros que levam ao Death Star é **dividir os serviços errado**.  
Se os **bounded contexts** forem mal definidos, tudo dependerá de tudo.

👉 Estratégias:

- Identifique **contextos bem isolados** e **responsabilidades claras**;
    
- Defina **contratos estáveis** entre domínios;
    
- Evite criar microserviços artificiais para coisas que deveriam estar juntas.
    

📌 Exemplo:

- Em vez de “Serviço de Cliente”, “Serviço de Endereço” e “Serviço de Telefone” separados, pode haver **um único serviço de Cadastro**, reduzindo dependências.
    

---

### 6. 🧠 **Caching inteligente e replicação de dados**

Muitos serviços chamam outros apenas para **buscar dados básicos**.  
Soluções:

- Cache local ou distribuído;
    
- Replicar dados **eventualmente consistentes** (CQRS / Event Sourcing);
    
- Evitar round-trips desnecessárias.
    

👉 Benefícios:

- Menos tráfego entre serviços;
    
- Melhor performance;
    
- Menos dependências síncronas.
    

---

### 7. 🚨 **Circuit Breakers, Timeouts e Observabilidade**

Mesmo com boas estratégias, algumas chamadas entre serviços serão inevitáveis.  
Nesse caso, é essencial:

- Definir **timeouts curtos** para evitar bloqueios;
    
- Usar **circuit breakers** para prevenir falhas em cascata;
    
- Ter **trace distribuído** para entender os fluxos.
    

📌 Ferramentas:

- Resilience4j
    
- OpenTelemetry
    
- Jaeger / Zipkin
    

---

## 🚀 Resumo das principais estratégias para evitar o Death Star:

|Estratégia|Objetivo principal|Benefício chave|
|---|---|---|
|API Gateway|Centralizar entrada externa|Menos exposição direta entre serviços|
|BFF|Simplificar APIs para clientes|Menos acoplamento front-back|
|API Composition|Reduzir chamadas ponto a ponto|Melhor performance e governança|
|Event-driven|Desacoplar fluxos|Tolerância a falhas e escalabilidade|
|DDD|Isolar domínios|Arquitetura mais limpa|
|Caching|Minimizar dependências síncronas|Melhor tempo de resposta|
|Circuit breakers + observabilidade|Controlar falhas|Evitar falhas em cascata|

---

👉 **Conclusão:**  
Evitar o _Death Star_ não significa “ter menos microserviços”, e sim **desenhar melhor as fronteiras e os canais de comunicação entre eles**.  
Uma arquitetura bem pensada costuma usar **mais de uma estratégia combinada** — por exemplo: _API Gateway + BFF + eventos assíncronos + caching_.