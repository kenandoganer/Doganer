# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small Java snippet: a JDBC helper (`DBConnection.getConnection()`) that opens a
MySQL connection. Package: `com.greenanimalsbank`.

Current contents:
- `DB_Connection.java` — the only source file.
- `Test` — an empty placeholder file (not a test suite).

There is no build tool config (no `pom.xml` / `build.gradle`), no dependency
management, no tests, no CI, and no README.

## Build

No build system yet. To compile-check by hand (JDK 21 is available in cloud sessions):

```bash
javac -d out DB_Connection.java
```

Known issue: this fails today because the public class `DBConnection` lives in a
file named `DB_Connection.java`. Java requires them to match. The fix is to rename the file
to `DBConnection.java` (and ideally move it to `src/main/java/com/greenanimalsbank/`).

Running it also needs the MySQL JDBC driver (`com.mysql:mysql-connector-j`) on
the classpath. The code loads the legacy driver class `com.mysql.jdbc.Driver`; modern
Connector/J uses `com.mysql.cj.jdbc.Driver`, and `Class.forName` isn't needed with JDBC 4+.

## Tests

None. If you add tests, prefer Maven + JUnit 5 (`mvn test`) and don't require
a live database. Mock `DriverManager`/`Connection` or use an in-memory/Testcontainers DB.

## Code style (as observed)

- 4-space indentation, opening braces on the same line.
- Package `com.greenanimalsbank`; class names in PascalCase.
- Keep changes minimal and in line with the existing style unless asked to restructure.

## Security: important

- `DB_Connection.java` contains a **hardcoded database host, username and
  password**, and this repository is **public**. Never add more secrets to source.
  Read credentials from environment variables (e.g. `DB_URL`, `DB_USER`,
  `DB_PASSWORD`) or an untracked config file instead.
- Don't attempt to connect to the real database host from a session.
- Don't repeat the credential values in commits, PRs, logs or chat.

## Git

- Default branch: `main`. Work on a feature branch and don't push to `main` directly.
- History is a single "Add files via upload" commit, so there's no established commit
  message convention. Use short imperative subjects.

## Open questions for the owner

Fill these in so Claude doesn't have to ask each session:
- Target Java version and build tool (Maven or Gradle?).
- Is this part of a larger project, and should the code move into a standard layout?
- Should `getConnection()` keep returning `null` on failure, or throw?
- What is the `Test` file meant to be?
