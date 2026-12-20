# Expense Tracker API

A serverless REST API for tracking personal expenses, built with **C# / .NET 8**, **Azure Functions** (isolated worker), and **Azure Cosmos DB**. It supports full CRUD on expense records and returns per-category spending summaries.

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | .NET 8, Azure Functions v4 (isolated worker model, ASP.NET Core integration) |
| Database | Azure Cosmos DB for NoSQL (`Microsoft.Azure.Cosmos` SDK v3) |
| Telemetry | Azure Application Insights |
| Local storage emulator | Azurite (for the Functions host's `AzureWebJobsStorage`) |

## How it works

```
HTTP client ──► Azure Functions (HTTP triggers) ──► IExpenseRepository ──► Cosmos DB container
                         │                              (CosmosDbRepository)   partition key: /userId
                         └──► Application Insights
```

- **`Functions/ExpenseFunctions.cs`**: six HTTP-triggered functions that handle validation and responses.
- **`Repositories/`**: an `IExpenseRepository` interface with a Cosmos DB implementation, so the function layer never touches the SDK directly.
- **`Models/Expense.cs`**: the expense document stored in Cosmos DB.
- **`Program.cs`**: registers a singleton `CosmosClient` and the repository with the built-in dependency injection container, and configures Application Insights.

### Design notes

- **Partitioned by user.** Every expense is stored with `userId` as its partition key. Point reads, updates, and deletes go straight to a single logical partition, and listing a user's expenses is a single-partition query.
- **Parameterized queries.** Cosmos DB SQL queries use `QueryDefinition.WithParameter`, not string concatenation.
- **Singleton `CosmosClient`.** One client is shared for the lifetime of the host, as the Cosmos DB SDK recommends.
- **Summary computed in the API.** `/summary` loads a user's expenses and groups them by category in C# with LINQ (total, count, and average per category, sorted by total).

## API reference

All routes are under `/api`. Every function uses `AuthorizationLevel.Function`, so requests to a deployed instance need a function key (an `x-functions-key` header or a `code` query parameter). No key is needed when running locally.

| Method | Route | Description | Success |
|---|---|---|---|
| `POST` | `/expenses` | Create an expense | `201 Created` |
| `GET` | `/expenses?userId={userId}` | List a user's expenses | `200 OK` |
| `GET` | `/expenses/{id}?userId={userId}` | Get one expense | `200 OK` |
| `PUT` | `/expenses/{id}?userId={userId}` | Replace an expense | `200 OK` |
| `DELETE` | `/expenses/{id}?userId={userId}` | Delete an expense | `204 No Content` |
| `GET` | `/summary?userId={userId}` | Spending summary by category | `200 OK` |

Errors are returned as plain-text messages with `400 Bad Request` (missing `userId` or invalid body), `404 Not Found` (unknown `id` for that user), or `500 Internal Server Error`.

### Expense object

| Field | Type | Notes |
|---|---|---|
| `id` | string | Generated as a GUID if not supplied |
| `userId` | string | Required. Also the Cosmos DB partition key |
| `amount` | decimal | Required. Must not be negative |
| `category` | string | Required |
| `description` | string | |
| `date` | ISO 8601 datetime | When the expense happened |
| `createdAt` | ISO 8601 datetime | Defaults to the current UTC time |
| `receiptUrl` | string or null | Reserved for future receipt uploads |

### Examples

**Create an expense**

```http
POST /api/expenses
Content-Type: application/json

{
  "userId": "user123",
  "amount": 50.99,
  "category": "Food",
  "description": "Lunch",
  "date": "2026-01-29T12:00:00Z"
}
```

```json
{
  "id": "3f2504e0-4f89-41d3-9a0c-0305e82c3301",
  "userId": "user123",
  "amount": 50.99,
  "category": "Food",
  "description": "Lunch",
  "date": "2026-01-29T12:00:00Z",
  "createdAt": "2026-01-29T15:30:00Z",
  "receiptUrl": null
}
```

**Update an expense**

`PUT` replaces the whole document. The `id` comes from the route and the `userId` from the query string, so send every other field you want to keep.

```http
PUT /api/expenses/3f2504e0-4f89-41d3-9a0c-0305e82c3301?userId=user123
Content-Type: application/json

{
  "amount": 60.00,
  "category": "Food",
  "description": "Lunch with tip",
  "date": "2026-01-29T12:00:00Z"
}
```

**Get a spending summary**

```http
GET /api/summary?userId=user123
```

```json
{
  "totalSpent": 247.24,
  "expenseCount": 5,
  "categoryBreakdown": [
    { "category": "Entertainment", "totalAmount": 120.00, "count": 1, "averageAmount": 120.00 },
    { "category": "Food",          "totalAmount": 86.74,  "count": 2, "averageAmount": 43.37 },
    { "category": "Transport",     "totalAmount": 40.50,  "count": 2, "averageAmount": 20.25 }
  ]
}
```

## Running locally

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Azure Functions Core Tools v4](https://learn.microsoft.com/azure/azure-functions/functions-run-local)
- [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite) (or the VS Code Azurite extension)
- A Cosmos DB for NoSQL account, either in Azure or the [Cosmos DB emulator](https://learn.microsoft.com/azure/cosmos-db/emulator)

### 1. Create the database and container

In your Cosmos DB account, create:

- Database: `ExpenseTrackerDB`
- Container: `Expenses`, with partition key **`/userId`**

(Different names work too; set them in the settings below.)

### 2. Clone and restore

```bash
git clone https://github.com/haoqzhu/expensetrackerapi.git
cd expensetrackerapi
dotnet restore
```

### 3. Add `local.settings.json`

This file is git-ignored. Create it in the project root:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "CosmosDBConnectionString": "<your Cosmos DB connection string>",
    "CosmosDBDatabaseName": "ExpenseTrackerDB",
    "CosmosDBContainerName": "Expenses"
  }
}
```

`CosmosDBDatabaseName` and `CosmosDBContainerName` default to the values above if left out.

### 4. Start Azurite and the Functions host

```bash
azurite --silent --location ./.azurite &
func start
```

The API is then available at `http://localhost:7071/api`. (Launching from Visual Studio uses port `7191`, set in `Properties/launchSettings.json`.)

Quick check:

```bash
curl -X POST http://localhost:7071/api/expenses \
  -H "Content-Type: application/json" \
  -d '{"userId":"user123","amount":12.50,"category":"Food","description":"Coffee","date":"2026-01-29T09:00:00Z"}'

curl "http://localhost:7071/api/summary?userId=user123"
```

## Deploying to Azure

```bash
az login

# Publish the code to an existing Function App
func azure functionapp publish <function-app-name>

# Point it at Cosmos DB
az functionapp config appsettings set \
  --name <function-app-name> \
  --resource-group <resource-group> \
  --settings CosmosDBConnectionString="<connection string>" \
             CosmosDBDatabaseName="ExpenseTrackerDB" \
             CosmosDBContainerName="Expenses"
```

Get a function key from the Azure portal (Function App → App keys) and send it as `x-functions-key` on each request.

## Author

**Hao Qin Zhu**: [LinkedIn](https://linkedin.com/in/haoqzhu) · [GitHub](https://github.com/haoqzhu)
