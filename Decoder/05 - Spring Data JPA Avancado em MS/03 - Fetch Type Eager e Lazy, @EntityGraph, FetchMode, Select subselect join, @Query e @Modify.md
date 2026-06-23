No **JPA**, o **Fetch Type** define como os dados relacionados de uma entidade serão carregados da base de dados.

### **Fetch Type EAGER**

- **Descrição:** Carrega os dados relacionados imediatamente junto com a entidade principal, independentemente de serem usados ou não.
- **Uso:** Pode causar sobrecarga se as relações carregadas não forem necessárias.
- **Default:**
    - Para associações do tipo **`@OneToOne`** e **`@ManyToOne`**.

---

### **Fetch Type LAZY**

- **Descrição:** Carrega os dados relacionados apenas quando eles são acessados pela aplicação, usando **proxy** ou outra técnica.
- **Uso:** Evita sobrecarga inicial e é útil quando as relações não são sempre necessárias.
- **Default:**
    - Para associações do tipo **`@OneToMany`** e **`@ManyToMany`**.

### **Resumo da Diferença:**

- **EAGER:** Carregamento imediato.
- **LAZY:** Carregamento sob demanda.

---------
###  **@EntityGraph**

A anotação **`@EntityGraph`** no JPA é usada para definir de forma explícita quais relações de uma entidade devem ser carregadas em uma consulta específica, permitindo controlar o **fetching** de maneira mais eficiente.

### **Relação com `EAGER` e `LAZY`**

1. **Sobrescreve o Comportamento Padrão:**
    
    - Permite carregar de forma **eager** (antecipada) relações marcadas como **`LAZY`**, sem alterar a definição no mapeamento da entidade.
2. **Evita Over-fetching do `EAGER`:**
    
    - Define quais relações serão carregadas, mesmo para relações configuradas como **`EAGER`**, prevenindo carregar mais dados do que o necessário.
3. **Uso em Consultas Personalizadas:**
    
    - Ideal para cenários onde você precisa de um conjunto específico de dados, evitando o **N+1 problem**.

```java
@EntityGraph(attributePaths = {"itens", "cliente"})
@Query("SELECT p FROM Pedido p WHERE p.id = :id")
Optional<Pedido> findByIdComItensECliente(@Param("id") Long id);
```

- **`attributePaths`:** Define os atributos relacionados que devem ser carregados de forma **eager**.
- Resultado: Carrega apenas os atributos especificados, mesmo que outros estejam mapeados como **`EAGER`**.

### **Resumo**

**`@EntityGraph`** é uma ferramenta poderosa para otimizar o carregamento de entidades ao controlar dinamicamente o comportamento de **`LAZY`** e **`EAGER`** em consultas específicas.


### **@Fetch**

A anotação **`@Fetch`** é específica do **Hibernate** e é usada para controlar como as coleções ou associações de entidades serão carregadas da base de dados. Ela complementa o comportamento de **`FetchType`**, fornecendo estratégias mais detalhadas.

### **Possíveis Valores do `@Fetch`**

1. **`FetchMode.SELECT`**
    
    - **Descrição:** Carrega os dados relacionados utilizando uma consulta SQL separada para cada associação.
    - **Uso:** Pode causar o problema **N+1 queries** (várias consultas ao banco), tornando-o ineficiente em relações com muitos registros.
2. **`FetchMode.JOIN`**
    
    - **Descrição:** Carrega os dados relacionados utilizando um **JOIN** na mesma consulta SQL.
    - **Uso:** Reduz o número de consultas, mas pode aumentar a complexidade e o tamanho da consulta.
3. **`FetchMode.SUBSELECT`**
    
    - **Descrição:** Faz uma consulta separada para as associações relacionadas, mas utiliza um único **`IN`** para carregar todas as coleções de uma vez.
    - **Uso:** É eficiente para coleções em **relações OneToMany** quando há várias entidades principais.


```java
@OneToMany(mappedBy = "pedido")
@Fetch(FetchMode.JOIN)
private List<ItemPedido> itens;
```

### **Resumo**

- **`@Fetch`** permite ajustar a estratégia de carregamento de relações no Hibernate.
- Escolha o modo com base no desempenho necessário:
    - **`SELECT`** para casos simples e isolados.
    - **`JOIN`** para carregar muitos dados em uma única consulta.
    - **`SUBSELECT`** para reduzir o número de consultas em relações complexas.


### **@Query**

A anotação **`@Query`** no Spring Data JPA permite definir consultas personalizadas diretamente nos repositórios, utilizando **JPQL** (Java Persistence Query Language) ou **SQL nativo**. Ela é usada quando as consultas geradas automaticamente pelo Spring Data não atendem aos requisitos específicos.

### **Principais Características**

1. **Definir Consultas JPQL**
- Usa a sintaxe JPQL, que é baseada no modelo de entidade JPA, em vez de tabelas de banco de dados.
	
```java
@Query("SELECT p FROM Produto p WHERE p.nome = :nome")
List<Produto> buscarPorNome(@Param("nome") String nome);
```

2. **Usar SQL Nativo**
- Define consultas diretamente em SQL, ignorando abstrações do JPA.

```java
@Query(value = "SELECT * FROM produtos WHERE nome = :nome", nativeQuery = true)
List<Produto> buscarPorNome(@Param("nome") String nome);
```

3. **Suporte a Parâmetros Nomeados e Posicionais**
- **Nomeados:** Mais claros e menos propensos a erros
```java
@Query("SELECT u FROM Usuario u WHERE u.email = :email")
Usuario buscarPorEmail(@Param("email") String email);
```

- **Posicionais:** Baseados na ordem dos parâmetros.
```java
@Query("SELECT u FROM Usuario u WHERE u.email = ?1")
Usuario buscarPorEmail(String email);
```

4. **Consultas Dinâmicas**

- Combinado com **`SpEL (Spring Expression Language)`** para expressões dinâmicas.
```java
@Query("SELECT u FROM Usuario u WHERE u.status = :#{#status}")
List<Usuario> buscarPorStatus(@Param("status") String status);
```

### **Vantagens**

- Evita a necessidade de criar consultas complexas diretamente no banco de dados.
- Permite personalizar o comportamento padrão dos métodos de repositório.
- Suporte a consultas **nativas** e **JPQL**, cobrindo uma ampla gama de casos.

### **Resumo**

A anotação **`@Query`** é essencial para personalizar consultas no Spring Data JPA, oferecendo flexibilidade e controle tanto para usar **JPQL** quanto **SQL nativo**, além de suportar expressões dinâmicas e parâmetros personalizados.


### **@Modify**

A anotação **`@Modifying`** no Spring Data JPA é usada para marcar métodos que executam operações de **atualização**, **deleção** ou outras modificações diretas no banco de dados, em vez de apenas realizar consultas de leitura. Ela é usada em conjunto com a anotação **`@Query`**.

### **Principais Características**

1. **Indica Operações de Escrita**
    - Necessária para consultas **JPQL** ou **SQL nativo** que alteram dados, como **UPDATE** ou **DELETE**.

```java
@Modifying
@Query("UPDATE Usuario u SET u.status = :status WHERE u.id = :id")
int atualizarStatus(@Param("id") Long id, @Param("status") String status);
```

2. **Suporte a Transações**
	- Deve ser usada dentro de um contexto transacional (geralmente fornecido por **`@Transactional`** no método ou classe).
- **Dica:** Quando não há necessidade de rollback, use **`@Transactional`** para garantir a execução.
3. **Retorna o Número de Linhas Afetadas**
	- Os métodos marcados com **`@Modifying`** geralmente retornam um inteiro que indica o número de registros alterados.
4.  **Compatível com SQL Nativo**
	- Pode ser combinado com **`nativeQuery = true`** para executar atualizações ou deleções usando SQL direto.


```
@Modifying
@Query(value = "DELETE FROM usuarios WHERE status = :status", nativeQuery = true)
int deletarUsuariosPorStatus(@Param("status") String status);
```


### **Vantagens**

- Permite executar operações diretas no banco de dados sem precisar carregar as entidades na memória.
- Útil para **operações em lote**, como alterar ou deletar vários registros de uma vez.

---

### **Cuidados**

1. **Requer Contexto Transacional:**
    - Certifique-se de que a operação esteja dentro de um bloco transacional para evitar inconsistências.
2. **Evitar Abuso:**
    - Use com moderação para não comprometer os benefícios do JPA, como gerenciamento automático do estado de entidades.

---

### **Resumo**

A anotação **`@Modifying`** é usada para operações que alteram dados diretamente no banco, como **UPDATE** ou **DELETE**, complementando **`@Query`** e fornecendo maior flexibilidade no uso do Spring Data JPA para manipulações específicas de banco de dados.