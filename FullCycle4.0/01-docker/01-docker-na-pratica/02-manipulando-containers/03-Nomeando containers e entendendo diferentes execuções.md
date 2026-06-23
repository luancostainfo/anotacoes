# Containers no Docker

- **Identificação do Container**:  
  Todo container possui um nome e um ID únicos. Caso você não forneça um nome específico, o Docker atribui um nome gerado automaticamente.

- **Criação de Novos Containers**:  
  Toda vez que você executa o comando `docker run`, o Docker cria um novo container, mesmo que já exista outro container criado a partir da mesma imagem.

- **Atribuindo um Nome ao Container**:  
  Para definir um nome personalizado ao criar um container, use a flag `--name=nome-do-container` antes do nome da imagem. Exemplo:  
```bash
docker run --name=meu-container nginx
```

- **Executando Comandos no Container**:  
  Você pode especificar um comando logo após o nome da imagem. Esse comando será executado dentro do container. Exemplo prático:
```bash
docker run --name=meu-container ubuntu echo "Hello from Ubuntu!"
```
Neste exemplo, o Docker cria um container baseado na imagem `ubuntu` e executa o comando `echo "Hello from Ubuntu!"`. Após a execução do comando, o container é finalizado.

- **Executando um Container de Forma Interativa**:  
  Para abrir um terminal interativo dentro do container, use a flag `-it`. Por exemplo:
```bash
docker run -it --name=meu-container ubuntu bash
```
Esse comando inicia um container baseado na imagem `ubuntu` e abre um terminal interativo com acesso ao shell `bash`.