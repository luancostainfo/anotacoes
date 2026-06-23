# 05 - Assincronia por Mensageria ou Eventos

- **Assincronia por Mensageria**: Um serviço envia uma mensagem para uma fila ou tópico, e outro serviço a consome em algum momento. Esse modelo usa sistemas de filas como **RabbitMQ** ou **Kafka**, onde o remetente e o receptor estão desacoplados e o processamento ocorre de forma independente. Isso garante que a comunicação seja confiável e que a mensagem será processada, mesmo que o serviço destinatário não esteja imediatamente disponível.
    
- **Assincronia por Eventos**: Em uma arquitetura orientada a eventos, um serviço emite um evento que representa uma mudança de estado ou ação, e outros serviços "ouvem" esse evento e reagem a ele. Não há garantias de que alguém vai escutar, mas os serviços interessados processam o evento assim que o recebem. Essa abordagem é útil para arquiteturas escaláveis, reativas e que lidam com múltiplos consumidores.

- **Assincronia por Mensageria** é como deixar um bilhete na porta de alguém: "Ei, quando você vir isso, faça tal coisa!" O bilhete vai ficar lá até a pessoa pegar e ler, mesmo se ela estiver fora ou ocupada. Quando ela tiver tempo, vai fazer o que foi pedido — sem pressa! ✉️🚪
    
- **Assincronia por Eventos** é tipo quando você acende o sinal do Batman! Você só lança o sinal no céu e espera. Se o Batman estiver disponível, ele aparece; se não, bem, ele vai chegar quando der! Os heróis (ou serviços) que estiverem atentos reagem ao evento, mas ninguém é forçado a aparecer! 🦇💡

## O que é uma mensagem?

No contexto de **comunicação assíncrona** em microserviços, uma **mensagem** é uma unidade de dados enviada de um serviço para outro, através de um sistema de mensageria. A mensagem pode conter informações como comandos, notificações ou dados de atualização. Ela geralmente inclui um payload (os dados propriamente ditos) e metadados (como timestamp, identificadores e cabeçalhos) que ajudam na entrega e no processamento. Sistemas de mensageria como RabbitMQ e Kafka garantem que a mensagem seja transmitida, armazenada e processada de forma confiável entre os serviços.

**Uma mensagem precisa de uma intenção, de comando ou evento de notificação.**

Uma **mensagem** é tipo o bilhete que você passa durante a aula para o seu amigo: "Ei, veja isso quando puder!" Ela contém o que você quer dizer (o famoso _payload_) e, às vezes, algumas informações extras como "para quem", "quando foi escrita" e "é urgente ou não". A diferença é que, em vez de um professor chato pegando o bilhete, sistemas de mensageria garantem que o bilhete sempre chegue ao destinatário certo sem ser interceptado! 😄✉️

![](img/Pasted%20image%2020240924235328.png)

## Principais Brokers

![](img/Pasted%20image%2020240924235511.png)

## Producers and Consumer / Publish and Subscribe

![](img/Pasted%20image%2020240924235719.png)

- **Producers and Consumers**: No padrão **Producer/Consumer**, o **producer** (produtor) cria e envia mensagens para uma fila ou sistema de mensageria, enquanto o **consumer** (consumidor) lê e processa essas mensagens. Eles são independentes entre si, o que significa que o producer pode continuar enviando mensagens sem saber se ou quando os consumers as processam. Esse padrão garante que a comunicação seja desacoplada, eficiente e escalável.
    
- **Publish and Subscribe**: No padrão **Publish/Subscribe** (Pub/Sub), o **publisher** (publicador) emite mensagens ou eventos que são enviados para um ou mais **subscribers** (assinantes). Os subscribers podem receber essas mensagens em tempo real, caso estejam inscritos no tópico ou canal correspondente. Essa abordagem permite que múltiplos serviços interessados em um mesmo evento o recebam e o processem de forma independente. Esse modelo é muito usado em sistemas orientados a eventos e em arquiteturas de microserviços.

- **Producers and Consumers** é como se você tivesse um chef de cozinha (producer) que vai preparando pratos e deixando-os no balcão da cozinha. Os garçons (consumers) chegam e pegam os pratos conforme a fome dos clientes. O chef não precisa saber quando ou se o prato foi servido, ele só continua cozinhando, e os garçons lidam com o resto! 🍽️👨‍🍳
    
- **Publish and Subscribe** é como uma rádio! O DJ (publisher) está tocando as músicas, e todos os ouvintes sintonizados (subscribers) recebem o som ao mesmo tempo. Quem estiver ouvindo vai curtir a música, e o DJ nem precisa saber quantas pessoas estão na escuta — ele só continua mandando as batidas! 🎧📻

![](img/Pasted%20image%2020240924235950.png)


## Qual a diferença entre um comando e um evento

![](img/Pasted%20image%2020240925000037.png)

![](img/Pasted%20image%2020240925000051.png)


![](img/Pasted%20image%2020240925000106.png)- **Comando**: Um **comando** é uma instrução direta enviada de um serviço para outro com a intenção de realizar uma ação específica. Ele representa uma **intenção imperativa**, ou seja, algo que **deve ser executado**. O comando é emitido para um destinatário específico (ou seja, é uma comunicação do tipo **one-to-one**), e o serviço receptor tem a responsabilidade de processá-lo. Exemplo: "Crie uma nova conta de usuário".

**Evento**: Um **evento** é uma notificação de que algo **já aconteceu** no sistema. Ele não exige que o serviço receptor faça algo diretamente, mas simplesmente comunica que uma ação ocorreu. Diferente do comando, o evento é publicado para múltiplos possíveis receptores (comunicação do tipo **one-to-many**), e qualquer serviço interessado no evento pode reagir a ele de acordo com suas necessidades. Exemplo: "Usuário foi criado".

**Comando**: Um comando é como quando sua mãe te manda lavar a louça: "VAI lá e lava a louça AGORA!". É uma ordem direta, que você **precisa** fazer — não tem muita opção! 🍽️

**Evento**: Já um evento é como quando você posta nas redes sociais: "Lavei a louça!". Não é uma ordem, é só um aviso de que **algo aconteceu**, e quem estiver interessado pode curtir, comentar ou simplesmente ignorar. Quem quiser, reage; quem não, segue a vida! 😄


![](img/Pasted%20image%2020240925000306.png)