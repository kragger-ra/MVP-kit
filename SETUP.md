# Setup Guide (Windows)

## Quick Setup

### 1. Create workspace
```powershell
mkdir C:\projects\mvp-kit
cd C:\projects\mvp-kit
```

### 2. Extract archive
- Download `mvp-kit.zip`
- Extract to `C:\projects\mvp-kit`
- Verify `.claude` folder exists (enable hidden files if needed)

### 3. Initialize git
```powershell
git init
git add -A
git commit -m "Initial setup"
```

### 4. Start Claude Code
```powershell
claude
```

### 5. Verify setup
```
/help
```

You should see commands: `/project:mvp`, `/project:feature`, `/project:db`, etc.

---

## Structure

```
mvp-kit/
├── .claude/
│   ├── commands/
│   │   ├── api.md
│   │   ├── commit.md
│   │   ├── db.md
│   │   ├── deploy.md
│   │   ├── feature.md
│   │   ├── fix.md
│   │   ├── mvp.md
│   │   ├── plan.md
│   │   ├── readme.md
│   │   ├── refactor.md
│   │   ├── tests.md
│   │   └── ui.md
│   └── settings.json
├── CLAUDE.md
├── PITFALLS.md
├── PLANNER_PROMPT.md
├── TEMPLATES.md
└── WORKFLOW.md
```

---

## Creating New Projects

### Option A: Work in kit folder
```powershell
cd C:\projects\mvp-kit
claude
# After project: git checkout . && git clean -fd
```

### Option B: Copy kit for each project
```powershell
# Create template once
Copy-Item -Recurse C:\projects\mvp-kit C:\projects\template

# For new project
Copy-Item -Recurse C:\projects\template C:\projects\my-new-app
cd C:\projects\my-new-app
claude
```

---

## Workflow

1. **Plan** (optional — or use free AI with PLANNER_PROMPT.md)
   ```
   /plan [project idea]
   ```

2. **Build**
   ```
   /mvp [description]
   ```

3. **Iterate**
   ```
   /feature [what to add]
   /db [what to store]
   /ui (for web apps)
   ```

4. **Quality**
   ```
   /tests
   /refactor
   ```

5. **Ship**
   ```
   /readme
   /deploy [platform]
   /commit "feat: complete MVP"
   ```

---

## Windows Notes

### Python
- Use `python` (not `python3`)
- For web servers: `python -m uvicorn main:app --reload`
- Virtual env: `python -m venv venv` → `.\venv\Scripts\activate`

### Paths
- Both `\` and `/` work in Python
- Avoid spaces in paths

### Terminal
- PowerShell or CMD both work
- Windows Terminal recommended

---

## PowerShell Aliases (optional)

Add to `$PROFILE` (run `notepad $PROFILE`):

```powershell
function proj { 
    param($name)
    Copy-Item -Recurse C:\projects\template "C:\projects\$name"
    Set-Location "C:\projects\$name"
    claude
}
```

Usage:
```powershell
proj my-awesome-app
```

---

## Checklist

- [ ] Archive extracted
- [ ] `.claude` folder visible
- [ ] Git initialized
- [ ] `claude` runs without errors
- [ ] `/help` shows project commands
- [ ] Test with `/mvp CLI calculator: add, subtract. One file calc.py`
- [ ] Python works: `python --version`
- [ ] Node works: `node --version`
