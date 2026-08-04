# Planning Sessions

## Add optional jobTitle to User model (2026-08-04)

### Goal
Add an optional `jobTitle` string field with a maximum length of 30 characters to the User model and propagate it through validation and API documentation.

### Scope
- **Model**: `src/models/user.model.js` — optional String, trim, maxlength 30
- **Validation**: `user.validation.js` (create/update), `auth.validation.js` (register)
- **Swagger**: `components.yml`, `user.route.js`, `auth.route.js`
- **Tests**: unit model tests only (no integration tests)

### Decisions
- `jobTitle` accepted on all endpoints: register, create user, and update user
- No service/controller changes — request bodies pass through generically
- No migration needed — MongoDB is schemaless; existing documents omit the field until set
- No query filter for `jobTitle` on GET /users

### Files unchanged
- `src/services/user.service.js`
- `src/controllers/user.controller.js`
- `src/controllers/auth.controller.js`
- `src/models/index.js`
