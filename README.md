# E-GUS API

API REST do sistema E-GUS, projeto acadêmico em equipe desenvolvido na graduação em Análise e Desenvolvimento de Sistemas (Senac SP). Projeto encerrado, sem deploy ativo.

## Tecnologias
Java 17, Spring Boot 3.5, Spring Data JPA, Spring Security, Bean Validation, PostgreSQL, RabbitMQ, Docker, Maven.

## Destaques técnicos
- Arquitetura em camadas (controller, service, repository, model, DTO)
- Padrão Strategy para autenticação por e-mail ou CPF e para cálculo de preço (padrão e promocional)
- Tratamento global de exceções
- Mensageria com RabbitMQ

## Como rodar
1. PostgreSQL local:
   docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=sua_senha -e POSTGRES_DB=egus postgres:16
2. Variáveis de ambiente: DB_USER, DB_PASSWORD e RABBITMQ_PASSWORD
3. Subir a aplicação:
   ./mvnw spring-boot:run
