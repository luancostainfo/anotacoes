Para listar apenas os ids do containers locais usamos a flag -q

Com essa lógica podemos excluir todos os containers locais com o seguinte subcomando:

``docker rm $(docker ps -a -q)`` 

