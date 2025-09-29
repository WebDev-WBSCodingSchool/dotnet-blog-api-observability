This lesson shows how to add automated tests to our **BlogAPI**. We will create a **Tests project**, write **unit tests** for services in isolation, and then write **integration tests** that boot our API and hit real HTTP endpoints. We will also compare **mocking the DB** vs using EF Core’s **InMemory** provider.

### What will you test?

- Business rules in **services** (unit tests)
- End-to-end behaviour of **HTTP endpoints** (integration tests)
- Data access with **EF Core** using either mocks or an in-memory database

We will use **xUnit** and the .NET test tooling. For integration tests we will use **WebApplicationFactory**.

### Setup – Start from the starter repo

We will start from the shared repository so everyone has the same baseline:

```bash
git clone https://github.com/WebDev-WBSCodingSchool/dotnet-blog-api-testing
cd dotnet-blog-api-testing
```

We need to do some file gymnastics to set up our tests project, the reason is that the convention is to have the application project (in our case the API) and the testing project as sibling directories registered to the same solution file. This is done in to keep them isolated and in order to avoid nasty circular references since the testing project needs to reference the application project!

```bash
# Create a new directory
mkdir BlogApi
# Move our application code into it
mv BlogApi.csproj BlogApi.sln Program.cs appsettings*.json blog.db Api/ Dtos/ Infrastructure/ Models/ Properties/ Services/ Migrations/ BlogApi/
# Create new testing project
dotnet new xunit -o BlogApi.Tests
# Create our new parent solution
dotnet new sln -n BlogApiTesting
# Register both projects in solution
dotnet sln add BlogApi/BlogApi.csproj BlogApi.Tests/BlogApi.Tests.csproj

# Helpful packages for testing
# WebApplicationFactory for integration testing
 dotnet add BlogApi.Tests package Microsoft.AspNetCore.Mvc.Testing
# EF Core InMemory provider for DB tests
 dotnet add BlogApi.Tests package Microsoft.EntityFrameworkCore.InMemory
# Optional: Moq for mocking interfaces
 dotnet add BlogApi.Tests package Moq
```

From now on:

### Run API in development mode:

`dotnet watch run --project BlogApi`

### Run API in production

`dotnet run --project BlogApi`

### Run tests

`dotnet test`

At this point, let's commit our changes!

**Test directory skeleton**

```

Tests/
├── Unit
│ ├── PostServiceTests.cs
│ └── UserServiceTests.cs
└── Integration
├── AuthEndpointsTests.cs
└── PostEndpointsTests.cs

```

### Code Examples – Unit tests in isolation

**1) Pure unit test by mocking the data layer**

If a service depends on an interface, mock the interface and assert behaviour.

```csharp
// Unit/PostServiceTests.cs (example of mocking a dependency)
using System.Threading.Tasks;
using Moq;
using BlogApi.Services;
using BlogApi.Models;
using System;
using Xunit;

public class PostServiceTests
{
    [Fact]
    public async Task CreateAsync_Throws_WhenUserMissing()
    {
        // Arrange: fake a service dependency (pretend user does not exist)
        var db = new Mock<BlogApi.Infrastructure.ApplicationDbContext>(); // if your service uses DbContext directly, prefer the InMemory example below
        // For pure unit tests prefer depending on an interface you can mock.
        // This snippet focuses on the *idea*: set up collaborators so the service under test runs in isolation.

        // Act + Assert
        await Assert.ThrowsAsync<ArgumentException>(async () =>
        {
            var svc = new PostService(db.Object); // adjust to your constructor
            _ = await svc.CreateAsync(Guid.NewGuid(), "t", "c");
        });
    }
}
```

**2) Unit test with EF Core InMemory (fast slice test)**

This keeps the service real but swaps the database for InMemory.

```csharp
// Unit/UserServiceTests.cs
using System.Threading.Tasks;
using Microsoft.EntityFrameworkCore;
using BlogApi.Infrastructure;
using BlogApi.Services;
using BlogApi.Models;
using Xunit;

public class UserServiceTests
{
    private static ApplicationDbContext NewDb()
    {
        var opts = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString())
            .Options;
        return new ApplicationDbContext(opts);
    }

    [Fact]
    public async Task Create_Then_Get_Works()
    {
        await using var db = NewDb();
        var svc = new UserService(db);

        var created = await svc.CreateAsync("Alice", "alice@example.com");
        var fetched = await svc.GetAsync(created.Id);

        Assert.NotNull(fetched);
        Assert.Equal("Alice", fetched!.Name);
        Assert.Equal("alice@example.com", fetched.Email);
    }
}
```

**When to mock vs InMemory?**

- Mocking is useful when you want **strict isolation** from EF Core behaviour.
- InMemory is useful for **realistic queries** and save-changes flows, but it does not enforce all relational rules (for example, it may not catch SQL-only errors). For higher fidelity you can use **SQLite in-memory** later.

### Code Examples – Integration tests (HTTP-level)

You will spin up the API in memory and call endpoints with `HttpClient`.

```csharp
// Integration/TestHost.cs – boot the app for tests
using Microsoft.AspNetCore.Mvc.Testing;

public class TestHost : WebApplicationFactory<Program> { }
```

**Anonymous endpoint example**

```csharp
// Integration/UserEndpointsTests.cs
using System.Net;
using System.Threading.Tasks;
using Xunit;

public class UserEndpointsTests : IClassFixture<TestHost>
{
    private readonly TestHost _host;
    public UserEndpointsTests(TestHost host) => _host = host;

    [Fact]
    public async Task GetUsers_Returns200()
    {
        var client = _host.CreateClient();
        var resp = await client.GetAsync("/users");
        Assert.Equal(HttpStatusCode.OK, resp.StatusCode);
    }
}
```

**Authenticated endpoint example (bypass real JWT in tests)**

Create a test auth scheme that always signs a user in. This avoids dealing with real tokens.

```csharp
// Integration/AuthEndpointsTests.cs (outline)
// Idea: register a fake authentication handler under a test scheme
// then set DefaultAuthenticate/ChallengeScheme to that in a custom factory.
// Keep the production JWT config untouched.
```

You will:

- Add a **custom WebApplicationFactory** that, for the test environment only, registers a dummy authentication handler and sets `DefaultAuthenticateScheme` to it
- Mark protected endpoints with `[Authorize]` as usual
- Use the test client to call protected endpoints and assert `200` when the fake identity is present, `401` when not

### Explanation – Key testing patterns

- **Arrange‑Act‑Assert**: prepare inputs and dependencies, call the code under test, then assert outcomes
- **Determinism**: avoid time and randomness in tests. Inject clocks or pass timestamps explicitly
- **Small tests first**: unit tests run fast and guide your design. Use integration tests to verify wiring and filters, not every edge case
- **Auth in tests**: prefer a **fake scheme** for integration tests rather than crafting JWTs. It reduces complexity and flakiness

### Enhancements

- Add a SQLite in‑memory database for higher‑fidelity EF tests (`Microsoft.Data.Sqlite` + `UseSqlite("DataSource=:memory:")` and open the connection for the test lifetime)
- Add test data builders for common objects (for example, `UserBuilder`, `PostBuilder`)
- Add coverage for validation filters and error shapes
- Configure CI to run `dotnet test` on every push

### Summary

- You set up **xUnit** and created a **Tests** project
- You wrote **unit tests** that isolate services and compared **mocks** vs **EF InMemory**
- You wrote **integration tests** that boot the API with `WebApplicationFactory` and hit endpoints via `HttpClient`
- You adopted simple patterns to keep tests fast, clear, and reliable

**Useful references**

- xUnit docs: [https://xunit.net](https://xunit.net)
- WebApplicationFactory: [https://learn.microsoft.com/aspnet/core/test/integration-tests](https://learn.microsoft.com/aspnet/core/test/integration-tests)
- EF Core InMemory: [https://learn.microsoft.com/ef/core/testing/in-memory](https://learn.microsoft.com/ef/core/testing/in-memory)
