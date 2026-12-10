# AI Code Review Assistant

Paste or upload code and get an instant structured review: severity-rated
security, bug, performance, and maintainability findings with line numbers and
concrete fix suggestions, an overall quality score, complexity metrics, and
suggested unit test cases.

**Suggested GitHub repository name:** `ai-code-review-assistant`

**Suggested repository description:** AI Code Review Assistant - paste or upload code and get severity-rated security, bug, and performance findings with fix suggestions, a quality score, complexity metrics, and suggested unit tests. Java 17, Spring Boot 3, PostgreSQL, Docker.

## Features

- Review Java, Python, JavaScript, TypeScript, or SQL - or let the app
  auto-detect the language from the code or the uploaded file extension.
- Findings with severity (critical / high / medium / low), category
  (security / bug / performance / maintainability / testing), line number,
  explanation, the offending snippet, and a concrete fix.
- Overall quality score (0-100) with a letter grade.
- Complexity metrics: total/code/comment lines, method count, longest
  method, cyclomatic complexity estimate, and maximum nesting depth.
- Suggested unit test cases derived from the methods and findings.
- Review history stored in the database, with a built-in web UI to browse,
  filter findings by severity, and reload past reviews.
- Works fully offline with no API key. Optionally plug in any
  OpenAI-compatible chat model for an AI-written review summary.

## Tech stack

- Java 17, Spring Boot 3.3.5 (Web, Data JPA, Validation)
- PostgreSQL 16 (Docker Compose) with H2 as the zero-setup default
- Maven, JUnit 5, MockMvc
- Docker and Docker Compose, GitHub Actions CI
- Plain HTML/CSS/JavaScript UI served by the app itself (no external assets)

## Architecture

```mermaid
flowchart LR
    UI[Web UI / REST client] --> API[ReviewController]
    API --> SVC[ReviewService]
    SVC --> DET[LanguageDetector]
    SVC --> RULES[RuleEngine - offline static analysis]
    SVC --> METRICS[MetricsService]
    SVC --> TESTS[TestSuggestionService]
    SVC --> AI{AiReviewProvider}
    AI -->|AI_API_KEY set| LLM[OpenAI-compatible chat API]
    AI -->|not set| OFF[Offline mode]
    SVC --> DB[(PostgreSQL / H2)]
```

## How the review engine works

The default engine is rule-based static analysis that runs locally with no
API key and no network calls. It applies 25+ rules, including:

- Security: hardcoded secrets/passwords/API keys, SQL string concatenation
  (injection), eval/exec, weak crypto (MD5/SHA-1/DES), predictable random
  generators used for security-sensitive values.
- Bugs: empty catch blocks, bare `except:`, catching generic
  `Exception`/`Throwable`, `printStackTrace`, string comparison with `==`,
  returning null, resources opened without try-with-resources,
  `equals()` without `hashCode()`, DELETE without WHERE.
- Performance: database query inside a loop (N+1 pattern), `Thread.sleep`,
  synchronized blocks on hot paths, `SELECT *`.
- Maintainability: very long methods, deep nesting, magic numbers, wildcard
  imports, mutable public fields, debug output (`System.out.println`,
  `console.log`), leftover TODO/FIXME, `var` in JavaScript, very long lines,
  and large snippets with no comments.

Each finding carries a severity-based score penalty with diminishing returns
per severity level, producing the 0-100 quality score. Rules are deliberately
conservative to keep false positives low, and every finding explains the risk
and shows a concrete fix.

### Offline vs AI-assisted mode

| | Offline (default) | AI-assisted (optional) |
|---|---|---|
| Setup | None - no key, no network | Set `AI_API_KEY` |
| Findings | Rule-based static analysis | Same rule-based findings |
| Summary | Template summary from findings | Plus a written summary from the model |
| `reviewMode` in response | `offline-rules` | `ai-assisted` |

The AI provider talks to any OpenAI-compatible `/chat/completions` endpoint
(`AI_BASE_URL`, `AI_MODEL`). If the provider is not configured or the call
fails, the review still succeeds offline, and the response always discloses
which mode actually ran.

## Run it

With Docker (app + PostgreSQL):

```bash
docker compose up --build
```

Then open http://localhost:8080, click **Load sample code**, and press
**Review code** to see findings instantly. Or paste your own code, or upload
a `.java`, `.py`, `.js`, `.ts`, or `.sql` file.

Without Docker (zero-setup, in-memory H2 database):

```bash
mvn spring-boot:run
```

To enable the AI-assisted summary, copy `.env.example` to `.env` and set
`AI_API_KEY` before starting Docker Compose.

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/reviews` | Review pasted code (JSON) |
| POST | `/api/reviews/upload` | Review an uploaded source file (multipart) |
| GET | `/api/reviews` | Review history (newest first) |
| GET | `/api/reviews/{id}` | One full review |
| DELETE | `/api/reviews/{id}` | Delete a review |

```bash
curl -X POST http://localhost:8080/api/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "title": "UserService review",
    "language": "java",
    "code": "public class A { private String password = \"admin123\"; }"
  }'
```

Response (abridged):

```json
{
  "id": 1,
  "title": "UserService review",
  "language": "java",
  "score": 85,
  "grade": "B",
  "summary": "1 finding in this java code, score 85/100. Fix the 1 critical issue first...",
  "reviewMode": "offline-rules",
  "severityCounts": { "critical": 1, "high": 0, "medium": 0, "low": 0 },
  "metrics": { "totalLines": 1, "methodCount": 0, "cyclomaticComplexity": 1 },
  "findings": [
    {
      "ruleId": "hardcoded-secret",
      "severity": "critical",
      "category": "security",
      "line": 1,
      "title": "Hardcoded secret in source code",
      "message": "A credential appears to be written directly in the source...",
      "suggestion": "Move the value to an environment variable or secret manager..."
    }
  ],
  "testSuggestions": ["Security regression: pass an injection-style payload..."]
}
```

Upload a file instead:

```bash
curl -X POST http://localhost:8080/api/reviews/upload -F "file=@UserService.java"
```

Validation errors return JSON, for example
`{"error":"validation_error","message":"code: code must not be blank"}`.
Code is limited to 100,000 characters and uploads to 200 KB.

## Sample flawed code

The UI sample button loads this deliberately flawed Java snippet:

```java
import java.sql.*;
import java.util.*;

public class UserService {
    public String apiKey = "sk-live-9f27ab41cd";
    private String password = "admin123";

    // TODO: refactor this later
    public List<String> findUsers(Connection conn, String name) throws Exception {
        List<String> users = new ArrayList<>();
        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery("SELECT * FROM users WHERE name = '" + name + "'");
        while (rs.next()) {
            users.add(rs.getString("name"));
        }
        System.out.println("found " + users.size() + " users");
        if (name == "admin") {
            System.out.println("admin login");
        }
        try {
            Thread.sleep(5000);
        } catch (Exception e) {
        }
        if (users.size() > 86400) {
            return null;
        }
        return users;
    }
}
```

Expected findings include two hardcoded secrets and SQL injection
(critical), string comparison with `==` and an empty catch block (high),
plus wildcard imports, a mutable public field, debug output, `Thread.sleep`,
a magic number, returning null, and `SELECT *` - with a low score to match.

## Testing

```bash
mvn test
```

The suite covers individual rules (positive and negative cases), scoring and
grading, language detection, complexity metrics, the honest offline vs
AI-assisted mode disclosure (with a stub provider), and full API integration
tests: create review, upload, history, get, delete, and validation errors.
GitHub Actions runs the same build on every push and pull request.

## Roadmap

- AST-based analysis (JavaParser / tree-sitter) for deeper, scope-aware rules
- Diff reviews: review only the changed lines of a pull request
- Per-user accounts and private review history with JWT auth
- Rule configuration: enable/disable rules and tune severities per project
- Export a review as Markdown for pasting into a pull request
- Trend chart of scores across reviews of the same file

## Interview talking points

- "The review engine is a rule-based static analyzer: 25+ conservative rules
  across security, bugs, performance, and maintainability, each with severity,
  line number, explanation, and a fix. It runs fully offline, so the demo
  never depends on an API key."
- "Scoring uses severity penalties with diminishing returns, so one critical
  issue hurts more than the tenth style nit - that mirrors how a human
  reviewer prioritizes."
- "The AI provider sits behind an interface. When a key is configured it adds
  a written summary on top of the deterministic findings, and the response
  discloses which mode ran. If the provider fails, the review still succeeds
  offline - graceful degradation by design."
- "Findings are stored as JSON in a portable column, so the same schema runs
  on H2 for zero-setup local use and PostgreSQL in Docker."
- "Next step would be AST-based rules for scope-aware checks, then diff-based
  reviews so it can comment on pull requests like a real reviewer."
