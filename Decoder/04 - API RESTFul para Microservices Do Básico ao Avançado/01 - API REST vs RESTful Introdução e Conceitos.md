# API REST vs RESTful Introdução e Conceitos

**1. O que é uma API (Application Programming Interface):** Uma API é um conjunto de definições e protocolos que permite que diferentes sistemas de software se comuniquem entre si. Elas facilitam a integração entre sistemas, expondo funcionalidades e dados para que possam ser utilizados por outros programas, geralmente através de requisições e respostas.

**2. O que é REST e RESTful:**

- **REST (Representational State Transfer)** é um estilo arquitetural para desenvolvimento de sistemas distribuídos, especialmente serviços web. Ele se baseia em recursos que podem ser manipulados por meio de um conjunto predefinido de operações HTTP (GET, POST, PUT, DELETE, etc.).
    
- **RESTful** refere-se a APIs que seguem os princípios REST. Uma API RESTful é uma implementação do estilo REST, em que os recursos são identificados por URIs e acessados por métodos HTTP, mantendo uma comunicação sem estado (stateless) e permitindo caching, que melhora o desempenho.
    

**3. Modelo de Maturidade de Richardson:** O Modelo de Maturidade de Richardson é uma classificação que define o quão "RESTful" uma API é. Ele tem quatro níveis:

- **Nível 0:** APIs que utilizam apenas o transporte HTTP, mas tratam todas as interações com um único endpoint e operam de forma semelhante a chamadas de procedimento remoto (RPC).
    
- **Nível 1:** Utiliza recursos, ou seja, diferentes URIs para representar diferentes entidades (ex.: `/clientes`, `/produtos`).
    
- **Nível 2:** Além de recursos, utiliza corretamente os métodos HTTP (GET, POST, PUT, DELETE), cada um para sua operação específica.
    
- **Nível 3:** Introduz o HATEOAS (Hypermedia as the Engine of Application State), onde as respostas da API fornecem links de navegação para outras ações ou recursos, permitindo que o cliente descubra dinamicamente como interagir com o serviço.
    

Este modelo ajuda a medir a adesão de uma API aos princípios REST, indicando em que nível de maturidade ela se encontra.