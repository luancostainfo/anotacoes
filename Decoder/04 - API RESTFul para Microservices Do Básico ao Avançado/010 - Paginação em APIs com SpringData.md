Implementar paginação em um projeto é importante porque:

1. **Melhora o desempenho**: Evita carregar grandes volumes de dados na memória ou na interface do usuário, reduzindo o uso de recursos do servidor e o tempo de resposta.
    
2. **Facilita a usabilidade**: Permite que os usuários naveguem pelos dados de forma mais organizada, sem serem sobrecarregados por informações excessivas.
    
3. **Reduz a carga na rede**: Minimiza o tamanho das respostas das requisições, tornando-as mais rápidas e eficientes, especialmente em sistemas com alta demanda.
    
4. **Escalabilidade**: Garante que o sistema possa lidar melhor com grandes volumes de dados à medida que cresce.
    
5. **Melhora a experiência do usuário**: Dados são apresentados de forma clara e gerenciável, evitando longos tempos de carregamento ou listas intermináveis.
    

Esses fatores tornam a paginação uma prática essencial em sistemas que manipulam grandes conjuntos de informações.

---

O primeiro passo é informar o atributo Pageable no método que será paginado.

O método findAll do SpringData tem uma sobrecarga que recebe esse Pageable e já faz a paginação. Esse método não retorna uma lista mas sim um Page.

Exemplo de como ficar a URL

page - Pagina
size - Elementos por pagina
sort - nomeDoAtributo, asc/desc

