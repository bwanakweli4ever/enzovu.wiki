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
		http.Error(w, "