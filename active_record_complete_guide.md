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

#### Raw SQL
```sql
INSERT INTO users (name, email, created_at, updated_at)
VALUES ('John Doe', 'john@example.com', NOW(), NOW());
```

#### Active Record
```ruby
# Method 1: new + save
user = User.new(name: 'John Doe', email: 'john@example.com')
user.save

# Method 2: create
user = User.create(name: 'John Doe', email: 'john@example.com')

# Method 3: create!
user = User.create!(name: 'John Doe', email: 'john@example.com') # Raises exception on failure
```

### Read

#### Raw SQL
```sql
-- Select all users
SELECT * FROM users;

-- Select specific user
SELECT * FROM users WHERE id = 1;

-- Select with conditions
SELECT * FROM users WHERE email LIKE '%@example.com';
```

#### Active Record
```ruby
# Find all users
users = User.all

# Find by ID
user = User.find(1)
user = User.find_by(id: 1)

# Find with conditions
users = User.where(email: 'john@example.com')
users = User.where('email LIKE ?', '%@example.com')
users = User.where.not(email: nil)

# First and last
first_user = User.first
last_user = User.last

# Find by specific attribute
user = User.find_by_email('john@example.com')
user = User.find_by(name: 'John Doe', email: 'john@example.com')
```

### Update

#### Raw SQL
```sql
UPDATE users SET name = 'Jane Doe', updated_at = NOW() WHERE id = 1;
```

#### Active Record
```ruby
# Method 1: Update attributes
user = User.find(1)
user.name = 'Jane Doe'
user.save

# Method 2: Update specific attributes
user.update(name: 'Jane Doe')

# Method 3: Update multiple attributes
user.update(name: 'Jane Doe', email: 'jane@example.com')

# Method 4: Update all records
User.update_all(name: 'Anonymous')

# Method 5: Update with conditions
User.where(active: true).update_all(last_login: Time.now)
```

### Delete

#### Raw SQL
```sql
DELETE FROM users WHERE id = 1;
```

#### Active Record
```ruby
# Method 1: Delete by instance
user = User.find(1)
user.delete

# Method 2: Destroy (runs callbacks)
user = User.find(1)
user.destroy

# Method 3: Delete by ID
User.delete(1)
User.destroy(1)

# Method 4: Delete all
User.delete_all
User.destroy_all

# Method 5: Delete with conditions
User.where('created_at < ?', 1.year.ago).delete_all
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

This comprehensive guide covers the core concepts and operations of Active Record in Ruby on Rails. Active Record provides a powerful, intuitive interface for database operations while maintaining flexibility for complex queries and custom SQL when needed.