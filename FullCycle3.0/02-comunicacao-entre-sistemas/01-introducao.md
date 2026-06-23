## Tópico 01: Introdução à Comunicação entre Sistemas

### 1. Explicação Geral

Quando projetamos a comunicação entre sistemas, precisamos decidir como os módulos se conversam.

#### Categorias principais:

- **Síncrona**: o remetente espera a resposta (ex: REST, gRPC).
    
- **Assíncrona**: o remetente continua sem esperar, e a resposta pode vir depois (ex: mensageria).
    

#### Protocolos e Estilos

|Protocolo / Estilo|Tipo|Quando usar|Exemplos|
|---|---|---|---|
|REST (HTTP/JSON)|Síncrona|APIs públicas, simplicidade|APIs web|
|gRPC|Síncrona|Alta performance, comunicação interna|Microsserviços internos|
|GraphQL|Síncrona|Front-end precisa de controle granular|APIs mobile/web|
|Mensageria (Kafka, RabbitMQ)|Assíncrona|Processos desacoplados, tolerância a falhas|Processamento de eventos|
|WebSockets / SSE|Semi-assíncrona|Comunicação em tempo real|Chats, dashboards|

### 2. Analogia

Imagine um restaurante:

- **REST/gRPC**: cliente chama o garçom e espera o prato.
    
- **Mensageria**: cliente deixa um pedido na cozinha, alguém entrega depois.
    
- **GraphQL**: cliente monta seu próprio prato no balcão.
    

### 3. Exemplos práticos

**Exemplo 1: REST**  
Serviço de "contas" chama o serviço de "clientes" via REST. Se "clientes" estiver lento, "contas" também trava.

**Exemplo 2: Mensageria com RabbitMQ**  
Usuário solicita relatório → sistema envia para fila → worker processa → e-mail é enviado.

### 4. Vantagens e Desvantagens

|Comunicação|Vantagens|Desvantagens|
|---|---|---|
|Síncrona|Simples, direta|Acoplamento forte, falhas propagam|
|Assíncrona|Desacoplamento, tolerância a falhas|Complexidade, consistência eventual|
|REST|Legível, popular, cacheável|Verboso, não tão performático|
|gRPC|Eficiente, performático|Curva de aprendizado, suporte limitado|
|GraphQL|Flexível, otimiza dados|Overhead no back-end, performance|
|Mensageria|Resiliente, desacoplado|Complexidade de entrega e ordem|

### 5. Armadilhas Comuns

- Overengineering (ex: usar Kafka sem necessidade)
    
- Esquecer timeouts em chamadas síncronas
    
- Falta de idempotência
    
- Usar REST para alto volume entre microsserviços
    

### 6. Boas Práticas

- REST/gRPC para comunicação leve entre serviços
    
- Mensageria para tarefas demoradas
    
- Implementar idempotência em handlers
    
- Usar circuit breaker e timeout em chamadas síncronas
    
- Contratos bem definidos e versionados
    

### 7. Perguntas para reflexão (com respostas)

1. **Por que microsserviços exigem uma abordagem diferente de comunicação?**
    
    - Porque são distribuídos, autônomos e independentes, precisando lidar com latência de rede, falhas parciais, e desacoplamento. Isso exige estratégias específicas como mensagens assíncronas e rastreamento distribuído.
        
2. **Quando vale a pena usar eventos ao invés de chamadas HTTP?**
    
    - Quando a resposta não precisa ser imediata, ou quando queremos desacoplar serviços e aumentar a resiliência. Ex: envio de e-mail, atualizações de estoque, notificações.
        
3. **Como lidar com falhas em comunicação assíncrona?**
    
    - Com estratégias como retry, backoff exponencial, DLQs (Dead Letter Queues), persistência de eventos, e monitoramento.
        
4. **O que é consistência eventual e como ela impacta o usuário final?**
    
    - É o modelo onde os dados se tornam consistentes com o tempo. Pode gerar atrasos ou divergência temporária, mas permite escalabilidade e resiliência. Devemos projetar o sistema para que o impacto no usuário seja mínimo.
        
5. **Que trade-offs existem entre rastreabilidade e desempenho?**
    
    - Mais rastreabilidade (logs, trace IDs) gera maior observabilidade, mas pode impactar a performance. O ideal é balancear isso com amostragem e ferramentas como OpenTelemetry ou Zipkin.
        

## Tópico 02: Comunicação Síncrona e Assíncrona em Microsserviços e Monólitos

### 1. Explicação Geral

Em microsserviços, o padrão de comunicação define a performance, escalabilidade e resiliência do sistema. Já em monólitos, as chamadas geralmente são locais (em memória), o que reduz a latência e falhas de rede.

- **Monólito**: chamadas de método locais, geralmente síncronas.
    
- **Microsserviços**: comunicação distribuída, frequentemente envolve rede e múltiplos protocolos.
    

#### Comunicação Síncrona

- Fácil de entender e rastrear (ex: REST/gRPC).
    
- Mais suscetível a falhas em cadeia.
    
- Ideal quando há forte dependência entre os dados.
    

#### Comunicação Assíncrona

- Tolerante a falhas (ex: RabbitMQ, Kafka).
    
- Melhora a escalabilidade.
    
- Exige tratamento de consistência eventual.
    

### 2. Analogia

**Síncrono:** Você liga para alguém e só continua a conversa após a pessoa responder.  
**Assíncrono:** Você manda um WhatsApp e continua o que estava fazendo. A resposta virá quando possível.

### 3. Exemplos práticos

**Microsserviços com Kafka:**

- Sistema de pagamento envia evento de "pagamento realizado" → serviço de envio de e-mail escuta esse evento e dispara e-mail de confirmação.
    

**Monólito:**

- Método `criarPedido()` chama diretamente `atualizarEstoque()` dentro do mesmo processo.
    

### 4. Consistência Eventual

- Nos sistemas distribuídos, nem todos os serviços precisam estar sincronizados o tempo todo.
    
- Um serviço pode operar com dados desatualizados temporariamente.
    

Exemplo:

- Serviço A atualiza dados do cliente e emite um evento.
    
- Serviço B processa esse evento segundos depois.
    

### 5. Vantagens e Desvantagens em Microsserviços

|Tipo|Vantagens|Desvantagens|
|---|---|---|
|Síncrona|Simples, fácil de rastrear|Frágil, dependente do tempo de resposta|
|Assíncrona|Escalável, resiliente, desacoplada|Difícil de rastrear, requer consistência eventual|

### 6. Boas Práticas

- Usar eventos para comunicação entre microsserviços que não precisam de resposta imediata.
    
- Evitar chamadas síncronas em cascata.
    
- Adotar ferramentas de rastreamento distribuído (ex: Zipkin, OpenTelemetry).
    
- Garantir entrega com retry e DLQ em mensageria.
    

### 7. Perguntas para reflexão

1. Por que microsserviços exigem uma abordagem diferente de comunicação?
    
2. Quando vale a pena usar eventos ao invés de chamadas HTTP?
    
3. Como lidar com falhas em comunicação assíncrona?
    
4. O que é consistência eventual e como ela impacta o usuário final?
    
5. Que trade-offs existem entre rastreabilidade e desempenho?