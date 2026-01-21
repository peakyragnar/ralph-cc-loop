---
name: test-quality
description: Analyze test suite quality and generate stories to fix weak tests
arguments:
  project_path:
    description: Path to project directory
    required: true
  run_tests:
    description: Run tests to detect flaky tests (slower but more thorough)
    required: false
    default: false
---

# Test Quality Validation Skill

Analyze test suites for quality issues across any tech stack. Generate prioritized stories to fix weak tests, false positives, and environment mismatches.

## What This Skill Does

1. **Detects test framework and patterns** - Works with pytest, Jest, Go testing, RSpec, etc.
2. **Analyzes environment parity** - Compares test setup vs production configuration
3. **Finds tests with no assertions** - Identifies tests that always pass
4. **Detects over-mocked tests** - Tests that mock everything and don't test real code
5. **Identifies flaky tests** - Tests with non-deterministic failures
6. **Generates prioritized fix stories** - Ralph-compatible PRD format

## Usage

```bash
# Quick analysis
claude /test-quality ~/Projects/my-app

# Thorough analysis (runs tests to detect flakiness)
claude /test-quality ~/Projects/my-app --run-tests
```

## Output

- `test-quality-prd.json` - Prioritized fix stories (Ralph-compatible)
- `TEST_QUALITY_REPORT.md` - Detailed findings report

## Why This Matters

**Real Example**: FitnessCoach tests used `create_all()` instead of Alembic migrations. Tests passed with buggy enum definitions because test DB matched buggy models. Production used correct schema → 500 errors.

**Root Cause**: Tests don't match production environment, weak acceptance criteria, no validation that tests are meaningful.

**Solution**: This skill catches these issues before they reach production.

---

# SKILL IMPLEMENTATION INSTRUCTIONS

## Phase 1: Project Context & Tooling Detection (CRITICAL FIRST STEP)

### Step 1.1: Read Project Instructions

**CRITICAL**: Always read CLAUDE.md first if it exists. This file contains project-specific conventions that override default behavior.

```bash
# Check for project instructions
if [ -f "CLAUDE.md" ]; then
    echo "📋 Found CLAUDE.md - reading project conventions..."
    # Extract key information:
    # - Preferred tooling (uv, npm, go, etc.)
    # - Test patterns and requirements
    # - Quality standards
    # - Project-specific testing instructions
fi
```

**Extract from CLAUDE.md**:
- Tooling preferences (e.g., "Always use `uv run` for Python commands")
- Test environment setup requirements
- Quality gates and standards
- Project-specific test patterns

**Why**: All generated stories MUST follow project conventions. If CLAUDE.md says "use uv", all commands must use `uv run`.

### Step 1.2: Detect Project Tooling

**Python Projects**:
```bash
# Priority order (most specific to least):
1. Check CLAUDE.md for explicit tooling directive
2. uv: Look for uv.lock, pyproject.toml with [tool.uv]
3. poetry: Look for poetry.lock, pyproject.toml with [tool.poetry]
4. pip: Look for requirements.txt, setup.py
```

**JavaScript/TypeScript Projects**:
```bash
1. Check CLAUDE.md for explicit tooling directive
2. pnpm: Look for pnpm-lock.yaml
3. yarn: Look for yarn.lock
4. npm: Look for package-lock.json
5. bun: Look for bun.lockb
```

**Go Projects**:
```bash
1. Check CLAUDE.md for explicit tooling directive
2. go modules: Look for go.mod (standard)
```

**Ruby Projects**:
```bash
1. Check CLAUDE.md for explicit tooling directive
2. bundler: Look for Gemfile.lock
```

**Store detected tooling** in a variable for story generation:
```json
{
  "tooling": {
    "package_manager": "uv",
    "test_runner": "pytest",
    "migration_tool": "alembic",
    "command_prefix": "uv run"
  }
}
```

### Step 1.3: Detect Test Framework

**Python**:
- pytest: Look for `pytest.ini`, `pyproject.toml [tool.pytest]`, or imports of `import pytest`
- unittest: Look for `import unittest`, `TestCase` classes
- nose: Look for `import nose`

**JavaScript/TypeScript**:
- Jest: Look for `jest.config.js`, `package.json` scripts with `jest`
- Mocha: Look for `.mocharc.json`, imports of `describe`/`it` from mocha
- Vitest: Look for `vitest.config.js`
- AVA: Look for `ava.config.js`

**Go**:
- Standard testing: Look for `*_test.go` files, `import "testing"`
- Testify: Look for `github.com/stretchr/testify` imports

**Ruby**:
- RSpec: Look for `spec/` directory, `.rspec` file
- Minitest: Look for `test/` directory, `require 'minitest'`

### Step 1.4: Detect Migration/Schema Management

**Python**:
- Alembic: Look for `alembic/` directory, `alembic.ini`
- Django: Look for `manage.py`, `migrations/` directories
- SQLAlchemy: Look for `Base.metadata.create_all` in code

**JavaScript/TypeScript**:
- TypeORM: Look for `ormconfig.json`, migration files
- Prisma: Look for `prisma/` directory, `schema.prisma`
- Sequelize: Look for `migrations/` directory
- Knex: Look for `knexfile.js`

**Go**:
- golang-migrate: Look for `migrations/` directory
- goose: Look for migration files
- Atlas: Look for `atlas.hcl`

**Ruby**:
- ActiveRecord: Look for `db/migrate/` directory
- Sequel: Look for migration files

## Phase 2: Test File Discovery

### Step 2.1: Find All Test Files

Use technology-specific patterns:

**Python**:
```bash
# Find test files
find . -type f -name "test_*.py" -o -name "*_test.py"
find . -type f -path "*/tests/*.py"
```

**JavaScript/TypeScript**:
```bash
# Find test files
find . -type f -name "*.test.js" -o -name "*.test.ts"
find . -type f -name "*.spec.js" -o -name "*.spec.ts"
find . -type f -path "*/__tests__/*.js" -o -path "*/__tests__/*.ts"
```

**Go**:
```bash
# Find test files
find . -type f -name "*_test.go"
```

**Ruby**:
```bash
# Find test files
find . -type f -path "*/spec/*_spec.rb"
find . -type f -path "*/test/*_test.rb"
```

### Step 2.2: Analyze Test Configuration

**Look for**:
- Test fixtures/setup files (conftest.py, setupTests.js, etc.)
- Test database configuration
- Mock/stub configuration
- Environment variables for testing
- CI/CD test configuration (.github/workflows, .gitlab-ci.yml)

**Check**:
```bash
# Python
- conftest.py (pytest fixtures)
- tests/fixtures.py
- .env.test

# JavaScript
- setupTests.js
- jest.setup.js
- vitest.setup.js

# Go
- testdata/ directories
- test helpers

# Ruby
- spec/spec_helper.rb
- spec/rails_helper.rb
```

## Phase 3: Quality Analysis (Core Detection Logic)

### Analysis 3.1: Environment Parity Check

**CRITICAL**: Tests should use the same schema setup as production.

**Python + SQLAlchemy + Alembic**:
```python
# BAD PATTERN - Bypasses migrations
Base.metadata.create_all(engine)
Base.metadata.create_all(bind=engine)

# GOOD PATTERN - Uses migrations
from alembic import command
from alembic.config import Config
config = Config("alembic.ini")
command.upgrade(config, "head")

# OR
subprocess.run(["alembic", "upgrade", "head"])
```

**Detection Logic**:
1. Search test files for `create_all` usage
2. Check if Alembic migrations exist in `alembic/` directory
3. If migrations exist but tests use `create_all` → **CRITICAL ISSUE**

**JavaScript + TypeORM**:
```typescript
// BAD PATTERN - Bypasses migrations
await connection.synchronize();

// GOOD PATTERN - Uses migrations
await connection.runMigrations();
```

**Detection Logic**:
1. Search for `.synchronize()` in test files
2. Check if migrations exist
3. If migrations exist but tests use `synchronize()` → **CRITICAL ISSUE**

**Go + golang-migrate**:
```go
// BAD PATTERN - Manual schema creation
db.Exec("CREATE TABLE users ...")

// GOOD PATTERN - Uses migrations
migrate.Up()
```

**Issue Template** (Critical Priority 1):
```json
{
  "id": "TQ-ENV-001",
  "title": "Fix test environment to match production (use migrations)",
  "description": "Test fixtures use {BAD_PATTERN} which bypasses migrations, causing test DB schema to diverge from production. This can hide bugs that only appear in production.",
  "acceptanceCriteria": [
    "Read CLAUDE.md to understand project conventions and tooling",
    "Identify all places where tests create schema ({LOCATIONS})",
    "Replace with migration-based setup ({MIGRATION_COMMAND})",
    "Use detected tooling for all commands (e.g., '{COMMAND_PREFIX} alembic upgrade head')",
    "Verify tests still pass with production-like schema",
    "Document test environment setup in tests/README.md"
  ],
  "priority": 1,
  "impact": "Critical - prevents production bugs from environment mismatch",
  "locations": ["{FILE}:{LINE}"],
  "pattern": "{BAD_PATTERN}"
}
```

### Analysis 3.2: No Assertions Detection

**Goal**: Find tests that execute code but don't verify results.

**Detection Patterns**:

**Python**:
```python
# NO ASSERTIONS - Always passes
def test_create_user():
    user = create_user("test@test.com")
    # No assert, no verification!

# Has assertions (good)
def test_create_user():
    user = create_user("test@test.com")
    assert user.email == "test@test.com"
    assert user.id is not None
```

**Detection Logic**:
1. Parse test functions
2. Count assertions: `assert`, `self.assert*`, `pytest.raises`, `with raises`
3. If function > 3 lines and 0 assertions → **CRITICAL ISSUE**

**JavaScript**:
```javascript
// NO ASSERTIONS - Always passes
test('creates user', async () => {
  await createUser({ email: 'test@test.com' });
  // No expect!
});

// Has assertions (good)
test('creates user', async () => {
  const user = await createUser({ email: 'test@test.com' });
  expect(user.email).toBe('test@test.com');
  expect(user.id).toBeDefined();
});
```

**Detection Logic**:
1. Parse test functions
2. Count assertions: `expect(`, `assert(`, `should.`
3. If function > 3 lines and 0 assertions → **CRITICAL ISSUE**

**Go**:
```go
// NO ASSERTIONS - Always passes
func TestCreateUser(t *testing.T) {
    CreateUser("test@test.com")
    // No assertions!
}

// Has assertions (good)
func TestCreateUser(t *testing.T) {
    user, err := CreateUser("test@test.com")
    assert.NoError(t, err)
    assert.Equal(t, "test@test.com", user.Email)
}
```

**Detection Logic**:
1. Parse test functions
2. Count assertions: `assert.`, `require.`, `if err != nil { t.Error`
3. If function > 3 lines and 0 assertions → **CRITICAL ISSUE**

**Issue Template** (Critical Priority 1):
```json
{
  "id": "TQ-ASSERT-001",
  "title": "Add assertions to {COUNT} tests with no verification",
  "description": "Found {COUNT} tests that execute code but don't verify results. These always pass even if code is broken.",
  "acceptanceCriteria": [
    "Identify all tests with 0 assertions",
    "For each test: determine what should be verified (return values, state changes, side effects)",
    "Add meaningful assertions using {TEST_FRAMEWORK} patterns",
    "Verify tests now catch real bugs by temporarily breaking the code",
    "Run full test suite with {COMMAND_PREFIX} {TEST_COMMAND} to confirm all pass"
  ],
  "priority": 1,
  "impact": "Critical - tests currently provide false confidence",
  "locations": ["{FILE}:{LINE}"],
  "count": "{COUNT}"
}
```

### Analysis 3.3: Excessive Mocking Detection

**Goal**: Find tests that mock so much they don't test real code.

**Detection Patterns**:

**Python**:
```python
# OVER-MOCKED - Not testing real code
@patch('app.database')
@patch('app.email_service')
@patch('app.external_api')
def test_create_user(mock_api, mock_email, mock_db):
    create_user("test@test.com")
    assert True  # What does this test?

# BALANCED - Tests real integration
def test_create_user(db_session):  # Real test DB
    user = create_user("test@test.com")
    assert User.query.count() == 1  # Verifies DB write
```

**Detection Logic**:
1. Count `@patch`, `@mock.patch`, `monkeypatch` decorators per test
2. If test has 3+ mocks → Flag for review
3. Check if test DB fixtures exist (e.g., `db_session`)
4. If 3+ mocks AND no real DB → **HIGH PRIORITY ISSUE**

**JavaScript**:
```javascript
// OVER-MOCKED
jest.mock('./database');
jest.mock('./emailService');
jest.mock('./externalApi');
test('creates user', async () => {
  await createUser({ email: 'test@test.com' });
  expect(true).toBe(true); // Meaningless!
});

// BALANCED
test('creates user', async () => {
  // Uses real test DB
  const user = await createUser({ email: 'test@test.com' });
  const dbUser = await User.findOne({ email: 'test@test.com' });
  expect(dbUser).toBeDefined();
});
```

**Detection Logic**:
1. Count `jest.mock()`, `vi.mock()`, `sinon.stub()` calls
2. If test has 3+ mocks → Flag for review
3. Check if test uses real DB connection
4. If 3+ mocks AND no real DB → **HIGH PRIORITY ISSUE**

**Issue Template** (High Priority 3):
```json
{
  "id": "TQ-MOCK-001",
  "title": "Replace over-mocked tests with integration tests",
  "description": "Found {COUNT} tests that mock >{THRESHOLD}% of dependencies. These tests don't validate real code paths and integration bugs slip through.",
  "acceptanceCriteria": [
    "Identify tests that mock >80% of dependencies",
    "For each over-mocked test, determine which dependencies should be real",
    "Create integration test versions using real test database and real (or test-double) external services",
    "Keep unit tests for pure algorithmic logic",
    "Ensure integration tests catch real integration bugs (test by breaking integrations)",
    "Run: {COMMAND_PREFIX} {TEST_COMMAND} to verify all tests pass"
  ],
  "priority": 3,
  "impact": "High - current tests don't validate actual behavior",
  "locations": ["{FILE}:{LINE}"],
  "count": "{COUNT}"
}
```

### Analysis 3.4: Flaky Test Detection (Optional)

**Only run if `--run-tests` flag is true** (slower but more thorough).

**Detection Logic**:
1. Run test suite 10 times
2. Track which tests fail intermittently
3. Flag tests that fail 1-9 times out of 10

**Common Flaky Patterns**:

**Python - Async/Race Conditions**:
```python
# FLAKY - Race condition
async def test_concurrent_updates():
    await asyncio.gather(
        update_counter(),
        update_counter()
    )
    assert counter == 2  # Sometimes fails!

# FIXED - Proper synchronization
async def test_concurrent_updates():
    async with counter_lock:
        await asyncio.gather(
            update_counter(),
            update_counter()
        )
    assert counter == 2
```

**JavaScript - Timing Dependencies**:
```javascript
// FLAKY - Timing assumption
test('debounced function', async () => {
  debouncedFn();
  await new Promise(resolve => setTimeout(resolve, 100));
  expect(fn).toHaveBeenCalled(); // Sometimes too slow!
});

// FIXED - Wait for condition
test('debounced function', async () => {
  debouncedFn();
  await waitFor(() => expect(fn).toHaveBeenCalled());
});
```

**Detection Command**:
```bash
# Run tests multiple times
for i in {1..10}; do
  {COMMAND_PREFIX} {TEST_COMMAND} --tb=short > test_run_$i.log 2>&1
  echo "Run $i: $?"
done

# Analyze results
grep -l "FAILED" test_run_*.log | wc -l
# If 1-9 runs failed → Flaky tests detected
```

**Issue Template** (High Priority 4):
```json
{
  "id": "TQ-FLAKY-001",
  "title": "Fix {COUNT} flaky tests with non-deterministic failures",
  "description": "Tests intermittently fail due to race conditions, timing dependencies, or other non-deterministic behavior. Failed {FAIL_COUNT}/10 runs.",
  "acceptanceCriteria": [
    "Run test suite 10 times to identify flaky tests: {COMMAND_PREFIX} {TEST_COMMAND}",
    "For each flaky test, identify root cause (race condition, timing, test pollution, etc.)",
    "Fix root causes: add proper awaits, use deterministic mocks, fix race conditions, ensure test isolation",
    "Run tests 100 times to verify 100% success rate",
    "Document async testing patterns and best practices in tests/README.md"
  ],
  "priority": 4,
  "impact": "High - flaky tests reduce CI/CD confidence and waste developer time",
  "locations": ["{FILE}:{LINE}"],
  "count": "{COUNT}",
  "failure_rate": "{FAIL_COUNT}/10"
}
```

### Analysis 3.5: Hardcoded Test Data Detection

**Goal**: Find tests that use hardcoded IDs or values that make tests fragile.

**Detection Patterns**:

**Python**:
```python
# FRAGILE - Hardcoded IDs
def test_get_user():
    user = User.query.get(123)  # Assumes ID 123 exists!
    assert user.name == "Test User"

# ROBUST - Factory/fixture
def test_get_user(user_factory):
    user = user_factory.create(name="Test User")
    fetched = User.query.get(user.id)
    assert fetched.name == "Test User"
```

**Detection Logic**:
1. Search for hardcoded integers in queries: `get(1)`, `filter_by(id=123)`
2. Search for hardcoded UUIDs
3. Count tests with hardcoded data
4. If >5 tests with hardcoded data → **MEDIUM PRIORITY ISSUE**

**Issue Template** (Medium Priority 10):
```json
{
  "id": "TQ-DATA-001",
  "title": "Replace {COUNT} tests with hardcoded data with factories",
  "description": "Tests use hardcoded IDs and values, making them fragile to database state and test execution order.",
  "acceptanceCriteria": [
    "Identify all tests using hardcoded IDs or values",
    "Set up factory pattern (FactoryBoy for Python, factory_bot for Ruby, etc.)",
    "Replace hardcoded data with factory-generated data",
    "Ensure tests are independent and can run in any order",
    "Run: {COMMAND_PREFIX} {TEST_COMMAND} --random-order to verify"
  ],
  "priority": 10,
  "impact": "Medium - fragile tests break when database state changes",
  "locations": ["{FILE}:{LINE}"],
  "count": "{COUNT}"
}
```

### Analysis 3.6: Missing Error Case Tests

**Goal**: Find API endpoints/functions without error case tests.

**Detection Patterns**:

**Python - FastAPI/Flask**:
```python
# Endpoint exists
@app.post("/users")
def create_user(user: UserCreate):
    return db.create_user(user)

# Test only happy path
def test_create_user_success():
    response = client.post("/users", json={"email": "test@test.com"})
    assert response.status_code == 200

# MISSING:
# - test_create_user_invalid_email (400)
# - test_create_user_duplicate_email (409)
# - test_create_user_unauthorized (401)
# - test_create_user_server_error (500)
```

**Detection Logic**:
1. Find all API endpoints (routes)
2. For each endpoint, find test files
3. Check for status code assertions: 400, 401, 403, 404, 409, 500
4. If endpoint has no error case tests → **MEDIUM PRIORITY ISSUE**

**Issue Template** (Medium Priority 15):
```json
{
  "id": "TQ-ERROR-001",
  "title": "Add error case tests for {COUNT} endpoints",
  "description": "Found {COUNT} API endpoints/functions with only happy-path tests. Error cases (400/401/403/500) are not tested.",
  "acceptanceCriteria": [
    "For each endpoint, identify possible error cases",
    "Add tests for: invalid input (400), unauthorized (401), forbidden (403), not found (404), conflict (409), server error (500)",
    "Verify error responses have correct status codes and error messages",
    "Run: {COMMAND_PREFIX} {TEST_COMMAND} to verify all pass"
  ],
  "priority": 15,
  "impact": "Medium - error handling bugs only found in production",
  "locations": ["{FILE}:{LINE}"],
  "count": "{COUNT}"
}
```

## Phase 4: Story Generation

### Step 4.1: Prioritize Issues

**Priority Scoring**:
- **Priority 1** (Critical): Environment mismatch, no assertions
- **Priority 2-5** (High): Excessive mocking, flaky tests
- **Priority 10-20** (Medium): Hardcoded data, missing error tests
- **Priority 50+** (Low): Organization, naming, documentation

**Sort stories by priority** (ascending).

### Step 4.2: Generate PRD JSON

**Format** (Ralph-compatible):
```json
{
  "title": "Test Quality Improvements",
  "description": "Systematic improvements to test suite quality based on analysis of {TEST_COUNT} tests across {FILE_COUNT} files.",
  "metadata": {
    "generated_by": "/test-quality skill",
    "project_path": "{PROJECT_PATH}",
    "analysis_date": "{ISO_DATE}",
    "test_framework": "{FRAMEWORK}",
    "package_manager": "{TOOLING}",
    "critical_issues": {CRITICAL_COUNT},
    "high_priority_issues": {HIGH_COUNT},
    "medium_priority_issues": {MEDIUM_COUNT}
  },
  "stories": [
    {
      "id": "TQ-ENV-001",
      "title": "Fix test environment to match production",
      "description": "...",
      "acceptanceCriteria": [
        "Read CLAUDE.md to understand project conventions",
        "Use {COMMAND_PREFIX} for all commands",
        "..."
      ],
      "priority": 1,
      "impact": "Critical - prevents production bugs",
      "locations": ["file.py:123"]
    }
  ]
}
```

**CRITICAL**: All acceptance criteria MUST use detected tooling:
- Python with uv: `uv run pytest`, `uv run alembic upgrade head`
- Python with pip: `pytest`, `alembic upgrade head`
- JavaScript with npm: `npm test`, `npm run migrate`
- Go: `go test ./...`

### Step 4.3: Generate Markdown Report

**Format**:
```markdown
# Test Quality Analysis Report

**Project**: {PROJECT_NAME}
**Path**: {PROJECT_PATH}
**Analysis Date**: {DATE}

## Summary

- **Test Framework**: {FRAMEWORK}
- **Package Manager**: {TOOLING}
- **Total Tests**: {TEST_COUNT}
- **Test Files**: {FILE_COUNT}
- **Critical Issues**: {CRITICAL_COUNT} 🔴
- **High Priority Issues**: {HIGH_COUNT} 🟠
- **Medium Priority Issues**: {MEDIUM_COUNT} 🟡

## Critical Issues 🔴

{For each critical issue:}

### {ID}: {TITLE}
**Location**: `{FILE}:{LINE}`
**Impact**: {DESCRIPTION}
**Risk**: Critical - {RISK_DESCRIPTION}
**Fix**: {FIX_SUMMARY}

## High Priority Issues 🟠

{Similar format}

## Medium Priority Issues 🟡

{Similar format}

## Recommendations

**Priority 1** (This Week):
- {List critical fixes}

**Priority 2** (Next Week):
- {List high priority fixes}

**Priority 3** (This Month):
- {List medium priority fixes}

## Generated Stories

Created `test-quality-prd.json` with {STORY_COUNT} stories:
- {ID}: {TITLE} (Priority {PRIORITY}) {EMOJI}
- ...

**Estimated effort**: {EFFORT_ESTIMATE}
**Risk reduction**: {RISK_LEVEL}

## Next Steps

1. Review generated stories in `test-quality-prd.json`
2. Execute with Ralph: `./ralph.sh {PROJECT_PATH} 10 test-quality-prd.json`
3. Monitor test improvements
4. Re-run `/test-quality` to verify fixes

---

Generated by `/test-quality` skill • [Ralph CC Loop](https://github.com/your-org/ralph-cc-loop)
```

## Phase 5: Output Files

### Step 5.1: Write test-quality-prd.json

Write the PRD JSON file to the **project directory** (not Ralph directory):
```bash
{PROJECT_PATH}/test-quality-prd.json
```

### Step 5.2: Write TEST_QUALITY_REPORT.md

Write the markdown report to the **project directory**:
```bash
{PROJECT_PATH}/TEST_QUALITY_REPORT.md
```

### Step 5.3: Display Summary

Output to user:
```
✅ Test quality analysis complete!

📊 Summary:
   - {CRITICAL_COUNT} critical issues 🔴
   - {HIGH_COUNT} high priority issues 🟠
   - {MEDIUM_COUNT} medium priority issues 🟡

📝 Generated:
   - test-quality-prd.json ({STORY_COUNT} stories)
   - TEST_QUALITY_REPORT.md (detailed report)

🚀 Next steps:
   1. Review: cat TEST_QUALITY_REPORT.md
   2. Execute: ./ralph.sh {PROJECT_PATH} 10 test-quality-prd.json
   3. Verify: Re-run /test-quality after fixes

⚡ Highest priority: {TOP_STORY_TITLE}
```

## Technology-Specific Reference

### Python + pytest + SQLAlchemy

**Good Patterns**:
```python
# conftest.py
import pytest
from alembic import command
from alembic.config import Config

@pytest.fixture(scope="session")
def db_engine():
    # Use migrations, not create_all
    config = Config("alembic.ini")
    command.upgrade(config, "head")
    yield engine
    command.downgrade(config, "base")

@pytest.fixture
def db_session(db_engine):
    connection = db_engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)
    yield session
    session.close()
    transaction.rollback()
    connection.close()
```

**Bad Patterns to Detect**:
- `Base.metadata.create_all()`
- Tests with no `assert` statements
- `@patch` on everything
- Hardcoded `User.query.get(1)`

### JavaScript + Jest + TypeORM

**Good Patterns**:
```typescript
// setupTests.ts
beforeAll(async () => {
  await connection.runMigrations(); // Use migrations
});

afterAll(async () => {
  await connection.dropDatabase();
  await connection.close();
});

// Good test
test('creates user', async () => {
  const user = await createUser({ email: 'test@test.com' });
  expect(user.id).toBeDefined();
  expect(user.email).toBe('test@test.com');

  // Verify persistence
  const dbUser = await User.findOne({ email: 'test@test.com' });
  expect(dbUser).toBeDefined();
});
```

**Bad Patterns to Detect**:
- `await connection.synchronize()`
- Tests with no `expect()` calls
- `jest.mock()` on everything
- Hardcoded IDs: `await User.findOne({ id: 123 })`

### Go + testing + golang-migrate

**Good Patterns**:
```go
func setupTestDB(t *testing.T) *sql.DB {
    db := createTestDB()
    // Use migrations
    m, err := migrate.New("file://migrations", dbURL)
    require.NoError(t, err)
    require.NoError(t, m.Up())
    return db
}

func TestCreateUser(t *testing.T) {
    db := setupTestDB(t)
    user, err := CreateUser("test@test.com")

    assert.NoError(t, err)
    assert.NotEmpty(t, user.ID)
    assert.Equal(t, "test@test.com", user.Email)

    // Verify persistence
    var count int
    db.QueryRow("SELECT COUNT(*) FROM users WHERE email = $1", "test@test.com").Scan(&count)
    assert.Equal(t, 1, count)
}
```

**Bad Patterns to Detect**:
- `db.Exec("CREATE TABLE ...")`
- Tests with no `assert.*` or `require.*`
- Excessive use of test doubles
- Hardcoded IDs in queries

## Edge Cases to Handle

### No Tests Found
```markdown
# Test Quality Analysis Report

## Summary

⚠️  **No tests found in this project.**

Searched for:
- Python: test_*.py, *_test.py
- JavaScript: *.test.js, *.spec.js
- Go: *_test.go
- Ruby: *_spec.rb

## Recommendation

Create test infrastructure:
1. Set up test framework
2. Add first test
3. Run `/test-quality` again
```

### All Tests Are High Quality
```markdown
# Test Quality Analysis Report

## Summary

✅ **No critical issues found!**

- Test environment matches production ✅
- All tests have meaningful assertions ✅
- Balanced mock usage ✅
- No flaky tests detected ✅

## Minor Suggestions

{List any minor improvements}

## Conclusion

Your test suite follows best practices. Great work! 🎉
```

### Unknown Tech Stack
```markdown
# Test Quality Analysis Report

## Summary

⚠️  **Unknown or unsupported tech stack.**

Detected files:
- {List files found}

Currently supported:
- Python (pytest, unittest)
- JavaScript/TypeScript (Jest, Mocha, Vitest)
- Go (testing package)
- Ruby (RSpec, Minitest)

## Next Steps

1. Manually review test quality
2. Request support for your tech stack
3. Contribute a PR to add support
```

## Summary

This skill provides **comprehensive test quality validation** that works across tech stacks and generates **actionable, prioritized stories** for Ralph to execute.

**Key Features**:
- ✅ Technology-agnostic (Python, JS, Go, Ruby, etc.)
- ✅ Detects environment mismatches (migrations vs create_all)
- ✅ Finds tests with no assertions
- ✅ Identifies excessive mocking
- ✅ Detects flaky tests (optional)
- ✅ Generates Ralph-compatible PRD stories
- ✅ Uses project-specific tooling (reads CLAUDE.md)
- ✅ Prioritizes issues (critical → low)

**Impact**: Prevents production bugs by improving test reliability and catching issues that weak tests miss.
