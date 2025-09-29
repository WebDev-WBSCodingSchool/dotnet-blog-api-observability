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
# Make the testing project reference the application project
dotnet add BlogApi.Tests reference BlogApi/BlogApi.csproj
# Helpful packages for testing
# WebApplicationFactory for integration testing
 dotnet add BlogApi.Tests package Microsoft.AspNetCore.Mvc.Testing
# EF Core InMemory provider for DB tests
 dotnet add BlogApi.Tests package Microsoft.EntityFrameworkCore.InMemory
# Optional: Moq for mocking interfaces
 dotnet add BlogApi.Tests package Moq
```

### What these commands accomplish:

| Command                                                 | Purpose                  | What it does                                                                      |
| ------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------- |
| `mkdir BlogApi`                                         | **Create app directory** | Creates a subdirectory to contain our application code                            |
| `mv BlogApi.csproj ... BlogApi/`                        | **Move app files**       | Moves all application files into the BlogApi directory for proper separation      |
| `dotnet new xunit -o BlogApi.Tests`                     | **Create test project**  | Creates a new xUnit test project as a sibling to BlogApi                          |
| `dotnet new sln -n BlogApiTesting`                      | **Create solution**      | Creates a solution file to group both projects together                           |
| `dotnet sln add BlogApi/...`                            | **Register projects**    | Adds both the app and test projects to the solution                               |
| `dotnet add BlogApi.Tests reference...`                 | **Register reference**   | Adds a reference to the BlogApi project into the BlogApi.Tests project            |
| `dotnet add ... Microsoft.AspNetCore.Mvc.Testing`       | **Integration testing**  | Adds WebApplicationFactory for spinning up the API in memory for HTTP tests       |
| `dotnet add ... Microsoft.EntityFrameworkCore.InMemory` | **Fast DB testing**      | Adds EF Core's InMemory provider - faster than real DB, more realistic than mocks |
| `dotnet add ... Moq`                                    | **Mocking framework**    | Adds Moq for creating fake implementations of interfaces                          |

### Testing Strategy for BlogApi

We'll implement a **layered testing approach** that covers both **unit tests** (services in isolation) and **integration tests** (HTTP endpoints end-to-end):

**🧪 Unit Tests** - Test services with EF Core InMemory database:

- **UserService**: CRUD operations (foundational example)
- **PostService**: Business logic + validation (user must exist to create post)
- **AuthService**: Complex dependencies requiring mocks (UserManager, Configuration)

**🌐 Integration Tests** - Test HTTP endpoints with WebApplicationFactory:

- **Public endpoints**: `GET /users`, `POST /users` (no authentication required)
- **Protected endpoints**: `POST /posts`, `GET /auth/me` (requires JWT, we'll use fake auth)

**Test directory structure**

```
BlogApiTesting/
├── BlogApiTesting.sln           # Solution file grouping both projects
├── BlogApi/                     # Main application project
│   ├── BlogApi.csproj
│   ├── Program.cs
│   ├── Services/
│   └── ...
└── BlogApi.Tests/               # Test project (sibling to BlogApi)
    ├── BlogApi.Tests.csproj
    ├── Unit/
    │   ├── UserServiceTests.cs  # EF InMemory examples (Create, Get, Update, Delete)
    │   ├── PostServiceTests.cs  # Business logic validation (user exists check)
    │   └── AuthServiceTests.cs  # Mocking complex dependencies (UserManager)
    ├── Integration/
    │   ├── TestHost.cs           # WebApplicationFactory setup with fake auth
    │   ├── UserEndpointsTests.cs # GET /users, POST /users (public endpoints)
    │   └── PostEndpointsTests.cs # POST /posts (protected endpoint)
    └── UnitTest1.cs             # Delete this default file
```

From now on:

### Run API in development mode:

`dotnet watch run --project BlogApi`

### Run API in production

`dotnet run --project BlogApi`

### Run tests

`dotnet test`

At this point, let's commit our changes!

### Unit tests with EF InMemory

Let's start creating our first unit tests for methods in our `UserService`

**Why EF InMemory instead of mocking?**

Our `UserService` directly uses EF Core's `ApplicationDbContext` to query the database. To properly unit test this service, we have two options:

1. **Mock the entire EF Core framework** - This would require mocking `DbContext`, `DbSet<T>`, and dozens of EF methods like `FindAsync()`, `Add()`, `SaveChangesAsync()`, LINQ operators, etc. This is complex and brittle.

2. **Use EF Core InMemory database** - This keeps the real EF Core behavior but replaces the storage with an in-memory provider. It's faster than a real database and simpler than mocking.

We choose **EF InMemory** because our `UserService` takes the responsibility of querying the database directly, so we want to test that EF integration works correctly.

**Better approach: Repository Pattern**

A better architectural approach, once you feel more confident with ASP.NET, is the **Repository Pattern**, where we create an interface that defines common data operations (CRUD):

```csharp
// Models/Interfaces/IUserRepository.cs
public interface IUserRepository
{
    Task<User?> GetAsync(Guid id);
    Task<IReadOnlyList<User>> ListAsync();
    Task<User> CreateAsync(User user);
    Task<User?> UpdateAsync(User user);
    Task<bool> DeleteAsync(Guid id);
}
```

Then implement it in `Infrastructure/Repositories/UserRepository.cs` using EF Core. This way, services like `UserService` depend on the simple interface instead of complex EF Core classes. Mocking 5-10 repository methods is much easier than mocking the entire EF framework.

For this lesson, we'll stick with the current approach to focus on testing concepts, but keep the Repository Pattern in mind for larger applications.

**Unit Test Example: UserService with EF InMemory**

```csharp
// BlogApi.Tests/Unit/UserServiceTests.cs
using Microsoft.EntityFrameworkCore;
using BlogApi.Infrastructure;
using BlogApi.Services;
using BlogApi.Models;

namespace BlogApi.Tests.Unit;

public class UserServiceTests
{
    // Helper method to create a fresh in-memory database for each test
    private static ApplicationDbContext CreateInMemoryDb()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString()) // Unique DB per test
            .Options;
        return new ApplicationDbContext(options);
    }

    [Fact]
    public async Task CreateAsync_ValidInput_CreatesUserSuccessfully()
    {
        // Arrange - Set up test data and dependencies
        await using var db = CreateInMemoryDb();
        var service = new UserService(db);

        // Act - Execute the method under test
        var user = await service.CreateAsync("Alice Johnson", "alice@example.com");

        // Assert - Verify the results
        Assert.NotEqual(Guid.Empty, user.Id);
        Assert.Equal("Alice Johnson", user.Name);
        Assert.Equal("alice@example.com", user.Email);
        Assert.True(user.CreatedAt <= DateTimeOffset.UtcNow);

        // Verify it was actually saved to the database
        var savedUser = await db.Users.FindAsync(user.Id);
        Assert.NotNull(savedUser);
        Assert.Equal(user.Name, savedUser!.Name);
    }

    [Fact]
    public async Task GetAsync_ExistingUser_ReturnsUser()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var service = new UserService(db);
        var created = await service.CreateAsync("Bob Smith", "bob@example.com");

        // Act
        var retrieved = await service.GetAsync(created.Id);

        // Assert
        Assert.NotNull(retrieved);
        Assert.Equal(created.Id, retrieved!.Id);
        Assert.Equal("Bob Smith", retrieved.Name);
    }

    [Fact]
    public async Task GetAsync_NonExistentUser_ReturnsNull()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var service = new UserService(db);

        // Act
        var user = await service.GetAsync(Guid.NewGuid());

        // Assert
        Assert.Null(user);
    }
}
```

**Key Testing Patterns Demonstrated:**

- **Arrange-Act-Assert**: Clear test structure separating setup, execution, and verification
- **Isolated Tests**: Each test gets its own database instance (`Guid.NewGuid().ToString()`)
- **Realistic Testing**: Tests actual EF Core behavior, not mocked behavior
- **Fast Execution**: In-memory database is much faster than real database
- **Database Verification**: Tests verify data was actually persisted

Run the tests with:

```bash
dotnet test
```

### Unit Test Example: PostService with Business Logic Validation

The `PostService` contains more complex business logic than `UserService` - it validates that a user exists before creating a post. This gives us good examples of testing both **happy path** scenarios and **error conditions**:

```csharp
// BlogApi.Tests/Unit/PostServiceTests.cs
using Microsoft.EntityFrameworkCore;
using BlogApi.Infrastructure;
using BlogApi.Services;
using BlogApi.Models;

namespace BlogApi.Tests.Unit;

public class PostServiceTests
{
    // Helper method to create a fresh in-memory database for each test
    private static ApplicationDbContext CreateInMemoryDb()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString()) // Unique DB per test
            .Options;
        return new ApplicationDbContext(options);
    }

    [Fact]
    public async Task CreateAsync_ValidUser_CreatesPostSuccessfully()
    {
        // Arrange - Set up test data and dependencies
        await using var db = CreateInMemoryDb();
        var userService = new UserService(db);
        var postService = new PostService(db);

        // Create a user first (posts require an existing user)
        var user = await userService.CreateAsync("Alice Johnson", "alice@example.com");

        // Act - Execute the method under test
        var post = await postService.CreateAsync(user.Id, "My First Post", "This is the content of my first post.");

        // Assert - Verify the results
        Assert.NotEqual(Guid.Empty, post.Id);
        Assert.Equal(user.Id, post.UserId);
        Assert.Equal("My First Post", post.Title);
        Assert.Equal("This is the content of my first post.", post.Content);
        Assert.True(post.PublishedAt <= DateTimeOffset.UtcNow);

        // Verify it was actually saved to the database
        var savedPost = await db.Posts.FindAsync(post.Id);
        Assert.NotNull(savedPost);
        Assert.Equal(post.Title, savedPost!.Title);
    }

    [Fact]
    public async Task CreateAsync_NonExistentUser_ThrowsArgumentException()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var postService = new PostService(db);
        var fakeUserId = Guid.NewGuid(); // User that doesn't exist

        // Act & Assert - Verify exception is thrown
        var exception = await Assert.ThrowsAsync<ArgumentException>(
            () => postService.CreateAsync(fakeUserId, "Post Title", "Post Content")
        );

        Assert.Equal("User not found (Parameter 'userId')", exception.Message);
    }

    [Fact]
    public async Task ListByUserAsync_ExistingUserWithPosts_ReturnsUserPosts()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var userService = new UserService(db);
        var postService = new PostService(db);

        // Create two users
        var alice = await userService.CreateAsync("Alice", "alice@example.com");
        var bob = await userService.CreateAsync("Bob", "bob@example.com");

        // Create posts for both users
        await postService.CreateAsync(alice.Id, "Alice Post 1", "Content 1");
        await postService.CreateAsync(alice.Id, "Alice Post 2", "Content 2");
        await postService.CreateAsync(bob.Id, "Bob Post 1", "Content 3");

        // Act - Get posts for Alice only
        var alicePosts = await postService.ListByUserAsync(alice.Id);

        // Assert
        Assert.Equal(2, alicePosts.Count);
        Assert.All(alicePosts, post => Assert.Equal(alice.Id, post.UserId));
        Assert.Contains(alicePosts, p => p.Title == "Alice Post 1");
        Assert.Contains(alicePosts, p => p.Title == "Alice Post 2");
    }

    [Fact]
    public async Task UpdateAsync_ExistingPost_UpdatesSuccessfully()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var userService = new UserService(db);
        var postService = new PostService(db);

        var user = await userService.CreateAsync("Author", "author@example.com");
        var post = await postService.CreateAsync(user.Id, "Original Title", "Original Content");

        // Act - Update only the title
        var updatedPost = await postService.UpdateAsync(post.Id, "Updated Title", null);

        // Assert
        Assert.NotNull(updatedPost);
        Assert.Equal("Updated Title", updatedPost!.Title);
        Assert.Equal("Original Content", updatedPost.Content); // Content unchanged

        // Verify changes were persisted
        var savedPost = await db.Posts.FindAsync(post.Id);
        Assert.Equal("Updated Title", savedPost!.Title);
    }

    [Fact]
    public async Task DeleteAsync_ExistingPost_DeletesSuccessfully()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var userService = new UserService(db);
        var postService = new PostService(db);

        var user = await userService.CreateAsync("Author", "author@example.com");
        var post = await postService.CreateAsync(user.Id, "Post to Delete", "Content");

        // Act
        var result = await postService.DeleteAsync(post.Id);

        // Assert
        Assert.True(result);

        // Verify post no longer exists
        var deletedPost = await db.Posts.FindAsync(post.Id);
        Assert.Null(deletedPost);
    }

    [Fact]
    public async Task DeleteAsync_NonExistentPost_ReturnsFalse()
    {
        // Arrange
        await using var db = CreateInMemoryDb();
        var postService = new PostService(db);

        // Act
        var result = await postService.DeleteAsync(Guid.NewGuid());

        // Assert
        Assert.False(result);
    }
}
```

**Key Testing Patterns for Business Logic:**

- **Testing Prerequisites**: `CreateAsync_ValidUser_CreatesPostSuccessfully` shows how to set up required data (creating a user first)
- **Exception Testing**: `CreateAsync_NonExistentUser_ThrowsArgumentException` uses `Assert.ThrowsAsync<T>()` to verify proper error handling
- **Data Filtering**: `ListByUserAsync_ExistingUserWithPosts_ReturnsUserPosts` tests queries that filter results
- **Partial Updates**: `UpdateAsync_ExistingPost_UpdatesSuccessfully` tests optional parameters (only updating title, leaving content unchanged)
- **Boolean Returns**: `DeleteAsync_*` tests show how to verify both success and failure scenarios for methods returning `bool`

These tests demonstrate more complex scenarios than the basic CRUD operations in `UserServiceTests`, including business rule validation and edge cases.

### Unit Test Example: AuthService with Complex Dependencies (Mocking Required)

The `AuthService` depends on `UserManager<User>` and `IConfiguration` - complex external dependencies that are difficult to set up in tests. This is the perfect scenario for **mocking** instead of using real implementations.

We know a **Mock** is a fake implementation of an interface or class that you control completely in your tests. Instead of using real dependencies (which might be slow, unreliable, or hard to set up), you create a "fake" version that behaves exactly how you want for your test.

**What is Moq?**

**Moq** (pronounced "mock-you") is the most popular mocking framework for .NET. It allows you to:

1. **Create fake objects** that implement interfaces or inherit from classes
2. **Define behavior** - specify what methods should return or do when called
3. **Verify interactions** - confirm that certain methods were called with expected parameters

**Basic Moq Concepts:**

```csharp
// 1. Create a mock of an interface
var mockRepository = new Mock<IUserRepository>();

// 2. Setup behavior - define what methods return
mockRepository.Setup(repo => repo.GetAsync(It.IsAny<Guid>()))
              .ReturnsAsync(new User { Name = "Test User" });

// 3. Use the mock object
IUserRepository fakeRepo = mockRepository.Object;
var user = await fakeRepo.GetAsync(Guid.NewGuid()); // Returns our fake user

// 4. Verify interactions - confirm methods were called
mockRepository.Verify(repo => repo.GetAsync(It.IsAny<Guid>()), Times.Once);
```

**Why Mock Instead of Real Objects?**

| Real Dependencies                          | Mock Dependencies                         |
| ------------------------------------------ | ----------------------------------------- |
| ❌ Slow (database, network calls)          | ✅ Fast (in-memory)                       |
| ❌ Unreliable (external services can fail) | ✅ Predictable (you control the behavior) |
| ❌ Hard to test edge cases                 | ✅ Easy to simulate any scenario          |
| ❌ Complex setup required                  | ✅ Simple setup in each test              |

**Moq Syntax Guide:**

```csharp
// Setup method to return a value
mock.Setup(m => m.GetUser(42)).Returns(new User());

// Setup async method
mock.Setup(m => m.GetUserAsync(42)).ReturnsAsync(new User());

// Setup method with any parameter
mock.Setup(m => m.GetUser(It.IsAny<int>())).Returns(new User());

// Setup method to throw an exception
mock.Setup(m => m.GetUser(99)).Throws(new UserNotFoundException());

// Verify a method was called once
mock.Verify(m => m.GetUser(42), Times.Once);

// Verify a method was never called
mock.Verify(m => m.DeleteUser(It.IsAny<int>()), Times.Never);

// Verify method called with specific parameters
mock.Verify(m => m.CreateUser(It.Is<User>(u => u.Name == "Alice")), Times.Once);
```

```csharp
// BlogApi.Tests/Unit/AuthServiceTests.cs
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.Configuration;
using Moq;
using BlogApi.Services;
using BlogApi.Models;
using BlogApi.Dtos.Auth;

namespace BlogApi.Tests.Unit;

public class AuthServiceTests
{
    private static Mock<UserManager<User>> CreateMockUserManager()
    {
        // UserManager requires a complex constructor, so we mock it with minimal setup
        var store = new Mock<IUserStore<User>>();
        return new Mock<UserManager<User>>(
            store.Object, null, null, null, null, null, null, null, null);
    }

    private static Mock<IConfiguration> CreateMockConfiguration()
    {
        var mockConfig = new Mock<IConfiguration>();

        // Mock JWT configuration values
        mockConfig.Setup(c => c["Jwt:Key"]).Returns("super-secret-jwt-signing-key-that-is-at-least-256-bits-long-for-hmac-sha256");
        mockConfig.Setup(c => c["Jwt:Issuer"]).Returns("BlogApi");
        mockConfig.Setup(c => c["Jwt:Audience"]).Returns("BlogApi-Users");
        mockConfig.Setup(c => c["Jwt:ExpiryMinutes"]).Returns("60");

        return mockConfig;
    }

    [Fact]
    public async Task RegisterAsync_ValidInput_ReturnsSuccess()
    {
        // Arrange
        var mockUserManager = CreateMockUserManager();
        var mockConfig = CreateMockConfiguration();
        var authService = new AuthService(mockUserManager.Object, mockConfig.Object);

        var request = new RegisterRequestDto
        {
            Name = "Alice Johnson",
            Email = "alice@example.com",
            Password = "SecurePassword123!"
        };

        // Mock successful user creation
        mockUserManager.Setup(um => um.CreateAsync(It.IsAny<User>(), It.IsAny<string>()))
            .ReturnsAsync(IdentityResult.Success);

        // Act
        var result = await authService.RegisterAsync(request);

        // Assert
        Assert.True(result.Success);
        Assert.Empty(result.Errors);

        // Verify UserManager was called with correct parameters
        mockUserManager.Verify(um => um.CreateAsync(
            It.Is<User>(u => u.Email == "alice@example.com" && u.Name == "Alice Johnson"),
            "SecurePassword123!"
        ), Times.Once);
    }

    [Fact]
    public async Task LoginAsync_ValidCredentials_ReturnsAuthToken()
    {
        // Arrange
        var mockUserManager = CreateMockUserManager();
        var mockConfig = CreateMockConfiguration();
        var authService = new AuthService(mockUserManager.Object, mockConfig.Object);

        var request = new LoginRequestDto
        {
            Email = "alice@example.com",
            Password = "SecurePassword123!"
        };

        var existingUser = new User
        {
            Id = Guid.NewGuid(),
            Email = "alice@example.com",
            Name = "Alice Johnson",
            UserName = "alice@example.com"
        };

        // Mock successful user lookup and password check
        mockUserManager.Setup(um => um.FindByEmailAsync("alice@example.com"))
            .ReturnsAsync(existingUser);
        mockUserManager.Setup(um => um.CheckPasswordAsync(existingUser, "SecurePassword123!"))
            .ReturnsAsync(true);

        // Act
        var result = await authService.LoginAsync(request);

        // Assert
        Assert.NotNull(result);
        Assert.NotNull(result!.Token);
        Assert.True(result.ExpiresAtUtc > DateTime.UtcNow);

        // Verify the JWT token contains expected claims (basic validation)
        Assert.True(result.Token.Length > 50); // JWT tokens are typically long
    }

    [Fact]
    public async Task LoginAsync_InvalidPassword_ReturnsNull()
    {
        // Arrange
        var mockUserManager = CreateMockUserManager();
        var mockConfig = CreateMockConfiguration();
        var authService = new AuthService(mockUserManager.Object, mockConfig.Object);

        var request = new LoginRequestDto
        {
            Email = "alice@example.com",
            Password = "WrongPassword123!"
        };

        var existingUser = new User { Id = Guid.NewGuid(), Email = "alice@example.com", Name = "Alice Johnson" };

        // Mock user found but password check fails
        mockUserManager.Setup(um => um.FindByEmailAsync("alice@example.com")).ReturnsAsync(existingUser);
        mockUserManager.Setup(um => um.CheckPasswordAsync(existingUser, "WrongPassword123!")).ReturnsAsync(false);

        // Act
        var result = await authService.LoginAsync(request);

        // Assert
        Assert.Null(result);
    }
}
```

**Key Mocking Patterns for Complex Dependencies:**

- **Complex Constructor Mocking**: `UserManager<User>` requires multiple dependencies, so we create helper methods to set up mocks
- **Configuration Mocking**: Mock `IConfiguration` to return test values for JWT settings without needing real config files
- **Behavior Verification**: `mockUserManager.Verify()` ensures methods were called with expected parameters
- **Setup vs Verify**: `Setup()` defines what mocked methods return, `Verify()` confirms they were called correctly
- **Return Value Mocking**: Control exactly what `FindByEmailAsync()` and `CheckPasswordAsync()` return for different test scenarios

**Understanding the AuthService Mock Examples:**

Let's break down what's happening in the AuthService tests:

```csharp
// 1. Create mock UserManager (complex dependency)
var mockUserManager = CreateMockUserManager();

// 2. Setup successful user creation
mockUserManager.Setup(um => um.CreateAsync(It.IsAny<User>(), It.IsAny<string>()))
    .ReturnsAsync(IdentityResult.Success);

// 3. Execute the real AuthService method
var result = await authService.RegisterAsync(request);

// 4. Verify the mock was called correctly
mockUserManager.Verify(um => um.CreateAsync(
    It.Is<User>(u => u.Email == "alice@example.com"),
    "SecurePassword123!"
), Times.Once);
```

**What this accomplishes:**

- **Isolates the test**: We test only `AuthService` logic, not `UserManager` complexity
- **Controls behavior**: We decide that `CreateAsync` succeeds (returns `IdentityResult.Success`)
- **Verifies interaction**: We confirm `AuthService` calls `UserManager` with correct parameters
- **Fast execution**: No real user creation, database calls, or password hashing

**Mock vs Real Object Comparison:**

| Aspect           | Real UserManager                                            | Mock UserManager                             |
| ---------------- | ----------------------------------------------------------- | -------------------------------------------- |
| **Setup**        | Requires Entity Framework, database, Identity configuration | `new Mock<UserManager<User>>()`              |
| **Speed**        | Slow (database operations, password hashing)                | Fast (in-memory)                             |
| **Reliability**  | Can fail due to database issues                             | Always behaves as programmed                 |
| **Edge Cases**   | Hard to trigger specific error conditions                   | Easy to simulate any scenario                |
| **Verification** | Can't verify internal method calls                          | Can verify exact method calls and parameters |

**When to Mock vs EF InMemory:**

- **Mock**: External services (UserManager, IConfiguration, HttpClient, third-party APIs, complex framework classes)
- **EF InMemory**: Database operations where you want to test actual EF Core behavior (simple CRUD, queries, relationships)

**Key Moq Benefits:**

1. **Speed**: Tests run in milliseconds instead of seconds
2. **Reliability**: Tests never fail due to external dependencies
3. **Isolation**: Test only your code, not third-party libraries
4. **Verification**: Confirm your code calls dependencies correctly
5. **Edge Cases**: Easily simulate error conditions, timeouts, exceptions

### Summary

- You set up **xUnit** and created a **Tests** project
- You wrote **unit tests** that isolate services and compared **mocks** vs **EF InMemory**
- You adopted simple patterns to keep tests fast, clear, and reliable

**Useful references**

- xUnit docs: [https://xunit.net](https://xunit.net)
- EF Core InMemory: [https://learn.microsoft.com/ef/core/testing/in-memory](https://learn.microsoft.com/ef/core/testing/in-memory)
