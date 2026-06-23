9 caracteristicas baseado no artigo do Martin Fowler

Componente é uma unidade do sistema que é substituível e atualizável.

Dá pra fazer o deploy independente desse componente

-----

👉 **Resumo curto:**  
Em vez de pensar em _bibliotecas_ (que são chamadas no mesmo processo e fortemente acopladas), os microserviços promovem a **componetização por serviços independentes**, que se comunicam entre si geralmente por meio de chamadas remotas (HTTP/REST, gRPC, mensageria, etc.).

Isso permite que cada serviço seja desenvolvido, implantado e escalado de forma **autônoma**, sem precisar recompilar ou redistribuir todo o sistema quando algo muda em apenas uma parte.