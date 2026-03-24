# GitLab CI Auto-Fix Agent

**Production-grade autonomous agent that detects, classifies, and fixes CI/CD pipeline failures automatically.**

This agent monitors your GitLab pipelines, analyzes errors using AI (GPT-4o), applies fixes, validates them, creates merge requests, and escalates to humans when needed. It includes a memory system to learn from past fixes and avoid redundant API calls.

---

## Features

- 🔍 **Automatic Error Detection** - Polls GitLab every 30s for failed pipelines
- 🧠 **AI-Powered Fixes** - Uses GPT-4o to fix syntax, test, and config errors
- 📦 **Dependency Management** - Automatically adds missing packages (no AI needed)
- ✅ **Fix Validation** - Validates all fixes before committing
- 🔀 **Auto Merge Requests** - Creates detailed MRs with fix context
- 💾 **Memory System** - Learns from past fixes to avoid redundant API calls
- 📊 **Comprehensive Reporting** - Terminal output + JSON reports
- 🚨 **Smart Escalation** - Creates GitLab issues when auto-fix fails
- 🔁 **Pipeline Re-triggering** - Automatically validates fixes by re-running pipelines

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     GitLab CI Auto-Fix Agent                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
         ┌─────────────────────────────────────────┐
         │  1. WATCHER - Poll GitLab API           │
         │     Get failed pipelines (30s interval) │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  2. LOG FETCHER - Get failed job logs   │
         │     Clean ANSI codes, truncate if large │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  3. CLASSIFIER - Classify error type    │
         │     dependency|syntax|test|config       │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  4. MEMORY - Check past fixes (SQLite)  │
         │     Avoid redundant API calls           │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  5. FIX ENGINE - Call appropriate fixer │
         │     ├─ Dependency (manifest append)    │
         │     ├─ Syntax (GPT-4o)                 │
         │     ├─ Test (GPT-4o)                   │
         │     └─ Config (GPT-4o + YAML validate) │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  6. VALIDATOR - Validate fix            │
         │     Syntax check before committing      │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  7. GIT MANAGER - Commit & push         │
         │     Create branch, commit, push, open MR│
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  8. PIPELINE TRIGGER - Re-run pipeline  │
         │     Monitor until complete (~7min max)  │
         └────────────────┬────────────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────────┐
         │  9. REPORTER - Generate report          │
         │     Terminal output + JSON file         │
         └─────────────────────────────────────────┘
                          │
                    ┌─────┴─────┐
                    │           │
                ✅ Success   ❌ Failed (after 3 attempts)
                    │           │
                    │           ▼
                    │     ┌─────────────────────────┐
                    │     │  10. ESCALATOR         │
                    │     │  Create GitLab issue   │
                    │     │  Human review needed   │
                    │     └─────────────────────────┘
                    │
                    ▼
              Update memory
              (mark as successful)
```

---

## Setup

### Prerequisites

- Python 3.10+
- Git
- GitLab account with project access
- OpenAI API key with GPT-4o access

### Installation

1. **Clone the repository**

```bash
git clone <your-repo-url>
cd gitlab-ci-agent
```

2. **Install dependencies**

```bash
pip install -r requirements.txt
```

3. **Configure environment variables**

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```bash
# GitLab Configuration
GITLAB_URL=https://gitlab.com
GITLAB_TOKEN=glpat-YOUR_GITLAB_TOKEN
GITLAB_PROJECT_ID=12345678
GITLAB_DEFAULT_BRANCH=main

# OpenAI Configuration
OPENAI_API_KEY=sk-YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4o

# Agent Behavior
MAX_FIX_ATTEMPTS=3
POLL_INTERVAL_SECONDS=30
DRY_RUN=false
```

**Important:**
- **GITLAB_TOKEN**: Create at GitLab → Settings → Access Tokens (scopes: `api`, `write_repository`)
- **GITLAB_PROJECT_ID**: Find on your project's main page (below the project name)
- **OPENAI_API_KEY**: Get from https://platform.openai.com/api-keys

---

## Usage

### Run the agent continuously

```bash
python main.py run
```

This will:
- Poll GitLab every 30 seconds for failed pipelines
- Automatically fix errors and create merge requests
- Run indefinitely until stopped (Ctrl+C)

### Dry run mode (test without making changes)

```bash
python main.py run --dry-run
```

### Show statistics

```bash
python main.py status
```

Output:
```
==================================================
  FIX HISTORY STATISTICS
==================================================

📈 Overall Performance:
  Total fixes:      25
  Successful:       20
  Success rate:     80.0%
  Escalated:        5

🔝 Most Common Error Types:
  dependency       10 occurrences
  syntax            8 occurrences
  test              5 occurrences
  config            2 occurrences
```

### Fix a specific pipeline (useful for testing)

```bash
python main.py fix-once 12345
```

---

## How It Works

### Error Classification

The classifier analyzes logs and categorizes errors:

| Error Type | Examples | Fix Strategy |
|------------|----------|--------------|
| **dependency** | `ModuleNotFoundError`, `npm ERR! 404` | Add to requirements.txt / package.json |
| **syntax** | `SyntaxError`, `IndentationError` | OpenAI GPT-4o fix + validation |
| **test** | `AssertionError`, `FAILED test_*` | OpenAI GPT-4o fix test assertion |
| **config** | `.gitlab-ci.yml` errors | OpenAI GPT-4o + YAML validation |
| **unknown** | Unrecognized patterns | Escalate immediately |

### Memory System

The agent maintains a SQLite database (`fix_history.db`) tracking:
- Every fix attempt (successful or failed)
- Error type, message, and file location
- Fix strategy and validation result
- Pipeline pass/fail status

**Memory Hit Example:**
```
[MEMORY HIT] This exact error was fixed before!
  Previous pipeline: #12340
  Strategy used: openai_syntax_fix
  Applying same fix without calling AI API...
```

### Validation

Before committing, the agent validates:
- **Python**: `python -m py_compile`
- **JavaScript**: `node --check` (if Node.js installed)
- **YAML**: `yaml.safe_load()`

If validation fails, the fix is **not committed** and the cycle retries.

### Escalation

After **MAX_FIX_ATTEMPTS** (default: 3), the agent:
1. Prints clear escalation notice
2. Saves to memory with escalation flag
3. Creates GitLab issue with:
   - Full error context
   - All attempted fixes
   - Links to logs and pipelines

Example issue:
```markdown
## Auto-Fix Escalation

The GitLab CI Auto-Fix Agent attempted to fix this error 3 times but was unsuccessful.

**Pipeline:** #12345
**Error Type:** syntax
**Attempts:**
  Attempt 1: ❌ Strategy: openai_syntax_fix (Invalid Python syntax)
  Attempt 2: ❌ Strategy: openai_syntax_fix (Validation failed)
  Attempt 3: ❌ Strategy: openai_syntax_fix (Validation failed)
```

---

## Project Structure

```
gitlab-ci-agent/
├── .env.example              # Environment variables template
├── .gitignore                # Git ignore rules
├── requirements.txt          # Python dependencies
├── README.md                 # This file
├── main.py                   # CLI entry point
├── config.py                 # Configuration loader & validator
├── agent/
│   ├── watcher.py            # GitLab pipeline watcher
│   ├── log_fetcher.py        # Job log fetcher & cleaner
│   ├── classifier.py         # Error type classifier
│   ├── fix_engine.py         # Fix orchestrator
│   ├── fixers/
│   │   ├── dependency.py     # Dependency fixer
│   │   ├── syntax.py         # Syntax fixer (OpenAI)
│   │   ├── test_fixer.py     # Test fixer (OpenAI)
│   │   └── config_fixer.py   # Config fixer (OpenAI)
│   ├── validator.py          # Fix validator
│   ├── git_manager.py        # Git operations (branch, commit, MR)
│   ├── pipeline_trigger.py   # Pipeline re-trigger & monitor
│   ├── memory.py             # SQLite fix history
│   ├── reporter.py           # Report generator
│   └── escalator.py          # Escalation handler
├── prompts/
│   └── fix_prompts.py        # OpenAI prompt templates
└── tests/
    ├── test_classifier.py    # Unit tests
    └── test_memory.py        # Unit tests
```

---

## Configuration Options

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `GITLAB_URL` | GitLab instance URL | `https://gitlab.com` | ✅ |
| `GITLAB_TOKEN` | Personal access token | - | ✅ |
| `GITLAB_PROJECT_ID` | Project ID | - | ✅ |
| `GITLAB_DEFAULT_BRANCH` | Default branch (target for MRs) | `main` | ✅ |
| `OPENAI_API_KEY` | OpenAI API key | - | ✅ |
| `OPENAI_MODEL` | OpenAI model | `gpt-4o` | ✅ |
| `MAX_FIX_ATTEMPTS` | Max retries before escalation | `3` | ❌ |
| `POLL_INTERVAL_SECONDS` | Polling interval | `30` | ❌ |
| `DRY_RUN` | Test mode (no commits) | `false` | ❌ |

---

## Security Best Practices

1. **Never commit `.env`** - Contains sensitive credentials
2. **Use scoped tokens** - GitLab token should have only `api` + `write_repository`
3. **Rotate tokens** - Change GitLab/OpenAI tokens periodically
4. **Review MRs** - Don't auto-merge; review changes before merging
5. **Monitor costs** - OpenAI API usage is billed per request

---

## Limitations

- **Language Support**: Python, JavaScript, Go, Java (extensible)
- **GitLab Only**: Does not support GitHub/Bitbucket (yet)
- **Single Job Focus**: Fixes first failed job per pipeline
- **Network-Dependent**: Requires stable GitLab/OpenAI API access
- **Cost**: Each syntax/test/config fix costs ~$0.01-0.05 (GPT-4o)

---

## Troubleshooting

### "Authentication failed - invalid GitLab token"

**Solution:** Create a new token at GitLab → Settings → Access Tokens with scopes: `api`, `write_repository`

### "Git push failed - permission denied"

**Solution:** Ensure your GitLab token has `write_repository` permission.

### "OpenAI API error: invalid_api_key"

**Solution:** Check `OPENAI_API_KEY` in `.env`. Get a valid key from https://platform.openai.com/api-keys

### "No module named 'httpx'"

**Solution:** Install dependencies: `pip install -r requirements.txt`

### Agent stops after first pipeline

**Solution:** Check logs in `logs/` directory. Ensure no exceptions occurred.

---

## Development

### Run tests

```bash
pytest tests/
```

### Add a new fixer

1. Create `agent/fixers/your_fixer.py`
2. Implement `fix_your_type(error_info, repo_path) -> dict`
3. Add to `fix_engine.py` routing logic
4. Update classifier patterns if needed

---

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Submit a pull request

---

## License

MIT License - See LICENSE file for details.

---

## Support

- **Issues**: Create a GitLab issue for bugs/feature requests
- **Docs**: Read this README thoroughly
- **Logs**: Check `logs/agent_YYYY-MM-DD.log` for debugging

---

## Acknowledgments

- **OpenAI GPT-4o** for intelligent code fixes
- **GitLab** for comprehensive CI/CD API
- **Python Community** for excellent libraries

---

**Built with ❤️ for DevOps engineers tired of manually fixing CI pipelines.**
