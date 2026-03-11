# ERP-Based Integrated Student Management System

## Project Overview
- **Project Name**: University ERP System
- **Tech Stack**: React.js (Frontend), Spring Boot (Backend), MySQL (Database)
- **Architecture**: REST API with clean architecture

## Implementation Plan

### Phase 1: Database Schema
- [x] Create MySQL database schema with all required tables
- [x] Define relationships and indexes
- [x] Create sample test data


- [ ] Implement controllers
- [ ] Configure JWT authentication
- [ ] Implement role-based authorization

### Phase 3: React Frontend
- [ ] Setup React project with Vite
- [ ] Configure routing
- [ ] Create UI components
- [ ] Implement authentication pages
- [ ] Create dashboards (Admin, Faculty, Student)
- [ ] Implement all module UIs

### Phase 4: Integration
- [ ] Connect frontend with backend APIs
- [ ] Test all functionalities
- [ ] Fix any integration issues

## Deliverables
1. [x] MySQL schema file (database/schema.sql)
2. [x] Spring Boot backend project (backend/)
3. [x] React frontend project (frontend/)
4. [x] API documentation (docs/API.md)
5. [x] Folder structure documentation (docs/FOLDER_STRUCTURE.md)

## How to Run

### 1. Database Setup
```bash
mysql -u root -p < database/schema.sql
```

### 2. Backend Setup
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Default Login Credentials
- Admin: admin@university.edu / admin123
- Faculty: john.smith@university.edu / faculty123  
- Student: student1@university.edu / student123

