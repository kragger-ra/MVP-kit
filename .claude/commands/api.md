---
description: Add REST API endpoints
---

Create REST API for: $ARGUMENTS

Stack:
- Python: FastAPI (run: python -m uvicorn main:app --reload)
- Node.js: Express

Endpoints:
- GET    /api/{resource}      - list with pagination
- POST   /api/{resource}      - create, return created object
- GET    /api/{resource}/{id} - get by id, 404 if not found
- PUT    /api/{resource}/{id} - update, 404 if not found
- DELETE /api/{resource}/{id} - delete, 204 on success

Requirements:
- JSON request/response
- Proper HTTP status codes
- Input validation
- Error responses with message

After creating:
1. Start server
2. Test each endpoint with curl
3. Show request/response examples
