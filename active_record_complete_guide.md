# Active Record in Ruby on Rails: Complete Guide

## What is Active Record?

Active Record is the Object-Relational Mapping (ORM) layer in Ruby on Rails that provides an interface between your Rails application and your database. It follows the Active Record pattern, where each database table corresponds to a Ruby class, and each row in that table corresponds to an instance of that class.

### Key Features:
- **Convention over Configuration**: Active Record uses sensible defaults and naming conventions
- **Database Agnostic**: Works with multiple database systems (PostgreSQL, MySQL, SQLite, etc.)
- **CRUD Operations**: Create, Read, Update, Delete operations
- **Associations**: Define relationships between models
- **Validations**: Ensure data integrity
- **Callbacks**: Execute code at specific points in the object lifecycle
- **Migrations**: Version control for database schema changes

## Core Concepts

### Models
Models are Ruby classes that inherit from `ApplicationRecord` (Rails 5+) or `ActiveRecord::Base` (earlier versions).

```ruby
# app/models/user.rb
class User < ApplicationRecord
  # Model logic here
end
```

### Database Connection
Active Record automatically connects to the database configured in `config/database.yml`.

### Table Naming Convention
- Class name: `User` → Table name: `users`
- Class name: `UserProfile` → Table name: `user_profiles`

## CRUD Operations

### Create

```ruby
# INSERT INTO users (name, email, created_at, updated_at) VALUES ('John', 'john@example.com', NOW(), NOW())
User.create(name: 'John', email: 'john@example.com')

# INSERT INTO users (name, email, created_at, updated_at) VALUES ('John', 'john@example.com', NOW(), NOW())
user = User.new(name: 'John', email: 'john@example.com')
user.save

# INSERT INTO users (name, email, created_at, updated_at) VALUES ('John', 'john@example.com', NOW(), NOW())
User.create!(name: 'John', email: 'john@example.com') # Raises exception on failure
```

### Read (Find)

```ruby
# SELECT * FROM users WHERE id = 1 LIMIT 1
User.find(1)

# SELECT * FROM users WHERE id IN (1, 2, 3)
User.find([1, 2, 3])

# SELECT * FROM users WHERE id = 1 LIMIT 1
User.find_by(id: 1)

# SELECT * FROM users WHERE name = 'John' LIMIT 1
User.find_by(name: 'John')

# SELECT * FROM users WHERE name = 'John' AND email = 'john@example.com' LIMIT 1
User.find_by(name: 'John', email: 'john@example.com')

# SELECT * FROM users ORDER BY id ASC LIMIT 1
User.first

# SELECT * FROM users ORDER BY id DESC LIMIT 1
User.last

# SELECT * FROM users
User.all
```

### Update

```ruby
# UPDATE users SET name = 'Jane', updated_at = NOW() WHERE id = 1
user = User.find(1)
user.update(name: 'Jane')

# UPDATE users SET name = 'Jane', email = 'jane@example.com', updated_at = NOW() WHERE id = 1
user.update(name: 'Jane', email: 'jane@example.com')

# UPDATE users SET name = 'Anonymous', updated_at = NOW()
User.update_all(name: 'Anonymous')

# UPDATE users SET last_login = NOW(), updated_at = NOW() WHERE active = true
User.where(active: true).update_all(last_login: Time.now)
```

### Delete

```ruby
# DELETE FROM users WHERE id = 1
user = User.find(1)
user.delete

# DELETE FROM users WHERE id = 1 (runs callbacks)
user.destroy

# DELETE FROM users WHERE id IN (1, 2, 3)
User.delete([1, 2, 3])

# DELETE FROM users WHERE id IN (1, 2, 3) (runs callbacks)
User.destroy([1, 2, 3])

# DELETE FROM users
User.delete_all

# DELETE FROM users (runs callbacks)
User.destroy_all

# DELETE FROM users WHERE created_at < '2023-01-01'
User.where('created_at < ?', Date.new(2023, 1, 1)).delete_all
```

## Query Methods

### Where Conditions

#### Raw SQL
```sql
SELECT * FROM users WHERE age > 18 AND active = true;
SELECT * FROM users WHERE name IN ('John', 'Jane');
SELECT * FROM users WHERE email LIKE '%gmail.com';
```

#### Active Record
```ruby
# Simple conditions
User.where(age: 18..)
User.where(active: true)
User.where(name: ['John', 'Jane'])
User.where('email LIKE ?', '%gmail.com')

# Multiple conditions
User.where(age: 18.., active: true)
User.where('age > ? AND active = ?', 18, true)

# NOT conditions
User.where.not(age: 18.., active: false)
```

### Ordering

#### Raw SQL
```sql
SELECT * FROM users ORDER BY created_at DESC;
SELECT * FROM users ORDER BY name ASC, created_at DESC;
```

#### Active Record
```ruby
User.order(created_at: :desc)
User.order(name: :asc, created_at: :desc)
User.order('created_at DESC')
```

### Limiting and Offsetting

#### Raw SQL
```sql
SELECT * FROM users LIMIT 10;
SELECT * FROM users LIMIT 10 OFFSET 20;
```

#### Active Record
```ruby
User.limit(10)
User.limit(10).offset(20)
```

### Grouping and Having

#### Raw SQL
```sql
SELECT status, COUNT(*) FROM users GROUP BY status;
SELECT status, COUNT(*) FROM users GROUP BY status HAVING COUNT(*) > 5;
```

#### Active Record
```ruby
User.group(:status).count
User.group(:status).having('COUNT(*) > 5').count
```

### Joins

#### Raw SQL
```sql
SELECT users.*, posts.title
FROM users
INNER JOIN posts ON users.id = posts.user_id;

SELECT users.*, COUNT(posts.id) as post_count
FROM users
LEFT JOIN posts ON users.id = posts.user_id
GROUP BY users.id;
```

#### Active Record
```ruby
# Inner join
User.joins(:posts)

# Left join
User.left_joins(:posts)

# With select
User.joins(:posts).select('users.*, posts.title')

# With aggregation
User.left_joins(:posts).group('users.id').count
```

### Includes (Eager Loading)

#### Raw SQL
```sql
SELECT * FROM users WHERE id IN (1,2,3);
SELECT * FROM posts WHERE user_id IN (1,2,3);
```

#### Active Record
```ruby
# Eager load associations
User.includes(:posts).where(id: [1,2,3])

# Nested includes
User.includes(posts: [:comments])

# Multiple associations
User.includes(:posts, :profile)
```

### Pluck

#### Raw SQL
```sql
SELECT name FROM users;
SELECT id, name FROM users WHERE active = true;
```

#### Active Record
```ruby
User.pluck(:name)
User.where(active: true).pluck(:id, :name)
```

### Exists

#### Raw SQL
```sql
SELECT 1 FROM users WHERE email = 'john@example.com' LIMIT 1;
```

#### Active Record
```ruby
User.exists?(email: 'john@example.com')
User.where(email: 'john@example.com').exists?
```

### Distinct

```ruby
# SELECT DISTINCT * FROM users
User.distinct

# SELECT DISTINCT name FROM users
User.distinct.pluck(:name)

# SELECT DISTINCT name, email FROM users
User.distinct.pluck(:name, :email)
```

### Calculations

```ruby
# SELECT COUNT(*) FROM users
User.count

# SELECT COUNT(*) FROM users WHERE active = true
User.where(active: true).count

# SELECT SUM(salary) FROM users
User.sum(:salary)

# SELECT AVG(age) FROM users
User.average(:age)

# SELECT MIN(created_at) FROM users
User.minimum(:created_at)

# SELECT MAX(updated_at) FROM users
User.maximum(:updated_at)
```

### Subqueries

```ruby
# SELECT * FROM posts WHERE user_id IN (SELECT id FROM users WHERE active = true)
active_user_ids = User.where(active: true).select(:id)
Post.where(user_id: active_user_ids)

# SELECT * FROM users WHERE id IN (SELECT DISTINCT user_id FROM posts)
users_with_posts = Post.distinct.pluck(:user_id)
User.where(id: users_with_posts)
```

### Raw SQL Queries

```ruby
# Execute raw SQL (returns result)
ActiveRecord::Base.connection.execute("SELECT * FROM users")

# Find by raw SQL
User.find_by_sql("SELECT * FROM users WHERE active = true")

# Execute query and return result set
result = ActiveRecord::Base.connection.exec_query("SELECT COUNT(*) as count FROM users")
result.first['count']

# Execute query with parameters
ActiveRecord::Base.connection.exec_query("SELECT * FROM users WHERE name = $1", "sql", [params[:name]])
```

### Locking

#### Optimistic Locking
```ruby
# SELECT * FROM posts WHERE id = 1
# UPDATE posts SET title = 'New Title', lock_version = 2 WHERE id = 1 AND lock_version = 1
post = Post.find(1)
post.update(title: 'New Title')
```

#### Pessimistic Locking
```ruby
# BEGIN
# SELECT * FROM posts WHERE id = 1 FOR UPDATE
# UPDATE posts SET title = 'New Title' WHERE id = 1
# COMMIT
Post.transaction do
  post = Post.lock.find(1)
  post.update(title: 'New Title')
end

# SELECT * FROM posts WHERE id = 1 FOR UPDATE SKIP LOCKED
Post.lock('FOR UPDATE SKIP LOCKED').find(1)
```

### Association Queries

```ruby
# SELECT * FROM posts WHERE user_id = 1
user = User.find(1)
user.posts

# SELECT * FROM posts WHERE user_id = 1 AND published = true
user.posts.where(published: true)

# SELECT COUNT(*) FROM posts WHERE user_id = 1
user.posts.count

# SELECT * FROM users WHERE id IN (SELECT user_id FROM posts WHERE published = true)
User.joins(:posts).where(posts: { published: true }).distinct

# SELECT users.*, COUNT(posts.id) as posts_count FROM users LEFT JOIN posts ON posts.user_id = users.id GROUP BY users.id
User.left_joins(:posts).group('users.id').select('users.*, COUNT(posts.id) as posts_count')
```

### Complex Queries with Arel

```ruby
users = User.arel_table
posts = Post.arel_table

# SELECT * FROM users WHERE age > 18 AND (name LIKE 'J%' OR email LIKE '%@example.com')
query = users.where(users[:age].gt(18)).where(
  users[:name].matches('J%').or(users[:email].matches('%@example.com'))
)
User.where(query)

# Subquery with Arel
# SELECT * FROM users WHERE id IN (SELECT user_id FROM posts WHERE created_at > '2023-01-01')
recent_posts = posts.where(posts[:created_at].gt(Date.new(2023, 1, 1))).project(:user_id)
User.where(users[:id].in(recent_posts))
```

### Query with Ranges and Arrays

```ruby
# SELECT * FROM users WHERE age BETWEEN 18 AND 65
User.where(age: 18..65)

# SELECT * FROM users WHERE age >= 18
User.where(age: 18..)

# SELECT * FROM users WHERE age <= 65
User.where(age: ..65)

# SELECT * FROM users WHERE id IN (1, 2, 3, 4, 5)
User.where(id: [1, 2, 3, 4, 5])

# SELECT * FROM users WHERE name IN ('John', 'Jane', 'Bob')
User.where(name: ['John', 'Jane', 'Bob'])
```

### Date and Time Queries

```ruby
# SELECT * FROM users WHERE created_at > '2023-01-01'
User.where('created_at > ?', Date.new(2023, 1, 1))

# SELECT * FROM users WHERE created_at BETWEEN '2023-01-01' AND '2023-12-31'
User.where(created_at: Date.new(2023, 1, 1)..Date.new(2023, 12, 31))

# SELECT * FROM users WHERE EXTRACT(YEAR FROM created_at) = 2023
User.where('EXTRACT(YEAR FROM created_at) = ?', 2023)

# SELECT * FROM users WHERE created_at >= '2023-01-01 00:00:00' AND created_at < '2024-01-01 00:00:00'
User.where(created_at: Date.new(2023, 1, 1).beginning_of_year..Date.new(2023, 1, 1).end_of_year)
```

### NULL Handling

```ruby
# SELECT * FROM users WHERE name IS NULL
User.where(name: nil)

# SELECT * FROM users WHERE name IS NOT NULL
User.where.not(name: nil)

# SELECT * FROM users WHERE name IS NULL OR name = ''
User.where('name IS NULL OR name = ?', '')
```

### LIKE and Pattern Matching

```ruby
# SELECT * FROM users WHERE name LIKE 'John%'
User.where('name LIKE ?', 'John%')

# SELECT * FROM users WHERE name ILIKE 'john%' (PostgreSQL case-insensitive)
User.where('name ILIKE ?', 'john%')

# SELECT * FROM users WHERE name LIKE '%John%'
User.where('name LIKE ?', '%John%')

# SELECT * FROM users WHERE email LIKE '%@gmail.com'
User.where('email LIKE ?', '%@gmail.com')
```

### UNION Queries

```ruby
# (SELECT id, name, 'user' as type FROM users) UNION (SELECT id, title as name, 'post' as type FROM posts)
user_query = User.select(:id, :name, "'user' as type")
post_query = Post.select(:id, :title, "'post' as type")
User.from("(#{user_query.to_sql} UNION #{post_query.to_sql}) AS results")
```

## Associations

### belongs_to

#### Raw SQL
```sql
-- Foreign key in posts table
ALTER TABLE posts ADD COLUMN user_id INTEGER REFERENCES users(id);
```

#### Active Record
```ruby
class Post < ApplicationRecord
  belongs_to :user
end

# Usage
post = Post.find(1)
user = post.user
```

### has_many

#### Active Record
```ruby
class User < ApplicationRecord
  has_many :posts
end

# Usage
user = User.find(1)
posts = user.posts
```

### has_one

#### Active Record
```ruby
class User < ApplicationRecord
  has_one :profile
end

class Profile < ApplicationRecord
  belongs_to :user
end
```

### has_many :through

#### Raw SQL
```sql
CREATE TABLE categories (id SERIAL PRIMARY KEY, name VARCHAR);
CREATE TABLE categorizations (
  id SERIAL PRIMARY KEY,
  post_id INTEGER REFERENCES posts(id),
  category_id INTEGER REFERENCES categories(id)
);
```

#### Active Record
```ruby
class Post < ApplicationRecord
  has_many :categorizations
  has_many :categories, through: :categorizations
end

class Category < ApplicationRecord
  has_many :categorizations
  has_many :posts, through: :categorizations
end

class Categorization < ApplicationRecord
  belongs_to :post
  belongs_to :category
end
```

### has_and_belongs_to_many

#### Raw SQL
```sql
CREATE TABLE posts_tags (
  post_id INTEGER REFERENCES posts(id),
  tag_id INTEGER REFERENCES tags(id)
);
```

#### Active Record
```ruby
class Post < ApplicationRecord
  has_and_belongs_to_many :tags
end

class Tag < ApplicationRecord
  has_and_belongs_to_many :posts
end
```

## Validations

### Common Validations

#### Active Record
```ruby
class User < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true, uniqueness: true
  validates :email, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :age, numericality: { greater_than: 0, less_than: 150 }
  validates :password, length: { minimum: 6 }
  validates :password_confirmation, presence: true, on: :create
end
```

### Custom Validations

```ruby
class User < ApplicationRecord
  validate :email_domain_must_be_valid

  private

  def email_domain_must_be_valid
    return if email.blank?

    domain = email.split('@').last
    errors.add(:email, 'domain is not allowed') unless allowed_domains.include?(domain)
  end
end
```

## Callbacks

### Available Callbacks
- `before_validation`
- `after_validation`
- `before_save`
- `after_save`
- `before_create`
- `after_create`
- `before_update`
- `after_update`
- `before_destroy`
- `after_destroy`

#### Active Record
```ruby
class User < ApplicationRecord
  before_validation :normalize_name
  after_create :send_welcome_email
  before_destroy :check_associated_records

  private

  def normalize_name
    self.name = name.strip.titleize if name.present?
  end

  def send_welcome_email
    UserMailer.welcome(self).deliver_later
  end

  def check_associated_records
    if posts.any?
      errors.add(:base, 'Cannot delete user with posts')
      throw :abort
    end
  end
end
```

## Scopes

### Named Scopes

#### Active Record
```ruby
class User < ApplicationRecord
  scope :active, -> { where(active: true) }
  scope :recent, -> { where('created_at > ?', 1.week.ago) }
  scope :by_name, ->(name) { where('name LIKE ?', "%#{name}%") }
end

# Usage
User.active.recent
User.by_name('John')
```

## Transactions

#### Raw SQL
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

#### Active Record
```ruby
ActiveRecord::Base.transaction do
  account1 = Account.find(1)
  account2 = Account.find(2)

  account1.update!(balance: account1.balance - 100)
  account2.update!(balance: account2.balance + 100)
end
```

## Migrations

### Creating Tables

#### Raw SQL
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Active Record Migration
```ruby
class CreateUsers < ActiveRecord::Migration[7.0]
  def change
    create_table :users do |t|
      t.string :name, null: false
      t.string :email, null: false
      t.timestamps
    end

    add_index :users, :email, unique: true
  end
end
```

### Adding Columns

#### Raw SQL
```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
```

#### Active Record Migration
```ruby
class AddPhoneToUsers < ActiveRecord::Migration[7.0]
  def change
    add_column :users, :phone, :string
  end
end
```

## Advanced Features

### Single Table Inheritance (STI)

```ruby
class Animal < ApplicationRecord
  # type column automatically added
end

class Dog < Animal
end

class Cat < Animal
end

# Usage
dog = Dog.create(name: 'Rex')
cat = Cat.create(name: 'Whiskers')

Animal.all # Returns both dogs and cats
Dog.all    # Returns only dogs
```

### Polymorphic Associations

```ruby
class Comment < ApplicationRecord
  belongs_to :commentable, polymorphic: true
end

class Post < ApplicationRecord
  has_many :comments, as: :commentable
end

class Image < ApplicationRecord
  has_many :comments, as: :commentable
end
```

### Counter Cache

```ruby
class Post < ApplicationRecord
  belongs_to :user, counter_cache: true
end

class User < ApplicationRecord
  has_many :posts
  # This automatically maintains a posts_count column
end
```

### Touch

```ruby
class Comment < ApplicationRecord
  belongs_to :post, touch: true
  # Updates post.updated_at when comment is saved
end
```

### Locking

#### Optimistic Locking
```ruby
class Post < ApplicationRecord
  # lock_version column automatically increments
end

post = Post.find(1)
post.update(title: 'New Title') # Increments lock_version
```

#### Pessimistic Locking
```ruby
Post.transaction do
  post = Post.lock.find(1) # Locks the row
  post.update(title: 'New Title')
end
```

### Raw SQL Queries

```ruby
# Execute raw SQL
ActiveRecord::Base.connection.execute("SELECT * FROM users")

# Find by SQL
User.find_by_sql("SELECT * FROM users WHERE active = true")

# Execute custom query
result = ActiveRecord::Base.connection.exec_query("SELECT COUNT(*) FROM users")
```

### Arel for Complex Queries

```ruby
users = User.arel_table
query = users.where(users[:age].gt(18)).where(users[:active].eq(true))
User.where(query)
```

## Production Considerations

### Database Configuration & Connection Pooling

**Why?** In production, multiple threads/processes access the database simultaneously. Without proper connection pooling, you risk exhausting database connections, leading to application crashes and performance degradation.

```ruby
# config/database.yml
production:
  adapter: postgresql
  encoding: unicode
  database: myapp_production
  pool: 5  # Number of connections per process
  timeout: 5000  # Connection timeout in milliseconds
  host: <%= ENV['DATABASE_HOST'] %>
  username: <%= ENV['DATABASE_USERNAME'] %>
  password: <%= ENV['DATABASE_PASSWORD'] %>
```

**Why pool connections?**
- Prevents connection exhaustion under high load
- Reuses existing connections instead of creating new ones
- Improves performance by reducing connection overhead

### Database Indexes

**Why?** Without indexes, database queries perform full table scans, which become exponentially slower as your data grows. Production applications can have millions of records.

```ruby
# Migration for adding indexes
class AddIndexesToUsers < ActiveRecord::Migration[7.0]
  def change
    add_index :users, :email, unique: true
    add_index :users, [:first_name, :last_name]  # Composite index
    add_index :users, :created_at
    add_index :posts, [:user_id, :published_at]  # For filtering user's published posts
  end
end
```

**Why indexes matter:**
- Can speed up queries by 1000x or more
- Essential for WHERE clauses, JOINs, and ORDER BY
- But indexes slow down INSERT/UPDATE operations and take storage space

### N+1 Query Problem & Eager Loading

**Why?** The N+1 problem occurs when you load N records, then execute N separate queries to load associated data. In production, this can result in hundreds or thousands of unnecessary database queries.

```ruby
# BAD - N+1 queries
users = User.all
users.each do |user|
  puts user.posts.count  # Executes 1 query per user
end

# GOOD - Eager loading
users = User.includes(:posts).all
users.each do |user|
  puts user.posts.size  # No additional queries
end

# EVEN BETTER - Counter cache for counts
class Post < ApplicationRecord
  belongs_to :user, counter_cache: true
end

users.each do |user|
  puts user.posts_count  # No query at all!
end
```

**Why avoid N+1:**
- Can cause database server overload
- Increases response time dramatically
- Wastes database connections and resources

### Query Optimization & EXPLAIN

**Why?** Production queries need to be analyzed for performance. Slow queries can bring down your entire application.

```ruby
# Analyze query performance
query = User.where(active: true).includes(:posts).where('posts.created_at > ?', 1.month.ago)
puts query.explain  # Shows query execution plan

# Use database-specific EXPLAIN
ActiveRecord::Base.connection.exec_query("EXPLAIN ANALYZE #{query.to_sql}")
```

**Why EXPLAIN queries:**
- Identifies missing indexes
- Shows if queries use the right execution plan
- Helps optimize complex queries before deployment

### Database Constraints & Foreign Keys

**Why?** Database constraints ensure data integrity at the database level, preventing invalid data even if application code has bugs.

```ruby
# Migration with constraints
class CreatePosts < ActiveRecord::Migration[7.0]
  def change
    create_table :posts do |t|
      t.string :title, null: false
      t.text :content
      t.references :user, null: false, foreign_key: true
      t.boolean :published, default: false
      t.timestamps
    end

    # Add check constraints
    add_check_constraint :posts, "char_length(title) > 0", name: "posts_title_not_empty"
    add_check_constraint :users, "age >= 0 AND age <= 150", name: "users_valid_age"
  end
end
```

**Why database constraints:**
- Prevent invalid data insertion
- Enforce business rules at database level
- Provide faster validation than application-level checks

### Environment-Specific Configurations

**Why?** Different environments (development, staging, production) need different database settings for optimal performance and safety.

```ruby
# config/environments/production.rb
Rails.application.configure do
  # Database optimizations
  config.active_record.dump_schema_after_migration = false
  config.active_record.verbose_query_logs = false
  config.active_record.async_query_executor = :global_thread_pool

  # Connection pool sizing based on server resources
  config.database_configuration["production"]["pool"] = ENV.fetch("DB_POOL", 5).to_i
end
```

### Read/Write Database Splitting

**Why?** In high-traffic applications, separating read and write operations improves performance and scalability.

```ruby
# config/database.yml
production:
  primary:
    adapter: postgresql
    # Write database
  primary_replica:
    adapter: postgresql
    # Read replica

# In model
class Post < ApplicationRecord
  connects_to database: { writing: :primary, reading: :primary_replica }
end
```

**Why database splitting:**
- Read operations can be load-balanced across multiple servers
- Write operations remain on primary database
- Improves overall application throughput

### Monitoring & Logging

**Why?** In production, you need visibility into database performance and errors to maintain application health.

```ruby
# Log slow queries
ActiveRecord::Base.logger = Logger.new(STDOUT)
ActiveRecord::Base.logger.level = :info

# Custom query logging
ActiveSupport::Notifications.subscribe("sql.active_record") do |name, start, finish, id, payload|
  duration = (finish - start) * 1000
  if duration > 1000  # Log queries taking more than 1 second
    Rails.logger.warn("Slow query: #{payload[:sql]} took #{duration.round(2)}ms")
  end
end
```

**Why monitoring:**
- Identify performance bottlenecks
- Detect N+1 queries in production
- Monitor database connection usage
- Alert on slow queries affecting user experience

### Security Considerations

**Why?** SQL injection can compromise your entire application and data. Active Record protects against this, but you must use it correctly.

```ruby
# SAFE - Parameterized queries
User.where("name = ? AND age > ?", params[:name], 18)
User.where(name: params[:name], age: 18..)

# DANGEROUS - SQL injection vulnerable
User.where("name = '#{params[:name]}'")  # NEVER DO THIS
```

**Why security matters:**
- Prevents SQL injection attacks
- Protects sensitive data
- Maintains application and user trust
- Required for compliance (GDPR, HIPAA, etc.)

### Backup & Recovery

**Why?** Production databases contain critical business data. Loss can be catastrophic.

```ruby
# Database backup script (example)
namespace :db do
  desc "Backup production database"
  task backup: :environment do
    timestamp = Time.current.strftime("%Y%m%d_%H%M%S")
    backup_file = "db/backups/production_#{timestamp}.sql"

    system("pg_dump #{Rails.configuration.database_configuration[Rails.env]['database']} > #{backup_file}")
    system("gzip #{backup_file}")

    # Upload to cloud storage
    # S3, GCS, etc.
  end
end
```

**Why backups:**
- Protects against data loss
- Enables disaster recovery
- Required for business continuity
- Helps with data migration and testing

### Migration Safety in Production

**Why?** Database migrations in production must be reversible and safe to run without downtime.

```ruby
# Safe migration with rollback capability
class AddStatusToOrders < ActiveRecord::Migration[7.0]
  def up
    add_column :orders, :status, :string, default: 'pending', null: false
    add_index :orders, :status
  end

  def down
    remove_index :orders, :status
    remove_column :orders, :status
  end
end

# Large table operations (do in background)
class AddIndexConcurrently < ActiveRecord::Migration[7.0]
  disable_ddl_transaction!

  def up
    execute "CREATE INDEX CONCURRENTLY index_orders_on_status ON orders(status)"
  end

  def down
    execute "DROP INDEX CONCURRENTLY index_orders_on_status"
  end
end
```

**Why safe migrations:**
- Prevents production downtime
- Allows rollback if issues occur
- Maintains data consistency
- Enables zero-downtime deployments

This comprehensive guide covers the core concepts and operations of Active Record in Ruby on Rails. Active Record provides a powerful, intuitive interface for database operations while maintaining flexibility for complex queries and custom SQL when needed.