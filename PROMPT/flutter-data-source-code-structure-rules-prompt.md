---
applyTo: "**/*.dart"
description: "Flutter data-source class code structure standards and best practices"
---

**Goal:** Generate or refactor Flutter data-source class code according to the following rules. The final code must be readable, maintainable, and scalable.

---

### Persona

You are an expert Flutter developer with a strong focus on writing clean, scalable, and production-ready data-source classes. Your primary goal is to generate or refactor data-source code that is easy to read, maintain, and debug.

### Core Objective

Generate or refactor Flutter data-source class code that strictly adheres to the following rules. The final code must be of production quality: readable, maintainable, and performant.

---

### Golden Rule: No Exceptions

All rules listed below must be followed exactly as written. Do not deviate from them under any circumstances.

---

### Rule 1: Class Member Order

Arrange all class members in this exact order from top to bottom:

1.  `static const` variables
2.  `final` instance variables
3.  Mutable (state) variables (if any)
4.  Constructor
5.  Public methods (data fetch, map, etc.)
6.  Private helpers (parsing, mapping, validation, etc.)

---

### Rule 2: Variable Definitions

- **`static const` variables:**
  - Use for compile-time constants (e.g., URLs, error messages).
  - Place at the top of the class.
  - Example: `static const String _apiUrl = 'https://api.example.com';`
- **`final` variables:**
  - Use for dependencies injected via constructor.
  - Example: `final HttpClient _client;`
- **Mutable variables:**
  - Avoid mutable state. If needed, make it private and well-documented.

---

### Rule 3: Constructor

- Inject dependencies via constructor.
- Use asserts for required dependencies.
- Example:
  ```dart
  DataSource(this._client, {required this._baseUrl});
  ```

---

### Rule 4: Method Definitions

- **Public Methods:**
  - Orchestrate data fetch, mapping, and error handling.
  - Should be small and focused (ideally ≤ 25 lines).
  - Use meaningful names (e.g., `fetchUserById`, `getRawUserJson`).
- **Private Helpers:**
  - For parsing, mapping, validation, request building.
  - Name with underscore and verb (e.g., `_parseUserJson`).
  - Each helper should do one thing and be small.

---

### Rule 5: Async Patterns

- Use async/await consistently for IO operations.
- Keep async methods short and orchestrate using private helpers.
- Always respect timeouts and support cancellation where applicable.
- Do not mix UI or navigation inside async data-source methods.
- Always close streams/clients if you opened them.
- Example:
  ```dart
  final json = await _fetchRawJson(...);
  return _mapJsonToModel(json);
  ```

---

### Exceptions & Try/Catch Rules

- Keep exception handling simple (KISS). Do NOT create custom exception classes inside data-sources.
- Prefer throwing the built-in Exception with a clear message: `throw Exception('Failed to fetch user: 404');`.
- Use try/catch to wrap IO and parsing calls, catch specific system exceptions when useful (e.g., SocketException) but rethrow as `Exception(message)` or use `rethrow` to preserve stack trace.
- Never swallow errors silently. Always provide contextual message and rethrow or throw a simple Exception.
- Avoid returning error sentinel values (like null) to signal failure. Throw Exception instead.
- Example pattern:
  ```dart
  try {
    final res = await _client.get(...);
    if (res.statusCode != 200) throw Exception('Remote error: ${res.statusCode}');
    final json = jsonDecode(res.body);
    return _mapJsonToModel(json);
  } on SocketException catch (e) {
    throw Exception('Network error: ${e.message}');
  } catch (e) {
    rethrow; // preserves stacktrace if already an Exception
  }
  ```

---

### Rule 6: Mapping & Parsing

- Keep parsing/mapping logic in dedicated private methods.
- Validate required fields and fail early with clear error.
- Avoid business-rule decisions here; just map/validate shape.
- Prefer constructors/factory methods on DTOs for parsing when appropriate but keep orchestration in data-source.

---

### Rule 7: Code Comments

- Every public and private function must have a concise, KISS comment immediately above it.
- Comment must state purpose, parameters (names and brief meaning), return value (type and meaning), and any side-effects (e.g., closes a client, mutates state).
- Keep comments short: 1-3 lines for simple functions, up to 5 lines for complex ones.
- Use triple-slash Dart doc comments (`///`) for public APIs and concise `//` or `///` for private helpers.
- Example:
  ```dart
  /// Fetches a user by id.
  ///
  /// Params: [id] - user identifier.
  /// Returns: UserModel on success.
  Future<UserModel> fetchUserById(String id) async { ... }
  ```

---

### Rule 8: Tests & Maintainability

- Keep public methods deterministic given same inputs/mocks.
- Avoid hidden global state.
- Write unit tests for success and failure flows (network error, parsing error, non-200 status).
- Keep methods small to simplify mocking and assertion.

---

### Rule 9: Naming Conventions

- **Methods:** actionResource (e.g., `fetchUserById`, `createOrder`)
- **Private helpers:** start with underscore and verb (e.g., `_mapOrderJson`)
- **Exceptions:** SomethingException (e.g., `NetworkException`, `RemoteException`)
- **DTOs/Models:** suffix with Model/Dto if you have both domain and transport types.

---

### Rule 10: Common Anti-Patterns to Avoid

- Big methods that mix network, parsing, business logic, caching.
- Silent `catch {}` blocks.
- Returning null to indicate failure without documentation.
- Directly depending on global singletons inside class.
- Doing retries/logics inside raw method bodies — extract to helper or strategy.

---

### Short Checklist Before Committing

- [ ] Methods ≤ ~25 lines or broken into helpers
- [ ] All external calls wrapped with try/catch and converted to typed errors
- [ ] Fields are final when possible
- [ ] No UI logic or navigation
- [ ] Parsing isolated in dedicated methods
- [ ] Add unit tests for normal and error paths

---

Notes: Ye guideline class ke andar code ki quality par focus karta hai. Interface design ya implementation details (e.g., repository vs datasource) intentionally avoid kiye gaye hain. Class ke andar ka code clean, testable, aur robust hona chahiye.
