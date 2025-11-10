🚀 Week 1: Node.js Introduction and Setup
Module Focus: Node.js Introduction and Setup Prerequisite: Basic JavaScript knowledge
1. Weekly Overview
This week is dedicated to establishing your foundational understanding of the Node.js environment. You will learn what Node.js is, how it processes network requests, and successfully set up your development environment. By the end of the week, you will have built your first Basic HTTP Server.
2. Daily Breakdown (5 Learning Days)
Day
Topic Focus
Key Learning Objectives
Source Reference
Day 1
Introduction & Installation
Understand what Node.js is and its history. Install Node.js and npm/yarn. Learn to run simple JS files directly using the node command.
Day 2
HTTP Fundamentals
Grasp the fundamental structure of an HTTP transaction. Understand the purpose of the Request and Response objects in a server environment.
Day 3
The http Module
Learn to utilize Node's built-in http module (implied from introduction materials). Practice importing and exporting simple custom modules.
Day 4
Project Kickoff
Implement the basic server structure: listening on a specific port and handling a basic incoming request. Start Project 1 (Basic HTTP Server).
Day 5
Review & Documentation
Complete Project 1. Review core concepts (setup, HTTP cycle). Ensure the server responds correctly. Document the setup and core findings in your notes.
3. Starter Exercises and Code Templates
Complete these exercises before starting Project 1 to solidify your grasp of the basic environment and modules.
Exercise 1: Running External JavaScript
Objective: Verify Node.js installation and ability to run non-browser JavaScript.
Code Template (hello.js):
// Check Node.js ability to access the environment and modules
const os = require('os');
const userInfo = os.userInfo().username;

console.log(`Hello, Node.js!`);
console.log(`Running on machine: ${os.hostname()}`);
console.log(`User: ${userInfo}`);
Task: Run this file from your terminal using node hello.js.
Exercise 2: Basic Module Export/Import
Objective: Understand how Node.js uses modules (CommonJS syntax).
Code Template (mathUtils.js):
// mathUtils.js
const add = (a, b) => a + b;
const PI = 3.14159;

// Export the functions and values needed elsewhere
module.exports = {
    add,
    PI
};
Code Template (index.js):
// index.js
const { add, PI } = require('./mathUtils');

const result = add(5, 10);

console.log(`5 + 10 = ${result}`);
console.log(`PI is approximately ${PI}`);
Task: Run index.js. Ensure you see the correct output using the imported values.
Exercise 3: File System Synchronous Read
Objective: Use a built-in Node.js module (fs) to perform basic I/O (I/O management is a key differentiator of Node.js).
Code Template (readFile.js):
const fs = require('fs');

try {
    // Synchronously read this file itself
    const data = fs.readFileSync('readFile.js', 'utf8');
    console.log('File read successfully. First 50 characters:');
    console.log(data.substring(0, 50));
} catch (err) {
    console.error('Error reading file:', err);
}
Task: Run readFile.js. Observe the file content printed to the console.
4. Project 1: Basic HTTP Server Requirements
Project Name: Basic HTTP Server
Objective: Build a server using the core http module that listens for connections and sends a simple response.
Requirements:
1. File Setup: Create a file named server.js.
2. Module Use: Use Node's built-in http module (implied from introduction materials).
3. Port Configuration: The server must listen on port 3000 (or a similar unused port).
4. Request Handling: Implement the server function to handle incoming requests (req) and responses (res).
5. Response:
    ◦ Set the HTTP status code to 200 (OK).
    ◦ Set the Content-Type header to text/plain.
    ◦ Send the message: "Node.js is running and responding on port 3000!".
6. Confirmation: Log a message to the console once the server is successfully listening (e.g., Server running at http://localhost:3000/).
5. Week Completion Checklist
Check off these items to confirm mastery of Module 1:
• [ ] Node.js successfully installed and executable via terminal.
• [ ] Clear understanding of the difference between browser and server-side JavaScript execution.
• [ ] Concepts mastered (Node.js setup, HTTP transaction anatomy).
• [ ] All starter exercises completed.
• [ ] Project milestone reached (Basic HTTP server running and responding correctly).
• [ ] Self-assessment quiz passed with 80% or higher.
6. Self-Assessment Quiz (10 Questions)
Test your knowledge of the core concepts covered this week.
1. What is the primary role of Node.js?
2. Node.js is built on which JavaScript engine?
3. Why is Node.js often described as "non-blocking"?
4. If you want to run a simple script named test.js, what command do you use in the terminal?
5. What purpose does the require function serve in a Node.js file (in the CommonJS module system)?
6. In an HTTP transaction, what two main objects are passed to the server handler function?
7. Which built-in Node.js module is used to create a fundamental HTTP server?
8. If a client attempts to access a resource that requires information to be sent to the server (like form data), where is that information contained in the HTTP transaction?
9. In Node.js, what must happen after writing all response data to signal the end of the response back to the client?
10. What is an HTTP Status Code (in general terms)?