
O Vue Router é a biblioteca oficial de roteamento do Vue.js, responsável por gerenciar as rotas (URLs) da aplicação e permitir navegação entre diferentes componentes e páginas. Ele possibilita:

1. **Definição de rotas**: Mapeia URLs para componentes específicos. Por exemplo, `/home` pode carregar o componente `Home.vue`.
2. **Navegação declarativa**: Permite usar a tag `<router-link>` para navegar entre páginas sem recarregar a página inteira (SPA – Single Page Application).
3. **Navegação programática**: Você pode navegar entre rotas via código, usando `this.$router.push()` ou `this.$router.replace()`.
4. **Parâmetros de rota**: Suporta rotas dinâmicas com parâmetros, como `/user/:id`, para carregar dados com base em variáveis.
5. **Guardiões de rota**: Permite adicionar lógica de controle antes de entrar ou sair de uma rota, como verificar autenticação.
6. **Aninhamento de rotas**: Suporta rotas filhas para representar layouts com componentes aninhados.
7. **Histórico**: Oferece dois modos de histórico: `hash` (usa `#` na URL) e `history` (usa a API do navegador para URLs mais limpas).

O Vue Router é essencial para criar SPAs estruturadas e com navegação fluida.


-------

1. vue add router
2. Definir rotas no router/index.js

```js
import { createRouter, createWebHashHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'about',
    // route level code-splitting
    // this generates a separate chunk (about.[hash].js) for this route
    // which is lazy-loaded when the route is visited.
    component: () => import(/* webpackChunkName: "about" */ '../views/AboutView.vue')
  },
  {
    path: '/servicos',
    name: 'servicos',
    component: () => import('../views/ServicosView.vue')
  }
]

const router = createRouter({
  history: createWebHashHistory(),
  routes
})

export default router

```
Utilizar RouterLink para fazer o link para o componente a ser carregado.
Utilizar o RouterView para injetar o componente quando determinada rota for acionada.

```vue
<template>
  <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link> | 
    <RouterLink :to="{name: 'servicos'}">Serviços</RouterLink>
  </nav>
  <router-view/>
</template>
```
