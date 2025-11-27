# Sistema de Cadastro de Cursos

Este projeto integra uma **API REST segura com JWT** e uma **aplicação
Web utilizando Spring MVC e Thymeleaf**, permitindo gerenciamento
completo de cursos e autenticação de usuários.

------------------------------------------------------------------------

## Tecnologias Utilizadas

-   Java 24
-   Spring Boot
-   Spring MVC
-   Spring Security (JWT + AuthenticationManager)
-   JPA / Hibernate
-   Thymeleaf
-   Banco H2

------------------------------------------------------------------------

## Autenticação com JWT

Todas as rotas iniciadas em `/api/**` são protegidas e exigem um token
JWT.\
A única rota pública é:

    POST /api/auth/login

### Exemplo de Login

``` json
{
  "username": "admin",
  "password": "admin"
}
```

**Resposta esperada (token JWT):**

    eyJh...<TOKEN>...

Utilização do token nas requisições:

    Authorization: Bearer <SEU_TOKEN_AQUI>

------------------------------------------------------------------------

## Documentação da API de Cursos

### Listar todos os cursos

    GET /api/cursos
    Authorization: Bearer <TOKEN>

------------------------------------------------------------------------

### Criar curso (requer ROLE_ADMIN)

    POST /api/cursos
    Authorization: Bearer <TOKEN>
    Content-Type: application/json

**Body:**

``` json
{
  "nome": "Curso de Java",
  "descricao": "Aprendendo Spring Boot",
  "duracao": 40,
  "professor": "Stefany Sampaio",
  "categoria": "Programação",
  "preco": 199.90
}
```

------------------------------------------------------------------------

### Atualizar curso (requer ROLE_ADMIN)

    PUT /api/cursos/{id}
    Authorization: Bearer <TOKEN>
    Content-Type: application/json

**Body:**

``` json
{
  "nome": "Curso de Java Avançado",
  "descricao": "Atualizado",
  "duracao": 50,
  "professor": "Stefany Sampaio",
  "categoria": "Programação",
  "preco": 249.90
}
```

------------------------------------------------------------------------

### Excluir curso (requer ROLE_ADMIN)

    DELETE /api/cursos/{id}
    Authorization: Bearer <TOKEN>

------------------------------------------------------------------------

## Interface Web Administrativa

O projeto conta também com uma interface administrativa acessada via
navegador.

Acesso ao login:

    http://localhost:8080/login

Página administrativa após autenticação:

    http://localhost:8080/admin

------------------------------------------------------------------------

## Estrutura de Permissões (Roles)

  ID   NAME
  ---- ------------
  1    ROLE_ADMIN
  2    ROLE_USER

------------------------------------------------------------------------

## Como Executar o Projeto

1.  Clone o repositório\
2.  Ajuste o arquivo `application.properties`, caso necessário\
3.  Execute o comando:

```{=html}
<!-- -->
```
    ./mvnw spring-boot:run

4.  Acesse a API e o painel administrativo pelo navegador.

------------------------------------------------------------------------

Este documento apresenta uma visão clara e organizada para facilitar o
uso e manutenção do projeto.
