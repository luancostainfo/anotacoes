## Tópico 05: gRPC – Conceitos Iniciais, Comparações e Arquitetura

### 1. O que é gRPC?

gRPC (gRPC Remote Procedure Call) é um framework de comunicação open-source criado pelo Google. Ele permite chamadas de procedimento remoto (RPC) entre serviços, com alta performance e baixo overhead.

### 2. Componentes principais

- **Protocol Buffers (ProtoBuf)**: formato de serialização leve e eficiente usado para definir a interface (métodos e mensagens).
    
- **HTTP/2**: protocolo subjacente usado pelo gRPC, com suporte a streams, multiplexação e compressão de cabeçalhos.
    
- **Service Definition**: contrato de interface definido em arquivos `.proto`.
    
- **Stub**: código gerado que permite ao cliente chamar métodos remotos como se fossem locais.
    

### 3. Linguagens suportadas

- Java, Go, Python, C++, C#, Kotlin, Dart, Ruby, Node.js, entre outras.
    

### 4. Formatos de comunicação

- Comunicação binária (via Protocol Buffers).
    
- Suporte a chamadas **unárias**, **streaming do cliente**, **streaming do servidor** e **bidirecional**.
    

### 5. Exemplo simples

```proto
syntax = "proto3";

service UsuarioService {
  rpc BuscarUsuario (UsuarioRequest) returns (UsuarioResponse);
}

message UsuarioRequest {
  int32 id = 1;
}

message UsuarioResponse {
  string nome = 1;
  string email = 2;
}
```

### 6. Analogia

Imagine que REST é como enviar cartas (requisições HTTP simples), enquanto gRPC é como fazer uma ligação telefônica — rápida, eficiente, e com diálogo direto.

### 7. Comparações

#### REST vs gRPC

|Aspecto|REST|gRPC|
|---|---|---|
|Protocolo|HTTP 1.1|HTTP/2|
|Formato|JSON|Protobuf (binário)|
|Performance|Boa|Excelente (mais leve/rápido)|
|Streaming|Limitado|Total (uni, client/server/bidi)|
|Legibilidade|Fácil (JSON)|Difícil sem ferramenta|
|Navegabilidade|URLs|Não possui|
|Compatibilidade|Ampla (browsers, etc.)|Requer suporte ao gRPC|

#### gRPC vs Protocol Buffers

- **gRPC** é o framework de transporte.
    
- **Protocol Buffers** é o formato de serialização e definição de interface.
    
- Você pode usar ProtoBuf sem gRPC, por exemplo, em arquivos ou sistemas de mensageria.
    

### 8. Quando usar gRPC?

- Comunicação entre microserviços em uma mesma infraestrutura.
    
- Alto volume de requisições ou baixa latência necessária.
    
- Comunicação em tempo real com streaming.
    

### 9. Boas práticas

- Mantenha os arquivos `.proto` organizados por domínio.
    
- Use versionamento nos métodos/mensagens (por campo e não por endpoint).
    
- Evite payloads gigantes.
    

### 10. Perguntas para reflexão (com respostas)

1. **gRPC é melhor que REST?**
    
    - Depende. Para sistemas internos e alta performance, sim. Para APIs públicas e acessíveis por browsers, REST ainda é mais prático.
        
2. **É possível usar gRPC no front-end web?**
    
    - Ainda é limitado. Navegadores não suportam HTTP/2 puro com gRPC nativamente, mas há alternativas como gRPC-Web.
        
3. **Por que usar Protocol Buffers em vez de JSON?**
    
    - Porque é mais rápido, menor em tamanho e fortemente tipado.
        
4. **Qual o impacto do HTTP/2 no gRPC?**
    
    - Permite multiplexação de chamadas, headers comprimidos, streams nativos e menos latência.
        
5. **Você usaria gRPC para integração com sistemas de terceiros?**
    
    - Apenas se o outro lado também suportar. Para integrações abertas, REST ou GraphQL são mais compatíveis.