O **Vuex** é uma **biblioteca de gerenciamento de estado** para aplicações Vue.js, criada para resolver o problema de compartilhamento de estados entre diferentes componentes de forma centralizada e previsível. Ele é inspirado pelo **Flux** e **Redux**, mas foi otimizado para funcionar perfeitamente com o ecossistema do Vue.js.

Em uma aplicação Vue.js, conforme ela cresce, pode se tornar difícil gerenciar o estado (dados) e garantir que todas as partes da aplicação tenham acesso a informações consistentes. O Vuex facilita esse gerenciamento, centralizando o estado em um **store** (armazenamento) e oferecendo maneiras padronizadas de ler e modificar os dados.

### 1. **Conceitos Fundamentais do Vuex**

No Vuex, o estado da aplicação é armazenado em um objeto central chamado **store**, e o Vuex gerencia como esse estado pode ser acessado e modificado. Ele segue princípios importantes:

#### a) **State** (Estado)

O **estado** é o objeto que contém os dados compartilhados da aplicação. Ele é único e centralizado em toda a aplicação, ou seja, todos os componentes que precisam desses dados podem acessar esse estado global.

#### b) **Getters**

Os **getters** são usados para acessar o estado do store de maneira reativa, semelhante às **propriedades computadas** no Vue. Eles funcionam como uma forma de derivar dados do estado ou processá-lo antes de ser exposto para os componentes.

#### c) **Mutations** (Mutações)

As **mutations** são a única maneira de modificar o estado no Vuex. Elas devem ser síncronas e são acionadas por eventos disparados na aplicação. Isso garante que todas as mudanças no estado possam ser rastreadas de maneira previsível.

#### d) **Actions**

As **actions** são similares às mutations, mas, ao contrário destas, elas podem ser **assíncronas** (por exemplo, para fazer chamadas de API). Elas são responsáveis por disparar mutations para modificar o estado.

#### e) **Modules**

O Vuex permite que o store seja dividido em **módulos** para facilitar a organização, especialmente em grandes aplicações. Cada módulo pode conter seu próprio estado, getters, mutations e actions, mas ainda faz parte do estado global.

---

### 2. **Como Funciona na Prática?**

O Vuex segue um fluxo unidirecional de dados. O fluxo de trabalho básico é o seguinte:

1. **State**: O estado contém os dados principais da aplicação.
2. **Getters**: Permitem que componentes acessem o estado de forma reativa.
3. **Actions**: Disparam tarefas assíncronas ou chamadas de API e, eventualmente, chamam mutations.
4. **Mutations**: São as únicas responsáveis por alterar o estado de maneira previsível.

---

### 3. **Exemplo Simples de Vuex**

Aqui está um exemplo simples de como você pode configurar o Vuex e utilizá-lo em uma aplicação Vue.js.

#### a) **Instalando o Vuex**

```bash
npm install vuex
```
#### b) **Configurando o Store**

```js
// store.js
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
    }
  },
  actions: {
    incrementar({ commit }) {
      commit('incrementar');
    },
    decrementar({ commit }) {
      commit('decrementar');
    }
  },
  getters: {
    valorContador(state) {
      return state.contador;
    }
  }
});

```

#### c) **Usando o Store em um Componente**

```vue
<template>
  <div>
    <p>Contador: {{ contador }}</p>
    <button @click="incrementar">Incrementar</button>
    <button @click="decrementar">Decrementar</button>
  </div>
</template>

<script>
import { mapGetters, mapActions } from 'vuex';

export default {
  computed: {
    ...mapGetters(['valorContador']), // Mapeia o getter 'valorContador' para 'contador'
    contador() {
      return this.valorContador; // Getter para acessar o estado do contador
    }
  },
  methods: {
    ...mapActions(['incrementar', 'decrementar']) // Mapeia as actions para os métodos do componente
  }
};
</script>

```

Neste exemplo:

- O **state** contém a variável `contador`, que é o estado compartilhado.
- As **mutations** são `incrementar` e `decrementar`, que atualizam o valor do `contador`.
- As **actions** disparam as mutations de forma reativa.
- O **getter** `valorContador` permite acessar o estado de forma reativa no componente.

#### d) **Integração com Vue**

Para integrar o Vuex com o Vue, você deve incluir o store na instância do Vue:

```js
import Vue from 'vue';
import App from './App.vue';
import store from './store';

new Vue({
  store,
  render: h => h(App)
}).$mount('#app');

```

### 4. **Por que Usar Vuex?**

O Vuex é particularmente útil em aplicações com muitos componentes que precisam compartilhar e manipular o estado da aplicação. Em aplicações simples, o uso de `props` e `events` para comunicação entre componentes pode ser suficiente. No entanto, à medida que a aplicação cresce e se torna mais complexa, a comunicação direta entre componentes pode se tornar difícil de gerenciar. É aí que o Vuex entra para simplificar esse processo.

### 5. **State Local vs Global**

- O **estado local** é o estado específico de cada componente. Ele pode ser definido diretamente dentro do componente Vue.
    
- O **estado global** gerenciado pelo Vuex permite que o estado seja compartilhado por todos os componentes da aplicação. Isso facilita a coordenação de dados e eventos em grandes aplicações.

### 6. **Vuex Devtools**

O Vuex também se integra bem com as **Vue Devtools**, uma extensão para navegadores que permite inspecionar o estado global, as mutations e ações em tempo real, facilitando o processo de depuração.

### 7. **Modularização no Vuex**

Para grandes aplicações, você pode dividir seu store em módulos para organizar melhor o código:

```js
const moduleA = {
  state: { contador: 0 },
  mutations: { incrementar(state) { state.contador++ } }
};

const store = new Vuex.Store({
  modules: {
    a: moduleA
  }
});

```

Neste caso, o estado e as mutations relacionadas ao módulo A ficam encapsuladas em um módulo separado, mas ainda fazem parte do store global.

### 8. **Conclusão**

O **Vuex** é uma poderosa solução para gerenciamento de estado em aplicações Vue.js, especialmente à medida que sua aplicação cresce e a comunicação entre componentes se torna mais complexa. Ele oferece uma maneira previsível e centralizada de gerenciar o estado global da aplicação, tornando o desenvolvimento mais organizado e fácil de depurar.

Se você está trabalhando com uma aplicação Vue.js com muitos componentes que precisam compartilhar dados, o Vuex pode ajudar a reduzir a complexidade e manter o estado da aplicação consistente e gerenciável.


-------

### Exemplo da aula

Definindo objeto no state da store.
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
  },
  actions: {
  },
  modules: {
  }
})

```

Acessando o objeto definido no state da store.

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
        
    }
}
</script>
<style scoped>
    
</style>
```

