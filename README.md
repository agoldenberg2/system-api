# Task Management API

This project is a REST API for managing projects and tasks using Node.js, Express, and SQLite. The original system allowed anyone to access all data, which was a security issue. I added user authentication so users now have to register and log in, and they can only access their own projects and tasks.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
   create a .env file
     DB_NAME=task_management.db
     DB_TYPE=sqlite
     NODE_ENV=development
     PORT=3000


2. Create the database:
    ```bash
    npm run setup
    ```


3. Seed with sample data:
    ```bash
    npm run seed
    ```

4. Start the server:
    ```bash
    npm start
    ```


## API Endpoints

### Projects

- `GET /api/projects` - Get all projects
- `GET /api/projects/:id` - Get project by ID
- `POST /api/projects` - Create new project
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project

### Tasks

- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/:id` - Get task by ID
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

## Project Structure

```plaintext
task-management-api/
├── database/
│   ├── setup.js    # Database setup and models
│   └── seed.js     # Sample data
├── server.js       # Main server file
├── package.json    # Dependencies
├── .env            # Environment variables
└── README.md       # This file
```