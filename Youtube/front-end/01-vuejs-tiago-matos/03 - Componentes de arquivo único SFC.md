# Componentes de arquivo único SFC

1. Criar arquivo **MeuHeader.vue**

2. Definir tags template, script (onde ficarão todas as propriedades do componente) e style.
```vue.js
<template>
	<header class="main-header">
		Curso de Vue.js do Thiago Mattos
	</header>
</template>

<script>
	export default {
	}
</script>

<style scoped>
	.main-header {
		color: #fff;
		background-color: #000;
	}
</style>
```
3. Importar MainHeader no **App.vue** e declará-lo no objeto **components**.

```vue.js
<script>

import HelloWorld from './components/HelloWorld.vue'
import MainHeader from './components/MainHeader.vue';

export default {
	name: 'App',
	components: {
		HelloWorld,
		MainHeader
	}
}
</script>
```


**Dica:** Evite criar componentes com nome de tags HTML.