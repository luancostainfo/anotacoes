
# Exemplos de Vue Router

### 1. Instalação do Vue Router
Primeiro, instale o Vue Router:
```bash
npm install vue-router
```

### 2. Definindo as Rotas
Neste exemplo, mapeamos duas rotas para dois componentes diferentes.

- `Home.vue`
```vue
<template>
  <h1>Home Page</h1>
</template>
```

- `About.vue`
```vue
<template>
  <h1>About Page</h1>
</template>
```

Agora, configuramos o roteamento no arquivo `router/index.js`:

```js
import { createRouter, createWebHistory } from 'vue-router';
import Home from '../components/Home.vue';
import About from '../components/About.vue';

const routes = [
  { path: '/', component: Home },        // Rota para a página inicial
  { path: '/about', component: About }   // Rota para a página "About"
];

const router = createRouter({
  history: createWebHistory(),
  routes
});

export default router;
```

### 3. Navegação Declarativa com `<router-link>`
Use o componente `<router-link>` para criar links entre as rotas.

```vue
<template>
  <div>
    <nav>
      <router-link to="/">Home</router-link>
      <router-link to="/about">About</router-link>
    </nav>
    <router-view></router-view> <!-- Onde o componente da rota será renderizado -->
  </div>
</template>
```

- O `<router-view>` é um placeholder onde o componente correspondente à rota será exibido.

### 4. Navegação Programática
Você pode navegar programaticamente usando o objeto `$router`.

```vue
<template>
  <button @click="goToAbout">Go to About</button>
</template>

<script>
export default {
  methods: {
    goToAbout() {
      this.$router.push('/about'); // Navega para a página "About"
    }
  }
}
</script>
```

### 5. Rotas Dinâmicas com Parâmetros
Rotas dinâmicas permitem capturar variáveis da URL. Exemplo: `/user/:id`.

- `User.vue`
```vue
<template>
  <div>
    <h1>User ID: {{ $route.params.id }}</h1> <!-- Captura o parâmetro 'id' -->
  </div>
</template>
```

- Definindo a rota dinâmica no `router/index.js`:

```js
const routes = [
  { path: '/user/:id', component: User } // Exemplo de rota dinâmica
];
```

### 6. Guardiões de Rota
Você pode adicionar lógica antes de acessar uma rota. Um exemplo seria checar se o usuário está autenticado.

```js
const routes = [
  { 
    path: '/dashboard', 
    component: Dashboard,
    beforeEnter: (to, from, next) => {
      if (isAuthenticated()) {
        next(); // Permite a navegação
      } else {
        next('/login'); // Redireciona para a página de login
      }
    }
  }
];
```

### 7. Rotas Aninhadas
Defina rotas filhas dentro de uma rota pai.

- `UserProfile.vue` e `UserPosts.vue` são renderizados dentro do `User.vue`.

```js
const routes = [
  {
    path: '/user/:id', component: User,
    children: [
      { path: 'profile', component: UserProfile },
      { path: 'posts', component: UserPosts }
    ]
  }
];
```

No template do `User.vue`:

```vue
<template>
  <div>
    <h1>User {{ $route.params.id }}</h1>
    <router-link to="profile">Profile</router-link>
    <router-link to="posts">Posts</router-link>
    
    <router-view></router-view> <!-- Exibe o componente filho -->
  </div>
</template>
```
