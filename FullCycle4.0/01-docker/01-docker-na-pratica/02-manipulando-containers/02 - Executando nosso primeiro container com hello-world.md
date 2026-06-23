O comando `docker run` é utilizado para executar um container baseado em uma imagem.

Ao executar `docker run nome-da-imagem`, o Docker verifica se a imagem especificada está disponível localmente. Caso contrário, ele busca a imagem no registry padrão, que é o **Docker Hub** (docker.io).

No caso da imagem `hello-world`, sua execução consiste em rodar um pequeno arquivo binário que simplesmente imprime uma mensagem no console. Após a impressão, o container encerra automaticamente sua execução.

Por outro lado, imagens como a do **nginx** têm um comportamento diferente. Ao iniciar o container com base nessa imagem, o processo principal (entry point) do nginx continua em execução, o que mantém o container ativo. Um container só permanece em execução enquanto o processo principal não for finalizado.

Para gerenciar containers, os seguintes comandos podem ser usados:

- `docker ps`: lista apenas os containers que estão em execução no momento.
- `docker ps -a`: lista todos os containers, incluindo os que já foram encerrados.