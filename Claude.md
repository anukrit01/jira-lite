# Project
Task management system with workflow engine (Node.js + TypeScript)

# Code style
- Use ES modules (import/export) syntax, not CommonJS (require)
- Destructure imports when possible (eg. import { foo } from 'bar')
- Use TypeScript strictly (no any)
- Follow modular structure (services, controllers, dao, transformers etc.)

# Workflow
- Validate all inputs before processing
- Keep business logic in services, not controllers
- Avoid tightly coupling workflow rules with task model
- Be sure to typecheck when you're done making a series of code changes
- Prefer running single tests, and not the whole test suite, for performance

# Tests
- Use Jest for testing
- Add tests for workflow transitions and edge cases
