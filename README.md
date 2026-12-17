<p align="center">
  <img src="./front-end/public/icons/y-purple.webp" width="120" alt="Y Social Media">
</p>

<h1 align="center">Y Social Media</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-TypeScript-3178C6?logo=typescript&logoColor=white)
![stack](https://img.shields.io/badge/stack-Next.js-000000?logo=nextdotjs&logoColor=white)
![stack](https://img.shields.io/badge/stack-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![stack](https://img.shields.io/badge/stack-MySQL-4479A1?logo=mysql&logoColor=white)
![status](https://img.shields.io/badge/status-em%20desenvolvimento-DBAB09)

</p>

> Rede social full stack inspirada no X (Twitter): cadastro, login, perfil, publicações e comentários.

## Funcionalidades

- Cadastro e login de usuários
- Edição de perfil e biografia
- Criação e listagem de publicações
- Comentários em publicações
- Página de perfil com as publicações do usuário

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | Next.js 14, React 18, TypeScript |
| Back-end | Java 17, Spring Boot 3, Spring Data JPA |
| Banco de dados | MySQL 8 (Docker Compose) |

## Estrutura

| Diretório | Descrição |
| --- | --- |
| `front-end/` | Aplicação Next.js |
| `back-end/` | API REST em Spring Boot |

## Rotas da API

### Usuários

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/register/user` | Cadastra um usuário |
| POST | `/login/user` | Autentica um usuário |
| GET | `/users` | Lista os usuários |
| PUT | `/update/user` | Atualiza um usuário |
| DELETE | `/delete/user` | Remove um usuário |

### Publicações

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/create/post` | Cria uma publicação |
| GET | `/posts` | Lista as publicações |
| GET | `/posts/{nickname}` | Lista as publicações de um usuário |

### Comentários

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/create/comment` | Cria um comentário |
| GET | `/comments/post/{id}` | Lista os comentários de uma publicação |

## Requisitos

- Node.js 18.17 ou superior
- Java 17 e Maven
- Docker e Docker Compose

## Como executar

```bash
git clone https://github.com/antonioclp/y-social-media.git
cd y-social-media
```

Back-end (sobe o MySQL e a API):

```bash
cd back-end
docker compose up -d
./mvnw spring-boot:run
```

Front-end, em outro terminal:

```bash
cd front-end
npm install
npm run dev
```

O front-end abre em `http://localhost:3000`.

## Testes

Os testes do back-end precisam do MySQL do `docker compose` em execução:

```bash
cd back-end
./mvnw test
```

## Autoria

Desenvolvido por **Antonio Santana**.

[LinkedIn](https://www.linkedin.com/in/antoniosgn/) · [GitHub](https://github.com/antonioclp)
