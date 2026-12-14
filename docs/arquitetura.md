# Arquitetura do Equinox

Guia de uma página para quem chega hoje. Cada afirmação aponta o arquivo que a comprova (caminhos relativos à raiz do repositório). Conferido no código em 14/12/2026, na branch `docs/textos-dotnet-10`.

## Projetos da solution

As pastas de solution (`1 - Presentation` … `6 - Tests`) e o aninhamento estão em `Equinox.sln` (seção `NestedProjects`). Todos os projetos têm `<TargetFramework>net9.0</TargetFramework>` (linha 3 de cada `.csproj`).

- **Equinox.UI.Web**: Presentation. Site MVC + Razor Pages (`src/Equinox.UI.Web/Configurations/MvcConfig.cs:17-22`).
- **Equinox.Services.Api**: Services. API REST com Swagger e JWT (`src/Equinox.Services.Api/Program.cs:8-12`).
- **Equinox.Application**: Application. `CustomerAppService` converte ViewModels em comandos e faz as leituras (`src/Equinox.Application/Services/CustomerAppService.cs`).
- **Equinox.Domain**: Domain. Entidade `Customer`, comandos, validações (FluentValidation), handlers e eventos (`src/Equinox.Domain/`).
- **Equinox.Domain.Core**: Domain. Contratos de event sourcing (`IEventStore`, `StoredEvent`) sobre o pacote NetDevPack (`src/Equinox.Domain.Core/Equinox.Domain.Core.csproj:7`).
- **Equinox.Infra.Data**: Infra/Data. EF Core: `EquinoxContext`, `EventStoreSqlContext`, repositórios e migrations (`src/Equinox.Infra.Data/`).
- **Equinox.Infra.CrossCutting.Bus**: Infra/CrossCutting. `InMemoryBus`, o mediador que envia comandos e publica eventos (`src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs`).
- **Equinox.Infra.CrossCutting.Identity**: Infra/CrossCutting. ASP.NET Identity, JWT, login social e autorização por claim (`src/Equinox.Infra.CrossCutting.Identity/`).
- **Equinox.Infra.CrossCutting.IoC**: Infra/CrossCutting. Registro de DI compartilhado pelo site e pela API (`src/Equinox.Infra.CrossCutting.IoC/NativeInjectorBootStrapper.cs`).
- **Equinox.Tests.Architecture**: Tests. Regras de arquitetura com NetArchTest e xUnit (`tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj:18-19`).

## Quem depende de quem

Somente `ProjectReference`. As setas saem de quem referencia. O projeto de testes referencia todos (`tests/.../Equinox.Tests.Architecture.csproj:27-35`) e ficou fora do diagrama.

```mermaid
graph TD
  Web[UI.Web] --> App[Application]
  Web --> Id[CrossCutting.Identity]
  Web --> IoC[CrossCutting.IoC]
  Api[Services.Api] --> App
  Api --> Bus[CrossCutting.Bus]
  Api --> Id
  Api --> IoC
  IoC --> App
  IoC --> Dom[Domain]
  IoC --> Data[Infra.Data]
  App --> Dom
  App --> Data
  Data --> Dom
  Data --> Id
  Id --> Dom
  Dom --> Core[Domain.Core]
  Dom --> Bus
  Bus --> Core
```

Fontes: `src/Equinox.UI.Web/Equinox.UI.Web.csproj:25-27`, `src/Equinox.Services.Api/Equinox.Services.Api.csproj:23-26`, `src/Equinox.Infra.CrossCutting.IoC/Equinox.Infra.CrossCutting.IoC.csproj:9-11`, `src/Equinox.Application/Equinox.Application.csproj:7-8`, `src/Equinox.Infra.Data/Equinox.Infra.Data.csproj:7-8`, `src/Equinox.Infra.CrossCutting.Identity/Equinox.Infra.CrossCutting.Identity.csproj:7`, `src/Equinox.Domain/Equinox.Domain.csproj:7-8`, `src/Equinox.Infra.CrossCutting.Bus/Equinox.Infra.CrossCutting.Bus.csproj:7`.

Três setas fogem do "camadas para dentro" clássico:
- **Application → Infra.Data**: `CustomerAppService` usa `IEventStoreRepository`, que fica em Infra.Data (`CustomerAppService.cs:10`).
- **Infra.Data → Identity**: `SqlEventStore` grava o usuário logado via `IAspNetUser` (`src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs:2,12`).
- **Domain → Bus**: a referência existe no `.csproj`, mas nenhum `.cs` do Domain usa o namespace `Equinox.Infra.CrossCutting.Bus`.

## Pontos de entrada

| | Site (`Equinox.UI.Web`) | API (`Equinox.Services.Api`) |
|---|---|---|
| Arquivo | `src/Equinox.UI.Web/Program.cs` | `src/Equinox.Services.Api/Program.cs` |
| Serviços | MVC, banco, Identity com UI, DI (linhas 7-10) | Controllers, banco, Identity + JWT, Swagger, DI (linhas 8-12) |
| Pipeline | HTTPS, arquivos estáticos, roteamento, autenticação/autorização, rota `{controller=Home}/{action=Index}`, Razor Pages (linhas 27-34) | HTTPS, CORS aberto (qualquer origem), autenticação/autorização, controllers, `MapIdentityApi<IdentityUser>()`, Swagger (linhas 17-30) |
| Ao subir | `UseDbSeed()` aplica as migrations e faz o seed (linha 37) | Não aplica migrations nem seed |
| `dotnet run` (perfil "Self Hosted") | https://localhost:61666, http://localhost:61093 | https://localhost:5001, http://localhost:5000 (abre `/swagger`) |
| IIS Express | http 10262, SSL 44314 | http 59223, SSL 44389 |
| Docker | `EXPOSE 80/443` | `EXPOSE 80/443` |

Portas: `src/Equinox.UI.Web/Properties/launchSettings.json` e `src/Equinox.Services.Api/Properties/launchSettings.json`. Docker: `src/*/Dockerfile` (linhas 5-6).

## Fluxo do site: cadastro de um cliente

1. `POST customer-management/register-new` chega em `CustomerController.Create`, protegido por `[CustomAuthorize("Customers","Write")]` (`src/Equinox.UI.Web/Controllers/CustomerController.cs:41-47`). O token antiforgery é validado globalmente (`MvcConfig.cs:19`).
2. `CustomerAppService.Register` converte a ViewModel em `RegisterNewCustomerCommand` e chama `_mediator.SendCommand` (`CustomerAppService.cs:34-38`).
3. O `InMemoryBus` repassa o comando ao mediator do NetDevPack (`InMemoryBus.cs:23-26`), que encontra `CustomerCommandHandler` pelo registro de DI (`NativeInjectorBootStrapper.cs:38`).
4. O handler valida o comando, recusa e-mail repetido, cria o `Customer`, anexa `CustomerRegisteredEvent` e chama `Commit` (`src/Equinox.Domain/Commands/CustomerCommandHandler.cs:20-37`).
5. `EquinoxContext.Commit` publica os eventos de domínio **antes** do `SaveChangesAsync` (`src/Equinox.Infra.Data/Context/EquinoxContext.cs:41-56`):
   - `InMemoryBus.PublishEvent` grava o evento na tabela `StoredEvent` por meio de `SqlEventStore` → `EventStoreSqlRepository.Store`, que faz o próprio `SaveChanges` (`InMemoryBus.cs:15-21`, `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:25-29`);
   - `CustomerEventHandler` recebe o evento, mas hoje não faz nada (`src/Equinox.Domain/Events/CustomerEventHandler.cs`).
6. O `SaveChangesAsync` grava em `Customers`. Em Development o banco é SQLite (`Data Source=EquinoxProject.db`). Nos demais ambientes é SQL Server (`src/Equinox.UI.Web/Configurations/DatabaseConfig.cs:12-28`, `src/Equinox.UI.Web/appsettings.Development.json`).

## Fluxo da API: de uma requisição até o banco

1. **Obter o token.** `POST /account/enter` (login) ou `POST /account/new` (cadastro) devolvem um JWT montado pelo `JwtBuilder`, com as claims e roles do usuário, assinado em HMAC-SHA256 com `AppSettings:SecretKey` e com validade de `Expiration` horas (`src/Equinox.Services.Api/Controllers/AccountController.cs:27-89`, `src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:59-90`, `src/Equinox.Services.Api/appsettings.Development.json`).
2. **Validação.** O JwtBearer é o esquema padrão e confere assinatura, emissor e audiência (`src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:79-103`). O Swagger envia o token no header `Authorization: Bearer …` (`src/Equinox.Services.Api/Configurations/SwaggerConfig.cs:24-47`).
3. **Autorização.** `CustomerController` tem `[Authorize]`. Os GETs são anônimos. POST/PUT exigem a claim `Customers` contendo `Write` e DELETE exige `Remove`. Sem login a resposta é 401, e sem a claim é 403 (`src/Equinox.Services.Api/Controllers/CustomerController.cs`, `src/Equinox.Infra.CrossCutting.Identity/Authorization/RequerimentClaimFilter.cs:16-28`).
4. **Daí até o banco** o caminho é o do site, a partir do passo 2: a API chama o mesmo `ICustomerAppService` registrado pelo mesmo IoC (`src/Equinox.Services.Api/Configurations/DependencyInjectionConfig.cs:11`). A diferença está no provedor: a API usa **sempre SQL Server** para `EquinoxContext` e `EventStoreSqlContext` (`src/Equinox.Services.Api/Configurations/DatabaseConfig.cs:12-16`).

## Identity

- **Configuração**: `AspNetIdentityConfig.cs`. O site chama `AddWebIdentityConfiguration`, que monta Identity com UI padrão, login Facebook/Google e `IAspNetUser` (linhas 30-38, 69-77, 114-131). A API chama `AddApiIdentityConfiguration`, que monta `AddIdentityApiEndpoints`, roles, JWT e `IAspNetUser` (linhas 20-28, 57-67).
- **Usuários e permissões**: `EquinoxIdentityContext` (`src/Equinox.Infra.CrossCutting.Identity/Data/EquinoxIdentityContext.cs`) grava nas tabelas padrão `AspNetUsers`, `AspNetUserClaims`, `AspNetRoles` etc. (`sql/GenerateDataBase.sql`, em UTF-16). A connection string é a mesma `DefaultConnection` dos dados de negócio, então tudo fica num banco só. Migrations em `src/Equinox.Infra.CrossCutting.Identity/Migrations/`.
- **Permissão = claim, não role.** O valor da claim é uma lista separada por vírgula, por exemplo `Customers: "Write,Remove"` (`CustomAuthorizationValidation.cs:8-14`). Não encontrei `[Authorize(Roles=…)]` em nenhum lugar.
- **Quem ganha a claim**: o registro pelo site concede `Customers: Write` (`src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs:75`). O seed cria `teste@teste.com` com `Customers: Write,Remove`, mas só em Development ou Docker (`src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:30-70`). O `/account/new` da API **não** concede nenhuma claim (`AccountController.cs:33-40`).

## O que eu ainda não sei

- **Versão do .NET.** O `AGENTS.md` manda instalar o SDK 10.0 e o `README.md:29-33` fala em ASP.NET/EF Core 10.0. Porém todos os `.csproj` estão em `net9.0`, os pacotes Microsoft estão em 9.0.x e os Dockerfiles usam as imagens `aspnet:6.0`/`sdk:6.0`. Não confirmei se a migração para o 10 está planejada ou se os textos se adiantaram. Os Dockerfiles, do jeito que estão, provavelmente não compilam um projeto net9.0 (não testei).
- **A API em Development.** `AddIdentityDbContext` usa SQLite em Development (`AspNetIdentityConfig.cs:42-46`), mas a `DefaultConnection` da API em Development é LocalDB/SQL Server, e os outros contextos da API são sempre SQL Server. Não rodei a API para ver se o Identity sobe com essa combinação.
- **Quem cria o banco da API.** A API não aplica migrations. Imagino que dependa do site ou de `sql/GenerateDataBase.sql`, mas não achei nada documentando isso.
- **Dois jeitos de logar na API.** `MapIdentityApi` expõe `/login`, `/register` etc. (escondidos do Swagger em `SwaggerConfig.cs:49-77`), ao lado de `/account/enter`. Não confirmei se o token emitido pelo `/login` do Identity é aceito pelo esquema JwtBearer padrão.
- **Consistência do event store.** O evento é gravado antes do cliente e por outro contexto (`EquinoxContext.cs:49-53`). Não vi o que acontece se o `SaveChangesAsync` do cliente falhar; o evento pode ficar órfão.
- **Restos de template.** `src/Equinox.UI.Web/Data/ApplicationDbContext.cs` e `src/Equinox.UI.Web/Data/Migrations/` não são registrados em lugar nenhum. Parecem sobra do scaffolding do Identity, mas não confirmei se alguém ainda usa.
- **Senha do usuário de seed.** Só existe o hash (`DbMigrationHelpers.cs:58`).
- **Ambiente "Docker".** O seed reconhece esse ambiente (`DbMigrationHelpers.cs:30`), mas não há `appsettings.Docker.json` nem docker-compose no repositório.
