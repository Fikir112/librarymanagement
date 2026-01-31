# Library Management System
A Java project demonstrating OOP principles such as inheritance, abstraction, interfaces, method overloading, and enums. This system manages users and books, allowing borrowing and returning while tracking availability.

## Features
-- Manage users with roles (Student, Teacher, Librarian)
- Add and track books with categories
- Borrow and return functionality with availability updates
- Graphical User Interface (GUI) for login, librarian, and student workflows
- Clean OOP structure for reusability and extension
## Project Structure

### Core Classes
-- **Book.java**
- Attributes: `id`, `title`, `author`, `category`, `totalCopies`, `availableCopies`, `available` 
- Methods: constructor, getters/setters, `toString()`

- **Library.java** 
- Attributes: `books`, `users`, `DATA_FILE` 
- Methods: `addBook()`, `deleteBook()`, `updateBook()`, `searchBook()`, `searchBooksByTitle()`, `searchBooksByAuthor()`, `searchBooksByCategory()`, `getAllBooks()`, `borrowBook()`, `returnBook()`, `authenticateUser()`, `addUser()`, `getAllUsers()`

### GUI Classes
- **LoginFrame.java**
  - Provides librarian interface for managing books 
  - Methods: `addBookToTable()`, `loadBooks()`, `searchBooks()`, `logout()`
- **StudentFrame.java** 
 - Provides student interface for borrowing/returning books 
 - Methods: `loadAvailableBooks()`, `loadBorrowedBooks()`, `searchBooks()`, `logout()`

- **Main.java** -
 - Entry point of the application (`main()` method)

## UML Overview 
The UML class diagram shows: -
- `User` ↔ `Book` (association: borrow/return) 
- `Library` ◇ `Book` and `User` (aggregation: library manages collections) 
- `LoginFrame`, `LibrarianFrame`, `StudentFrame` → depend on `Library` 
- `Main` → launches the application

## Contributors
| Name                 | ID          | 
-----------------------|-------------|
| Fenet Bekele         | ugr/2989/17 | 
| Fikirte Endeshaw     | ugr/7495/17 |
| Gelila Abi           | ugr/5457/17 |
| Feriha Ahmed         | ugr/6917/17 |
| Freweyni Gebremedhin | ugr/5375/17 |