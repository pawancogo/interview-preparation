# Rails Application Optimization Guide - Request Flow Sequence

This guide covers comprehensive optimization strategies for Ruby on Rails applications organized by the request-response flow. Each optimization is presented in the sequence it would be applied during a typical Rails request lifecycle.

## 1. Request Entry & Web Server Level

### Web Server Configuration & Static Asset Caching
```nginx
# Nginx configuration for Rails
upstream rails_app {
  server unix:/tmp/rails_app.sock;
}

server {
  listen 80;
  server_name example.com;

  # Static asset caching - FIRST optimization applied
  location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }

  location / {
    proxy_pass http://rails_app;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```
**Request Flow Impact:** Static assets (CSS, JS, images) are served directly by Nginx without hitting Rails at all. This provides sub-millisecond response times for cached assets and reduces Rails server load by 30-50%.

### CDN Configuration
```ruby
# CDN for global asset delivery
config.action_controller.asset_host = 'https://cdn.example.com'
```
**Request Flow Impact:** Assets are served from geographically distributed CDN edge servers, reducing latency from 200ms to 20ms for global users and offloading bandwidth from your servers.

## 2. Application Entry Level - Page/Action Caching

### Page Caching (Bypasses Entire Rails Stack)
```ruby
# In controller - applied before any Rails processing
caches_page :index
caches_page :show, if: -> { @product.published? }
```
**Request Flow Impact:** Complete HTML pages are served directly from disk/web server without executing any Ruby code. Response time: <10ms vs 200-500ms. Perfect for marketing pages or rarely changing content.

### Action Caching (Controller Level Bypass)
```ruby
# Cache entire controller actions
caches_action :index, expires_in: 1.hour
```
**Request Flow Impact:** Rails routing and controller execution are bypassed, but authentication can still be checked. Response time: 20-50ms vs 200-500ms. Good for authenticated pages with stable content.

## 3. Controller Level Optimizations

### Background Jobs (Prevent Controller Blocking)
```ruby
# Move heavy operations out of request cycle
class SendWelcomeEmailJob < ApplicationJob
  queue_as :default
  def perform(user)
    UserMailer.welcome_email(user).deliver_now
  end
end

# In controller
def create
  @user = User.new(user_params)
  if @user.save
    SendWelcomeEmailJob.perform_later(@user)  # Non-blocking
    redirect_to @user
  end
end
```
**Request Flow Impact:** User registration completes in 100ms instead of 2000ms. Email sending happens asynchronously, preventing request timeouts and improving concurrent user capacity by 3-5x.

### Database Connection Pooling
```yaml
# config/database.yml
production:
  adapter: postgresql
  pool: 20  # Adjust based on server capacity
  timeout: 5000
```
**Request Flow Impact:** Database connections are reused instead of created for each request. Reduces connection overhead from 5-10ms to <1ms per request, allowing 2-3x more concurrent users.

## 4. Model/Database Level Optimizations

### N+1 Query Prevention (Database Query Optimization)
```ruby
# Bad - N+1 queries during model loading
@posts.each do |post|
  puts post.author.name  # Triggers N queries
end

# Good - Eager loading
@posts = Post.includes(:author).all
@posts.each do |post|
  puts post.author.name  # Single query
end
```
**Request Flow Impact:** Reduces database queries from N+1 (e.g., 101 queries) to 1-2 queries. Page load time drops from 2000ms to 200ms for list pages with associations.

### Database Indexing (Query Execution Speed)
```ruby
# Migration for indexes
add_index :users, :email
add_index :posts, [:user_id, :created_at]
add_index :comments, [:post_id, :created_at], order: { created_at: :desc }
```
**Request Flow Impact:** Database queries that took 500ms now complete in 5ms. User search/login operations become instant instead of sluggish.

### Counter Cache (Eliminate COUNT Queries)
```ruby
# In migration
add_column :posts, :comments_count, :integer, default: 0

# In Comment model
belongs_to :post, counter_cache: true

# Usage - instant response
@post.comments_count  # No database query needed
```
**Request Flow Impact:** Comment counts display instantly instead of requiring expensive COUNT(*) queries. List pages load 50-80% faster.

### Selective Column Loading
```ruby
# Instead of loading all columns
User.all

# Load only needed columns
User.select(:id, :name, :email)
```
**Request Flow Impact:** Reduces memory usage by 60-80% and network traffic between database and application server, speeding up data-heavy pages.

## 5. View Level Optimizations

### Fragment Caching (View Rendering Optimization)
```ruby
# In views - cache expensive partials
<% cache @product do %>
  <%= render @product %>
<% end %>

# Conditional caching
<% cache [@product, @product.updated_at] do %>
  <%= @product.name %>
<% end %>
```
**Request Flow Impact:** Complex view rendering that took 100ms now takes 5ms on cache hits. Reduces server CPU usage by 70-90% for cached content.

### Russian Doll Caching (Nested Cache Optimization)
```ruby
<% cache @product do %>
  <% cache @product.reviews do %>
    <%= render @product.reviews %>
  <% end %>
<% end %>
```
**Request Flow Impact:** When a review is added, only the reviews cache expires, not the entire product page. Cache hit rate improves from 50% to 90%, dramatically reducing regeneration overhead.

### Partial Rendering Optimization
```ruby
# Collection rendering for efficiency
<%= render partial: 'post', collection: @posts %>

# With locals optimization
<%= render partial: 'post', collection: @posts, as: :post %>
```
**Request Flow Impact:** Rendering 100 posts takes 50ms instead of 200ms. Reduces view rendering time by 60-80% for list pages.

## 6. Asset Level Optimizations

### Asset Pipeline (CSS/JS Optimization)
```ruby
# Precompile assets for production
RAILS_ENV=production rake assets:precompile
```
**Request Flow Impact:** Multiple CSS/JS files are combined, minified, and compressed. Reduces HTTP requests from 15 to 2-3, and file sizes by 70%. Page load time improves from 3000ms to 800ms.

### Image Optimization
```ruby
# Active Storage variants
class User < ApplicationRecord
  has_one_attached :avatar do |attachable|
    attachable.variant :thumb, resize: "100x100"
  end
end
```
**Request Flow Impact:** User avatars load in 50ms instead of 500ms. Reduces bandwidth usage by 80-90% and improves page load times significantly.

## 7. Response Level Optimizations

### Low-Level Caching (Custom Data Caching)
```ruby
# Cache expensive computations
Rails.cache.fetch("user_#{user.id}_profile", expires_in: 1.hour) do
  user.profile_data
end
```
**Request Flow Impact:** Complex calculations or API calls that took 2000ms now complete in 10ms on cache hits. Critical for personalized dashboards and API responses.

### Memory Management Techniques
```ruby
# Use pluck for simple data extraction
user_ids = User.pluck(:id)  # Direct array return

# Batch processing for large datasets
User.find_each(batch_size: 1000) do |user|
  # Process user
end
```
**Request Flow Impact:** Reduces memory usage by 50-70%, preventing server crashes during data export operations and improving overall application stability.

## Database Level Optimizations (Supporting Request Flow)

### Advanced Database Indexing Strategies
```sql
-- Single column indexes
CREATE INDEX index_users_on_email ON users(email);

-- Composite indexes for multi-column queries
CREATE INDEX index_posts_on_user_id_and_created_at ON posts(user_id, created_at);

-- Partial indexes for filtered queries
CREATE INDEX index_active_users ON users(email) WHERE active = true;

-- Expression indexes for computed values
CREATE INDEX index_users_on_lower_email ON users(lower(email));
```
**Request Flow Impact:** Database queries speed up from 500ms to 5ms. Login operations become instant, and complex filtered queries execute in milliseconds instead of seconds.

### Query Analysis and Optimization
```sql
-- Analyze query performance
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- Use window functions to combine queries
SELECT *,
       COUNT(*) OVER (PARTITION BY user_id) as post_count
FROM posts
WHERE user_id = 1
ORDER BY created_at DESC
LIMIT 10;
```
**Request Flow Impact:** Identifies slow queries and eliminates multiple database round trips. Complex analytical queries that required 3-4 separate queries now complete in a single optimized operation.

### Database Design for Performance
```sql
-- Denormalization for read-heavy applications
CREATE TABLE posts_denormalized (
  id, user_id, user_name, user_email,
  title, content, created_at
);

-- Partitioning for time-based data
CREATE TABLE posts (
  id serial, title text, content text, created_at timestamp
) PARTITION BY RANGE (created_at);
```
**Request Flow Impact:** Read operations become 5-10x faster by eliminating JOINs. Partitioned tables allow queries on recent data to scan only relevant partitions instead of entire tables.

### Connection Pooling and Prepared Statements
```yaml
# PostgreSQL optimization
max_connections = 200
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 4MB
```
```ruby
# Prepared statements for repeated queries
@connection.prepare('select_user', 'SELECT * FROM users WHERE id = $1')
@connection.exec_prepared('select_user', [user_id])
```
**Request Flow Impact:** Database connections are reused efficiently, and query planning overhead is eliminated for repeated queries. This can improve throughput by 30-50% for applications with similar query patterns.

## Scaling and Infrastructure Optimizations

### Read Replicas for Horizontal Scaling
```yaml
# database.yml with replicas
production:
  primary:
    adapter: postgresql
    # primary config
  replica:
    adapter: postgresql
    replica: true
```
**Request Flow Impact:** Read queries are distributed across multiple database servers. Applications can handle 3-5x more concurrent users by scaling reads horizontally while maintaining write performance.

### Background Job Processing
```yaml
# config/sidekiq.yml
:concurrency: 5
:queues:
  - default
  - mailers
```
**Request Flow Impact:** Heavy operations (email sending, file processing, data imports) are processed asynchronously. User-facing operations complete 5-10x faster, and the application can handle significantly more concurrent users.

## Performance Monitoring Tools

### Application Monitoring
- **New Relic**: Comprehensive APM with request flow tracing
- **DataDog**: Infrastructure and application monitoring
- **Scout APM**: Ruby-specific performance monitoring
- **Skylight**: Developer-friendly performance insights

### Database Monitoring
- **pgHero**: PostgreSQL health checks and query analysis
- **pg_stat_statements**: Query performance analysis
- **MySQL Enterprise Monitor**: MySQL performance monitoring

### Development Profiling Tools
- **Rack Mini Profiler**: Development request profiling
- **Bullet**: N+1 query detection during development
- **Prosopite**: Duplicate query detection
- **Memory Profiler**: Memory usage analysis

## Request Flow Optimization Checklist

### 1. Static Assets & CDN (Request Entry)
- [ ] Configure Nginx for static asset caching
- [ ] Set up CDN for global asset delivery
- [ ] Implement proper cache headers

### 2. Page/Action Caching (Application Entry)
- [ ] Implement page caching for static content
- [ ] Use action caching for authenticated pages
- [ ] Set appropriate cache expiration times

### 3. Controller Optimization
- [ ] Move heavy operations to background jobs
- [ ] Implement database connection pooling
- [ ] Add request timeouts for long-running operations

### 4. Database Query Optimization
- [ ] Fix N+1 queries with eager loading
- [ ] Add proper database indexes
- [ ] Implement counter caches for counts
- [ ] Use selective column loading

### 5. View Rendering Optimization
- [ ] Implement fragment caching for expensive partials
- [ ] Use Russian doll caching for nested content
- [ ] Optimize partial rendering with collections

### 6. Asset Optimization
- [ ] Precompile and compress assets
- [ ] Implement image variants and optimization
- [ ] Use CDN for asset delivery

### 7. Response Optimization
- [ ] Implement low-level caching for expensive operations
- [ ] Use memory-efficient data structures
- [ ] Implement proper error handling and fallbacks

## Common Performance Anti-patterns by Request Flow Stage

### Request Entry Level
- **No static asset caching**: Every image/CSS request hits Rails
- **No CDN**: Global users experience high latency
- **Missing compression**: Unnecessarily large responses

### Application Level
- **No page caching**: Every request processes through entire Rails stack
- **Blocking operations in controllers**: User requests wait for emails/APIs
- **No connection pooling**: Database connection overhead on every request

### Database Level
- **N+1 queries**: Database round trips multiply with data size
- **Missing indexes**: Simple queries take hundreds of milliseconds
- **No counter caches**: COUNT queries executed on every page load

### View Level
- **No fragment caching**: Expensive partials re-render every request
- **Inefficient partial rendering**: Collections rendered one by one
- **Complex view logic**: Business logic in templates

### Response Level
- **No caching for expensive operations**: Complex calculations repeated
- **Memory-intensive operations**: Large datasets loaded entirely
- **Blocking background tasks**: Synchronous operations slow responses

## Resources

- [Rails Guides: Performance Testing](https://guides.rubyonrails.org/v7.0/performance_testing.html)
- [Rails Guides: Caching with Rails](https://guides.rubyonrails.org/v7.0/caching_with_rails.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Nginx Configuration Best Practices](https://www.nginx.com/blog/nginx-plus-for-app-delivery/)
- [Scaling Rails Applications](https://www.engineyard.com/blog/scaling-rails-applications)
# Rails.cache for custom caching
