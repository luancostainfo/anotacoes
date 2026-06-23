
- Criado em 2013 por uma empresa chamada doCloud (PaaS) para uso interno - Concorrente da Heroku
- Docker Engine passou a ser opensource
- Com a popularização da ferramenta, a dotCloud foi renomeada para Docker Inc.
- Docker CE / Engine é diferente do Docker Desktop (produto da Docker Inc)
- Docker utiliza os recursos do Linux e outro componentes.
	- Ferramenta 360: Gerenciamento de containers, rede e disco, além da criação de build de imagens
	- Trabalha no formato cliente-servidor.
	- Deamon acaba se tornando um ponto único de falha (SPoF)
		- Root vs rootless