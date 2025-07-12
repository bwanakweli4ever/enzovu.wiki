# Welcome to the Enzovu Framework Wiki

<p align="center">
  <img src="https://via.placeholder.com/200x200/4ECDC4/FFFFFF?text=🐘" alt="Enzovu Logo" width="120">
</p>

<p align="center">
  <strong>Elegant Go Web Framework Inspired by Laravel</strong><br>
  Building powerful web applications with grace and efficiency
</p>

---

## 🚀 Getting Started

**New to Enzovu?** Start here to get up and running in minutes.

- **[[Installation Guide](https://claude.ai/chat/Installation)](Installation)** - Set up your development environment
- **[[Quick Start Tutorial](https://claude.ai/chat/Quick-Start)](Quick-Start)** - Build your first Enzovu app
- **[[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure)** - Understand the framework architecture
- **[[Configuration](https://claude.ai/chat/Configuration)](Configuration)** - Environment setup and configuration options

---

## 📚 Core Concepts

Learn the fundamental concepts that make Enzovu powerful and elegant.

### Architecture
- **[[MVC Pattern](https://claude.ai/chat/MVC-Pattern)](MVC-Pattern)** - Models, Views, and Controllers explained
- **[[Request Lifecycle](https://claude.ai/chat/Request-Lifecycle)](Request-Lifecycle)** - How requests flow through Enzovu
- **[[Service Container](https://claude.ai/chat/Service-Container)](Service-Container)** - Dependency injection and services
- **[[Middleware](https://claude.ai/chat/Middleware)](Middleware)** - Request/response processing pipeline

### Development Tools
- **[[Hot Reload](https://claude.ai/chat/Hot-Reload)](Hot-Reload)** - Built-in file watching for instant feedback
- **[[go-craft CLI](https://claude.ai/chat/CLI-Tool)](CLI-Tool)** - Code generation and scaffolding
- **[[Artisan-like Commands](https://claude.ai/chat/Commands)](Commands)** - Built-in command system
- **[[Development Workflow](https://claude.ai/chat/Development-Workflow)](Development-Workflow)** - Best practices for Enzovu development

---

## 🏗️ Building Applications

Comprehensive guides for building real-world applications.

### Routing & Controllers
- **[[Routing Basics](https://claude.ai/chat/Routing-Basics)](Routing-Basics)** - URL routing and parameter handling
- **[[Advanced Routing](https://claude.ai/chat/Advanced-Routing)](Advanced-Routing)** - Route groups, middleware, and patterns
- **[[Controllers](https://claude.ai/chat/Controllers)](Controllers)** - Request handling and responses
- **[[Resource Controllers](https://claude.ai/chat/Resource-Controllers)](Resource-Controllers)** - RESTful CRUD operations

### Data & [Models](https://claude.ai/chat/Models)
- **[Models](Models)** - Data modeling and business logic
- **[[Database Integration](https://claude.ai/chat/Database)](Database)** - Working with MySQL, PostgreSQL, SQLite
- **[[Migrations](https://claude.ai/chat/Migrations)](Migrations)** - Database schema management
- **[[Query Builder](https://claude.ai/chat/Query-Builder)](Query-Builder)** - Building database queries
- **[[Relationships](https://claude.ai/chat/Relationships)](Relationships)** - Model relationships and associations

### Frontend & APIs
- **[[Views & Templates](https://claude.ai/chat/Views)](Views)** - Server-side rendering
- **[[Static Assets](https://claude.ai/chat/Static-Assets)](Static-Assets)** - CSS, JavaScript, and image handling
- **[[JSON APIs](https://claude.ai/chat/JSON-APIs)](JSON-APIs)** - Building RESTful APIs
- **[[API Authentication](https://claude.ai/chat/API-Authentication)](API-Authentication)** - Securing your APIs

---

## 🔧 Advanced Topics

Deep dive into advanced Enzovu features and patterns.

### Performance & Scaling
- **[[Performance Optimization](https://claude.ai/chat/Performance)](Performance)** - Making your app fast
- **[[Caching](https://claude.ai/chat/Caching)](Caching)** - Memory and Redis caching strategies
- **[[Load Balancing](https://claude.ai/chat/Load-Balancing)](Load-Balancing)** - Scaling across multiple servers
- **[[Database Optimization](https://claude.ai/chat/Database-Optimization)](Database-Optimization)** - Query optimization and indexing

### Security
- **[[Authentication](https://claude.ai/chat/Authentication)](Authentication)** - User login and session management
- **[[Authorization](https://claude.ai/chat/Authorization)](Authorization)** - Permissions and access control
- **[[Security Best Practices](https://claude.ai/chat/Security)](Security)** - Protecting your applications
- **[[CSRF Protection](https://claude.ai/chat/CSRF-Protection)](CSRF-Protection)** - Cross-site request forgery prevention

### [Testing](https://claude.ai/chat/Testing) & Deployment
- **[Testing](Testing)** - Unit, integration, and functional testing
- **[[Debugging](https://claude.ai/chat/Debugging)](Debugging)** - Troubleshooting and error handling
- **[[Deployment](https://claude.ai/chat/Deployment)](Deployment)** - Production deployment strategies
- **[[Docker](https://claude.ai/chat/Docker)](Docker)** - Containerizing Enzovu applications
- **[[CI/CD](https://claude.ai/chat/CI-CD)](CI-CD)** - Continuous integration and deployment

---

## 🛠️ CLI Reference

Complete reference for the `go-craft` command-line tool.

### Code Generation
```bash
# Models
go run cmd/go-craft.go create model User
go run cmd/go-craft.go create model Post --with-migration

# Controllers
go run cmd/go-craft.go create controller User
go run cmd/go-craft.go create controller API/Post --api

# Middleware
go run cmd/go-craft.go create middleware Auth
go run cmd/go-craft.go create middleware CORS --global

# Migrations
go run cmd/go-craft.go create migration create_users_table
go run cmd/go-craft.go create migration add_email_to_users
```

**[[Complete CLI Reference](https://claude.ai/chat/CLI-Reference)](CLI-Reference)** - All available commands and options

---

## 📖 API Documentation

Detailed API documentation for all Enzovu components.

### Core APIs
- **[[Router API](https://claude.ai/chat/API-Router)](API-Router)** - Routing methods and configuration
- **[[Request API](https://claude.ai/chat/API-Request)](API-Request)** - HTTP request handling
- **[[Response API](https://claude.ai/chat/API-Response)](API-Response)** - HTTP response generation
- **[[Middleware API](https://claude.ai/chat/API-Middleware)](API-Middleware)** - Middleware development

### Database APIs
- **[[Model API](https://claude.ai/chat/API-Model)](API-Model)** - Model methods and attributes
- **[[Migration API](https://claude.ai/chat/API-Migration)](API-Migration)** - Migration system
- **[[Query API](https://claude.ai/chat/API-Query)](API-Query)** - Database querying

### Utility APIs
- **[[Configuration API](https://claude.ai/chat/API-Configuration)](API-Configuration)** - App configuration
- **[[Validation API](https://claude.ai/chat/API-Validation)](API-Validation)** - Input validation
- **[[Helper Functions](https://claude.ai/chat/API-Helpers)](API-Helpers)** - Utility functions

---

## 🎯 Tutorials & Examples

Step-by-step tutorials and real-world examples.

### Beginner Tutorials
- **[[Building a Blog](https://claude.ai/chat/Tutorial-Blog)](Tutorial-Blog)** - Complete blog application
- **[[REST API Tutorial](https://claude.ai/chat/Tutorial-REST-API)](Tutorial-REST-API)** - Building a RESTful API
- **[[Authentication Tutorial](https://claude.ai/chat/Tutorial-Authentication)](Tutorial-Authentication)** - User login system
- **[[File Upload Tutorial](https://claude.ai/chat/Tutorial-File-Upload)](Tutorial-File-Upload)** - Handling file uploads

### Advanced Examples
- **[[E-commerce API](https://claude.ai/chat/Example-Ecommerce)](Example-Ecommerce)** - Full e-commerce backend
- **[[Real-time Chat](https://claude.ai/chat/Example-Chat)](Example-Chat)** - WebSocket chat application
- **[[Microservices](https://claude.ai/chat/Example-Microservices)](Example-Microservices)** - Service-oriented architecture
- **[[GraphQL API](https://claude.ai/chat/Example-GraphQL)](Example-GraphQL)** - Building GraphQL endpoints

### Integration Examples
- **[[React Frontend](https://claude.ai/chat/Example-React)](Example-React)** - Connecting with React.js
- **[[Vue.js Frontend](https://claude.ai/chat/Example-Vue)](Example-Vue)** - Connecting with Vue.js
- **[[Mobile API](https://claude.ai/chat/Example-Mobile)](Example-Mobile)** - API for mobile applications
- **[[Third-party APIs](https://claude.ai/chat/Example-Third-Party)](Example-Third-Party)** - Integrating external services

---

## 🤝 Contributing

Help make Enzovu better for everyone.

- **[[Contributing Guide](https://claude.ai/chat/Contributing)](Contributing)** - How to contribute to Enzovu
- **[[Code Style](https://claude.ai/chat/Code-Style)](Code-Style)** - Coding standards and conventions
- **[[Development Setup](https://claude.ai/chat/Development-Setup)](Development-Setup)** - Setting up for framework development
- **[[Issue Templates](https://claude.ai/chat/Issue-Templates)](Issue-Templates)** - Reporting bugs and feature requests
- **[[Pull Request Process](https://claude.ai/chat/Pull-Request-Process)](Pull-Request-Process)** - Submitting code changes

---

## 🆘 Support & Community

Get help and connect with other Enzovu developers.

### Getting Help
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Frequently asked questions
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions
- **[[Error Reference](https://claude.ai/chat/Error-Reference)](Error-Reference)** - Understanding error messages
- **[[Performance Issues](https://claude.ai/chat/Performance-Issues)](Performance-Issues)** - Diagnosing performance problems

### Community
- **[[GitHub Discussions](https://github.com/bwanakweli4ever/enzovu/discussions)](https://github.com/bwanakweli4ever/enzovu/discussions)** - Ask questions and share ideas
- **[[Discord Server](https://claude.ai/chat/Community-Discord)](Community-Discord)** - Real-time chat with developers
- **[[Newsletter](https://claude.ai/chat/Newsletter)](Newsletter)** - Stay updated with Enzovu news
- **[[Blog](https://claude.ai/chat/Blog)](Blog)** - Framework updates and tutorials

---

## 📚 Additional Resources

### Comparisons
- **[[Enzovu vs Gin](https://claude.ai/chat/Comparison-Gin)](Comparison-Gin)** - Feature comparison with Gin
- **[[Enzovu vs Echo](https://claude.ai/chat/Comparison-Echo)](Comparison-Echo)** - Feature comparison with Echo
- **[[Enzovu vs Fiber](https://claude.ai/chat/Comparison-Fiber)](Comparison-Fiber)** - Feature comparison with Fiber
- **[[Laravel to Enzovu](https://claude.ai/chat/Laravel-to-Enzovu)](Laravel-to-Enzovu)** - Migration guide for Laravel developers

### Reference Materials
- **[[Changelog](https://claude.ai/chat/Changelog)](Changelog)** - Version history and updates
- **[[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap)** - Planned features and improvements
- **[[Architecture Decisions](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions)** - Design decisions and rationale
- **[[Glossary](https://claude.ai/chat/Glossary)](Glossary)** - Framework terminology and concepts

---

## 🏷️ Latest Version

**Current Version:** v1.0.0  
**Release Date:** January 2024  
**Go Version:** 1.21+

**[[Release Notes](https://claude.ai/chat/Release-Notes)](Release-Notes)** | **[[Upgrade Guide](https://claude.ai/chat/Upgrade-Guide)](Upgrade-Guide)** | **[[Breaking Changes](https://claude.ai/chat/Breaking-Changes)](Breaking-Changes)**

---

<p align="center">
  <strong>Enzovu Framework</strong><br>
  Built with ❤️ and 🐘 for the Go community
</p>

<p align="center">
  <a href="Installation">Get Started</a> •
  <a href="Quick-Start">Tutorial</a> •
  <a href="API-Reference">API Docs</a> •
  <a href="https://github.com/yourusername/enzovu">GitHub</a>
</p>