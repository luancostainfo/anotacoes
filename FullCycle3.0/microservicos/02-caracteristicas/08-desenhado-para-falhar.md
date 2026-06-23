A **oitava característica** é **“Design for Failure”** (_Projetado para falhar_).

👉 **Resumo curto:**  
Em sistemas distribuídos, falhas **não são exceção, são regra**. Por isso, cada microserviço deve ser projetado para **lidar bem com erros**:

- Detectar e isolar falhas rapidamente;
    
- Usar **retry, timeout, circuit breaker** e fallback;
    
- Monitorar métricas de saúde (health checks);
    
- Garantir **resiliência** para que a falha de um serviço não derrube todo o sistema.
    

A ideia é aceitar que falhas acontecem e construir mecanismos que mantenham o sistema **degradado, mas funcionando**.