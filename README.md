# FastAPI Library Management

A simple **Library Management API** built with **FastAPI**, **SQLAlchemy**, and **SQLite**. This API enables CRUD operations for managing books in a library system, including issuing and returning books, and tracking their status (`Available` or `Issued`).

## Features
- **Create**: Add new books to the library.
- **Read**: Retrieve all books in the system.
- **Update**: Issue or return books and update their status.
- **Delete**: Remove books from the library.
- **Track Book Status**: Books have a status of either `Available` or `Issued`.

## Technologies Used
- **FastAPI**: A fast and modern web framework for building APIs.
- **SQLAlchemy**: ORM for interacting with databases.
- **SQLite**: A lightweight relational database used for storage.
- **Pydantic**: Data validation and serialization.

## Setup Instructions

1. Clone the repository:

    git clone https://github.com/priyamurugesancoder/fastapi-library-management.git
    

2. Navigate into the project directory:
    
    cd fastapi-library-management
   

3. Create a virtual environment (optional but recommended):
    
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    

4. Install the dependencies:
    
    pip install -r requirements.txt
    

5. Run the FastAPI application:
    
    uvicorn main:app --reload
   

6. Access the API in your browser:
   - Open `http://127.0.0.1:8000` to interact with the API.
   - View the interactive API documentation at `http://127.0.0.1:8000/docs`.

## API Endpoints
- **GET `/books/`**: Retrieve all books from the library.
- **POST `/books/`**: Add a new book to the library.
- **PUT `/books/{book_id}/issue`**: Issue a book (mark as "Issued").
- **PUT `/books/{book_id}/return`**: Return a book (mark as "Available").
- **DELETE `/books/{book_id}`**: Delete a book from the library.

