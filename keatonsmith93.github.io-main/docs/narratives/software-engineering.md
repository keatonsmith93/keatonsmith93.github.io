# Software Design and Engineering Enhancement

## Original Artifact

Description

## Enhancement Summary

Role-based authorization

Route protection

Delete functionality

Centralized error handling

Improved authentication flow

## Narrative

The artifact selected for this enhancement is the Travlr Getaways full-stack travel management application originally developed during CS-465 Full Stack Development. The application consists of an Angular frontend, a Node.js and Express backend, and a MongoDB database. The system allows users to view and manage travel packages through a web-based interface while utilizing RESTful APIs and JSON Web Token (JWT) authentication.
I selected this artifact because it is one of the most comprehensive projects completed during my Computer Science program. The application incorporates frontend development, backend API design, database integration, authentication, and software architecture principles, making it an excellent candidate for demonstrating growth through enhancement.
I chose this artifact because it demonstrates a broad range of software engineering skills and provides opportunities for meaningful improvement. The original project already implemented a layered architecture with Angular services, Express routes, controllers, authentication, and MongoDB integration. These components showcase my ability to design and develop a full-stack application using modern development frameworks and tools.
The enhancement focused on improving the application's security, maintainability, scalability, and overall software architecture. Several significant improvements were implemented.
First, I expanded the authentication system by introducing role-based authorization. The original application authenticated users but treated all authenticated users equally. The enhanced version now supports user roles, allowing the system to distinguish between administrative and standard users.
Second, I created authorization middleware to enforce role-based access control. Administrative functions such as creating, editing, and deleting trip records are now protected and available only to authorized users.
Third, I expanded the application's functionality by implementing secure delete operations. The original application supported create, read, and update operations but did not include delete functionality. The enhanced version now provides full CRUD capabilities while ensuring that only authorized users may remove records.
Fourth, I refactored the authentication workflow within the Angular application. The original implementation relied on a timing-based approach using a delay to determine whether login operations had completed successfully. The enhanced version uses Angular's observable pattern directly, resulting in a cleaner, more reliable, and more maintainable implementation.
Finally, I implemented a centralized error handling service. Rather than handling errors independently throughout the application, a dedicated service now provides a consistent framework for processing and displaying error conditions. Collectively, these enhancements improve maintainability, security, functionality, and overall software quality.
Course Outcome Four is demonstrated through the implementation of modern software engineering techniques, frameworks, and tools to improve an existing computing solution. The enhancement required the application of Angular, TypeScript, Node.js, Express, MongoDB, middleware design, authentication mechanisms, and application architecture principles to deliver additional value and functionality.
Course Outcome Five is strongly supported through the implementation of role-based authorization, secure route protection, administrative access controls, and improved authentication design. The project enhancement required evaluating potential security vulnerabilities and implementing controls that limit access to sensitive operations.
The enhancement also supports Course Outcome Three by evaluating existing software design choices and implementing improved solutions that balance security, usability, maintainability, and functionality.
This enhancement provided valuable experience working with an existing code base rather than creating a project from scratch. While the original application functioned correctly, analyzing it from a software engineering perspective revealed several opportunities for improvement.
One of the most important lessons learned was the distinction between authentication and authorization. Prior to completing this enhancement, the application focused primarily on verifying user identity. Through the implementation of role-based authorization, I developed a deeper understanding of how enterprise applications control access to resources and functionality.
Another important lesson involved Angular's reactive programming model. Refactoring the login workflow required a more thorough understanding of observables, asynchronous operations, and proper handling of API responses. Eliminating the timing-based authentication approach resulted in cleaner and more reliable code.
The most challenging aspect of the enhancement was ensuring that multiple application layers worked together correctly. Changes to user roles affected the database schema, JWT payload generation, middleware processing, API routes, and frontend functionality. Successfully integrating these changes reinforced the importance of planning, testing, and maintaining clear separation of responsibilities within a software system.
Overall, this enhancement significantly strengthened the original artifact by improving security, expanding functionality, and applying software engineering best practices. The completed work demonstrates growth in software design, application architecture, secure development practices, and full-stack software engineering.


## Original Code

Link

## Enhanced Code

Link
