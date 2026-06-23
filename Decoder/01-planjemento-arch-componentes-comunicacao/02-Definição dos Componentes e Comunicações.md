# 02 - Definição dos Componentes e Comunicações

## 02.1 - Comunicação entre microserviços

### 02.1.1 - Comunicação Sincrona

![](img/Pasted%20image%2020240924144605.png)

**Comunicação síncrona:** é quando um serviço faz uma requisição a outro e **aguarda uma resposta imediata** antes de continuar o processamento. Isso cria uma dependência direta entre os serviços envolvidos, exigindo que ambos estejam disponíveis ao mesmo tempo para completar a operação.

O **API Composition Pattern** é utilizado para agregar dados de múltiplos microserviços. Em vez de cada cliente chamar vários serviços individualmente, uma camada intermediária (composite) faz essas chamadas e combina os resultados, retornando uma resposta unificada. Isso simplifica o acesso para o cliente e reduz a complexidade de comunicação direta entre microserviços.

### 02.1.2 - Comunicação Assíncrona

![](img/Pasted%20image%2020240924145042.png)
**Comunicação assíncrona** é quando um serviço faz uma requisição a outro e não precisa esperar por uma resposta imediata. Em vez disso, ele continua seu processamento enquanto a resposta pode chegar mais tarde, permitindo que os serviços operem de forma independente e aumentando a eficiência do sistema.

## 02.2 - Identificadores Distribuídos

Identificadores distribuídos são sistemas que geram identificadores únicos em um ambiente distribuído, permitindo que diferentes componentes ou microserviços criem e utilizem IDs sem conflito. Esses identificadores são essenciais para garantir a integridade e a consistência dos dados em sistemas que operam em múltiplas instâncias, evitando colisões de ID e facilitando a escalabilidade.

Identificadores distribuídos são como os nomes de usuários em uma rede social — todo mundo precisa de um único, mas ninguém quer ter o mesmo! Imagine uma festa onde todos estão tentando se apresentar ao mesmo tempo; os identificadores distribuídos garantem que ninguém acabe com o mesmo nome, evitando que você tenha que chamar alguém de "Carlos1" ou "Carlos2"! 😄

Usaremos UUID

## 02.3 - Preocupações transversais

Preocupações transversais em um contexto de microserviços referem-se a aspectos que afetam vários serviços e não pertencem a um único domínio de negócio. Exemplos incluem segurança, monitoramento, logging, gestão de configurações e tratamento de erros. É crucial gerenciar essas preocupações de forma consistente para garantir a integridade, a eficiência e a manutenção do sistema como um todo.

Preocupações transversais em microserviços são como a lavanderia em uma casa cheia de pessoas: ninguém quer fazer, mas todo mundo precisa que seja feito! São aquelas coisas que todo mundo ignora, como segurança e monitoramento, até que algo dê errado. No final, você percebe que é melhor lidar com isso antes que a casa (ou o sistema) vire um caos! 😄

## 02.4 - API Gateway

![](img/Pasted%20image%2020240924150238.png)

Um API Gateway é um padrão arquitetural que atua como um ponto de entrada único para interações com microserviços. Ele gerencia as solicitações dos clientes, roteando-as para os serviços apropriados, além de fornecer funcionalidades como autenticação, monitoramento, balanceamento de carga e transformação de dados. Isso simplifica a comunicação, reduz a complexidade do cliente e melhora a segurança do sistema.

**API Gateway** é usado para gerenciar comunicações externas, atuando como o ponto de entrada único para clientes externos que fazem requisições aos microserviços. Ele lida com roteamento, autenticação, e outras funcionalidades para facilitar a interação do cliente.

**Service Discovery** é responsável por facilitar a comunicação interna entre microserviços. Ele permite que os serviços descubram e se conectem uns aos outros dinamicamente, sem a necessidade de conhecer previamente os endereços ou localizações dos outros serviços.

Um API Gateway é como um porteiro em um prédio cheio de apartamentos — ele é o responsável por receber os visitantes e encaminhá-los para o apartamento certo. Se alguém tenta entrar sem convite, ele diz: "Desculpe, você não pode passar!" Isso garante que só quem deve entrar tenha acesso, evitando que o lugar vire uma balbúrdia. Afinal, ninguém quer confundir o vizinho do lado com um desconhecido, certo? 😄

## 02.5 - Service Discovery

**Service Discovery** é responsável por facilitar a comunicação interna entre microserviços. Ele permite que os serviços descubram e se conectem uns aos outros dinamicamente, sem a necessidade de conhecer previamente os endereços ou localizações dos outros serviços.

**Service Discovery** é um padrão arquitetural que permite que microserviços encontrem e se comuniquem uns com os outros de maneira dinâmica em um ambiente distribuído. Ele elimina a necessidade de configurações estáticas, permitindo que os serviços registrem suas localizações (endpoints) em um repositório central ou utilizem um protocolo de descoberta. Isso é fundamental para a escalabilidade e flexibilidade, especialmente em sistemas que estão em constante evolução e podem ter instâncias de serviços sendo criadas ou destruídas frequentemente.

**Service Discovery** é como ter um mapa do tesouro em uma ilha cheia de piratas! Imagine que cada microserviço é um pirata escondido em algum lugar, e o serviço de descoberta é o mapa que diz onde cada um está. Assim, quando um pirata (microserviço) quer encontrar outro, ele não precisa adivinhar onde o colega está — ele apenas consulta o mapa e vai direto para o local! Isso evita que os piratas fiquem correndo em círculos procurando uns pelos outros e garante que a caça ao tesouro seja muito mais eficiente! 🏴‍☠️😄

**API Gateway** é usado para gerenciar comunicações externas, atuando como o ponto de entrada único para clientes externos que fazem requisições aos microserviços. Ele lida com roteamento, autenticação, e outras funcionalidades para facilitar a interação do cliente.

**Service Discovery** é responsável por facilitar a comunicação interna entre microserviços. Ele permite que os serviços descubram e se conectem uns aos outros dinamicamente, sem a necessidade de conhecer previamente os endereços ou localizações dos outros serviços.

![](img/Pasted%20image%2020240924174450.png)



## 2.6 - Servidor de configuração global

Um **Servidor de Configuração Global** é uma solução que centraliza e gerencia as configurações de todos os microserviços em um sistema distribuído. Ele permite que os serviços acessem suas configurações de forma dinâmica, facilitando a manutenção e a atualização sem a necessidade de modificar e redeployar cada microserviço individualmente. Isso é especialmente útil em ambientes com múltiplas instâncias de serviços, garantindo consistência e reduzindo a complexidade na gestão de configurações.


Um **Servidor de Configuração Global** é como um armário de remédios na casa de alguém — tudo que você precisa saber sobre como tratar os problemas (ou configurações) está guardado em um só lugar! Quando um microserviço sente que está "doente" (precisa de uma configuração nova), ele não precisa correr pela casa toda procurando a receita — ele simplesmente vai ao armário e pega o que precisa. Assim, todo mundo sabe que a receita é a mesma e não há chance de alguém acabar tomando xarope para tosse quando na verdade precisava de analgésico! 😄🩺

![](img/Pasted%20image%2020240924174802.png)



## 2.7 - Circuit Breaker

Um **Circuit Breaker** é um padrão de design que protege um sistema distribuído de falhas em cascata. Ele atua monitorando as chamadas a um serviço e, se muitas falhas forem detectadas em um curto período, o circuito se "abre", interrompendo temporariamente as solicitações para esse serviço. Isso permite que o sistema se recupere e evita que os problemas em um serviço afetem outros serviços. O Circuit Breaker também pode implementar um mecanismo de fallback, fornecendo uma resposta alternativa quando o serviço não está disponível.

Um **Circuit Breaker** é como um guarda de trânsito em um engarrafamento: se ele vê que todo mundo está batendo em um carro (ou seja, um serviço está falhando), ele simplesmente para os carros e diz: "Ei, parem de tentar passar por aqui! Vamos dar um tempo e deixar as coisas se acalmarem!" Assim, em vez de todo mundo ficar preso no trânsito, o Circuit Breaker faz uma pausa, permitindo que o sistema respire e não fique todo bagunçado. Afinal, ninguém quer ver um desfile de acidentes, né? 🚦😄

![](img/Pasted%20image%2020240924174908.png)

## 2.8 - Observabilidade

**Observabilidade** é a capacidade de entender o estado interno de um sistema distribuído com base em suas saídas externas. Isso envolve o uso de métricas, logs e rastreamento para monitorar o desempenho, a saúde e o comportamento dos microserviços. A observabilidade permite identificar problemas, diagnosticar falhas e otimizar a performance do sistema, facilitando a manutenção e a operação em ambientes complexos.

**Observabilidade** é como ter um detector de mentiras em uma festa — você consegue ver o que realmente está acontecendo! Imagine que cada microserviço é um convidado e a observabilidade é o superpoder que permite saber se alguém está escondendo algo. Com logs, métricas e rastreamento, você consegue descobrir quem está dançando bem, quem está só observando, e quem está causando confusão! Assim, você pode manter a festa animada e evitar que alguém acabe tropeçando na própria dança! 🎉😄

![](img/Pasted%20image%2020240924175233.png)



## 2.9 - Segurança

![](img/Pasted%20image%2020240924175424.png)