
# **Resumo Melhorado — RabbitMQ**

## **O que é um Broker?**

Um _broker_ é um intermediário responsável por receber mensagens de um produtor (publisher) e entregá-las a um consumidor (consumer).  
Assim como um _home broker_ nos EUA atua como intermediário entre comprador e vendedor, o **RabbitMQ** realiza o meio de campo entre quem **publica** e quem **consome** mensagens.

# **RabbitMQ — Visão Geral**

- É um _message broker_ amplamente utilizado no mercado.
- Implementa vários protocolos de mensageria: **AMQP (principal)**, MQTT, STOMP e HTTP.
- Baseado em **TCP**, garantindo comunicação rápida e confiável.
- Desenvolvido em **Erlang**, linguagem usada em sistemas de alta concorrência e tolerância a falhas.
- Promove **desacoplamento** entre serviços, garantindo resiliência e escalabilidade.
- Apesar de rápido, **por padrão as mensagens não ficam “todas” apenas em memória** — isso depende de configurações como persistência, durable, etc.
# **Como funciona “por baixo dos panos”?**

### **Conexão TCP**

A primeira conexão via TCP envolve _handshaking_, tornando-a relativamente lenta.  
Para evitar esse custo repetidamente, apenas **uma conexão TCP persistente** é mantida.

### **Channels**

- Dentro de uma única conexão, o RabbitMQ cria **channels**, que funcionam como _subconexões mais leves_.
- Channels evitam abrir várias conexões TCP, pois cada conexão é “cara”.
- Cada channel é tratada individualmente no servidor, permitindo:
    - Multiplexação
    - Concorrência
    - Isolamento entre operações de mensageria
![](Pasted%20image%2020251121203528.png)

# **Funcionamento Básico**

## **Publisher**

Quem **publica** a mensagem. Ele envia a mensagem para uma **Exchange**, nunca diretamente para uma fila.
## **Exchange**

Recebe as mensagens do publisher e decide **para qual fila (ou filas)** enviá-las, usando regras de roteamento.
## **Queue**

Local onde as mensagens ficam armazenadas **até serem consumidas**.  
É FIFO (_First In, First Out_) por padrão.
## **Consumer**

Quem **lê** as mensagens da fila.  
Pode haver múltiplos consumidores por fila, dependendo da estratégia (ex.: competing consumers).
![](Pasted%20image%2020251121203734.png)
# **Tipos de Exchange**

## **1. Direct Exchange**

Envia mensagens para filas **com a routing key exata** configurada no _binding_.
### **Como funciona (teórico):**

- O publisher envia uma mensagem com uma **routing key**.
- A exchange procura as filas que estão “bindadas” com essa mesma routing key.
- Apenas essas filas recebem a mensagem.

### **Exemplo prático (conceitual):**

- Fila: `fila.pedidos.criados`
- Routing key: `pedido.criado`
- Apenas a fila que tem binding com `pedido.criado` receberá a mensagem.
![](Pasted%20image%2020251121204417.png)

---

## **2. Fanout Exchange**

Distribui cada mensagem para **todas as filas** conectadas a ela.
### **Como funciona (teórico):**

- Não utiliza routing key.
- Todo mundo que está conectado recebe a mesma mensagem.
### **Exemplo prático:**

- Enviar notificação de sistema para diversos módulos:
    - fila.email
    - fila.push
    - fila.sms  
        Cada uma receberá a mesma mensagem.
![](Pasted%20image%2020251121204530.png)
## **3. Topic Exchange**

Permite roteamento baseado em **padrões** definidos com `*` (uma palavra) e `#` (múltiplas palavras).
### **Como funciona (teórico):**

- As filas se conectam utilizando _patterns_, como:
    - `pedido.*`
    - `pedido.#`
    - `*.criado`
### **Exemplo prático:**

- Routing key enviada: `pedido.criado`  
    Filas que recebem:
- `pedido.*`
- `#.criado`
- `pedido.#`
![](Pasted%20image%2020251121204736.png)
## **4. Headers Exchange**

Roteamento baseado em **headers** em vez de routing keys.  
Menos usado na prática.

# **Queues — Propriedades Importantes**

### **Durable**

Define se a fila sobrevive a um restart do RabbitMQ.
### **Auto-delete**

Fila é deletada automaticamente quando **todos os consumidores** se desconectam.
### **Expiry**

Tempo máximo sem uso (mensagens ou consumidores) antes de ser removida.
### **Message TTL**

Tempo de vida da **mensagem** dentro da fila.
### **Overflow**

Define o que acontece quando a fila está cheia:

- **drop-head** → descarta a mensagem mais antiga
- **reject-publish** → rejeita novas mensagens
### **Exclusive**

Somente o channel que criou pode usá-la.

### **Max Length / Max Bytes**

Limita quantidade ou tamanho total de mensagens.

---
# **Dead Letter Queues (DLQ)**

Usada para mensagens que:

- foram rejeitadas,
- estouraram TTL,
- falharam várias tentativas,
- não puderam ser roteadas.
Essas mensagens vão para uma **dead letter exchange**, que redireciona para uma **dead letter queue**.  
Depois podem ser auditadas ou reprocessadas.

---

# **Lazy Queues**

### **O que são?**

Filas que mantêm mensagens **em disco**, não em memória.

### **Por que usar?**

- Útil quando há **milhões** de mensagens na fila.
- Quando se deseja reduzir uso de memória RAM.
- Quando se sabe que as mensagens não serão consumidas rapidamente.

### **Custo:**

- Maior demanda de I/O.
- Menor desempenho comparado às filas padrão.

# **1️⃣ Resumo Curto — RabbitMQ (Revisão Rápida)**

- **RabbitMQ**: message broker que faz o meio de campo entre publishers e consumers.
- **Protocolos**: AMQP (principal), MQTT, STOMP, HTTP.
- **Baseado em TCP** e escrito em **Erlang** → alta performance e resiliência.
- **Desacoplamento entre serviços**: mensagens assíncronas, escalabilidade.
    
- **Conexão**:
    - 1 conexão TCP aberta (cara).
    - Vários **channels** dentro dela (subconexões leves).
- **Funcionamento**: publisher → exchange → queue → consumer.
    
- **Tipos de Exchanges**:
    - **Direct**: roteamento exato pela routing key.
    - **Fanout**: broadcast para todas as filas.
    - **Topic**: roteamento por padrões (`*` e `#`).
    - **Headers**: baseado em headers.
        
- **Queues**: durable, auto-delete, expiry, TTL, overflow, exclusive, max length/bytes.
- **DLQ**: fila para mensagens rejeitadas, expiradas ou que não puderam ser entregues.
- **Lazy Queues**: guardam mensagens no disco para reduzir uso de RAM; úteis para filas muito grandes.
RabbitMQ
│
├── O que é?
│   ├─ Message broker
│   ├─ Intermediário entre publisher e consumer
│   └─ Baseado em AMQP (principal)
│
├── Características
│   ├─ Protocolos: AMQP, MQTT, STOMP, HTTP
│   ├─ TCP + Erlang
│   ├─ Desacoplado
│   ├─ Tolerante a falhas
│   └─ Escalável
│
├── Arquitetura
│   ├─ Conexão TCP (handshake)
│   ├─ Channels (subconexões leves)
│   ├─ Publisher
│   ├─ Exchange
│   ├─── Direct
│   ├─── Fanout
│   ├─── Topic
│   ├─── Headers
│   ├─ Queue
│   └─ Consumer
│
├── Propriedades da Queue
│   ├─ Durable
│   ├─ Auto-delete
│   ├─ Message TTL
│   ├─ Queue Expiry
│   ├─ Overflow
│   │   ├─ drop-head
│   │   └─ reject-publish
│   ├─ Exclusive
│   └─ Max length/bytes
│
├── DLQ
│   ├─ Mensagens rejeitadas
│   ├─ TTL expirado
│   ├─ Erro de roteamento
│   └─ Análise posterior
│
└── Lazy Queue
    ├─ Armazena mensagens em disco
    ├─ Reduz uso de RAM
    └─ Usa mais I/O
# **3️⃣ Resumo Focado em Entrevistas (curto e direto)**

### **❓ O que é RabbitMQ?**

RabbitMQ é um _message broker_ que recebe mensagens de produtores e as entrega a consumidores utilizando protocolos como AMQP. Ele permite comunicação assíncrona e desacoplada entre serviços.

---

### **❓ Por que usar RabbitMQ?**

- Desacoplamento entre microsserviços.
- Retry, filas, DLQ, garantia de entrega.
- Escalabilidade e resiliência.
- Protocolos diversos e suporte maduro do mercado.
### **❓ Qual a diferença entre conexão e channel?**

- **Conexão**: conexão TCP pesada; handshake lento.
- **Channel**: subcanal dentro da conexão. Leve, rápida e ideal para paralelismo.

### **❓ O que é uma Exchange?**

Componente que recebe a mensagem do publisher e decide para qual fila encaminhá-la.

### **Tipos de Exchange**

- **Direct**: roteamento exato pela routing key.
- **Fanout**: broadcast para todas as filas.
- **Topic**: padrões (`*` e `#`).
- **Headers**: baseado em headers.

### **❓ O que é DLQ?**

Fila especial que recebe mensagens rejeitadas, expiradas ou não entregues. Útil para auditoria ou reprocessamento.

### **❓ O que são Lazy Queues?**

Filas que mantêm mensagens no **disco**, não na memória RAM. Usadas quando há milhões de mensagens ou quando se deseja reduzir uso de memória.

### **❓ Como garantir persistência no RabbitMQ?**

- Exchange deve ser **durable**.
- Queue deve ser **durable**.
- Mensagem deve ser **persistent** (`deliveryMode=2`).  
    Todos os três precisam estar configurados.
### **❓ RabbitMQ vs Kafka (se perguntarem)**

- **RabbitMQ:** mensagens para processamento, foco em entrega, filas, DLQ, workflows.
- **Kafka:** streaming e eventos, altíssimo throughput, retenção no log.

Resposta curta: _Kafka escala mais e guarda eventos; RabbitMQ é melhor para filas de trabalho e orquestração._