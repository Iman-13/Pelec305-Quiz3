# Quiz 3 - Task Management System

Simple task management system with a Django REST Framework backend and React frontend.

## Backend

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API endpoint:

```text
GET/POST http://127.0.0.1:8000/api/tasks/
```

POST body example:

```json
{
  "title": "Finish quiz",
  "is_completed": false
}
```

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Create `frontend/.env` when deploying to Vercel:

```text
VITE_API_URL=https://your-pythonanywhere-username.pythonanywhere.com/api/tasks/
```

## Deployment Links

- GitHub: add your repository link here
- PythonAnywhere backend: add your deployed backend link here
- Vercel frontend: add your deployed frontend link here
