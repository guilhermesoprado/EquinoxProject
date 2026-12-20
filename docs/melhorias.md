# Triagem de melhorias

Revisão do código feita em 20/12/2026, sobre a branch `estudo/textos-dotnet10` (commit `1286ba0` mais alterações locais). As linhas citadas são dessa data.

A migração de .NET ficou fora da revisão, por ser outra tarefa. **Padrão** indica que o mecanismo é escolha do projeto e fica; a melhoria é só no ponto descrito.

## Resumo

| # | Melhoria | Risco hoje | Risco de mexer | Situação |
|---|---|---|---|---|
| 1 | XSS no histórico de clientes | Crítico | Baixo | Aplicada |
| 2 | Histórico compartilhado entre requisições | Alto | Baixo | Aplicada |
| 3 | Evento gravado antes do cliente | Alto | Médio | Aplicada |
| 4 | Alteração de cliente inexistente | Alto | Baixo | Adiada para depois da migração |
| 5 | Dados pessoais públicos | Alto | Médio | Adiada para depois da migração |
| 6 | Permissão de gravação automática no cadastro | Alto | Médio | Adiada para depois da migração |
| 7 | Login do site sem bloqueio | Médio | Baixo | Adiada sem prazo |
| 8 | `appsettings` por cima dos segredos | Médio | Baixo | Adiada sem prazo |
| 9 | E-mail sem índice único e limites divergentes | Médio | Médio | Sem decisão |
| 10 | Falta de testes de comportamento | Médio | Baixo | Sem decisão |
| 11 | Banco SQL Server sem migrations | Médio | Médio | Sem decisão |
| 12 | Mensagens em inglês e aviso de exclusão perdido | Baixo | Baixo | Sem decisão |

## Aceitas

### 1. XSS no histórico de clientes

- **Onde:** `src/Equinox.UI.Web/Views/Customer/Index.cshtml:117-128`
- **Problema:** o histórico monta HTML com o nome do cliente sem tratar. Um nome com `<img onerror=...>` passa na validação e executa script em quem abrir o histórico.
- **O que fazer:** montar as células com `.text()`.
- **Ganho:** fecha um XSS gravado no banco.
- **Situação:** aplicada em 20/12/2026. Build e testes passaram, e o histórico foi conferido no site com um nome contendo `<img onerror=...>`.

### 2. Histórico compartilhado entre requisições

- **Onde:** `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11,15`
- **Problema:** a lista do histórico é `static`, dividida entre todas as requisições. Acessos simultâneos misturam dados de clientes ou geram exceção.
- **Evidência:** reproduzido em teste de estresse com 8 threads e 20.000 leituras: 19.577 misturadas ou incompletas e 414 exceções.
- **O que fazer:** usar uma lista local.
- **Ganho:** um cliente não aparece no histórico de outro.
- **Situação:** aplicada em 20/12/2026. Build e testes passaram, e o teste de estresse com 8 threads e 20.000 leituras deu 0 misturadas e 0 exceções.

### 3. Evento gravado antes do cliente

- **Onde:** `src/Equinox.Infra.Data/Context/EquinoxContext.cs:49-53` e `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:27-28`
- **Problema:** o evento é gravado antes do cliente, em outra transação. Se a gravação do cliente falha, o histórico registra algo que não aconteceu.
- **Evidência:** reproduzido com SQLite em memória, pelo caso do item 4.
- **Padrão:** bus e eventos.
- **O que fazer:** gravar os dois na mesma transação, mantendo o bus.
- **Ganho:** histórico confiável.
- **Situação:** aplicada em 20/12/2026, só no `EquinoxContext.cs`. Build e testes passaram. Com SQLite, a falha do cliente não deixa evento e a falha do evento não deixa cliente. Não foi testada com SQL Server.

## Adiadas para depois da migração

### 4. Alteração de cliente inexistente

- **Onde:** `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:43-57`
- **Problema:** alterar um cliente inexistente gera `DbUpdateConcurrencyException` (500 na API) e grava um evento.
- **Evidência:** reproduzido com SQLite em memória: 0 clientes e 1 evento no final.
- **Padrão:** CQRS.
- **O que fazer:** checar a existência sem rastreamento e devolver `ValidationResult`, como a exclusão faz.
- **Ganho:** erro claro, sem evento fantasma.
- **Relação com o item 3:** a transação única evita o evento fantasma, mas a exceção continua até este item ser feito.

### 5. Dados pessoais públicos

- **Onde:** `src/Equinox.Services.Api/Controllers/CustomerController.cs:20,27,55` e `src/Equinox.UI.Web/Controllers/CustomerController.cs:14,21,108`
- **Problema:** nome, e-mail, nascimento e histórico são públicos, sem login. A lista vem inteira, sem paginação.
- **O que fazer:** exigir login e paginar. Quebra quem consulta sem login.
- **Ganho:** protege dados pessoais (LGPD).
- **Em aberto:** confirmar se a consulta pública é intencional.

### 6. Permissão de gravação automática no cadastro

- **Onde:** `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs:75`
- **Problema:** quem se cadastra no site já pode gravar clientes, sem confirmar o e-mail. Enquanto o item 1 não for corrigido, isso facilita explorá-lo.
- **Padrão:** Identity e claims.
- **O que fazer:** conceder `Write` por aprovação. Muda o fluxo de cadastro.
- **Ganho:** só grava quem foi autorizado.
- **Em aberto:** confirmar se o `Write` automático é intencional.

## Adiadas sem prazo

### 7. Login do site sem bloqueio

- **Onde:** `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Login.cshtml.cs:84`
- **Problema:** o login do site não bloqueia após várias senhas erradas; o da API bloqueia.
- **Padrão:** Identity.
- **O que fazer:** `lockoutOnFailure: true`.
- **Ganho:** dificulta adivinhar senhas.

### 8. `appsettings` por cima dos segredos

- **Onde:** `src/Equinox.UI.Web/Configurations/MvcConfig.cs:11-15` e `src/Equinox.Services.Api/Configurations/ApiConfig.cs:9-13`
- **Problema:** os `appsettings` são recarregados e passam por cima dos User Secrets e da linha de comando. Isso incentiva a pôr segredo em arquivo versionado.
- **O que fazer:** remover o bloco, porque o `CreateBuilder` já carrega tudo.
- **Ganho:** segredos fora do Git.

## Sem decisão

### 9. E-mail sem índice único e limites divergentes

- **Onde:** `src/Equinox.Infra.Data/Mappings/CustomerMap.cs:19` e `src/Equinox.Domain/Commands/Validations/CustomerValidation.cs:12,23-28`
- **Problema:** não há índice único de e-mail, então dois cadastros simultâneos passam. O e-mail não tem limite e o nome aceita 150 caracteres, mas as colunas têm 100.
- **O que fazer:** índice único, limite de 100 e tratamento da duplicidade. Exige limpar duplicados antes.
- **Ganho:** sem duplicados nem erro 500 no SQL Server.

### 10. Falta de testes de comportamento

- **Onde:** `tests/Equinox.Tests.Architecture`
- **Problema:** os 7 testes só verificam camadas e nomes. Nenhum pegaria os itens 1 a 4.
- **O que fazer:** testar handlers, commit e histórico.
- **Ganho:** segurança para mudar.

### 11. Banco SQL Server sem migrations

- **Onde:** `src/Equinox.Infra.Data/Migrations` e `sql/GenerateDataBase.sql`
- **Problema:** as migrations são de SQLite, mas fora de Development usa-se SQL Server. O script é de 2016 e nada o mantém em dia.
- **O que fazer:** gerar migrations de SQL Server à parte.
- **Ganho:** banco reproduzível em produção.

### 12. Mensagens em inglês e aviso de exclusão perdido

- **Onde:** `src/Equinox.Application/ViewModels/CustomerViewModel.cs:12-26`, `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:28,50,70` e `src/Equinox.UI.Web/Controllers/CustomerController.cs:104`
- **Problema:** há mensagens em inglês, contra a regra do projeto. O aviso de exclusão se perde no redirecionamento.
- **O que fazer:** traduzir e usar `TempData`.
- **Ganho:** o usuário entende o que houve.

## Limites da revisão

- Os itens 2, 3 e 4 foram reproduzidos em um programa à parte. Os demais vêm da leitura do código.
- Os `appsettings` não foram lidos, então não se sabe se já há segredos versionados.
- Nada foi testado com SQL Server, e os pacotes não foram verificados quanto a vulnerabilidades.
