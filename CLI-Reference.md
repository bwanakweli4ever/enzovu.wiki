<html><head></head><body><h1>CLI Reference - go-craft</h1>
<p>The <code>go-craft</code> command-line tool is Enzovu's code generation utility, inspired by Laravel's Artisan. It helps you quickly scaffold models, controllers, middleware, and migrations.</p>
<h2>Basic Usage</h2>
<pre><code class="language-bash">go run cmd/go-craft.go [command] [arguments] [options]
</code></pre>
<h2>Global Options</h2>
<ul>
<li><code>--help, -h</code> - Show help information</li>
<li><code>--version, -v</code> - Show version information</li>
</ul>
<hr>
<h2>Commands</h2>
<h3>create</h3>
<p>Generate new resources for your Enzovu application.</p>
<pre><code class="language-bash">go run cmd/go-craft.go create [resource] [name] [options]
</code></pre>
<h4>Available Resources</h4>

Resource | Description | Example
-- | -- | --
model | Generate a new model | go run cmd/go-craft.go create model User
controller | Generate a new controller | go run cmd/go-craft.go create controller User
middleware | Generate a new middleware | go run cmd/go-craft.go create middleware Auth
migration | Generate a new migration | go run cmd/go-craft.go create migration create_users_table


<hr>
<h2>Tips &amp; Best Practices</h2>
<h3>1. Use Descriptive Names</h3>
<pre><code class="language-bash"># Good
go run cmd/go-craft.go create model BlogPost
go run cmd/go-craft.go create controller ArticleController
go run cmd/go-craft.go create middleware JWTAuthentication

# Avoid
go run cmd/go-craft.go create model BP
go run cmd/go-craft.go create controller AC
go run cmd/go-craft.go create middleware Auth1
</code></pre>
<h3>2. Follow RESTful Conventions</h3>
<pre><code class="language-bash"># For blog posts
go run cmd/go-craft.go create model Post
go run cmd/go-craft.go create controller Post
go run cmd/go-craft.go create migration create_posts_table

# This creates RESTful routes:
# GET    /api/posts      - PostController.Index
# POST   /api/posts      - PostController.Create  
# GET    /api/posts/{id} - PostController.Show
# PUT    /api/posts/{id} - PostController.Update
# DELETE /api/posts/{id} - PostController.Delete
</code></pre>
<h3>3. Group Related Resources</h3>
<pre><code class="language-bash"># User management
go run cmd/go-craft.go create model User
go run cmd/go-craft.go create controller User
go run cmd/go-craft.go create migration create_users_table

# Blog functionality
go run cmd/go-craft.go create model Post
go run cmd/go-craft.go create model Category
go run cmd/go-craft.go create controller Post
go run cmd/go-craft.go create controller Category
</code></pre></body></html>