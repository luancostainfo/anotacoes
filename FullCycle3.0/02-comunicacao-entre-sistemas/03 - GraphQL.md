
## Tópico 04: GraphQL – Conceitos Básicos

### 1. O que é GraphQL?

GraphQL é uma linguagem de consulta para APIs criada pelo Facebook em 2012 e aberta ao público em 2015. Ela permite que o cliente especifique exatamente quais dados deseja, ao contrário do REST, onde os dados retornados são definidos pelo servidor.

### 2. Componentes principais

- **Schema**: define os tipos de dados disponíveis e as operações (queries, mutations e subscriptions).
    
- **Query**: operação para ler dados.
    
- **Mutation**: operação para modificar dados (criar, atualizar, deletar).
    
- **Subscription**: permite receber atualizações em tempo real via WebSocket.
    

### 3. Exemplo simples de query

```graphql
query {
  usuario(id: 1) {
    nome
    email
    endereco {
      cidade
      estado
    }
  }
}
```

> Retorna apenas os campos solicitados do usuário 1.

### 4. Analogia

Imagine um restaurante:

- Com REST, você recebe o "prato do dia" – vem o que o chef decide.
    
- Com GraphQL, você monta seu prato no buffet – pega exatamente o que quer.
    

### 5. Vantagens do GraphQL

- **Evita overfetching e underfetching**.
    
- **Esquema fortemente tipado**: facilita validações e documentação automática.
    
- **Autodocumentado**: com ferramentas como GraphiQL e Playground.
    
- **Melhor experiência para o front-end**: mais controle sobre os dados.
    

### 6. Desvantagens e cuidados

- **Curva de aprendizado maior**.
    
- **Mais difícil de implementar cache**.
    
- **Pode gerar queries complexas e pesadas** se não bem controlado.
    
- **Autorização pode ser mais trabalhosa**.
    

### 7. Boas práticas

- Use **limitação de profundidade** e **rate limiting** para evitar abusos.
    
- Use ferramentas de análise de performance como Apollo Tracing.
    
- Tenha atenção à autenticação e autorização por campo/tipo.
    

### 8. Quando usar GraphQL?

- Quando há múltiplos clientes (web, mobile) com necessidades diferentes.
    
- Quando há necessidade de reduzir requisições em redes lentas.
    
- Quando o domínio exige flexibilidade de dados.
    

### 9. Perguntas para reflexão (com respostas)

1. **GraphQL substitui REST?**
    
    - Não necessariamente. Cada um tem seus cenários ideais. GraphQL é mais flexível, REST é mais simples e direto em muitos casos.
        
2. **Por que GraphQL pode ser melhor para aplicações mobile?**
    
    - Porque permite ao app requisitar exatamente os dados que precisa, economizando banda e acelerando a resposta.
        
3. **Como garantir segurança em GraphQL?**
    
    - Implementando autorização por campo, uso de middleware, limitando profundidade e validando inputs.
        
4. **É possível versionar uma API GraphQL?**
    
    - Sim, mas é diferente do REST. Em vez de múltiplas versões, você evolui o schema mantendo compatibilidade.
        
5. **Você já teve um caso onde o front-end precisava de menos ou mais dados do que a API REST retornava? Como resolveria com GraphQL?**
    
    - Resposta pessoal. Com GraphQL, o front-end resolveria isso pedindo apenas os campos necessários.