# PayCheck

Portal do colaborador para consulta de **demonstrativos de pagamento** (holerites) e **espelhos de ponto**, com confirmação de recebimento, gráficos de composição e evolução salarial, cadastro de colaboradores e empregadores e importação de arquivos da folha.

## Arquitetura

```
Navegador
  └─ PayCheck.Web  (ASP.NET Core MVC, autenticação por cookie)
       └─ HTTP + JWT ─► PayCheck.Api  (ASP.NET Core Web API, Swagger)
                            └─ ARVTech.DataAccess.Service      (regras / orquestração)
                                 └─ ARVTech.DataAccess.Infrastructure (Unit of Work + repositórios Dapper)
                                      └─ SQL Server  (banco UniPayCheck, stored procedures)
```

| Pasta | Conteúdo |
|---|---|
| `src/PayCheck.Api` | API REST consumida pela Web |
| `src/PayCheck.Web` | Aplicação MVC (telas) |
| `tests/` | Testes de unidade e de integração da API |
| `submodules/ARVTech.DataAccess` | Acesso a dados, serviços e scripts do banco (submódulo) |
| `submodules/ARVTech.DataAccess/submodules/ARVTech.Shared` | Utilitários e segurança compartilhados (submódulo aninhado) |
| `docs/` | Documentação complementar |

## Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server 2017 ou superior (local, Docker ou remoto)
- Git
- LibMan CLI, para as bibliotecas JavaScript da Web:
  ```bash
  dotnet tool install -g Microsoft.Web.LibraryManager.Cli
  ```
- Certificado HTTPS de desenvolvimento confiável:
  ```bash
  dotnet dev-certs https --trust
  ```

## 1. Clonar

O código de acesso a dados fica em submódulos, e há submódulos dentro de submódulos. Clone sempre com `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/BusStationSys/PayCheck.git
cd PayCheck
```

Se você já clonou sem os submódulos, ou se a pasta `submodules/` está vazia:

```bash
git submodule update --init --recursive
```

Depois de um `git pull` que altere a versão dos submódulos, rode o mesmo comando para sincronizar.

## 2. Preparar o banco de dados

Os scripts ficam em `submodules/ARVTech.DataAccess/db/UniPayCheck`.

1. Crie um banco vazio chamado `UniPayCheck`.
2. Execute os scripts nesta ordem:
   1. `Scripts/01GenerateAll.sql` (cria todas as tabelas). Ou, alternativamente, os scripts `02` a `22` em ordem numérica.
   2. `TableValuedParameters/`
   3. `Functions/`
   4. `Views/`
   5. `StoredProcedures/`
   6. `Migrations/00` a `Migrations/05` (dados iniciais: cálculos, eventos, totalizadores, perfis, unidades de negócio).

> ⚠️ **Não execute em produção sem revisar:** `Scripts/00DropTableAll.sql` apaga todas as tabelas, e `Migrations/06` a `08` apagam registros, zeram salários e anonimizam dados (LGPD).

## 3. Configurar

Nenhuma senha deve ser gravada em `appsettings*.json`. Em desenvolvimento, use **User Secrets**. Em servidores, use **variáveis de ambiente** (troque `:` por `__`, por exemplo `Authentication__Secret`).

### API (`src/PayCheck.Api`)

| Chave | Descrição |
|---|---|
| `DataAccess:SqlServer:ServerName` | Servidor SQL Server |
| `DataAccess:SqlServer:DatabaseName` | Nome do banco (`UniPayCheck`) |
| `Authentication:Issuer` / `Audience` | Emissor e público do JWT |
| `Authentication:ExpiresInMinutes` | Validade do token |
| `Authentication:Secret` | Chave de assinatura do JWT (mínimo de 64 caracteres aleatórios) |
| `Authentication:Username` / `Password` | Conta de serviço usada pela Web para obter o token |

```bash
cd src/PayCheck.Api
dotnet user-secrets init
dotnet user-secrets set "DataAccess:SqlServer:ServerName" "localhost"
dotnet user-secrets set "Authentication:Secret" "<valor gerado>"
dotnet user-secrets set "Authentication:Username" "<usuario-servico>"
dotnet user-secrets set "Authentication:Password" "<senha-servico>"
```

Para gerar um valor aleatório (PowerShell):

```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(64))
```

### Web (`src/PayCheck.Web`)

| Chave | Descrição |
|---|---|
| `ExternalApis:PayCheck` | URL base da API (padrão: `https://localhost:7104/api`) |
| `MailSettings:Server` / `Port` | Servidor SMTP |
| `MailSettings:SenderName` / `SenderEmail` | Remetente dos e-mails (links de ativação) |
| `MailSettings:Username` / `Password` | Credenciais SMTP |

```bash
cd src/PayCheck.Web
dotnet user-secrets init
dotnet user-secrets set "MailSettings:Password" "<senha-smtp>"
```

> **Situação atual:** algumas credenciais ainda estão fixas no código e não são lidas da configuração: o login do banco (`UnitOfWorkSqlServerAdapter`), a conta de serviço usada pela Web (`Services/AuthService.cs`), o *pepper* de senhas (`PepperProvider`) e a chave dos links de redefinição (`Constants.EncryptionKey`). Até essa correção, o SQL Server local precisa aceitar o login definido no adapter, e `Authentication:Username`/`Password` da API precisam coincidir com os valores do `AuthService`.

## 4. Compilar

Com os scripts do repositório, que atualizam os submódulos, restauram as bibliotecas JS e compilam API e Web:

```bash
./build.sh      # Linux / macOS
build.cmd       # Windows
```

Ou manualmente:

```bash
cd src/PayCheck.Web && libman restore && cd ../..
dotnet build src/PayCheck.Api/PayCheck.Api.csproj
dotnet build src/PayCheck.Web/PayCheck.Web.csproj
```

Os binários são gerados em `artifacts/<Projeto>/<Configuração>`.

## 5. Executar

A Web depende da API. Suba as duas em terminais separados:

```bash
# Terminal 1 – API
dotnet run --project src/PayCheck.Api --launch-profile https

# Terminal 2 – Web
dotnet run --project src/PayCheck.Web --launch-profile https
```

| Aplicação | URL |
|---|---|
| API (Swagger) | https://localhost:7104/swagger |
| Web (login) | https://localhost:7228 |

No Visual Studio, configure **Vários projetos de inicialização** com `PayCheck.Api` e `PayCheck.Web`.

Perfis de ambiente disponíveis em `launchSettings.json`: `PayCheck.Api.DEV` / `.STG` / `.PRD` e `PayCheck.Web.DEV` / `.STG` / `.PRD`. Eles definem `ASPNETCORE_ENVIRONMENT` como `Development`, `Staging` e `Production`, respectivamente.

## 6. Testes

```bash
dotnet test tests/PayCheck.Api.Tests
dotnet test tests/PayCheck.Api.IntegrationTests
```

Os testes de integração substituem os serviços por *mocks* e a autenticação JWT por um esquema de teste, então não precisam de banco.

> **Situação atual:** os projetos de teste ainda apontam para `net9.0` e para namespaces antigos (`ARVTech.DataAccess.Service.UniPayCheck`, `ARVTech.DataAccess.DTOs`). Eles também cobrem controllers que estão excluídos da compilação da API (`PessoaFisicaController`, `PessoaJuridicaController`). Precisam ser atualizados antes de rodar.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| Erro de projeto não encontrado em `submodules/...` | Submódulos não baixados: `git submodule update --init --recursive` |
| Tela sem máscara de campos ou datas quebradas | Bibliotecas do LibMan não restauradas: `libman restore` em `src/PayCheck.Web` |
| Web mostra "Erro ao autenticar." | API fora do ar, URL errada em `ExternalApis:PayCheck` ou conta de serviço diferente entre Web e API |
| Erro de certificado entre Web e API | `dotnet dev-certs https --trust` |
| User Secrets ignorados | Verifique se `dotnet user-secrets` foi rodado na pasta do projeto certo e se o ambiente é `Development` |

## Licença

Veja [LICENSE](LICENSE).