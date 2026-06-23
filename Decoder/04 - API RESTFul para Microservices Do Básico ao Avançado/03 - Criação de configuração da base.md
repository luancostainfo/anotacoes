# Criação de configuração da base

## Adicionar dependências do mysql, spring-data-jpa, flyway e lombok

```xml
<dependency>  
    <groupId>org.flywaydb</groupId>  
    <artifactId>flyway-core</artifactId>  
</dependency>  
<dependency>  
    <groupId>org.springframework.boot</groupId>  
    <artifactId>spring-boot-starter-data-jpa</artifactId>  
</dependency>  
<dependency>  
    <groupId>com.mysql</groupId>  
    <artifactId>mysql-connector-j</artifactId>  
    <version>8.0.33</version>  
    <scope>runtime</scope>  
</dependency>  
<dependency>  
    <groupId>org.projectlombok</groupId>  
    <artifactId>lombok</artifactId>  
    <scope>annotationProcessor</scope>  
</dependency>
```


## Configurar banco de dados
```properties
spring.application.name=authuser  
server.port=8080  
  
# JPA  
spring.jpa.show-sql=true  
spring.jpa.database=mysql  
  
# Datasource Config  
spring.datasource.url=jdbc:mysql://localhost/ead-authuser?createDatabaseIfNotExists=true&serverTimezone=UTC  
spring.datasource.username=root  
spring.datasource.password=root
```

