# Attach e Detach no Docker

- **Modo Attach**:  
  Permite que você veja a saída e interaja diretamente com o container no terminal ao executá-lo. É o comportamento padrão do `docker run`.  
  Exemplo:  
  `docker run ubuntu`

- **Modo Detach**:  
  Executa o container em segundo plano, sem vincular a saída ao terminal. Para ativá-lo, utilize a flag `-d`.  
  Exemplo:  
  `docker run -d ubuntu`

- **Reconectando ao Container (Attach)**:  
  Para se conectar novamente a um container em execução, utilize o comando:  
  `docker attach [id-do-container]`

> **Dica**: Para evitar que o terminal fique "preso" ao container, use `-it` no modo attach ou combine `-d` com `docker logs` para acompanhar a saída.

