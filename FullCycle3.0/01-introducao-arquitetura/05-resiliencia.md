# Resiliência em Sistemas

## 1. O que é Resiliência?

Resiliência é a capacidade de um sistema continuar funcionando mesmo quando ocorrem falhas ou problemas. Um sistema resiliente se recupera rápido, evita quedas totais e mantém a experiência do usuário.

> Exemplo: se um serviço interno parar de funcionar, o sistema deve conseguir seguir com parte das funcionalidades ou redirecionar o usuário sem erro grave.

---

## 2. Proteger para Ser Protegido (Autopreservação)

Um sistema resiliente é projetado para se proteger quando algo dá errado. Ele pode, por exemplo:

- Reduzir funcionalidades temporariamente para manter o essencial funcionando
- Pausar requisições quando um serviço está fora do ar
- Isolar partes afetadas para não comprometer o sistema inteiro

Esse conceito é chamado de autopreservação.

---

## 3. Health Check

São verificações feitas automaticamente para saber se os serviços estão funcionando bem.

### Como funciona:

- Periodicamente, o sistema envia requisições para verificar se os serviços estão respondendo.
- Se não responder, o sistema pode reiniciar o serviço, remover da lista de servidores ativos ou enviar um alerta.

> Health checks ajudam a detectar falhas antes que os usuários percebam.

---

## 4. Rate Limit

É um controle que limita a quantidade de requisições que um sistema pode receber em um período de tempo.

### Por que usar:

- Evita sobrecarga do sistema
- Protege contra ataques (como DDoS)
- Garante que todos os usuários tenham acesso justo aos recursos

---

## 5. Circuit Breaker

Funciona como um disjuntor. Se um serviço começa a falhar repetidamente, o circuit breaker “abre o circuito” e bloqueia novas tentativas por um tempo.

### Benefícios:

- Evita que o sistema fique tentando acessar algo que está com problema
- Dá tempo para o serviço se recuperar
- Protege o restante do sistema

> Um bom circuit breaker evita que pequenos problemas se tornem falhas grandes.

---

## 6. API Gateway

É uma porta de entrada única para várias APIs de um sistema.

### Funções:

- Controlar quem acessa o quê
- Aplicar autenticação, rate limit e cache
- Redirecionar chamadas para os serviços certos

> Um API Gateway ajuda a centralizar regras e aumentar a segurança e resiliência.

---

## 7. Service Mesh

É uma camada de infraestrutura usada para gerenciar a comunicação entre microsserviços.

### O que oferece:

- Balanceamento de carga
- Segurança entre serviços (criptografia)
- Observabilidade (logs, métricas)
- Retries automáticos

> Service Meshs como Istio ou Linkerd trazem resiliência com controle detalhado da comunicação interna.

---

## 8. Comunicação Assíncrona

Nem toda comunicação entre sistemas precisa ser imediata. A comunicação assíncrona permite que um sistema envie uma mensagem e siga em frente, sem esperar a resposta.

### Benefícios:

- Reduz o tempo de espera
- Evita travamentos se o sistema de destino estiver lento
- Ajuda a lidar com picos de uso

> Fila de mensagens (ex: RabbitMQ, SQS) é uma forma comum de comunicação assíncrona.

---

## 9. Garantia de Entrega com Retry

Quando algo falha, o sistema pode tentar de novo automaticamente.

### Estratégias:

- Retry com espera entre tentativas (exponencial)
- Retry com limite de tentativas
- Retry inteligente baseado no tipo de erro

---

## 10. Garantia de Entrega com Kafka

O Apache Kafka é uma plataforma de mensagens distribuídas que garante que as mensagens não se percam.

### Por que usar:

- Garante entrega mesmo com falhas de rede
- Mantém ordem das mensagens por partição
- Permite reprocessar mensagens se necessário

> Kafka é ideal para sistemas que precisam de alta confiabilidade e tolerância a falhas.

---

## 11. Situações Complexas e Decisões de Alto Nível

Nem sempre a solução é simples. Em grandes sistemas, falhas podem ser parciais, intermitentes ou afetar partes críticas do negócio.

### Exemplo de decisões:

- Deixar uma funcionalidade fora do ar para proteger o restante
- Escolher entre consistência e disponibilidade (CAP theorem)
- Usar fallback (ex: mostrar dados antigos quando o serviço real está fora)

> Arquitetos precisam tomar decisões baseadas no impacto no negócio e na experiência do usuário.

---

## Conclusão

Resiliência é a base para sistemas confiáveis. Ao usar técnicas como retries, circuit breakers, filas e monitoramento, é possível criar aplicações que continuam funcionando bem, mesmo em situações adversas.

---

📘 **Sugestões para estudo:**

- Documentação do Spring Cloud, Netflix OSS, Istio, Kafka
- Livro "Release It!" – Michael Nygard
- Princípios do Chaos Engineering (Chaos Monkey, Gremlin)