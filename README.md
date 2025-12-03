## This small Spring Boot application with basic CRUD operation is Build by "Ankit Yadav".

### Requirements to run project
- java 21
- MySQL
- Maven (4.0.0)
- IDEA (Intellij)

### Instruction for Setup
1. Create Database : with name "student_test"
2. Connect Database with java project (update "application.properties")
3. run project

### Dependencies
- Spring Web 
- Spring Data JPA
- Spring Boot DevTools
- Validation
- MySQL Driver
- Lombok (optional for removing getters and setters)

### Base URL : http://localhost:8080/students

### API Test(You can use postman or browser)
1. Get all students : http://localhost:8080/students
2. Get students bu id : http://localhost:8080/students/1
3. Delete student : -X DELETE http://localhost:8080/students/1

