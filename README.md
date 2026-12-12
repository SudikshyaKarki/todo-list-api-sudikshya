# To-Do List REST API

## Project Description
This project is a collaborative To-Do List REST API developed using Node.js, Express.js, and MongoDB. It allows users to create, retrieve, update, and delete tasks through HTTP requests.

## Technologies Used
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- Postman

## Features
- Create new tasks.
- Retrieve all tasks.
- Retrieve a specific task using its ID.
- Update existing tasks.
- Delete tasks.
- Filter tasks by completion status.
- Validate incoming request data.
- Handle errors with appropriate HTTP status codes.
- Store task data in MongoDB.

## Task Properties
Each task includes:
- `title` – Required task title.
- `description` – Task description.
- `isCompleted` – Completion status.
- `dueDate` – Optional due date.
- `createdAt` – Task creation timestamp.
- `updatedAt` – Last update timestamp.

## Installation and Setup

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Navigate into the project folder:

   ```bash
   cd todo-list-api-sudikshya
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the root directory:

   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

The API will run at `http://localhost:5000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Retrieve all tasks |
| GET | `/api/tasks/:id` | Retrieve one task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks?completed=true` | Retrieve completed tasks |
| GET | `/api/tasks?completed=false` | Retrieve pending tasks |

## Testing
The API was tested using Postman. Testing included CRUD operations, task filtering, input validation, and invalid task ID handling.

The exported Postman collection is available in the `postman` folder.

## Author
Sudikshya Karki
