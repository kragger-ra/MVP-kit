# Project Configuration

## SHORTCUTS
- Alt+T: toggle thinking mode
- Shift+Tab (in plan mode): auto-accept edits

## PRINCIPLES
- Working software over documentation
- Ship fast, iterate faster
- Simple solutions for real problems
- Code that runs in production

## WORKFLOW
1. Build working MVP first
2. Add features incrementally
3. Test critical paths
4. Document for handoff

## COMMANDS (Windows)
```cmd
# Python
python main.py
python -m pytest -v
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000

# Node.js
npm init -y
npm install
node index.js
npm test
```

## CODE STANDARDS
- Single file for small projects, split when needed
- Meaningful variable names
- Handle errors where they matter
- SQLite for persistence (scales to 1M+ users)
- FastAPI for Python web, Express for Node.js

## DO NOT
- Over-engineer before validating
- Add features nobody asked for
- Write comments for obvious code
- Create abstractions for single use cases
