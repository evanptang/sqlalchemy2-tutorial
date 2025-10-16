# SQLAlchemy 2 Tutorial

A comprehensive hands-on tutorial for learning SQLAlchemy 2.0, covering everything from basic database connections to advanced ORM features, migrations, and web framework integrations.

## Attribution

This tutorial is adapted from the code examples in [SQLAlchemy 2 In Practice](https://amzn.to/3S0diwc) by **Miguel Grinberg**. The original source code can be found at [github.com/miguelgrinberg/retrofun](https://github.com/miguelgrinberg/retrofun).

This repository has been restructured and enhanced for presentation and teaching purposes, with updated dependencies for Python 3.13+ and PostgreSQL focus.

## Overview

This tutorial is organized into parts that progressively introduce SQLAlchemy 2.0 concepts using a practical example: a vintage computer products database.

### What You'll Learn

- **Part 1**: Database connections and configuration with PostgreSQL
- **Part 2**: Basic models and ORM fundamentals
- **Part 3**: Advanced relationships and queries
- **Part 4**: Database migrations with Alembic
- **Part 5**: Complex data models (customers, orders, reviews)
- **Part 6**: Multi-language support and blog integration
- **Part 7**: Advanced migration patterns
- **Part 8**: Web framework integrations (Flask and FastAPI)

## Setup

### Prerequisites
- Python 3.13 or higher
- pip
- PostgreSQL (via Docker or local installation)
- Docker and Docker Compose (recommended for database)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd sqlalchemy2-tutorial
   ```

2. **Create a virtual environment**:
   ```bash
   python3 -m venv venv
   ```

3. **Activate the virtual environment**:
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```

4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Start PostgreSQL database** (using Docker):
   ```bash
   cd chapter1/docker/postgresql
   docker-compose up -d
   ```

6. **Set up environment variables**:
   
   Each chapter directory needs a `.env` file. Example for chapter 1:
   ```bash
   cd chapter1
   # .env file should contain:
   DATABASE_URL=postgresql://postgres:changethis!@localhost:5432/postgres
   ```

7. **Deactivate the virtual environment** (when you're done):
   ```bash
   deactivate
   ```

## Database Setup

### Using Docker (Recommended)

The project includes Docker Compose configuration for PostgreSQL:

```bash
cd chapter1/docker/postgresql
docker-compose up -d
```

This starts:
- PostgreSQL database on port 5432
- pgAdmin web interface on port 8080 (http://localhost:8080)
  - Email: admin@example.com
  - Password: changethis!

### Stopping the Database

```bash
cd chapter1/docker/postgresql
docker-compose down
```

## Running Examples

Each chapter contains runnable examples:

```bash
# Chapter 2: Import products
cd chapter2
python import_products.py

# Chapter 4: Run Alembic migrations
cd chapter4
alembic upgrade head
python import_products.py
```

## Dependencies

- **SQLAlchemy 2.0.36** - Modern SQL toolkit and ORM
- **Alembic 1.14.0** - Database migration tool
- **psycopg2-binary 2.9.10** - PostgreSQL adapter
- **python-dotenv 1.0.1** - Environment variable management
- **aiosqlite 0.20.0** - Async SQLite support
- Additional supporting packages (see `requirements.txt`)

## Project Structure

```
sqlalchemy2-tutorial/
├── chapter1/          # Basic database connections
├── chapter2/          # Simple ORM models
├── chapter3/          # Relationships and queries
├── chapter4/          # Alembic migrations
├── chapter5/          # Complex models (orders, reviews)
├── chapter6/          # Multi-language and blog features
├── chapter7/          # Advanced migration patterns
├── chapter8/          # Web framework integrations
│   ├── flask-alchemical/
│   └── fastapi-alchemical/
├── requirements.txt   # Python dependencies
└── README.md
```

## Contributing

Feel free to fork this repository and adapt it for your own learning or presentations!
