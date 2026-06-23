
No Vue.js, **eventos** são ações disparadas por interações do usuário, como cliques, digitação, ou submissão de formulários. Para manipular esses eventos, o Vue fornece a diretiva `v-on` (ou seu atalho `@`), que permite capturar eventos e executar métodos específicos quando esses eventos ocorrem.

### Como funcionam os eventos no Vue.js:

1. **Diretiva `v-on`:** Usada para ouvir eventos do DOM e executar métodos quando o evento ocorrer.
2. **Sintaxe abreviada:** A diretiva `v-on` pode ser abreviada para `@`. Por exemplo, `v-on:click` pode ser escrito como `@click`.
### Eventos Comuns e Exemplos:

#### 1. **Clique (`click`)**

Captura um clique de botão e chama um método.

```vue
<template>
  <div>
    <button @click="saudar">Clique aqui</button>
  </div>
</template>

<script>
export default {
  methods: {
    saudar() {
      alert('Olá, mundo!');
    }
  }
}
</script>

```

Nesse exemplo, o método `saudar` será chamado toda vez que o botão for clicado.

#### 2. **Evento de Entrada (`input`)**

Captura a entrada do usuário em um campo de texto.

```vue
<template>
  <div>
    <input type="text" @input="atualizarTexto" />
    <p>Texto: {{ texto }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      texto: ''
    };
  },
  methods: {
    atualizarTexto(event) {
      this.texto = event.target.value;
    }
  }
}
</script>

```

Nesse exemplo, o método `saudar` será chamado toda vez que o botão for clicado.

#### 2. **Evento de Entrada (`input`)**

Captura a entrada do usuário em um campo de texto.

```vue
<template>
  <div>
    <input type="text" @input="atualizarTexto" />
    <p>Texto: {{ texto }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      texto: ''
    };
  },
  methods: {
    atualizarTexto(event) {
      this.texto = event.target.value;
    }
  }
}
</script>

```

Aqui, o evento `@input` captura o valor inserido no campo e o método `atualizarTexto` atualiza a variável `texto` no `data`.

#### 3. **Submit (Formulário)**

Usado para capturar o envio de um formulário.

```vue
<template>
  <form @submit.prevent="enviarFormulario">
    <input type="text" v-model="nome" placeholder="Digite seu nome" />
    <button type="submit">Enviar</button>
  </form>
</template>

<script>
export default {
  data() {
    return {
      nome: ''
    };
  },
  methods: {
    enviarFormulario() {
      alert(`Formulário enviado por: ${this.nome}`);
    }
  }
}
</script>

```

Neste exemplo, o evento `@submit.prevent` captura o envio do formulário e impede o comportamento padrão (recarregar a página), executando o método `enviarFormulario`.

#### 4. **Eventos com parâmetros**

Você pode passar parâmetros ao método chamado no evento.

```vue
<template>
  <button @click="incrementar(5)">Adicionar 5</button>
</template>

<script>
export default {
  data() {
    return {
      contador: 0
    };
  },
  methods: {
    incrementar(valor) {
      this.contador += valor;
    }
  }
}
</script>

```

Neste caso, o método `incrementar` é chamado com o valor `5`, e isso será adicionado ao `contador`.

### Modificadores de Eventos

Vue oferece **modificadores** que ajustam o comportamento dos eventos:

- **`.prevent`**: Impede o comportamento padrão do evento.
    
    - Ex: `@submit.prevent="enviarFormulario"`
- **`.stop`**: Impede a propagação do evento para elementos pais.
    
    - Ex: `@click.stop="clicar"`
- **`.once`**: Garante que o evento será executado apenas uma vez.
    
    - Ex: `@click.once="executarUmaVez"`
- **`.capture`**: Usa o modo de captura para disparar o evento antes da propagação.
    
    - Ex: `@click.capture="capturarEvento"`

### Conclusão

Os eventos no Vue.js são essenciais para interagir com o usuário e manipular comportamentos do DOM. A diretiva `v-on` permite capturar eventos facilmente, e com a ajuda de modificadores, é possível ajustar esses eventos de maneira poderosa e eficiente.

### Exemplo em form

```vue
<template>
    <div class="form-container">
      <h1>Formulário de Contato</h1>
      
      <form @submit.prevent="enviarFormulario" @reset="resetarFormulario">
        <!-- Nome (Input com evento blur e keyup) -->
        <label for="nome">Nome:</label>
        <input 
          type="text" 
          id="nome" 
          v-model="form.nome" 
          @blur="validarNome"
          @keyup.enter="envioRapido"
          placeholder="Digite seu nome"
        />
        <p v-if="erros.nome" class="erro">{{ erros.nome }}</p>
        <br />
  
        <!-- Email (Input com evento input e focus) -->
        <label for="email">Email:</label>
        <input 
          type="email" 
          id="email" 
          v-model="form.email" 
          @input="validarEmail"
          @focus="focusEmail"
          placeholder="Digite seu email"
        />
        <p v-if="erros.email" class="erro">{{ erros.email }}</p>
        <br />
  
        <!-- Assunto (Select com evento change) -->
        <label for="assunto">Assunto:</label>
        <select id="assunto" v-model="form.assunto" @change="alterarAssunto">
          <option value="">Selecione</option>
          <option value="suporte">Suporte</option>
          <option value="vendas">Vendas</option>
          <option value="geral">Geral</option>
        </select>
        <p v-if="erros.assunto" class="erro">{{ erros.assunto }}</p>
        <br />
  
        <!-- Mensagem (Textarea com evento keyup) -->
        <label for="mensagem">Mensagem:</label>
        <textarea 
          id="mensagem" 
          v-model="form.mensagem" 
          @keyup="contarCaracteres"
          placeholder="Escreva sua mensagem"
        ></textarea>
        <p>Caracteres: {{ caracteresRestantes }}</p>
        <p v-if="erros.mensagem" class="erro">{{ erros.mensagem }}</p>
        <br />
  
        <!-- Botões -->
        <button type="submit">Enviar</button>
        <button type="reset">Limpar</button>
      </form>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        form: {
          nome: '',
          email: '',
          assunto: '',
          mensagem: ''
        },
        erros: {
          nome: '',
          email: '',
          assunto: '',
          mensagem: ''
        },
        caracteresMax: 200,
        caracteresRestantes: 200
      };
    },
    methods: {
      // Evento de enviar o formulário
      enviarFormulario() {
        if (this.validarFormulario()) {
          alert('Formulário enviado com sucesso!');
          this.resetarFormulario();
        }
      },
      // Resetar o formulário
      resetarFormulario() {
        this.form = {
          nome: '',
          email: '',
          assunto: '',
          mensagem: ''
        };
        this.erros = {};
        this.caracteresRestantes = this.caracteresMax;
      },
      // Validação do nome ao perder o foco (blur)
      validarNome() {
        if (!this.form.nome) {
          this.erros.nome = 'O nome é obrigatório.';
        } else {
          this.erros.nome = '';
        }
      },
      // Validação do email durante a digitação (input)
      validarEmail() {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(this.form.email)) {
          this.erros.email = 'Email inválido.';
        } else {
          this.erros.email = '';
        }
      },
      // Altera o assunto (change)
      alterarAssunto() {
        if (!this.form.assunto) {
          this.erros.assunto = 'Por favor, selecione um assunto.';
        } else {
          this.erros.assunto = '';
        }
      },
      // Contagem de caracteres para a mensagem (keyup)
      contarCaracteres() {
        this.caracteresRestantes = this.caracteresMax - this.form.mensagem.length;
        if (this.form.mensagem.length > this.caracteresMax) {
          this.erros.mensagem = 'Você excedeu o limite de caracteres.';
        } else {
          this.erros.mensagem = '';
        }
      },
      // Validação geral do formulário
      validarFormulario() {
        this.validarNome();
        this.validarEmail();
        this.alterarAssunto();
        this.contarCaracteres();
  
        return !this.erros.nome && !this.erros.email && !this.erros.assunto && !this.erros.mensagem;
      },
      // Focus no campo de email (focus)
      focusEmail() {
        console.log('Campo de email focado');
      },
      // Enviar o formulário rapidamente ao pressionar Enter (keyup.enter)
      envioRapido() {
        alert('Envio rápido! Pressionou Enter no campo de nome.');
      }
    }
  };
  </script>
  
  <style scoped>
  .form-container {
    width: 400px;
    margin: 0 auto;
    padding: 20px;
    background-color: #f9f9f9;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  }
  
  label {
    font-weight: bold;
    margin-top: 10px;
    display: block;
  }
  
  input,
  textarea,
  select {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    border: 1px solid #ccc;
    border-radius: 4px;
  }
  
  button {
    margin-top: 10px;
    padding: 10px 20px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
  
  button:hover {
    background-color: #45a049;
  }
  
  .erro {
    color: red;
    font-size: 0.9em;
  }
  </style>
  
```

### Explicação dos eventos usados no formulário:

1. **@submit.prevent="enviarFormulario"**: Impede o comportamento padrão de envio de formulário (recarregar a página) e chama a função `enviarFormulario` para processar os dados e realizar validações.
    
2. **@reset="resetarFormulario"**: Restaura os campos para seus valores iniciais, limpando o formulário e as mensagens de erro.
    
3. **@blur="validarNome"**: O evento `blur` é disparado quando o campo de nome perde o foco, e é usado para validar o campo.
    
4. **@keyup.enter="envioRapido"**: Detecta quando a tecla "Enter" é pressionada no campo de nome, permitindo um envio rápido.
    
5. **@input="validarEmail"**: O evento `input` é usado para validar o email conforme o usuário digita.
    
6. **@focus="focusEmail"**: O evento `focus` é disparado quando o campo de email recebe foco, útil para fazer ações como preencher automaticamente ou destacar o campo.
    
7. **@change="alterarAssunto"**: O evento `change` é acionado quando o usuário altera a seleção no campo de assunto.
    
8. **@keyup="contarCaracteres"**: O evento `keyup` é usado para contar o número de caracteres digitados no campo de mensagem e mostrar o número de caracteres restantes.
    

### Funcionalidades implementadas:

- Validação de campos (nome, email, assunto).
- Contagem de caracteres no campo de mensagem.
- Envio rápido ao pressionar "Enter" no campo de nome.
- Resetar formulário ao clicar no botão "Limpar".

Esse exemplo demonstra como diferentes eventos podem ser utilizados de forma eficiente em um formulário, controlando as interações do usuário e oferecendo feedback em tempo real.