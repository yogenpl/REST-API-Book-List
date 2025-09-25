# REST-API-Book-List
A simple REST API to manage a list of books using Node.js and Express. This project stores books in memory (no database required) and supports CRUD operations.

Features:
GET /books – Retrieve all books
POST /books – Add a new book
PUT /books/:id – Update a book by ID
DELETE /books/:id – Delete a book by ID

Prerequisites
Node.js installed (Download Node.js LTS)
PowerShell or Terminal

Write the "server.js" code in Visual Studio Code,.
and save it inside a folder named "book-api"

1. **Check if Node.js is Installed**
   Open your terminal (Powershell) and run:
     node -v
     npm -v
   If you see versions, Node.js installed.
   If you see "not recognized", it's missing or not in PATH
   
2. **Install Node.js**
   Go to the official site and download the Node.js.
   Run the installer:
     Check "Add to PATH" during installation.

3. **Verify Installation**
   After install, close and reopen PowerShell, then run:
     node -v
     npm -v
   Now you should see version numbers.

4. **Initialize your Project**
   mkdir book-api
   cd book-api
   npm init -y

5. **Run your API**
   From inside the "book-api" folder run:
     npm install express

6. **Start the server**
   In the project fplder run one of:
     node server.js
   After successful running you will recieve the message:
     "Server is running at http;//localhost:3000"

7.**Open the Terminal in which you installed express**
  To test endpoints with Postman
  GET: to get all the details if the book list
    Invoke-RestMethod -Uri "http://localhost:3000/books" -Method GET
  POST: to add a new book in the list
    Invoke-RestMethod -Uri "http://localhost:3000/books" -Method POST -Headers @{ "Content-type"="application/json" } -Body '{"title":"Harry Potter","author":"J.K. Rowling"}'
  PUT: to update a book by ID
    Invoke-RestMethod -Uri "http://localhost:3000/books/1" -Method PUT -Headers @{ "Content-Type"="application/json" } -Body '{"title":"Animal Farm","author":"George Orwell"}'
  DELETE: to delete a book by ID
    Invoke-RestMethod -Uri "http://localhost:3000/books/2" -Method Delete
  
   
   
