
Iniciamos um container **nginx** que expõe a porta **80**, mas não conseguimos acessá-la pelo host, pois a porta só está disponível internamente no container.

Para tornar a porta acessível no host, usamos a flag **`-p`** (publish). O primeiro argumento é a porta do **host** e o segundo é a porta exposta no **container**.

`docker run -p 8080:80 nginx`

Nesse exemplo, a porta **8080** no host é mapeada para a porta **80** no container.

Portas abaixo de **1024** (como a **80**) geralmente exigem permissões de **superusuário**. Por isso, em desenvolvimento é comum utilizar portas como **8080**, **3000**, etc. Já em produção, o uso de portas baixas é recomendado e permitido.