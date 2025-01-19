# API Documentation

Comprehensive documentation for OmniLearn's APIs and integrations.

## API Overview

### Authentication
- JWT tokens
- OAuth2
- API keys
- Rate limiting

### Base URLs
```
Production: https://api.omnilearn.com/v1
Staging: https://api-staging.omnilearn.com/v1
Development: http://localhost:3000/v1
```

## REST API

### Endpoints

#### Users
```
GET /users
POST /users
GET /users/:id
PUT /users/:id
DELETE /users/:id
```

#### Content
```
GET /content
POST /content
GET /content/:id
PUT /content/:id
DELETE /content/:id
```

### Request/Response Format

#### Example Request
```json
{
  "method": "POST",
  "path": "/users",
  "headers": {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
  },
  "body": {
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

#### Example Response
```json
{
  "status": 200,
  "data": {
    "id": "123",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

## GraphQL API

### Schema
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}
```

### Queries
```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    name
    email
    posts {
      title
    }
  }
}
```

## WebSocket API

### Events
```javascript
// Connection
socket.on('connect', () => {})

// Messages
socket.on('message', (data) => {})

// Errors
socket.on('error', (error) => {})
```

## Error Handling

### Error Codes
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Server Error

### Error Response
```json
{
  "error": {
    "code": 400,
    "message": "Invalid input",
    "details": {}
  }
}
```

## Rate Limiting

### Limits
- 100 requests per minute
- 1000 requests per hour
- 10000 requests per day

### Headers
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1577836800
```

## Resources

- [[Development Guide]]
- [[Code Standards]]
- [[Testing Guide]]
- [[Support]]
