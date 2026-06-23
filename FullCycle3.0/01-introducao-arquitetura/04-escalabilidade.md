# Escalabilidade de Sistemas

## 1. O que é Escalabilidade?

Escalabilidade é a capacidade de um sistema continuar funcionando bem mesmo quando aumenta o número de pessoas usando, os dados ou as tarefas que ele precisa fazer.

### Escalabilidade vs Performance

- **Performance** é a velocidade com que o sistema responde.
    
- **Escalabilidade** é a capacidade de manter essa velocidade mesmo com mais pessoas usando ao mesmo tempo.
    

Um sistema pode ser rápido com poucos usuários, mas ficar lento com muitos acessos se não for escalável.

### Tipos de Escalabilidade

- **Vertical (scale-up)**: melhorar o computador atual (colocar mais memória ou processador).
    
- **Horizontal (scale-out)**: usar mais computadores ao mesmo tempo, dividindo o trabalho.
    

> Escalar bem é garantir que o sistema continue rápido mesmo quando muita gente usa.

---

## 2. Como Escalar Aplicações: O que Observar

Escalar um sistema envolve mais do que duplicar máquinas. É preciso pensar em como ele foi construído.

### Coisas importantes:

- **Descentralizar dados**: evite depender de um só banco de dados.
    
- **Dividir a aplicação**: usar microsserviços ou APIs para que cada parte funcione separadamente.
    
- **Arquitetura sem estado (stateless)**: o sistema não deve guardar dados dos usuários na memória do servidor. Assim, qualquer servidor pode atender o usuário.
    
- **Disco efêmero**: arquivos salvos no servidor podem se perder. É melhor usar um serviço externo, como o Google Drive, mas para sistemas. Amazon S3
    
- **Separar o que é arquivo estático**: imagens, vídeos e arquivos devem ser enviados por serviços especializados (como CDNs).
    
- **Cache centralizado**: armazenar dados temporários em lugares como Redis, para todos os servidores acessarem.
    
- **Sessões centralizadas**: guardar o login do usuário em um local comum, e não em apenas um servidor.
    
- **Upload e gravação de arquivos**: guardar arquivos em serviços próprios para isso (como buckets), não no servidor.
    

> Para escalar bem, o sistema precisa ser planejado para funcionar com várias partes trabalhando juntas.

---

## 3. Como Escalar o Banco de Dados

Os bancos de dados também precisam acompanhar o crescimento da aplicação. Algumas estratégias para isso:

- **Replicação**: ter cópias do banco só para leitura, assim vários acessos podem ser feitos ao mesmo tempo.
    
- **Sharding**: dividir os dados em diferentes bancos, por exemplo, por região ou tipo de cliente.
    
- **Cache de consultas**: guardar resultados de buscas que são feitas com frequência.
    
- **Usar bancos NoSQL**: bancos como MongoDB ou Cassandra são melhores para dividir dados entre servidores.
    
- **Melhorar as consultas e os índices**: escrever buscas de forma eficiente ajuda muito na velocidade.
    

> Escalar um banco de dados exige atenção para que os dados não se percam ou fiquem confusos.

---

## 4. O Que é Proxy Reverso?

O **proxy reverso** é um servidor que recebe os pedidos dos usuários e escolhe qual servidor da aplicação vai responder.

### Vantagens:

- **Balanceamento de carga**: distribui o trabalho entre vários servidores.
- **Cache de conteúdo**: guarda respostas para não repetir o trabalho.
- **Segurança**: esconde os detalhes do servidor e aplica regras de proteção.
- **Conexões seguras**: cuida dos certificados HTTPS, deixando o sistema mais leve.
### Exemplos:

- Nginx
- HAProxy
- Traefik
- Balanceadores da AWS

> O proxy reverso é muito usado em sistemas grandes para deixar tudo mais organizado, seguro e rápido.

---

## Conclusão

Escalar um sistema envolve planejamento e organização. Não basta só aumentar a máquina — é preciso dividir as tarefas, usar bons serviços de armazenamento e garantir que tudo funcione bem mesmo com milhares de usuários. Com uma boa estrutura, o sistema continua funcionando de forma rápida e segura.

---

📘 **Para aprender mais:**

- Livro "The Art of Scalability"
    
- Leia sobre Nginx e HAProxy
    
- Pesquise sobre microsserviços e sistemas distribuídos