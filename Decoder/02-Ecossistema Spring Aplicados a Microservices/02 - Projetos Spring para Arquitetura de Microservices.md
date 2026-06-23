# 02 - Projetos Spring para Arquitetura de Microservices

## Spring Web MVC

![](img/Pasted%20image%2020240925082752.png)
## Spring Validation

![](img/Pasted%20image%2020240925083051.png)

## Spring HATEOAS

![](img/Pasted%20image%2020240925083225.png)

## Spring Data JPA

![](img/Pasted%20image%2020240925083315.png)

## Spring AMQP

**Spring AMQP** é um projeto do Spring que facilita a integração de aplicações Java com sistemas de mensageria baseados no protocolo **AMQP** (Advanced Message Queuing Protocol), como o **RabbitMQ**. Ele abstrai a complexidade da comunicação assíncrona entre sistemas, fornecendo ferramentas para **enviar (producer)** e **receber (consumer)** mensagens de forma fácil.

### Principais Características:

1. **Template Simples**: Usa o `RabbitTemplate` para enviar mensagens ao broker.
2. **Listeners Automáticos**: Configura consumidores de mensagens usando `@RabbitListener`.
3. **Suporte a Fila, Exchange e Binding**: Facilita a configuração de filas e rotas de mensagens.
4. **Transações e Reenvio**: Suporte a transações e reenvio de mensagens em caso de falhas.

Resumindo, o **Spring AMQP** torna fácil trabalhar com sistemas de mensageria no ecossistema Spring, simplificando a comunicação assíncrona com brokers como RabbitMQ.


![](img/Pasted%20image%2020240925083527.png)

## Spring Cloud Netflix Eureka

**Spring Cloud Netflix Eureka** é um módulo do Spring Cloud que oferece uma solução de **Service Discovery** para aplicações distribuídas, particularmente em arquiteturas de microsserviços. Ele permite que os serviços se registrem em um servidor Eureka, tornando possível que outros serviços os descubram dinamicamente, sem a necessidade de configurar manualmente as URLs dos serviços.

### Principais Características:

1. **Service Registry**: Serviços se registram automaticamente no **Eureka Server**, informando sua localização e status.
2. **Service Discovery**: Clientes podem consultar o **Eureka Server** para descobrir outros serviços disponíveis.
3. **Load Balancing**: Integração com **Ribbon** para balancear a carga entre instâncias de um serviço.
4. **Health Checks**: O Eureka verifica periodicamente a saúde dos serviços registrados e remove aqueles que estão inativos.

Em resumo, **Spring Cloud Netflix Eureka** é uma ferramenta essencial para gerenciar a descoberta automática de serviços em arquiteturas de microsserviços, facilitando a comunicação entre eles de forma dinâmica e escalável.


![](img/Pasted%20image%2020240925083741.png)

## Spring Cloud Gateway

![](img/Pasted%20image%2020240925083807.png)

**Spring Cloud Gateway** é uma solução de **API Gateway** do ecossistema Spring, usada para gerenciar e rotear requisições para serviços de back-end em arquiteturas de microsserviços. Ele oferece uma maneira de lidar com aspectos como roteamento inteligente, segurança, e controle de tráfego em um único ponto de entrada para os clientes.

### Principais Características:

1. **Roteamento**: Define rotas personalizadas para direcionar requisições a diferentes microsserviços.
2. **Filtros**: Aplica filtros pré e pós-processamento nas requisições, como autenticação, logs e transformação de payloads.
3. **Circuit Breaker**: Integração com ferramentas como **Hystrix** para implementar **circuit breakers**.
4. **Escalabilidade**: Suporte para balanceamento de carga e failover de requisições.
5. **Segurança**: Integração com autenticação, autorização e controle de acesso.

Resumindo, **Spring Cloud Gateway** é uma solução moderna e eficiente para controlar o tráfego entre clientes e microsserviços, oferecendo roteamento flexível, segurança e gestão centralizada em arquiteturas distribuídas.

## Spring Cloud Config

![](img/Pasted%20image%2020240925083923.png)

**Spring Cloud Config** é um módulo do Spring Cloud que fornece uma solução centralizada para gerenciamento de configurações em ambientes distribuídos, especialmente útil em arquiteturas de microsserviços. Ele permite que aplicações mantenham suas configurações em um servidor central (o **Config Server**), que pode servir essas configurações de maneira dinâmica para vários clientes.

### Principais Características:

1. **Configuração Centralizada**: Mantém configurações em um repositório central (geralmente Git) e as distribui para todos os serviços.
2. **Dynamic Refresh**: Permite que as aplicações atualizem suas configurações em tempo real, sem reiniciar, através do **Spring Cloud Bus**.
3. **Ambientes e Perfis**: Suporte para perfis (ex.: `dev`, `prod`) e configurações específicas para cada ambiente.
4. **Segurança**: Possui suporte para criptografia e autenticação nas configurações sensíveis.

Em resumo, o **Spring Cloud Config** facilita o gerenciamento centralizado e dinâmico de configurações em arquiteturas distribuídas, reduzindo o esforço de manutenção e evitando inconsistências.

## Spring Cloud Circuit Breaker Resilience4j

![](img/Pasted%20image%2020240925084106.png)

Hystrix foi desatualizado e agora usamos o Resilience4j

## Spring Security

![](img/Pasted%20image%2020240925084156.png)

## Visão Geral

![](img/Pasted%20image%2020240925084240.png)



