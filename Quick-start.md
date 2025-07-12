# Quick Start Tutorial

This tutorial will guide you through building your first Enzovu application - a simple blog API. You'll learn the core concepts while building something useful.

## What We'll Build

A blog API with:
- ✅ Posts CRUD (Create, Read, Update, Delete)
- ✅ JSON API endpoints
- ✅ Database integration
- ✅ Input validation
- ✅ Hot reload development

**Estimated time:** 20 minutes

---

## Step 1: Setup Project

```bash
# Clone Enzovu
git clone https://github.com/yourusername/enzovu.git
cd enzovu

# Initialize your project
go mod init my-blog-api
go mod tidy

# Copy environment
cp .env.example .env
```

Edit `.env`:
```env
APP_NAME="My Blog API"
APP_ENV=development
APP_PORT=8000

# For this tutorial, we'll use SQLite for simplicity
DB_DRIVER=sqlite3
DB_DATABASE=blog.db
```

**Test the setup:**
```bash
go run main.go
```

Visit `http://localhost:8000` - you should see the Enzovu welcome page! 🎉

---

## Step 2: Create the Post Model

```bash
# Generate Post model
go run cmd/go-craft.go create model Post
```

This creates `app/Models/post.go`. Let's enhance it:

```go
package models

import (
	"database/sql"
	"encoding/json"
	"strings"
	"time"
	
	"enzovu/database"
)

type Post struct {
	ID        int       `json:"id" db:"id"`
	Title     string    `json:"title" db:"title"`
	Content   string    `json:"content" db:"content"`
	Author    string    `json:"author" db:"author"`
	Published bool      `json:"published" db:"published"`
	CreatedAt time.Time `json:"created_at" db:"created_at"`
	UpdatedAt time.Time `json:"updated_at" db:"updated_at"`
}

// GetAllPosts returns all posts from database
func GetAllPosts() ([]*Post, error) {
	db := database.GetDB()
	if db == nil {
		// Return sample data if no database
		return []*Post{
			{
				ID:        1,
				Title:     "Welcome to Enzovu",
				Content:   "This is your first blog post!",
				Author:    "Enzovu Team",
				Published: true,
				CreatedAt: time.Now(),
				UpdatedAt: time.Now(),
			},
		}, nil
	}
	
	query := `SELECT id, title, content, author, published, created_at, updated_at 
			  FROM posts ORDER BY created_at DESC`
	
	rows, err := db.Query(query)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	
	var posts []*Post
	for rows.Next() {
		post := &Post{}
		err := rows.Scan(&post.ID, &post.Title, &post.Content, &post.Author, 
						 &post.Published, &post.CreatedAt, &post.UpdatedAt)
		if err != nil {
			return nil, err
		}
		posts = append(posts, post)
	}
	
	return posts, nil
}

// GetPostByID finds a post by ID
func GetPostByID(id int) (*Post, error) {
	db := database.GetDB()
	if db == nil {
		// Return sample data if no database
		return &Post{
			ID:        id,
			Title:     "Sample Post",
			Content:   "This is a sample post for development.",
			Author:    "Developer",
			Published: true,
			CreatedAt: time.Now(),
			UpdatedAt: time.Now(),
		}, nil
	}
	
	query := `SELECT id, title, content, author, published, created_at, updated_at 
			  FROM posts WHERE id = ?`
	
	post := &Post{}
	err := db.QueryRow(query, id).Scan(
		&post.ID, &post.Title, &post.Content, &post.Author,
		&post.Published, &post.CreatedAt, &post.UpdatedAt,
	)
	
	if err != nil {
		return nil, err
	}
	
	return post, nil
}

// Save creates or updates the post
func (p *Post) Save() error {
	db := database.GetDB()
	if db == nil {
		// Simulate saving for development
		if p.ID == 0 {
			p.ID = int(time.Now().Unix()) // Simple ID generation
			p.CreatedAt = time.Now()
		}
		p.UpdatedAt = time.Now()
		return nil
	}
	
	now := time.Now()
	
	if p.ID == 0 {
		// Create new post
		p.CreatedAt = now
		p.UpdatedAt = now
		
		query := `INSERT INTO posts (title, content, author, published, created_at, updated_at) 
				  VALUES (?, ?, ?, ?, ?, ?)`
		
		result, err := db.Exec(query, p.Title, p.Content, p.Author, p.Published, p.CreatedAt, p.UpdatedAt)
		if err != nil {
			return err
		}
		
		id, err := result.LastInsertId()
		if err != nil {
			return err
		}
		p.ID = int(id)
	} else {
		// Update existing post
		p.UpdatedAt = now
		
		query := `UPDATE posts SET title=?, content=?, author=?, published=?, updated_at=? WHERE id=?`
		_, err := db.Exec(query, p.Title, p.Content, p.Author, p.Published, p.UpdatedAt, p.ID)
		return err
	}
	
	return nil
}

// Delete removes the post from database
func (p *Post) Delete() error {
	db := database.GetDB()
	if db == nil {
		return nil // Simulate deletion for development
	}
	
	_, err := db.Exec("DELETE FROM posts WHERE id = ?", p.ID)
	return err
}

// Validate checks if the post data is valid
func (p *Post) Validate() map[string]string {
	errors := make(map[string]string)
	
	if strings.TrimSpace(p.Title) == "" {
		errors["title"] = "Title is required"
	}
	
	if strings.TrimSpace(p.Content) == "" {
		errors["content"] = "Content is required"
	}
	
	if strings.TrimSpace(p.Author) == "" {
		errors["author"] = "Author is required"
	}
	
	if len(p.Title) > 255 {
		errors["title"] = "Title must be less than 255 characters"
	}
	
	return errors
}

// ToJSON converts the post to JSON
func (p *Post) ToJSON() ([]byte, error) {
	return json.Marshal(p)
}
```

---

## Step 3: Create the Post Controller

```bash
# Generate Post controller
go run cmd/go-craft.go create controller Post
```

This creates `app/Http/Controllers/post_controller.go`. The generated controller already has CRUD methods! Let's enhance them:

```go
package controllers

import (
	"encoding/json"
	"net/http"
	"strconv"
	
	"enzovu/app/Models"
	"enzovu/routes"
)

type PostController struct{}

// Index handles GET /api/posts - List all posts
func (c *PostController) Index(w http.ResponseWriter, r *http.Request) {
	posts, err := models.GetAllPosts()
	if err != nil {
		http.Error(w, "Failed to fetch posts", http.StatusInternalServerError)
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"data":    posts,
		"count":   len(posts),
		"message": "Posts retrieved successfully",
	})
}

// Show handles GET /api/posts/{id} - Show specific post
func (c *PostController) Show(w http.ResponseWriter, r *http.Request) {
	idStr := routes.GetParam(r, "id")
	id, err := strconv.Atoi(idStr)
	if err != nil {
		http.Error(w, "Invalid post ID", http.StatusBadRequest)
		return
	}
	
	post, err := models.GetPostByID(id)
	if err != nil {
		http.Error(w, "Post not found", http.StatusNotFound)
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"data":    post,
		"message": "Post retrieved successfully",
	})
}

// Create handles POST /api/posts - Create new post
func (c *PostController) Create(w http.ResponseWriter, r *http.Request) {
	var post models.Post
	
	if err := json.NewDecoder(r.Body).Decode(&post); err != nil {
		http.Error(w, "Invalid JSON data", http.StatusBadRequest)
		return
	}
	
	// Validate the post
	if errors := post.Validate(); len(errors) > 0 {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"errors":  errors,
			"message": "Validation failed",
		})
		return
	}
	
	if err := post.Save(); err != nil {
		http.Error(w, "Failed to create post", http.StatusInternalServerError)
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"data":    post,
		"message": "Post created successfully",
	})
}

// Update handles PUT /api/posts/{id} - Update post
func (c *PostController) Update(w http.ResponseWriter, r *http.Request) {
	idStr := routes.GetParam(r, "id")
	id, err := strconv.Atoi(idStr)
	if err != nil {
		http.Error(w, "Invalid post ID", http.StatusBadRequest)
		return
	}
	
	// Check if post exists
	existingPost, err := models.GetPostByID(id)
	if err != nil {
		http.Error(w, "Post not found", http.StatusNotFound)
		return
	}
	
	// Decode updated data
	var updatedPost models.Post
	if err := json.NewDecoder(r.Body).Decode(&updatedPost); err != nil {
		http.Error(w, "Invalid JSON data", http.StatusBadRequest)
		return
	}
	
	// Preserve ID and creation time
	updatedPost.ID = existingPost.ID
	updatedPost.CreatedAt = existingPost.CreatedAt
	
	// Validate
	if errors := updatedPost.Validate(); len(errors) > 0 {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"errors":  errors,
			"message": "Validation failed",
		})
		return
	}
	
	if err := updatedPost.Save(); err != nil {
		http.Error(w, "Failed to update post", http.StatusInternalServerError)
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"data":    updatedPost,
		"message": "Post updated successfully",
	})
}

// Delete handles DELETE /api/posts/{id} - Delete post
func (c *PostController) Delete(w http.ResponseWriter, r *http.Request) {
	idStr := routes.GetParam(r, "id")
	id, err := strconv.Atoi(idStr)
	if err != nil {
		http.Error(w, "Invalid post ID", http.StatusBadRequest)
		return
	}
	
	post, err := models.GetPostByID(id)
	if err != nil {
		http.Error(w, "Post not found", http.StatusNotFound)
		return
	}
	
	if err := post.Delete(); err != nil {
		http.Error(w, "Failed to delete post", http.StatusInternalServerError)
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"message": "Post deleted successfully",
	})
}
```

---

## Step 4: Add Routes

We need to create the advanced router first. Create `routes/router.go`:

```go
package routes

import (
	"context"
	"net/http"
	"regexp"
	"strings"
)

type Route struct {
	Method      string
	Pattern     string
	Handler     http.HandlerFunc
	Regex       *regexp.Regexp
	ParamNames  []string
}

type Router struct {
	routes []Route
}

type contextKey string
const ParamsKey contextKey = "params"

func NewRouter() *Router {
	return &Router{}
}

func (r *Router) AddRoute(method, pattern string, handler http.HandlerFunc) {
	paramNames := []string{}
	regexPattern := "^" + pattern + "$"
	
	// Find all {param} patterns
	paramRegex := regexp.MustCompile(`\{([^}]+)\}`)
	matches := paramRegex.FindAllStringSubmatch(pattern, -1)
	
	for _, match := range matches {
		paramNames = append(paramNames, match[1])
		regexPattern = strings.Replace(regexPattern, match[0], "([^/]+)", 1)
	}
	
	regex := regexp.MustCompile(regexPattern)
	
	route := Route{
		Method:     method,
		Pattern:    pattern,
		Handler:    handler,
		Regex:      regex,
		ParamNames: paramNames,
	}
	r.routes = append(r.routes, route)
}

func (r *Router) ServeHTTP(w http.ResponseWriter, req *http.Request) {
	for _, route := range r.routes {
		if route.Method == req.Method && route.Regex.MatchString(req.URL.Path) {
			matches := route.Regex.FindStringSubmatch(req.URL.Path)
			params := make(map[string]string)
			
			for i, name := range route.ParamNames {
				if i+1 < len(matches) {
					params[name] = matches[i+1]
				}
			}
			
			ctx := context.WithValue(req.Context(), ParamsKey, params)
			req = req.WithContext(ctx)
			
			route.Handler(w, req)
			return
		}
	}
	http.NotFound(w, req)
}

func (r *Router) GET(pattern string, handler http.HandlerFunc) {
	r.AddRoute("GET", pattern, handler)
}

func (r *Router) POST(pattern string, handler http.HandlerFunc) {
	r.AddRoute("POST", pattern, handler)
}

func (r *Router) PUT(pattern string, handler http.HandlerFunc) {
	r.AddRoute("PUT", pattern, handler)
}

func (r *Router) DELETE(pattern string, handler http.HandlerFunc) {
	r.AddRoute("DELETE", pattern, handler)
}

func GetParams(r *http.Request) map[string]string {
	if params, ok := r.Context().Value(ParamsKey).(map[string]string); ok {
		return params
	}
	return make(map[string]string)
}

func GetParam(r *http.Request, name string) string {
	params := GetParams(r)
	return params[name]
}
```

Now update `routes/web.go` to use our new router and add the blog routes:

```go
package routes

import (
	controllers "enzovu/app/Http/Controllers"
	"encoding/json"
	"net/http"
	"time"
)

func SetupRoutes() http.Handler {
	router := NewRouter()
	
	// Home route
	router.GET("/", homeHandler)
	
	// API routes
	router.GET("/api/health", healthHandler)
	
	// Blog API routes
	postController := &controllers.PostController{}
	router.GET("/api/posts", postController.Index)
	router.POST("/api/posts", postController.Create)
	router.GET("/api/posts/{id}", postController.Show)
	router.PUT("/api/posts/{id}", postController.Update)
	router.DELETE("/api/posts/{id}", postController.Delete)
	
	return router
}

func homeHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/html")
	html := `
<!DOCTYPE html>
<html>
<head>
    <title>My Blog API</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 50px auto; padding: 20px; }
        .endpoint { background: #f5f5f5; padding: 15px; margin: 10px 0; border-radius: 5px; }
        .method { font-weight: bold; color: #007bff; }
    </style>
</head>
<body>
    <h1>🐘 My Blog API</h1>
    <p>Welcome to your Enzovu blog API! Here are the available endpoints:</p>
    
    <div class="endpoint">
        <div class="method">GET</div>
        <div><strong>/api/posts</strong> - Get all blog posts</div>
    </div>
    
    <div class="endpoint">
        <div class="method">POST</div>
        <div><strong>/api/posts</strong> - Create a new blog post</div>
    </div>
    
    <div class="endpoint">
        <div class="method">GET</div>
        <div><strong>/api/posts/{id}</strong> - Get a specific blog post</div>
    </div>
    
    <div class="endpoint">
        <div class="method">PUT</div>
        <div><strong>/api/posts/{id}</strong> - Update a blog post</div>
    </div>
    
    <div class="endpoint">
        <div class="method">DELETE</div>
        <div><strong>/api/posts/{id}</strong> - Delete a blog post</div>
    </div>
    
    <div class="endpoint">
        <div class="method">GET</div>
        <div><strong>/api/health</strong> - API health check</div>
    </div>
    
    <p><strong>Pro tip:</strong> Use tools like <a href="https://httpie.io/">HTTPie</a> or <a href="https://www.postman.com/">Postman</a> to test the API!</p>
</body>
</html>`
	w.Write([]byte(html))
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	response := map[string]interface{}{
		"status":    "ok",
		"framework": "enzovu",
		"timestamp": time.Now().Format(time.RFC3339),
		"version":   "1.0.0",
	}
	json.NewEncoder(w).Encode(response)
}
```

---

## Step 5: Test Your Blog API

Start the server:
```bash
go run main.go
```

You should see:
```
🐘 Welcome to Enzovu Framework!
🔥 Hot reload enabled - edit any .go file to see changes!
🚀 Enzovu server starting on http://localhost:8000
```

### Test the Endpoints

**1. Check the home page:**
```bash
curl http://localhost:8000
# Shows a nice HTML page with API documentation
```

**2. Get all posts:**
```bash
curl http://localhost:8000/api/posts
```

Response:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "Welcome to Enzovu",
      "content": "This is your first blog post!",
      "author": "Enzovu Team",
      "published": true,
      "created_at": "2025-01-15T10:30:45Z",
      "updated_at": "2025-01-15T10:30:45Z"
    }
  ],
  "count": 1,
  "message": "Posts retrieved successfully"
}
```

**3. Create a new post:**
```bash
curl -X POST http://localhost:8000/api/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Post",
    "content": "This is my first blog post using Enzovu!",
    "author": "John Doe",
    "published": true
  }'
```

**4. Get a specific post:**
```bash
curl http://localhost:8000/api/posts/1
```

**5. Update a post:**
```bash
curl -X PUT http://localhost:8000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Post Title",
    "content": "Updated content here",
    "author": "John Doe",
    "published": true
  }'
```

**6. Delete a post:**
```bash
curl -X DELETE http://localhost:8000/api/posts/1
```

---

## Step 6: Test Hot Reload

The best part about Enzovu is the built-in hot reload! Let's test it:

1. **Keep the server running** (`go run main.go`)

2. **Edit the welcome message** in `app/Models/post.go`:
   ```go
   // Change this line in GetAllPosts():
   Title: "Welcome to Enzovu - Hot Reload Works!",
   ```

3. **Save the file** - you should see:
   ```
   📝 Changes detected, reloading routes...
   ✅ Routes reloaded successfully!
   ```

4. **Test immediately:**
   ```bash
   curl http://localhost:8000/api/posts
   # You'll see the updated title instantly!
   ```

No server restart needed! 🔥

---

## Step 7: Add Input Validation

Let's improve our API with better error handling. Edit the `Create` method in `post_controller.go`:

```go
// Create handles POST /api/posts - Create new post
func (c *PostController) Create(w http.ResponseWriter, r *http.Request) {
	// Check Content-Type
	if r.Header.Get("Content-Type") != "application/json" {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"message": "Content-Type must be application/json",
		})
		return
	}
	
	var post models.Post
	
	if err := json.NewDecoder(r.Body).Decode(&post); err != nil {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"message": "Invalid JSON data: " + err.Error(),
		})
		return
	}
	
	// Validate the post
	if errors := post.Validate(); len(errors) > 0 {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"errors":  errors,
			"message": "Validation failed",
		})
		return
	}
	
	if err := post.Save(); err != nil {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusInternalServerError)
		json.NewEncoder(w).Encode(map[string]interface{}{
			"success": false,
			"message": "Failed to create post: " + err.Error(),
		})
		return
	}
	
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]interface{}{
		"success": true,
		"data":    post,
		"message": "Post created successfully",
	})
}
```

Test validation:
```bash
# Try creating a post without required fields
curl -X POST http://localhost:8000/api/posts \
  -H "Content-Type: application/json" \
  -d '{}'
```

You'll get a proper validation error response!

---

## 🎉 Congratulations!

You've successfully built a complete blog API with Enzovu! Here's what you accomplished:

✅ **Generated code quickly** with `go-craft` CLI  
✅ **Built a full CRUD API** with proper JSON responses  
✅ **Added input validation** and error handling  
✅ **Experienced hot reload** during development  
✅ **Used parameter routing** with `{id}` parameters  
✅ **Structured your code** following MVC patterns  

## Next Steps

Now that you understand the basics, explore more Enzovu features:

1. **[[Add Database Integration](https://claude.ai/chat/Database)](Database)** - Connect to MySQL/PostgreSQL
2. **[[Add Middleware](https://claude.ai/chat/Middleware)](Middleware)** - Authentication, CORS, rate limiting
3. **[[Create Migrations](https://claude.ai/chat/Migrations)](Migrations)** - Database schema management
4. **[[Build Frontend](https://claude.ai/chat/Views)](Views)** - Add HTML templates
5. **[[Deploy to Production](https://claude.ai/chat/Deployment)](Deployment)** - Deploy your API

## Key Takeaways

- **Hot reload makes development fast** - Edit code, see changes instantly
- **CLI tool speeds up development** - Generate models, controllers quickly  
- **MVC structure keeps code organized** - Clear separation of concerns
- **Built-in features reduce boilerplate** - Routing, validation, JSON handling

**Want to see more?** Check out our [[Complete Tutorial Series](https://claude.ai/chat/Tutorial-Blog)](Tutorial-Blog) for building a full-featured blog application!

---

## Troubleshooting

**API not responding?** 
- Check if server is running on `http://localhost:8000`
- Verify `.env` file has correct `APP_PORT=8000`

**Hot reload not working?**
- Make sure `APP_ENV=development` in `.env`
- Check console for error messages

**Routes not found?**
- Verify route registration in `routes/web.go`
- Check HTTP method (GET, POST, PUT, DELETE)

Need help? Check our [[FAQ](https://claude.ai/chat/FAQ)](FAQ) or ask on [[GitHub Discussions](https://github.com/yourusername/enzovu/discussions)](https://github.com/yourusername/enzovu/discussions)!