# API Catálogo

<p align="center">
  <img src="ApiCatalogo/assets/screenshot.png" alt="API Catálogo" width="500">
</p>

API REST para gerenciamento de um catálogo de produtos e categorias, desenvolvida com **ASP.NET Core 8**, **Entity Framework Core** e **MySQL**. Conta com autenticação via **JWT + Refresh Token**, autorização baseada em **roles e policies** com ASP.NET Core Identity, paginação, filtros e atualização parcial com **JSON Patch**.

## Sumário

- [Tecnologias](#tecnologias)
- [Arquitetura e padrões](#arquitetura-e-padrões)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Como executar](#como-executar)
- [Configuração](#configuração)
- [Autenticação e autorização](#autenticação-e-autorização)
- [Endpoints](#endpoints)
- [Paginação e filtros](#paginação-e-filtros)
- [Exemplos de requisição](#exemplos-de-requisição)

## Tecnologias

| Tecnologia | Uso |
|---|---|
| .NET 8 / ASP.NET Core Web API | Framework da aplicação |
| Entity Framework Core 8 | ORM e migrations |
| Pomelo.EntityFrameworkCore.MySql | Provider do MySQL |
| ASP.NET Core Identity | Gerenciamento de usuários e roles |
| JWT Bearer | Autenticação por token |
| AutoMapper | Mapeamento entre entidades e DTOs |
| X.PagedList | Paginação |
| JSON Patch (Newtonsoft) | Atualização parcial de recursos |
| Swagger (Swashbuckle) | Documentação interativa da API |
| Docker Compose | Banco MySQL para desenvolvimento |

## Arquitetura e padrões

- **Repository Pattern** — repositório genérico (`IRepository<T>`) e repositórios específicos para produtos e categorias.
- **Unit of Work** — centraliza o acesso aos repositórios e o commit das transações.
- **DTOs** — as entidades não são expostas diretamente; o mapeamento é feito com AutoMapper (produtos) e métodos de extensão (categorias).
- **Tratamento global de erros** — filtro `ApiExceptionFilter` e middleware de exceções.
- **Validação** — Data Annotations e `IValidatableObject` nos DTOs.

## Estrutura do projeto

```
ApiCatalogo/
├── Context/         # AppDbContext (EF Core + Identity)
├── Controllers/     # Auth, Products e Category
├── DTOs/            # Objetos de transferência e mapeamentos
├── Extensions/      # Middleware de exceções e extensões utilitárias
├── Filters/         # Filtro global de exceções
├── Migrations/      # Migrations do EF Core (inclui seed de dados)
├── Models/          # Entidades: Product, Category, ApplicationUser
├── Pagination/      # Parâmetros de paginação e filtros
├── Repositories/    # Repository genérico, repositórios e Unit of Work
├── Services/        # Geração e validação de tokens JWT
└── Program.cs       # Configuração da aplicação
docker-compose.yml   # Container do MySQL 8
```

## Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Docker](https://www.docker.com/) (ou uma instância local de MySQL 8)
- Ferramenta do EF Core: `dotnet tool install --global dotnet-ef`

## Como executar

1. **Clone o repositório**

   ```bash
   git clone https://github.com/danieldpalma/api-catalogo.git
   cd api-catalogo
   ```

2. **Suba o banco MySQL**

   ```bash
   docker compose up -d
   ```

   Isso cria o banco `catalogoDB` com o usuário `appuser`, na porta `3306`.

3. **Aplique as migrations**

   ```bash
   cd ApiCatalogo
   dotnet ef database update
   ```

   As migrations criam as tabelas de produtos, categorias e Identity, além de popular categorias e produtos iniciais.

4. **Execute a API**

   ```bash
   dotnet run --launch-profile https
   ```

5. **Acesse o Swagger** em `https://localhost:7146/swagger` (ou `http://localhost:5093/swagger`).

## Configuração

As configurações ficam em `ApiCatalogo/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=catalogoDB;User=appuser;Password=appuser123"
  },
  "JWT": {
    "ValidAudience": "http://localhost:7866",
    "ValidIssuer": "http://localhost:5066",
    "SecretKey": "<sua-chave-secreta>",
    "TokenValidityInMinutes": 2,
    "RefreshTokenValidityInMinutes": 4
  }
}
```

> ⚠️ **Segurança:** em ambientes reais, não versione a `SecretKey` nem senhas do banco. Prefira [User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) em desenvolvimento (o projeto já possui `UserSecretsId`) ou variáveis de ambiente em produção:
>
> ```bash
> dotnet user-secrets set "JWT:SecretKey" "<sua-chave-secreta>"
> ```

## Autenticação e autorização

A API usa **JWT Bearer**. O fluxo básico é:

1. Registrar um usuário em `POST /api/Auth/register`
2. Fazer login em `POST /api/Auth/login` e receber `token` + `refreshToken`
3. Enviar o token no header: `Authorization: Bearer <token>`
4. Quando o token expirar, renová-lo em `POST /api/Auth/refresh-token`

No Swagger, clique em **Authorize** e informe `Bearer <token>`.

### Policies

| Policy | Regra |
|---|---|
| `AdminOnly` | Usuário com role `Admin` |
| `SuperAdminOnly` | Role `SuperAdmin` **e** claim `id` = `daniel` |
| `UserOnly` | Usuário com role `User` |
| `ExclusivePolicyOnly` | Claim `id` = `daniel` **ou** role `SuperAdmin` |

## Endpoints

### Auth — `/api/Auth`

| Método | Rota | Descrição | Autorização |
|---|---|---|---|
| POST | `/api/Auth/register` | Cadastra um novo usuário | Pública |
| POST | `/api/Auth/login` | Autentica e retorna token e refresh token | Pública |
| POST | `/api/Auth/refresh-token` | Gera novo par de tokens | Pública |
| POST | `/api/Auth/revoke/{username}` | Revoga o refresh token de um usuário | `ExclusivePolicyOnly` |
| POST | `/api/Auth/createRole?roleName=` | Cria uma nova role | `SuperAdminOnly` |
| POST | `/api/Auth/addUserRole?email=&roleName=` | Associa um usuário a uma role | `SuperAdminOnly` |

### Produtos — `/Products`

| Método | Rota | Descrição | Autorização |
|---|---|---|---|
| GET | `/Products` | Lista todos os produtos | `UserOnly` |
| GET | `/Products/{id}` | Busca produto por ID | Pública |
| GET | `/ByCategory/{id}` | Lista produtos de uma categoria | Pública |
| GET | `/Products/pagination` | Lista produtos paginados | Pública |
| GET | `/Products/filter/price/pagination` | Filtra produtos por preço (paginado) | Pública |
| POST | `/Products` | Cria um produto | Pública |
| PUT | `/Products/{id}` | Atualiza um produto | Pública |
| PATCH | `/Products/{id}/updatePartial` | Atualiza estoque e data via JSON Patch | Pública |
| DELETE | `/Products/{id}` | Remove um produto | Pública |

### Categorias — `/Category`

| Método | Rota | Descrição | Autorização |
|---|---|---|---|
| GET | `/Category` | Lista todas as categorias | Autenticado |
| GET | `/Category/{id}` | Busca categoria por ID | Pública |
| GET | `/Category/pagination` | Lista categorias paginadas | Pública |
| GET | `/Category/filter/name/pagination` | Filtra categorias por nome (paginado) | Pública |
| POST | `/Category` | Cria uma categoria | Pública |
| PUT | `/Category/{id}` | Atualiza uma categoria | Pública |
| DELETE | `/Category/{id}` | Remove uma categoria | `AdminOnly` |

## Paginação e filtros

Os endpoints paginados aceitam os parâmetros de query:

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `PageNumber` | `1` | Página desejada |
| `PageSize` | `50` | Itens por página (máximo de 50) |

Os metadados de paginação são retornados no header **`X-Pagination`**:

```json
{
  "Count": 10,
  "PageSize": 10,
  "PageCount": 3,
  "TotalItemCount": 25,
  "HasNextPage": true,
  "HasPreviousPage": false
}
```

**Filtro de preço** (`/Products/filter/price/pagination`):

- `Price` — valor de referência
- `PriceCriterion` — `maior`, `menor` ou `igual`

**Filtro de nome** (`/Category/filter/name/pagination`):

- `Name` — trecho do nome da categoria

## Exemplos de requisição

**Registro**

```http
POST /api/Auth/register
Content-Type: application/json

{
  "username": "usuario",
  "email": "usuario@email.com",
  "password": "Senha@123"
}
```

**Login**

```http
POST /api/Auth/login
Content-Type: application/json

{
  "userName": "usuario",
  "password": "Senha@123"
}
```

Resposta:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "q8Zk...",
  "expiration": "2026-01-01T12:02:00Z"
}
```

**Criar produto**

```http
POST /Products
Content-Type: application/json

{
  "name": "Coca-Cola Diet",
  "description": "Refrigerante de cola 350 ml",
  "price": 5.45,
  "imageUrl": "cocacola.jpg",
  "categoryId": 1
}
```

**Filtrar produtos com preço maior que 10**

```http
GET /Products/filter/price/pagination?Price=10&PriceCriterion=maior&PageNumber=1&PageSize=10
```

**Atualização parcial (JSON Patch)**

```http
PATCH /Products/1/updatePartial
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/supply", "value": 150 },
  { "op": "replace", "path": "/createdAt", "value": "2026-12-31T00:00:00" }
]
```

> Regras de validação: `supply` entre 1 e 9999 e `createdAt` deve ser uma data futura.

---

Desenvolvido por [Daniel Palma](https://github.com/danieldpalma).
