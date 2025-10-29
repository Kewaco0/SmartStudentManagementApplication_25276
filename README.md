# SMART STUDENT MANAGEMENT SYSTEM

A comprehensive Spring Boot application for managing student registrations, courses, and academic programs with Rwandan administrative structure integration.

## 🚀 Features

### Core Modules
- **Student Management** - Complete student lifecycle management
- **Course Registration** - Course enrollment and waitlist system
- **Academic Programs** - Department and program management
- **User Management** - Role-based access control (Student, Instructor, Administrator)
- **Location Management** - Rwandan administrative hierarchy (Province → District → Sector → Cell → Village)

### Technical Features
- RESTful APIs with Spring Boot 3.5.7
- PostgreSQL database integration
- JPA/Hibernate for ORM
- Spring Security configuration
- Maven build automation
- Comprehensive error handling

## 🏗️ System Architecture

### Database Schema
The system follows a relational database design with 17 main entities:

#### Core Entities
- **User Management**: `UserAccount`, `Student`, `Instructor`, `Administrator`
- **Academic Structure**: `Department`, `AcademicProgram`, `Course`, `Semester`
- **Registration System**: `CourseOffering`, `Registration`, `Waitlist`, `Prerequisite`
- **Location Hierarchy**: `Province`, `District`, `Sector`, `Cell`, `Village`

#### Key Relationships
- One-to-Many: Department → Courses, Student → Registrations
- Many-to-Many: Student ↔ Course (through Registration)
- Self-referencing: Course prerequisites
- Hierarchical: Rwandan administrative structure

## 🛠️ Technology Stack

- **Backend**: Spring Boot 3.5.7
- **Database**: PostgreSQL
- **ORM**: Spring Data JPA with Hibernate
- **Security**: Spring Security
- **Build Tool**: Maven
- **Java Version**: 25
- **API Documentation**: RESTful endpoints

## 📁 Project Structure

```
smart-student-management/
├── src/main/java/com/smartschool/management/
│   ├── config/
│   │   └── SecurityConfig.java          # Security configuration
│   ├── controller/                      # REST controllers (9 classes)
│   │   ├── LocationController.java
│   │   ├── UserController.java
│   │   ├── StudentController.java
│   │   ├── InstructorController.java
│   │   ├── AdministratorController.java
│   │   ├── AcademicController.java
│   │   ├── CourseController.java
│   │   ├── RegistrationController.java
│   │   └── WaitlistController.java
│   ├── service/                         # Service interfaces (9 interfaces)
│   │   ├── LocationService.java
│   │   ├── UserService.java
│   │   ├── StudentService.java
│   │   ├── InstructorService.java
│   │   ├── AdministratorService.java
│   │   ├── AcademicService.java
│   │   ├── CourseService.java
│   │   ├── RegistrationService.java
│   │   └── WaitlistService.java
│   ├── service/impl/                    # Service implementations (9 classes)
│   │   ├── LocationServiceImpl.java
│   │   ├── UserServiceImpl.java
│   │   ├── StudentServiceImpl.java
│   │   ├── InstructorServiceImpl.java
│   │   ├── AdministratorServiceImpl.java
│   │   ├── AcademicServiceImpl.java
│   │   ├── CourseServiceImpl.java
│   │   ├── RegistrationServiceImpl.java
│   │   └── WaitlistServiceImpl.java
│   ├── repository/                      # Data access layer (17 repositories)
│   │   ├── ProvinceRepository.java
│   │   ├── DistrictRepository.java
│   │   ├── SectorRepository.java
│   │   ├── CellRepository.java
│   │   ├── VillageRepository.java
│   │   ├── UserAccountRepository.java
│   │   ├── StudentRepository.java
│   │   ├── InstructorRepository.java
│   │   ├── AdministratorRepository.java
│   │   ├── DepartmentRepository.java
│   │   ├── AcademicProgramRepository.java
│   │   ├── CourseRepository.java
│   │   ├── SemesterRepository.java
│   │   ├── CourseOfferingRepository.java
│   │   ├── RegistrationRepository.java
│   │   ├── WaitlistRepository.java
│   │   └── PrerequisiteRepository.java
│   ├── model/                           # Entity models
│   │   ├── location/                    # Location entities (5 classes)
│   │   │   ├── Province.java
│   │   │   ├── District.java
│   │   │   ├── Sector.java
│   │   │   ├── Cell.java
│   │   │   └── Village.java
│   │   ├── user/                        # User entities (4 classes)
│   │   │   ├── UserAccount.java
│   │   │   ├── Student.java
│   │   │   ├── Instructor.java
│   │   │   └── Administrator.java
│   │   ├── academic/                    # Academic entities (4 classes)
│   │   │   ├── Department.java
│   │   │   ├── AcademicProgram.java
│   │   │   ├── Course.java
│   │   │   └── Semester.java
│   │   ├── registration/                # Registration entities (4 classes)
│   │   │   ├── CourseOffering.java
│   │   │   ├── Registration.java
│   │   │   ├── Waitlist.java
│   │   │   └── Prerequisite.java
│   │   └── enums/                       # Enum definitions (12 enums)
│   │       ├── UserRole.java
│   │       ├── AccountStatus.java
│   │       ├── AcademicStatus.java
│   │       ├── Gender.java
│   │       ├── PermissionLevel.java
│   │       ├── DegreeType.java
│   │       ├── CourseLevel.java
│   │       ├── SemesterStatus.java
│   │       ├── RegistrationStatus.java
│   │       ├── Grade.java
│   │       ├── RegistrationType.java
│   │       └── WaitlistStatus.java
│   └── SmartStudentManagementApplication.java
├── src/main/resources/
│   └── application.properties           # Database and server configuration
└── pom.xml                             # Maven dependencies
```

## 🗃️ Entity Overview

### User Management
- **UserAccount**: Central authentication with role-based access
- **Student**: Academic information, enrollment status, GPA
- **Instructor**: Teaching staff with department assignment
- **Administrator**: System administrators with permission levels

### Academic Structure
- **Department**: Academic departments with contact information
- **AcademicProgram**: Degree programs with credit requirements
- **Course**: Individual courses with capacity limits
- **Semester**: Academic periods with registration windows

### Registration System
- **CourseOffering**: Specific course instances with schedules
- **Registration**: Student enrollments with grade tracking
- **Waitlist**: Course waitlist management
- **Prerequisite**: Course dependency requirements

### Location Management
Rwandan administrative hierarchy supporting student demographic data.

## 🔧 Installation & Setup

### Prerequisites
- Java 25
- PostgreSQL 18+
- Maven 3.9+

### Database Configuration
1. Create PostgreSQL database:
```sql
CREATE DATABASE student_course_registration_db;
```

2. Update `application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_course_registration_db
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### Build and Run
```bash
# Clone the repository
git clone https://github.com/yourusername/smart-student-management.git

# Navigate to project directory
cd smart-student-management

# Build the project
mvn clean compile

# Run the application
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## 📚 API Documentation

### Location Management Endpoints

#### Provinces
- `GET /api/locations/provinces` - Get all provinces
- `GET /api/locations/provinces/{code}` - Get province by code
- `POST /api/locations/provinces` - Create new province

#### Districts
- `GET /api/locations/districts` - Get all districts
- `GET /api/locations/districts/province/{provinceCode}` - Get districts by province
- `POST /api/locations/districts` - Create new district

### User Management Endpoints

#### Users
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `POST /api/users` - Create new user
- `GET /api/users/username/{username}` - Get user by username

#### Students
- `GET /api/students` - Get all students
- `GET /api/students/{id}` - Get student by ID
- `POST /api/students` - Create new student
- `GET /api/students/email/{email}` - Get student by email

### Academic Management Endpoints

#### Departments
- `GET /api/academic/departments` - Get all departments
- `GET /api/academic/departments/{code}` - Get department by code
- `POST /api/academic/departments` - Create new department

#### Courses
- `GET /api/academic/courses` - Get all courses
- `GET /api/academic/courses/code/{code}` - Get course by code
- `POST /api/academic/courses` - Create new course

## 🎯 Key Features Implemented

### ✅ Completed Functionality
- Complete CRUD operations for all entities
- Rwandan administrative location hierarchy
- Student course registration system
- Waitlist management for full courses
- Course prerequisite enforcement
- Academic program management
- User role-based system
- Comprehensive API testing suite

### 🔄 Business Logic
- Automatic GPA calculation for students
- Course capacity management
- Registration status tracking
- Waitlist position management
- Semester-based course offerings
- Department-instructor relationships

## 🐛 Troubleshooting

### Common Issues

1. **Duplicate Key Errors**: Use unique values for fields with unique constraints
2. **LOB Streaming Errors**: Fixed by replacing `@Lob` with `@Column(length = 2000)`
3. **Port Conflicts**: Application runs on port 8080 by default
4. **Database Connection**: Verify PostgreSQL is running and credentials are correct

### Error Responses
- `200 OK`: Successful operation
- `201 Created`: Resource created successfully
- `404 Not Found`: Resource doesn't exist
- `500 Internal Server Error`: Server-side issue (check logs)

🚀 Deployment

 Production Considerations
- Update database credentials in `application.properties`
- Configure proper CORS settings
- Implement proper authentication/authorization
- Set up database connection pooling
- Configure logging levels
- Enable HTTPS

🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
