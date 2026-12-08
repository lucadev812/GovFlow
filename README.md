# GovFlow

API REST para gestão de contratos públicos. Centraliza contratos, fornecedores, categorias e usuários, com autenticação JWT e controle de acesso por perfil.

Interface web: [govflow-web](https://github.com/lucadev812/govflow-web)

## Funcionalidades

- CRUD de contratos, fornecedores, categorias e usuários
- Autenticação com JWT e perfis `ADMIN` e `GESTOR`
- Validação dos dados e das regras de negócio (a data final não pode ser anterior à inicial, e o valor deve ser positivo)
- Tratamento global de exceções
- Migrations versionadas com Flyway
- Testes unitários dos serviços com JUnit e Mockito
- Documentação com Swagger/OpenAPI

## Tecnologias

Java 21, Spring Boot 4, Spring Security, Spring Data JPA, PostgreSQL 16, Flyway, JJWT, Lombok, springdoc-openapi, JUnit, Mockito, Maven e Docker.

## Como executar

Você precisa de Git e Docker com Docker Compose.

1. Clone o repositório:

   ```bash
   git clone https://github.com/lucadev812/GovFlow.git
   cd GovFlow
   ```

2. Crie um arquivo `.env` na raiz:

   ```env
   POSTGRES_DB=govflow
   POSTGRES_USER=govflow
   POSTGRES_PASSWORD=troque-esta-senha
   JWT_SECRET=troque-por-um-texto-aleatorio-com-32-caracteres-ou-mais
   JWT_EXPIRATION=86400000
   ```

3. Suba a API e o banco:

   ```bash
   docker compose up --build -d
   ```

4. Crie o primeiro administrador. Troque o e-mail e a senha antes de executar:

   ```bash
   docker compose exec postgres psql -U govflow -d govflow -c "CREATE EXTENSION IF NOT EXISTS pgcrypto; INSERT INTO usuarios (nome, email, senha, role) VALUES ('Admin', 'admin@example.com', crypt('troque-esta-senha', gen_salt('bf', 10)), 'ADMIN');"
   ```

A API fica em `http://localhost:8080` e o Swagger em `http://localhost:8080/swagger-ui.html`.

## Autenticação

Faça login para receber o token:

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "senha": "troque-esta-senha"}'
```

Envie o token nas demais requisições, no cabeçalho `Authorization: Bearer <token>`.

## Endpoints

| Recurso | Rota | Acesso |
| --- | --- | --- |
| Login | `POST /auth/login` | Público |
| Contratos | `/contratos` | ADMIN e GESTOR |
| Fornecedores | `/fornecedores` | ADMIN e GESTOR |
| Categorias | `/categorias` | ADMIN e GESTOR |
| Usuários | `/usuarios` | ADMIN |

Com exceção do login, cada recurso aceita `GET`, `GET /{id}`, `POST`, `PUT /{id}` e `DELETE /{id}`.

Há uma coleção do Postman em [`docs/GovFlow.postman_collection.json`](docs/GovFlow.postman_collection.json).

## Testes

Com o Java 21 instalado:

```bash
./mvnw test
```

## Estrutura

```text
src/main/java/com/govflow/gov/flow
├── config        Segurança, senhas e OpenAPI
├── controller    Endpoints REST
├── dto           Objetos de entrada e saída
├── entity        Entidades JPA
├── enums         Perfis e status
├── exception     Exceções e tratamento global
├── mapper        Conversão entre entidades e DTOs
├── repository    Acesso ao banco
├── security      JWT e autenticação
└── service       Regras de negócio
```

## Autor

Rubens Luca: [LinkedIn](https://www.linkedin.com/in/rubenslucadev/) | [GitHub](https://github.com/lucadev812)
