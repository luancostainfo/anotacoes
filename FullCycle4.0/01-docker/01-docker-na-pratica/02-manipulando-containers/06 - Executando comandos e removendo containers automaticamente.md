# Executando Comandos e Autoremover Containers

- **Executando um Comando em um Container em Execução**:  
  Para executar um comando em um container que está em execução, use o comando:  
  `docker exec [nomedocontainer|id] comando`

ex: `docker exec mynginx ls`

- **Entrando no Container**:  
  Para acessar interativamente um container e abrir o terminal dentro dele, utilize:  
  `docker exec -i -t [nomedocontainer|id] bash`
Não é recomendado entrar num container no ambiente de produção, usamos isso mais em desenvolvimento.

- **Autoremover o Container Após a Execução**:  
  Para que um container se autoremova automaticamente após ser finalizado, basta adicionar a flag `--rm` ao comando `docker run`.  
  Exemplo:  
  `docker run --rm [nome-do-container]`
