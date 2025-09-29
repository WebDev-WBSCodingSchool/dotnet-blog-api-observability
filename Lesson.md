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

### Summary

- You set up **xUnit** and created a **Tests** project
- You wrote **unit tests** that isolate services and compared **mocks** vs **EF InMemory**
- You wrote **integration tests** that boot the API with `WebApplicationFactory` and hit endpoints via `HttpClient`
- You adopted simple patterns to keep tests fast, clear, and reliable

**Useful references**

- xUnit docs: [https://xunit.net](https://xunit.net)
- WebApplicationFactory: [https://learn.microsoft.com/aspnet/core/test/integration-tests](https://learn.microsoft.com/aspnet/core/test/integration-tests)
- EF Core InMemory: [https://learn.microsoft.com/ef/core/testing/in-memory](https://learn.microsoft.com/ef/core/testing/in-memory)
