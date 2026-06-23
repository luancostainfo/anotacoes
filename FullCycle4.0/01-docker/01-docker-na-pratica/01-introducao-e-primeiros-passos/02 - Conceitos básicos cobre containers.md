
## O que são containers Docker

Um **container** no contexto do Docker é uma unidade leve e portátil que encapsula uma aplicação e todas as suas dependências (código, bibliotecas, e configurações) em um ambiente isolado. Ele funciona como uma instância de execução de uma **imagem Docker**, permitindo que aplicações rodem de forma consistente em diferentes ambientes.

Um container é como uma **caixa leve e portátil** que contém tudo o que uma aplicação precisa para rodar: o código, as bibliotecas e as configurações. Ele isola a aplicação do sistema operacional, garantindo que ela funcione de maneira consistente em qualquer máquina que tenha o Docker instalado.

Pense nele como uma pequena "máquina virtual", mas muito mais eficiente, porque usa os recursos do sistema operacional do host diretamente, em vez de criar um sistema operacional completo para cada aplicação. Isso torna os containers rápidos de criar, leves para rodar e fáceis de mover entre ambientes, como seu computador local, servidores ou na nuvem.

##  Principais Características dos Contêineres

1. **Imutabilidade**
   - Os contêineres são criados a partir de imagens que não podem ser alteradas. Toda modificação requer a criação de uma nova imagem, garantindo consistência e previsibilidade.

2. **Isolamento de processos e recursos computacionais**
   - Os contêineres operam de forma isolada, tanto em termos de processos quanto de recursos (CPU, memória, etc.), evitando interferências entre aplicações.

3. **Leves - Executados como um processo no sistema operacional**
   - Contêineres utilizam os recursos do sistema operacional anfitrião, funcionando como processos independentes, sem a sobrecarga de um sistema operacional completo.

4. **Utilizam os recursos do Kernel do SO - Sem necessidade de instalar outro SO**
   - O contêiner utiliza o kernel do sistema operacional do host, eliminando a necessidade de um kernel próprio, o que os torna mais eficientes.

   - **O contêiner é "enganado" pensando que tem um SO próprio**
     - Contêineres possuem uma visão virtualizada do sistema, acreditando que estão rodando em um ambiente isolado.

   - **A visibilidade dos processos é limitada aos processos gerados por ele**
     - Cada contêiner só consegue enxergar os processos que estão dentro dele, garantindo segurança e isolamento.

5. **Rápido de iniciar e ser removido ou parado - Sem necessidade de "boot"**
   - Como os contêineres não têm um sistema operacional completo, eles iniciam e são encerrados instantaneamente.

6. **Utilizam "imagens" (imutáveis) para serem executados - Similar a snapshots**
   - Contêineres são baseados em imagens que armazenam o estado inicial da aplicação e suas dependências, garantindo reprodutibilidade.

7. **Linux é rei**
   - O Linux domina o ecossistema de contêineres, sendo amplamente utilizado e suportado por ferramentas como Docker e Kubernetes.

8. **"Na minha máquina funciona"**
   - Contêineres ajudam a resolver problemas de inconsistência entre ambientes, já que a aplicação é empacotada junto com suas dependências, garantindo o mesmo comportamento em qualquer máquina ou servidor.
