
As **mutations** no Vuex são a **única maneira** de modificar o estado (state) no Vuex de maneira previsível e rastreável. Elas representam mudanças síncronas no estado da aplicação, e para cada mutation existe um evento que pode ser monitorado, o que facilita a depuração e o rastreamento de mudanças no estado global.

A principal característica das mutations é que elas precisam ser **síncronas**. A ideia é que, como a mudança é síncrona e imediatamente visível, você sempre sabe o que causou a mudança e em que ponto ela ocorreu, o que melhora a previsibilidade e facilita o debugging.

### 1. **Estrutura de uma Mutation**

Uma mutation é, essencialmente, uma função que aceita dois parâmetros:

- **state**: O estado atual do Vuex.
- **payload** (opcional): Dados que são passados para modificar o estado.

Você nunca altera diretamente o estado fora de uma mutation. Para modificar o estado, você deve **cometer** (commit) uma mutation.

### 2. **Exemplo de Definição e Uso de Mutation**

Vamos ver como definir e usar mutations no Vuex.

#### a) Definindo uma Mutation

No exemplo a seguir, vamos criar uma mutation chamada `incrementar`, que aumenta o valor de `contador` em 1:

```js
// Definição do store no Vuex
const store = new Vuex.Store({
  state: {
    contador: 0
  },
  mutations: {
    // Mutation para incrementar o contador
    incrementar(state) {
      state.contador++;
    },
    // Mutation para modificar o contador com um valor específico (usando payload)
    setContador(state, valor) {
      state.contador = valor;
    }
  }
});

```

Aqui, `incrementar` e `setContador` são mutations que alteram o estado.

#### b) Cometendo (commit) uma Mutation

Para que uma mutation seja disparada e o estado modificado, você precisa usar o método `commit`. Por exemplo:


```js
// Cometendo uma mutation
store.commit('incrementar');  // Aumenta o contador em 1

store.commit('setContador', 10);  // Define o contador como 10

```

Neste caso:

- `store.commit('incrementar')` chama a mutation `incrementar`, que modifica diretamente o estado e aumenta o valor de `contador` em 1.
- `store.commit('setContador', 10)` chama a mutation `setContador` e passa o valor `10` como argumento para o payload, que altera o `contador` para 10.

### 3. **Payload nas Mutations**

Uma mutation pode receber um **payload** (dados extras) como argumento. O payload pode ser qualquer dado que a mutation precise para modificar o estado. Isso é útil quando você precisa de valores dinâmicos para alterar o estado.

No exemplo anterior, a mutation `setContador` recebe um `valor` como payload, que é passado quando cometemos a mutation.

Exemplo:

```js
store.commit('setContador', 5); // Define o contador como 5
```

### 4. **Melhores Práticas**

- **Mantenha as mutations simples e focadas**: Cada mutation deve fazer apenas uma coisa específica. Isso torna o fluxo de dados fácil de seguir e depurar.
- **Use mutations apenas para mudanças síncronas**: Se você precisar de chamadas assíncronas (por exemplo, chamadas de API), utilize **actions** para lidar com a lógica assíncrona e depois cometa mutations dentro das actions.
- **Evite lógica complexa dentro das mutations**: As mutations devem ser funções puras e simples, que apenas modificam o estado sem lógica complexa. A lógica deve ficar nas **actions**.

### 5. **Exemplo Completo de Vuex com Mutations**

Aqui está um exemplo completo de como configurar mutations no Vuex e utilizá-las em um componente Vue:

#### a) Definindo o Store

```js
import Vue from 'vue';
import Vuex from 'vuex';

Vue.use(Vuex);

export default new Vuex.Store({
  state: {
    contador: 0
  },
  mutations: {
    incrementar(state) {
      state.contador++;
    },
    decrementar(state) {
      state.contador--;
    },
    setContador(state, valor) {
      state.contador = valor;
    }
  }
});


```

#### b) Usando as Mutations no Componente

```vue
<template>
  <div>
    <p>Contador: {{ contador }}</p>
    <button @click="incrementar">Incrementar</button>
    <button @click="decrementar">Decrementar</button>
    <button @click="setarContador(10)">Setar Contador para 10</button>
  </div>
</template>

<script>
import { mapState, mapMutations } from 'vuex';

export default {
  computed: {
    // Mapeia o estado do contador para o componente
    ...mapState(['contador'])
  },
  methods: {
    // Mapeia as mutations para métodos do componente
    ...mapMutations(['incrementar', 'decrementar', 'setContador']),
    setarContador(valor) {
      this.setContador(valor);
    }
  }
};
</script>

```

Neste exemplo, o componente utiliza as mutations para incrementar, decrementar e definir o valor do `contador`:

- O `contador` é acessado através de `mapState`.
- As mutations `incrementar`, `decrementar` e `setContador` são disparadas no clique dos botões usando `mapMutations`.

---

### 6. **Resumo**

- **Mutations** são a única forma de modificar o estado no Vuex.
- Elas são **síncronas** e devem ser simples e diretas.
- Para alterar o estado, usamos o método `commit` para disparar mutations.
- Elas podem receber **payloads** para modificar o estado com dados dinâmicos.

As mutations, junto com **actions** e **getters**, fazem parte da arquitetura central do Vuex e ajudam a manter o estado global da aplicação previsível e rastreável.


------------
### Exemplo de Aula

Para invocar uma mutation fazemos o seguinte:

O primeiro parâmetro é o nome da mutation, o segundo é o valor a ser atualizado


```js
import { createStore } from 'vuex'

export default createStore({
  state: {
    usuario: {
      nome: 'Luan da Costa Silva'
    }
  },
  getters: {
  },
  mutations: {
    storeUser(state, data) {
      state.usuario = data;
      console.log('Logando storeUser', state, data);
    } 
  },
  actions: {
  },
  modules: {
  }
})
```
```vue
<template>
    <div>
        <h1>Serviços</h1>
        {{ $store.state.usuario }}
    </div>
</template>
<script>
export default {
    created() {
        console.log(this.$store.state.usuario);
        this.$store.commit('storeUser', { nome: 'Mirelle Alves '})
    }
}
</script>
<style scoped>
    
</style>
```