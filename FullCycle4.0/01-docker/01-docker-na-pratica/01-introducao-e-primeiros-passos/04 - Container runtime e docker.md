
Um **container runtime** é o software responsável por executar containers, garantindo que eles sigam as especificações estabelecidas pela **Open Container Initiative (OCI)**, que é uma organização que define padrões abertos para a criação e execução de containers.

### Pontos-Chave:

1. **Função do Runtime**  
    Ele é quem "desempacota" o container e faz com que ele seja executado no sistema operacional.
2. **Padronização**  
    Como as especificações são padronizadas pela OCI, um container criado com essas regras pode rodar em diferentes runtimes sem problemas.
3. **Exemplos de Runtimes**
    - **Docker**: Um dos mais conhecidos e usados.
    - **Podman**: Alternativa ao Docker, com foco em segurança (não requer daemon).
    - **containerd**: Um runtime leve, usado internamente pelo Docker e Kubernetes.
    - **CRI-O**: Focado em Kubernetes, projetado para executar containers seguindo os padrões OCI.

Essa padronização torna os containers portáteis e garante que eles possam ser usados em qualquer ambiente que suporte runtimes compatíveis com OCI.


