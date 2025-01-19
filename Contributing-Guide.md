# Contributing Guide

Guidelines for contributing to the OmniLearn project.

## Getting Started

### Prerequisites
- Git installed
- Node.js (v18+)
- npm or yarn
- Code editor

### Setup Steps
1. Fork repository
2. Clone locally
3. Install dependencies
4. Set up environment

## Development Process

### Branch Strategy
```bash
# Feature branch
git checkout -b feature/your-feature

# Bug fix branch
git checkout -b fix/bug-description
```

### Commit Guidelines
```bash
# Format
<type>(<scope>): <description>

# Examples
feat(auth): add OAuth2 support
fix(ui): correct button alignment
docs(api): update endpoint docs
```

## Code Standards

### Style Guide
- Follow [[Code Standards]]
- Use linting rules
- Apply formatting
- Write tests

### Documentation
- Update docs
- Add comments
- Write examples
- Update changelog

## Pull Requests

### PR Template
```markdown
## Description
[Description of changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation

## Testing
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing
```

### Review Process
1. Submit PR
2. Pass checks
3. Get reviews
4. Address feedback
5. Merge

## Testing

### Requirements
- Write unit tests
- Add integration tests
- Test edge cases
- Update existing tests

### Running Tests
```bash
# Run all tests
npm run test

# Run specific tests
npm run test:unit
npm run test:integration
```

## Documentation

### Areas to Document
- Code changes
- API updates
- New features
- Breaking changes

### Wiki Updates
- Update guides
- Add examples
- Fix errors
- Add references

## Resources

- [[Development Guide]]
- [[Code Standards]]
- [[Testing Guide]]
- [[API Documentation]]
