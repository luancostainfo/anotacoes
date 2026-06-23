
As **propriedades computadas** (ou **computed properties**) no Vue.js são usadas para calcular e retornar valores com base nos dados reativos do componente, de forma eficiente e reutilizável. Diferente de métodos, as propriedades computadas são **memorizadas** (ou **cacheadas**), o que significa que seus resultados são armazenados em cache e só são recalculados quando as dependências (dados reativos) mudam.

### Características das Propriedades Computadas:

1. **Memorização**: O valor de uma propriedade computada é armazenado em cache e só será recalculado quando seus dados dependentes forem alterados.
2. **Declaração simples**: São declaradas como funções que retornam o valor calculado.
3. **Reatividade**: Sempre que os dados utilizados na propriedade computada forem alterados, ela será automaticamente atualizada.

### Exemplo Simples:

```vue
<template>
  <div>
    <h2>Exemplo de Propriedade Computada</h2>
    <p>Nome completo: {{ nomeCompleto }}</p>

    <input v-model="nome" placeholder="Nome" />
    <input v-model="sobrenome" placeholder="Sobrenome" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      nome: 'João',
      sobrenome: 'Silva'
    };
  },
  computed: {
    nomeCompleto() {
      return `${this.nome} ${this.sobrenome}`;
    }
  }
};
</script>

```

### Explicação do exemplo:

- **Data**: Temos dois campos de dados reativos: `nome` e `sobrenome`.
- **Propriedade Computada (`nomeCompleto`)**: Calcula dinamicamente o nome completo, concatenando o `nome` e o `sobrenome`. Sempre que um dos dois valores mudar, a propriedade computada será atualizada automaticamente.
- A principal vantagem da `computed` é que o Vue só irá recalcular o valor de `nomeCompleto` quando `nome` ou `sobrenome` forem alterados, melhorando a performance em comparação a métodos que executariam a cada renderização.

### Diferença entre `computed` e `methods`:

- **`computed`**: O valor é **memorizado**. Ele só será recalculado quando os dados reativos de que depende mudarem. Ideal para operações de processamento de dados que dependem de mudanças em variáveis reativas.
- **`methods`**: Executa a função sempre que é chamado. Não guarda o valor em cache, portanto, a função será reexecutada a cada renderização.

#### Exemplo comparativo:

```vue
<template>
  <div>
    <!-- Propriedade Computada -->
    <p>Nome completo (computed): {{ nomeCompleto }}</p>

    <!-- Método -->
    <p>Nome completo (method): {{ getNomeCompleto() }}</p>

    <input v-model="nome" placeholder="Nome" />
    <input v-model="sobrenome" placeholder="Sobrenome" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      nome: 'João',
      sobrenome: 'Silva'
    };
  },
  computed: {
    nomeCompleto() {
      return `${this.nome} ${this.sobrenome}`;
    }
  },
  methods: {
    getNomeCompleto() {
      return `${this.nome} ${this.sobrenome}`;
    }
  }
};
</script>

```

Nesse caso, tanto a propriedade computada quanto o método retornam o mesmo valor. A diferença é que a propriedade computada é armazenada em cache e só será recalculada quando os valores `nome` ou `sobrenome` mudarem, enquanto o método `getNomeCompleto()` será reexecutado a cada vez que o componente for re-renderizado.

### Conclusão:

As propriedades computadas são ideais para transformar ou processar dados reativos com eficiência, oferecendo uma maneira simples de criar valores derivados que mudam de forma automática e eficiente. Elas são preferíveis aos métodos quando o valor precisa ser atualizado com base em alterações de dados e o valor processado deve ser reaproveitado em várias partes da interface.