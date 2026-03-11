What is Node.js? 
Ans)  Node.js is a JavaScript runtime environment that allows you to run JavaScript outside the web browser, mainly on a server.

Originally, JavaScript could only run inside browsers like Google Chrome, Mozilla Firefox, or Microsoft Edge to make websites interactive.
Node.js changed that by allowing JavaScript to run on the backend (server side).

Node.js is built on the V8 JavaScript Engine, which is the same engine that runs JavaScript inside Chrome.
Simple Definition

👉 Node.js = JavaScript + Server

It lets developers build:
Web servers
APIs
Real-time applications
Backend systems
using JavaScript only.
Why Node.js Was Created

Before Node.js, developers used different languages for backend:
PHP
Java
Python
Ruby
With Node.js, developers can use JavaScript for both frontend and backend, making development faster and simpler.

How Node.js Works (Simple Idea)
Traditional servers create a new thread for each request.
Node.js uses an event-driven, non-blocking architecture.
This means:
It handles many requests at the same time
Without creating many threads
Which makes it fast and scalable
Example flow:
Client Request → Node.js Server → Process → Send Response


Example Node.js Code
A simple server:

const http = require('http');
const server = http.createServer((req, res) => {
  res.write("Hello World");
  res.end();
});
server.listen(3000);

When you run it:
node app.js

Open browser:
http://localhost:3000

Output:
Hello World

