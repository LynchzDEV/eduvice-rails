# My First Todo App

A simple Todo application built with Ruby on Rails featuring CRUD operations and modern CSS styling.

## Quick Start Guide

Follow these steps to create this project from scratch:

### 1. Create New Rails Project
```bash
rails new my-first-app
cd my-first-app
```

### 2. Generate Todo Scaffold
```bash
rails generate scaffold Todo title:string description:text completed:boolean
```

### 3. Start the Server
```bash
bin/rails server
```

### 4. Setup Database
Navigate to `http://localhost:3000` in your browser and click the migration button, or run:
```bash
rails db:migrate
```

### 5. Optional: Add Modern Styling

#### Update HTML Templates (Add CSS Classes Only)

**app/views/todos/index.html.erb:**
- Add `class="notice"` to notice paragraph
- Add `class="todos-title"` to h1 element
- Add `class="todos-grid"` to todos div
- Add `class="todo-actions"` to action paragraphs
- Add `class="todo-link"` to "Show this todo" links
- Add `class="new-todo-btn"` to "New todo" link

**app/views/todos/_todo.html.erb:**
- Add `class="todo-card"` to main todo div

#### Add CSS Styling

Add modern card-based styling to `app/assets/stylesheets/application.css` with:
- Responsive grid layout
- Clean card design with hover effects
- Modern typography and spacing
- Mobile-friendly responsive design

**Reference:** See the complete CSS and HTML modifications at: https://github.com/LynchzDEV/eduvice-rails/commit/1bcd49

## Features

- ✅ Create new todos
- ✅ View all todos in a grid layout
- ✅ Edit existing todos
- ✅ Delete todos
- ✅ Mark todos as completed
- ✅ Modern, responsive design

## Tech Stack

- **Backend:** Ruby on Rails 7
- **Database:** SQLite (default)
- **Frontend:** ERB templates with modern CSS
- **Styling:** Custom CSS with responsive design

## Project Structure

```
my-first-app/
├── app/
│   ├── controllers/todos_controller.rb
│   ├── models/todo.rb
│   ├── views/todos/
│   └── assets/stylesheets/application.css
├── db/migrate/
└── config/routes.rb
```

## Usage

1. Visit `http://localhost:3000/todos`
2. Click "New todo" to create your first todo
3. Fill in title, description, and completion status
4. View, edit, or delete todos as needed

## Development

- Ruby version: 3.x
- Rails version: 7.x
- Database: SQLite3

Start the development server with `bin/rails server` and visit `http://localhost:3000/todos`
