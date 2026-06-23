
# Fundamentos de Arquitetura de Software

## 1. O que é Arquitetura de Software?

Arquitetura de software é o planejamento da estrutura de um sistema. Ela define as partes principais, como elas se comunicam e como são organizadas para atender aos objetivos do negócio e às restrições técnicas.

### Por que é importante?

- Influencia diretamente a performance e escalabilidade
- Ajuda na organização dos times e do código
- Garante a evolução do sistema com segurança e clareza

> A arquitetura é como o projeto de uma construção: antes de levantar paredes, é preciso planejar bem.

---

## 2. Características Arquiteturais

São qualidades importantes que um sistema precisa ter para funcionar bem, crescer e ser mantido com facilidade. Elas se dividem em três tipos:

### Operacionais

- Performance (responder rápido)
- Escalabilidade (aguentar mais usuários)
- Confiabilidade (funcionar mesmo com erros)
- Segurança (proteger os dados)

### Estruturais

- Modularidade (dividir o sistema em partes)
- Reutilização (usar as partes em outros lugares)
- Testabilidade (ser fácil de testar)

### Transversais (cross-cutting)

- Logging, monitoramento, auditoria
- Internacionalização (vários idiomas)
- Segurança aplicada em todas as camadas

> Essas características influenciam decisões técnicas desde o início do projeto.

---

## 3. Performance

Performance é a capacidade do sistema de responder rapidamente às ações dos usuários. Para garantir isso, usamos:

- **Métricas**: tempo de resposta, uso de CPU, throughput
- **Ajustes**: melhorar consultas, usar cache, dividir responsabilidades
- **Conceitos**: concorrência (tarefas paralelas), paralelismo, compressão, filas e balanceamento de carga

> Um sistema bem performático responde rápido e com uso eficiente de recursos.

---

## 4. Escalabilidade

Escalar é fazer o sistema continuar funcionando bem mesmo com mais usuários e mais dados.

### Tipos:

- **Vertical**: melhorar o hardware
- **Horizontal**: adicionar mais servidores

### Boas práticas:

- Separar aplicação e arquivos estáticos
- Usar cache e sessões centralizadas
- Evitar salvar arquivos no disco do servidor
- Pensar em arquitetura stateless (sem guardar dados locais)
- Escalar o banco de dados com sharding e replicação

> Escalar bem exige planejamento da arquitetura e dos dados.

---

## 5. Resiliência

Resiliência é a capacidade de um sistema continuar funcionando mesmo quando algo falha.

### Estratégias:

- **Autopreservação**: reduzir funções para manter o sistema no ar
- **Health check**: verificar se os serviços estão ativos
- **Rate limit**: limitar o número de acessos
- **Circuit breaker**: parar de tentar acessar serviços que estão com erro
- **API Gateway**: controlar e proteger os acessos
- **Service Mesh**: controlar a comunicação entre microsserviços
- **Comunicação assíncrona**: enviar mensagens sem esperar resposta
- **Retries e Kafka**: garantir que mensagens sejam entregues mesmo com falhas
    

> Um sistema resiliente é preparado para falhas e se recupera rápido.

---

## Conclusão

Criar sistemas modernos exige mais do que escrever código. É preciso pensar em performance, escalabilidade, resiliência e outras características que tornam o sistema sustentável a longo prazo. A arquitetura é o que dá forma a tudo isso — com ela, criamos sistemas bem organizados, seguros, rápidos e confiáveis.

---

📘 **Recomendações para aprofundar:**

- "Software Architecture in Practice"
- "Clean Architecture" – Robert C. Martin
- "Release It!" – Michael Nygard
- Documentações do Kafka, Istio, Spring Cloud, Redis


https://chatgpt.com/c/683765f9-dc94-8006-9538-2d2e3e656c7c