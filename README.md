# API Spring Boot 3 com JWT e H2 (Java 21)

Esta é uma API desenvolvida com **Spring Boot 3** e **Java 21**, demonstrando como implementar autenticação baseada em **JWT (JSON Web Token)** utilizando **Spring Security 6**.  
O projeto também usa **H2 Database** como banco em memória, ideal para testes e desenvolvimento rápido.

O objetivo é fornecer um exemplo simples e funcional de:
- Login com senha criptografada
- Geração de token JWT com expiração e roles
- Proteção de rotas com filtros de autenticação
- Controle de acesso baseado em perfis
- Persistência em banco H2
- Estrutura limpa e fácil de entender

---

## Tecnologias

- **Java 21 (LTS)**
- Spring Boot 3.x
- Spring Security 6
- JWT
- Spring Data JPA
- H2 Database

---

## Endpoints

| Método | Rota        | Descrição                     |
|--------|-------------|-------------------------------|
| POST   | /login      | Autenticação e geração de JWT |
| GET    | /users      | Acesso para USERS e MANAGERS  |
| GET    | /managers   | Acesso apenas para MANAGERS   |
| GET    | /           | Mensagem de boas-vindas       |

---

## Exemplo de Login

### Requisição
```json
{
  "username": "admin",
  "password": "123456"
}
