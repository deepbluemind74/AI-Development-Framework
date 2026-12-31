# Example ignore patterns (adapt to approved project)
Do not blindly overwrite existing .gitignore. Do not ignore source or required reproducible config. Verify patterns against the actual project before use.

```gitignore
/build/
/dist/
/.venv/
__pycache__/
.pytest_cache/
.env
.env.*
!.env.example
*.log
```

Ignore only machine-specific/private permission records and secrets in accordance with agreed location; don't accidentally hide approved shared policy, tests or documentation. Never use ignore patterns as a substitute for secret management.
