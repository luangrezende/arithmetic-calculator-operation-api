# Arithmetic Calculator Operation API

![Build Status](https://img.shields.io/github/actions/workflow/status/luangrezende/arithmetic-calculator-operation-api/ci-cd.yml?branch=main&style=flat-square&logo=github)
![Version](https://img.shields.io/github/v/release/luangrezende/arithmetic-calculator-operation-api?style=flat-square&logo=github)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

A microservice responsible for arithmetic operations within the Arithmetic Calculator ecosystem. Built on AWS Lambda with .NET 8.

Part of the Arithmetic Calculator system: [UI](https://github.com/luangrezende/arithmetic-calculator-ui) (React) · [User API](https://github.com/luangrezende/arithmetic-calculator-user-api) (sign-up, JWT login, accounts) · **Operation API** (the calculations, this repo).

## Features

- **Arithmetic Operations**: Perform addition, subtraction, multiplication, division, and square root
- **Random String Generation**: Generate random alphanumeric strings
- **Serverless Architecture**: Deployed as AWS Lambda functions

## Architecture

This project follows Clean Architecture principles with a clear separation of concerns:

```
├── Domain         - Core business logic and entities
├── Application    - Use cases, DTOs and service interfaces
├── Infrastructure - External concerns (persistence, security)
└── Presentation   - API endpoints and request handling
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (configured)
- [AWS Lambda Tools for .NET](https://github.com/aws/aws-extensions-for-dotnet-cli#aws-lambda-amazonlambdatools)
  ```bash
  dotnet tool install -g Amazon.Lambda.Tools
  ```
- A MySQL database and the deployed User API Lambda (the Operation API calls it to read the profile and debit the balance)

## Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/luangrezende/arithmetic-calculator-operation-api.git
   cd arithmetic-calculator-operation-api
   ```

2. **Set up environment variables**
   ```bash
   # Windows (PowerShell)
   $env:MYSQL_CONNECTION_STRING="Server=localhost;Database=calculator;User=root;Password=password;"
   $env:JWT_SECRET_KEY="your-jwt-secret-key"
   $env:USER_LAMBDA_BASE_ARN="arn:aws:lambda:us-east-1:123456789012:function:UserAPI"
   $env:USER_DEBIT_ENDPOINT="/user/account/balance"
   $env:USER_PROFILE_ENDPOINT="/user/profile"

   # Linux/macOS
   export MYSQL_CONNECTION_STRING="Server=localhost;Database=calculator;User=root;Password=password;"
   export JWT_SECRET_KEY="your-jwt-secret-key"
   export USER_LAMBDA_BASE_ARN="arn:aws:lambda:us-east-1:123456789012:function:UserAPI"
   export USER_DEBIT_ENDPOINT="/user/account/balance"
   export USER_PROFILE_ENDPOINT="/user/profile"
   ```

3. **Restore, build and test**
   ```bash
   dotnet restore
   dotnet build
   dotnet test
   ```

The API is an AWS Lambda behind API Gateway (`Function.FunctionHandler` receives an `APIGatewayProxyRequest`). The repository does not include a local HTTP host, so there is no local server to start. The environment variables above are read at runtime by the deployed function (`USER_LAMBDA_BASE_ARN` points to the User API Lambda that is invoked for profile and balance operations).

## Deployment to AWS Lambda

### Manual Deployment

1. **Package the application**
   ```bash
   dotnet lambda package --configuration Release
   ```

2. **Deploy to AWS Lambda**
   ```bash
   dotnet lambda deploy-function ArithmeticCalculatorOperationApi
   ```

### Automated Deployment with GitHub Actions

This project includes a CI/CD pipeline using GitHub Actions. To set up:

1. Add the following secrets to your GitHub repository:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `LAMBDA_EXECUTION_ROLE_ARN` (only used when the function is created)
   - `LAMBDA_SUBNET_IDS`
   - `LAMBDA_SECURITY_GROUP_ID`
   - `MYSQL_CONNECTION_STRING`
   - `JWT_SECRET_KEY`
   - `USER_LAMBDA_BASE_ARN`
   - `USER_DEBIT_ENDPOINT`
   - `USER_PROFILE_ENDPOINT`

2. The workflow (`.github/workflows/ci-cd.yml`) builds and tests on every push and pull request to `main`. The deploy and release job runs **only** through manual `workflow_dispatch`. It creates or updates the function with `--timeout 30 --memory-size 256`, the VPC configuration from the two `LAMBDA_*` secrets and the application secrets above as environment variables.

## API Endpoints

Routes are matched after normalization: an optional `/api` or `/{stage}/api` prefix is stripped (for example `/dev/api/operation/types` and `/operation/types` are equivalent). See `Presentation/Handlers/OperationHandler.cs`.

### Health Check

- **GET /operation/health** - Health check endpoint for monitoring

### Operations

- **GET /operation/types** - List all operation types
- **GET /operation/records** - List paged operation records
- **GET /operation/dashboard** - Get dashboard data for the user
- **POST /operation/records** - Create a new operation record (arithmetic or random string)
- **DELETE /operation/records** - Soft delete operation records

## Testing

There are no automated tests yet. The solution contains two test projects, `tests/ArithmeticCalculatorOperationApi.Domain.Tests` and `tests/ArithmeticCalculatorOperationApi.Application.Tests`, but they only hold a `.csproj` and no test classes. `dotnet test` from the repository root builds them and runs zero tests; the CI workflow runs the same command.

## Configuration

The defaults used by `dotnet lambda` (manual deployment) are in `src/ArithmeticCalculatorOperationApi.Presentation/aws-lambda-tools-defaults.json`. The automated deploy workflow applies its own settings instead (timeout 30, memory 256), which is why the values below differ from the 256 MB / 30 s the deployed function runs with:
```json
{
  "profile": "default",
  "region": "us-east-1",
  "configuration": "Release",
  "framework": "net8.0",
  "function-runtime": "dotnet8",
  "function-memory-size": 1024,
  "function-timeout": 60,
  "function-handler": "ArithmeticCalculatorOperationApi.Presentation::ArithmeticCalculatorOperationApi.Presentation.Function::FunctionHandler",
  "function-name": "ArithmeticCalculatorOperationApi",
  "function-description": "Lambda function for Arithmetic Calculator Operation API",
  "package-type": "Zip"
}
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgements

- [AWS Lambda](https://aws.amazon.com/lambda/)
- [.NET Core](https://dotnet.microsoft.com/)
- [AWS Serverless Application Model](https://aws.amazon.com/serverless/sam/)
