# 12-Week Node.js Backend Development Curriculum

**Start Date:** November 10, 2025  
**Target Completion:** February 2, 2026  
**Total Hours:** ~180 hours (15 hours/week)

---

## Quick Navigation
- [Week 1: Node.js Fundamentals](#week-1)
- [Week 2: Async Programming](#week-2)
- [Week 3: Express Servers](#week-3)
- [Week 4: Validation & Errors](#week-4)
- [Week 5: MongoDB](#week-5)
- [Week 6: ORMs](#week-6)
- [Week 7: Authentication](#week-7)
- [Week 8: External Communication](#week-8)
- [Week 9: Performance & Scaling](#week-9)
- [Week 10: Testing](#week-10)
- [Week 11: Advanced Architectures](#week-11)
- [Week 12: Deployment & Production](#week-12)

---

## Week 1: Node.js Introduction and Setup {#week-1}

### 1. Weekly Overview
This week establishes your foundational understanding of the Node.js environment. You will learn what Node.js is, how it processes requests, and successfully set up your development environment to run your first basic HTTP server.

### 2. Daily Breakdown

**Day 1: What is Node.js and Its History**
- Learn what Node.js is and why it was created
- Understand how Node.js differs from browser JavaScript
- Installation and setup of Node.js
- Running simple JS files outside the browser
- Verify installation with `node -v` and `npm -v`

**Day 2: Exploring HTTP Transactions**
- Understanding the Request and Response objects
- How HTTP works (methods, headers, status codes)
- The anatomy of an HTTP transaction
- Client-server model basics

**Day 3: Node.js Built-in http Module**
- Using the built-in `http` module
- Creating a simple HTTP server
- Understanding ports and localhost
- Basic server lifecycle

**Day 4: Implement Basic Server Structure**
- Implementing a server that listens on a specific port
- Returning responses with proper headers
- Handling basic routing
- **Start Project 1: Basic HTTP Server**

**Day 5: Review & Documentation**
- Review core concepts
- Ensure the server responds correctly on port 3000
- Document the basic setup in your notes
- Self-assessment and reflection

### 3. Key Files to Create This Week
- `server.js` - Basic HTTP server that listens on a port and sends a message
- `exercises/module-basics.js` - Module imports/exports demonstration
- `exercises/http-response.js` - Basic HTTP response exercise
- `exercises/port-listener.js` - Server listening on different ports

### 4. Week Completion Checklist
- [ ] Node.js installed and verified
- [ ] Understand HTTP request/response cycle
- [ ] Can explain what Node.js is and its benefits
- [ ] Created and ran basic HTTP server
- [ ] All 3 exercises completed
- [ ] Project 1: Basic HTTP server running on port 3000
- [ ] Notes documented with key concepts
- [ ] Self-assessment passed (8/10 minimum)

### 5. Resources from Your Sources
- https://youtube.com/watch?v=f2EqECiTBL8
- https://nodejs.org/en/learn/getting-started/introduction-to-nodejs
- https://nodejs.org/en/learn/modules/anatomy-of-an-http-transaction
- https://w3schools.com/nodejs/nodejs_intro.asp

### 6. Key Concepts to Document in `notes/concepts.md`
- What is Node.js?
- Event-driven architecture
- Non-blocking I/O
- The http module and how it works
- Understanding ports and localhost
- HTTP methods (GET, POST, etc.)
- Request and Response objects

### 7. Self-Assessment Questions
1. What is Node.js and how does it differ from JavaScript in the browser?
2. What is non-blocking I/O and why is it important?
3. How do you create a basic HTTP server?
4. What are the main HTTP methods?
5. Explain the request-response cycle
6. What is a port and why is it necessary?
7. How do you start a Node.js server?
8. What happens when you create a server listening on port 3000?
9. How do you send a response from a server?
10. What's the difference between `localhost` and an IP address?

---

## Week 2: Mastering Asynchronous Programming {#week-2}

### 1. Weekly Overview
This week is crucial for mastering non-blocking I/O, which is core to Node.js performance. You will transition from nested callbacks (callback hell) to modern, clean code using async/await.

### 2. Daily Breakdown

**Day 1: Async Programming Fundamentals**
- Review of JavaScript asynchronous programming concepts
- Understanding the event loop (conceptual understanding)
- Synchronous vs. asynchronous code
- Why async matters in Node.js

**Day 2: Working with Callbacks**
- Understanding callbacks
- Implementing nested I/O operations
- Experiencing "callback hell"
- Common callback patterns

**Day 3: Introduction to Promises**
- What are Promises?
- Promise states (pending, resolved, rejected)
- Creating and consuming Promises
- Promise chaining

**Day 4: Mastering Async/Await**
- Async/await syntax and usage
- Error handling with try/catch
- Converting Promises to async/await
- **Start Project 2: I/O Operations Refactoring**

**Day 5: Refactoring & Review**
- Refactor Project 2 completely using async/await
- Compare callback vs Promise vs async/await
- Error handling best practices
- Documentation and reflection

### 3. Key Files to Create This Week
- `file-reader-callbacks.js` - Sequential file reads using callbacks
- `file-reader-promises.js` - Sequential file reads using Promises
- `file-reader-async.js` - Sequential file reads using async/await (Project 2)
- `exercises/promise-conversion.js` - Converting functions to Promises
- `exercises/async-await-conversion.js` - Converting to async/await

### 4. Week Completion Checklist
- [ ] Understand the event loop conceptually
- [ ] Can explain callbacks, Promises, and async/await
- [ ] Experience "callback hell" and understand why to avoid it
- [ ] All exercises completed
- [ ] Project 2: File reading refactored with async/await
- [ ] Can handle errors in async functions
- [ ] Notes documented with progression
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://nodejs.org/en/learn/asynchronous-work/javascript-asynchronous-programming-and-callbacks
- https://nodejs.org/en/learn/modules/discover-promises-in-nodejs
- https://w3schools.com/nodejs/nodejs_async_await.asp
- https://blog.risingstack.com/mastering-async-await-in-nodejs/
- https://dev.to/johongirr/authentication-and-jwt-in-nodejs-5aj3

### 6. Key Concepts to Document
- Callback functions and patterns
- The event loop and how it works
- Promises: creation and consumption
- Async/await syntax
- Error handling with try/catch
- Promise chaining vs async/await
- Common async patterns in Node.js

### 7. Self-Assessment Questions
1. Explain the event loop in Node.js
2. What is callback hell and why is it problematic?
3. How do you create a Promise?
4. What are the three states of a Promise?
5. How does async/await relate to Promises?
6. How do you handle errors in async functions?
7. Can you mix Promises and async/await?
8. What's the difference between `Promise.all()` and sequential awaits?
9. When would you use callbacks vs Promises vs async/await?
10. How does Node.js handle multiple async operations?

---

## Week 3: Building Web Servers with Express and Middleware {#week-3}

### 1. Weekly Overview
You will move to building robust web servers using the Express framework. The primary goal is mastering REST API design and understanding the power and function of Express Middleware within the request-response cycle.

### 2. Daily Breakdown

**Day 1: Introduction to Express**
- Setting up Express application
- Understanding Express structure
- Basic routing concepts
- Hello World Express server

**Day 2: REST API Routes - GET & POST**
- Defining API routes for data retrieval (GET)
- Handling data creation (POST)
- Understanding Request and Response objects in Express
- Returning JSON responses

**Day 3: Express Middleware Fundamentals**
- What is middleware and how it works
- Middleware chain and order
- Implementing basic middleware for logging
- Request body parsing middleware

**Day 4: Complete REST Routes - PUT & DELETE**
- Defining update routes (PUT)
- Defining deletion routes (DELETE)
- **Start Project 3: To-Do List REST API (in-memory storage)**

**Day 5: Complete Project 3**
- Implement all four CRUD routes
- Add basic middleware for CORS or request logging
- Test all endpoints
- Documentation

### 3. Key Files to Create This Week
- `app.js` - Express entry point
- `routes/todo.js` - All CRUD endpoints
- `middleware/logger.js` - Custom logging middleware
- `package.json` - Project dependencies
- All exercises with custom middleware

### 4. Week Completion Checklist
- [ ] Express installed and basic server running
- [ ] Understand REST API principles (GET, POST, PUT, DELETE)
- [ ] Created custom logging middleware
- [ ] All CRUD routes implemented
- [ ] Project 3: To-Do API with all routes working
- [ ] Can explain middleware and request-response cycle
- [ ] All exercises completed
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://youtube.com/watch?v=LAUi8pPlcUM
- https://w3schools.com/nodejs/nodejs_rest_api.asp
- https://w3schools.com/nodejs/nodejs_middleware.asp
- https://expressjs.com/en/guide/using-middleware.html
- https://geeksforgeeks.org/middleware-in-express/

### 6. Key Concepts to Document
- Express.js basics and routing
- REST API principles and design
- HTTP methods and status codes
- Request and Response objects
- Middleware concept and implementation
- Middleware chains and order
- CORS and request parsing
- In-memory data storage

### 7. Self-Assessment Questions
1. What is Express.js and why is it useful?
2. How do you create a basic Express route?
3. What is a REST API?
4. Explain the difference between GET, POST, PUT, and DELETE
5. What are middleware functions?
6. Why is middleware order important?
7. How do you parse JSON request bodies?
8. What should a 404 status code mean?
9. How do you handle query parameters in Express?
10. What's the purpose of the `next()` function in middleware?

---

## Week 4: Data Validation and Error Handling {#week-4}

### 1. Weekly Overview
You will significantly improve the robustness and professionalism of your API by implementing advanced data validation using Joi and establishing a consistent, centralized system for catching and reporting errors.

### 2. Daily Breakdown

**Day 1: Introduction to Data Validation**
- Understanding security benefits of input validation
- Joi vs. Yup comparison
- Why validation is critical
- Common validation patterns

**Day 2: Implementing Joi Validation**
- Setting up Joi in your project
- Creating validation schemas
- Validating request bodies
- Validating query parameters

**Day 3: Advanced Error Handling**
- Understanding error handling best practices
- HTTP status codes for different errors
- Standardizing error response format
- Global error handling middleware

**Day 4: Error Handling Middleware**
- Creating comprehensive error handler
- Catching validation errors
- **Start Project 4: Enhanced To-Do API with Validation**

**Day 5: Complete Project 4**
- Implement Joi validation for all routes
- Global error handler active
- Test validation and error responses
- Documentation

### 3. Key Files to Create This Week
- `validators/todoValidator.js` - Joi validation schemas
- `middleware/errorHandler.js` - Centralized error handling
- Enhanced `routes/todo.js` - With validation middleware
- `exercises/validation-schemas.js` - Custom validation exercises

### 4. Week Completion Checklist
- [ ] Understand Joi validation library
- [ ] Created validation schemas for multiple entities
- [ ] Implemented global error handler
- [ ] Project 4: Validation and error handling integrated
- [ ] Can handle validation errors gracefully
- [ ] Understanding of HTTP status codes
- [ ] All exercises completed
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_error_handling.asp
- https://blog.tericcabrel.com/validate-request-body-and-parameter-in-express-api
- https://betterstack.com/community/guides/scaling-nodejs/joi-vs-yup/
- https://hng.tech/blog/best-practices-for-error-handling-in-nodejs
- https://sematext.com/blog/nodejs-error-handling-best-practices/

### 6. Key Concepts to Document
- Data validation importance and benefits
- Joi validation library
- Creating and using validation schemas
- Error handling middleware
- Standardizing error responses
- HTTP status codes and their meanings
- Try-catch vs middleware error handling
- Validation in production

### 7. Self-Assessment Questions
1. Why is input validation important?
2. What is Joi and how do you use it?
3. How do you create a Joi validation schema?
4. What's the difference between Joi and Yup?
5. How do you implement a global error handler?
6. What status code should validation errors return?
7. How do you standardize error responses?
8. Can you validate query parameters with Joi?
9. What's the best way to handle async validation?
10. How should you respond to validation errors?

---

## Week 5: Database Integration - MongoDB {#week-5}

### 1. Weekly Overview
This week integrates your first persistent data store by connecting the API to MongoDB. You will implement the full CRUD flow using a database client (like Mongoose) to replace the temporary, in-memory storage.

### 2. Daily Breakdown

**Day 1: Introduction to MongoDB**
- What is MongoDB and document databases
- Setting up a local MongoDB instance
- Understanding document structure
- Database vs Collections vs Documents

**Day 2: Connecting Node.js to MongoDB**
- Installing MongoDB and Mongoose
- Connecting the application to MongoDB
- Testing the connection
- Understanding Mongoose

**Day 3: Implementing Data Models (Schemas)**
- Creating Mongoose schemas
- Defining model structure
- Data types and validation
- Rewriting API for Create and Read operations

**Day 4: Completing CRUD Operations**
- Implementing Update operations
- Implementing Delete operations
- **Start Project 5: MongoDB Integration**

**Day 5: Complete Project 5**
- Full CRUD working with MongoDB
- Test all endpoints with persistent data
- Handle MongoDB errors
- Documentation

### 3. Key Files to Create This Week
- `config/db.js` - Database connection
- `models/Task.js` - MongoDB schema and model
- Enhanced `routes/todo.js` - Database operations
- `exercises/aggregation-queries.js` - MongoDB queries

### 4. Week Completion Checklist
- [ ] MongoDB installed and running locally
- [ ] Mongoose installed and configured
- [ ] Database connection working
- [ ] Created Task model with schema
- [ ] Project 5: Full CRUD with MongoDB
- [ ] Data persists between server restarts
- [ ] Understand MongoDB document structure
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_mongodb.asp
- https://edureka.co/blog/node-js-mongodb-tutorial
- https://geeksforgeeks.org/how-to-send-email-with-nodemailer-using-gmail-account-in-node-js/
- https://prisma.io/docs/orm/more/migrating-to-prisma/migrate-from-sequelize
- https://freecodecamp.org/news/how-to-use-object-relational-mapping-in-nodejs/

### 6. Key Concepts to Document
- MongoDB fundamentals
- Mongoose and schema definition
- Connecting to MongoDB
- CRUD operations with Mongoose
- Query operations
- Error handling with databases
- Indexing and optimization
- Database best practices

### 7. Self-Assessment Questions
1. What is MongoDB and how does it differ from SQL databases?
2. What is Mongoose and why use it?
3. How do you define a MongoDB schema?
4. How do you create and save a document?
5. How do you find documents in MongoDB?
6. What's the difference between `find()` and `findById()`?
7. How do you update a document?
8. How do you delete a document?
9. How do you handle MongoDB connection errors?
10. What are indexes and why are they important?

---

## Week 6: Advanced Data Persistence - ORMs {#week-6}

### 1. Weekly Overview
You will explore Object-Relational Mapping (ORM) and its benefits for handling relational data. You will set up a new project (Blog Post manager) using a modern ORM like Prisma and define relationships between models.

### 2. Daily Breakdown

**Day 1: Why Use ORMs?**
- Benefits and drawbacks of ORMs
- Overview of relational databases
- SQL vs NoSQL vs ORMs
- Conceptual understanding of relationships

**Day 2: Comparing ORMs**
- Prisma comparison to alternatives
- Sequelize overview
- TypeORM overview
- Choosing the right ORM for your project

**Day 3: Setting Up Prisma**
- Installing Prisma
- Configuring database connection
- Creating initial schema
- Running migrations

**Day 4: Implementing ORM Models**
- Defining User and Post schemas
- Creating relationships
- Basic queries with Prisma
- **Start Project 6: Blog Post Manager**

**Day 5: Complete Project 6**
- Full relationship implementation
- User-Post relationships working
- Query related data
- Documentation

### 3. Key Files to Create This Week
- `prisma/schema.prisma` - Database schema
- `models/User.js` - User model (if not using Prisma generated)
- `models/Post.js` - Post model
- Migration files

### 4. Week Completion Checklist
- [ ] Understand ORM concepts
- [ ] Prisma installed and configured
- [ ] Database schema created
- [ ] User model defined
- [ ] Post model defined with relationships
- [ ] Project 6: User-Post relationships working
- [ ] Can query related data
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://freecodecamp.org/news/how-to-use-object-relational-mapping-in-nodejs/
- https://betterstack.com/community/guides/scaling-nodejs/prisma-nodejs-orm/
- https://leapcell.io/blog/nodejs-orms-prisma-typeorm-sequelize
- https://prisma.io/docs/orm/more/migrating-to-prisma/migrate-from-sequelize

### 6. Key Concepts to Document
- ORM purpose and benefits
- Relational vs Document databases
- Prisma fundamentals
- Schema definition
- One-to-many relationships
- Many-to-many relationships
- Database migrations
- ORM queries and operations

### 7. Self-Assessment Questions
1. What is an ORM and why use it?
2. How does Prisma work?
3. What are database migrations?
4. How do you define a one-to-many relationship?
5. How do you define a many-to-many relationship?
6. What's a schema in Prisma?
7. How do you run database migrations?
8. How do you query related data with an ORM?
9. What are the benefits of using an ORM?
10. When might you NOT want to use an ORM?

---

## Week 7: Authentication and Authorization {#week-7}

### 1. Weekly Overview
Security is paramount. This week you will secure the Blog Post Manager by implementing user authentication using JSON Web Tokens (JWT) and creating middleware to ensure routes are protected.

### 2. Daily Breakdown

**Day 1: Authentication vs. Authorization**
- Understanding token-based authentication
- JWT flow and benefits
- Basic Node.js security considerations
- Session-based vs token-based auth

**Day 2: User Registration and Login**
- Implementing registration endpoint
- Password hashing with bcrypt
- Implementing login endpoint
- Creating JWT tokens

**Day 3: JWT Generation and Verification**
- JWT structure (header, payload, signature)
- Signing tokens
- Verifying tokens
- Token expiration

**Day 4: Authentication Middleware**
- Creating auth middleware
- Protecting routes
- **Start Project 7: Securing Blog Manager**

**Day 5: Complete Project 7**
- Authorization logic (user can only edit own posts)
- Protected routes working
- Error handling for auth failures
- Documentation

### 3. Key Files to Create This Week
- `middleware/auth.js` - JWT verification middleware
- `controllers/authController.js` - Login/register logic
- `utils/hashPassword.js` - Password hashing utilities
- Protected routes in blog API

### 4. Week Completion Checklist
- [ ] Understand authentication flow
- [ ] JWT structure and generation working
- [ ] Password hashing implemented
- [ ] Login/register endpoints functional
- [ ] Authentication middleware working
- [ ] Project 7: Protected routes secured
- [ ] Authorization checks implemented
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_security.asp
- https://supertokens.com/blog/how-to-authenticate-and-authorize-users-in-a-nodejs-express-app
- https://geeksforgeeks.org/jwt-authentication-in-nodejs/
- https://simplilearn.com/tutorials/nodejs-tutorial/jwt-authentication-in-nodejs
- https://scholarhat.com/tutorial/nodejs/authentication-and-authorization-in-nodejs

### 6. Key Concepts to Document
- Authentication vs Authorization
- JWT structure and flow
- Password hashing and bcrypt
- Token generation and verification
- Protected routes
- Authorization checks
- Refresh tokens
- Security best practices

### 7. Self-Assessment Questions
1. What's the difference between authentication and authorization?
2. How does JWT work?
3. What are the three parts of a JWT?
4. Why should passwords be hashed?
5. How does bcrypt work?
6. How do you create a JWT token?
7. How do you verify a JWT token?
8. What is middleware and how is it used for auth?
9. How do you protect routes?
10. What should happen when a token expires?

---

## Week 8: External Communication and File Management {#week-8}

### 1. Weekly Overview
You will expand your application's capability to interact with the outside world. This involves integrating Nodemailer for email delivery and using Multer to handle robust file uploads (like user avatars).

### 2. Daily Breakdown

**Day 1: Setting Up Nodemailer**
- Configuring Nodemailer SMTP
- Sending basic test email
- Understanding email templates
- Gmail SMTP configuration

**Day 2: Email Integration**
- Sending welcome emails on registration
- Email confirmation workflow
- Error handling for email failures
- Testing email sending

**Day 3: File Upload Fundamentals**
- Understanding multipart/form-data
- Introduction to Multer library
- Basic file upload handling
- File type and size validation

**Day 4: Advanced Multer Implementation**
- Configuring storage destination
- File filtering and validation
- **Start Project 8: Email and Upload Features**

**Day 5: Complete Project 8**
- Welcome emails sending on registration
- Avatar upload working
- Files saved to correct location
- Error handling complete
- Documentation

### 3. Key Files to Create This Week
- `utils/emailService.js` - Nodemailer configuration
- `middleware/upload.js` - Multer setup
- Email templates folder
- Uploads folder for avatar storage

### 4. Week Completion Checklist
- [ ] Nodemailer configured
- [ ] Can send test emails
- [ ] Email sending integrated with registration
- [ ] Multer installed and configured
- [ ] File validation working
- [ ] Project 8: Avatar upload functional
- [ ] Files persisting correctly
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_email.asp
- https://loginradius.com/blog/engineering/upload-files-using-nodejs-multer/
- https://betterstack.com/community/guides/scaling-nodejs/nodejs-multer-file-uploads/
- https://geeksforgeeks.org/upload-files-to-local-public-folder-in-nodejs-using-multer/
- https://dev.to/johongirr/how-to-send-emails-in-nodejs-with-nodemailer-a-2025-comprehensive-guide-with-practical-examples-c5a

### 6. Key Concepts to Document
- Nodemailer configuration
- SMTP servers and email protocols
- Email templates
- Multer library
- File upload handling
- Multipart form data
- File validation
- Error handling for external services

### 7. Self-Assessment Questions
1. How does Nodemailer work?
2. How do you configure SMTP settings?
3. How do you send an email with Nodemailer?
4. What is multipart/form-data?
5. What is Multer and how does it work?
6. How do you validate uploaded files?
7. How do you limit file size with Multer?
8. How do you configure file storage destination?
9. What should you do if email sending fails?
10. How do you test file uploads?

---

## Week 9: Performance and Scaling {#week-9}

### 1. Weekly Overview
This week focuses on optimization. You will learn scaling strategies by implementing a Redis caching layer for faster data retrieval and configuring horizontal scaling (clustering) using the PM2 process manager.

### 2. Daily Breakdown

**Day 1: Performance Optimization & Streams**
- Identifying performance issues
- Optimization techniques
- Working with Node.js Streams
- Benchmarking performance

**Day 2: Introduction to Redis**
- What is Redis and why cache?
- Caching strategies
- Setting up Redis locally
- Connecting Node.js to Redis

**Day 3: Implementing Redis Caching**
- Caching frequently accessed data
- Cache invalidation strategies
- **Start Project 9: Caching Implementation**
- Testing performance improvements

**Day 4: Node.js Clustering**
- Understanding clustering benefits
- Process managers and PM2
- Setting up PM2
- Clustering configuration

**Day 5: Complete Project 9**
- Redis caching working
- PM2 clustering active
- Performance measured and documented
- Full documentation

### 3. Key Files to Create This Week
- `utils/redisClient.js` - Redis connection
- `middleware/cache.js` - Caching middleware
- `pm2.config.js` - PM2 clustering setup
- Performance comparison documentation

### 4. Week Completion Checklist
- [ ] Redis installed and running locally
- [ ] Redis client configured in Node.js
- [ ] Caching middleware implemented
- [ ] Cached endpoints significantly faster
- [ ] PM2 installed and configured
- [ ] Project 9: Multiple processes running
- [ ] Performance improvements measured
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_streams.asp
- https://betterstack.com/community/guides/scaling-nodejs/nodejs-caching-redis/
- https://digitalocean.com/community/tutorials/how-to-implement-caching-in-node-js-using-redis
- https://blogs.halodoc.io/enhancing-performance-with-node-js-clustering-using-pm2/
- https://raygun.com/blog/nodejs-performance/

### 6. Key Concepts to Document
- Performance bottlenecks
- Caching strategies
- Redis basics
- Cache invalidation
- TTL (Time To Live)
- Node.js Streams
- Clustering benefits
- PM2 process manager
- Load balancing

### 7. Self-Assessment Questions
1. What are common performance bottlenecks in Node.js?
2. What is Redis and how does it help?
3. How do you implement caching?
4. What's cache invalidation?
5. When should you NOT cache data?
6. What are Streams and when do you use them?
7. How does Node.js clustering work?
8. What is PM2 and what does it do?
9. How do you measure performance improvements?
10. What's the relationship between caching and scaling?

---

## Week 10: Testing and Quality Assurance {#week-10}

### 1. Weekly Overview
This week ensures your code is reliable by focusing entirely on quality assurance. You will set up a testing framework (e.g., Mocha or Jest) and write both unit tests and integration tests for key application logic and API endpoints.

### 2. Daily Breakdown

**Day 1: Testing Overview**
- Testing types: unit, integration, end-to-end
- Jest vs. Mocha comparison
- Why testing matters
- Testing in production code

**Day 2: Setting Up Test Framework**
- Installing Jest or Mocha
- Writing basic test structure
- Running tests
- Test organization

**Day 3: Unit Testing**
- Testing business logic functions
- Testing utility functions
- Assertions and matchers
- Testing async functions

**Day 4: Integration Testing**
- Testing API endpoints
- Mocking database calls
- Testing middleware
- **Start Project 10: Testing Suite**

**Day 5: Complete Project 10**
- Unit tests for critical functions
- Integration tests for endpoints
- Authentication middleware tests
- Documentation

### 3. Key Files to Create This Week
- `test/auth.test.js` - Auth logic tests
- `test/middleware.test.js` - Middleware tests
- `test/api.test.js` - API endpoint tests
- Jest/Mocha configuration files

### 4. Week Completion Checklist
- [ ] Testing framework installed (Jest or Mocha)
- [ ] Can write unit tests
- [ ] Can write integration tests
- [ ] Understanding of assertions
- [ ] Project 10: Critical functions tested
- [ ] Test suite running successfully
- [ ] Coverage metrics available
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://browserstack.com/guide/jest-vs-mocha
- https://blog.appsignal.com/2025/04/22/how-to-write-unit-tests-in-nodejs-using-mocha.html
- https://brightsec.com/blog/node-js-testing/
- https://hicronsoftware.com/nodejs-testing-guide/

### 6. Key Concepts to Document
- Unit testing basics
- Integration testing
- Test structure and naming
- Jest vs Mocha features
- Assertions and expectations
- Mocking and stubbing
- Test coverage
- Testing best practices

### 7. Self-Assessment Questions
1. What are the three types of testing?
2. What's the difference between Jest and Mocha?
3. How do you write a unit test?
4. How do you write an integration test?
5. What are assertions?
6. What's the difference between mocking and stubbing?
7. How do you test async functions?
8. What is test coverage?
9. How do you run a test suite?
10. When should you write tests (TDD vs traditional)?

---

## Week 11: Advanced Architectures {#week-11}

### 1. Weekly Overview
This week explores professional application design beyond traditional REST. You will learn about microservices and GraphQL, and implement a real-time feature in your application using Socket.IO.

### 2. Daily Breakdown

**Day 1: Microservices Architecture**
- Introduction to microservices
- Service decomposition
- Communication patterns
- Benefits and challenges

**Day 2: Introduction to GraphQL**
- GraphQL vs REST comparison
- Query and mutation basics
- Setting up GraphQL endpoint
- Testing GraphQL

**Day 3: Real-time Communication with Socket.IO**
- What is Socket.IO and why use it?
- Setting up Socket.IO with Express
- Emitting and listening to events
- Broadcasting messages

**Day 4: Implementing Real-time Features**
- Creating notification system
- **Start Project 11: Advanced Architecture**

**Day 5: Complete Project 11**
- Microservice concept implemented
- GraphQL endpoint functional
- Socket.IO notifications working
- Optional: TypeScript exploration
- Documentation

### 3. Key Files to Create This Week
- `graphql/schema.js` - GraphQL schema
- `socket.js` - Socket.IO setup
- Microservice stub (conceptual)
- Real-time notification system

### 4. Week Completion Checklist
- [ ] Understand microservices concepts
- [ ] GraphQL basics understood
- [ ] GraphQL endpoint created
- [ ] Socket.IO installed and configured
- [ ] Real-time notifications working
- [ ] Project 11: Advanced features implemented
- [ ] Can compare REST, GraphQL, and real-time patterns
- [ ] Self-assessment passed

### 5. Resources from Your Sources
- https://w3schools.com/nodejs/nodejs_microservices.asp
- https://w3schools.com/nodejs/nodejs_socket_io.asp
- https://w3schools.com/nodejs/nodejs_typescript.asp
- https://digitalocean.com/community/tutorials/how-to-set-up-a-graphql-api-server-in-node-js
- https://dev.to/johongirr/websockets-and-socket-io-real-time-communication-in-node-js-applications-3mh1

### 6. Key Concepts to Document
- Microservices architecture
- Service decomposition
- GraphQL fundamentals
- GraphQL vs REST
- Socket.IO basics
- Real-time communication
- Event-driven architecture
- TypeScript basics (optional)

### 7. Self-Assessment Questions
1. What are microservices?
2. How do microservices communicate?
3. What's the difference between monolithic and microservices?
4. What is GraphQL?
5. How does GraphQL differ from REST?
6. What are queries in GraphQL?
7. What are mutations in GraphQL?
8. How does Socket.IO work?
9. What's the difference between HTTP polling and WebSockets?
10. When would you use each architecture pattern?

---

## Week 12: Deployment, Monitoring, and Best Practices (Capstone) {#week-12}

### 1. Weekly Overview
The final week is dedicated to making the entire application enterprise-ready. You will implement API versioning, integrate production logging with Pino, containerize the app using Docker, and prepare for deployment to Kubernetes.

### 2. Daily Breakdown

**Day 1: API Versioning**
- Best practices for API versioning
- URL-based versioning
- Header-based versioning
- Implementing versioning in Express

**Day 2: Production Logging**
- Understanding structured logging
- Setting up Pino logger
- Configuring log levels
- Log transports and destinations

**Day 3: Containerization with Docker**
- Docker concepts and benefits
- Creating Dockerfile
- Building Docker images
- Running containers

**Day 4: Kubernetes Deployment**
- Kubernetes basics
- Creating deployment configuration
- Deploying to local Kubernetes
- Managing container orchestration

**Day 5: Final Review & Capstone**
- Final review of enterprise best practices
- Security checklist
- Documentation and code organization
- Project completion and reflection

### 3. Key Files to Create This Week
- `Dockerfile` - Container configuration
- `deployment.yaml` - Kubernetes deployment
- `logger.js` - Pino logging setup
- `.dockerignore` and other config files
- Updated API with v1 versioning

### 4. Week Completion Checklist
- [ ] API versioning implemented (v1)
- [ ] Pino logging integrated
- [ ] Production logs configured
- [ ] Dockerfile created and tested
- [ ] Docker image builds successfully
- [ ] Kubernetes deployment files created
- [ ] Application containerized and deployable
- [ ] Capstone project complete
- [ ] Final documentation complete

### 5. Resources from Your Sources
- https://github.com/goldbergyoni/nodebestpractices
- https://betterstack.com/community/guides/logging/pino-nodejs-complete-guide/
- https://geeksforgeeks.org/deploying-a-nodejs-application-in-kubernetes/
- https://codemzy.com/blog/nodejs-api-versioning
- https://semaphore.io/blog/nodejs-security

### 6. Key Concepts to Document
- API versioning strategies
- Structured logging with Pino
- Containerization concepts
- Docker and Dockerfile
- Kubernetes basics
- Deployment best practices
- Enterprise security
- Production readiness checklist

### 7. Self-Assessment Questions
1. What are strategies for API versioning?
2. Why version your API?
3. What is structured logging?
4. Why use Pino over console.log?
5. What is Docker and why use it?
6. What's a Docker image vs container?
7. What is Kubernetes?
8. How do you deploy to Kubernetes?
9. What should be in your Dockerfile?
10. What's the difference between DEV, STAGING, and PRODUCTION environments?

---

## Learning Strategies

### Daily Study Approach
- **30 min:** Watch/read tutorial or documentation
- **30 min:** Code along with examples
- **1 hour:** Do exercises and practice
- **1-2 hours:** Work on weekly project
- **30 min:** Document learnings and review

### Weekly Review
- Monday: Set week objectives
- Daily: Track progress
- Friday: Complete weekly project
- Sunday: Reflect and prepare for next week

### Project-Based Learning
Each project builds on previous knowledge:
1. Basic HTTP Server
2. File Reader Refactoring
3. In-Memory To-Do API
4. Validation & Error Handling
5. MongoDB Integration
6. ORM & Relationships
7. Authentication & Security
8. Email & File Upload
9. Caching & Scaling
10. Testing Suite
11. Advanced Architectures
12. Production-Ready Application

### Success Metrics
- Complete all 12 modules
- Build 12 progressively complex projects
- Write comprehensive tests
- Deploy to container
- Master async patterns
- Implement production-level security
- Achieve 80% test coverage
- Document all learnings

---

**Ready to Begin Your Node.js Journey! 🚀**

Start with Week 1 and follow the daily breakdown. Use NotebookLM to generate content for each week. Stay consistent, and you'll reach professional-level Node.js development in 12 weeks.
