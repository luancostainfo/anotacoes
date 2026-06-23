# 03 - Base de Dados Compartilhada e Base de Dados por Microservice

## 03.1 - Base de dados Compartilhada
![](img/Pasted%20image%2020240924175842.png)



**Base de Dados Compartilhada** é uma abordagem onde múltiplos microserviços utilizam o mesmo banco de dados. Isso facilita a gestão de dados e evita a duplicação, mas cria dependências entre os serviços, podendo afetar a escalabilidade e a flexibilidade do sistema.

**Base de Dados Compartilhada** é como uma geladeira comunitária em um apartamento onde todo mundo divide os alimentos — no começo é ótimo, mas logo você descobre que alguém sempre come a sua comida ou esquece de repor o que acabou! Todos os serviços estão lá, mas a dependência pode levar a uma "guerra" de geladeira!

## 03.2 - Base de dados por microserviços

**Base de Dados por Microserviço**, por outro lado, é uma prática onde cada microserviço possui seu próprio banco de dados. Isso permite maior autonomia, escalabilidade e a utilização de diferentes modelos de dados conforme a necessidade de cada serviço, mas pode aumentar a complexidade na gestão e sincronização de dados.

**Base de Dados por Microserviço** é como cada um ter sua própria geladeira no quarto — você pode guardar o que quiser, do jeito que quiser, e ninguém vai roubar seu sorvete! Cada microserviço tem sua liberdade, mas agora você precisa lembrar onde colocou cada coisa, ou pode acabar perdendo aquele pedaço de pizza na bagunça! 🍕😄

![](img/Pasted%20image%2020240924180238.png)

## 03.3 - API Composition

**API Composition** é um padrão arquitetural que agrega dados de múltiplos microserviços em uma única resposta para o cliente. Em vez de o cliente chamar vários serviços separadamente, uma camada intermediária (composite API) faz essas chamadas, combina os resultados e retorna uma resposta unificada. Isso simplifica a interação do cliente com o sistema e reduz a complexidade de comunicação entre serviços, permitindo um acesso mais eficiente e coeso aos dados.

**API Composition** é como um DJ em uma festa, misturando várias músicas em uma única batida! Em vez de cada convidado (ou microserviço) tocar sua música separadamente e deixar a festa um caos, o DJ (a camada de composição) pega o melhor de cada um, junta tudo e faz uma supermix! Assim, os convidados só precisam dançar e aproveitar, sem se preocupar em escolher entre várias faixas ao mesmo tempo! 🎶😄

![](img/Pasted%20image%2020240924180538.png)
## 03.4 - Teorema CAP ou Brewer's

O **Teorema CAP** (Consistência, Disponibilidade e Tolerância à Partição) afirma que, em um sistema distribuído, é impossível garantir simultaneamente as três propriedades:

1. **Consistência (C)**: Todos os nós do sistema veem os mesmos dados ao mesmo tempo.
2. **Disponibilidade (A)**: O sistema sempre responde às solicitações, mesmo que algumas operações falhem.
3. **Tolerância à Partição (P)**: O sistema continua a operar mesmo que haja uma falha na comunicação entre partes do sistema.

De acordo com o teorema, um sistema pode oferecer apenas duas dessas três propriedades ao mesmo tempo.

O **Teorema CAP** é como tentar fazer malabarismos com três bolas — você pode manter duas no ar, mas se tentar pegar a terceira, uma delas vai cair! Se você quer que seu sistema seja sempre **consistente** e **disponível**, pode ser que ele não tolere **partições** (ou seja, se um pedaço do sistema cair, ele vai ficar perdido). Mas se você quer que ele tolere partições e seja disponível, talvez a consistência tenha que ir embora para o café! Então, escolha sabiamente, ou prepare-se para uma bola caindo de vez em quando! 🤹‍♂️😄

![](img/Pasted%20image%2020240924180833.png)


## 3.5 - Consistência eventual e replicação de dados

**Consistência Eventual** é um modelo de consistência em sistemas distribuídos que garante que, se não houver novas atualizações, todos os nós eventualmente convergirăo para o mesmo estado. Ou seja, após um tempo, todas as réplicas de dados se tornarão consistentes, mesmo que, no momento, possam ter estados diferentes. Essa abordagem é útil em cenários onde a disponibilidade é mais crítica do que a consistência imediata.

**Replicação de Dados** é o processo de copiar e armazenar dados em múltiplos locais ou nós em um sistema distribuído. Essa prática melhora a disponibilidade e a tolerância a falhas, permitindo que os dados continuem acessíveis mesmo se um ou mais nós falharem. A replicação pode ser feita de forma síncrona (os dados são atualizados em todas as cópias ao mesmo tempo) ou assíncrona (as atualizações ocorrem em momentos diferentes).

**Consistência Eventual** é como prometer que você vai lavar a louça, mas só depois que terminar de maratonar sua série favorita. No começo, a pia pode parecer uma zona de guerra, mas eventualmente, a louça vai aparecer limpinha e brilhante! Assim, todos os nós do sistema podem estar em estados diferentes no momento, mas não se preocupe, algum dia tudo vai ficar arrumado!

**Replicação de Dados** é como ter cópias da sua receita secreta de bolo espalhadas pela casa. Se você perder uma, ainda pode correr para a geladeira ou para o armário e encontrar outra cópia! Isso garante que, mesmo que algo dê errado em um lugar, você sempre tenha outra chance de fazer seu bolo delicioso. E quem não ama um bolo? 🎂😄

![](img/Pasted%20image%2020240924181108.png)

![](img/Pasted%20image%2020240924181200.png)

## 3.6 - Transações distribuídas

**Transações Distribuídas** são operações que envolvem múltiplos recursos ou sistemas em um ambiente distribuído. Elas garantem que todas as partes de uma transação sejam concluídas com sucesso ou que nenhuma parte seja aplicada, mantendo a integridade dos dados. Para gerenciar isso, utiliza-se o protocolo **Two-Phase Commit (2PC)**, que garante que todos os participantes da transação concordem em realizar a operação antes que ela seja oficialmente confirmada. Esse processo pode ser complexo e impactar a performance devido à latência e ao risco de falhas em redes distribuídas.

**Transações Distribuídas** são como tentar organizar uma festa de aniversário com amigos que moram em diferentes cidades. Você precisa garantir que todos tragam o que prometeram, ou a festa vai ser um fracasso! Assim, antes de "cortar o bolo", você faz um grande "acordo" com todos, confirmando que cada um vai trazer sua parte. Se alguém não conseguir, você não corta o bolo e diz: "Desculpe, a festa não está completa!" Assim, mesmo que a internet esteja travando, você não quer que alguém chegue com um balão e outros com os snacks faltando! 🎉😄

![](img/Pasted%20image%2020240924181509.png)

## 3.7 - Compensação de dados

![](img/Pasted%20image%2020240924202523.png)

**Compensação de Dados** é uma técnica usada em transações distribuídas para desfazer operações anteriores quando ocorre uma falha em alguma parte do processo. Como as transações distribuídas são complexas e podem não ser totalmente revertidas de forma automática, a compensação manual ou lógica serve como uma maneira de "voltar atrás". Cada operação é acompanhada de uma operação de compensação que reverte as ações executadas até aquele ponto, garantindo a consistência dos dados sem precisar de um rollback completo.

**Compensação de Dados** é como quando você compra algo online, mas decide cancelar a compra. Só que em vez de simplesmente devolver o dinheiro, você tem que ligar para a loja, cancelar o pedido, devolver o item e esperar que eles façam o processo reverso. Cada passo tem que ser "desfeito" manualmente, como tentar desfazer um nó em um fio — dá um pouco mais de trabalho, mas no fim, tudo volta ao normal! É como pedir pizza, se arrepender e tentar convencer o entregador a levar a pizza de volta (mesmo depois de ter comido um pedaço)! 🍕😅

