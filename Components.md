# Components

Documentation for OmniLearn's reusable components and UI elements.

## Core Components

### Navigation
```jsx
<Navigation>
  <NavItem to="/home">Home</NavItem>
  <NavItem to="/learn">Learn</NavItem>
</Navigation>
```

### Layout
```jsx
<Layout>
  <Header />
  <Sidebar />
  <Content />
  <Footer />
</Layout>
```

## UI Elements

### Buttons
```jsx
<Button variant="primary">Click Me</Button>
<Button variant="secondary">Cancel</Button>
<IconButton icon="edit" />
```

### Forms
```jsx
<Form onSubmit={handleSubmit}>
  <Input type="text" name="username" />
  <Select options={options} />
  <Submit>Save</Submit>
</Form>
```

## Interactive Components

### Knowledge Graph
```jsx
<KnowledgeGraph
  nodes={nodes}
  edges={edges}
  onNodeClick={handleClick}
/>
```

### Learning Path
```jsx
<LearningPath
  steps={steps}
  progress={progress}
  onComplete={handleComplete}
/>
```

## Data Display

### Cards
```jsx
<Card>
  <CardHeader title="Title" />
  <CardContent>Content</CardContent>
  <CardActions>Actions</CardActions>
</Card>
```

### Lists
```jsx
<List>
  <ListItem>Item 1</ListItem>
  <ListItem>Item 2</ListItem>
</List>
```

## Feedback Components

### Notifications
```jsx
<Notification
  type="success"
  message="Operation successful"
/>
```

### Progress
```jsx
<ProgressBar value={75} />
<LoadingSpinner size="medium" />
```

## Modal Components

### Dialogs
```jsx
<Dialog
  open={isOpen}
  onClose={handleClose}
  title="Confirm Action"
/>
```

### Popovers
```jsx
<Popover
  anchor={anchorEl}
  content="Additional info"
/>
```

## Form Components

### Inputs
```jsx
<TextInput
  label="Username"
  value={username}
  onChange={handleChange}
/>
```

### Selectors
```jsx
<Dropdown
  options={options}
  value={selected}
  onChange={handleSelect}
/>
```

## Resources

- [[Development Guide]]
- [[Code Standards]]
- [[User Guide]]
- [[Architecture]]
