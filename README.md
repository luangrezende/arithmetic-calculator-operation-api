# Arithmetic Calculator Operation API

[![CI](https://github.com/luangrezende/arithmetic-calculator-operation-api/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/luangrezende/arithmetic-calculator-operation-api/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

.NET 8 AWS Lambda that evaluates arithmetic expressions, charges their cost to the user's balance and keeps the operation history.

Part of the Arithmetic Calculator system: [UI](https://github.com/luangrezende/arithmetic-calculator-ui) (React) · [User API](https://github.com/luangrezende/arithmetic-calculator-user-api) (sign-up, JWT login, account balance) · **Operation API** (this repo).

```mermaid
sequenceDiagram
    participant UI
    participant Op as Operation API
    participant User as User API Lambda
    participant DB as MySQL
    UI->>Op: POST /operation/records {accountId, expression}
    Op->>DB: price from operation_type
    Op->>Op: evaluate expression
    Op->>User: invoke PUT /user/account/balance
    User-->>Op: updated balance
    Op->>DB: save operation_record
    Op-->>UI: 201 record
```

## What it does

- Evaluates expressions with [NCalc](https://github.com/ncalc/ncalc): `+ - * /`, `^` (power) and `√`/`Sqrt`.
- Generates a random 10-letter string when the expression is `random_string`.
- Prices an operation as the sum of the costs of the distinct operators in the expression, read from the `operation_type` table.
- Debits the account by invoking the User API Lambda, then stores the record.
- Lists records with search and paging, soft-deletes records and returns dashboard data.

## Quick start

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). The repository has no local HTTP host: the function receives an `APIGatewayProxyRequest`, so locally you can only build it.

```bash
git clone https://github.com/luangrezende/arithmetic-calculator-operation-api.git
cd arithmetic-calculator-operation-api
dotnet restore
dotnet build
```

Running it needs a MySQL database and a deployed User API Lambda.

## API

An optional `/api` or `/{stage}/api` prefix is stripped before matching. Routes are in `src/ArithmeticCalculatorOperationApi.Presentation/Handlers/OperationHandler.cs`. Every route except health expects `Authorization: Bearer <access token>` issued by the User API.

| Method and path | Purpose |
|---|---|
| `GET /operation/health` | Health check (no auth) |
| `GET /operation/types` | Operation types with cost and operator code |
| `GET /operation/records` | Paged records; query string `page` (default 0), `pageSize` (default 10), `query` |
| `GET /operation/dashboard` | Dashboard data for the user |
| `POST /operation/records` | Run an operation; body `accountId` and `expression` (201) |
| `DELETE /operation/records` | Soft delete; body `ids` (204) |

## Configuration

Read at runtime from environment variables:

| Variable | Used for |
|---|---|
| `MYSQL_CONNECTION_STRING` | MySQL connection |
| `JWT_SECRET_KEY` | Validating access tokens (must match the User API) |
| `USER_LAMBDA_BASE_ARN` | ARN of the User API Lambda |
| `USER_DEBIT_ENDPOINT` | Path sent to the User API to debit (`/user/account/balance`) |
| `USER_PROFILE_ENDPOINT` | Path sent to the User API for the profile (`/user/profile`) |

The repository ships the dashboard, search and save queries in `src/ArithmeticCalculatorOperationApi.Infrastructure/Persistence/Scripts/` but no schema or migrations. Tables used: `operation_type`, `operation_record`, `bank_account`, `balance_record`.

## Project structure

```
src/
├── ArithmeticCalculatorOperationApi.Domain/          entities and configuration
├── ArithmeticCalculatorOperationApi.Application/     services, expression logic, Lambda invoker
├── ArithmeticCalculatorOperationApi.Infrastructure/  MySQL repositories, SQL scripts, JWT validation
└── ArithmeticCalculatorOperationApi.Presentation/    Lambda entry point and handlers
```

## What it does not do

- No automated tests: the two projects under `tests/` hold only a `.csproj`, so `dotnet test` runs zero tests (CI runs the same).
- No local HTTP host and no schema or migrations.

## Development

```bash
dotnet build
dotnet test
```

The manual deploy uses [Amazon.Lambda.Tools](https://github.com/aws/aws-extensions-for-dotnet-cli#aws-lambda-amazonlambdatools) with the defaults in `src/ArithmeticCalculatorOperationApi.Presentation/aws-lambda-tools-defaults.json`:

```bash
dotnet tool install -g Amazon.Lambda.Tools
cd src/ArithmeticCalculatorOperationApi.Presentation
dotnet lambda deploy-function ArithmeticCalculatorOperationApi
```

CI (`.github/workflows/ci-cd.yml`) builds and tests on every push and pull request to `main`. Deploy and release run only on manual `workflow_dispatch`, with timeout 30 s and 256 MB memory; they need the secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `LAMBDA_EXECUTION_ROLE_ARN`, `LAMBDA_SUBNET_IDS`, `LAMBDA_SECURITY_GROUP_ID` and the five variables above.

## License

MIT, see [LICENSE](LICENSE).
