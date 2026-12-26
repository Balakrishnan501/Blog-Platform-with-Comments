Blog Platform with Comments

Project Overview

The Blog Platform with Comments is a full-stack web application developed as part of the Thiranex Internship – Task 4.

It allows users to register, log in, create blog posts, edit and delete their own posts, and interact with other users through comments.

Key Features

- User Registration and Login
- User Authentication
- Create, Edit, and Delete Blog Posts
- View Published Blog Posts
- Add and Delete Comments
- RESTful API Integration
- Database Integration
- Responsive Web Design

Technologies Used

- Frontend: HTML5, CSS3
- Backend: Python Flask
- Database: SQLite
- Authentication: Password Hashing and Session Management
- Tools: Google Colab, GitHub

Project Structure

Blog_Platform_with_Comments/
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── auth.html
│   ├── post_form.html
│   └── detail.html
└── static/
    └── style.css

How to Run

1. Install the required packages:

"pip install -r requirements.txt"

2. Start the application:

"python app.py"

3. Open the browser:

"http://127.0.0.1:5000"

4. Register and log in.
5. Create blog posts and add comments.

API Endpoints

- GET /api/posts – View all posts
- POST /api/posts – Create a post
- GET /api/posts/{id} – View a specific post
- PUT /api/posts/{id} – Update a post
- DELETE /api/posts/{id} – Delete a post
- GET /api/posts/{id}/comments – View comments
- POST /api/posts/{id}/comments – Add a comment

Expected Outcome

A functional blogging platform demonstrating full-stack development, authentication, content management, REST API integration, database operations, and user interaction.

Conclusion

This project provides practical experience in developing a full-stack web application with user authentication, blog management, and interactive commenting features.

Author

[Student Name]

Thiranex Internship

Task 4 – Blog Platform with Comments
