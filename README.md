# Todo Context Local

A modern, responsive todo list application built with React, demonstrating Context API usage for state management and local storage persistence.

## What This Project Does

This is a full-featured todo application that allows users to:

- **Add Todos**: Create new todo items with a simple form interface
- **Edit Todos**: Click the edit button (✏️) to modify existing todo items inline
- **Complete Todos**: Mark todos as complete/incomplete with checkboxes
- **Delete Todos**: Remove todos permanently with the delete button (❌)
- **Persistent Storage**: All todos are automatically saved to browser localStorage and restored on page reload

## Key Features

### State Management with React Context
- Uses React Context API (`TodoContext`) for centralized state management
- Custom `useTodo` hook provides easy access to todo operations throughout the app
- Demonstrates proper provider pattern implementation

### Local Storage Integration
- Automatically saves todos to localStorage whenever the todo list changes
- Loads saved todos on application startup
- No data loss between browser sessions

### Responsive UI with Tailwind CSS
- Modern dark theme with gradient backgrounds
- Responsive design that works on all screen sizes
- Visual feedback for completed todos (strikethrough text, different background colors)
- Smooth transitions and hover effects

### Component Architecture
- **App.jsx**: Main application component with todo logic and localStorage integration
- **TodoForm**: Handles new todo creation with form validation
- **TodoItem**: Individual todo item with edit, complete, and delete functionality
- **TodoContext**: Centralized state management and context provider

## Technology Stack

- **React 19.1.1**: Latest React with modern hooks and features
- **Vite**: Fast build tool and development server
- **Tailwind CSS 4.1.11**: Utility-first CSS framework for styling
- **ESLint**: Code quality and consistency enforcement

## Getting Started

### Prerequisites
- Node.js (latest LTS version recommended)
- npm or yarn package manager

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd todocontextlocal

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Available Scripts
- `npm run dev`: Start development server with hot reload
- `npm run build`: Build the app for production
- `npm run lint`: Run ESLint for code quality checks
- `npm run preview`: Preview the production build locally

## Project Structure
```
src/
├── components/
│   ├── TodoForm.jsx      # New todo creation form
│   ├── TodoItem.jsx      # Individual todo item component
│   └── index.js          # Component exports
├── contexts/
│   ├── TodoContext.js    # React Context for todo state
│   └── index.js          # Context exports
├── assets/               # Static assets
├── App.jsx              # Main application component
├── main.jsx             # Application entry point
└── index.css            # Global styles
```

## Learning Objectives

This project demonstrates:
1. React Context API for state management
2. Custom hooks creation and usage
3. Local storage integration in React
4. Component composition and reusability
5. Modern React patterns with functional components and hooks
6. CSS-in-JS styling with Tailwind CSS
7. Form handling and controlled components

## Future Enhancements

Potential features that could be added:
- Todo categories/tags
- Due dates and reminders
- Search and filter functionality
- Import/export functionality
- Dark/light theme toggle
- Drag and drop reordering
