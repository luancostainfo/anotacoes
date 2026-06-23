# Gerenciamento de Containers no Docker

- **Removendo um Container**:  
  Para remover um container, utilize o comando:  
  `docker rm [id-do-container]` ou `docker rm [nome-do-container]`  
  > O container precisa estar parado ou finalizado para ser removido.

- **Parando a Execução de um Container**:  
  Para interromper a execução de um container, utilize:  
  `docker stop [id-do-container]` ou `docker stop [nome-do-container]`

- **Executando um Container Existente**:  
  Para reiniciar um container que já foi criado e está parado, utilize:  
  `docker start [id-do-container]` ou `docker start [nome-do-container]`

- **Removendo um Container em Execução**:  
  Para excluir um container que ainda está em execução, utilize a flag `-f` (forçar):  
  `docker rm -f [id-do-container]` ou `docker rm -f [nome-do-container]`  
  > Isso interrompe o container automaticamente antes de removê-lo.
