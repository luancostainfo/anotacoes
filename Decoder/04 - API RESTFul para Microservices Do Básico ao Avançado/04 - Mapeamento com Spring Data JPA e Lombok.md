# Mapeamento com Spring Data JPA e Lombok

## Desativamos temporariamente o flyway e usaremos incialmente a geração de esquema automática.

```properties
spring.application.name=authuser  
server.port=8080  
  
# JPA  
spring.jpa.show-sql=true  
spring.jpa.database=mysql  
spring.jpa.open-in-view=false  
spring.jpa.generate-ddl=true  
spring.jpa.hibernate.ddl-auto=update  
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect  
  
# Datasource Config  
spring.datasource.url=jdbc:mysql://localhost/ead-authuser?createDatabaseIfNotExist=true&serverTimezone=UTC  
spring.datasource.username=root  
spring.datasource.password=root  
  
# Flyway temp config  
spring.flyway.enabled=false
```

## Mapeamento da entidade User.

```java
@Getter  
@Setter  
@Entity  
public class User {    
    
    @Id  
    @GeneratedValue(strategy = GenerationType.AUTO)  
    private UUID uuid;  
  
    @Column(nullable = false, unique = true, length = 50)  
    private String username;  
  
    @Column(nullable = false, unique = true, length = 50)  
    private String email;  
  
    @Column(nullable = false, length = 255)  
    private String password;  
  
    @Column(nullable = false, length = 150)  
    private String fullName;  
  
    @Column(nullable = false)  
    @Enumerated(EnumType.STRING)  
    private UserStatus userStatus;  
  
    @Column(nullable = false)  
    @Enumerated(EnumType.STRING)  
    private UserType userType;  
  
    @Column(length = 20)  
    private String phoneNumber;  
  
    @Column(length = 20)  
    private String cpf;  
  
    @Column(length = 255)  
    private String imageUrl;  
  
    @Column(nullable = false)  
    private LocalDateTime creationDate;  
  
    @Column(nullable = false)  
    private LocalDateTime lastUpdateDate;  
    
    @PrePersist    
public void prePersist() {    
        this.uuid = UUID.randomUUID();    
    }  
  
    @Override  
    public boolean equals(Object o) {  
        if (this == o) return true;  
        if (o == null || getClass() != o.getClass()) return false;  
  
        User user = (User) o;  
        return uuid.equals(user.uuid);  
    }  
  
    @Override  
    public int hashCode() {  
        return uuid.hashCode();  
    }  
}
```

```java
public enum UserStatus {  
    ACTIVE,  
    BLOCKED  
}
```

```java
public enum UserType {  
    ADMIN,  
    STUDENT,  
    INSTRUCTOR  
}
```

## Criação do repositório JPA.

```java
  
public interface UserRepository extends JpaRepository<User, Long> {  
}
```

## Criação da service

```java
@RequiredArgsConstructor  
@Service  
public class UserService {  
  
    private final UserRepository userRepository;  
      
}
```