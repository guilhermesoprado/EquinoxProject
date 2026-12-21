# Arquitetura do Equinox

O Equinox é um cadastro de clientes com duas entradas, um site MVC e uma API REST, sobre as mesmas camadas de aplicação, domínio e dados. Todos os projetos usam **.NET 9** (`net9.0` em cada `.csproj`), embora o [AGENTS.md](../AGENTS.md) e o [README](../README.md) falem em .NET 10.

## Projetos da solution

As camadas são as pastas de [Equinox.sln](../Equinox.sln).

| Camada | Projeto | O que faz |
|---|---|---|
| 1 - Presentation | [Equinox.UI.Web](../src/Equinox.UI.Web/Equinox.UI.Web.csproj) | Site MVC e telas de login e registro |
| 2 - Services | [Equinox.Services.Api](../src/Equinox.Services.Api/Equinox.Services.Api.csproj) | API REST com JWT e Swagger |
| 3 - Application | [Equinox.Application](../src/Equinox.Application/Equinox.Application.csproj) | Converte ViewModels em comandos e faz as consultas |
| 4 - Domain | [Equinox.Domain](../src/Equinox.Domain/Equinox.Domain.csproj) | Entidade `Customer`, comandos, validações e eventos |
| 4 - Domain | [Equinox.Domain.Core](../src/Equinox.Domain.Core/Equinox.Domain.Core.csproj) | Contratos do histórico de eventos (`IEventStore`, `StoredEvent`) |
| 5.1 - Data | [Equinox.Infra.Data](../src/Equinox.Infra.Data/Equinox.Infra.Data.csproj) | EF Core: contextos, repositórios e migrations |
| 5.2 - CrossCutting | [Equinox.Infra.CrossCutting.Bus](../src/Equinox.Infra.CrossCutting.Bus/Equinox.Infra.CrossCutting.Bus.csproj) | Entrega comandos e eventos em memória; grava os eventos |
| 5.2 - CrossCutting | [Equinox.Infra.CrossCutting.Identity](../src/Equinox.Infra.CrossCutting.Identity/Equinox.Infra.CrossCutting.Identity.csproj) | Usuários, JWT e permissões |
| 5.2 - CrossCutting | [Equinox.Infra.CrossCutting.IoC](../src/Equinox.Infra.CrossCutting.IoC/Equinox.Infra.CrossCutting.IoC.csproj) | Registra a injeção de dependência |
| 6 - Tests | [Equinox.Tests.Architecture](../tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj) | Testa as regras de dependência e de nomes |

## Quem depende de quem

Cada seta é um `ProjectReference` no `.csproj` do projeto de origem (links na tabela acima). O projeto de testes referencia os outros nove e ficou fora do desenho.

```mermaid
graph TD
    Web[UI.Web] --> App[Application]
    Web --> Identity[CrossCutting.Identity]
    Web --> IoC[CrossCutting.IoC]
    Api[Services.Api] --> App
    Api --> Bus[CrossCutting.Bus]
    Api --> Identity
    Api --> IoC
    IoC --> App
    IoC --> Domain
    IoC --> Data[Infra.Data]
    App --> Domain
    App --> Data
    Data --> Domain
    Data --> Identity
    Identity --> Domain
    Domain --> Core[Domain.Core]
    Domain --> Bus
    Bus --> Core
```

**O domínio não é totalmente isolado.** O [.csproj](../src/Equinox.Domain/Equinox.Domain.csproj) dele referencia `Domain.Core` e `Bus`, que é da camada de infraestrutura. O código não usa nenhum tipo dos dois, e [DomainTests.cs](../tests/Equinox.Tests.Architecture/DomainTests.cs) proíbe esse uso. Mas não dá para só apagar as duas referências: é por elas que chega o pacote NetDevPack, declarado em [Domain.Core](../src/Equinox.Domain.Core/Equinox.Domain.Core.csproj), de onde vêm as classes base usadas em [Customer.cs](../src/Equinox.Domain/Models/Customer.cs) e nos comandos.

## Pontos de entrada

| | Site | API |
|---|---|---|
| Arquivo | [Program.cs](../src/Equinox.UI.Web/Program.cs) | [Program.cs](../src/Equinox.Services.Api/Program.cs) |
| Como subir | `dotnet run --project src/Equinox.UI.Web` | `dotnet run --project src/Equinox.Services.Api` |
| Portas (perfil "Self Hosted") | https 61666, http 61093 | https 5001, http 5000 (abre em `/swagger`) |
| Portas (IIS Express) | https 44314, http 10262 | https 44389, http 59223 |
| Fonte das portas | [launchSettings.json](../src/Equinox.UI.Web/Properties/launchSettings.json) | [launchSettings.json](../src/Equinox.Services.Api/Properties/launchSettings.json) |
| Ao iniciar | MVC, banco, Identity, injeção de dependência | Controllers, banco, Identity com JWT, Swagger, injeção de dependência |
| Banco em Development | SQLite ([DatabaseConfig.cs](../src/Equinox.UI.Web/Configurations/DatabaseConfig.cs)) | Clientes e eventos em SQL Server ([DatabaseConfig.cs](../src/Equinox.Services.Api/Configurations/DatabaseConfig.cs)); Identity em SQLite ([AspNetIdentityConfig.cs](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs)) |
| Banco nos outros ambientes | SQL Server | SQL Server |
| Migrations ao subir | Sim, em Development e Docker, com dados iniciais ([DbMigrationHelpers.cs](../src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs)) | Não |

> **Atenção:** em Development, a API usa a mesma connection string, `DefaultConnection`, com dois bancos diferentes. Comece pelo site.

## Fluxo do site

Do cadastro de um cliente até o banco:

1. O formulário [Create.cshtml](../src/Equinox.UI.Web/Views/Customer/Create.cshtml) faz `POST /customer-management/register-new`.
2. [CustomerController](../src/Equinox.UI.Web/Controllers/CustomerController.cs) exige a permissão `Customers: Write`, valida o ViewModel e chama `Register`.
3. [CustomerAppService](../src/Equinox.Application/Services/CustomerAppService.cs) cria um `RegisterNewCustomerCommand` e o envia pelo [InMemoryBus](../src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs).
4. [CustomerCommandHandler](../src/Equinox.Domain/Commands/CustomerCommandHandler.cs) valida o comando ([nome, e-mail e 18 anos ou mais](../src/Equinox.Domain/Commands/Validations/CustomerValidation.cs)), recusa e-mail repetido, anexa o `CustomerRegisteredEvent`, adiciona o cliente ao repositório e pede o commit.
5. O `Commit` do [EquinoxContext](../src/Equinox.Infra.Data/Context/EquinoxContext.cs) primeiro publica o evento: o bus o grava na tabela `StoredEvent` pelo [SqlEventStore](../src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs).
6. Só então o `SaveChanges` grava o cliente na tabela `Customers`.

Os passos 5 e 6 usam contextos e `SaveChanges` separados ([EventStoreSQLRepository.cs](../src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs)). Se o 6 falhar, o histórico pode registrar um cliente que não existe. As consultas não passam pelo bus: o `CustomerAppService` lê direto dos repositórios.

## Fluxo da API

1. O cliente faz `POST /account/enter` com e-mail e senha. [AccountController](../src/Equinox.Services.Api/Controllers/AccountController.cs) confere no Identity e devolve um JWT montado pelo [JwtBuilder](../src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs), com as claims do usuário.
2. O cliente faz `POST /customer` com o cabeçalho `Authorization: Bearer <token>`.
3. O middleware valida assinatura, emissor e audiência ([AspNetIdentityConfig.cs](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs)).
4. [CustomerController](../src/Equinox.Services.Api/Controllers/CustomerController.cs) exige `Customers: Write` para criar e alterar, e `Customers: Remove` para excluir. Os `GET` são públicos, inclusive o histórico.
5. Daí até o banco, o caminho é o mesmo do site (passos 3 a 6).
6. [ApiController](../src/Equinox.Services.Api/Controllers/ApiController.cs) responde 200 ou 400 com a lista de erros.

## Identity

- **Configuração:** [AspNetIdentityConfig.cs](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs). O site chama `AddWebIdentityConfiguration` (cookie, Facebook e Google); a API chama `AddApiIdentityConfiguration` (JWT).
- **Usuários:** tabela `AspNetUsers`, no [EquinoxIdentityContext](../src/Equinox.Infra.CrossCutting.Identity/Data/EquinoxIdentityContext.cs) ([migration](../src/Equinox.Infra.CrossCutting.Identity/Migrations/20250408033115_SQLite.cs)).
- **Permissões:** são claims em `AspNetUserClaims`, como `Customers` = `Write,Remove`. Quem as confere é o [CustomAuthorize](../src/Equinox.Infra.CrossCutting.Identity/Authorization/CustomAuthorizeAttribute.cs), que responde 401 sem login e 403 sem a claim ([filtro](../src/Equinox.Infra.CrossCutting.Identity/Authorization/RequerimentClaimFilter.cs)). As tabelas de roles existem, mas nenhum controller exige role.
- **Quem ganha o quê:** o registro pelo site dá `Write` ([Register.cshtml.cs](../src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs)); o registro pela API não dá claim nenhuma ([AccountController](../src/Equinox.Services.Api/Controllers/AccountController.cs)), então esse usuário recebe 403 ao gravar. O usuário inicial `teste@teste.com` tem `Write,Remove` ([DbMigrationHelpers.cs](../src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs)).

## O que eu ainda não sei

Este documento vem da leitura do código. Compilei a solution e os 7 testes de arquitetura passaram, mas não subi o site nem a API.

- **Connection strings, chave e validade do JWT:** ficam nos `appsettings*.json`, que não pude ler. Por isso não sei para qual banco cada ambiente aponta, nem se site e API compartilham o mesmo.
- **Se a API funciona em Development:** depende de como `DefaultConnection` atende SQLite e SQL Server ao mesmo tempo.
- **Como criar o banco SQL Server:** as migrations foram geradas para SQLite. Existe o [GenerateDataBase.sql](../sql/GenerateDataBase.sql), de 2016, e não confirmei se ele bate com o modelo atual.
- **Se as rotas nativas do Identity servem para algo:** a API também publica `/login`, `/register` e outras (`MapIdentityApi` em [Program.cs](../src/Equinox.Services.Api/Program.cs)), ocultas no Swagger. Não testei se o token delas é aceito em `/customer`.
- **Se o Docker funciona:** os Dockerfiles ([site](../src/Equinox.UI.Web/Dockerfile), [API](../src/Equinox.Services.Api/Dockerfile)) usam imagens .NET 6, e os projetos são `net9.0`. Tudo indica que falham, mas não testei.
- **Para que serve o `ApplicationDbContext`:** [está no site](../src/Equinox.UI.Web/Data/ApplicationDbContext.cs) com migrations próprias, mas nada o registra. Parece sobra do template.
- **Qual é a versão pretendida do .NET:** o AGENTS.md diz .NET 10 e manda instalar o SDK 9; o [CI](../.github/workflows/dotnet-core.yml) usa 9. Não sei se há migração planejada.
