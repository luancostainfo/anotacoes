
## Introducao

Em algum sistema todo sistema vai falhar.
Fato é que precisamos ter planos para mitigar essas falhas.

## O que é resiliência?

Resiliencia é um conjunto de estratégias adotadas *intencionalmente* para a **adaptação** de um sistema quando uma falha ocorre.

Ter estratégias de resiliência nos possibilita minimizar os riscos de perda de dados e transformações importantes para o negócio.

## Quais as estratégias?

### Proteger e ser protegido

Um sistema em uma arquitetura distribuída precisa adaotar mecanismos de autopreservação para garantir ao máximo sua operação com qualidade.

Analogia com a cerveja: Sempre o mesmo gosto ruim(padrão) ou com gosto diferente porém agradável 

Um sistema não pode ser "egoísta" ao ponto de realizar mais requisições em um sistema que está falhando.

Um sistema lento no ar muitas vezes é pior do que um sistema fora do ar. (efeito dominó)


## Health Check

Sem sinais vitais, não é possível saber a saúde de um sistema.

Um sistema que não está saudável possui uma chance de se recuperar caso o tráfego pare de ser direcionado a ele temporariamente.

Helth Check de qualidade: Verifique tanto a aplicação quanto as dependências.

HC Passivo: Quando alguém acessa
HC Ativo: A todo momento

## Rate Limiting


Protege o sistema baseado no que ele foi projetado para suportar.

Limite a quantidade de requisições que o sistema pode receber.

Preferência programada por tipo de client.


## Circuit Breaker

Protege o sistema fazendo com que as requisições feitas para ele sejam negadas. Ex: 500

Circuito fechado = Requisições chegam normalmente

Circuito aberto = Requisições não chegam ao sistema. Erro instantâneo ao client

Meio Aberto = Permite uma quantidade limitada de requisições para verificação se o sistema tem condições de voltar integralmente.

O dev que geralmente faz a implementação do circuit breaker, utilizando alguma biblioteca, definindo os tempos e etc.
	Essa responsabilidade NÃO DEVE ser do DEV

Hoje em dia existem Services Mesh que conseguem implementar RT e CB sem que o dev precise se preocupar.

## API Gateway

Consegue tirar responsabilidades do dev e também garantir resiliência.

- Garante que requisições inapropriadas não chegem até o sistema. Ex: Usuário não autenticado.
	- Analogia do portão do condomínio, só entra quem estiver autorizado.
- Consegue centralizar o Identity Provider (dúvida)
- Implementa políticas de Rate Limiting, Helth Check e etc.
- Nos ajuda a organizar os microserviços em contextos.
	- Estrela de morte netflix

## Service Mesh

Conseguimos ter informações sobre a comunicação dos microserviços. Conseguimos monitorar a rede.

- Controla o tráfego da rede. - Todas as comunicações que ocorrem na rede.
	- Isso é feito através de proxies
	- ServicoA manda requisicao para o proxyA que manda requisicao para o proxyB que manda requisicao para o servicoB
- mTLS
- Circuit breaker, retry, timeout, fault injection

## Trabalhar de forma assíncrona.

- Evita perda de dados.
- Geralmente usamos mensageria.
- A quantidade de informações enviadas e recebidas podem ser muito maiores.
- Não há perda de dados no envio de uma transação de o server estiver fora.
- Servidor pode processar a transação em seu tempo quando estiver online.
- Dica: Entender com profundidade o message broker / sistema de stream
	- Cuidado pois mesmo trabalhando com message broker as mensagens podem ser perdidas.

## Retry

![](Pasted%20image%2020251004133741.png)

![](Pasted%20image%2020251004133945.png)

*Retry com N tempo fixo:* Ruim pois não dá tempo do serviço se recuperar

*Exponencial:* Aumenta o tempo de acordo com as falhas. É um pouco melhor pois dá mais tempo para o serviço se recuperar.

*Exponencial com Jitter:* Cada cliente vai tentar a requisição, porém com um número randomico de tempo. Dessa forma não teremos vários clientes tentando o retry ao mesmo tempo.

## Garantias de entrega

**Kafka**: Os gráficos acima são de um benchmark da amazon.

![](Pasted%20image%2020251004134322.png)


Ex01: Fire and forget: Envia a mensagem sem garantia. Exemplo do Ifood para localização.

Ex02: Produtor envia mensagem, broker leader amazena e informa ao consumidor que a mensagem foi recebida com sucesso.  Mesmo assim pode ser que esse servidor caia e a mensagem seja perdida.

Ex03: Mesma coisa do exemplo 02, porém a mensagem é replicada para os followers. Logo se o leader cair, teremos os followers de suporte.

Há de se analisar performance e garantia de entrega.

## Situações complexas

Quando falamos em resiliencia podemos saber que um risco existe e intencionalmente não fazer nada para mitigá-lo pois o risco é minímo, e se ele ocorrer estamos dispostos a assumí-lo.

Fato é, há diversos riscos, temos que identificá-los para intencionalmente tratá-los ou não.

Situações complexas:
1. O que acontece se o message broker cair?
2. Haverá perda de mensagem?
3. Seu sistema ficará fora do ar?
4. Como garantir resiliência?

## Transactional outbox

![](Pasted%20image%2020251004135533.png)

![](Pasted%20image%2020251004135546.png)

![](Pasted%20image%2020251004135605.png)

### O problema

Quando um sistema precisa salvar dados no **banco de dados** e também enviar uma mensagem para o **Kafka** (ou outro broker), pode acontecer um erro no meio do caminho.  
Exemplo: você salva no banco, mas a mensagem não chega no Kafka → isso gera inconsistência.

---

### A solução: **Transactional Outbox**

A ideia é **não enviar direto para o Kafka**.

1. O sistema faz as alterações na tabela principal (ex: `Account`).
    
2. No mesmo **commit da transação**, ele insere também um registro na tabela **Outbox** (uma tabela especial para mensagens que precisam ser enviadas).
    
    - Assim, banco e outbox ficam sempre consistentes.
        
3. Um processo separado lê essa tabela **Outbox** e envia a mensagem para o Kafka.
    
4. Depois marca como processado (ou remove).
    

---

### Vantagens

- **Consistência garantida**: banco e mensagens ficam sincronizados.
    
- **Sem risco de perda de mensagem** se o Kafka estiver fora do ar.
    
- **Padrão simples**: só adiciona uma tabela e um processo de leitura.
    

---

👉 Em resumo:  
O **Transactional Outbox** é como uma “caixa de saída” dentro do banco de dados. Tudo que precisa ser enviado ao Kafka primeiro é guardado nessa caixa (junto com a transação do banco), e só depois é enviado com segurança.

## Garantias de recebimento

Sempre pense em resiliencia de forma intencional.

Ex do RabbitMQ:

Imagine que um servicoA é um consumidor e no momento em que o servicoA recebeu a mesangem ele deu um erro (pod caiu, algum erro), nesse caso, a mensagem já foi retirada do message broker, porém ela não foi processada pelo servicoA.

**Auto Ack**: False e commit manual. A mensagem é descartada assim que é enviada para o consumidor. Nunca trabalhe com AutoAck

Prefetch alinhado a volumetria.

## 🔹 Garantias de entrega

São as formas que sistemas de mensageria (Kafka, RabbitMQ etc.) oferecem para garantir que uma mensagem chegue ao consumidor:

1. **At most once (no máximo uma vez)**
    
    - A mensagem pode ser perdida, mas nunca será duplicada.
        
    - Exemplo: log de acessos de site (se perder um, não tem problema).
        
2. **At least once (pelo menos uma vez)**
    
    - A mensagem **nunca é perdida**, mas pode ser processada mais de uma vez.
        
    - Exemplo: envio de e-mail (se enviar 2x, ainda é aceitável).
        
3. **Exactly once (exatamente uma vez)**
    
    - A mensagem é entregue **sem perda e sem duplicação**.
        
    - Exemplo: débito em conta bancária (não pode perder nem duplicar).
        

---

## 🔹 AutoAck (Auto Acknowledge)

- **Ack (acknowledge)** é a confirmação que o consumidor envia dizendo:  
    _“ok, recebi e processei a mensagem”_.
    
- **AutoAck** = a fila considera a mensagem entregue assim que o consumidor lê, mesmo antes de processar.
    
    - Isso é rápido, mas arriscado: se o consumidor cair no meio do processamento, a mensagem se perde.
        
- **Manual Ack** = o consumidor só confirma depois de processar com sucesso.
    

👉 Exemplo:

- AutoAck: ideal para métricas de sistema (se perder, tudo bem).
    
- Manual Ack: ideal para ordens de pagamento (não pode perder).
    

---

## 🔹 Prefetch (tamanho do lote de mensagens)

- Define **quantas mensagens** o broker entrega ao consumidor de uma vez, antes de receber os ACKs.
    
- Se o **prefetch é muito alto** e o consumidor não dá conta → fila enche, risco de timeout.
    
- Se o **prefetch é muito baixo** → desperdício de throughput (consome devagar).
    

👉 Exemplo:

- Sistema com **baixa volumetria** (poucas mensagens por minuto): pode usar prefetch baixo (ex: 1 ou 5).
    
- Sistema com **alta volumetria** (milhares de mensagens por segundo): precisa aumentar o prefetch (ex: 100, 500 ou mais) para aproveitar melhor os recursos.
    

---

⚡ **Resumo com exemplo real**  
Imagine um banco:

- **Garantia**: precisa ser _exactly once_ para evitar cobrar duas vezes um cliente.
    
- **Ack**: manual, para só confirmar a transação depois de salvar no banco.
    
- **Prefetch**: se processa 1000 pagamentos por segundo, pode configurar prefetch = 500 para dar conta do volume sem perder eficiência.

### 🔹 Garantias de entrega

- **At most once**: pode perder, mas nunca duplica.
    
- **At least once**: nunca perde, mas pode duplicar.
    
- **Exactly once**: nem perde nem duplica.
    

### 🔹 AutoAck

- **AutoAck**: confirma assim que lê → rápido, mas arriscado.
    
- **Manual Ack**: confirma só após processar → mais seguro.
    

### 🔹 Prefetch

- Quantas mensagens o consumidor pega de uma vez.
    
- **Baixa volumetria** → prefetch baixo (1–5).
    
- **Alta volumetria** → prefetch alto (100+).
    

---

👉 Exemplo: Banco

- Garantia: **exactly once**
    
- Ack: **manual**
    ![](Pasted%20image%2020251004140807.png)
- Prefetch: **alto** (para lidar com muito volume).

Aqui está um diagrama simples mostrando os três pontos juntos:

- **Garantias de entrega**: at most once, at least once, exactly once
    
- **Ack**: AutoAck vs Manual Ack
    
- **Prefetch**: baixo x alto conforme volumetria
    

👉 Exemplo para banco: **Exactly once + Manual Ack + Prefetch alto**.

## Idempotência e políticas de fallback

- **Idempotência**: é quando você faz a mesma operação várias vezes, mas o resultado final é sempre o mesmo.  
    👉 Exemplo: se você manda uma requisição para _pagar uma fatura_, mesmo que a mensagem chegue duplicada, o sistema só paga uma vez. Isso evita erros por mensagens repetidas.
    
- **Políticas de fallback**: são "planos B" quando algo dá errado.  
    👉 Exemplo: se um microserviço não responde, você pode:
    
    - Tentar de novo depois (retry).
    - Usar um valor padrão/cache.
    - Redirecionar para outro serviço.  
        Isso mantém o sistema funcionando mesmo em falhas temporárias.
## Observabilidade

- APM - Application Performance Monitoring
- Tracing distribuído
- Métricas personalizadas
- Spans personalizados
- Open Telemetry
Resumo rápido no contexto de **resiliência**:

- **APM (Application Performance Monitoring)** → monitora saúde e performance da aplicação (tempo de resposta, erros, gargalos).
- **Tracing distribuído** → segue o caminho de uma requisição entre vários microserviços para encontrar onde está lento ou falhando.
- **Métricas personalizadas** → indicadores criados sob medida (ex: quantidade de transações aprovadas, fila de mensagens acumuladas).
- **Spans personalizados** → marcações dentro do tracing para detalhar etapas específicas de um processo.
- **OpenTelemetry** → padrão aberto para coletar logs, métricas e traces de forma unificada entre sistemas.
## Últimas palavras



## Referências

