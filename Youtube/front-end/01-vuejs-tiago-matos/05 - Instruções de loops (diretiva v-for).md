
A diretiva **`v-for`** no Vue.js é usada para iterar sobre arrays ou objetos, permitindo a renderização de uma lista de itens dinamicamente.
### Sintaxe básica:

```vue
<li v-for="item in items" :key="item.id">{{ item.nome }}</li>
```
### Como funciona:

- **`item in items`**: Itera sobre o array `items`, criando uma instância de `item` para cada elemento.
- **`:key="item.id"`**: O atributo `key` é importante para garantir que o Vue possa rastrear cada item de forma eficiente ao atualizar a lista.
	- O :key é um shortcut para v-bind:key
- O conteúdo dentro das tags é renderizado repetidamente para cada item do array.
### Exemplo simples:

```vue
<template>
  <ul>
    <li v-for="fruta in frutas" :key="fruta">{{ fruta }}</li>
  </ul>
</template>

<script>
export default {
  data() {
    return {
      frutas: ['Maçã', 'Banana', 'Laranja']
    };
  },
};
</script>

```

Aqui, o `v-for` renderiza uma lista de frutas com base no array `frutas`.