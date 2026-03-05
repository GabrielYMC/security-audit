# Methodology: Phase-by-Phase Audit Workflow

This file contains the detailed execution steps for each audit phase.
Read this when performing a full repo audit. For single-file or snippet audits,
you can skip most of Phase 1 and Phase 2, going straight to code review.

---

## Phase 1: Reconnaissance

Goal: Understand what you're auditing so you don't waste time on irrelevant checks.

### 1.1 Identify Tech Stack

```bash
# Auto-detect project type
echo "=== Package Files ===" 
ls -la package.json pyproject.toml requirements.txt Gemfile go.mod Cargo.toml \
  composer.json 2>/dev/null

echo "=== Frameworks ===" 
# Node.js
if [ -f package.json ]; then
  cat package.json | grep -E '"(next|nuxt|react|vue|express|fastify|hono|koa|nest)":' 2>/dev/null
fi
# Python
if [ -f requirements.txt ]; then
  grep -iE '(django|flask|fastapi|starlette)' requirements.txt 2>/dev/null
fi
if [ -f pyproject.toml ]; then
  grep -iE '(django|flask|fastapi|starlette)' pyproject.toml 2>/dev/null
fi

echo "=== Deployment ==="
ls -la Dockerfile docker-compose.yml docker-compose.yaml \
  vercel.json netlify.toml fly.toml railway.json render.yaml \
  .github/workflows/*.yml 2>/dev/null
```

### 1.2 Map Project Structure

```bash
# Get project overview (2 levels deep, ignore noise)
find . -maxdepth 2 -type f \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/venv/*' \
  -not -path '*/__pycache__/*' \
  -not -path '*/dist/*' \
  -not -path '*/build/*' \
  -not -path '*/.next/*' \
  | head -80
```

### 1.3 Category Applicability Decision Tree

Based on recon, skip categories that don't apply:

| Project Type | Skip |
|-------------|------|
| Static site (no backend) | Access Control, Infrastructure, most of Data Protection |
| No user accounts | Auth rules (ACC-001 through ACC-004), CSRF |
| No file uploads | INP-003 |
| No payment/billing | INP-004 |
| No AI/LLM integration | All of category 07 (AI-*) |
| Managed platform (Vercel/Netlify/Railway) | INF-001 through INF-003, INF-006 |
| No database | DAT-001, DAT-002, INP-001 |
| No Docker | INF-004 |

---

## Phase 2: Automated Scanning

Run these bash commands in the project root. Each section maps to specific rules
from `checklist.yaml`. If a tool isn't available, the grep-based fallback is provided.

### 2.1 Secret Scanning (SEC-001, SEC-004, SEC-011)

```bash
# Hardcoded secrets — common variable name patterns
grep -rn --include="*.js" --include="*.ts" --include="*.jsx" --include="*.tsx" \
  --include="*.py" --include="*.rb" --include="*.go" --include="*.java" \
  --include="*.env*" --include="*.yaml" --include="*.yml" --include="*.json" \
  --include="*.toml" \
  -E '(api[_-]?key|secret|password|token|credential|private[_-]?key)\s*[=:]\s*["\x27][^\s"'\'']{8,}' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv \
  --exclude-dir=__pycache__ --exclude-dir=dist --exclude-dir=build 2>/dev/null | \
  grep -v -E '(test|mock|example|fixture|spec|\.test\.|\.spec\.|placeholder|your[_-])' | head -50
```

```bash
# Known API key format patterns
grep -rn --include="*.js" --include="*.ts" --include="*.jsx" --include="*.tsx" \
  --include="*.py" --include="*.rb" --include="*.env*" \
  -E '(AKIA[0-9A-Z]{16}|ghp_[a-zA-Z0-9]{36}|sk_live_[a-zA-Z0-9]+|sk-[a-zA-Z0-9]{20,}|xox[boaprs]-[a-zA-Z0-9-]+|AIza[0-9A-Za-z_-]{35}|glpat-[a-zA-Z0-9_-]{20,})' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -20
```

```bash
# Server-side keys in frontend directories
for dir in src/app src/pages src/components public static dist build .next; do
  if [ -d "$dir" ]; then
    grep -rn -E '(sk_live_|sk-[a-zA-Z0-9]{20,}|DATABASE_URL|DB_PASSWORD|SMTP_PASSWORD|PRIVATE_KEY)' \
      "$dir" --include="*.js" --include="*.ts" --include="*.jsx" --include="*.tsx" 2>/dev/null
  fi
done
```

```bash
# AI-generated placeholder secrets (SEC-011)
grep -rn --include="*.js" --include="*.ts" --include="*.py" --include="*.env*" \
  -iE '(sk-your-|your[_-]api[_-]key|changeme|CHANGE_ME|TODO.*api.*key|FIXME.*secret)' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -20
```

**Tool upgrade:** If `gitleaks` or `trufflehog` is available, use them instead — they're
far more accurate than grep:
```bash
# Preferred: gitleaks (if available)
gitleaks detect --source . --no-git -v 2>/dev/null || echo "gitleaks not available, using grep fallback"

# Preferred: trufflehog (if available)
trufflehog filesystem . --only-verified 2>/dev/null || echo "trufflehog not available"
```

### 2.2 Git History (SEC-003, SEC-009)

```bash
# .env files ever committed
git log --all --full-history --diff-filter=A -- "*.env" "*.env.*" "*.pem" "*.key" 2>/dev/null | head -20

# .env currently tracked
git ls-files --cached 2>/dev/null | grep -E '\.(env|pem|key)$'

# .gitignore coverage
if [ -f .gitignore ]; then
  echo "=== .gitignore exists ==="
  for pattern in '.env' '*.pem' '*.key' 'node_modules'; do
    grep -q "$pattern" .gitignore && echo "  ✅ Has: $pattern" || echo "  ❌ Missing: $pattern"
  done
else
  echo "❌ WARNING: No .gitignore found"
fi
```

### 2.3 Dependency Audit (SEC-006)

```bash
# Node.js
if [ -f package-lock.json ] || [ -f yarn.lock ]; then
  npm audit --json 2>/dev/null | python3 -c "
import sys, json
try:
    data = json.load(sys.stdin)
    vulns = data.get('metadata', {}).get('vulnerabilities', {})
    c, h = vulns.get('critical', 0), vulns.get('high', 0)
    print(f'Critical: {c}, High: {h}, Medium: {vulns.get(\"moderate\", 0)}')
    if c > 0 or h > 0: print('⚠️  ACTION REQUIRED')
except: print('Could not parse npm audit')
" 2>/dev/null || echo "npm audit not available"
fi

# Python
if [ -f requirements.txt ]; then
  pip-audit -r requirements.txt 2>/dev/null || \
  pip install pip-audit --break-system-packages -q 2>/dev/null && \
  pip-audit -r requirements.txt 2>/dev/null || \
  echo "pip-audit not available — manually check https://pypi.org/project/pip-audit/"
fi
```

### 2.4 Debug Mode & Source Maps (SEC-008)

```bash
# Debug mode
grep -rn --include="*.py" --include="*.js" --include="*.ts" --include="*.env" \
  --include="*.env.production" --include="*.yaml" \
  -E '(DEBUG\s*=\s*[Tt]rue|NODE_ENV\s*=\s*["\x27]?development|app\.debug\s*=\s*[Tt]rue)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | \
  grep -v -E '(\.env\.example|\.env\.sample|\.env\.development)'

# Source maps in production build
find . \( -path "*/dist/*.map" -o -path "*/build/*.map" -o -path "*/.next/*.map" \) \
  2>/dev/null | head -10
```

### 2.5 CORS (SEC-005)

```bash
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E "(origin:\s*['\"]?\*['\"]?|Access-Control-Allow-Origin.*\*|cors\(\s*\))" \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null
```

### 2.6 Dangerous Code Patterns

```bash
# SQL injection (INP-001) — string interpolation in queries
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E '(SELECT|INSERT|UPDATE|DELETE|DROP)\s.*(\$\{|\.format\(|f"|f'\''|%s)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | head -20

# XSS vectors (INP-002)
grep -rn --include="*.js" --include="*.ts" --include="*.jsx" --include="*.tsx" \
  --include="*.vue" \
  -E '(innerHTML|outerHTML|document\.write|dangerouslySetInnerHTML|v-html)' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -20

# Unsafe token storage (ACC-003)
grep -rn --include="*.js" --include="*.ts" --include="*.jsx" --include="*.tsx" \
  -E 'localStorage\.(setItem|getItem).*[Tt]oken|sessionStorage\.(setItem|getItem).*[Tt]oken' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -20

# Path traversal risk (INP-006)
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E '(readFile|readFileSync|open|writeFile|createReadStream).*req\.(params|query|body)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | head -20

# Insecure password hashing (DAT-001)
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E '(md5|sha1|sha256)\(.*password|hashlib\.(md5|sha1)|createHash\(.*(md5|sha1)\)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null

# Error exposure (ACC-006)
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E 'res\.(json|send)\(.*err(or)?\.(message|stack)|traceback\.format' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | head -20

# Sensitive data in logs (DAT-006, SEC-002)
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -iE '(console\.log|logger?\.(info|debug|warn|error)|print)\(.*\b(password|token|secret|credit.?card|ssn)\b' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | head -20
```

### 2.7 Security Headers (NEW — SEC-012, SEC-013)

These are commonly missing in vibe-coded projects:

```bash
# Check if security headers are configured anywhere
echo "=== Security Headers Check ==="
for header in "X-Frame-Options" "Content-Security-Policy" "X-Content-Type-Options" \
  "Strict-Transport-Security" "X-XSS-Protection" "Referrer-Policy" \
  "Permissions-Policy"; do
  result=$(grep -rn --include="*.js" --include="*.ts" --include="*.py" \
    --include="*.yaml" --include="*.json" \
    -i "$header" . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -1)
  if [ -n "$result" ]; then
    echo "  ✅ $header — found"
  else
    echo "  ❌ $header — NOT FOUND"
  fi
done

# Check for helmet.js (Express security headers middleware)
grep -rn --include="*.js" --include="*.ts" \
  -E "(require\(['\"]helmet['\"]|import.*helmet|app\.use\(helmet)" \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null
```

### 2.8 Cookie & Session Security (NEW — SEC-014)

```bash
# Insecure cookie settings
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -iE '(httpOnly\s*:\s*false|secure\s*:\s*false|sameSite\s*:\s*["\x27]none|SESSION_COOKIE_SECURE\s*=\s*False|SESSION_COOKIE_HTTPONLY\s*=\s*False)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null

# Check for cookie configuration in general
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -iE '(cookie|session)\s*[:=]\s*\{' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | head -10
```

### 2.9 JWT Implementation (ACC-010)

```bash
# JWT without verification
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E '(jwt\.decode.*verify.*false|jwt\.decode.*algorithms.*none|jwt\.decode\([^,]+\)\s*$)' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null

# Weak JWT secrets
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -E 'jwt\.(sign|verify)\(.*["\x27](secret|password|key|test|123|changeme)["\x27]' \
  . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null
```

### 2.10 CSRF Protection (ACC-012)

```bash
# Check for CSRF middleware or SameSite cookies
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  -iE '(csrf|csurf|csrftoken|SameSite\s*:\s*["\x27](Strict|Lax)|@csrf_protect|CsrfViewMiddleware)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null

# If no CSRF found, check if there are state-changing endpoints (context for severity)
if [ $? -ne 0 ]; then
  echo "No CSRF protection detected. Checking for state-changing endpoints..."
  grep -rln --include="*.js" --include="*.ts" --include="*.py" \
    -E '(\.post\(|\.put\(|\.delete\(|\.patch\(|@app\.route.*methods.*POST)' \
    . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -10
fi
```

### 2.11 Docker Security (INF-004)

```bash
if [ -f Dockerfile ]; then
  echo "=== Dockerfile Security ==="
  grep -q 'USER' Dockerfile && echo "  ✅ Has USER directive" || echo "  ❌ No USER — runs as root"
  grep -q 'privileged' Dockerfile && echo "  ❌ Uses --privileged" || echo "  ✅ No --privileged"
  grep -q 'alpine\|distroless\|slim' Dockerfile && echo "  ✅ Minimal base image" || echo "  ⚠️ May not be using minimal base image"
fi
```

### 2.12 HTTPS & Transport (DAT-003)

```bash
# Non-HTTPS URLs (excluding localhost)
grep -rn --include="*.js" --include="*.ts" --include="*.py" \
  --include="*.env" --include="*.env.production" --include="*.yaml" \
  -E 'http://[a-zA-Z]' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null | \
  grep -v -E '(localhost|127\.0\.0\.1|0\.0\.0\.0|http://schemas|http://www\.w3|http://xmlns)' | head -10
```

### 2.13 AI/LLM Integration (AI-001, AI-002)

Only run if AI usage is detected:

```bash
# Detect AI API usage
ai_files=$(grep -rln --include="*.js" --include="*.ts" --include="*.py" \
  -E '(openai|anthropic|ChatCompletion|messages\.create|GenerativeModel)' \
  . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=venv 2>/dev/null)

if [ -n "$ai_files" ]; then
  echo "=== AI/LLM Integration Detected ==="
  echo "$ai_files"

  # Check for prompt injection risk — user input directly in prompts
  grep -rn --include="*.js" --include="*.ts" --include="*.py" \
    -E '(content:\s*`|content:\s*f"|messages.*\$\{|\.format\(.*user)' \
    . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -10

  # Check if AI output is rendered unsanitized
  grep -rn --include="*.jsx" --include="*.tsx" --include="*.vue" \
    -E '(dangerouslySetInnerHTML|v-html|innerHTML)' \
    . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -10

  # Check for spending limits
  grep -rn --include="*.js" --include="*.ts" --include="*.py" \
    -iE '(max_tokens|rate.?limit|budget|spending|usage.?limit)' \
    . --exclude-dir=node_modules --exclude-dir=.git 2>/dev/null | head -10
else
  echo "No AI/LLM API usage detected — skipping AI checks"
fi
```

**Tool upgrade:** If `semgrep` is available, it can do semantic analysis far better than grep:
```bash
# Preferred: semgrep (if available)
semgrep --config=auto . --json 2>/dev/null | head -200 || echo "semgrep not available"
semgrep --config=p/owasp-top-ten . --json 2>/dev/null | head -200 || echo "OWASP rules not available"
```

---

## Phase 3: Code Review

After automated scanning, review the code for issues that pattern matching can't catch.
Open `references/checklist.yaml` and work through all rules with `check_method: semi`.

For each rule:
1. Read the `detection_hint` — it tells you exactly what to look for and where
2. Inspect the relevant code sections
3. Record: `pass`, `fail`, `warning`, or `not_applicable`
4. For `fail` or `warning`: note file, line, and the exploitation path

Key areas that always need human judgment:

**Route inventory** — List every API route/endpoint. For each one, note whether it has
auth middleware and what HTTP methods it accepts. Routes without auth that should have it
are critical findings.

**Data flow tracing** — For sensitive operations (login, payment, data export), trace
the full path from user input to database/API call. Look for missing validation steps.

**Business logic** — Can a user manipulate quantities, prices, or permissions through
the API in ways the UI doesn't expose? This requires understanding the application's
intent, which grep can't do.

---

## Phase 4: Report Generation

See `references/evidence-guide.md` for the report format and finding template.

Save the final report as `security-audit-report.md` in the project root.

If the user needs CI/CD integration, also offer to output a JSON summary with
the structure:
```json
{
  "recommendation": "BLOCK|REVIEW|PASS",
  "critical": 2,
  "high": 3,
  "medium": 1,
  "low": 0,
  "findings": [...]
}
```
