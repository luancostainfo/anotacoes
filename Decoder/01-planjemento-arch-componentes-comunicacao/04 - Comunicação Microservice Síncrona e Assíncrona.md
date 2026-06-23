# 04 - Comunicação Microservice: Síncrona e Assíncrona

![](img/Pasted%20image%2020240924203645.png)


Na **comunicação entre microserviços**, há duas formas principais de interação:

- **Síncrona (One to One)**: Um serviço faz uma solicitação a outro e espera uma resposta imediata antes de continuar o processamento. Um exemplo comum é o uso de **REST APIs** para essas interações. Essa abordagem pode causar dependências, pois o serviço chamador depende da resposta do outro serviço para prosseguir.
    
- **Assíncrona (One to One)**: O serviço faz uma solicitação e continua seu processamento sem esperar pela resposta imediata. Um exemplo comum é o uso de **mensagens via filas** (como RabbitMQ ou Kafka), onde o serviço receptor processa a mensagem em seu tempo e responde quando puder, sem interromper o fluxo do chamador.
    
- **Assíncrona (One to Many)**: Um serviço envia uma mensagem ou evento que é consumido por múltiplos outros serviços. Isso é comum em arquiteturas de **event-driven** (orientadas a eventos), onde um serviço emite eventos e vários serviços interessados recebem e processam esses eventos de forma independente.

------

- **Síncrona (One to One)** é como ligar para alguém e ficar no telefone esperando a resposta, tipo: "Ei, me diz logo o que eu preciso saber!" Só que, enquanto a pessoa não responde, você não faz mais nada. Se ela estiver ocupada, você fica lá... esperando. 😴
    
- **Assíncrona (One to One)** é como mandar uma mensagem no WhatsApp e continuar a vida enquanto espera a resposta. Se a pessoa te responder, ótimo! Mas, se não, você já seguiu em frente com outras coisas. 📱🚶‍♂️
    
- **Assíncrona (One to Many)** é tipo postar algo no grupo da família. Você manda a mensagem e, de repente, todo mundo começa a responder do jeito deles: "Oi, filho!", "Bom dia!", "Olha essa figurinha!". Todo mundo interage com a mesma mensagem, mas cada um no seu tempo! 😂

### Síncrona - One to One

![](img/Pasted%20image%2020240924203442.png)

Alto acoplamento entre serviços.
Se CourseService estiver fora do ar o AuthService deixa de funcionar.
É um processo bloqueante.

## Assíncrono - One to one

![](img/Pasted%20image%2020240924203918.png)
Faz a requisição e registra numa fila.
Não é bloqueante.

## One way notification

Apenas envia a mensagem, não espera um retorno.

![](img/Pasted%20image%2020240924204209.png)

## Publish/subscribe via Message

![](img/Pasted%20image%2020240924204253.png)
## Publish / Async Responses

![](img/Pasted%20image%2020240924204340.png)



## Qual estilo usar?

Depende. Tudo tem que ser analisado. É comum uma aplicação utilizar vários tipos de interação.

## Resumo


| **Estilo de Interação** | **Descrição**                                                                 | **Vantagens**                                                                                          | **Desvantagens**                                                                                      | **Exemplo Comum**                                       |
|-------------------------|-------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **Sincrono**             | Um serviço faz uma requisição e aguarda uma resposta imediatamente.            | Simplicidade na implementação e lógica direta de chamada e resposta.                                    | Dependência imediata da disponibilidade dos serviços chamados; pode gerar latência.                    | Requisição HTTP/REST entre dois serviços.               |
| **Assíncrono**           | Um serviço faz uma requisição e não espera pela resposta, continuando sua execução. | Melhor desempenho e desacoplamento, pois o serviço chamador não precisa esperar a resposta imediata.    | Complexidade na gestão de eventos e consistência eventual; possíveis desafios de depuração.             | Fila de mensagens (RabbitMQ, Kafka) ou eventos.         |
| **One to One**           | Um serviço chama outro diretamente, estabelecendo uma comunicação 1:1.         | Menor sobrecarga na comunicação e simples de implementar.                                               | Alta dependência entre serviços; escala limitada à capacidade do serviço receptor.                      | Comunicação REST ou gRPC entre dois serviços.           |
| **One to Many**          | Um serviço comunica com vários serviços simultaneamente, disparando várias requisições. | Bom para notificações ou broadcast de eventos.                                                          | Pode resultar em alta sobrecarga e maior complexidade para lidar com respostas múltiplas e paralelas.   | Publicação de eventos (Kafka, WebSocket) ou fan-out.    |
