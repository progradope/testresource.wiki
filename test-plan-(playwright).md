# Automation Testing Strategy - Columbus Drone App

## Objective

Implement a robust automation testing framework for the Columbus Drone Application to validate **authentication flows** and **role-based access control (RBAC)** in compliance with **FedRAMP** and **SOC 2** audit requirements.

### Recommended Automation Tools

| Category | Tool | Purpose |
|----------|------|---------|
| **UI Test Framework** | Playwright (Java) | End-to-end UI and RBAC testing |
| **API Test Framework** | Rest Assured | REST API authentication testing |
| **Test Runner** | JUnit 5 | Test execution and assertions |
| **Build Tool** | Maven | Dependency management and build |
| **CI/CD** | GitHub Actions | Automated test pipeline |
| **Compliance Platform** | Vanta / Drata | Continuous compliance monitoring |

---

## Tech Stack Summary

```
Playwright (Java) + Rest Assured + JUnit 5 + Maven
```

### Why This Stack?

| Requirement | Solution |
|-------------|----------|
| Project uses Java/Spring | ✅ All tools are Java-native |
| Vaadin dynamic UI | ✅ Playwright auto-wait handles dynamic DOM |
| Spring REST APIs | ✅ Rest Assured is the Java standard |
| Single codebase | ✅ One language, one build pipeline |
| Audit evidence | ✅ Both tools generate compliance reports |

---

## Test Architecture

### Layer 1: UI Authentication Tests (Playwright)
- Login/logout flows for each role
- Session timeout handling
- MFA/2FA validation
- Invalid credential rejection

### Layer 2: RBAC Tests (Playwright)
- **Positive tests**: Verify authorized access per role
- **Negative tests**: Verify unauthorized access is blocked

### Layer 3: API Security Tests (Rest Assured)
- JWT token validation
- API endpoint authorization
- Invalid/expired token rejection

---

## RBAC Test Matrix

| Feature | Admin | Operator | Viewer | Guest |
|---------|:-----:|:--------:|:------:|:-----:|
| View Dashboard | ✓ | ✓ | ✓ | ✗ |
| Control Drone | ✓ | ✓ | ✗ | ✗ |
| Manage Users | ✓ | ✗ | ✗ | ✗ |
| View Audit Logs | ✓ | ✗ | ✗ | ✗ |
| Export Data | ✓ | ✓ | ✗ | ✗ |

> Update this matrix based on actual application roles and permissions.

---

## Project Structure

```
columbus-automation-tests/
├── src/test/java/com/columbus/
│   ├── ui/
│   │   ├── BaseUITest.java
│   │   ├── LoginTest.java
│   │   └── RBACTest.java
│   ├── api/
│   │   ├── BaseApiTest.java
│   │   └── AuthApiTest.java
│   └── utils/
│       ├── TestConfig.java
│       └── RBACMatrix.java
├── src/test/resources/
│   └── config.properties
├── pom.xml
└── README.md
```

---

## Quick Start

```bash
# 1. Clone and navigate to test project
cd columbus-automation-tests

# 2. Install Playwright browsers
mvn exec:java -e -D exec.mainClass=com.microsoft.playwright.CLI -D exec.args="install"

# 3. Configure environment
export BASE_URL=https://your-app.gov
export ADMIN_USER=admin@test.gov
export ADMIN_PASS=secure_password

# 4. Run all tests
mvn test

# 5. Run specific test suites
mvn test -Dtest=RBACTest        # UI/RBAC tests only
mvn test -Dtest=AuthApiTest     # API tests only
```

---

## CI/CD Integration

```yaml
# .github/workflows/auth-tests.yml
name: RBAC Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Install Playwright
        run: mvn exec:java -e -D exec.mainClass=com.microsoft.playwright.CLI -D exec.args="install --with-deps"
      - name: Run Tests
        run: mvn test
      - uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: target/surefire-reports/
```

---

## Compliance & Audit Trail

| Report | Location | Purpose |
|--------|----------|---------|
| JUnit XML | `target/surefire-reports/` | CI/CD and compliance tools |
| Playwright Traces | `target/playwright-traces/` | Visual audit evidence |
| Screenshots | `target/screenshots/` | Failure documentation |

### FedRAMP/SOC 2 Requirements Met

- ✅ Audit logging with timestamps
- ✅ Evidence capture (traces, screenshots)
- ✅ Access control validation (positive + negative tests)
- ✅ Continuous monitoring via CI/CD

---

## Security Notes

⚠️ **Critical for Government Projects:**

1. Never commit credentials — use environment variables
2. Use dedicated test accounts only
3. Rotate test credentials regularly
4. Store reports per data classification policy

---

## Next Steps

| Week | Action |
|------|--------|
| 1 | Set up Maven project, document RBAC matrix |
| 2-3 | Implement auth + RBAC test suites |
| 4 | Integrate with CI/CD pipeline |
| 5+ | Onboard compliance platform (Vanta/Drata) |

---

*Last updated: January 2026*