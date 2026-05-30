# 🚀 Desafio CRUD de Usuários com Spring Boot

Este projeto é uma API RESTful para um sistema de gerenciamento de usuários (CRUD). O objetivo principal é demonstrar o uso do ecossistema Spring, boas práticas de arquitetura em camadas e manipulação de dados em memória.

## 🛠️ Tecnologias Utilizadas

* **Java 26** (OpenJDK)
* **Spring Boot 3.5**
* **Spring Data JPA** (Persistência de dados)
* **H2 Database** (Banco de dados em memória para testes rápidos)
* **Lombok** (Redução de código boilerplate com anotações como `@Data` e `@Builder`)
* **Apache Tomcat** (Servidor web embutido)

---

## 📐 Arquitetura do Projeto

O projeto está estruturado seguindo o padrão de camadas para garantir a separação de responsabilidades:

* **Controller (`infrastructure/controller`)**: Expõe os endpoints da API e gerencia as requisições HTTP.
* **Business/Service (`business`)**: Contém as regras de negócio e validações do sistema.
* **Repository (`infrastructure/repository`)**: Interface de comunicação direta com o banco de dados via Spring Data JPA.
* **Entity (`infrastructure/entitys`)**: Representação das tabelas do banco de dados.

---

## 🛣️ Endpoints da API

A URL base para todas as requisições é: `http://localhost:8080/usuario`

| Método | Endpoint | Descrição | Parâmetros / Corpo |
| :--- | :--- | :--- | :--- |
| **POST** | `/` | Salva um novo usuário | `@RequestBody` (JSON do usuário) |
| **GET** | `/` | Busca um usuário por e-mail | `@RequestParam String email` |
| **PUT** | `/` | Atualiza dados de um usuário | `@RequestParam Integer id` + `@RequestBody` |
| **DELETE** | `/` | Remove um usuário por e-mail | `@RequestParam String email` |

### Exemplo de JSON para Criação/Edição (`POST` / `PUT`):
```json
{
  "nome": "João Silva",
  "email": "joao@email.com"
}
