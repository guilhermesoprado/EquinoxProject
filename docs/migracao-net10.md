# Migração do Equinox para .NET 10

Só a migração: nenhuma biblioteca trocada, nenhuma melhoria. Base: [guia 9 → 10](https://learn.microsoft.com/en-us/aspnet/core/migration/90-to-100), [mudanças do .NET 10](https://learn.microsoft.com/en-us/dotnet/core/compatibility/10) e [do EF Core 10](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-10.0/breaking-changes).

## Decisões (seguidas as sugestões)
1. **O que fica fora do commit inicial?** Sugiro deixar fora `EquinoxProject.db`, `-shm` e `-wal` (banco local, com usuários) e `.claude/settings.local.json`. O resto entra, inclusive a exclusão do `AGENTS.md`.
2. **Dockerfiles:** usam imagens .NET 6 e já não servem para o `net9.0`. Sugiro trocar só as tags para `10.0`. A porta padrão da imagem passa a ser 8080 (hoje expõem 80), e o do site tem caminhos `COPY` que parecem errados; eu não mexeria nisso.

## Licenças
- Comparei os pacotes diretos que sobem, por amostra nas famílias da Microsoft: **nenhuma mudança**. Na execução confiro todos, inclusive os transitivos; se algum mudou, paro e pergunto.

## Passos
1. Commitar o pendente em `estudo/textos-dotnet10`, criar a branch `net10` a partir dela e salvar este plano em `docs/migracao-net10.md`. Sem push.
2. Antes de mudar, registrar build, testes e avisos atuais e copiar o banco local para fora do projeto. Se o site estiver aberto, peço para você fechar.
3. Trocar `net9.0` por `net10.0` nos 10 `.csproj`.
4. Subir os pacotes ASP.NET Core, EF Core e `System.*` que estão em 9.0.3 para 10.0.16, e `Web.CodeGeneration.Design` para 10.0.3.
5. Subir `Azure.Identity` de 1.13.2 para 1.17.1, o mínimo exigido pelo SqlClient que vem com o EF Core 10.
6. Subir os 4 pacotes Swashbuckle de 8.1.0 para 10.3.1, a última linha 10. A [tabela de compatibilidade](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/blob/master/README.md) não lista o .NET 10 na 9. Exige adaptar `SwaggerConfig.cs`: namespace e `AddSecurityRequirement`.
7. Remover só as referências que o SDK acusar como já incluídas no .NET 10 (aviso NU1510), como manda a Microsoft. Candidatas: `System.Formats.Asn1`, `System.ComponentModel*`, `System.Security.Claims`.
8. Trocar o CI para `10.0.x`, as tags dos Dockerfiles (decisão 2) e as menções a .NET 9 em `CLAUDE.md` e `docs/arquitetura.md`.

## O que não muda
- NetDevPack, FluentValidation, Newtonsoft.Json, xUnit, NetArchTest, coverlet, Test.Sdk e Containers.Tools ficam na versão atual, salvo se algo quebrar; aí eu pergunto.
- A compilação de Razor em execução fica obsoleta no .NET 10, mas funciona. Ela é ligada pelo `launchSettings.json`, e eu mantenho.
- Sem migrations novas, sem `global.json` e sem os itens de `docs/melhorias.md`.

## Conferência
- Build e `dotnet test` com o SDK 10.0.405, o mesmo major do CI; a máquina usa o 11 por padrão. Avisos novos, inclusive de vulnerabilidade (o .NET 10 passa a auditar transitivos), eu relato sem corrigir.
- Confirmar que os três contextos não têm mudança de modelo pendente, com `dotnet-ef` 10 instalado fora do projeto (o global é 5.0.17).
- No site: login, criar, editar e excluir cliente, histórico e datas. O EF Core 10 mudou fuso no SQLite; pelo código não deve afetar, porque as datas são gravadas como texto.
- Na API: Swagger abre, com o botão de autorização. Login e clientes já dão 500 em Development, e SQL Server fica sem teste.
- No fim, mostro o diff e deixo a migração **sem commit** até você pedir.

## Resultado (20/12/2026)
- Build sem erros e 7 testes passando com o SDK 10.0.405; modelo sem mudança pendente nos três contextos.
- Site conferido por requisições, com uma cópia do banco: registro, login, criar, editar, histórico, datas e excluir.
- API, também com a cópia: Swagger gerado com o esquema `Bearer`, login com JWT, 401 sem token. `GET /customer` segue em 500 sem SQL Server.
- Referências removidas (NU1510): `System.ComponentModel`, `System.Security.Claims` e `System.Formats.Asn1`.
- Nenhum pacote mudou de licença. Entrou um transitivo com termos próprios da Microsoft, não MIT: `Microsoft.Identity.Client.NativeInterop`, trazido pelo SqlClient do EF Core 10.
- Vulnerabilidades que restam, todas em transitivos: `Microsoft.Bcl.Cryptography` 10.0.2 (alta), `NuGet.Packaging` e `NuGet.Protocol` 6.12.1 (baixa).
- Não testados: SQL Server, Docker, CI e login com Facebook e Google.
