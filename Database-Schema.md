# Database Schema

Documentation of OmniLearn's database structure and relationships.

## Overview

### Database Type
- PostgreSQL (primary)
- Redis (cache)
- Neo4j (graph)

### Schema Design
- Normalized structure
- Referential integrity
- Performance optimization
- Data consistency

## Core Tables

### Users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE,
  name VARCHAR(100),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### Content
```sql
CREATE TABLE content (
  id UUID PRIMARY KEY,
  title VARCHAR(255),
  body TEXT,
  author_id UUID REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

## Learning Tables

### Paths
```sql
CREATE TABLE learning_paths (
  id UUID PRIMARY KEY,
  title VARCHAR(255),
  description TEXT,
  creator_id UUID REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### Progress
```sql
CREATE TABLE user_progress (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  path_id UUID REFERENCES learning_paths(id),
  status VARCHAR(50),
  progress FLOAT,
  updated_at TIMESTAMP
);
```

## Graph Structure

### Nodes
```cypher
CREATE (n:Topic {
  id: uuid(),
  name: 'String',
  description: 'String'
});
```

### Relationships
```cypher
CREATE (a:Topic)-[r:RELATES_TO {
  type: 'String',
  weight: Float
}]->(b:Topic);
```

## Indexes

### Primary Indexes
```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_content_author ON content(author_id);
```

### Performance Indexes
```sql
CREATE INDEX idx_progress_user ON user_progress(user_id);
CREATE INDEX idx_progress_path ON user_progress(path_id);
```

## Views

### User Progress
```sql
CREATE VIEW user_path_progress AS
SELECT 
  u.name,
  lp.title,
  up.progress,
  up.status
FROM users u
JOIN user_progress up ON u.id = up.user_id
JOIN learning_paths lp ON up.path_id = lp.id;
```

## Cache Structure

### Redis Keys
```
users:{id}:profile
users:{id}:sessions
paths:{id}:progress
content:{id}:views
```

## Migration

### Version Control
```sql
CREATE TABLE migrations (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255),
  applied_at TIMESTAMP
);
```

## Resources

- [[Architecture]]
- [[Development Guide]]
- [[API Documentation]]
- [[Components]]
