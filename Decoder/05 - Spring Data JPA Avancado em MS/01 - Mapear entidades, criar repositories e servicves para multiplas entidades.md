- Configuração do banco de dados.
- Adição das dependências spring-data-jpa, lombok e mysql
- Criação da entidade Course
	- courseID
	- name
	- description
	- imageUrl
	- creationDate
	- lastUpdateDate
	- CourseStatus ( IN_PROGRESS, CONCLUDED )
	- CourseLEvel ( BEGINNER, INTERMEDIATE, ADVANCED)
	- UUID userInstructor

- Criação da entidade Module
	- moduleId
	- title
	- description
	- creationDate

- Criação da entidade Lesson
	- lessonId
	- title
	- description
	- videoUrl
	- creationDate

- Criação dos repositórios para cada entidade
- Criação dos serviços para cada entidade