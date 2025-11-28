# CLAUDE.md - AI Assistant Guide for Intelligent Learning Assistant (ILA)

## Project Overview

**Project Name:** Intelligent Learning Assistant (ILA)
**Repository:** Alexxiang2008/Intelligent-Learning-Assitant-ILA-
**License:** MIT License (2025)
**Status:** New Project - Initial Setup Phase

### Purpose
This project aims to build an intelligent learning assistant system that helps users with educational tasks, personalized learning, and knowledge management.

---

## Repository Structure

### Current State
```
Intelligent-Learning-Assitant-ILA-/
├── LICENSE              # MIT License
└── CLAUDE.md           # This file - AI assistant guide
```

### Expected Future Structure
As this project develops, expect the following structure:

```
Intelligent-Learning-Assitant-ILA-/
├── src/                # Source code
│   ├── core/          # Core learning assistant logic
│   ├── api/           # API endpoints
│   ├── models/        # Data models and ML models
│   ├── services/      # Business logic services
│   ├── utils/         # Utility functions
│   └── config/        # Configuration files
├── tests/             # Test suites
│   ├── unit/         # Unit tests
│   ├── integration/  # Integration tests
│   └── e2e/          # End-to-end tests
├── docs/              # Documentation
├── scripts/           # Build and deployment scripts
├── data/              # Training data and datasets
├── models/            # Trained model files
├── public/            # Static assets (if web-based)
├── .github/           # GitHub workflows and templates
├── package.json       # Node.js dependencies (if applicable)
├── requirements.txt   # Python dependencies (if applicable)
├── README.md          # Project documentation
├── LICENSE            # MIT License
└── CLAUDE.md          # This file
```

---

## Development Guidelines for AI Assistants

### 1. Code Organization Principles

#### Modularity
- Keep components small, focused, and single-purpose
- Use clear separation of concerns (UI, business logic, data access)
- Create reusable modules for common functionality

#### File Naming Conventions
- Use descriptive, lowercase names with hyphens: `learning-session-manager.js`
- Test files: `learning-session-manager.test.js`
- Type definitions: `learning-session-manager.types.ts`
- Constants: `CONSTANTS.js` or `config.js`

#### Directory Structure
- Group related files by feature/domain, not by file type
- Keep test files adjacent to source files
- Use index files for clean exports

### 2. Technology Stack Assumptions

Since this is a new project, be prepared to work with common stacks for learning applications:

#### Likely Backend Technologies
- **Node.js** with Express/Fastify/NestJS
- **Python** with Flask/FastAPI/Django
- **Database:** PostgreSQL, MongoDB, or SQLite
- **Cache:** Redis for session management

#### Likely Frontend Technologies
- **React** or **Vue.js** for UI
- **TypeScript** for type safety
- **Tailwind CSS** or **Material-UI** for styling
- **State Management:** Redux, Zustand, or Context API

#### AI/ML Components
- **OpenAI API** or **Anthropic Claude API** for language models
- **LangChain** or **LlamaIndex** for LLM orchestration
- **Vector Database:** Pinecone, Weaviate, or Chroma for knowledge retrieval
- **TensorFlow/PyTorch** for custom models

### 3. Coding Standards

#### General Principles
- **DRY (Don't Repeat Yourself):** Avoid code duplication
- **KISS (Keep It Simple):** Prefer simple solutions over complex ones
- **YAGNI (You Aren't Gonna Need It):** Don't add functionality until needed
- **Consistent formatting:** Use prettier/eslint or black/flake8

#### Code Quality
- Write self-documenting code with clear variable/function names
- Add comments only for complex logic or "why" explanations
- Keep functions small (< 50 lines ideally)
- Prefer pure functions when possible

#### Error Handling
- Always validate user inputs
- Use try-catch blocks for external API calls
- Log errors with context for debugging
- Return meaningful error messages to users

#### Security Best Practices
- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate and sanitize all user inputs
- Implement proper authentication and authorization
- Use HTTPS for all API communications

### 4. Testing Requirements

#### Test Coverage
- Aim for > 80% code coverage
- Write tests before fixing bugs (TDD when possible)
- Test edge cases and error conditions

#### Test Structure
```javascript
describe('LearningSessionManager', () => {
  describe('createSession', () => {
    it('should create a new learning session with valid input', () => {
      // Arrange
      // Act
      // Assert
    });

    it('should throw error with invalid user ID', () => {
      // Test error handling
    });
  });
});
```

### 5. Git Workflow

#### Branch Naming
- Feature branches: `feature/user-authentication`
- Bug fixes: `bugfix/session-timeout-issue`
- Hotfixes: `hotfix/critical-security-patch`
- Claude AI branches: `claude/claude-md-[session-id]` (auto-generated)

#### Commit Messages
Follow conventional commits format:
```
type(scope): subject

body (optional)

footer (optional)
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
- `feat(api): add user profile endpoint`
- `fix(auth): resolve token expiration bug`
- `docs(readme): update installation instructions`

#### Pull Requests
- Keep PRs focused and small (< 400 lines when possible)
- Write clear PR descriptions with context
- Reference related issues: "Closes #123"
- Ensure CI/CD passes before requesting review

### 6. API Design Guidelines

#### RESTful Conventions
```
GET    /api/v1/sessions          # List all sessions
GET    /api/v1/sessions/:id      # Get specific session
POST   /api/v1/sessions          # Create new session
PUT    /api/v1/sessions/:id      # Update session
DELETE /api/v1/sessions/:id      # Delete session
```

#### Request/Response Format
```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Math Session"
  },
  "error": null,
  "metadata": {
    "timestamp": "2025-11-28T14:52:00Z",
    "version": "1.0"
  }
}
```

#### Error Responses
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid user ID provided",
    "details": ["userId must be a valid UUID"]
  }
}
```

### 7. AI/ML Specific Guidelines

#### Prompt Engineering
- Store prompts in separate configuration files
- Version control prompt templates
- Use variable substitution for dynamic content
- Document expected input/output formats

#### Model Integration
- Abstract AI provider behind interfaces for easy switching
- Implement retry logic with exponential backoff
- Cache responses when appropriate
- Monitor token usage and costs

#### Data Privacy
- Anonymize user data before training
- Implement data retention policies
- Allow users to delete their data
- Be transparent about data usage

### 8. Documentation Requirements

#### Code Documentation
- Document all public APIs and interfaces
- Include usage examples in docstrings
- Maintain a CHANGELOG.md for version history
- Update README.md with setup instructions

#### API Documentation
- Use OpenAPI/Swagger for REST APIs
- Generate documentation automatically when possible
- Include code examples in multiple languages
- Document rate limits and authentication

### 9. Performance Considerations

#### Optimization Guidelines
- Profile before optimizing
- Implement caching for expensive operations
- Use pagination for large datasets
- Optimize database queries (use indexes)
- Lazy load resources when possible

#### Scalability
- Design stateless services when possible
- Use message queues for async operations
- Implement horizontal scaling strategies
- Monitor resource usage and bottlenecks

### 10. AI Assistant Workflow

When working on this project, follow these steps:

#### 1. Understand the Request
- Read the issue/task description carefully
- Ask clarifying questions if requirements are unclear
- Identify the scope and dependencies

#### 2. Explore the Codebase
- Use `Grep` to find relevant code patterns
- Use `Glob` to locate related files
- Read existing implementations for consistency
- Check for existing tests and documentation

#### 3. Plan the Implementation
- Break down the task into smaller steps
- Use `TodoWrite` to track progress
- Consider edge cases and error scenarios
- Identify files that need to be created or modified

#### 4. Implement Changes
- Follow existing code style and patterns
- Write tests alongside code
- Keep changes focused and minimal
- Avoid over-engineering

#### 5. Test and Validate
- Run all tests to ensure nothing breaks
- Test edge cases manually if needed
- Verify error handling works correctly
- Check for security vulnerabilities

#### 6. Document Changes
- Update relevant documentation
- Add comments for complex logic
- Update CHANGELOG.md if applicable
- Write clear commit messages

#### 7. Commit and Push
- Create atomic commits with clear messages
- Push to the designated branch
- Ensure CI/CD passes
- Create PR with detailed description

---

## Common Patterns and Anti-Patterns

### ✅ DO

- **Use TypeScript/Type Hints:** Catch errors at compile time
- **Validate Inputs:** Trust no external data
- **Handle Errors Gracefully:** Provide helpful error messages
- **Write Tests:** Catch bugs before users do
- **Keep Functions Pure:** Easier to test and reason about
- **Use Environment Variables:** Never hardcode configuration
- **Log Appropriately:** Help debug issues in production
- **Comment Complex Logic:** Help future developers (including AI)

### ❌ DON'T

- **Don't Commit Secrets:** Use .env and .gitignore
- **Don't Ignore Errors:** Silent failures are the worst
- **Don't Over-Abstract:** Premature abstraction is evil
- **Don't Skip Tests:** They save time in the long run
- **Don't Use Magic Numbers:** Use named constants
- **Don't Mutate State:** Prefer immutability when possible
- **Don't Couple Components:** Keep dependencies minimal
- **Don't Optimize Prematurely:** Profile first, optimize second

---

## Learning Assistant Specific Guidelines

### User Experience Principles
1. **Personalization:** Adapt to individual learning styles
2. **Feedback:** Provide immediate, constructive feedback
3. **Progress Tracking:** Show clear learning progress
4. **Engagement:** Keep interactions interesting and relevant
5. **Privacy:** Respect user data and learning history

### Key Features to Consider
- User authentication and profiles
- Learning path customization
- Knowledge assessment and quizzing
- Progress tracking and analytics
- Content recommendation engine
- Spaced repetition for retention
- Multi-modal content support (text, video, audio)
- Collaborative learning features
- Gamification elements
- Accessibility features (WCAG compliance)

### Data Models (Suggested)
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  learningProfile: LearningProfile;
  createdAt: Date;
  updatedAt: Date;
}

interface LearningSession {
  id: string;
  userId: string;
  topic: string;
  startTime: Date;
  endTime?: Date;
  interactions: Interaction[];
  summary: string;
}

interface KnowledgeNode {
  id: string;
  topic: string;
  content: string;
  difficulty: 'beginner' | 'intermediate' | 'advanced';
  prerequisites: string[];
  relatedTopics: string[];
}

interface UserProgress {
  userId: string;
  knowledgeNodeId: string;
  mastery: number; // 0-100
  lastReviewed: Date;
  nextReview: Date;
}
```

---

## Environment Setup

### Prerequisites
- Git installed
- Code editor (VS Code recommended)
- Package manager (npm, yarn, or pip)
- Database (when needed)
- Environment variables configured

### Initial Setup (To Be Updated)
```bash
# Clone repository
git clone <repository-url>
cd Intelligent-Learning-Assitant-ILA-

# Install dependencies (when package.json exists)
npm install  # or pip install -r requirements.txt

# Copy environment template
cp .env.example .env

# Configure environment variables
# Edit .env with your settings

# Run tests
npm test  # or pytest

# Start development server
npm run dev  # or python app.py
```

### Environment Variables (Future)
```
# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://localhost:5432/ila_db
REDIS_URL=redis://localhost:6379

# AI Services
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# Authentication
JWT_SECRET=your-secret-key
SESSION_TIMEOUT=3600

# External Services
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
```

---

## Troubleshooting

### Common Issues and Solutions

#### Build Failures
- Clear cache: `npm clean cache --force` or `rm -rf node_modules && npm install`
- Check Node/Python version compatibility
- Verify all dependencies are installed

#### Test Failures
- Ensure test database is set up correctly
- Check for environment-specific issues
- Run tests in isolation to identify conflicts

#### Runtime Errors
- Check logs for detailed error messages
- Verify environment variables are set correctly
- Ensure external services (DB, APIs) are accessible

---

## Resources and References

### Internal Documentation
- README.md - Project overview and setup
- CONTRIBUTING.md - Contribution guidelines (to be created)
- API.md - API documentation (to be created)

### External Resources
- [MIT License](https://opensource.org/licenses/MIT)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## Version History

### v1.0.0 - 2025-11-28
- Initial CLAUDE.md creation
- Established project structure and guidelines
- Defined coding standards and best practices
- Set up AI assistant workflow

---

## Questions or Issues?

If you encounter issues or have questions about this guide:
1. Check existing documentation in the `docs/` folder
2. Review closed issues for similar problems
3. Create a new issue with detailed description
4. Tag appropriately for quick triage

---

**Last Updated:** 2025-11-28
**Maintained By:** Project contributors and AI assistants
**Review Frequency:** Quarterly or as needed for major changes
