# University ERP System - Setup and Run Instructions

## Prerequisites
- Java 17 or higher
- Node.js 18 or higher  
- MySQL 8.0 or higher

## Step 1: Database Setup

1. Open MySQL Workbench or command line
2. Run the schema file:
```bash
mysql -u root -p < database/schema.sql
```

Or manually create the database:
```sql
CREATE DATABASE university_erp;
USE university_erp;
-- Then run all commands from schema.sql
```

## Step 2: Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Update application.properties with your MySQL credentials:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/university_erp
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

3. Build and run:
```bash
mvn clean install
mvn spring-boot:run
```

The backend will start on http://localhost:8080

## Step 3: Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

The frontend will start on http://localhost:5173

## Step 4: Login

Use these default credentials:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@university.edu | admin123 |
| Faculty | john.smith@university.edu | admin123 |
| Student | student1@university.edu | admin123 |

Note: Passwords in the database are pre-hashed with BCrypt. The default password is "admin123" for all users.

## Project Structure

```
erp-system/
├── backend/           # Spring Boot API
│   └── src/main/java/com/university/erp/
│       ├── controller/   # REST endpoints
│       ├── service/      # Business logic
│       ├── repository/   # Data access
│       ├── entity/       # JPA entities
│       ├── dto/          # Data transfer objects
│       └── security/     # JWT auth
├── frontend/          # React UI
│   └── src/
│       ├── pages/       # Dashboard pages
│       ├── context/     # Auth context
│       └── services/    # API client
├── database/          # SQL schema
└── docs/             # Documentation
```

## API Endpoints

All API endpoints are documented in docs/API.md

Base URL: http://localhost:8080/api

Key endpoints:
- POST /api/auth/login - Login
- GET /api/departments - List departments
- GET /api/students - List students
- GET /api/faculty - List faculty
- GET /api/courses - List courses

## Troubleshooting

1. **MySQL Connection Error**: Check database credentials in application.properties
2. **Port Already in Use**: Change server.port in application.properties
3. **CORS Error**: Already configured in backend security
4. **Token Expired**: Login again to get new token
