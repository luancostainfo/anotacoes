
# 🔐 **Garantia de entrega e processamento no RabbitMQ**

Quando falamos de **mensagens críticas**, precisamos garantir duas coisas fundamentais:

1. **A mensagem não pode se perder no caminho**  
    (entre o publisher → exchange → fila)
2. **O consumidor deve realmente processar a mensagem**  
    (e caso falhe, ela deve ser reenviada)

Para isso, o RabbitMQ oferece três mecanismos essenciais:

- **Consumer Acknowledgement**
- **Publisher Confirms**
- **Persistência (durable + persistent)**

# 🟦 **1. Persistência (Durable + Persistent)**

> Evita perda de mensagem mesmo se o RabbitMQ cair.

### Para uma mensagem nunca se perder, você precisa garantir **3 coisas juntas**:

1. A **exchange** deve ser _durable_
2. A **queue** deve ser _durable_
3. A **mensagem** deve ser marcada como _persistent_

📌 **Só assim** a mensagem será gravada em disco.

### Como funciona?

- Exchanges duráveis sobrevivem a restart
- Queues duráveis sobrevivem a restart
- Mensagens persistentes são gravadas em disco (não apenas em memória)

📌 **Obs importante:**  
Persistência **não garante** entrega ao consumidor — apenas garante que a mensagem não some.


# 🟦 **2. Consumer Acknowledgement**

> Garante que a mensagem só sai da fila se o consumidor realmente processou.

Após o consumer receber uma mensagem, existem três respostas possíveis:

## ✔️ **Basic.Ack (acknowledge)**

Indica que a mensagem foi processada **com sucesso**.

- RabbitMQ então **remove** a mensagem da fila.
- É o comportamento correto para processamento normal.

## ❌ **Basic.Reject**

Rejeita a mensagem **individualmente**, com a opção:

- **requeue = true** ➜ devolve a mensagem para a fila
- **requeue = false** ➜ envia para **DLQ**, se configurada

Use quando o consumidor sabe que **não deve tentar novamente**.

## ⚠️ **Basic.Nack**

Similar ao reject, mas permite:
- rejeitar **várias mensagens ao mesmo tempo**
- opção de **requeue** true/false

Usado em lotes ou erros transitórios.

### 📌 Por que isso importa?

Se o consumidor morrer **antes** de enviar o Ack:

→ A mensagem **volta para a fila**  
→ Outro consumer pode processá-la

💡 _Isso garante que o processamento realmente aconteceu — e se não aconteceu, a mensagem não desaparece._



![](Pasted%20image%2020251122153149.png)

# 🟦 **3. Publisher Confirms**

> Garante que a mensagem entrou **de fato** no RabbitMQ.

Mesmo com a mensagem persistente, você ainda precisa garantir que:

- o RabbitMQ **recebeu**
- conseguiu **escrever em disco**
- e está **segura dentro da fila**

Isso é feito com **Publish Confirms**.

## Funcionamento:

1. O publisher envia a mensagem.
2. O RabbitMQ recebe e grava (memória + disco, se persistente).
3. O RabbitMQ envia um **Basic.Ack** para o _publisher_.

Se ocorrer qualquer erro:

- mensagem não roteada
- queda de rede
- queda do broker
- falha de disco

O publisher recebe um **Basic.Nack** e pode reenviar.

---

### 📌 Importante

- Publish Confirms é **por mensagem**, e não por batch (a menos que você configure batching).
- Muito usado por bancos, fintechs, e-commerce e transações críticas.


![](Pasted%20image%2020251122153339.png)
# 🟩 **Resumo: Garantindo mensagens que valem milhões**

### ✔ Não perder **no caminho**

Use **Publish Confirm** + **mensagens persistentes**.

### ✔ Não perder em caso de **quedas do broker**

Use **queues e exchanges duráveis** + **mensagens persistentes**.

### ✔ Garantir que foram realmente **processadas**

Use **Consumer Acknowledgement**  
→ _Basic.Ack_ = processada  
→ _Basic.Reject/Nack_ = erro / reprocessar / DLQ

---

# 🧠 Metáfora rápida para entrevista:

> **Publish Confirm** garante:  
> “A mensagem chegou 100% no RabbitMQ”.

> **Persistência** garante:  
> “Mesmo se o RabbitMQ cair, a mensagem continua lá”.

> **Consumer Ack** garante:  
> “A mensagem só é removida quando realmente foi processada”.