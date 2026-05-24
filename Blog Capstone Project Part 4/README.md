# Day 69 - Blog Capstone Project Part 4 (Adding Users)

## Overview

This project is part of my #100DaysOfCode challenge.

The goal of this project was to learn:
- User authentication integration with a blog
- Database relationships (One-to-Many)
- Flask-Login usage in real applications
- Secure password storage
- Linking users to content

## Project Description

This is an upgraded blog system where users can:

- Register and log in
- Create blog posts
- Each post is linked to a specific user
- View authors of each post

This introduces relational database concepts:
- One User → Many Posts

## Technologies Used

- Python
- Flask
- Flask-Login
- SQLite
- SQLAlchemy
- Werkzeug Security

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/day69-blog-capstone-part4.git

Go to project folder:

cd day69-blog-capstone-part4

Install dependencies:

pip install -r requirements.txt
Run the Project
python main.py

Open:

http://127.0.0.1:5000
Features
User registration/login system
Password hashing
User-post relationships
Dynamic blog rendering
Protected post creation
What I Learned
How to connect users to database content
Relationship modeling in SQLAlchemy
Real-world authentication integration
Flask-Login workflow
Building scalable blog architecture
Future Improvements
Edit/delete posts
User profiles
Comments system
Admin panel
Post likes system
Pagination
Author

Created as part of the #100DaysOfCode challenge.