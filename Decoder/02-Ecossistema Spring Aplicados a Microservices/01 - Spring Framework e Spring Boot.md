# Spring Framework e Spring Boot

![](img/Pasted%20image%2020240925080616.png)

## Spring Framework

É um dos principais projeto do ecossistema.

![](img/Pasted%20image%2020240925080726.png)


## Inversão de controle e injeção de dependência

- **Inversão de Controle (IoC)**: É um princípio de design no qual o controle sobre o fluxo da aplicação é "invertido". Em vez de o código da aplicação controlar quando e como os objetos são criados ou chamados, esse controle é delegado a um framework ou container. Isso permite maior flexibilidade e desacoplamento, facilitando a manutenção e testes.
    
- **Injeção de Dependência (DI)**: É uma forma específica de aplicar o princípio de IoC. Em vez de os objetos criarem suas dependências por conta própria, essas dependências são "injetadas" por um container ou framework externo. Existem três tipos principais de injeção de dependência: por construtor, por setter e por interface. Isso ajuda a separar responsabilidades e facilita a troca ou mockagem de dependências durante os testes.

- **Inversão de Controle (IoC)** é como numa cozinha de restaurante. Ao invés de você ficar se preocupando com cada pedido e organizar o que deve ser feito, você deixa o chef coordenar tudo e só segue as instruções dele. Ele decide o fluxo das coisas, e você só ajuda. 🍳👨‍🍳
    
- **Injeção de Dependência (DI)** é como se o chef já te entregasse todos os ingredientes cortadinhos e prontos para usar. Em vez de você sair correndo atrás de tomate, cebola e alho, ele te dá tudo na mão e diz: "Tá aqui, agora só faz o molho!" Facilita a vida, né? 🍅🍝

![](img/Pasted%20image%2020240925080839.png)

## O que são beans no spring framework?

![](img/Pasted%20image%2020240925080902.png)

![](img/Pasted%20image%2020240925081002.png)

## Pontos de injeção

- Construtor
- setter
- @Autowired

![](img/Pasted%20image%2020240925081119.png)

## Spring Boot

![](img/Pasted%20image%2020240925081337.png)

Spring Web utiliza o Tomcat
Spring WebFlux utiliza o Netty

![](img/Pasted%20image%2020240925081447.png)

O Spring Boot é um framework poderoso e flexível que reduz a complexidade no desenvolvimento de aplicações Java modernas, principalmente por meio da auto-configuração e da inclusão de ferramentas que agilizam o processo de desenvolvimento e implementação. É ideal tanto para monólitos quanto para arquiteturas de microsserviços, sendo amplamente utilizado em ambientes corporativos e de grande escala.

Se você estiver interessado em detalhes sobre como iniciar um projeto ou alguma funcionalidade específica (como criar APIs REST ou integrar bancos de dados), posso te ajudar com isso também!