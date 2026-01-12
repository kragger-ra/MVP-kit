---
description: Prepare project for deployment
---

Prepare for deployment: $ARGUMENTS

Checklist:
1. requirements.txt / package.json complete
2. Environment variables documented
3. .gitignore includes secrets, venv, node_modules
4. No hardcoded secrets in code
5. README has deployment section

Generate:
- requirements.txt (pip freeze) or package.json
- .env.example with required variables
- .gitignore if missing

For specific platforms:
- Vercel: vercel.json
- Railway: Procfile
- Docker: Dockerfile

Show deployment-ready status.
