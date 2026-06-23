A **sexta característica** é **“Decentralized Data Management”** (_Gerenciamento descentralizado de dados_).

👉 **Resumo curto:**  
Cada microserviço deve **ter seu próprio banco de dados ou esquema**, não compartilhado diretamente com outros serviços.

- Isso evita acoplamento via banco de dados.
    
- Cada serviço é dono do seu **modelo de dados** e decide como armazenar (SQL, NoSQL, grafos etc.).
    
- A comunicação entre serviços acontece por **APIs**, nunca acessando o banco do outro diretamente.
    

Esse isolamento garante **independência e escalabilidade**, embora traga desafios como consistência distribuída e transações entre serviços.