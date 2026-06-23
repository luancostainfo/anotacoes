
ESB - Enterprise Service Bus

Comunição entre aplicações - Muito complexo. Conversação entre XML e JSON. O ESB tinha que fazer a conversão, aplicar regras e etc. A mensagem original era alterada. E isso levava a um acoplamento da aplicação no ESB

👉 **Resumo curto:**  
Os microserviços devem ter **lógica dentro dos serviços (endpoints)** e usar canais de comunicação **simples**.

- O serviço concentra a inteligência: processa, valida, aplica regras de negócio.
    
- O canal (HTTP, REST, mensageria como RabbitMQ/Kafka) deve apenas **transportar mensagens**, sem adicionar complexidade.
    

A ideia é evitar soluções pesadas e centralizadas de comunicação (como um _Enterprise Service Bus_ cheio de lógica). Em vez disso, cada serviço é **autônomo e responsável**, e a “cola” entre eles é o mais leve possível.