---
description: Add database persistence
---

Add SQLite database for: $ARGUMENTS

Implementation:
- Python: sqlite3 (stdlib) or SQLAlchemy for complex cases
- Node.js: better-sqlite3

Structure:
- Create tables with proper types
- Add indexes for frequent queries
- Implement CRUD operations
- Handle connection lifecycle

File: data.db in project root

After adding:
1. Create schema
2. Insert sample data
3. Query and display
4. Verify persistence across restarts
