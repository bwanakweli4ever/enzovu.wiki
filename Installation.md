# Installation Guide

This guide will help you install and set up Enzovu for development and production use.

## Prerequisites

### System Requirements

- **Go 1.21 or higher** - [[Download Go](https://golang.org/dl/)](https://golang.org/dl/)
- **Git** - For cloning the repository
- **Database** (optional) - MySQL 8.0+, PostgreSQL 12+, or SQLite 3.x

### Verify Installation

```bash
# Check Go version
go version
# Should output: go version go1.21.x

# Check Git
git --version
# Should output: git version 2.x.x
```

---

## Installation Methods

### Method 1: Clone Repository (Recommended)

```bash
# Clone the Enzovu framework
git clone https://github.com/yourusername/enzovu.git
cd enzovu

# Initialize Go module
go mod init your-project-name

# Install dependencies
go mod tidy

# Copy environment configuration
cp .env.example .env

# Start development server
go run main.go
```

### Method 2: Download Release

```bash
# Download latest release
wget https://github.com/yourusername/enzovu/archive/v1.0.0.tar.gz
tar -xzf v1.0.0.tar.gz
cd enzovu-1.0.0

# Follow same steps as above
go mod init your-project-name
go mod tidy
cp .env.example .env
```

### Method 3: Use as Template

1. Go to [[Enzovu Repository](https://github.com/yourusername/enzovu)](https://github.com/yourusername/enzovu)
2. Click **"Use this template"**
3. Create your new repository
4. Clone your new repository
5. Follow setup steps

---

## Environment Setup

### Create .env File

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```env
# Application Configuration
APP_NAME="My Enzovu App"
APP_ENV=development
APP_PORT=8000
APP_DEBUG=true

# Database Configuration
DB_DRIVER=mysql
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_DATABASE=enzovu_db
DB_CHARSET=utf8mb4

# Session Configuration
SESSION_DRIVER=file
SESSION_LIFETIME=120

# Cache Configuration
CACHE_DRIVER=file
```

### Database Setup

#### MySQL
```bash
# Create database
mysql -u root -p
CREATE DATABASE enzovu_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

#### PostgreSQL
```bash
# Create database
psql -U postgres
CREATE DATABASE enzovu_db;
\q
```

#### SQLite
```bash
# No setup needed - database file will be created automatically
# Just set in .env:
DB_DRIVER=sqlite3
DB_DATABASE=database.db
```

---

## Dependencies Installation

### Required Dependencies

```bash
# Core framework (already included)
go get github.com/spf13/cobra

# Database drivers (choose what you need)
go get github.com/go-sql-driver/mysql      # MySQL
go get github.com/lib/pq                   # PostgreSQL  
go get github.com/mattn/go-sqlite3         # SQLite

# Update go.mod
go mod tidy
```

### Optional Dependencies

```bash
# Redis for caching
go get github.com/go-redis/redis/v8

# JWT for authentication
go get github.com/golang-jwt/jwt/v4

# Validation
go get github.com/go-playground/validator/v10

# Testing
go get github.com/stretchr/testify
```

---

## Verification

### Test Installation

```bash
# Start the development server
go run main.go
```

You should see:
```
🐘 Welcome to Enzovu Framework!
📅 2025-01-15 10:30:45

🔧 Initializing Enzovu Framework...
✅ Enzovu Framework initialized successfully
🔥 Hot reload enabled - edit any .go file to see changes!
🚀 Enzovu server starting on http://localhost:8000
📊 Environment: development
🎯 Press Ctrl+C to shutdown
```

### Test Endpoints

```bash
# Test home page
curl http://localhost:8000
# Should return: Welcome page HTML

# Test health check
curl http://localhost:8000/api/health
# Should return: {"status":"ok","framework":"enzovu","timestamp":"..."}

# Test about endpoint
curl http://localhost:8000/about
# Should return: JSON with framework information
```

### Test CLI Tool

```bash
# Test go-craft CLI
go run cmd/go-craft.go --help
# Should show CLI help text

# Create a test model
go run cmd/go-craft.go create model TestModel
# Should create: app/Models/testmodel.go
```

---

## IDE Setup

### VS Code

Install recommended extensions:

```json
{
  "recommendations": [
    "golang.go",
    "ms-vscode.vscode-json",
    "bradlc.vscode-tailwindcss",
    "esbenp.prettier-vscode"
  ]
}
```

Create `.vscode/settings.json`:
```json
{
  "go.formatTool": "goimports",
  "go.lintTool": "golangci-lint",
  "go.testFlags": ["-v"],
  "files.associations": {
    "*.env*": "plaintext"
  }
}
```

### GoLand/IntelliJ

1. Open project folder
2. Go to **File → Settings → Go → Go Modules**
3. Enable **"Enable Go modules integration"**
4. Set **Module root** to your project directory

---

## Docker Setup (Optional)

### Development with Docker

Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
      - APP_ENV=development
    depends_on:
      - mysql

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: enzovu_db
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

Create `Dockerfile`:
```dockerfile
FROM golang:1.21-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o enzovu main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/enzovu .
COPY --from=builder /app/public ./public
COPY --from=builder /app/.env.example ./.env

CMD ["./enzovu"]
```

Run with Docker:
```bash
docker-compose up --build
```

---

## Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Kill process using port 8000
sudo lsof -t -i:8000 | xargs kill -9

# Or use different port
APP_PORT=8080 go run main.go
```

#### Go Module Issues
```bash
# Clean module cache
go clean -modcache

# Reinitialize modules
rm go.mod go.sum
go mod init your-project-name
go mod tidy
```

#### Database Connection Issues
```bash
# Test database connection
mysql -h localhost -u root -p enzovu_db  # MySQL
psql -h localhost -U postgres enzovu_db  # PostgreSQL

# Check .env configuration
cat .env | grep DB_
```

#### Permission Issues (Linux/macOS)
```bash
# Fix file permissions
chmod +x cmd/go-craft.go
chmod 755 public/

# Fix ownership
sudo chown -R $USER:$USER .
```

### Getting Help

If you encounter issues:

1. **Check the logs** - Look for error messages in console output
2. **Verify prerequisites** - Ensure Go, Git, and database are properly installed
3. **Check .env file** - Verify all configuration values are correct
4. **Search issues** - Look for similar issues on [[GitHub Issues](https://github.com/yourusername/enzovu/issues)](https://github.com/yourusername/enzovu/issues)
5. **Ask for help** - Create a new issue with detailed error information

---

## Next Steps

After successful installation:

1. **[[Quick Start Tutorial](https://claude.ai/chat/Quick-Start)](Quick-Start)** - Build your first Enzovu application
2. **[[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)** - Understand the framework layout
3. **[[Configuration Guide](https://claude.ai/chat/Configuration)](Configuration)** - Learn about configuration options
4. **[[CLI Tool Guide](https://claude.ai/chat/CLI-Tool)](CLI-Tool)** - Master the go-craft command-line tool

---

## Production Installation

For production deployment, see:
- **[[Deployment Guide](https://claude.ai/chat/Deployment)](Deployment)** - Production deployment strategies
- **[[Performance Optimization](https://claude.ai/chat/Performance)](Performance)** - Making your app production-ready
- **[[Security Best Practices](https://claude.ai/chat/Security)](Security)** - Securing your production environment