No Vue.js, há duas formas principais de aplicar estilos CSS aos componentes: **Scoped CSS** e **Global CSS**. Essas abordagens diferem em como os estilos são aplicados e no escopo em que eles afetam os elementos dentro da aplicação.

### Scoped CSS (Estilos com Escopo)

O **Scoped CSS** no Vue.js permite que você aplique estilos que sejam restritos a um único componente, ou seja, os estilos só afetam o componente em que foram definidos, sem interferir nos outros. Isso é útil para evitar conflitos de estilos entre diferentes componentes da aplicação.

#### Como funciona:

Para usar **Scoped CSS**, basta adicionar o atributo `scoped` à tag `<style>` no seu componente Vue:

```vue
<template>
  <div class="meu-componente">
    <h1>Olá, Vue.js!</h1>
  </div>
</template>

<style scoped>
.meu-componente {
  background-color: lightblue;
}

h1 {
  color: darkblue;
}
</style>

```

Nesse exemplo, o estilo aplicado ao elemento `h1` e à classe `.meu-componente` só será aplicado dentro deste componente específico. O Vue.js, por trás dos panos, adiciona identificadores únicos aos seletores CSS para garantir que eles não vazem para fora do escopo do componente.

#### Vantagens do Scoped CSS:

- **Isolamento de Estilos**: Evita que os estilos de um componente afetem outros, garantindo que cada componente tenha um estilo independente.
- **Manutenção**: Facilita a manutenção do código CSS, pois você sabe que cada estilo afeta apenas um componente específico.

#### Limitações:

- **Não afeta elementos filhos profundamente**: Os estilos com escopo não se aplicam a elementos de componentes filhos. Para isso, é necessário definir os estilos no componente filho ou usar global CSS.


### Global CSS (Estilos Globais)

O **Global CSS** no Vue.js refere-se a estilos que são aplicados a toda a aplicação, afetando todos os componentes e elementos, a menos que sejam substituídos por estilos locais ou específicos. Isso é útil para definir estilos padrão, como configurações de tipografia, cores e espaçamentos globais.

#### Como funciona:

Os estilos globais são definidos em arquivos de estilo que são importados diretamente na aplicação (geralmente em arquivos como `App.vue` ou em `main.js`), ou podem ser incluídos sem o atributo `scoped` dentro de qualquer componente Vue. Os estilos globais podem ser aplicados da seguinte maneira:

1. **No `App.vue`**:

```vue
<template>
  <div id="app">
    <MeuComponente />
  </div>
</template>

<style>
/* Estilos globais para toda a aplicação */
body {
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
}

h1 {
  color: darkgreen;
}
</style>

```

Neste exemplo, o estilo do `h1` e o estilo para o `body` serão aplicados globalmente a todos os componentes da aplicação.

2. **Arquivo CSS separado**:

Você também pode criar um arquivo CSS global, por exemplo, `styles.css`, e importá-lo no arquivo `main.js`:

```js
import './assets/styles.css';
```
No arquivo `styles.css`:

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
}

h1 {
  color: darkgreen;
}
```

#### Vantagens do Global CSS:

- **Consistência Visual**: É útil para definir estilos que devem ser aplicados consistentemente em toda a aplicação, como configurações de tipografia, cores principais, etc.
- **Facilidade de Compartilhamento**: Estilos globais permitem que você compartilhe regras de estilo entre vários componentes.

#### Limitações:

- **Riscos de Sobrescrita**: Como os estilos são aplicados globalmente, é possível que regras CSS globais interfiram ou sobrescrevam estilos locais de componentes.
- **Dificuldade na Manutenção**: Conforme o número de regras globais cresce, pode se tornar difícil manter o controle sobre quais componentes estão sendo afetados por quais estilos.

### Usar Scoped e Global CSS Juntos

Muitas vezes, uma combinação de **Scoped CSS** e **Global CSS** é utilizada para maximizar os benefícios de cada abordagem. Você pode usar **Scoped CSS** para estilos específicos de componentes e **Global CSS** para definir configurações gerais que se aplicam em toda a aplicação.

#### Exemplo de combinação:

```vue
<template>
  <div class="meu-componente">
    <h1>Componente com Scoped CSS</h1>
  </div>
</template>

<style scoped>
.meu-componente {
  background-color: lightblue;
}

h1 {
  color: darkblue;
}
</style>

<style>
/* Estilo global para todos os h2 na aplicação */
h2 {
  color: darkgreen;
}
</style>

```
Aqui, o componente tem **Scoped CSS** para o estilo `h1`, enquanto o estilo global afeta todos os elementos `h2` na aplicação.

### Resumo:

- **Scoped CSS**: Aplica estilos apenas ao componente onde foi definido, evitando conflitos e facilitando a manutenção de estilos localizados.
- **Global CSS**: Aplica estilos a toda a aplicação, sendo útil para definir regras globais que devem ser consistentes em todos os componentes.
- **Combinação**: É comum usar ambos para obter o melhor dos dois mundos: estilos globais para elementos compartilhados e Scoped CSS para personalizações locais.

A escolha entre **Scoped** ou **Global CSS** depende das necessidades da sua aplicação e da granularidade com que você deseja controlar o estilo de seus componentes.
