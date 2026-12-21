# CLAUDE.md

Orientações para o Claude Code (claude.ai/code) ao trabalhar neste repositório.

## Comandos

Execute na raiz do repositório. Os projetos usam .NET 10 (`net10.0`).

```bash
dotnet build Equinox.sln
dotnet test Equinox.sln

# Um único teste: filtre pelo nome do método, não pelo DisplayName que aparece na saída
dotnet test tests/Equinox.Tests.Architecture --filter "FullyQualifiedName~DomainTests.Domain_ShouldNotHave_ProjectDependencies"

# Site: https://localhost:61666
dotnet watch --non-interactive --project src/Equinox.UI.Web run

# API: https://localhost:5001/swagger
dotnet run --project src/Equinox.Services.Api --no-launch-profile -- --environment Development --urls "https://localhost:5001;http://localhost:5000"
```

- **Site:** inicie sempre em segundo plano com `dotnet watch` e monitore a saída até `Now listening on`, ou até aparecer um erro. Só então acesse as páginas.
- **API:** inicie também em segundo plano. O comando ignora o perfil porque o SDK rejeita o `launchSettings.json` dela (`dotnetRunMessages` está como texto) e, sem as URLs, ela sobe só em HTTP.
- **Limite da API em Development:** o Swagger abre e os clientes respondem 500. O Identity usa SQLite com uma connection string de SQL Server, e clientes e eventos exigem o banco `Equinox` no SQL Server. O login com JWT funcionou em 20/12/2026 com uma cópia do banco local, mas falhou antes da migração com a connection string de SQL Server (não reproduzido).
- Se o build acusar arquivo em uso, encerre o site e a API que você iniciou.

## Convenções

- Textos da interface sempre em português, inclusive mensagens de validação e de erro exibidas ao usuário.
- Falhas de negócio voltam como `ValidationResult`, não como exceção.
- Handlers de comandos e eventos são registrados à mão em `NativeInjectorBootStrapper`; não há varredura de assemblies.
- Evento novo precisa de um `case` em `CustomerHistory`. Não renomeie eventos existentes: o histórico gravado depende do nome da classe.
- O `EquinoxContext` não rastreia alterações: chame `Update` no repositório para gravar.

## Antes de alterar

- Não adicione pacotes sem autorização do usuário.
- Não faça commits sem solicitação do usuário.
- Com o site rodando em segundo plano, não rode `dotnet build` nem `dotnet run` do site: o `dotnet watch` já compila, e um build concorrente trava arquivos (erro MSB3027).
- Há três DbContexts: em `dotnet ef`, informe sempre `-c`, `-p` (projeto do contexto) e `-s src/Equinox.UI.Web`. O `ApplicationDbContext` não é usado.
- Ao terminar, rode `dotnet test Equinox.sln`: os testes verificam dependências entre camadas e nomes, não o comportamento. Mudança de tela ou de fluxo precisa ser conferida no site.

## Arquitetura

Consulte `docs/arquitetura.md` antes de mexer em camadas, fluxo de gravação, Identity ou bancos.
