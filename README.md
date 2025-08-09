# Book CRUD API

A RESTful API for managing books built with Spring Boot and Java 21.

## Prerequisites

- Java 21 or higher
- Git

## Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/java-crud-api-project.git
cd java-crud-api-project
```

### 2. Install Java 21 (if not installed)
```bash
# Using SDKMAN (recommended)
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 21.0.1-oracle
```

### 3. Run the Application
```bash
./gradlew bootRun
```

The API will start on `http://localhost:8080`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/books` | Get all books |
| GET | `/api/books/{id}` | Get book by ID |
| POST | `/api/books` | Create new book |
| PUT | `/api/books/{id}` | Update existing book |
| DELETE | `/api/books/{id}` | Delete book |

## Usage Examples

### Create a Book
```bash
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"1984","author":"George Orwell","isbn":"978-0451524935","pages":328}'
```

### Get All Books
```bash
curl http://localhost:8080/api/books
```

### Get Book by ID
```bash
curl http://localhost:8080/api/books/1
```

### Update a Book
```bash
curl -X PUT http://localhost:8080/api/books/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Animal Farm","author":"George Orwell","isbn":"978-0451526342","pages":112}'
```

### Delete a Book
```bash
curl -X DELETE http://localhost:8080/api/books/1
```

## Database

- Uses H2 in-memory database
- Access H2 console: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: `password`

## Technologies Used

- Spring Boot 3.2.5
- Spring Data JPA
- H2 Database
- Lombok
- Java 21