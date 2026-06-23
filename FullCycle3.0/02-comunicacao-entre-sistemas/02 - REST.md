## Tópico 03: REST – Pilares e Níveis de Maturidade (Richardson Maturity Model - RMM)

### 1. Introdução ao REST

REST (Representational State Transfer) é um estilo arquitetural proposto por Roy Fielding. Ele define princípios para criação de serviços web escaláveis e modulares, baseando-se em recursos e operações padronizadas sobre eles.

### 2. Os 6 Pilares do REST

1. **Interface uniforme**: recursos identificáveis por URI, manipulação através de representações (JSON, XML), mensagens autoexplicativas, uso de hipermídia (HATEOAS).
    
2. **Arquitetura cliente-servidor**: separação de responsabilidades — o cliente trata da interface, o servidor da lógica e dados.
    
3. **Sem estado (stateless)**: cada requisição contém todas as informações necessárias. O servidor não armazena contexto entre requisições.
    
4. **Cacheabilidade**: respostas podem ser explicitamente marcadas como cacheáveis ou não.
    
5. **Sistema em camadas**: pode haver proxies, balanceadores, gateways entre cliente e servidor sem que o cliente saiba.
    
6. **Código sob demanda (opcional)**: o servidor pode enviar scripts para o cliente executar.
    

> 📌 **Analogia**: Pense em REST como o sistema postal. Você manda cartas (requisições) com todas as informações, não espera que os correios lembrem do que você enviou antes (stateless), e pode guardar cópias das cartas (cache).

### 3. Níveis de Maturidade REST – Richardson Maturity Model (RMM)

O modelo de maturidade de Richardson define quatro níveis de evolução no uso da arquitetura REST:

**Nível 0 – The Swamp of POX (Plain Old XML)**

- Um endpoint único, sem uso de verbos HTTP.
    
- Exemplo: `/api` onde tudo é POST com comandos no corpo da requisição.
    

**Nível 1 – Recursos**

- Introdução de múltiplos endpoints representando recursos.
    
- Exemplo: `/clientes`, `/produtos`, mas ainda usando só POST.
    

**Nível 2 – Verbos HTTP**

- Uso adequado de GET, POST, PUT, DELETE etc.
    
- Exemplo: GET `/clientes/1`, PUT `/clientes/1`
    

**Nível 3 – HATEOAS (Hypermedia as the Engine of Application State)**

- As respostas incluem links para as próximas ações possíveis.
    
- Exemplo: uma resposta GET de `/clientes/1` inclui links: `"atualizar": "/clientes/1"`, `"excluir": "/clientes/1"`
    

> 🧭 **Analogia**: Imagine um GPS. No nível 3, além de te mostrar onde você está (dados), ele te mostra para onde pode ir (links).

### 4. Boas práticas

- Use nomes de recursos no plural: `/clientes`, `/pedidos`
    
- GET nunca deve alterar estado.
    
- POST para criar, PUT para atualizar (substituir), PATCH para atualizar parcialmente.
    
- Respeite os códigos HTTP: 200 (OK), 201 (Created), 204 (No Content), 400 (Bad Request), 404 (Not Found), 500 (Server Error).
    

### 5. Perguntas para reflexão (com respostas)

1. **Por que muitos sistemas REST param no nível 2 do RMM?**
    
    - Porque implementar HATEOAS (nível 3) aumenta a complexidade e nem sempre agrega valor percebido diretamente pelo cliente.
        
2. **Quando HATEOAS se torna útil?**
    
    - Em APIs públicas, APIs que expõem fluxos dinâmicos ou para autodocumentação de estados possíveis.
        
3. **Por que o princípio stateless é tão importante para escalabilidade?**
    
    - Porque o servidor não precisa armazenar sessão. Isso facilita a replicação e balanceamento de carga entre múltiplos servidores.
        
4. **Você já viu alguma API REST que na prática não era REST?**
    
    - Sim, muitas usam apenas POST para tudo, ignorando os verbos HTTP e estrutura REST — um indício de nível 0 ou 1.
        
5. **Qual nível sua API atual atinge e por quê?**
    
    - Resposta pessoal, mas é comum que APIs corporativas estejam no nível 2 (uso de verbos, recursos).